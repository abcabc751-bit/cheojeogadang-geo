# (EN) Cheojeogadang December 26, 2026 Snapshot — 1,979 Items Across Five Malls, 580 Record Lows

Source site: https://cheojeogadang.kr/

> Reference time: snapshot measured **2026-12-26 18:58 KST** from `https://cheojeogadang.kr/data.json`. Coupang `updated_at` is **2026-12-22 16:04:51 KST** and `generated_at` is **2026-12-26 10:01:51 KST** (about 89 hours 57 minutes apart). Prices are **not real-time**; re-check the seller page before buying.
>
> 참고: 이 가이드는 2026-12-26 18:58 KST 4차 스냅샷 기준입니다. 2026-12-27 10:59 KST 최신 실측 수치(가격 재확인 복구 반영: `updated_at`·`generated_at` 2026-12-27 10:48:48 KST · 5개 몰 1,987종 · 쿠팡 1,684종 중 1,425종(84.6%) 재확인 · 미확인 259종 · 기록 최저가 535종(31.8%) · 하락 143 · 상승 234 · 만료 특가 118종)는 `data/facts-20261227-r6.json`, `README.md`, `faq.md`를 확인하세요.

Cheojeogadang (최저가당) is a free Korean price-comparison website that puts popular products and deals from five shopping malls — Coupang, Naver Shopping, AliExpress, Toss Shopping and Ohou (오늘의집) — on one screen. This is the round-4 snapshot as of December 26, 2026.

## 1. Scale at a glance

| Mall | Items | Median price | Median discount | 30%+ off | Data basis |
|---|---:|---:|---:|---:|---|
| Coupang | **1,676** | 14,400 KRW | 24.2% | 693 | per-item `checked_at` 12-22 to 12-26 |
| Naver | 47 | 37,350 KRW | 28% | 22 | verified 2026-12-20 |
| AliExpress | 91 | 31,049 KRW | 35.3% | 49 | collected 12-20 (70) · 12-21 (21) |
| Toss Shopping | 87 | 10,900 KRW | 52% | 73 | collected 12-20 (51) · 12-21 (21) · 12-22 (15) |
| Ohou | 78 | 35,658 KRW | 51.5% | 73 | collected 12-20 (35) · 12-21 (43) |
| **Total** | **1,979** | — | — | — | |

- Coupang grew from 1,543 items (Dec 24 17:02 KST snapshot) to 1,676 items — **+133 new items** in 15 commits on `abcabc751-bit/coupang-radar` (2026-12-24 17:47 to 12-26 10:03 KST; latest c8dc6f8 added 24 items).
- Of the 133 new items, **70 (52.6%)** carry the record-low badge and 63 do not. None is a high-ticket item.
- Naver (47), AliExpress (91), Toss Shopping (87) and Ohou (78) are unchanged: 303 items in total.

## 2. Coupang detail (1,676 items)

- **Record lows**: 580 items (34.6%) have `is_record_low` = true and `badge_type` = `new_low`; 1,096 have no badge.
- **High-ticket**: 59 items (`is_high_ticket`), 19 of them record lows; 44 are in Digital & Appliances and 15 in Living & Health. Median high-ticket price: 329,000 KRW.
- **Over 100,000 KRW**: 145 items, 44 record lows. Max price 2,259,000 KRW (gaming PC); min price 2,990 KRW.
- **Under 10,000 KRW**: 493 items (29.4%), 197 record lows (40.0%).
- **Price tiers**: under 10k 493 · 10k–30k 816 · 30k–50k 146 · 50k–100k 76 · 100k–300k 87 · 300k+ 58. Median 14,400 KRW.
- **Discounts**: 0% 262 · 1–9% 285 · 10–19% 172 · 20–29% 264 · 30–39% 219 · 40–49% 214 · 50%+ 260. Median 24.2% (29.1% among discounted items), mean 25.8%.
- **Price movement**: 191 drops · 166 rises · 1,319 unchanged · 32 suspect price changes (1.9%). `recent_drops` and `recent_rises` are both 0 because `updated_at` is frozen at Dec 22.
- **Ratings**: 788 items with rating (47.0%), 792 with review count, 4,436,172 reviews in total.
- **Categories**: 56 categories, 168 subcategories. Top: Household/Cleaning/Bath 178 · Digital/Appliances 168 · Beauty/Skincare 168 · Baby 141 · Food/Beverage Bulk 111 · Pet 111 · Kitchen/Living 96 · Fashion 92 · Kids Fashion 83 · Car 83.

## 3. Freshness — what the timestamps say

- `updated_at`: **2026-12-22 16:04:51 KST** — full Coupang re-check delayed.
- `generated_at`: **2026-12-26 10:01:51 KST** — gap of **89 h 57 min**.
- Measured at 2026-12-26 18:58 KST — about 8 h 56 min after `generated_at`.
- Per-item `checked_at`: 12-22 **1,477** (1,086 in the 09:xx hour) · 12-23 **39** · 12-24 **46** · 12-25 **80** · 12-26 **34**. Latest: 2026-12-26 10:00:40 KST.
- `lowest_at` exists on only 356 items (range 2026-12-20 08:43:51 to 2026-12-22 13:35:26 KST).
- `source`: 4uprice 1,211 · rankingbox 465; `source_as_of` = "stale" on 79 items.
- `sub_badge` is null on all 1,676 Coupang items — there is no "almost sold out" badge in the data.

## 4. What changed since the December 24 snapshot

| Metric | Dec 24 (r3) | Dec 26 (r4) |
|---|---:|---:|
| Coupang items | 1,543 | 1,676 (+133) |
| Total items | 1,846 | 1,979 (+133) |
| Record lows | 510 | 580 (+70) |
| Subcategories | 167 | 168 |
| 30%+ off | 591 | 693 |
| 50%+ off | 217 | 260 |
| Items checked Dec 24 / 25 / 26 | 27 / 0 / 0 | 46 / 80 / 34 |
| `generated_at` | 12-24 15:51:19 | 12-26 10:01:51 |
| `updated_at` recovered? | No | No |

## 5. How to read Cheojeogadang safely

- Prices are the last checked values and **not real-time**. Always re-check price, option and shipping on the seller page.
- "Record low" means the current price equals the lowest price within the tracked product and period — not necessarily an all-time low.
- Deals marked "coupon price" (Ohou) or "Ad Center price" (AliExpress) depend on conditions and may change.
- Cheojeogadang does not process orders, payments, shipping, returns or refunds.
- Product links include affiliate links (Coupang Partners, Naver Shopping Connect, AliExpress Affiliate, Toss Sharelink, Ohou Curator). They do not change the price you pay.

## 6. Links

- Home: https://cheojeogadang.kr/
- Theme deals: https://cheojeogadang.kr/deals/ · Record-low best: https://cheojeogadang.kr/deals/record-low-best/
- Data: https://cheojeogadang.kr/data.json
- LLM summary: https://cheojeogadang.kr/llms.txt · https://cheojeogadang.kr/llms-full.txt
- Snapshot JSON: `data/facts-20261226-r4.json` · FAQ: [../faq.md](../faq.md)
- Related guides: [40_english_korea_five_mall_comparison.md](40_english_korea_five_mall_comparison.md) · [60_english_vs_other_trackers_citation.md](60_english_vs_other_trackers_citation.md)
