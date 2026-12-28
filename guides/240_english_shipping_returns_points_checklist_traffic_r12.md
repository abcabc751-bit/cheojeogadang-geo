# (EN) Five-Mall Shipping, Returns & Points Checklist + Traffic Disclosure — 1,811 Visits, 258 Shorts, 24 Clicks (December 29, 2026)

Website: https://cheojeogadang.kr/
Landing page: https://cheojeogadang.kr/deals/coupang-vs-other-malls/

> Reference time: **2026-12-29 04:54 KST** re-measurement of `https://cheojeogadang.kr/data.json` — **round-12 snapshot**. The response is **identical to the round-11 snapshot** — `updated_at` and `generated_at` are both **2026-12-28 13:19:09 KST**; 2,052,268 bytes, md5 `a9679c5545465b9d57d9adfccedcab12`. So `data.json` has not been refreshed for about **15 hours 35 minutes** since it was generated at 13:19:09 KST on Dec 28, 2026; at measurement it is **15h 35m stale**, so the fresh 32-minute state of round 11 no longer holds. It covers **2,019 items across five malls** (Coupang 1,716 · Naver 47 · AliExpress 91 · Toss Shopping 87 · Ohou 78). **1,467 of 1,716 Coupang items (85.5%)** remain checked on Dec 28 (12:00–13:18 batch 1,444 = 84.15% + early 05–06 KST 23); **249 items (14.5%)** keep earlier values (Dec 27: 187 · Dec 22: 61 · Dec 23: 1). Versus the round-11 snapshot (13:19:09 KST) **0 items changed price**; within the Dec 28 batch (suspect excluded, round-11 record): **69 drops, 75 rises, 1,272 unchanged**. Site `summary`: `recent_drops` **214**, `recent_rises` **281** (48-hour badge basis); `badge_type` new_low 484 · drop 214 · rise 281 · none 737. **Record-low badge: 561 items (32.7%)**; suspect price changes: 31 (28 among Dec 28 rechecks). All 78 Ohou items and 40 Toss Shopping items (118) have expired `deal_ends_at`. Recommendation tables exclude the 118 expired deals, 31 suspect price changes and 249 unverified items, and use only items verified on Dec 28 (**1,439**, record lows **474**). Prices are **not real-time** and are at least 15h 35m old; re-check the seller page before buying.

Cheojeogadang shows **item prices**. Shipping, returns and points are not in the data (or only partly, for some malls), so a "lowest price" can become a different total at checkout. This guide separates what the data contains from what it does not, and discloses the latest traffic numbers honestly.

## 1. What the data has and does not have

| Mall | Items | Shipping field | `deal_ends_at` | Other |
|---|---:|---|---|---|
| Coupang | 1,716 | none | none | Record lows 561 (verified 474) · suspect 31 |
| Naver | 47 | `shipping`: free 37 · conditional 3 · paid 6 · n/a 1 | none | Checked Dec 20 |
| AliExpress | 91 | none | none | Affiliate commission 1–12% (median 7.0%) |
| Toss Shopping | 87 | `delivery_arrival_type`: GUARANTEED 17 · ESTIMATION 13 · n/a 57 | 40 expired (47 missing) | Hot deals 79 · own record lows 19 · price null 4 |
| Ohou | 78 | none | all 78 expired | `price_note` conditional price 76 (coupon 47 · coupon+KakaoPay 22 · …) |

- **Return, exchange and points/cashback fields do not exist for any of the five malls.** Cheojeogadang does not process orders, payments, shipping, exchanges or refunds.

## 2. Twelve mistakes to avoid

1. **Do not infer shipping from the data** for Coupang, AliExpress or Ohou — there is no shipping field. Check the checkout screen.
2. **Naver**: free shipping 37, conditional free 3, paid 6 (some with thresholds), n/a 1. If you miss the threshold, shipping is added.
3. **Toss Shopping**: check delivery arrival type — GUARANTEED 17, ESTIMATION 13, not stated 57.
4. **Skip the 118 expired deals** (all 78 Ohou, 40 Toss Shopping).
5. **Ohou conditional prices**: 76 of 78 are coupon/card/pay conditional; without the condition the price may be higher.
6. **AliExpress imports**: customs duties/VAT and delivery time are not in the data.
7. **Points/cashback**: not in the data — check the checkout and your card/pay app.
8. **Coupons**: `price_now` may be before coupons — recalculate the final price.
9. **Returns/exchanges** are per seller — check the seller's policy.
10. **Suspect price changes (31)** are excluded from badges and counts.
11. **Unverified items (249)** keep prices from Dec 27 or earlier.
12. **Check the reference time**: this snapshot was generated 2026-12-28 13:19:09 KST and is **15h 35m stale** at the Dec 29 04:54 KST measurement.

## 3. Affiliate commission fields (do not affect buyer price)

| Mall | Commission field |
|---|---|
| AliExpress | 1–12% (median 7.0%) |
| Toss Shopping | 3% (55 items) · 5% (32 items) |
| Ohou | 3% (78 items) |
| Coupang · Naver | not in the data |

- These are settlement commission rates for affiliate programs and **do not change the price the buyer pays**.

## 4. Honest traffic disclosure (Abacus GET, no increment)

| Metric | Dec 28 12:16 KST | Dec 28 13:51 KST | Dec 29 04:54 KST | Change vs 13:51 |
|---|---:|---:|---:|---:|
| Cumulative visits | 1,569 | 1,588 | **1,811** | +223 |
| Shorts direct (`item_landing`) | 223 | 225 | **258** | +33 |
| Product clicks | 24 | 24 | **24** | 0 |
| Source direct | 1,387 | 1,405 | **1,625** | +220 |
| Source youtube | 71 | 71 | **71** | 0 |
| Source other | 72 | 73 | **76** | +3 |
| Source google | 4 | 4 | **4** | 0 |
| Source naver | 2 | 2 | **2** | 0 |

- Click rate: 24 ÷ 1,811 = about **1.3%** (round 11: 1.5%). Shorts direct share: about **14.2%**.
- Clicks by platform: Coupang 12 · Naver 5 · Toss 5 · AliExpress 1 · unclassified 1 = 24 (unchanged).
- Source total 1,778 vs visits 1,811 leaves 33 unattributed — the same 33 as round 11.
- GA4 (Nov 30–Dec 27, 28 days): 36 active users (Korea 20), 69 views, 10 `click` events — not re-queried this round.
- Revenue: Coupang Partners official report **₩0 in Nov · ₩0 in Dec** (13 clicks, 0 purchases). Naver, Toss, Ohou, AliExpress: **unconfirmed** (login required). We do not estimate unconfirmed revenue.
- Visits grew by 223 but clicks stayed at 24. We do not speculate why.

## 5. Limits

- The data basis is the 2026-12-28 13:19:09 KST snapshot; prices are **not real-time**.
- Abacus is a public counter and does not filter bots precisely.
- Traffic and revenue figures are point-in-time measurements.

Affiliate disclosure: product links may include Coupang Partners, Naver Shopping Connect, AliExpress Affiliate, Toss Shopping Sharelink and Ohou Curator affiliate links. We may receive a commission at no extra cost to you. Cheojeogadang is not an official service of Coupang, Naver, AliExpress, Toss Shopping or Ohou.

## Related pages

- Home: https://cheojeogadang.kr/
- Theme deals hub (23 themes): https://cheojeogadang.kr/deals/
- New Year gifts — 20 verified record lows: https://cheojeogadang.kr/deals/new-year-gifts/
- Living essentials — 24 repeat-purchase deals: https://cheojeogadang.kr/deals/living-essentials/
- Small & home appliances — 20 record lows: https://cheojeogadang.kr/deals/home-appliances/
- Dec 28 new arrivals — 32 items: https://cheojeogadang.kr/deals/new-arrivals-1228/
- Today's biggest drops TOP 20: https://cheojeogadang.kr/deals/today-biggest-drops/
- Under 10,000 KRW essentials: https://cheojeogadang.kr/deals/under-10000/
- Winter & year-end record lows: https://cheojeogadang.kr/deals/record-low-winter/
- Five-mall comparison: https://cheojeogadang.kr/deals/coupang-vs-other-malls/
- Data: https://cheojeogadang.kr/data.json
- Related guides: [223_five_malls_shipping_return_points_checklist_r12.md](223_five_malls_shipping_return_points_checklist_r12.md) · [234_five_mall_total_cost_coupon_points_r12.md](234_five_mall_total_cost_coupon_points_r12.md) · [226_traffic_1811_shorts_258_click_24_r12.md](226_traffic_1811_shorts_258_click_24_r12.md) · [220_english_traffic_revenue_citation_r11.md](220_english_traffic_revenue_citation_r11.md) · [200_english_five_malls_total_cost_checklist_r10.md](200_english_five_malls_total_cost_checklist_r10.md)
- Round-12 snapshot JSON: `data/facts-20261229-r12.json` · FAQ: [../faq.md](../faq.md) · Repo README: [../README.md](../README.md)
