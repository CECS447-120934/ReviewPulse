# Results section: draft for the combined Phase 3 report

*Draft for Nguyen and Nathan Fender to merge into the combined report. Renumber the sections to fit. Sources: `docs/failure_analysis.md`, `docs/business_scaling.md`, README "Results (Phase 3)".*

---

## 5. Results

### 5.1 Evaluation setup

We evaluate the core AI step, labeling each review sentence with one topic (food, service, wait time, price, cleanliness, ambience or none) and one sentiment. We compare Claude Opus 5.5 with a keyword-rule baseline using macro-F1 for topic and sentiment, plus joint accuracy (both labels correct). We also record time and API cost per 100 sentences, and whether the problem planted in the sample (growing wait-time complaints) reaches the top 3.

**Human gold labels.** In Phase 2, our gold labels were drafted by a Claude model, the same family as the labeler under test, so Claude's scores were circular. For Phase 3, two team members labeled all 92 sample sentences independently from a blind sheet, following a written guideline (`docs/labeling_guideline.md`). They then discussed and resolved their 17 disagreements.

| Agreement before resolving | Raw agreement | Cohen's κ |
| --- | --- | --- |
| Topic | 0.880 | 0.851 (almost perfect) |
| Sentiment | 0.902 | 0.839 (almost perfect) |
| Topic and sentiment | 0.815 | 0.795 (substantial) |

The disagreements were mostly sentiment on hedged sentences, sentences that judge nothing about the restaurant ("We'll be back!"), and the borderline case Phase 2 flagged: is "slow service" a `service` problem or a `wait_time` problem? The team settled it this way. A vague "slow service" is about staff, so it is `service`. A stated or described wait ("we waited 40 minutes for a table") is `wait_time`, because a measured wait is what an owner acts on.

### 5.2 Labeling accuracy

| Labeler | Gold set | Topic F1 | Sentiment F1 | Joint acc. | Sec / 100 | Cost / 100 |
| --- | --- | --- | --- | --- | --- | --- |
| Keyword rules | AI draft (Phase 2) | 0.789 | 0.464 | 0.457 | <0.01 | $0 |
| Claude, Phase 2 prompt | AI draft (Phase 2) | 0.971 | 0.974 | 0.957 | 41.6 | $0.095 |
| Keyword rules | Human | 0.749 | 0.549 | 0.467 | <0.01 | $0 |
| Claude, Phase 2 prompt | Human | 0.960 | 0.834 | 0.891 | 41.6 | $0.095 |
| **Claude, revised prompt** | Human | **0.968** | **0.966** | **0.946** | 44.8 | $0.098 |

Three findings:

1. **The Phase 2 scores were inflated, mainly on sentiment.** On human labels, Claude's topic F1 barely moved (0.971 → 0.960), but sentiment fell from 0.974 to 0.834. The AI-drafted gold had shared Claude's own judgment on borderline sentiment.
2. **Claude beats the baseline by a wide margin on any gold set.** On human labels, joint accuracy is 0.891 to 0.946 for Claude versus 0.467 for the baseline. The baseline's failures are structural. With no keyword, it labels a sentence `none`, missing implied topics like "The tiramisu was perfect." It always files "slow" under `wait_time`. And 39 of its 41 sentiment errors default to `neutral`, because it cannot read hedging, negation in context, or mixed sentences.
3. **A prompt revision fixed Claude's rule gaps.** Section 5.3 covers it.

In every configuration, the planted wait-time problem reaches the sample restaurant's top 3.

### 5.3 Failure analysis

Claude's 10 errors on human gold (Phase 2 prompt) fell into four groups:

| Category | Errors | Example (gold → Claude) | Cause |
| --- | --- | --- | --- |
| Slow service filed as wait time | 2 | "Slow service again." `service` → `wait_time` | rule gap |
| Polar sentiment on `none` sentences | 2 | "We'll be back!" neutral → positive | rule gap |
| Hedged or merely acceptable sentiment | 4 | "Prices are fair for the portion size." neutral → positive | rule gap |
| Mixed sentences | 2 | "Fresh ingredients and a cozy dining room." `ambience` → `food` | one label per sentence |

The first three are **rule gaps**: the prompt never said how to handle these cases, so Claude's labels were reasonable but did not match the human convention. We added three rules to the guideline and the prompt:
- vague slow service is `service`;
- "fine", "fair" and "okay" are `neutral`;
- every `none` sentence is `neutral`.

The prompt's examples are new sentences, not copies of gold sentences. The revision fixed six errors and introduced one: "We flagged down three different people for the check." moved from `service` to `wait_time`, which marks where the new boundary still blurs. Sentiment F1 rose from 0.834 to 0.966. The remaining 5 errors are 2 hedged sentiments, 2 mixed sentences and the new boundary case.

We also found and fixed an engineering failure. The label cache was keyed by model and sentence only, so a prompt change would have silently reused stale labels and hidden the effect of the revision. The key now includes a hash of the prompt.

**Caveat:** the revised rules were written after reading these 92 sentences, so 0.946 is an optimistic, in-sample figure. To test generalization, we drew 40 held-out sentences at random from the real Yelp restaurants in Section 5.4, and two team members labeled them independently. One of them, Nathan Fender, had not helped write the guideline.

**Held-out result.** On the 40 held-out sentences, Claude reaches **0.618 topic F1, 0.833 sentiment F1 and 0.70 joint accuracy** (topic accuracy 0.725), against 0.968 / 0.966 / 0.946 in-sample. The keyword rules score 0.397 / 0.524 / 0.40. Labeling cost nothing extra, because the labels were cached from the Yelp run.

The drop is real, but most of it sits on sentences where the humans also disagreed:
- **The humans agreed less too:** κ = 0.674 for topic and 0.577 for sentiment, against 0.851 and 0.839 in-sample. Six of their 19 disagreements came from one rule the new labeler missed ("every `none` sentence is `neutral`"). The rest were real boundary calls.
- **Claude's errors concentrate on the disputed sentences:** Claude made 10 of its 12 errors on the 19 sentences the labelers disputed, and only 2 on the 21 they agreed on (90% joint accuracy on those).
- **Claude agrees with each labeler about as well as they agree with each other:** topic κ is 0.60 against one labeler and 0.70 against the other.
- **The main error type is food vs. `none`:** Claude labels sentences that list dishes without judging them as `none`, where the humans chose `food`. These are real Yelp sentences that the 92-sentence sample did not cover.
- **One stray prediction lowers macro-F1:** a single wrong `price` prediction adds a class that no gold sentence has, and it scores F1 = 0. Without it, topic macro-F1 would be 0.742.

The in-sample 0.946 therefore overstates real-world accuracy. On sentences where humans agree, Claude is reliable. The weak spots are the same food/`none` and service boundaries that divide human labelers, so the next step is to sharpen those guideline rules and label a larger held-out set.

### 5.4 End-to-end on real Yelp restaurants

We ran the full pipeline on the 400 most recent reviews of two Philadelphia restaurants from the Yelp Open Dataset. Real restaurants get only a few reviews a week; the default 4-week window held just 2–7 reviews. So we compare quarters (13 weeks) instead. Green Eggs Café's reviews end in July 2020, so we analyze its last full quarter before COVID.

| Restaurant | Sentences | Run cost | Window (reviews, avg ★) | Top 3 problems: negative mentions (previous quarter) |
| --- | --- | --- | --- | --- |
| Osteria | 3,783 | $3.74 | Oct 25, 2021 – Jan 23, 2022 (16, 3.31) | service 24 (25), food 12 (11), wait time 8 (8) |
| Green Eggs Café | 3,249 | $3.16 | Dec 2, 2019 – Mar 1, 2020 (15, 3.4) | service 21 (12), wait time 6 (4), food 9 (11) |

The briefs point at concrete, checkable problems. At Green Eggs Café, service complaints nearly doubled, with quotes like "How hard is it to accommodate ONE person." Food complaints centered on doneness: "The steak was rough, the spinach wasn't cooked, and the eggs were cold." At Osteria, the food complaints were almost all about drinks being too sweet. The brief caught that pattern and suggested tasting the cocktails against their recipes. The revised slow-service rule held on unseen text: "their service was very slow" was labeled `service`. The grounding check, which confirms every quote appears in the reviews, raised one false alarm. A brief suggested a sign reading "walk-in only", and the check flagged that phrase because it was in quotation marks.

### 5.5 Cost and scalability

The labeling cost on real reviews ($0.098 per 100 sentences) matched the sample. But real Yelp reviews average 8.8 sentences, against the sample's 2.4, which **corrects our Phase 2 estimate of $0.52 a month**. Including a weekly brief ($0.02) and a reply draft for every review ($0.0052 each), the monthly cost is:

| Restaurant | Reviews / month | Cost / month | Gross margin at $29 |
| --- | --- | --- | --- |
| Small | 30 | $0.50 | 98% |
| Typical | 100 | $1.46 | 95% |
| Busy | 200 | $2.84 | 90% |

The cost per restaurant stays flat as customers are added. At 1,000 typical restaurants, API cost is about $1,464 a month against $29,000 in revenue. Labeling takes about 3.6 hours a day running one batch at a time, or under 30 minutes with 8 parallel batches. Caching is what keeps the cost flat: each sentence is labeled once. Re-running Osteria with a new window cost $0.02 instead of $3.74. Without the cache, the weekly 13-week re-analysis would cost a typical restaurant $11.75 a month, and the margin would fall to 60%.

### 5.6 Limitations of the evaluation

- **Small, synthetic gold set.** It has 92 sentences, so one error moves joint accuracy by about 1 point.
- **In-sample prompt tuning** (see 5.3).
- **Two labelers.** The resolved labels reflect our team's conventions on borderline cases.
- **One label per sentence.** Mixed sentences lose a topic.
- **Not completed this term, now future work:**
  - the SemEval-2014 restaurant benchmark;
  - a DeBERTa-v3 ABSA baseline;
  - blind ratings of LLM versus template replies;
  - an informal-English bias check;
  - a pilot measuring owners' time saved.
