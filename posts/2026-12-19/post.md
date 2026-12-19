---
date: 2026-12-19
type: project
format: carousel
topic: CNN vs ViT under distribution shift (full story)
linkedin: https://www.linkedin.com/feed/update/urn:li:ugcPost:7539959472631205889
media: carousel.pdf
---

Last week I shared one number: a Vision Transformer that dropped from 90% to 18% accuracy when the microscope changed.

Here's the full story in 7 slides, including the part that surprised me most.

I compared a ResNet-18 and a ViT on 75 corrupted test sets, an out-of-distribution dataset and a real medical shift, then tested 5 ways of measuring uncertainty on top: softmax, temperature scaling, MC dropout, deep ensembles and test-time augmentation.

What's inside:
→ Why one learned parameter fixes most calibration error
→ Which corruptions break CNNs vs Transformers (they're almost opposites)
→ Why the ViT was more confident on its mistakes than on its correct answers
→ 4 takeaways I'd give any team shipping a vision model

The one I keep coming back to: benchmarks like CIFAR-10-C didn't predict the real-world failure. Monitoring the input data matters as much as monitoring the model.

Swipe through 👇 and tell me: how would you detect a shift like this before it hits production?

#DeepLearning #ComputerVision #MachineLearning #UncertaintyQuantification #VisionTransformer #MLOps
