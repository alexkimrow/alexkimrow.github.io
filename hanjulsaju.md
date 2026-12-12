---
title: "한줄사주 / Sangdam Saju"
summary: "Short AI answers to questions about Korean saju (사주팔자). Includes Stripe test-mode checkout for question packs."
project_index: "03"
thumbnail: "/images/projects/hanjulsaju.png"
thumb_alt: "Sangdam Saju landing page with an illustrated cat holding a mug, a question button, and a sample reading prompt"
stack:
  - Next.js
  - pnpm monorepo
  - Auth.js
  - OpenAI
  - DynamoDB
  - Stripe
live:
  - label: Web
    url: https://hanjulsaju.vercel.app
---

<figure class="detail-hero" markdown="0">
  <img src="{{ page.thumbnail | relative_url }}" alt="{{ page.thumb_alt | escape }}" width="1280" height="800" decoding="async">
</figure>

## What it does

A chart engine computes the saju chart, and OpenAI generates a short answer grounded in that chart. Users can sign in with Google or Kakao. The app includes Stripe test-mode checkout for question packs.
