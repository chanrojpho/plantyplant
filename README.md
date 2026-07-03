# Planty Plant — 3D Botanical Mist Website

A cinematic, scroll-driven 3D website to sell the Planty Plant spray.
Design reference: [House of Suntory — Yamazaki](https://house.suntory.com/yamazaki-whisky)
(dark, chapter-based storytelling, serif typography, slow camera).

**One file, no build step:** everything lives in `index.html` (Three.js loaded from CDN).
To view: double-click `index.html` (needs internet for Three.js + fonts).

## Structure (chapters)

| # | Chapter | 3D camera |
|---|---------|-----------|
| 00 | Prologue (hero) | Bottle front, drag to rotate |
| 01 | Origin (ingredients) | Low glide through the plants |
| 02 | The Craft (benefits) | High contemplative angle |
| 03 | The Ritual (how to use) | Nozzle close-up + spray mist bursts |
| 04 | The Collection (buy) | Slow pull-back |

Features: TH/EN toggle (persisted), cart drawer (persisted), checkout modal,
chapter rail navigation, film grain + vignette, mobile-tuned particle counts.

## Config — top of the `<script type="module">` block in index.html

```js
const PRICE        = 290;   // ฿ per bottle  ← PLACEHOLDER, set real price
const PAYMENT_LINK = '';    // paste Stripe Payment Link / Omise link → enables "Pay online"
const LINE_OA_ID   = '';    // e.g. '@plantyplant' → enables "Order via LINE" with prefilled order
```

While `PAYMENT_LINK` is empty the Pay button is disabled and a notice shows.
While `LINE_OA_ID` is empty the LINE button is hidden.

## ⚠️ Unconfirmed assumptions (check with owner)

- **The spray is assumed to be a plant-care spray** (leaf shine / natural pest repellent)
  based on the name — all copy is written for that. If it's actually a room/body/herbal
  spray, the copy in the `I18N` object needs rewriting.
- Price ฿290, size 250 ml, ingredient list (neem/citronella) — all **placeholder copy**.
- One product only, no real photos — the bottle is a stylized 3D model with a
  canvas-drawn label.

## Deploy (same pattern as paymentautomation)

1. Create a GitHub repo (e.g. `plantyplant`), push this folder.
2. Repo Settings → Pages → deploy from `main` branch root.
3. Site appears at `https://<user>.github.io/plantyplant/`.
