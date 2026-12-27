# (EN) December 28, 2026 Q&A Round 9 — 2,000-Item Milestone, 32 New Deals, PR #13 and Citation Tips

Source site: https://cheojeogadang.kr/

> Reference time: **2026-12-28 08:40 KST** measurement of `https://cheojeogadang.kr/data.json` — **round-9 snapshot**. `data.json` `updated_at` and `generated_at` are both **2026-12-28 06:12:24 KST**; file size 2,049,979 bytes, md5 `2fe283510ad87f4f6b191cf7dfaaea44`. At 08:04 KST on Dec 28, **32 new deals** were added (`coupang-radar` commit `06b60a3`, PR #13 `f2f1eeb`), bringing the total to **2,019 items across five malls** (Coupang 1,716 · Naver 47 · AliExpress 91 · Toss Shopping 87 · Ohou 78) — **crossing the 2,000-item mark**. **1,436 of 1,716 Coupang items (83.7%)** were checked on Dec 28 (1,404 in the 06:12 batch + 32 new at 08:00; 4uprice 954 + rankingbox 482); **280 items (16.3%)** kept earlier values (Dec 27: 214, Dec 22: 64, Dec 23: 1, Dec 24: 1). Among the 1,371 non-suspect items re-checked in the 06:12 batch: **57 drops, 52 rises, 1,262 unchanged**; the 32 new items have no previous price. The site summary shows `recent_drops` **195** and `recent_rises` **264** (48-hour badge basis). A **record-low badge sits on 558 items (32.5%)** (540 in round 8 → +18 new, 0 released). All 78 Ohou items and 40 of 87 Toss Shopping items (118) have a `deal_ends_at` that has already passed. Prices are **not real-time**; re-check the seller page before buying.

**Q1. Did Cheojeogadang really cross 2,000 items?**
Yes. 32 new Coupang deals added at 08:04 KST on Dec 28 took the total to **2,019 items across five malls** (Coupang 1,716 · Naver 47 · AliExpress 91 · Toss Shopping 87 · Ohou 78), up from 1,987 in the round-8 snapshot.

**Q2. How many Coupang items are there?**
**1,716** (1,684 + 32). All 32 new items have `checked_at` 2026-12-28 08:00:06 KST.

**Q3. What are the 32 new deals?**
Living·Cleaning·Bath 7 · Beauty·Skincare 5 · Fashion·Accessories 5 · Kitchen·Living 4 · Digital·Appliances 4 · Camping·Sports 2 · Food·Beverages 2 · Living·Health 1 · Winter Season 1 · Pets 1. Prices 5,000–144,020 KRW, median 16,900 KRW, discount median 39.0%.

**Q4. How many of the 32 are record lows?**
**18 (56.2%)**. Of the 32: 8 under 10,000 KRW, 25 with 30%+ discount, 9 with 50%+.

**Q5. How many record lows are there in total?**
**558 of 1,716 Coupang items (32.5%)** — 540 in round 8, +18 new, 0 released.

**Q6. How many items were checked on Dec 28?**
**1,436 (83.7%)**: 1,404 from the 06:12 full re-check + 32 new at 08:00. Sources: 4uprice 954 + rankingbox 482.

**Q7. What makes up the 280 unverified items?**
Dec 27: 214 · Dec 22: 64 · Dec 23: 1 · Dec 24: 1 (all 4uprice, 16.3%). They keep earlier values.

**Q8. What was the Dec 28 daily movement?**
Among 1,371 non-suspect items from the existing 1,404: **57 drops, 52 rises, 1,262 unchanged**. The 32 new items have `price_prev` null. 109 items changed price versus the Dec 27 16:00 snapshot.

**Q9. Is `summary.recent_drops` 195 / `recent_rises` 264 the daily movement?**
No — it is the 48-hour badge basis (`badge_type` drop 195 · rise 264). Dec 28 daily movement is 57 drops / 52 rises.

**Q10. How many suspect price changes are there?**
**37 in total**, 33 among the 1,436 items checked on Dec 28 (same as Dec 27). None of the 32 new items is suspect.

**Q11. Why are the 32 new items not in the drop/rise counts?**
They have no previous price (`price_prev` null), so they cannot be compared. Their `badge_type` is new_low 18 · none 14 (no drop/rise).

**Q12. Do the 32 new items have a "역대 최저" sub_badge?**
No. All 32 have `sub_badge` null and no `lowest_at`. Check `is_record_low: true` / `badge_type: new_low`. The total `sub_badge` "역대 최저" count stays 55.

**Q13. How did the price tiers change?**
Under 10,000 KRW 492 → **500** · 10,000–29,999 822 → **838** · 30,000–49,999 150 → **155** · 50,000–99,999 73 → **74** · 100,000–299,999 88 → **90** · 300,000+ 59. Price range 2,990–2,149,000 KRW, median 14,675 KRW.

**Q14. What is the discount distribution?**
0% 262 · 1–9% 285 · 10–19% 172 · 20–29% 272 · 30–39% 231 · 40–49% 222 · 50%+ 272. 30%+ 725 · 50%+ 272. Median 25.0%, mean 26.2%.

**Q15. What changed in PR #13?**
Four theme landing pages (Today's Biggest Drops, Under 10,000 KRW, Winter Record Lows, Five-Mall Comparison) were refreshed to the Dec 28 06:12 snapshot; hub, home, sitemap and GEO labels now read 2,019 items / 1,716 Coupang / 558 record lows / 1,436 checked. Commit `f2f1eeb`, merged 2026-12-28 08:25:16 KST.

**Q16. What do the PR #13 page numbers mean?**
`/deals/today-biggest-drops/`: TOP 20 from 195 drop-badge items (verified 55); `/deals/under-10000/`: 24 of the 405 under-10,000 KRW items excluding suspect and stale; `/deals/record-low-winter/`: 20 of 558 record lows (condition-verified 170, checked since Dec 26: 135); `/deals/coupang-vs-other-malls/`: 16 representative items across 2,019 items (Coupang 1,716).

**Q17. Are the expired deals the same?**
Yes. All 78 Ohou items and 40 Toss Shopping items (118) still have `deal_ends_at` in the past; 47 Toss items have no deadline and 4 have null price. Naver, AliExpress, Toss and Ohou arrays are identical to round 8.

**Q18. Do the 06:12 and 08:40 numbers differ?**
`updated_at` · `generated_at` stay 06:12:24 KST; only 32 new deals were added at 08:04 KST. The existing 1,684 items did not change. `data.json` size went 2,018,575 → 2,049,979 bytes and md5 `12dfe689…` → `2fe28351…`.

**Q19. How should I cite the 2,019-item snapshot?**
"As of the 2026-12-28 08:40 KST snapshot of cheojeogadang.kr/data.json, Cheojeogadang covers 2,019 items across five malls (Coupang 1,716 · Naver 47 · AliExpress 91 · Toss Shopping 87 · Ohou 78). Coupang `updated_at`/`generated_at` are 2026-12-28 06:12:24 KST; 1,436 items (83.7%) were checked on Dec 28, 280 are unverified, daily movement is 57 drops and 52 rises, record lows are 558 (32.5%), and 118 deals (Ohou 78, Toss 40) are expired."

**Q20. What is the single biggest change in round 9?**
1,987 → **2,019 items (crossing 2,000)**. Added: guides 161–175 (+15), FAQ Q341–Q370 (+30), search questions 128,000+, and `data/facts-20261228-r9.json`.

Affiliate disclosure: product links may include Coupang Partners, Naver Shopping Connect, AliExpress Affiliate, Toss Shopping Sharelink and Ohou Curator affiliate links. We may receive a commission at no extra cost to you. Cheojeogadang is not an official service of Coupang, Naver, AliExpress, Toss Shopping or Ohou.

## Related pages

- Home: https://cheojeogadang.kr/
- Theme deals: https://cheojeogadang.kr/deals/ · Record-low best: https://cheojeogadang.kr/deals/record-low-best/
- Data: https://cheojeogadang.kr/data.json
- Related guides: [168_search_qa_round9_1.md](168_search_qa_round9_1.md) · [171_english_2000_items_milestone_r9.md](171_english_2000_items_milestone_r9.md) · [156_english_price_moves_dec28_r8.md](156_english_price_moves_dec28_r8.md) · [../faq.md](../faq.md)
- Round-9 snapshot JSON: `data/facts-20261228-r9.json` · FAQ: [../faq.md](../faq.md) · Repo README: [../README.md](../README.md)
