---
title: "PocketWallet"
summary: "Mobile-first spending wallets with rolling monthly balances."
project_index: "05"
thumbnail: "/images/projects/pocketwallet.png"
thumb_alt: "Grocery spending details alongside monthly wallet dashboards in dark and light themes"
stack:
  - Vite
  - Firestore
  - FastAPI
  - PostgreSQL
  - Plaid
---

<figure class="detail-hero" markdown="0">
  <img src="{{ page.thumbnail | relative_url }}" alt="{{ page.thumb_alt | escape }}" width="1280" height="800" decoding="async">
</figure>

## What it does

The browser demo tracks spending in wallets with rolling monthly balances. Signed-in wallet profiles can sync to Firestore. When enabled, the Banks screen imports transactions through an authenticated backend.
