---
date: 2026-12-11
type: project
format: image
topic: CNN vs ViT under distribution shift
linkedin: https://www.linkedin.com/feed/update/urn:li:share:7537081145612718080
media: image.png
---

I trained a CNN and a Vision Transformer on the same data. Then I changed the microscope.

In my latest deep learning project I wanted to answer a practical question: when the input data shifts, do our models at least *know* they are wrong?

Setup: ResNet-18 vs a small ViT, both trained from scratch on CIFAR-10, tested on 75 corrupted test sets (CIFAR-10-C), SVHN, and a real medical shift: white blood cell images taken with a different microscope. On top, 5 uncertainty methods: softmax, temperature scaling, MC dropout, deep ensembles and test-time augmentation.

Three things I learned:

1️⃣ A single temperature parameter cut calibration error by ~85% for both models. Almost free, always worth doing.
2️⃣ CNN and ViT fail on different things: the ViT shrugs off noise and pixelation, the CNN handles fog, contrast and brightness better.
3️⃣ On the new microscope, ViT accuracy dropped from 90% to 18%, and it was *more* confident on its mistakes than on its correct answers. None of the 5 methods flagged it.

Takeaway: corruption benchmarks are not enough. In production you need to monitor the input distribution, not just the model's confidence.

What would you try to detect a shift like this?

#DeepLearning #MachineLearning #ComputerVision #UncertaintyQuantification #VisionTransformer #MedicalAI
