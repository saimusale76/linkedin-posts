---
date: 2027-01-01
type: ai-news
format: text
topic: Qwen-Image-3.5 keeps images consistent across long edit chains
linkedin: https://www.linkedin.com/feed/update/urn:li:share:7544704073124478976
buffer: 6b3754d61ce30ac4b7e4fbd5
media: none
---

AI image editors usually fall apart after a few rounds of changes. Alibaba says its new model doesn't.

Alibaba's Qwen team released Qwen-Image-3.5 this week. It makes images from text and edits them one prompt at a time, trying to keep everything you didn't ask to change exactly the same.

→ Alibaba claims details stay intact across more than 100 edits in a row (no independent tests yet)
→ It can output images with transparent backgrounds directly, so no separate background-removal step
→ You can give it up to 10 reference images per request
→ API only, with no downloadable weights; about $0.012 per 1K-resolution image

My take: if you build apps or portfolio projects with AI images (product mockups, game sprites, thumbnails), the hard part is consistency, not pretty pictures. Before trusting any model for that, run your own test: make 20 small edits to one image and check what drifted. That simple test is a nice mini project too.

What would you build with it: mockups, game art or thumbnails?

Sources: Qwen's announcement, The Decoder, Analytics India Magazine.

#AI #GenerativeAI #Developers #ComputerVision #BuildInPublic
