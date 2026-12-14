---
type: concept
title: "Temperature Scaling"
aliases: ["temperature scaling", "temperature calibration", "post-hoc temperature scaling"]
tags:
  - concept
  - calibration
  - llm
  - model-training
created: 2026-12-14
---

# Temperature Scaling

## Definition

**Temperature scaling** is a post-hoc calibration method: after a model is trained, divide its
logits by a single scalar *T* before the softmax, and fit *T* on held-out data so that the
resulting probabilities match observed frequencies. *T* > 1 softens overconfident predictions;
*T* < 1 sharpens underconfident ones. Because one scalar rescales every logit equally, the argmax
never changes — accuracy is untouched and only the confidence moves.

It is associated with Guo, Pleiss, Sun and Weinberger, *On Calibration of Modern Neural Networks*
(ICML 2017), the same paper that popularised [[Expected Calibration Error]] for measuring the
problem it fixes.

---

## In a Decision Model

[[How Decision Models Are Trained]] ([[Ritvik Rastogi]]) uses it as the last step of a
[[System One Model|decision-model]] recipe: train with soft cross-entropy and [[LoRA]], then fit
one *T* on a held-out calibration set, optimising log *T* with L-BFGS.

Its simulation shows both the benefit and the failure mode. With a true temperature of 2, the
fitted value was 2.01 and ECE fell from 0.172 to 0.008 on 20,000 test questions; forcing T = 4
drove ECE back up to 0.144. Accuracy stayed at 57.3% in every case.

## Cautions

- **Fit it on a dedicated split.** Fitting *T* on training or test data is one of the named
  pitfalls — the first overstates confidence, the second leaks the evaluation.
- **Calibrate before thresholding.** Any decision threshold (e.g. "escalate if P(true) > 0.3") is
  only meaningful once *T* is fixed; set thresholds afterwards.
- **One scalar fixes one kind of error.** It corrects a uniform over- or under-confidence; it
  cannot fix a model that is overconfident in one range and underconfident in another, and like
  every calibration, it holds only on the distribution it was fitted on — see
  [[Out-of-Time Validation]].

## Related Concepts

- [[Expected Calibration Error]] — the measurement it is tuned against
- [[Brier Score]] — a companion calibration-sensitive metric
- [[Calibrated Relevance Probability]] — the property it delivers for relevance judgments
- [[Reinforcement Learning for Calibrated Decisions]] — calibration pursued in training rather than after it
- [[System One Model]] — the model shape where it is used as a final step

## Related Articles

- [[How Decision Models Are Trained]] — [[Ritvik Rastogi]]; temperature scaling as the final step of a decision-model recipe
