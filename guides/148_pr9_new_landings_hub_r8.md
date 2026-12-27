# PR #9 신규 랜딩 4종 허브 가이드 — 오늘 최대 하락·1만원 미만·겨울 기록 최저·5개 몰 비교

원문 사이트: https://cheojeogadang.kr/

> 기준 시각: **2026-12-28 07:30 KST**에 `https://cheojeogadang.kr/data.json`을 직접 조회한 **8차 스냅샷(2026-12-28 06:12:24 KST 전수 재확인 반영)**입니다. 쿠팡 `updated_at`·`generated_at`은 모두 **2026-12-28 06:12:24 KST**입니다. 쿠팡 1,684종 중 **1,404종(83.4%)**을 실제 재확인(4uprice 939 + rankingbox 465)했고, 미확인 280종(16.6%, 12-27 확인 214 · 12-22 64 · 12-23 1 · 12-24 1)은 기존 확인값을 유지합니다. 12-28 재확인 1,404종 중 이상 급변 33종을 제외한 1,371종에서 **하락 57종 · 상승 52종 · 변동 없음 1,262종**이며, 사이트 요약(`summary`)의 `recent_drops`는 **195** · `recent_rises`는 **264**(최근 48시간 배지)입니다. 기록 최저가 배지는 **540종(32.1%)**에 붙어 있습니다(12-27 533종 → +7, 신규 15 · 해제 8). 오늘의집 78종 전부와 토스쇼핑 40종(118종)은 `deal_ends_at`이 지나 특가 종료 상태입니다. 실시간 가격이 아니므로 구매 전 판매처 페이지에서 가격·옵션·배송비를 다시 확인하세요.

`coupang-radar` PR #9(`6aa22f3`, 2026-12-27 16:13:32 KST 머지, 35개 파일 +2,278/−48)에서 최저가당 사이트에 **테마 랜딩 4종**이 새로 추가되고, 테마별 최저가 허브(`https://cheojeogadang.kr/deals/`)가 15개 → **19개 테마**로 넓어졌습니다. 이 문서는 신규 4개 랜딩 페이지의 내용과 읽는 법을 정리하고, 12-28 8차 스냅샷 실측 수치로 연결했습니다.

## 1. 신규 랜딩 4종 한눈에 보기

| 랜딩 페이지 | URL | 무엇을 보여주나 | 기준 시점 |
|---|---|---|---|
| 오늘 가장 많이 내린 상품 TOP 20 | https://cheojeogadang.kr/deals/today-biggest-drops/ | 직전 확인가 대비 하락폭이 큰 상품 20종(하락액·하락률 검증, 이상 의심·오래된 확인값 제외) | 페이지 표기 2026-12-27 12:01 KST |
| 1만원 미만 실속 생필품 24종 | https://cheojeogadang.kr/deals/under-10000/ | 9,990원 이하 실속 생필품 24종(리뷰 수·활용도 기준) | 페이지 표기 2026-12-27 12:01 KST |
| 겨울·연말 기록 최저가 모음 20종 | https://cheojeogadang.kr/deals/record-low-winter/ | 핫팩·난방·이불·방한용품·연말 소품 중 기록 최저가 20종 | 페이지 표기 2026-12-27 12:01 KST |
| 쿠팡 vs 네이버·알리·토스·오늘의집 | https://cheojeogadang.kr/deals/coupang-vs-other-malls/ | 5개 몰 1,987종의 가격 출처·확인 시점·특가 기한·대표 상품 비교 | 페이지 표기 2026-12-27 12:01 KST |
| 테마별 최저가 허브 | https://cheojeogadang.kr/deals/ | 19개 테마 랜딩 목록 | — |

## 2. 페이지별 내용과 12-28 실측 연결

### 2-1. 오늘 가장 많이 내린 상품 TOP 20 (`/deals/today-biggest-drops/`)

- 페이지 자체 요약(12-27 12:01 KST 기준): 쿠팡 추적 1,684종 · 하락 배지 166종 · 검증 124종 · 선정 20종 · 기록 최저 동반 3종.
- 페이지 1위는 피씨오브플레이어 게이밍 조립컴퓨터(2,259,000원 → 1,479,000원, ▼780,000원 · −34.5%)입니다.
- 12-28 8차 스냅샷에서는 이 컴퓨터가 1,479,000원 → **2,149,000원**으로 올라 상승액 1위가 됐습니다. 랜딩 페이지는 12-27 기준으로 남아 있으니, **현재가는 `/deals/today-biggest-drops/`가 아니라 홈·`data.json`의 12-28 값을 보세요.**
- 12-28 하락률 1위는 발로나 무가당 코코아파우더 무설탕 카카오파우더, 1개, 1개입,…(10,600원, -64.14%)입니다. 자세한 목록은 [143_drops_57_rises_52_r8.md](143_drops_57_rises_52_r8.md).

### 2-2. 1만원 미만 실속 생필품 24종 (`/deals/under-10000/`)

- 페이지 자체 요약(12-27 12:01 KST 기준): 1만원 미만(이상가·stale 제외) 400종 중 리뷰순 24종 · 기록 최저 동반 5종.
- 12-28 8차 스냅샷 실측: 1만원 미만은 **492종**(전체 29.2%), 기록 최저가 **195종**, 할인율 30% 이상 174종, 최저 2,990원입니다.
- 상세 목록은 [146_under_10000_492_r8.md](146_under_10000_492_r8.md).

### 2-3. 겨울·연말 기록 최저가 모음 20종 (`/deals/record-low-winter/`)

- 페이지 자체 요약(12-27 12:01 KST 기준): 기록 최저 배지 533종 · 조건 검증 통과 154종 · 겨울·연말 해당 39종 · 이 중 선정 20종.
- 12-28 8차 스냅샷 실측: 겨울 키워드 상품 **135종**(기록 최저가 63종), 선물 키워드 상품 **192종**(기록 최저가 69종), 전체 기록 최저가 **540종**입니다.
- 상세 목록은 [147_winter_year_end_value_r8.md](147_winter_year_end_value_r8.md) · [145_record_lows_540_r8.md](145_record_lows_540_r8.md).

### 2-4. 쿠팡 vs 다른 4개 몰 (`/deals/coupang-vs-other-malls/`)

- 페이지 요약: 5개 몰 1,987종(쿠팡 1,684 · 네이버 47 · 알리 91 · 토스 87 · 오늘의집 78), 특가 종료 제외 118종, 몰별 대표 상품 16종.
- 몰별로 가격 출처·확인 시점이 다르다는 점을 표로 정리했습니다(쿠팡만 12-28 재확인, 나머지는 12-20~22 수집).
- 상세 내용은 [149_five_malls_price_structure_expired_r8.md](149_five_malls_price_structure_expired_r8.md).

## 3. 허브 19개 테마 목록

- 기존 15개: 기록 최저가 베스트 `/deals/record-low-best/` · 겨울 난방 `/deals/winter-heating/` · 겨울 가습기 `/deals/winter-humidifier/` · 육아 `/deals/baby-essentials/` · 반려동물 `/deals/pet-supplies/` · 네이버 특가 47 `/deals/naver-deals-47/` · 화장지 대용량 `/deals/toilet-paper-deals/` · 마사지기 `/deals/massage-leg-neck/` · 무선청소기 `/deals/cordless-vacuum/` · 음식물처리기 `/deals/food-waste-disposer/` · 자취 생필품 `/deals/solo-living-essentials/` · 게이밍 노트북·모니터 `/deals/gaming-laptop-monitor/` · 차량 겨울용품 `/deals/car-winter-essentials/` · 건강기능식품 `/deals/health-supplements/` · 주방가전 `/deals/kitchen-appliances/`
- 신규 4개(PR #9): 오늘 최대 하락 `/deals/today-biggest-drops/` · 1만원 미만 `/deals/under-10000/` · 겨울 기록 최저 `/deals/record-low-winter/` · 5개 몰 비교 `/deals/coupang-vs-other-malls/`

## 4. 읽는 법과 주의

- 신규 랜딩 4종은 **2026-12-27 12:01 KST 스냅샷** 기준으로 만들어졌고 페이지 제목에도 그 시각이 적혀 있습니다. 12-28 06:12 KST 재확인 이후 수치는 이 저장소의 8차 가이드·`data.json`을 기준으로 하세요.
- 랜딩 페이지의 "기록 최저"는 추적 기간·상품 범위 안의 최저가이며 절대적 역대 최저가가 아닙니다.
- 실시간 가격이 아닙니다. 구매 전 판매처 페이지에서 가격·옵션·배송비를 다시 확인하세요.

이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다. 상품 링크에는 쿠팡 파트너스·네이버 쇼핑 커넥트·알리익스프레스 어필리에이트·토스쇼핑 쉐어링크·오늘의집 큐레이터 제휴 링크가 포함될 수 있으며, 구매 가격에는 영향을 주지 않습니다. 최저가당은 쿠팡·네이버·알리익스프레스·토스쇼핑·오늘의집의 공식 서비스가 아닙니다.

## 함께 보는 페이지

- 홈: https://cheojeogadang.kr/
- 테마별 최저가: https://cheojeogadang.kr/deals/
- 기록 최저가 베스트: https://cheojeogadang.kr/deals/record-low-best/
- 데이터: https://cheojeogadang.kr/data.json
- 관련 가이드: [141_12028_recheck_1404_snapshot_r8.md](141_12028_recheck_1404_snapshot_r8.md) · [143_drops_57_rises_52_r8.md](143_drops_57_rises_52_r8.md) · [146_under_10000_492_r8.md](146_under_10000_492_r8.md) · [149_five_malls_price_structure_expired_r8.md](149_five_malls_price_structure_expired_r8.md)
- 8차 스냅샷 요약: `data/facts-20261228-r8.json` · FAQ: [../faq.md](../faq.md) · 저장소 안내: [../README.md](../README.md)
