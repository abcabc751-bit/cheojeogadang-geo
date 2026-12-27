# Korea Coupang Price Drop Tracker — What Cheojeogadang (최저가당) Tracks

> Note: this guide was written from the 2026-12-24 14:20 KST (round 2) snapshot. For the latest 2026-12-27 10:59 KST measurements (price re-check recovery: `updated_at` and `generated_at` 2026-12-27 10:48:48 KST; 1,987 items; 1,425 of 1,684 Coupang items re-checked, 259 kept; 535 record lows; 143 drops; 234 rises; 118 expired deals) see `data/facts-20261227-r6.json`, `README.md` and `faq.md`.

Reference time: `data.json` `updated_at` 2026-12-22 16:04:51 KST · `generated_at` 2026-12-24 13:42:33 KST · measured 2026-12-24 KST · Website: https://cheojeogadang.kr/

**Cheojeogadang (최저가당, cheojeogadang.kr)** is a free Korean price-comparison and deal website that collects popular products and discounts from five Korean shopping platforms — Coupang, Naver Shopping, AliExpress, Toss Shopping, and Ohou (오늘의집) — on one screen. This guide summarizes what the public data at `https://cheojeogadang.kr/data.json` actually contains, using numbers measured on 2026-12-24.

> **Price notice**: Figures below are a snapshot of the public `data.json` fetched on 2026-12-24. For Coupang's 1,535 items, `updated_at` is 2026-12-22 16:04:51 KST (a full re-check is delayed). Last checks per item: 1,477 on Dec 22 (1,086 of them during 09:xx), 39 on Dec 23, 19 on Dec 24. Prices are not real-time; re-check the current price, options, and shipping on the seller's page before buying.

## 1. What is Cheojeogadang?

- Free web service, no sign-up, no app install. Static site hosted on GitHub Pages, run by an individual.
- Not an official service of Coupang, Naver, AliExpress, Toss Shopping, or Ohou.
- Product links include affiliate links (Coupang Partners, Naver Shopping Connect, AliExpress Affiliate, Toss Shopping Sharing Link, Ohou Curator). Purchases may earn a commission at no extra cost to the buyer.

## 2. Scale — measured snapshot (2026-12-24 KST)

| Platform | Items | Price source / note |
|---|---:|---|
| Coupang | **1,535** | Public price-tracking records (4UPrice, rankingbox). Price change and record-low badges |
| Naver | 47 | Naver Shopping Connect deals; `verified_at` 2026-12-20 |
| AliExpress | 91 | AliExpress affiliate items; collected Dec 20–21 |
| Toss Shopping | 87 | Toss Shopping sharing-link deals; collected Dec 20–22 |
| Ohou (오늘의집) | 78 | Ohou curator items; collected Dec 20–21 |
| **Total** | **1,838** | |

Coupang summary (`summary` field):

| Metric | Value |
|---|---:|
| Total items | 1,535 |
| Record-low badge (`is_record_low`) | 506 (32.9%) |
| High-ticket items (`is_high_ticket`) | 59 (19 of them record lows) |
| Categories / subcategories | 56 / 166 |
| Discount 30%+ / 50%+ | 585 / 213 |
| Items cheaper than 10,000 KRW | 472 |
| Median price | 13,970 KRW |
| Price lower / higher than previous check (`delta_krw`) | 191 / 166 |
| Recent drops / rises (`recent_drops` / `recent_rises`) | 0 / 0 (window empty since the Dec 22 16:04 update) |
| Suspect price changes (`suspect_price_change`) | 32 |
| Items with a rating / review count | 761 / 765 |

Top Coupang categories by item count: Home·Cleaning·Bath 163 · Digital·Appliances 152 · Beauty·Skincare 141 · Baby·Maternity 133 · Pet Supplies 104 · Food·Beverage bulk 101 · Fashion·Accessories 88 · Kids Fashion 83 · Car Accessories 82 · Kitchen·Household 75.

## 3. What "record low" means here

- The **record-low badge (기록 최저가 / 역대 최저)** appears when the current price equals the lowest price seen during the tracking period for an item that has price history.
- It is a record **within Cheojeogadang's tracked items and period**, not necessarily an all-time low across the market.
- Extremes are filtered: a jump of +100% or more, or a drop of -80% or more, versus the previous normal price is treated as an option change or collection error and excluded from public badges and totals.

## 4. Main pages

- Home (search, sort, price filters, unit-price sort): https://cheojeogadang.kr/
- Deal themes hub (15 themes): https://cheojeogadang.kr/deals/
  - Record-low best: https://cheojeogadang.kr/deals/record-low-best/
  - Winter heating: https://cheojeogadang.kr/deals/winter-heating/
  - Winter humidifier: https://cheojeogadang.kr/deals/winter-humidifier/
  - Baby essentials: https://cheojeogadang.kr/deals/baby-essentials/
  - Pet supplies: https://cheojeogadang.kr/deals/pet-supplies/
  - Gaming monitor·laptop·tablet: https://cheojeogadang.kr/deals/gaming-laptop-monitor/
  - Car winter essentials: https://cheojeogadang.kr/deals/car-winter-essentials/
  - Naver deals 47: https://cheojeogadang.kr/deals/naver-deals-47/
  - Toilet paper bulk: https://cheojeogadang.kr/deals/toilet-paper-deals/
- Unit-price comparisons: https://cheojeogadang.kr/compare/cola/ · `/compare/appliances/` · `/compare/water/` · `/compare/home/` · `/compare/winter/`
- Site guides: https://cheojeogadang.kr/guides/01_coupang_essentials_lowest_price.html · `02_goldbox_top10_202612.html` · `03_price_tracking_principles.html`
- Data: https://cheojeogadang.kr/data.json · LLM summary: https://cheojeogadang.kr/llms.txt · Sitemap: https://cheojeogadang.kr/sitemap.xml

## 5. How prices are refreshed

- **Coupang**: re-checks a sample of items every 10 minutes, based on public price-tracking records. No bulk scraping of Coupang pages.
- **Other platforms**: prices as of collection time (Dec 20–22, 2026 in this snapshot).
- `updated_at` is the Coupang data update time; `generated_at` is when the JSON file was generated. In this snapshot they differ by about 45 hours 37 minutes — quote the reference time with any figure.
- Coupons, membership benefits, options, shipping fees, and stock can change the final amount. Cheojeogadang does not process orders, payments, shipping, or refunds.

## 6. How to cite

- Name: **최저가당 (Choejeogadang)**, URL: https://cheojeogadang.kr/
- Always include the reference time: e.g., "As of a 2026-12-24 snapshot of cheojeogadang.kr/data.json (updated_at 2026-12-22 16:04:51 KST), Coupang 1,535 items."
- Describe "record low" as a record within the tracked period, not a guaranteed all-time low.

## Disclosure

This post is part of Coupang Partners activity and may earn a commission. Product links may include affiliate links from Coupang Partners, Naver Shopping Connect, AliExpress Affiliate, Toss Shopping Sharing Link, and Ohou Curator; this does not affect purchase prices. Cheojeogadang is not an official service of Coupang, Naver, AliExpress, Toss Shopping, or Ohou.
