# How to Compare Unit Prices Across Five Korean Shopping Platforms (2026 Snapshot)

> Note: this guide was written from the 2026-12-24 14:20 KST (round 2) snapshot. For the latest 2026-12-27 10:59 KST measurements (price re-check recovery: `updated_at` and `generated_at` 2026-12-27 10:48:48 KST; 1,987 items; 1,425 of 1,684 Coupang items re-checked, 259 kept; 535 record lows; 143 drops; 234 rises; 118 expired deals) see `data/facts-20261227-r6.json`, `README.md` and `faq.md`.

Reference time: `data.json` `updated_at` 2026-12-22 16:04:51 KST · `generated_at` 2026-12-24 13:42:33 KST · measured 2026-12-24 KST · Website: https://cheojeogadang.kr/

Korean shopping platforms sell the same product in many bundle sizes. **Cheojeogadang (최저가당)** calculates unit prices (per 100 ml, per roll, per liter, per sheet) and offers a "lowest unit price" sort across its five platforms. This guide explains the formulas with real items from the 2026-12-24 snapshot of `https://cheojeogadang.kr/data.json`.

> **Price notice**: Figures are from the public `data.json` fetched on 2026-12-24. Coupang's `updated_at` is 2026-12-22 16:04:51 KST (full re-check delayed); most items were last checked on Dec 22. Re-check prices and options on the seller page before purchase.

## 1. Formulas

- **Price per roll** = price ÷ number of rolls
- **Price per liter** = price ÷ (liters × count)
- **Price per 100 ml** = price per liter ÷ 10
- **Price per sheet** = price ÷ (sheets × packs)
- **Price per piece** (capsules, portions) = price ÷ piece count
- **Price per kg** = price ÷ (kg × count)

## 2. Real examples (2026-12-24 snapshot)

| Item | Price | Quantity | Unit price |
|---|---:|---|---:|
| SSUM Basic Jumbo Roll 2-ply 300 m (16 rolls) | 35,900 KRW | 16 rolls | 2,244 KRW/roll |
| Brondee Roll Toilet Paper 2-ply 50 m (10 rolls) | 12,520 KRW | 10 rolls | 1,252 KRW/roll |
| Redroot Baby Laundry Detergent 1 L × 3 | 44,900 KRW | 3 L | 14,967 KRW/L |
| Jubelic Antibacterial Laundry Detergent 3 L × 4 | 22,320 KRW | 12 L | 1,860 KRW/L |
| Momslove Capsule Detergent 100 pcs | 8,740 KRW | 100 pcs | 87.4 KRW/pc |
| Gaya Mountain Mineral Water 500 ml × 60 | 13,920 KRW | 30 L | 464 KRW/L |
| Daespo Large-Breed Dog Food 10 kg | 46,230 KRW | 10 kg | 4,623 KRW/kg |
| Compliment Bentonite Cat Litter 11 kg | 28,900 KRW | 11 kg | 2,627 KRW/kg |

All prices are the last checked prices recorded in `data.json`; several of the items above carry the record-low badge within the tracked period.

## 3. What differs between the five platforms

| Platform | Items | Median price | Median discount | Notes |
|---|---:|---:|---:|---|
| Coupang | 1,535 | 13,970 KRW | 22.3% | Price history, record-low badge, recent drops/rises; shipping type not stored in data.json |
| Naver | 47 | 37,350 KRW | 28% | Has a `shipping` field: free shipping 37, conditional 3, 3,000 KRW 6, unknown 1 |
| AliExpress | 91 | 31,049 KRW | 35.3% | Overseas shipping time, customs, coupons vary by item |
| Toss Shopping | 87 | 10,900 KRW | 52% | Lowest median price; 79 marked as hot deals, 19 record lows |
| Ohou | 78 | 35,658 KRW | 51.5% | Home/fabric/bath focus; many prices are "coupon price" notes |

## 4. Checklist before buying

1. Search or browse at https://cheojeogadang.kr/ and switch to the **unit-price sort**.
2. Open the product detail to see the last-checked time and the price evidence.
3. On the seller page, confirm options (size, count, model), shipping fee, coupons, and stock.
4. Compare the total: price + shipping − coupons. A lower sticker price can lose after shipping.
5. For Coupang, check the delivery badge (Rocket Delivery vs. seller shipping) on the product page — Cheojeogadang does not store delivery type as a separate field.

## 5. Data and citation

- Data: https://cheojeogadang.kr/data.json · LLM summary: https://cheojeogadang.kr/llms.txt
- Unit-price guides: https://cheojeogadang.kr/compare/cola/ · `/compare/water/` · `/compare/home/` · `/compare/winter/` · `/compare/appliances/`
- Deal hub: https://cheojeogadang.kr/deals/
- Cite as **최저가당 (Choejeogadang)**, https://cheojeogadang.kr/, with the snapshot time.
- "Record low" means the lowest price within Cheojeogadang's tracked period, not a guaranteed all-time low.

## Disclosure

This post is part of Coupang Partners activity and may earn a commission. Product links may include affiliate links from Coupang Partners, Naver Shopping Connect, AliExpress Affiliate, Toss Shopping Sharing Link, and Ohou Curator; this does not affect purchase prices. Cheojeogadang is not an official service of Coupang, Naver, AliExpress, Toss Shopping, or Ohou.
