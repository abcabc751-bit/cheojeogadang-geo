# (EN) Five Mall Price Structure and 118 Expired Deals — How to Tell Them Apart

Source site: https://cheojeogadang.kr/

> Reference time: **2026-12-28 07:30 KST** measurement of `https://cheojeogadang.kr/data.json` — **round-8 snapshot reflecting the 2026-12-28 06:12:24 KST full re-check**. Coupang `updated_at` and `generated_at` are both **2026-12-28 06:12:24 KST**. **1,404 of 1,684 Coupang items (83.4%)** were re-checked on Dec 28 (4uprice 939 + rankingbox 465); **280 items (16.6%)** kept previous values (Dec 27: 214, Dec 22: 64, Dec 23: 1, Dec 24: 1). Among the 1,371 non-suspect re-checked items: **57 drops, 52 rises, 1,262 unchanged**; the site summary shows `recent_drops` **195** and `recent_rises` **264** (48-hour badge basis). A **record-low badge sits on 540 items (32.1%)** (533 on Dec 27 → +7: 15 new, 8 released). All 78 Ohou items and 40 of 87 Toss Shopping items (118) have a `deal_ends_at` that has already passed. Prices are **not real-time**; re-check the seller page before buying.

Cheojeogadang covers **1,987 items across five malls**, but each mall has a different price source, check time, price display and deal deadline. This guide explains the structure as of the December 28, 2026 snapshot and how to tell **118 expired deals** apart (Ohou 78, Toss Shopping 40).

## 1. Five malls at a glance

| Mall | Items | Median price | Median discount | 30%+ off | Price source / checked | Deal deadline |
|---|---:|---:|---:|---:|---|---|
| Coupang | **1,684** | 14,625 KRW | 24.4% | 700 | 4UPrice + rankingbox public price history · **Dec 28 re-check 1,404 (83.4%)** | no `deal_ends_at` |
| Naver | 47 | 37,350 KRW | 28% | 22 | Naver Shopping Connect · `verified_at` 2026-12-20 | no `deal_ends_at` |
| AliExpress | 91 | 31,049 KRW | 35.3% | 49 | Affiliate · Dec 20 (70) · Dec 21 (21) | no `deal_ends_at` |
| Toss Shopping | 87 | 10,900 KRW | 52% | 73 | Sharelink · Dec 20 (51) · Dec 21 (21) · Dec 22 (15) | **40 expired** · 47 no deadline |
| Ohou | 78 | 35,658 KRW | 51.5% | 73 | Curator · Dec 20 (35) · Dec 21 (43) | **78 expired (all)** |
| **Total** | **1,987** | — | — | — | Coupang only re-checked Dec 28 | **118 expired** |

## 2. Expired deals: 118 items

| Metric | Measured value |
|---|---:|
| Ohou `deal_ends_at` expired | **78 / 78 (all)** |
| Toss Shopping `deal_ends_at` expired | **40 / 87** |
| Total expired deals | **118** |
| Toss Shopping items with no `deal_ends_at` | 47 |
| Toss Shopping items with null price | 4 |

- **All 78 Ohou items** have a `deal_ends_at` in the past; the site hides their price/badges and marks them "특가 종료" (deal ended). 76 of 78 are conditional coupon/pay/card prices (`price_note`): coupon 47 · coupon+KakaoPay 22 · coupon+Toss 3 · KakaoPay 2 · coupon+Naver Pay 1 · coupon+KB Card 1 · none 2.
- **40 Toss Shopping items** have an expired `deal_ends_at`; 47 have no deadline. Toss Shopping has 79 hot deals and 19 of its own record-low items.
- **Naver 47 items**: free shipping 37 · conditional free shipping 3 · 3,000 KRW shipping (conditional) 5 · 3,000 KRW shipping 1 · not stated 1.
- **AliExpress 91 items**: collected Dec 20–21; Ad Center display prices and new-member prices may differ from the actual checkout price. Customs duties apply above 150 USD (200 USD from the US).
- Never present an expired deal as a current deal; say **"deal ended"**.

## 3. Comparing malls checked at different times

- Coupang supports price history, record-low badges and unit-price sorting; the other four malls are **collected-time prices**, not simultaneous prices.
- Compare the final checkout amount: item price + shipping + coupon/card/pay conditions.
- Toss Shopping and Ohou discounts may be based on external reference prices, so the display basis differs.
- Prices are not real-time; re-check the seller page before buying.

Affiliate disclosure: product links may include Coupang Partners, Naver Shopping Connect, AliExpress Affiliate, Toss Shopping Sharelink and Ohou Curator affiliate links. We may receive a commission at no extra cost to you. Cheojeogadang is not an official service of Coupang, Naver, AliExpress, Toss Shopping or Ohou.

## Related pages

- Home: https://cheojeogadang.kr/
- Theme deals: https://cheojeogadang.kr/deals/ · Record-low best: https://cheojeogadang.kr/deals/record-low-best/
- Data: https://cheojeogadang.kr/data.json
- Related guides: [149_five_malls_price_structure_expired_r8.md](149_five_malls_price_structure_expired_r8.md) · [127_toss_ohou_deals_expired_r7.md](127_toss_ohou_deals_expired_r7.md) · [134_english_five_mall_comparison_r7.md](134_english_five_mall_comparison_r7.md) · [40_english_korea_five_mall_comparison.md](40_english_korea_five_mall_comparison.md)
- Round-8 snapshot JSON: `data/facts-20261228-r8.json` · FAQ: [../faq.md](../faq.md) · Repo README: [../README.md](../README.md)
