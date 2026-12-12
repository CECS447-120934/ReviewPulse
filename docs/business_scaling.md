# Business impact and scalability

What ReviewPulse costs to run per restaurant, how that scales to 1,000 restaurants, and why caching matters. Every unit cost below was measured with Claude Opus 5.5 at $4 / $20 per million input/output tokens. The review volumes are assumptions.

## Measured unit costs

| Item | Cost | Where it was measured |
| --- | --- | --- |
| Labeling | $0.0975 per 100 sentences | 92-sentence sample with the revised prompt; the 7,032 Yelp sentences matched it |
| Weekly brief | about $0.02 each | Yelp runs (sample: $0.016) |
| Reply draft | $0.0052 each | 10 Green Eggs Café reviews |
| Sentences per review | 8.8 | 800 real Yelp reviews from two restaurants |
| Labeling speed | about 45 s per 100 sentences, one batch at a time | Yelp runs |

**This corrects the Phase 2 estimate.** The synthetic sample has 2.4 sentences per review, so Phase 2 assumed 480 sentences for 200 reviews and arrived at $0.52 a month. Real Yelp reviews are almost four times longer. The same 200 reviews come to 1,758 sentences and $2.84 a month with replies. That is still under 10% of the price.

## Cost per restaurant per month

The table assumes 4.33 weekly briefs a month and a reply drafted for every review, which is an upper bound since owners usually reply to some reviews only.

| Restaurant | Reviews per month | Sentences | Labeling | Briefs | Replies | **Total** | Gross margin at $29 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Small | 30 | 264 | $0.26 | $0.09 | $0.16 | **$0.50** | 98% |
| Typical | 100 | 879 | $0.86 | $0.09 | $0.52 | **$1.46** | 95% |
| Busy | 200 | 1,758 | $1.71 | $0.09 | $1.04 | **$2.84** | 90% |

A new customer's history is labeled once at signup: 400 past reviews cost about $3.50 (measured on Osteria and Green Eggs Café). That is less than one month's margin.

## Scaling to more restaurants

The cost per restaurant stays flat as customers are added: each restaurant's sentences are labeled independently, and nothing is shared or retrained. The table assumes typical restaurants (100 reviews a month).

| Restaurants | API cost per month | Revenue at $29 | Labeling time per day, one batch at a time |
| --- | --- | --- | --- |
| 1 | $1.46 | $29 | under 1 minute |
| 100 | $146 | $2,900 | about 22 minutes |
| 1,000 | $1,464 | $29,000 | about 3.6 hours |

At 1,000 restaurants, labeling one batch at a time still finishes within a day. Running 8 batches in parallel brings it under 30 minutes. Every batch is independent, so this needs no code change beyond a worker pool. Because the brief is weekly, nothing has to happen in real time. The work can run overnight, which also makes it a fit for Anthropic's Message Batches API (asynchronous, billed at a discount). We have not tested that yet.

What does not scale for free: review collection (Yelp and Google API access and their terms, which are out of scope), API rate limits at 1,000+ restaurants, and support.

## Why caching matters

`store.py` caches every label by model, prompt and sentence. A sentence is paid for once, no matter how often the restaurant is re-analyzed.

- **Measured:** re-running Osteria with a different window cost $0.02, for the brief only. The first run cost $3.74.
- **Weekly re-analysis:** a brief compares the last 13 weeks with the 13 before them. Without the cache, every weekly run would re-label the whole window, about 13 times the labeling work. For a typical restaurant that is **$11.75 a month instead of $1.46**, and the gross margin falls from 95% to 60%.
- **Prompt changes are safe:** the cache key includes a hash of the prompt. Editing the prompt re-labels on the next run instead of mixing old and new labels.

## Owner-side value

The cost case only matters if the brief saves the owner something. The Phase 1 target is a five-minute weekly read in place of scanning every review. On the real restaurants, the brief reduced 14–16 reviews (about 120–140 sentences) per quarter to three ranked problems, each with a quoted review and one concrete check. One example is Green Eggs Café's service complaints rising from 13 to 20: "Of course they didn't have our complete order!" We have not measured owner time saved with real owners. That needs a pilot, listed as future work.
