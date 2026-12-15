# ReviewPulse

AI review insights for independent restaurants. ReviewPulse turns a restaurant's reviews into a weekly brief of the three problems hurting its rating most, with trends and quoted evidence, and drafts replies the owner edits and approves.

CECS 451 Term Project, Team 5: Christian Vanegas, Nathan Sarkozy, Nguyen Nguyen, Nathan Fender

**Pitch video and live demo:** https://www.youtube.com/watch?v=IWlzC9S0kyc

> **Status (Phase 3, Dec 12, 2026):** working MVP, evaluated against human gold labels (Cohen's κ 0.85 topic, 0.84 sentiment) and run on two real Yelp restaurants. The full flow (CSV or Yelp → sentences → labels → ranked problems → brief → reply drafts) runs in a Streamlit dashboard and from the command line, with Claude Opus 5.5 or a fully offline keyword fallback. See [Results](#results-phase-3) and [Completed vs. planned](#completed-vs-planned).

## Architecture

```mermaid
flowchart LR
    A["Reviews<br/>CSV upload or Yelp JSON<br/><i>data.py</i>"] --> B["Preprocess<br/>clean, scrub names/IDs,<br/>split sentences, group by week<br/><i>preprocess.py</i>"]
    B --> C["LLM extraction<br/>topic, sentiment, detail as JSON<br/><i>labelers.py</i>"]
    C <--> S[("Label cache<br/>SQLite<br/><i>store.py</i>")]
    C --> D["Ranking (no AI)<br/>mentions × negativity × (1 + trend)<br/><i>ranking.py</i>"]
    D --> E["LLM writing<br/>weekly brief + grounding check<br/><i>brief.py</i>"]
    D --> R["LLM writing<br/>reply drafts + promise check<br/><i>replies.py</i>"]
    E --> F["Dashboard<br/>Streamlit + Plotly<br/><i>app.py</i>"]
    R --> F
    F --> G(["Owner reads, edits,<br/>copies replies"])
    C -. benchmark .-> V["Offline evaluation<br/>keyword rules vs. LLM, macro-F1<br/><i>evaluate.py</i>"]
```

Two steps use the LLM (sentence labeling and writing); everything between them is plain, inspectable code. If no API key is set, or a call fails or is refused, each LLM step falls back automatically: keyword rules label sentences, and template text writes the brief and replies. The app therefore always runs.

## Setup

Requirements: Python 3.10+. An Anthropic API key is optional (needed only for the Claude labeler and generated text).

```bash
git clone https://github.com/CECS447-120934/ReviewPulse.git
cd ReviewPulse
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # then put your ANTHROPIC_API_KEY in .env (never commit it)
```

Configuration (environment variables or `.env`):

| Variable | Default | Purpose |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | unset | Enables Claude. Unset means offline mode. |
| `REVIEWPULSE_MODEL` | `claude-opus-5-5` | Model used for labeling, brief and replies. |

## Data

- **Sample (included):** `data/sample_reviews.csv` has 38 synthetic reviews of a fictional Long Beach Italian restaurant over 6 weeks (Sep 28 to Nov 8, 2026). It includes a planted problem: wait-time complaints grow over the last four weeks. It also contains fake names, a phone number, an email and a URL, to test scrubbing.
- **Human gold labels (included):** `data/gold/sample_gold_human.csv` has the 92 preprocessed sample sentences, each with one topic and sentiment, labeled by two team members on their own from a blind sheet (`data/gold/annotations/`), with the 17 disagreements discussed and resolved (`disagreements.csv`). Agreement before resolving: Cohen's κ **0.851** for topic and **0.839** for sentiment ("almost perfect"). This is the gold set for all final results. Labeling follows [`docs/labeling_guideline.md`](docs/labeling_guideline.md): label the main thing the sentence judges; a vague "slow service" is `service`, a stated or described wait is `wait_time`, and a merely acceptable wait or price is `neutral`.
- **AI-drafted gold labels (included, Phase 2):** `data/gold/sample_gold.csv` is the earlier single draft by a Claude model, the same family as the labeler under test. It is kept only to show how far the Phase 2 scores were inflated; it agrees with the human gold at κ 0.905 (topic) and 0.872 (sentiment).
- **Yelp Open Dataset (not included):** its terms restrict redistribution. Download the JSON version from https://business.yelp.com/data/resources/open-dataset/ and extract `yelp_academic_dataset_business.json` and `yelp_academic_dataset_review.json` into `data/raw/` (git-ignored): `tar -xf yelp_dataset -C data/raw yelp_academic_dataset_business.json yelp_academic_dataset_review.json`. Use `data.list_restaurants("data/raw", city="Philadelphia")` to pick a `business_id`. With a business filter, `--limit N` keeps that restaurant's **most recent** N reviews. Real restaurants get only a few reviews a week, so use `--window 13` (quarterly windows) instead of the default 4 weeks.
- **Your own CSV:** any file with a text column (`text`, `review`, `comment`, `body`...) and a date column (`date`, `created_at`, `review_date`...). A rating column (`stars`, `rating`...) is optional.

## Run the prototype

```bash
# Dashboard: choose the sample or upload a CSV, then press Analyze
streamlit run app.py

# Command line: prints the top problems and the brief, writes outputs/
python pipeline.py data/sample_reviews.csv            # Claude if a key is set
python pipeline.py data/sample_reviews.csv --offline  # keyword baseline, no API calls
python pipeline.py data/raw --business-id <id> --limit 400 --window 13   # Yelp restaurant

# Evaluation against the human gold labels, and the unit tests
python evaluate.py              # human gold set; keyword baseline, plus Claude if a key is set
python -m pytest tests/ -q      # 49 tests, no network needed (the Claude client is faked)

# Inter-annotator agreement and merge (see docs/labeling_guideline.md)
python agreement.py compare data/gold/annotations/sample_nathan.csv data/gold/annotations/sample_christian.csv
python agreement.py merge data/gold/annotations/sample_nathan.csv data/gold/annotations/sample_christian.csv \
    data/gold/annotations/disagreements.csv data/gold/sample_gold_human.csv
```

`evaluate.py` without `--gold` still scores against the Phase 2 AI-drafted set, so the deterministic sample output below stays reproducible.

## Results (Phase 3)

All scores are against the human gold set (92 sentences). Full write-up, error categories and examples: [`docs/failure_analysis.md`](docs/failure_analysis.md).

| Labeler | Topic macro-F1 | Sentiment macro-F1 | Joint accuracy | Cost per 100 sentences |
| --- | --- | --- | --- | --- |
| Keyword baseline | 0.749 | 0.549 | 0.467 | $0 |
| Claude, Phase 2 prompt | 0.960 | 0.834 | 0.891 | $0.095 |
| **Claude, revised prompt** | **0.968** | **0.966** | **0.946** | $0.098 |

- **The Phase 2 numbers were inflated.** Against the AI-drafted gold, Claude scored 0.971 / 0.974 / 0.957. On human labels, sentiment dropped by 0.14.
- **Claude's 10 errors fell into four groups:** slow service filed as `wait_time` (2), polar sentiment on sentences with no restaurant topic such as "We'll be back!" (2), hedged or merely acceptable sentiment (4), and mixed sentences (2). The first three were gaps in the prompt rules. The fourth is a limit of one label per sentence.
- **The fix:** the guideline and prompt now state the slow-service, acceptable-wait and `none`-is-neutral rules, which brings Claude to 5 errors. The revised score is optimistic, because the rules were written after reading these same 92 sentences. On a 40-sentence held-out Yelp sample, Claude scores 0.618 topic F1, 0.833 sentiment F1 and 0.70 joint accuracy. Ten of its 12 errors fall on sentences where the two human labelers also disagreed (κ 0.674 topic, 0.577 sentiment); on the 21 sentences they agreed on, Claude is 90% correct.
- **The keyword baseline** fails structurally: it misses implied topics ("The tiramisu was perfect." → `none`), always files "slow" under `wait_time`, and collapses 39 of its 41 sentiment errors to `neutral`.

**Real Yelp restaurants** (Philadelphia, Yelp Open Dataset, latest 400 reviews each, 13-week windows):

| Restaurant | Sentences | Run cost | Window | Top 3 problems (negative mentions, previous quarter) |
| --- | --- | --- | --- | --- |
| Osteria (4.0★) | 3,783 | $3.74 | Oct 25, 2021 – Jan 23, 2022, 16 reviews | service 24 (25), food 12 (11), wait time 8 (8) |
| Green Eggs Café (3.5★) | 3,249 | $3.16 | Dec 2, 2019 – Mar 1, 2020, 15 reviews | service 21 (12), wait time 6 (4), food 9 (11) |

Green Eggs Café's reviews end in July 2020, so its analysis stops at the last quarter before COVID: the dashboard demo uses its reviews through Mar 1, 2020. Both briefs quote real review sentences, such as "How hard is it to accommodate ONE person." for Green Eggs' rising service problem. For the dashboard, export a restaurant to CSV (`data.load_yelp(...).to_csv(...)`, kept in git-ignored `data/raw/demo/`) and upload it with the window slider at 13; the labels come from the cache, so Analyze takes seconds. Re-running a restaurant with a different window reuses the cached labels and costs only the brief, about $0.02. Outputs stay in `outputs/` (git-ignored), because Yelp text can't be redistributed.

## Reproduce a sample result

```bash
python pipeline.py data/sample_reviews.csv --offline --out outputs
python evaluate.py --offline
```

The expected output, kept in [`docs/sample_output/`](docs/sample_output/), is deterministic:

```
38 reviews -> 92 sentences | labeler: keyword-rules | brief: template
Top problems:
  1. wait_time    score  21.75  negative 5 (prev 0)  trend +2.0
  2. food         score    6.5  negative 2 (prev 1)  trend +1.0
  3. service      score    5.0  negative 1 (prev 0)  trend +1.0

      labeler  n  topic_macro_f1  sentiment_macro_f1  joint_accuracy  failed_batches  wait_time_in_top3
keyword-rules 92           0.749               0.549           0.467               0               True
```

The planted wait-time problem ranks first, and each problem links to quoted sentences ([`brief.md`](docs/sample_output/brief.md), [`problems.json`](docs/sample_output/problems.json)). The keyword baseline finds topics reasonably well but gets sentiment wrong on 41 of 92 sentences ([`eval_errors.csv`](docs/sample_output/eval_errors.csv)). It misses implied topics ("The tiramisu was perfect." → `none`) and mixed sentences ("Food was good but a bit pricey." → `neutral`). These are the cases the LLM labeler is meant to fix.

### With Claude (needs an API key; outputs vary slightly between runs)

```bash
python evaluate.py --gold data/gold/sample_gold.csv   # the Phase 2 AI-drafted gold
python pipeline.py data/sample_reviews.csv --out docs/sample_output_llm
```

Our Phase 2 run on Nov 20, 2026, against the AI-drafted gold set and with the Phase 2 prompt, kept in [`docs/sample_output_llm/`](docs/sample_output_llm/). See [Results](#results-phase-3) for the human-gold scores.

```
            labeler  n  topic_macro_f1  sentiment_macro_f1  joint_accuracy  sec_per_100  usd_per_100  wait_time_in_top3
      keyword-rules 92           0.789               0.464           0.457         0.00       0.0000               True
llm:claude-opus-5-5 92           0.971               0.974           0.957        41.59       0.0949               True

Top problems:
  1. service      score   33.0  negative 11 (prev 0)  trend +2.0
  2. wait_time    score   33.0  negative 11 (prev 3)  trend +2.0
  3. food         score  15.75  negative 5 (prev 1)  trend +2.0
```

Against that draft, Claude made 4 errors out of 92, mostly on the "slow service" boundary ([`eval_errors.csv`](docs/sample_output_llm/eval_errors.csv)); Phase 3 settled that rule with human labels. Service and wait time tie because both trends hit the +2 cap. The generated [`brief.md`](docs/sample_output_llm/brief.md) quotes only real sentences; the grounding check found nothing invented. Note that `pipeline.py` reuses labels cached by `evaluate.py`, so its reported cost covers only the brief.

## Main files

| File | What it does |
| --- | --- |
| `app.py` | Streamlit dashboard: upload, KPIs, weekly trend chart, top-3 problem cards with evidence, brief, reply editor. |
| `pipeline.py` | `analyze()` runs load → preprocess → label → rank. The CLI also writes the brief and output files. |
| `data.py` | Loads Yelp JSON (streamed, filtered by business) or any CSV with flexible headers into one table. |
| `preprocess.py` | Cleans text; replaces names, phones, emails, URLs and IDs with placeholders; splits into sentences; adds the week. |
| `labelers.py` | `LLMLabeler` (Claude, batched, cached, falls back on errors) and `KeywordLabeler` (rule baseline). |
| `llm.py` | The single place that calls the Claude API: key handling, text extraction, refusals, token and cost tally. |
| `store.py` | SQLite cache so each sentence is labeled by the LLM only once (`data/labels.sqlite`, git-ignored). |
| `ranking.py` | Problem score, weekly counts, evidence selection, window summary. No AI. |
| `brief.py` | Weekly brief from the ranked problems (LLM or template), plus `check_grounding()`. |
| `replies.py` | Reply drafts (LLM or template), plus `promise_check()` for refunds, freebies and similar. |
| `evaluate.py` | Macro-F1 for topic and sentiment, joint accuracy, time and cost per 100 sentences, top-3 check, error file. |
| `agreement.py` | Human gold labels: blank labeling sheets, Cohen's kappa between two labelers, disagreement list, merge into a final gold set. |
| `schema.py` | Topic and sentiment vocabularies shared by every module. |
| `tests/` | `test_preprocess.py` (loading, scrubbing, splitting), `test_pipeline.py` (labelers, cache, ranking, brief, replies) and `test_agreement.py` (kappa, compare, merge). |

## LLM prompts and API workflow

All calls go through `llm.complete()`: Claude Opus 5.5 via `client.beta.messages.create` with server-side refusal fallback (`fallbacks="default"`) and an `effort` level per task. Claude Opus 5.5 always thinks, so the reply can begin with a thinking block. `complete()` returns only the text blocks, raises `LLMRefusal` on `stop_reason == "refusal"`, and adds token usage to a running tally for cost reporting.

**1. Sentence labeling** (`labelers.py`, `SYSTEM_PROMPT`, effort `low`)
- Input: a JSON list of up to 25 numbered, already scrubbed sentences: `Input: [{"i":1,"s":"Sat 45 minutes before anyone came over."}, ...]`
- Prompt: the allowed labels; rules for negation, implied topics, slow service vs. a described wait, merely acceptable judgments (`neutral`) and `none` sentences (always `neutral`); and one few-shot example.
- Output: `[{"i":1,"topic":"wait_time","sentiment":"negative","detail":"45-minute wait"}, ...]`
- Our code: `parse_llm_json` tolerates text around the array and maps unknown topics or sentiments to `none`/`neutral`. Each label is cached by (model, prompt hash, sentence hash), so editing the prompt never reuses stale labels. If a batch errors or is refused, that batch gets keyword labels, which are not cached.

**2. Weekly brief** (`brief.py`, `BRIEF_SYSTEM`, effort `medium`)
- Input: only the window summary and the ranked problems (counts, trend, evidence sentences) as JSON. Claude never sees raw reviews here.
- Output: under 220 words of Markdown, one numbered item per problem, with a quote copied exactly and one suggested action.
- Our code: `check_grounding()` checks that every quoted string appears in the evidence. The dashboard warns the owner about any quote it can't find.

**3. Reply drafts** (`replies.py`, `REPLY_SYSTEM`, effort `low`)
- Input: one review and its star rating. Output: a 2–4 sentence reply in the owner's voice.
- Rules: refer to what the reviewer said; no refunds, free items or discounts; no invented facts.
- Our code: `promise_check()` flags words like "refund" or "free" in the edited reply. Replies are only drafts; nothing is posted.

**The team's own contribution** beyond the API call: data loading for Yelp and arbitrary CSVs; PII scrubbing and sentence splitting; batching, caching and fallback; the ranking formula and evidence selection; grounding and promise checks; the keyword baseline; the evaluation harness and gold labels; and the dashboard.

**Cost:** at $4 / $20 per million input/output tokens, the CLI and dashboard report actual tokens and estimated dollars for each run. Measured on the sample: **$0.095 per 100 sentences** for labeling (41.6 s per 100) and about $0.016 per brief. On the two Yelp restaurants (7,032 sentences) it was about $0.098 per 100 including the briefs, so the sample rate holds on real reviews. A reply draft costs $0.0052. Real Yelp reviews average 8.8 sentences, not the sample's 2.4, so the Phase 2 estimate of $0.52 a month was too low. A typical restaurant (100 reviews a month, weekly briefs, a reply to every review) costs **about $1.46 per month**, a 95% gross margin at the $29 price. A busy one (200 reviews) costs $2.84. Scaling to 1,000 restaurants and the effect of caching: [`docs/business_scaling.md`](docs/business_scaling.md).

## Completed vs. planned

| Feature | Status |
| --- | --- |
| CSV and Yelp loading, flexible headers | Done (`data.py`) |
| Cleaning, PII scrubbing, sentence split, weekly grouping | Done (`preprocess.py`, 24 tests) |
| Claude sentence labeling (batched, cached, fallback) | Done (`labelers.py`). Live run on Nov 20, 2026 |
| Keyword baseline | Done |
| Problem ranking with trend and evidence | Done (`ranking.py`) |
| Weekly brief, LLM or template, with grounding check | Done (`brief.py`) |
| Reply drafts with promise check | Done (`replies.py`) |
| Streamlit dashboard, end to end | Done (`app.py`) |
| Evaluation harness (macro-F1, joint accuracy, cost, top-3 check) | Done (`evaluate.py`) |
| Keyword baseline results on the sample gold set | Done (table above) |
| Claude results on the draft gold set; cost per 100 sentences | Done (Phase 2; superseded by the human gold set) |
| Two human labelers, Cohen's kappa, resolved human gold set | Done (κ 0.851 topic, 0.839 sentiment; `data/gold/sample_gold_human.csv`) |
| Re-evaluation against human gold | Done ([Results](#results-phase-3)) |
| Failure analysis; slow-service rule fixed in guideline and prompt | Done ([`docs/failure_analysis.md`](docs/failure_analysis.md)) |
| Full run on real Yelp restaurants | Done (Osteria, Green Eggs Café) |
| Held-out Yelp test of the revised prompt | Done (40 sentences: topic F1 0.618, sentiment F1 0.833, joint 0.70; labeler κ 0.674 / 0.577) |
| ~300 hand-labeled Yelp sentences | Future work (reduced to the 40-sentence held-out test) |
| SemEval-2014 restaurant benchmark | Future work |
| Pre-trained DeBERTa-v3 ABSA baseline | Future work |
| Blind 1–5 rating of LLM replies vs. template replies | Future work |
| Live platform connections, auto-posting, multi-location, billing | Out of scope (see Phase 1) |

## Team contributions

| Member | Phase 2 (prototype) | Phase 3 (evaluation and pitch) |
| --- | --- | --- |
| Christian Vanegas | Repository and docs; ranking, brief, pipeline, dashboard, evaluation harness; Claude API integration | First labeler on both gold sets; resolved disagreements; slow-service rule fix and failure analysis; Yelp runs; business scaling; held-out scoring; results write-up; pitch video and live demo |
| Nathan Fender | Data loading (Yelp, CSV), preprocessing and PII scrubbing, sample data, preprocessing tests | Second labeler on the held-out Yelp set; pitch video; combined final report |
| Nguyen Nguyen | LLM labeler and prompt, keyword baseline, reply drafting | Combined final report |
| Nathan Sarkozy | Evaluation planning: human labeling and Cohen's kappa | Second labeler on the sample gold set (`sample_nathan.csv`); `agreement.py` (kappa, compare, merge) and its tests |

## Known limitations

- **One label per sentence.** "Food was good but a bit pricey" is about two topics; we keep only the main one, so the second complaint is lost.
- **The sample is small and synthetic.** With 38 reviews, the "previous window" covers only 2 weeks, so trends are large and noisy. One error moves joint accuracy by about 1 point.
- **Real review volume is low per week.** The default 4-week window held only 2–7 reviews on the Yelp restaurants, so real data needs `--window 13`. Monthly trends need a busier restaurant or several locations.
- **The revised prompt was tuned on the evaluation set.** Its 0.946 joint accuracy is optimistic: on held-out Yelp sentences it falls to 0.70, mostly on the food-vs-`none` and service boundaries that also split the human labelers. The keyword rules were also written knowing the same kind of sentences.
- **Two labelers, one team's conventions.** Agreement was high on the sample (κ 0.85 / 0.84) but lower on held-out Yelp sentences with a labeler new to the guideline (κ 0.67 / 0.58). Borderline rules such as slow service reflect choices we made, not a universal standard.
- **The trend cap can tie scores.** Service and wait time tie at +2 on the sample.
- **The trend clip [-0.5, 2] and sentiment weights are hand-picked**, not fitted to rating outcomes. `avg_stars_when_negative` is shown as an impact hint but is not used in the score.
- **Name scrubbing is regex-based.** It catches common patterns ("our server Jessica", "ask for Mike") but not every name.
- **The grounding check covers quotes only, and it can false-alarm.** It does not verify numbers or suggestions in the LLM brief, and it flags any quoted phrase, such as a suggested sign reading "walk-in only", even when the brief wasn't quoting a review.
- **Fake or incentivized reviews are not filtered** (planned outlier filter).
- **English only.**
