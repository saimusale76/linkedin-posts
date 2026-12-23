---
date: 2026-12-23
type: project
format: image
topic: Selective prediction (answer 80%, defer the rest)
linkedin: https://www.linkedin.com/feed/update/urn:li:share:7541442774227656704
media: image.png
---

What if a model could say "I'm not sure, please check this one"?

I tested exactly that on a ResNet-18 and a Vision Transformer trained on CIFAR-10. The idea is called selective prediction: rank every input by the model's confidence, answer the top 80%, and hand the rest to a human.

The results surprised me:
→ ResNet-18: error rate 6.4% → 0.9%
→ ViT: error rate 17.2% → 9.2%

Most mistakes sit in the small slice the model is least sure about. Skip that slice and the error rate collapses.

Which confidence score you use matters too. A 3-model deep ensemble ranked errors best (0.55% error at 80% coverage for ResNet-18), while MC dropout on the head was no better than plain softmax.

Why this matters in practice: in medical imaging, fraud detection or content moderation, "answer 80% automatically and route 20% to an expert" is often far more valuable than squeezing out another point of accuracy.

Would you rather have a model that's right 94% of the time, or one that's right 99% of the time on the cases it chooses to answer?

#DeepLearning #MachineLearning #UncertaintyQuantification #ComputerVision #MLOps #HumanInTheLoop
