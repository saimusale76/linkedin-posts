---
date: 2026-12-29
type: project
format: image
topic: Uncertainty methods, cost vs quality
linkedin: https://www.linkedin.com/feed/update/urn:li:share:7543650687830630401
buffer: 6b33a4193dd7e557e419d8f4
media: image.png (prepared image; attachment on LinkedIn not confirmed)
---

The most expensive uncertainty method in my deep learning project was the least useful.

I compared 5 ways of getting calibrated confidence from a ResNet-18 and a Vision Transformer, then tested them on 75 corrupted versions of CIFAR-10 (noise, blur, fog, JPEG and more).

Calibration error (ECE, lower is better), ResNet-18 / ViT:
→ Softmax, 1 pass: 0.211 / 0.199
→ Temperature scaling, 1 pass: 0.106 / 0.087
→ Deep ensemble, 3 passes: 0.131 / 0.106
→ Test-time augmentation, 8 passes: 0.142 / 0.120
→ MC dropout, 10 passes: 0.209 / 0.197

MC dropout used 10x the compute and ended up almost exactly where plain softmax was. A single learned temperature halved the error for free.

The deep ensemble was still worth it for something else: about +2 points of accuracy under corruption. So the choice depends on what you need, not on which method sounds most sophisticated.

My rule of thumb now: always fit a temperature, add an ensemble if you can afford 3x, and measure before paying for anything else.

Which uncertainty method do you actually use in production?

#DeepLearning #MachineLearning #UncertaintyQuantification #ModelCalibration #MLOps #ComputerVision
