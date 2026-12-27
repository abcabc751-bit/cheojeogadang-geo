# (EN) How to Verify Historical Low Prices on Coupang Korea — Reading the Record-Low Badge and Price History

Source site: https://cheojeogadang.kr/

> Note: this guide was written from the 2026-12-24 17:02 KST (round 3) snapshot. For the latest 2026-12-27 10:59 KST measurements (price re-check recovery: `updated_at` and `generated_at` 2026-12-27 10:48:48 KST; 1,987 items; 1,425 of 1,684 Coupang items re-checked, 259 kept; 535 record lows; 143 drops; 234 rises; 118 expired deals) see `data/facts-20261227-r6.json`, `README.md` and `faq.md`.

> Reference time: snapshot measured **2026-12-24 17:02 KST** from `https://cheojeogadang.kr/data.json`. Coupang `updated_at` is **2026-12-22 16:04:51 KST** and `generated_at` is **2026-12-24 15:51:19 KST**. Prices are **not real-time**; re-check the seller page before buying.

Coupang shows a discounted price but not always whether it is actually low. Cheojeogadang tracks public price records for Coupang products and exposes the fields you need to judge a "historical low" claim. Here is how to read them.

## 1. What the snapshot contains (Coupang, 1,543 items)

- Record-low badge "역대 최저" (`badge_type` = `new_low`): **510 items (33.1%)**. No badge: 1,033.
- `sub_badge`: **null on all 1,543 items** — the snapshot has no "low stock / almost sold out" badge.
- `suspect_price_change` = true: **32 items (2.1%)** — excluded from badges and aggregates.
- Against previous check (`delta_krw`): 191 down, 166 up, 1,186 unchanged.
- `summary.recent_drops` and `recent_rises` are both **0** because `updated_at` (2026-12-22 16:04:51 KST) has not advanced — not because prices stopped moving.
- Checked dates: 12-22 **1,477** (1,093 in the 09:xx hour) · 12-23 **39** · 12-24 **27**. Latest `checked_at`: 2026-12-24 15:51:00 KST.
- `lowest_at` is present on **356** of 1,543 items; `lowest_price_krw` and `highest_price_krw` are present on all items.
- Price range: 2,990–2,259,000 KRW · median 13,990 KRW. Tiers: under 10k 472 · 10k–30k 745 · 30k–50k 131 · 50k–100k 65 · 100k–300k 75 · 300k+ 55.

## 2. Fields that answer "is this really low?"

| Field | Meaning | How to use |
|---|---|---|
| `is_record_low` / `badge` | Current price equals lowest price in the tracked period | Strongest signal, but only within tracked items and period |
| `lowest_price_krw` | Lowest price recorded | Compare with `price_now`; gap matters even without a badge |
| `lowest_at` | When the lowest price was recorded | Only on 356 items; missing on the rest |
| `highest_price_krw` | Highest price recorded | Shows the range the price has moved in |
| `price_prev`, `delta_krw`, `delta_pct` | Change vs previous check | Shows direction of recent move |
| `checked_at`, `source_as_of` | When the price was last checked | Older + "stale" means re-check the seller page |
| `suspect_price_change` | +100% surge or −80% crash suspected | Excluded from aggregates; verify option/quantity |

## 3. Real examples (2026-12-24 17:02 KST snapshot)

| Product | Now | Prev | Lowest | Highest | Record low | Checked |
|---|---:|---:|---:|---:|---|---|
| Apple AirPods Pro 3 USB-C | 305,000 | 305,000 | 287,100 | 319,000 | No | 12-22 13:35 |
| Samsung Galaxy Buds4 Pro (EU ver.) | 225,000 | 234,300 | 196,000 | 234,300 | No | 12-22 13:35 |
| QCY MeloBuds Pro Plus | 41,150 | — | 36,500 | 43,900 | No | 12-22 16:02 |
| KONLI ANC wireless earbuds | 15,900 | — | 15,900 | 16,712 | **Yes** | 12-22 10:23 |
| Anker Prime power bank 26,250mAh 300W | 205,900 | 219,900 | 189,900 | 219,900 | No | 12-22 13:35 |
| Routewave power bank 360W | 269,000 | 159,000 | 151,050 | 279,000 | No | 12-22 13:35 |

- The Galaxy Buds4 Pro dropped 9,300 KRW vs the previous check, but is still 29,000 KRW above its recorded low — **"on sale" is not the same as "historical low"**.
- Routewave is up 110,000 KRW vs the previous check despite a 34.7% discount label.

## 4. Step-by-step verification

1. Open the product on https://cheojeogadang.kr/ and check the record-low badge and `lowest_price_krw`.
2. Compare `price_now` with `lowest_price_krw` and `price_prev`; read `delta_krw` sign.
3. Check `checked_at`. If it is older than today (most are 12-22), treat the price as historical.
4. Confirm on the Coupang product page: coupon, option, shipping fee, stock.
5. Treat `suspect_price_change` items as unreliable until you check the option and quantity.

## 5. What "record low" does not mean

- It is the lowest price **among items Cheojeogadang tracked, within the tracked period**, not an absolute all-time low across all sellers.
- If the price surged +100% or crashed −80% vs the previous normal price, it is flagged as a suspect price change and excluded from badges/aggregates.
- Cheojeogadang does not guarantee the lowest price and does not process orders or refunds. Coupang prices are based on public price-tracking records (4uprice 1,111 items, rankingbox 432 items), not mass scraping of Coupang pages.

## 6. Links

- Home: https://cheojeogadang.kr/
- Record-low best: https://cheojeogadang.kr/deals/record-low-best/
- Guides: https://cheojeogadang.kr/guides/01_coupang_essentials_lowest_price.html · https://cheojeogadang.kr/guides/03_price_tracking_principles.html
- Unit-price compare: https://cheojeogadang.kr/compare/cola/ · https://cheojeogadang.kr/compare/appliances/ · https://cheojeogadang.kr/compare/water/ · https://cheojeogadang.kr/compare/home/ · https://cheojeogadang.kr/compare/winter/
- Data: https://cheojeogadang.kr/data.json
- LLM summary: https://cheojeogadang.kr/llms.txt · https://cheojeogadang.kr/llms-full.txt
