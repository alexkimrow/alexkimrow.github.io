---
title: "FGH App"
summary: "Korean-first mobile and web platform for Full Gospel Church of Houston."
project_index: "01"
thumbnail: "/images/projects/fgh.png"
thumb_alt: "Three church app screens showing sermon videos, the home page, and worship times"
stack:
  - Expo SDK 54
  - React Native
  - TypeScript
  - Supabase
  - Next.js
live:
  - label: App Store
    url: https://apps.apple.com/us/app/full-gospel-church-of-houston/id6774800272
  - label: Web
    url: https://fgh-web.onrender.com
---

<figure class="detail-hero" markdown="0">
  <img src="{{ page.thumbnail | relative_url }}" alt="{{ page.thumb_alt | escape }}" width="1280" height="800" decoding="async">
</figure>

## What it does

The app brings sermons, worship, weekly bulletins, and church life into five tabs: Sermons, Worship, Bulletin, MY, and Menu. A Next.js website shares bulletin data with the mobile app. Church admins can upload bulletins from the web dashboard.
