---
date: 2026-12-26
type: project
format: carousel
topic: Selective prediction under distribution shift
linkedin: published via Buffer 26 Dec 2026 10:48 Rome (Buffer post 6b32b1134c2629b93775aaff); direct link not recorded
media: carousel.pdf (the prepared carousel; whether it was attached on LinkedIn is not confirmed)
---

Last Wednesday I showed that letting a model skip the 20% of inputs it's least sure about cut its errors 7x.

Then I tested it where it actually matters: on data that doesn't look like the training set.

→ Clean data: error 6.4% → 0.9%
→ Noise, blur and fog: error 28.1% → 21.0%
→ A new microscope: the ViT got worse when it abstained, 17.8% → 11.1% accuracy

That last one is the dangerous case. The model was most confident exactly on the images it got wrong, so "only answer when you're sure" kept its worst answers and threw away its best.

The carousel walks through all of it: how selective prediction works, which confidence score ranks errors best (and what it costs per image), and what I'd check before shipping it.

My takeaway: abstention is a great tool, but test it on shifted data, and pair it with a check on the inputs themselves.

Where have you seen confidence scores fail in production? 👇

#DeepLearning #MachineLearning #UncertaintyQuantification #DistributionShift #ComputerVision #MLOps
