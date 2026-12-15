# Same results, different winner

*How the ideal list behind NDCG decides which search engine wins.*

*Last updated: 2026-12-14*

NDCG is a ratio. On top is the list we showed. Underneath is the best list we could have shown, called the ideal list.

Most conversations about NDCG are about the top half: which products were judged, how they were graded, how much weight each position gets. The bottom half usually gets less attention.

It deserves more. Without moving a single product, I can make the same two search engines swap places just by changing the ideal list.

## Two engines, one query

A shopper searches for waterproof hiking boots. An LLM grades the first three products from each engine on a 0–4 scale: 4 is an exact match, 3 a strong alternative, 2 a partial match, 1 marginally useful, 0 irrelevant.

| Position | Engine A | Engine B |
|---|---|---|
| First | Waterproof hiking shoe (3) | Water-resistant hiking boot (2) |
| Second | Waterproof hiking boot (4) | Water-resistant walking shoe (2) |
| Third | Rain jacket (0) | Waterproofing spray (1) |

These are hypothetical examples. Scores are NDCG@3, the version that gives a grade of 4 fifteen points and a grade of 1 one point, on a percentage scale.

Engine A found the best product but put it second, and its third result is useless. Engine B found nothing better than a partial match, but it ordered what it found perfectly.

Which engine is better? That depends on what we compare them with.

## Three ideal lists

| Ideal list | Engine A | Engine B | Winner |
|---|---:|---:|---|
| Ideal from own results | 85% | 100% | B |
| Ideal from shared pool | 79% | 26% | A |
| Ideal from top of scale | 52% | 17% | A |

Nothing changed between the rows except the ideal list.

**Ideal from own results.** Each engine is compared with its own results, re-sorted by grade. Engine B already had them in the best order, so it scores 100%. Engine A loses points only because the boot should have come before the shoe.

This version answers one question: *did the engine order what it found?* It can't tell you whether the engine found the right things. An engine that returns three irrelevant products, all graded 0, has no best order to miss.

**Ideal from shared pool.** Both engines are compared with the best three products either of them found: the boot (4), the shoe (3) and a partial match (2). Now Engine B is measured against products it never showed, and it drops to 26%.

This version answers a different question: *how close did the engine get to the best products we know about?* The words "we know about" matter, and I'll come back to them.

**Ideal from top of scale.** Each engine is compared with an imaginary list of three exact matches. Nobody needs to have found them. This is close in spirit to XDCG, though the position weights differ, so the numbers don't match.

This version asks: *how good were the results, regardless of what was available?*

None of the three is wrong. They answer different questions, and a dashboard showing "NDCG" usually doesn't say which one it is answering.

## The shared pool moves

The shared pool has a catch. It contains only the products somebody judged.

Suppose next week a third engine finds a second waterproof boot, and the judge gives it a 4. Engine B's results from this week haven't changed, but its score against the new pool falls from 26% to 19%.

That isn't a bug. We learned something about what was possible. But it means a score from last month and a score from today aren't comparable unless they were computed against the same pool.

It also means the score depends on who else was in the experiment. Engine B looks worse next to a strong rival than next to a weak one, even if you never planned to ship the rival.

When I compare engines, I freeze the pool for that comparison and rescore every run against it, including old ones.

## The top of the scale isn't always reachable

Now imagine someone pastes a barcode into the search box. There's exactly one right product, and the engine puts it first.

| Ideal list | Barcode search, exact match first |
|---|---:|
| Ideal from own results | 100% |
| Ideal from shared pool | 100% |
| Ideal from top of scale | 47% |

The engine did everything it could. The top-of-scale ideal still asks for three exact matches that don't exist.

That becomes a problem when you average. Put the barcode query next to Engine B's hiking boots and the averages look like this:

| Ideal list | Barcode | Hiking boots (B) | Average |
|---|---:|---:|---:|
| Ideal from own results | 100% | 100% | 100% |
| Ideal from shared pool | 100% | 26% | 63% |
| Ideal from top of scale | 47% | 17% | 32% |

With the top-of-scale ideal, the barcode query drags the average down for a reason the engine can't fix. If your traffic has a lot of known-item searches, I'd report them separately.

## The grades matter too

The ideal list isn't the only quiet choice. Here's Engine B against the shared pool again, scored two ways.

| How grades become points | Engine B, shared pool |
|---|---:|
| Exponential: a 4 is worth 15 points, a 2 is worth 3 | 26% |
| Linear: a 4 is worth 4 points, a 2 is worth 2 | 55% |

Same products, same grades, same ideal list. The exponential version punishes Engine B much harder for missing the exact match.

Neither is wrong. Exponential gain says one exact match is worth far more than several partial ones. Linear gain says partial matches still count. Pick the one that matches how your shoppers behave, and write it down.

## What I'd check before trusting an NDCG number

The two tools I checked both use a shared pool: every rating stored for the query, not just the results the engine returned. That's true of Microsoft's [Azure AI Evaluation SDK](https://github.com/Azure/azure-sdk-for-python/blob/e4d87b568f1f7fde5dde2ee6766c3af65a3db4eb/sdk/evaluation/azure-ai-evaluation/azure/ai/evaluation/_evaluators/_document_retrieval/_document_retrieval.py) and of [Quepid](https://github.com/o19s/quepid/blob/903c8d62f62fe8197576adcac3074603678192e5/db/scorers/ndcg%4010.js).

So where does the own-results ideal come from? From the judgments. If the only products ever rated for a query are the ones a single engine returned, the shared pool *is* that engine's results. Judge each run separately and you get the own-results ideal without choosing it.

One more detail from Quepid's code. Its `ndcg@10` scorer stops the top half at ten results but builds the ideal from every rated product. Once a query has more than ten rated products, even a perfect top ten scores below 100%. The `ndcg_cut@10` scorer cuts both halves at ten. Same name on the dashboard, different number.

1. **Which ideal list?** Own results, a shared pool, or the top of the scale. If nobody knows, the number can't be compared with anything.
2. **If it's a pool, which pool?** Which engines and which judgment rounds contributed. Two runs scored against different pools aren't comparable.
3. **How are unjudged results counted?** Usually as 0. If the pool grew but older results weren't judged, a good list can look terrible.
4. **How do grades become points?** Exponential or linear. In the example above, that alone moves Engine B from 26% to 55%.
5. **What kind of query is it?** One right answer, or a shopper who wants a choice.

When someone tells me an engine scored 100% NDCG, my first question is no longer whether the result is good. It's: *100% of what?*
