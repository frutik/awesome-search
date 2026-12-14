---
title: "How Decision Models Are Trained"
type: article
tags: [article, llm, calibration, fine-tuning, structured-output, model-training]
source: "https://www.linkedin.com/pulse/how-decision-models-aretrained-ritvik-rastogi-dpzac/"
author:
  - "[[Ritvik Rastogi]]"
published: 2026-12-14
created: 2026-12-14
concepts:
  - "[[System One Model]]"
  - "[[Temperature Scaling]]"
  - "[[Expected Calibration Error]]"
  - "[[LoRA]]"
  - "[[Knowledge Distillation]]"
  - "[[Calibrated Relevance Probability]]"
  - "[[LLM as Judge]]"
  - "[[Reinforcement Learning for Calibrated Decisions]]"
topics:
  - "[[Search Evaluation]]"
---

# How Decision Models Are Trained

[[Ritvik Rastogi]]'s walkthrough of the smallest workable recipe for a **decision model**: an LLM
that answers typed questions about a piece of text by returning a probability for every allowed
option in one forward pass, without generating any tokens. The article sets this against
prompting a chat model for a judgement and parsing its reply.

The recipe keeps the LLM itself unchanged and treats its next-token prediction *as* the decision.
Its three question types — noul (yes/no), choice and score — match the Noul, Choice and Score
types of [[Jev]], a [[System One Model]]; the article itself names no product or model.

---

## The Recipe

**1. Inputs and outputs.** A decision model takes a *state* (the text) and a set of typed
questions, each with a closed option set. Downstream code uses the probabilities through
thresholds — for example, route to a human when P(true) > 0.3.

**2. Next-token prediction as the readout.** Each option is labelled with a single-token code
(A, B, C, …). After an `ANSWER:` marker, the model's logits at exactly those code tokens are read
and softmaxed over the codes alone. No parameters are added. Batches with different option counts
are padded to the largest K, with unused slots masked to −1e4.

**3. Objective.** Soft cross-entropy between a gold distribution and the predicted one, averaged
over the questions in a batch. The gold labels may be soft: a teacher model's answers averaged
over three samples (a form of [[Knowledge Distillation]]), or the spread of human annotator labels.

**4. Optimisation.** Frozen backbone with [[LoRA]] adapters on every attention and MLP projection;
AdamW with linear warm-up and cosine decay; gradient clipping; bf16 autocast for the backbone with
the readout in fp32; gradient checkpointing.

**5. Calibration.** After training, fit a single [[Temperature Scaling|temperature]] *T* on
held-out calibration data, optimising log *T* with L-BFGS. Accuracy is untouched because the
argmax does not move.

**6. Measurement.** Calibration is reported as [[Expected Calibration Error]] with 15 equal-width
bins, following Guo et al.

## Worked Numbers

The ECE section builds intuition in three steps:

| Example | Setup | Result |
|---|---|---|
| Weather forecaster | 25 days of 90% / 70% / 60% forecasts | ECE 0.16 |
| Hand-worked | 10 made-up questions, 15 equal-width bins | ECE 0.14 |
| Simulation | 5,000 calibration + 20,000 test questions, true temperature 2 | fitted T = 2.01; ECE 0.172 → 0.008 |

In the simulation, overshooting to T = 4 pushed ECE back up to 0.144, while accuracy stayed at
57.3% throughout — the clearest illustration in the piece that temperature changes confidence,
not decisions, and that it can be mis-set in either direction.

## Pitfalls Named

- Option codes that are not single tokens, including leading-space variants (`" A"` vs `"A"`)
- Reading logits at the wrong position
- Forgetting to mask padded options
- Splitting the data by prompt rather than by example
- Fitting *T* on training or test data instead of a held-out calibration set
- Choosing decision thresholds before calibrating

## Why It Matters for Search

The article does not frame itself around search, but relevance judging, reranking and query
classification are closed-option decisions of the same shape — see [[LLM as Judge]],
[[Bag of Decisions]] and [[Calibrated Relevance Probability]]. Its closing summary presents the
recipe as a replacement for parse-based judgements, needing labelled examples, a [[LoRA]] run and
one fitted temperature. That puts a calibrated decision model within reach of a team with its own
labels, alongside products such as [[Jev]] whose training method
([[Reinforcement Learning for Calibrated Decisions|RLCD]]) is unpublished.

## Related Concepts

- [[System One Model]] — the model shape being trained
- [[Temperature Scaling]] — the post-hoc calibration step
- [[Expected Calibration Error]] — how calibration is measured
- [[LoRA]] — the adaptation method
- [[Knowledge Distillation]] — teacher-averaged soft labels
- [[Reinforcement Learning for Calibrated Decisions]] — the alternative, unpublished route to calibration

## Related Articles

- [[Introducing System One Models & Jev]] — a commercial model with the same question types
- [[JEV vs LLM - Your Software Doesn't Want a Conversation It Wants a Decision]] — the case against parse-based judgements

## People

- [[Ritvik Rastogi]]
