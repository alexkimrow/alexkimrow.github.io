---
title: "한줄사주 / Sangdam Saju"
summary: "Short AI answers to questions about Korean saju (사주팔자). Includes Stripe test-mode checkout for question packs."
project_index: "03"
cover: "四柱"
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

## What it does

A chart engine computes the saju chart, and OpenAI generates a short answer grounded in that chart. Users can sign in with Google or Kakao. The app includes Stripe test-mode checkout for question packs.
