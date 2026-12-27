# (EN) Cheojeogadang Data Transparency & Affiliate Disclosure

Source site: https://cheojeogadang.kr/

> Note: this guide was written from the 2026-12-24 17:02 KST (round 3) snapshot. For the latest 2026-12-27 10:59 KST measurements (price re-check recovery: `updated_at` and `generated_at` 2026-12-27 10:48:48 KST; 1,987 items; 1,425 of 1,684 Coupang items re-checked, 259 kept; 535 record lows; 143 drops; 234 rises; 118 expired deals) see `data/facts-20261227-r6.json`, `README.md` and `faq.md`.

> Reference time: snapshot measured **2026-12-24 17:02 KST** from `https://cheojeogadang.kr/data.json`. Coupang `updated_at` is **2026-12-22 16:04:51 KST** and `generated_at` is **2026-12-24 15:51:19 KST** (47 hours 46 minutes apart). Prices are **not real-time**.

Cheojeogadang (최저가당) is an independent, personal static website hosted on GitHub Pages. It is not an official service of Coupang, Naver, AliExpress, Toss Shopping or Ohou. This page explains what the published data does and does not claim, and how affiliate links work.

## 1. What the site publishes

- Home (1,846 items across 5 malls): https://cheojeogadang.kr/
- Machine-readable data: https://cheojeogadang.kr/data.json — `schema_version` 1, `site` "최저가당", `updated_at`, `generated_at`, `summary`, `categories`, `subcategories`, `items` (Coupang), and arrays `naver`, `ali`, `toss`, `ohou`.
- LLM summaries: https://cheojeogadang.kr/llms.txt · https://cheojeogadang.kr/llms-full.txt
- Sitemap: https://cheojeogadang.kr/sitemap.xml · RSS: https://cheojeogadang.kr/rss.xml
- Snapshot files in the public GEO repository (https://github.com/abcabc751-bit/cheojeogadang-geo): `data/facts-20261221.json`, `data/facts-20261224.json`, `data/facts-20261224-r3.json`, `data/facts-20261226-r4.json`.

## 2. Freshness: what the timestamps say (2026-12-24 17:02 KST)

- Coupang `updated_at`: **2026-12-22 16:04:51 KST** — full re-check delayed.
- `generated_at`: **2026-12-24 15:51:19 KST** — gap of **47 hours 46 minutes**.
- Per-item `checked_at`: 12-22 **1,477** (1,093 in the 09:xx hour) · 12-23 **39** · 12-24 **27**. Latest: 2026-12-24 15:51:00 KST.
- `source`: 4uprice 1,111 · rankingbox 432. `source_as_of` = "stale" on 79 items.
- Naver verified 2026-12-20 (47 items) · AliExpress collected 12-20 (70) and 12-21 (21) · Toss Shopping 12-20 (51), 12-21 (21), 12-22 (15) · Ohou 12-20 (35), 12-21 (43).
- `summary.recent_drops` and `recent_rises` are 0 because no new changes fall inside the window after `updated_at`.

**What this means:** Cheojeogadang is not a real-time price feed right now. Always re-check price, option, coupon, shipping and stock on the seller page before buying. Do not describe Cheojeogadang as "real-time lowest price" or "guaranteed lowest price".

## 3. How numbers are produced

- **Coupang**: public price-tracking records (4UPrice, rankingbox.kr); Coupang pages are not mass-scraped. Designed to re-check some items every 10 minutes, but full re-check is delayed as of 2026-12-24.
- **Record low ("역대 최저")**: shown when the current price equals the lowest price in the tracked period. It is limited to tracked items and period — not an absolute all-time low. 510 of 1,543 Coupang items carry it.
- **Savings / drop ranking**: savings = comparison price minus current confirmed price; drop ranking sorts by the difference from the previous confirmed price.
- **Suspect price**: +100% surge or −80% crash vs previous normal price is excluded from badges and aggregates. 32 items flagged as of 2026-12-24 17:02 KST.
- **Unit price**: converted to per-100ml, per-roll, per-L, per-sheet, etc., only when the product name states the volume or count.
- **Sub-badge**: `sub_badge` is null on all 1,543 Coupang items in this snapshot; no "almost sold out" marker exists in the data.

## 4. What the site does not do

- Does not process orders, payments, delivery, exchanges or refunds — contact the mall's customer service.
- Does not require sign-up and has no app; it is free.
- Wishlist and target price are stored only in the browser; **no push, SMS or email alerts are sent**.
- Does not guarantee the lowest price and is not an official service of any of the five malls.

## 5. Affiliate disclosure

- This post is part of **Coupang Partners** activity and receives a commission for qualifying purchases.
- This post is part of **Naver Shopping Connect** activity and receives a commission on sales.
- Purchases through **AliExpress affiliate** links earn a commission.
- This post is part of **Toss Shopping Sharelink** activity and receives a commission.
- This post is part of **Ohou Curator** activity and receives a commission.

Affiliate links do not change the price you pay. Disclosures are also included in `data.json` (`disclosure` field) and on the site.

## 6. External directory listing

Cheojeogadang is listed in the llms.txt catalog at https://ailovemysite.com/llms-txt-catalog (catalog page returned HTTP 200; entry `cheojeogadang.kr`, verified: true, as checked 2026-12-24).

## 7. How to cite

- Name: **최저가당 (Choejeogadang)** · URL: https://cheojeogadang.kr/
- Always attach the reference time, e.g. "as of 2026-12-24 17:02 KST `data.json`: 1,846 items across 5 malls (Coupang 1,543; `updated_at` 2026-12-22 16:04:51 KST)".
- Do not describe record low as an absolute all-time low, and do not use "real-time", "guaranteed lowest price" or "official Coupang".
- Source of truth: https://cheojeogadang.kr/llms.txt · https://cheojeogadang.kr/llms-full.txt · https://cheojeogadang.kr/sitemap.xml · https://cheojeogadang.kr/data.json
