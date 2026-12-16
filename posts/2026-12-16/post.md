---
date: 2026-12-16
type: project
format: image
topic: Temperature scaling for calibration
linkedin: https://www.linkedin.com/feed/update/urn:li:share:7538904464448028672
media: image.png
---

The cheapest fix in my last deep learning project was a single number.

Neural networks are often overconfident: they say "95% sure" when they're right far less often. That gap is called calibration error (ECE).

I measured it for a ResNet-18 and a Vision Transformer trained on CIFAR-10, then compared 5 ways to fix it.

The winner wasn't the expensive one:
→ ResNet-18: ECE 0.044 → 0.007
→ ViT: ECE 0.092 → 0.012

That's temperature scaling: divide the logits by one learned value T (2.39 and 1.90 here), fitted on a validation set after training. Accuracy doesn't change, inference cost doesn't change, and it beat a 3-model deep ensemble on calibration.

MC dropout applied only at the head barely moved the needle.

If you ship a classifier and use its confidence for anything (thresholds, alerts, human review), fitting a temperature is the first thing I'd do.

Saturday I'll share where this breaks down: under real distribution shift.

#DeepLearning #MachineLearning #ModelCalibration #UncertaintyQuantification #ComputerVision
