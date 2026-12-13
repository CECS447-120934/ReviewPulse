# Failure analysis: sentence labeling

How the labelers fail on the 92 sample sentences, what we changed, and what the change did. Reproduce with `python evaluate.py --gold data/gold/sample_gold_human.csv`.

## 1. Human gold set

The Phase 2 scores were measured against gold labels drafted by Claude, which made Claude's 0.971 F1 circular. For Phase 3, two team members labeled all 92 sentences independently from a blind sheet (`data/gold/annotations/sample_blind.csv`), following `docs/labeling_guideline.md`.

| Label | Raw agreement | Cohen's kappa | Strength |
| --- | --- | --- | --- |
| Topic | 0.880 | 0.851 | almost perfect |
| Sentiment | 0.902 | 0.839 | almost perfect |
| Topic and sentiment | 0.815 | 0.795 | substantial |

The 17 disagreements were discussed and resolved (`data/gold/annotations/disagreements.csv`), and the result is `data/gold/sample_gold_human.csv`. Six of the 17 disagreements were sentiment only, mostly hedged sentences ("Our waitress seemed overwhelmed.") and sentences with no restaurant topic ("We'll be back!"). Three were the borderline case Phase 2 flagged: is "slow service" about `service` or `wait_time`? Most of the rest were implied or mixed topics ("Everything was delicious." `none` vs. `food`).

Against the human gold, the AI-drafted gold set agrees at κ = 0.905 for topic and 0.872 for sentiment, so the Phase 2 draft was close but not interchangeable with human labels.

## 2. Results

| Labeler | Gold set | Topic macro-F1 | Sentiment macro-F1 | Joint accuracy |
| --- | --- | --- | --- | --- |
| Keyword baseline | AI-drafted (Phase 2) | 0.789 | 0.464 | 0.457 |
| Claude, Phase 2 prompt | AI-drafted (Phase 2) | 0.971 | 0.974 | 0.957 |
| Keyword baseline | Human | 0.749 | 0.549 | 0.467 |
| Claude, Phase 2 prompt | Human | 0.960 | 0.834 | 0.891 |
| **Claude, revised prompt** | Human | **0.968** | **0.966** | **0.946** |

On human labels, the Phase 2 prompt lost little on topic but 0.14 on sentiment. The revised prompt (Section 4) recovers most of it. Claude still costs about $0.10 and 45 s per 100 sentences, and in every configuration `wait_time` stays in the top 3 issues of the sample restaurant.

## 3. Error categories

### Claude, Phase 2 prompt: 10 errors

| Category | Count | Examples (gold → predicted) |
| --- | --- | --- |
| Slow service filed as `wait_time` | 2 | "Slow service again." `service` → `wait_time` · "Service was a bit slow but friendly." `service`/neutral → `wait_time`/negative |
| Polar sentiment on `none` sentences | 2 | "We'll be back!" neutral → positive · "Won't be back." neutral → negative |
| Hedged or merely acceptable sentiment | 4 | "Prices are fair for the portion size." neutral → positive · "Waited about 20 min… fine for a Thursday." neutral → positive · "…loud, but nothing terrible." negative → neutral · "Our waitress seemed overwhelmed." neutral → negative |
| Mixed sentences | 2 | "Fresh ingredients and a cozy dining room." `ambience` → `food` · "The food was okay but I lost my appetite." `none`/neutral → `food`/negative |

The first three categories are **rule gaps**: the prompt never said how to handle them, so Claude's labels were reasonable but did not match the convention the human labelers settled on. The last category is a **design limit**: one label per sentence cannot represent a sentence that judges two things.

### Keyword baseline: 49 errors

The baseline gets 25 topics and 41 sentiments wrong. Its failures are structural, not rule gaps:

- **Missed implied topics (14 of 25 topic errors):** sentences with no keyword fall to `none`, e.g. "The tiramisu was perfect." (gold `food`).
- **Slowness keyword (5):** the word "slow" always maps to `wait_time`.
- **Sentiment collapses to neutral (39 of 41 sentiment errors):** with no polarity word, or with words cancelling out ("good but pricey"), it outputs neutral. It cannot read negation, hedging or sarcasm.

## 4. The fix

The human labels follow a consistent rule that the Phase 2 guideline did not. We changed the guideline and the Claude prompt to match the human gold, not the other way around:

1. **"Slow service" is `service`.** A general remark that service was slow is about the staff. `wait_time` is for a stated or described wait: a duration, or waiting for a table, food or the check. A number of minutes is what an owner acts on as a wait-time problem.
2. **A merely acceptable wait or price is `neutral`.** "Fine", "fair" and "okay" are neutral, and `positive` is for real praise ("the wait was not bad").
3. **Every `none` sentence is `neutral`.** This was already in the guideline but missing from the prompt.

The prompt examples are new sentences, not copies of gold sentences. We also fixed a caching bug found along the way: cached labels were keyed by model and sentence only, so a prompt change would have silently reused old labels. The key now includes a hash of the prompt.

### Claude, revised prompt: 5 errors

| Category | Count | Example (gold → predicted) |
| --- | --- | --- |
| New: staff-attention complaint filed as `wait_time` | 1 | "We flagged down three different people for the check." `service` → `wait_time` |
| Hedged sentiment | 2 | "…loud, but nothing terrible." negative → neutral · "Our waitress seemed overwhelmed." neutral → negative |
| Mixed sentences | 2 | unchanged from above |

Fixed: both slow-service errors, both `none` sentiment errors, and two of the four hedged-sentiment errors. The new `wait_time` error shows where the revised rule's boundary still blurs: waiting caused by inattentive staff.

## 5. Limitations

- **The revised score is optimistic.** The new rules were written after looking at these same 92 sentences, so 0.946 joint accuracy measures fit to this set, not generalization. The fair test is held-out data: hand-label 30–40 sentences from the real Yelp restaurants and score the revised prompt on them.

## Held-out test (Dec 12)

Two labelers (Christian and Nathan Fender, who had not helped write the guideline) labeled 40 random sentences from the two Yelp restaurants. The sentences stay git-ignored under Yelp's terms; only the scores are reported here.

| | Topic | Sentiment | Joint |
| --- | --- | --- | --- |
| Labeler agreement (κ, before discussion) | 0.674 | 0.577 | 0.474 |
| Claude, revised prompt (macro-F1 / joint accuracy) | 0.618 | 0.833 | 0.70 |
| Keyword rules | 0.397 | 0.524 | 0.40 |

- **The new labeler missed one rule.** Six of the 19 human disagreements came from the new labeler giving sentiment to `none` sentences. The guideline states that rule in one line inside the sentiment list; it needs to be a numbered rule.
- **Claude's errors sit on the hard sentences.** It made 10 of its 12 errors on the 19 disputed sentences and 2 on the 21 agreed ones (90% joint accuracy).
- **The main new error type is food vs. `none`.** Sentences that list dishes without judging them, which the 92-sentence sample lacked. Service-adjacent remarks (the room being empty, payment rules, a waiter's comment) are the second.
- **One stray prediction lowers macro-F1.** A single `price` prediction with no `price` gold sentence counts as a class with F1 0; without it, topic macro-F1 is 0.742.
- **The sample is small and synthetic.** One error moves joint accuracy by about 1 point.
- **Two labelers.** Kappa is "almost perfect", but the resolved labels reflect one team's conventions on borderline cases.
- **One label per sentence.** Mixed sentences will keep failing until the schema allows multiple aspects per sentence (roadmap).
