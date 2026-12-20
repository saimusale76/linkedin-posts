---
date: 2026-12-20
type: ai-news
format: text
topic: Mistral 5 Nano and Flash, open weights with a licence catch
linkedin: https://www.linkedin.com/feed/update/urn:li:share:7540355581581119488
media: none
---

A 95B-parameter model that runs on one GPU. The trick is in the word "active".

Mistral released previews of Mistral 5 Nano and Flash this week, open-weight models pretrained together with Nvidia.

→ Nano: 95B parameters, 7B active per token, runs on a single Hopper GPU
→ Flash: 422B parameters, 24B active
→ Flash scores 40.4 on the Artificial Analysis Intelligence Index, close to DeepSeek's newest model (40.6)
→ API: $0.21 / $0.60 per million input / output tokens for Flash, Nano at half

Two takeaways for anyone choosing a model.

First, mixture-of-experts changes the maths. You still need memory for all the weights, but each token only pays for the active ones. Compare models on both numbers, not just the headline size.

Second, "open weights" isn't automatically "free to use". The licence is a modified MIT that is free for everyone except model hosters and big companies. Read it before you build a product on top.

Open-weight models are catching up fast. Which one are you running locally right now?

Sources:
Mistral: https://mistral.ai/news/mistral-5/
The Next Web: https://thenextweb.com/news/mistral-5-nano-flash-open-weight-nvidia

#AI #LLM #OpenSource #MachineLearning #GenerativeAI
