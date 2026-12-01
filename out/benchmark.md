# Benchmark results

25 questions · generator = MODEL_STRONG (`openai/gpt-oss-120b`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 0 / 0 · fast 0 / 0

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 22% | 0% | 3.21 | 1.0 | 115 / 374 | 0.0000 | 0 |
| flat | 78% | 93% | 9.51 | 1.0 | 1068 / 234 | 0.0000 | 0 |
| agentic | 74% | 88% | 10.73 | 2.0 | 1690 / 390 | 0.0000 | 1 |
| wiki | 34% | 41% | 15.49 | 1.0 | 1992 / 257 | 0.0000 | 0 |
| graph | 66% | 78% | 16.57 | 1.0 | 1875 / 220 | 0.0000 | 0 |
| hybrid | 70% | 85% | 29.07 | 0.9 | 1822 / 205 | 0.0000 | 3 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 0% | 75% | 50% | 25% | 50% | 50% |
| conflict (n=1) | 0% | 0% | 50% | 0% | 50% | 50% |
| cross_component (n=3) | 33% | 67% | 67% | 33% | 33% | 50% |
| multi_hop (n=4) | 50% | 100% | 75% | 25% | 88% | 62% |
| single_hop (n=13) | 19% | 77% | 77% | 38% | 73% | 77% |
| unanswerable (n=2) | 0% | 100% | 100% | 50% | 50% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 127 | 173728 / 121411 | 1940.2 | 0.0 |
| graph | 101 | 116379 / 146018 | 1804.7 | 0.0 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q03 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q04 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q05 | single_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q06 | multi_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.0 | 0.5 | 0.0 | 0.5 | 0.0 | 0.0 |
| q08 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.0 | 0.5 | 0.5 | 0.0 | 0.0 | 0.5 |
| q10 | cross_component | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q11 | conflict | 0.0 | 0.0 | 0.5 | 0.0 | 0.5 | 0.5 |
| q12 | single_hop | 0.0 | 0.5 | 0.0 | 0.0 | 0.5 | 0.0 |
| q13 | single_hop | 0.0 | 0.5 | 0.0 | 1.0 | 0.0 | 1.0 |
| q14 | cross_component | 0.0 | 0.5 | 0.5 | 1.0 | 0.0 | 0.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q16 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 0.0 |
| q17 | multi_hop | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 0.0 |
| q18 | multi_hop | 0.0 | 1.0 | 0.0 | 0.0 | 0.5 | 0.5 |
| q19 | single_hop | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 |
| q21 | aggregation | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q23 | multi_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q24 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 0.0 | 0.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
