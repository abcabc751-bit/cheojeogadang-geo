# (EN) PR #19 Conversion Audit — Click 24 Diagnosis, GA4 on 24 Pages, partner_click (December 29, 2026)

Website: https://cheojeogadang.kr/
Data: https://cheojeogadang.kr/data.json

> Reference time: **2026-12-29 12:35 KST** measurement of `https://cheojeogadang.kr/data.json` — **round-14 snapshot**. `updated_at` and `generated_at` are both **2026-12-29 12:20:26 KST** (coupang-radar PR #19, `17fd2aa`); 2,069,567 bytes, md5 `a518f9960e6d1fc93b3c78057275cd02`. The file was refreshed **6 hours 14 minutes** after the 06:05:58 KST snapshot, so it is **14 minutes** old at measurement. It covers **2,037 items across five malls** (Coupang 1,734 · Naver 47 · AliExpress 91 · Toss Shopping 87 · Ohou 78). **1,562 of 1,734 Coupang items (90.1%)** were checked on Dec 29 (4uprice 1,070 + rankingbox 492); the afternoon re-check (after 10:50 KST) covered 1,536 (88.6%). **172 items (9.9%)** keep earlier values (Dec 27: 89 · Dec 22: 58 · Dec 28: 24 · Dec 23: 1). Versus the round-13 snapshot (06:05:58 KST): **69 drops, 76 rises, 1,361 unchanged** (38 suspect excluded); **18 new Coupang items** were added (15 flagged record low). Site `summary`: `recent_drops` **148**, `recent_rises` **174** (48-hour badge basis); `badge_type` new_low 515 · drop 154 · rise 184 · none 881. **Record-low badge: 566 items (32.6%)** (existing items new 11 · released 10, plus 15 of the new items); suspect price changes: 40. All 78 Ohou items and 40 Toss Shopping items (118) have expired `deal_ends_at`. Recommendation tables exclude the 118 expired deals, 40 suspect price changes and 172 unverified items, and use only items verified on Dec 29 (**1,524**, record lows **499**). Prices are **not real-time** and are at least 14 minutes old; re-check the seller page before buying.

`coupang-radar` **PR #19** (squash `17fd2aa9ccdef570192cf0d97373946d7e0e46c0`, merged 2026-12-29 12:29:47 KST) acted on the morning audit's finding that the site had 24 product clicks against nearly 2,000 visits. It diagnosed the issue and improved measurement and navigation. The same day, `data.json` was refreshed at 12:20:26 KST with the afternoon re-check.

## 1. Diagnosis — the click-24 finding is not a tracking bug

The tracker is loaded on every page and the same endpoint keeps counting visits, traffic sources and shorts direct entries, yet **no product click has been recorded since Dec 27**. The remaining issues are traffic intent (low-intent visits) and a measurement gap (GA4 existed only on the home page).

## 2. Evidence (Abacus GET, 2026-12-29 12:33 KST)

| Key | Value | vs round 13 (06:21 KST) |
|---|---:|---:|
| `coupang-radar-visit` | **1,951** | 1,827 → +124 |
| `coupang-radar-click` | **24** | unchanged |
| click-coupang / naver / toss / ali | 12 / 5 / 5 / 1 | unchanged |
| click-home_top1 | **Key not found (never hit)** | since Dec 22 |
| item-landing (`?item=` shorts direct) | **283** | 261 → +22 |
| src-direct / youtube / other / google / naver | 1,762 / 71 / 79 / 4 / 2 | direct +121 · other +3 |

- Auxiliary keys (`click-ohou`, `click-klook`, `click-home_top1`, `src-daum`) were never created = never hit.
- About 90% of visits (1,762 / 1,951) are `direct` (no referrer). The click rate is about **1.2%**.
- (Reference) GA4 Nov 29–Dec 26 (28 days): 34 active users · 60 views · 10 `click` events (7 users). GA4 was installed only on index.html, so theme-landing traffic was not captured by GA4.

## 3. What PR #19 changed

1. **Measurement gap**: GA4 (`G-TZDDHSK3B3`) added to 23 theme landing pages + `geo/index.html` (24 pages total) → per-landing visits and clicks become visible.
2. **Click attribution**: `visitor_tracker.js` now also sends a GA4 `partner_click` event (platform, placement, item_id) when counting a click. `data-cr-placement` added to card, detail, hero and TOP3 buttons (existing `home_top1` kept).
3. **Navigation**: product detail (including `?item=` shorts direct entries) now shows a 「same-category lowest 3」 block plus links to today's top 20 drops and all theme deals (`relatedDeals`, `shop.js`).
4. **Mobile first screen**: today's top-drop card photo height reduced from `clamp(135px,28svh,275px)` to `clamp(112px,21svh,205px)` so price and CTA fit the first screen (`shop.css`).
5. Cache versions: `shop.css` v24 · `shop.js` v24 · `visitor_tracker.js?v=3`.

> Caveat: GA4 tags and `partner_click` only accumulate data **after** this deployment (12:29:47 KST). Whether clicks improve can be verified from GA4 and Abacus from the next day onward.

## 4. Morning vs afternoon `data.json`

| Item | Round 13 (06:05:58) | Round 14 (12:20:26) |
|---|---:|---:|
| Five-mall items | 2,019 | **2,037** (+18) |
| Coupang | 1,716 | **1,734** |
| Checked on Dec 29 (cumulative) | 1,436 (83.7%) | **1,562 (90.1%)** |
| Unverified | 280 | **172** |
| Drops · rises · unchanged | 61 · 79 · 1,259 | **69 · 76 · 1,361** |
| Record lows | 550 (32.1%) | **566 (32.6%)** |
| Suspect price changes | 41 | **40** |
| Verified pool · verified record lows | 1,399 · 451 | **1,524 · 499** |
| Stale | 405 | **426** |

## 5. Follow-ups

- Five pre-existing suspect items on three old theme pages (`baby-essentials` 2 · `car-winter-essentials` 2 · `solo-living-essentials` 1) were not changed in this PR and remain a follow-up.
- Ohou Curator SNS verification deadline is 2027-01-31 (rejection deadline 2027-01-24); as of Dec 29 that is D-33 / D-26.

## 6. Limits

- Traffic figures are Abacus GET (no increment) readings at 12:33 KST.
- Revenue confirmed: Coupang Partners ₩0 in Nov and Dec (13 clicks, 0 purchases). Naver, Toss, Ohou and AliExpress remain unconfirmed. We do not estimate them.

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
- Related guides: [264_pr19_conversion_audit_click24_ga4_partner_click_r14.md](264_pr19_conversion_audit_click24_ga4_partner_click_r14.md) · [272_traffic_1951_shorts_283_click_24_revenue_r14.md](272_traffic_1951_shorts_283_click_24_revenue_r14.md) · [252_traffic_1827_shorts_261_click_24_revenue_r13.md](252_traffic_1827_shorts_261_click_24_revenue_r13.md) · [260_english_verified_pool_1399_record_lows_451_under10000_traffic_r13.md](260_english_verified_pool_1399_record_lows_451_under10000_traffic_r13.md)
- Round-14 snapshot JSON: `data/facts-20261229-r14.json` · FAQ: [../faq.md](../faq.md) · Repo README: [../README.md](../README.md)
