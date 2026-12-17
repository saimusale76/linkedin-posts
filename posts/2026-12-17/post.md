---
date: 2026-12-17
type: ai-news
format: text
topic: Gemini Decision 2 and "calibrated" probabilities
linkedin: https://www.linkedin.com/feed/update/urn:li:share:7539238464400166914
media: none
---

Google just shipped an AI model that doesn't write answers. It returns probabilities.

Gemini Decision 2 (announced this week) takes text, images, audio, video or PDFs and answers predefined questions (yes/no, multiple choice, rubric scores) with a probability, in one step instead of generating tokens.

Reported numbers:
→ 120–170 ms end-to-end latency
→ $0.10 per million input tokens, no output cost
→ 79 on the Artificial Analysis Decision Index, 13 points above Decision 1

Google calls the scores "calibrated". That's the word I'd check first.

Yesterday I wrote about calibration: a model that says "80% sure" should be right about 80% of the time. In my own experiments, uncalibrated networks were off by up to 9 points, and they got far more overconfident once the input data shifted.

So if you plug a decision model into routing, ranking or moderation thresholds, run a quick reliability check on a labelled sample of your own data before you trust a 0.8 to mean 80%.

Would you swap a prompted LLM for a decision model on yes/no tasks?

Sources:
Analytics India Magazine: https://analyticsindiamag.com/ai-news/google-launches-gemini-decision-2-with-just-120ms-latency
Google, Gemini Decisions API launch: https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/
Simon Willison's hands-on: https://simonwillison.net/2026/Nov/11/gemini-decisions-api/

#AI #MachineLearning #GenerativeAI #ModelCalibration #LLM
