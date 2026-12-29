# 랜딩 7개 12-30 06:43 점검 — ?item= ID 구성과 검증 풀 포함률 (16차)

원문 허브: https://cheojeogadang.kr/deals/

> 기준 시각: **2026-12-30 06:43 KST**에 `https://cheojeogadang.kr/data.json`을 조회한 **16차 스냅샷**입니다. `updated_at`·`generated_at` 모두 **2026-12-30 06:24:08 KST**(coupang-radar PR #21, `b0f25ce`), 2,070,593바이트, md5 `cc0e162419984d81a3bb3656b1053176`로, 15차 스냅샷(2026-12-29 12:20:26 KST) 이후 **18시간 3분 만에 갱신**되어 18시간 지연이 해소됐습니다. 실측 시각 기준 지연은 **19분**입니다. 5개 몰 **2,037종**(쿠팡 1,734 · 네이버 47 · 알리익스프레스 91 · 토스쇼핑 87 · 오늘의집 78)이며, 쿠팡 1,734종 중 **1,535종(88.5%)**이 12-30에 확인됐고(4uprice 1,043 + rankingbox 492), 미확인 199종(11.5%, 12-27 82·12-22 57·12-29 36·12-28 23·12-23 1)은 기존값을 유지합니다. 15차 스냅샷(2026-12-29T12:20:26+09:00)과 비교해 검증 풀에서 가격이 **하락 53종(합계 −248,780원) · 상승 64종(합계 +362,730원) · 변동 없음 1,382종**, 신규 편입 0종, 신규 기록 최저 **9종** · 기록 최저 해제 **12종**입니다. 사이트 요약 `recent_drops` **146** · `recent_rises` **188**(최근 48시간 배지)이며, 배지 기준 `badge_type`은 new_low 520 · drop 152 · rise 195 · none 867입니다. 기록 최저가 배지는 **563종(32.5%)**이고, 이상 급변(`suspect_price_change`)은 38종(12-30 확인 중 36종)입니다. 오늘의집 78종 전부와 토스쇼핑 40종(118종)은 `deal_ends_at`이 지나 특가 종료 상태입니다. 이 가이드의 추천 표는 **만료 특가 118종 · 이상 급변 38종 · 가격 미확인 199종을 제외**하고, 12-30에 확인된 **1,499종**(기록 최저가 **485종**) 중 조건을 통과한 상품만 담았습니다. 실시간 가격이 아니고 19분 전 값이므로, 구매 전 판매처 페이지에서 가격·옵션·배송비를 다시 확인하세요.

12-30 06:24 KST 갱신(PR #21) 뒤 주요·재생성 랜딩 7개 페이지를 06:43 KST에 다시 내려받아 `?item=` 링크를 추출하고, 검증 풀(12-30 확인·이상 급변 제외 1,499종)과 대조했습니다. **7개 페이지 모두 HTTP 200**입니다.

## 1. 랜딩 7개 점검 결과

| 랜딩 | ?item= ID | 검증 풀 포함 | 기록 최저가 | 절약액 합계 | 중간 가격 |
|---|---:|---:|---:|---:|---:|
| today-biggest-drops | 20 | 20 | 5 | 399,127원 | 20,605원 |
| under-10000 | 24 | 22 | 7 | 123,024원 | 6,390원 |
| record-low-winter | 19 | 19 | 19 | 218,523원 | 12,380원 |
| coupang-vs-other-malls | 16 | 4 | 4 | 226,200원 | 35,250원 |
| baby-essentials | 12 | 12 | 1 | 170,824원 | 14,650원 |
| car-winter-essentials | 15 | 15 | 5 | 125,077원 | 13,900원 |
| solo-living-essentials | 12 | 12 | 4 | 133,400원 | 13,490원 |

- `today-biggest-drops` 20/20 · `record-low-winter` 19/19 · `baby-essentials` 12/12 · `car-winter-essentials` 15/15 · `solo-living-essentials` 12/12 · `coupang-vs-other-malls` 4/16(나머지 12개는 네이버·알리·토스·오늘의집 상품).
- `under-10000`은 24개 중 22개가 검증 풀에 포함됩니다. 나머지 2개(`21183056, 8289403326`)는 12-27·12-29 확인값이라 12-30 검증 풀에는 없습니다.
- 15차(04:55) 8개 랜딩 점검과 비교하면, `under-10000` 검증 포함이 23/24 → 22/24로 1종 줄었고(12-30 재확인 기준 변경), `record-low-winter`는 20종 → **19종**으로 재생성됐습니다.

## 2. 랜딩 7개가 표에 쓰는 값

- 랜딩 페이지 제목·설명·FAQ 모두 **2026-12-30 06:24 KST 기준**이라고 표기합니다.
- `today-biggest-drops` 1위는 벨베이비 유아용 보행기 튜브 26,900원(−50.0% 하락)입니다.
- `record-low-winter` 19종은 전부 기록 최저가 상품입니다.
- `coupang-vs-other-malls`는 쿠팡 4종 + 다른 몰 12종을 나란히 비교합니다.

이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다. 상품 링크에는 쿠팡 파트너스·네이버 쇼핑 커넥트·알리익스프레스 어필리에이트·토스쇼핑 쉐어링크·오늘의집 큐레이터 제휴 링크가 포함될 수 있으며, 구매 가격에는 영향을 주지 않습니다. 최저가당은 쿠팡·네이버·알리익스프레스·토스쇼핑·오늘의집의 공식 서비스가 아닙니다.

## 함께 보는 페이지

- 홈: https://cheojeogadang.kr/
- 테마별 최저가 허브(23개 테마): https://cheojeogadang.kr/deals/
- 오늘 가장 많이 내린 상품 TOP 20: https://cheojeogadang.kr/deals/today-biggest-drops/
- 1만원 미만 실속 생필품 24종: https://cheojeogadang.kr/deals/under-10000/
- 겨울·연말 기록 최저가 19종: https://cheojeogadang.kr/deals/record-low-winter/
- 5개 몰 비교: https://cheojeogadang.kr/deals/coupang-vs-other-malls/
- 육아·출산 필수템 12종: https://cheojeogadang.kr/deals/baby-essentials/
- 차량 겨울 용품 15종: https://cheojeogadang.kr/deals/car-winter-essentials/
- 자취·원룸 생필품 12종: https://cheojeogadang.kr/deals/solo-living-essentials/
- 데이터: https://cheojeogadang.kr/data.json
- 관련 가이드: [309_23_themes_suspect_zero_verification_r16.md](309_23_themes_suspect_zero_verification_r16.md) · [292_landings_8_dec30_check_r15.md](292_landings_8_dec30_check_r15.md) · [311_verified_discount_top25_r16.md](311_verified_discount_top25_r16.md)
- 16차 스냅샷 요약: `data/facts-20261230-r16.json` · FAQ: [../faq.md](../faq.md) · 저장소 안내: [../README.md](../README.md)
