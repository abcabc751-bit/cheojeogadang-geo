# (EN) PR #13 Updated Theme Landing Pages (4) and Category · Price Structure After 32 New Deals — December 28, 2026

Source site: https://cheojeogadang.kr/

> Reference time: **2026-12-28 08:40 KST** measurement of `https://cheojeogadang.kr/data.json` — **round-9 snapshot**. `data.json` `updated_at` and `generated_at` are both **2026-12-28 06:12:24 KST**; file size 2,049,979 bytes, md5 `2fe283510ad87f4f6b191cf7dfaaea44`. At 08:04 KST on Dec 28, **32 new deals** were added (`coupang-radar` commit `06b60a3`, PR #13 `f2f1eeb`), bringing the total to **2,019 items across five malls** (Coupang 1,716 · Naver 47 · AliExpress 91 · Toss Shopping 87 · Ohou 78) — **crossing the 2,000-item mark**. **1,436 of 1,716 Coupang items (83.7%)** were checked on Dec 28 (1,404 in the 06:12 batch + 32 new at 08:00; 4uprice 954 + rankingbox 482); **280 items (16.3%)** kept earlier values (Dec 27: 214, Dec 22: 64, Dec 23: 1, Dec 24: 1). Among the 1,371 non-suspect items re-checked in the 06:12 batch: **57 drops, 52 rises, 1,262 unchanged**; the 32 new items have no previous price. The site summary shows `recent_drops` **195** and `recent_rises` **264** (48-hour badge basis). A **record-low badge sits on 558 items (32.5%)** (540 in round 8 → +18 new, 0 released). All 78 Ohou items and 40 of 87 Toss Shopping items (118) have a `deal_ends_at` that has already passed. Prices are **not real-time**; re-check the seller page before buying.

## 1. The four landing pages refreshed in PR #13 (Dec 28 08:25 KST merge, commit `f2f1eeb`)

| Page | URL | What the page now says (Dec 28 06:12 snapshot) |
|---|---|---|
| Today's Biggest Drops TOP 20 | https://cheojeogadang.kr/deals/today-biggest-drops/ | Coupang tracked 1,716 · drop badge 195 · verified 55 · selected 20 · 9 also record lows |
| Under 10,000 KRW Essentials 24 | https://cheojeogadang.kr/deals/under-10000/ | Coupang tracked 1,716 · under 10,000 KRW (excluding suspect/stale) **405** · 24 by reviews · 5 also record lows · max 8,900 KRW |
| Winter·Year-End Record Lows 20 | https://cheojeogadang.kr/deals/record-low-winter/ | Record-low badge **558** · condition-verified 170 · checked since Dec 26: 135 · selected 20 |
| Coupang vs Naver·Ali·Toss·Ohou | https://cheojeogadang.kr/deals/coupang-vs-other-malls/ | Five malls **2,019** (Coupang 1,716 · Naver 47 · Ali 91 · Toss 87 · Ohou 78) · 118 expired deals excluded · 16 representative items |

The hub https://cheojeogadang.kr/deals/ (19 themes), the home page, the sitemap and the GEO labels were updated to 2,019 items / 1,716 Coupang / 558 record lows / 1,436 checked (08:00:06).

## 2. Notes on each page

- **Today's Biggest Drops**: re-selected from the 195 drop-badge items, verified 55. No. 1 is the Riderlink all-in-one smart helmet 168,000 → 121,410 KRW (▼46,590 KRW, −27.7%, record low), followed by Frish folding heated drying rack 60,580 KRW (▼46,410) and Darum smart trash bin 36,600 KRW (▼36,300).
- **Under 10,000 KRW**: the page's "405 items" equals the 500 items under 10,000 KRW in `data.json`, minus 18 suspect items (482) and minus stale `source_as_of` items (405).
- **Winter·Year-End Record Lows**: the previous version had 6 problematic items (suspect hot pack `7746926863`, stale, price-rise and Dec 25-checked items); PR #13 replaced them with 6 clean Dec 28 record lows.
- **Five-mall comparison**: two Coupang representative items were replaced (IDs `9352340487` and `8394671274`); 4 Coupang representatives are record lows. Expired deals (Toss 40 + Ohou 78 = 118) remain excluded and labelled as ended.

## 3. Category and price structure after the 32 new deals

| Price tier | Round 8 | Round 9 |
|---|---:|---:|
| Under 10,000 KRW | 492 | **500** |
| 10,000–29,999 KRW | 822 | **838** |
| 30,000–49,999 KRW | 150 | **155** |
| 50,000–99,999 KRW | 73 | **74** |
| 100,000–299,999 KRW | 88 | **90** |
| 300,000 KRW+ | 59 | **59** |
| Total | 1,684 | **1,716** |

- Price range 2,990–2,149,000 KRW, median 14,675 KRW.
- Discount distribution: 0% 262 · 1–9% 285 · 10–19% 172 · 20–29% 272 · 30–39% 231 · 40–49% 222 · 50%+ 272. Discount 20%+ 997 · 30%+ 725 · 50%+ 272. Median 25.0% (positive only 29.9%), mean 26.2%.
- Categories 56 · subcategories 168. Leaders: Living·Cleaning·Bath 186 · Beauty·Skincare 174 · Digital·Appliances 172 · Baby·Birth 141 · Food·Beverages 113 · Pets 113 · Kitchen·Living 103 · Fashion·Accessories 97 · Car 83 · Kids Fashion 83 · Camping·Sports 67 · Toys·Hobbies 49 · Stationery·Office 46 · Kitchen·Large Appliances·Digital 45 · Winter Season 39 · Health Supplements 36 · Living·Health 30.
- Rating: 799 items with rating, 803 with review count, 4,467,242 reviews in total.
- Sources: 4uprice 1,234 · rankingbox 482; `source_as_of` stale 391; `lowest_at` 376; `sub_badge` "역대 최저" 55.

## 4. What changed compared to the PR #9 landing pages (Dec 27 12:01 basis)

| | PR #9 (merged Dec 27 16:13) | PR #13 (merged Dec 28 08:25) |
|---|---|---|
| Snapshot | Dec 27 12:01:14 KST | **Dec 28 06:12:24 KST** |
| Scale | 1,987 items (Coupang 1,684) | **2,019 items (Coupang 1,716)** |
| Record lows | 533 | **558** |
| Under 10,000 KRW (page) | 24 selected | **24 selected out of 405** (max 8,900 KRW) |
| Winter record lows | 20 (some suspect) | **20 out of 558** (6 replaced) |
| Five-mall comparison | Coupang 1,684 | **Coupang 1,716** (2 reps replaced) |

## 5. Caveats

- "Today" on these pages means the **2026-12-28 06:12 KST snapshot**, not real-time prices.
- Page-own filters ("verified 55", "condition-verified 170", "checked since Dec 26: 135") are not the same as raw `data.json` counts (record lows 558, under 10,000 KRW 500). Cite them separately.
- 118 expired deals are still expired.

Affiliate disclosure: product links may include Coupang Partners, Naver Shopping Connect, AliExpress Affiliate, Toss Shopping Sharelink and Ohou Curator affiliate links. We may receive a commission at no extra cost to you. Cheojeogadang is not an official service of Coupang, Naver, AliExpress, Toss Shopping or Ohou.

## Related pages

- Home: https://cheojeogadang.kr/
- Theme deals: https://cheojeogadang.kr/deals/ · Record-low best: https://cheojeogadang.kr/deals/record-low-best/
- Data: https://cheojeogadang.kr/data.json
- Related guides: [165_pr13_landings_hub_r9.md](165_pr13_landings_hub_r9.md) · [159_english_pr9_landing_hub_r8.md](159_english_pr9_landing_hub_r8.md) · [171_english_2000_items_milestone_r9.md](171_english_2000_items_milestone_r9.md) · [173_english_new_record_lows_18_r9.md](173_english_new_record_lows_18_r9.md)
- Round-9 snapshot JSON: `data/facts-20261228-r9.json` · FAQ: [../faq.md](../faq.md) · Repo README: [../README.md](../README.md)
