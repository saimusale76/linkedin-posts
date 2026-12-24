---
date: 2026-12-24
type: ai-news
format: text
topic: Google DeepMind's security oversight agent for AI agents
linkedin: https://www.linkedin.com/feed/update/urn:li:share:7541805177021030400
media: none
---

Google DeepMind put a second agent between its AI agents and the actions they take. Its job is to say "wait".

The oversight agent checks each action before it runs. It combines rule-based code with AI reasoning, and the AI part only kicks in when the rules aren't enough.

→ In Gray Swan red-teaming on a Gemini 3.8 Flash agent, attack success fell from 0.999% to 0.445% on top of existing defenses
→ 30M+ tool calls over a 7-day internal deployment; 65.5% handled without calling an LLM
→ Only 1.43% were flagged for review
→ Median latency under 1 ms

This is the same pattern as yesterday's post on selective prediction: handle the confident majority automatically and send a small, risky slice to a closer check. In my experiments, deferring the least confident 20% cut ResNet-18's error from 6.4% to 0.9%.

Cheap checks first, expensive judgment only where it's needed. That's how you make safety affordable at scale.

Where else would a "flag 1% for review" layer pay for itself?

Sources:
Google: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/security-oversight-ai-agents/
Help Net Security: https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/

#AI #AIAgents #AISafety #MachineLearning #Cybersecurity
