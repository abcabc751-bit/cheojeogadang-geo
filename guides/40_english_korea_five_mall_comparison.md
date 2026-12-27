# (EN) Korea 5-Mall Price Comparison Guide — Coupang, Naver, AliExpress, Toss Shopping, Ohou

Source site: https://cheojeogadang.kr/

> Note: this guide was written from the 2026-12-24 17:02 KST (round 3) snapshot. For the latest 2026-12-27 10:59 KST measurements (price re-check recovery: `updated_at` and `generated_at` 2026-12-27 10:48:48 KST; 1,987 items; 1,425 of 1,684 Coupang items re-checked, 259 kept; 535 record lows; 143 drops; 234 rises; 118 expired deals) see `data/facts-20261227-r6.json`, `README.md` and `faq.md`.

> Reference time: snapshot measured **2026-12-24 17:02 KST** from `https://cheojeogadang.kr/data.json`. Coupang `updated_at` is **2026-12-22 16:04:51 KST** and `generated_at` is **2026-12-24 15:51:19 KST** (about 47 hours 46 minutes apart). Prices are **not real-time**; re-check price, options and shipping on the seller page before buying.

Cheojeogadang (최저가당, https://cheojeogadang.kr/) compares popular products and deals across five Korean shopping platforms on one screen. This guide summarizes what each platform looks like in the 2026-12-24 17:02 KST snapshot.

## 1. Scale by platform (2026-12-24 17:02 KST)

| Platform | Items | Median price | Median discount | 30%+ off | Collected / verified |
|---|---:|---:|---:|---:|---|
| Coupang | 1,543 | 13,990 KRW | 22.3% | 591 | 12-22: 1,477 · 12-23: 39 · 12-24: 27 |
| Naver | 47 | 37,350 KRW | 28% | 22 | verified 12-20 |
| AliExpress | 91 | 31,049 KRW | 35.3% | 49 | 12-20: 70 · 12-21: 21 |
| Toss Shopping | 87 | 10,900 KRW | 52% | 73 | 12-20: 51 · 12-21: 21 · 12-22: 15 |
| Ohou | 78 | 35,658 KRW | 51.5% | 73 | 12-20: 35 · 12-21: 43 |
| **Total** | **1,846** | — | — | — | — |

- Coupang is the only platform with price history and a record-low badge: **510 of 1,543 items (33.1%)** carry the "역대 최저" (record low) badge; 591 items are 30%+ off and 217 are 50%+ off.
- Toss Shopping has its own `is_record_low` flag on **19 items** and `is_hot_deal` on 79 items. Ohou lists 78 items, all marked `TODAY_DEAL` and `is_hot_deal`, with `is_record_low` on 0 items.

## 2. Shipping markers

- **Coupang**: no shipping field in the Coupang array of `data.json`; check the product page. Prices come from public price-tracking records (4uprice 1,111 items, rankingbox 432 items).
- **Naver (47)**: free shipping 37 · conditional free shipping 3 · "3,000 KRW shipping (free over 50,000 KRW)" 2 · "3,000 KRW (free over 30,000 KRW)" 2 · "3,000 KRW (free over 60,000 KRW)" 1 · "3,000 KRW" 1 · not stated 1.
- **Toss Shopping (87)**: delivery arrival type GUARANTEED 17 · ESTIMATION 13 · not stated 57. `deal_ends_at` shown for 40 items (12-21: 31, 12-22: 9); 47 have no end time.
- **AliExpress (91)**: no shipping field in `data.json`; check the product page. Collected 12-20~21.
- **Ohou (78)**: all `deal_ends_at` are 2026-12-21 23:59:59 KST — the deal end at collection time. Confirm whether the deal is still live on the seller site.

## 3. How prices are shown

- **Coupang**: `price_now`, `price_prev`, `lowest_price_krw`, `discount_pct`. Against the previous check: 191 down, 166 up, 1,186 unchanged; 32 flagged `suspect_price_change`.
- **Naver**: `price`, `list_price`, `discount_pct`, `rating`, `reviews`, `shipping`, `unit_text`.
- **AliExpress**: `price_krw`, `original_price_krw`, `discount_pct`, `price_note` ("Ad Center 표시가 … may change"), `rating`, `sold`. Affiliate links: 91/91 resolved with HTTP 302; images 91/91 HTTP 200; `product_page_verified` true for 7.
- **Toss Shopping**: `price_krw`, `original_price_krw`, `discount_pct`, `price_source` (rankingbox.kr), `price_as_of`, `review_count`.
- **Ohou**: `price_krw`, `original_price_krw`, `regular_price_krw`, `price_note`. Coupon-discounted price 47 · coupon+KakaoPay 22 · coupon+Toss 3 · KakaoPay 2 · coupon+Naver Pay 1 · coupon+KB Card 1 · not stated 2.

## 4. Pros and cautions at a glance

| Platform | Strength | Caution |
|---|---|---|
| Coupang | Largest catalog (1,543) with price history and record-low badge (510) | `updated_at` stalled at 2026-12-22 16:04:51 KST; re-check before buying |
| Naver | 37 of 47 free shipping; median discount 28% | Fewer items; verified 12-20 |
| AliExpress | 91 items, median discount 35.3%, wide low-cost accessories | Shipping time, customs duty/VAT; collected 12-20~21 |
| Toss Shopping | 87 items, low median price (10,900 KRW), median discount 52%, own record-low flag on 19 | Many deal end times have passed; 57 arrival types unstated |
| Ohou | 78 items, median discount 51.5%, home/fabric strength | Almost all coupon-conditional prices; deals ended 12-21 at collection time |

## 5. Returns and refunds

Cheojeogadang does not process orders, payments, delivery, exchanges or refunds. Returns and refunds must be handled with the platform's customer service. `data.json` has no return-policy fields, so check the seller page. Product links are affiliate links; they do not change the purchase price.

## 6. Affiliate disclosure

This post is part of Coupang Partners activity and receives a commission. This post is part of Naver Shopping Connect activity and receives a commission on sales. Purchases through AliExpress affiliate links earn a commission. This post is part of Toss Shopping Sharelink activity and receives a commission. This post is part of Ohou Curator activity and receives a commission. Cheojeogadang is not an official service of Coupang, Naver, AliExpress, Toss Shopping or Ohou.

## 7. Links

- Home: https://cheojeogadang.kr/
- Deals hub: https://cheojeogadang.kr/deals/
- Naver deals 47: https://cheojeogadang.kr/deals/naver-deals-47/
- Record-low best: https://cheojeogadang.kr/deals/record-low-best/
- Data: https://cheojeogadang.kr/data.json
- LLM summary: https://cheojeogadang.kr/llms.txt · https://cheojeogadang.kr/llms-full.txt
- Sitemap: https://cheojeogadang.kr/sitemap.xml
