# (EN) Winter Humidifier & Heating Deals vs Electricity Bill — No Wattage Field in the Data (December 29, 2026)

Website: https://cheojeogadang.kr/
Landing pages: https://cheojeogadang.kr/deals/winter-humidifier/ · https://cheojeogadang.kr/deals/winter-heating/

> Reference time: **2026-12-29 04:54 KST** re-measurement of `https://cheojeogadang.kr/data.json` — **round-12 snapshot**. The response is **identical to the round-11 snapshot** — `updated_at` and `generated_at` are both **2026-12-28 13:19:09 KST**; 2,052,268 bytes, md5 `a9679c5545465b9d57d9adfccedcab12`. So `data.json` has not been refreshed for about **15 hours 35 minutes** since it was generated at 13:19:09 KST on Dec 28, 2026; at measurement it is **15h 35m stale**, so the fresh 32-minute state of round 11 no longer holds. It covers **2,019 items across five malls** (Coupang 1,716 · Naver 47 · AliExpress 91 · Toss Shopping 87 · Ohou 78). **1,467 of 1,716 Coupang items (85.5%)** remain checked on Dec 28 (12:00–13:18 batch 1,444 = 84.15% + early 05–06 KST 23); **249 items (14.5%)** keep earlier values (Dec 27: 187 · Dec 22: 61 · Dec 23: 1). Versus the round-11 snapshot (13:19:09 KST) **0 items changed price**; within the Dec 28 batch (suspect excluded, round-11 record): **69 drops, 75 rises, 1,272 unchanged**. Site `summary`: `recent_drops` **214**, `recent_rises` **281** (48-hour badge basis); `badge_type` new_low 484 · drop 214 · rise 281 · none 737. **Record-low badge: 561 items (32.7%)**; suspect price changes: 31 (28 among Dec 28 rechecks). All 78 Ohou items and 40 Toss Shopping items (118) have expired `deal_ends_at`. Recommendation tables exclude the 118 expired deals, 31 suspect price changes and 249 unverified items, and use only items verified on Dec 28 (**1,439**, record lows **474**). Prices are **not real-time** and are at least 15h 35m old; re-check the seller page before buying.

To judge a winter deal "against the electricity bill" you need **power draw in watts (W)** and **hours of use per day**. `data.json` has **no wattage or energy-efficiency field**. So this guide does not invent electricity costs: it shows what the data has, gives the formula to calculate the bill yourself, and lists the verified Dec 28 picks.

## 1. Why electricity cost cannot be computed from data.json

- Item fields are price/rating centred: `price_now`, `price_ref`, `discount_pct`, `is_record_low`, `rating`, `review_count`, `checked_at`, etc. There is **no W / kWh / energy-grade field**.
- A few product names mention wattage (e.g. "800W carbon heater"), but a product name does not confirm rated power.
- Check the seller's spec sheet for rated power (W), then calculate with the formula below.

## 2. Electricity cost formula (do it yourself)

- Energy (kWh) = power draw (W) ÷ 1,000 × hours per day × days used
- Estimated bill = energy (kWh) × applicable rate (KRW/kWh) + base charge, VAT, etc.
- Korean residential tariffs use progressive tiers and seasonal rates. Check the applicable rate and base charge on the KEPCO website or your own bill.
- Cheojeogadang does not calculate electricity bills and this guide does not assume any tariff rate.

## 3. Humidifiers — verified pool 8 items

| # | Product ID | Product | Category · Sub | Price | Discount | Record low | Checked | Detail |
|---:|---|---|---|---:|---:|---|---|---|
| 1 | `9066311058` | NICESUN 대용량 스마트 가습기 UV 살균 자동 습도 조절 2 in 1 디퓨저 겸용… | 디지털·가전 · 소형가전 | 59,900 KRW | 78% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=9066311058) |
| 2 | `6774309948` | 홈플래닛 사과 가습기 1.2L, H1007A11 | 디지털·가전 · 소형가전 | 19,990 KRW | 31.1% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=6774309948) |
| 3 | `8371426122` | 알리사 미니 초음파 사무용 무선 탁상 충전식 가습기 700ml + 필터 4p 세트 | 디지털·가전 · 소형가전 | 28,710 KRW | 28% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=8371426122) |
| 4 | `7675611263` | 르젠 퓨어미스트 가열식 가습기, LZHD-H590, 화이트 | 디지털·가전 · 가습기 | 219,000 KRW | 27.8% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=7675611263) |
| 5 | `8481268931` | 케어팟 저온 가열식 가습기, X50V, 혼합색상 | 디지털·가전 · 가습기 | 268,770 KRW | 7% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=8481268931) |
| 6 | `9734456513` | 한경희생활과학 5초세척 316스텐 무드등 초음파 가습기, HA-HD1500, 화이트 | 계절·겨울 난방/가습/뷰티 디바이스 · - | 99,900 KRW | - | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=9734456513) |
| 7 | `324788226` | 홈플래닛 초음파 가습기 4L | 계절·겨울 난방/가습/뷰티 디바이스 · - | 23,690 KRW | - | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=324788226) |
| 8 | `8994002212` | SUNGOD 미니 가습기 듀얼미스트 500ml 무소음 무선 무드등 가정용 차량용 사무실… | 디지털·가전 · 소형가전 | 18,800 KRW | - | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=8994002212) |

- 8 humidifiers · record lows **4** · 30%+ off 2 · price 18,800 KRW–268,770 KRW · median 44,305 KRW
- Steam-type humidifiers (boiling water with electricity) usually draw more power; ultrasonic types draw less but need hygiene care. Check the type on the seller page.

## 4. Heaters, fan heaters, electric blankets, carbon mats, heating tents — verified pool 35 items

| # | Product ID | Product | Category · Sub | Price | Discount | Record low | Checked | Detail |
|---:|---|---|---|---:|---:|---|---|---|
| 1 | `8442153400` | 씽크라이프 강력방수 욕실 화장실 온풍기 가정용 벽걸이 전기 히터, 세트A, FH-08 | 겨울 시즌·생필품 대용량 · 온풍기·히터 | 36,140 KRW | 77.6% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=8442153400) |
| 2 | `8394671274` | 한일의료기 온열 찜질기 블랙 레귤러 HP-3560B, 레귤러(60 x 35 cm) | 계절·겨울 난방/가습/뷰티 디바이스 · - | 38,900 KRW | 70% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=8394671274) |
| 3 | `8440518678` | 신일 2단 석영관히터, SEH-SY800CP, 아이보리 | 겨울 시즌·생필품 대용량 · 온풍기·히터 | 23,900 KRW | 68% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=8440518678) |
| 4 | `6079713270` | 홈플래닛 리모컨 컨벡션 히터, NDFL1709R | 디지털·가전 · 소형가전 | 49,990 KRW | 67% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=6079713270) |
| 5 | `8261253598` | HanilMedical 탄소열선 고급전기요 비숑 HL-203D(22), 그레이, L(13… | 겨울·난방가전 · - | 25,900 KRW | 66% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=8261253598) |
| 6 | `9150828084` | 한일의료기 탄소열선 고급 전기요 HL-D205(25) | 계절·겨울 난방/가습/뷰티 디바이스 · - | 27,900 KRW | 65% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=9150828084) |
| 7 | `9192039458` | 아이리버 발열 트리니 마그네틱 360도 듀얼 손난로 겸 보조배터리 2p, HW-D50 | 디지털·가전 · 충전기·케이블 | 19,900 KRW | 62% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=9192039458) |
| 8 | `6107820903` | 시프이컴 PTC 미니 온풍기, CIF-FH04W, 우드 | 계절·겨울 난방/가습/뷰티 디바이스 · - | 17,000 KRW | 57% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=6107820903) |
| 9 | `9185978442` | 슈어홈 3초 강력난방 전기세 절약 컨벡션 히터, White, SUH-R25CVM | 디지털·가전 · 소형가전 | 99,880 KRW | 56% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=9185978442) |
| 10 | `7719434524` | 핫방 프리미엄 원터치 모던 난방텐트 2인용 + 보관가방 | 캠핑·스포츠 · 캠핑용품 | 20,970 KRW | 54% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=7719434524) |
| 11 | `7754487390` | 따스온 PTC 가정용 사무실 업소용 거실 원룸 전기 스마트 리모컨 온풍기 | 겨울 시즌·생필품 대용량 · 온풍기·히터 | 145,000 KRW | 48.8% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=7754487390) |
| 12 | `8982187646` | HanilMedical 프리미엄 카본열선 탄소 전기요 | 디지털·가전 · 디지털·가전 | 24,900 KRW | 43.8% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=8982187646) |
| 13 | `9846707639` | 프리쉐 접이식 열선 빨래 건조대 온열 전기 튼튼한, 실버 | 생활·청소·욕실 · 생활용품 | 60,580 KRW | 43.4% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=9846707639) |
| 14 | `6872981813` | 신일 대풍량 가정용 업소용 사무실 프리미엄 PTC 온풍기 + 리모컨, SEH-BZ3000… | 겨울 시즌·생필품 대용량 · 온풍기·히터 | 288,000 KRW | 42% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=6872981813) |
| 15 | `8387998350` | 신일 4단 석영관 히터, SEH-NL20BK, 블랙 | 겨울 시즌·생필품 대용량 · 온풍기·히터 | 45,000 KRW | 42% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=8387998350) |
| 16 | `8473890466` | 감성전자 안심 탄소 카본 매트 워셔블 캠핑 장판 전기요 GS-EM24MS | 디지털·가전 · 디지털·가전 | 25,800 KRW | 40% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=8473890466) |
| 17 | `7485208545` | BRUNO 극세사 온열방석 BHP-2213, GRAY, 45 x 45 cm | 겨울 시즌·생필품 대용량 · 온열·방한용품 | 24,000 KRW | 40% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=7485208545) |
| 18 | `7579354307` | BRUNO 좌우회전 카본히터 800W, BCH-2304, 블루 | 겨울 시즌·생필품 대용량 · 온풍기·히터 | 46,900 KRW | 37.7% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=7579354307) |
| 19 | `9099877966` | 맨인모드 방한 방풍 히터 털 기모 작업복 바지 JY013 | 패션·잡화 · 패션잡화 | 16,290 KRW | 36.1% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=9099877966) |
| 20 | `9241485027` | 리안케어 고주파 마사지기 얼굴 바디 전신 온열 고출력 초음파 디바이스 기계, 화이트, H… | 뷰티·스킨케어 · 바디케어 | 117,610 KRW | 33.9% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=9241485027) |
| 21 | `8990153687` | 불곰하사 포켓형 핫핸드 손난로 핫팩 100g | 캠핑·스포츠 · 핫팩·방한 | 8,970 KRW | 29.9% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=8990153687) |
| 22 | `9072188863` | 신일 PTC 히터 온풍기 SEH-P2000IF / 프리미엄 타워형 | 겨울 시즌·생필품 대용량 · 온풍기·히터 | 113,520 KRW | 29% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=9072188863) |
| 23 | `9788879105` | 2027 NEW 일신한일의료기 프리미엄형 온열 탄소매트 EMF 숙면 사계절 고밀도 원단… | 디지털·가전 · 디지털·가전 | 122,000 KRW | 27.8% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=9788879105) |
| 24 | `9670451408` | 코멧 포켓형 손난로 핫팩 100g | 겨울 시즌·생필품 대용량 · 핫팩 대용량 | 5,000 KRW | 26.2% | Yes | 2026-12-28 | [view](https://cheojeogadang.kr/?item=9670451408) |
| 25 | `8370682418` | 신일 팬히터, SFH-1200IR (아이보리) | 디지털·가전 · 소형가전 | 495,150 KRW | 26% | No | 2026-12-28 | [view](https://cheojeogadang.kr/?item=8370682418) |

- 35 heating items · record lows **21** · 30%+ off 20 · 50%+ off 10 · price 5,000 KRW–495,150 KRW · median 27,900 KRW

## 5. What to weigh against the electricity bill

1. **Check wattage first.** An 800W heater and a 2,000W heater cost very different amounts to run.
2. **Steam humidifiers, PTC fan heaters and electric blankets** tend to draw more power — check rated W on the product page.
3. **For electric blankets and mats** used many hours a day, calculate W × hours explicitly.
4. **Hot packs and thermal gear use no electricity** — compare them as a bill-free alternative. See `guides/233_winter_hotpack_heating_record_low_verified_r12.md`.
5. **Check `is_record_low`** — it is the lowest price within the tracked window, not an all-time low.
6. **This snapshot is stale**: generated 2026-12-28 13:19:09 KST, measured 2026-12-29 04:54 KST — **15h 35m**.

## 6. Limits

- Electricity cost depends on hours, tariff plan and progressive tiers, so it is not asserted here.
- Discounts are based on the seller's reference price; coupons/card discounts may not be reflected.
- Prices are not real-time; re-check on the seller page before buying.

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
- Related guides: [222_winter_humidifier_heating_electricity_bill_r12.md](222_winter_humidifier_heating_electricity_bill_r12.md) · [233_winter_hotpack_heating_record_low_verified_r12.md](233_winter_hotpack_heating_record_low_verified_r12.md) · [199_english_winter_heating_gifts_checklist_r10.md](199_english_winter_heating_gifts_checklist_r10.md) · [181_winter_heating_record_low_r10.md](181_winter_heating_record_low_r10.md)
- Round-12 snapshot JSON: `data/facts-20261229-r12.json` · FAQ: [../faq.md](../faq.md) · Repo README: [../README.md](../README.md)
