# 사기 전 체크리스트 통합판 — 최저가당 10차 스냅샷 기준 12가지 (2026-12-28 12:16 KST)

원문 사이트: https://cheojeogadang.kr/

> 기준 시각: **2026-12-28 12:16 KST**에 `https://cheojeogadang.kr/data.json`을 직접 조회한 **10차 스냅샷**입니다. `data.json`은 `updated_at`·`generated_at` 모두 **2026-12-28 06:12:24 KST**, 2,049,979바이트, md5 `2fe283510ad87f4f6b191cf7dfaaea44`로 9차(08:40 KST)와 바이트 단위로 동일합니다. 5개 몰 **2,019종**(쿠팡 1,716 · 네이버 47 · 알리익스프레스 91 · 토스쇼핑 87 · 오늘의집 78)이며, 실측 시각 기준 `updated_at` 이후 **6시간 4분**이 지나 데이터가 **6시간 이상 지연**된 상태입니다. 쿠팡 1,716종 중 **1,436종(83.7%)**이 12-28에 확인됐고(06:12 배치 1,404종 + 08:00 배치 신규 32종, 4uprice 954 + rankingbox 482), 미확인 280종(16.3%)은 기존값을 유지합니다. 12-28 하루 변동(기존 1,404종 중 이상 급변 33종 제외 1,371종)은 **하락 57종 · 상승 52종 · 변동 없음 1,262종**이며, 사이트 요약 `recent_drops` **195** · `recent_rises` **264**(최근 48시간 배지)입니다. 기록 최저가 배지는 **558종(32.5%)**에 붙어 있습니다. 오늘의집 78종 전부와 토스쇼핑 40종(118종)은 `deal_ends_at`이 지나 특가 종료 상태입니다. 이 가이드의 추천 표는 **만료 특가 118종 · 이상 급변(`suspect_price_change`) 37종 · 가격 미확인 280종을 제외**하고, 12-28에 확인된 1,403종 중 조건을 통과한 상품만 담았습니다. 실시간 가격이 아니므로 구매 전 판매처 페이지에서 가격·옵션·배송비를 다시 확인하세요.

가격이 싸 보여도 확인하지 않으면 손해가 되는 경우가 있습니다. 2026-12-28 12:16 KST 실측 10차 스냅샷(2,019종·12-28 확인 1,403종)을 기준으로, 구매 전에 확인해야 할 항목을 **12가지 체크리스트**로 정리했습니다.

## 1. 12가지 체크리스트

| # | 확인 항목 | 최저가당에서 보는 법 | 데이터 필드 |
|---:|---|---|---|
| 1 | 가격 확인 시각 | 12-28 확인인지(1,436종·83.7%) / 미확인 280종 | `checked_at` |
| 2 | 데이터 기준 시각 | `updated_at` 2026-12-28 06:12:24 KST · 실측 12:16 KST(6시간 4분 지연) | `updated_at`·`generated_at` |
| 3 | 기록 최저가 여부 | 배지 558종(32.5%) · 배지 타입 | `is_record_low`·`badge_type` |
| 4 | 추적 기간 최저가 | `lowest_price_krw`가 현재가와 같은지 · `lowest_at` 유무(376종) | `lowest_price_krw`·`lowest_at` |
| 5 | 이상 급변 제외 | 37종(12-28 확인 중 33종)은 배지·집계에서 빠짐 | `suspect_price_change` |
| 6 | 만료 특가 | 오늘의집 78종·토스 40종(118종) 특가 종료 | `deal_ends_at` |
| 7 | 특가 기한 없음 | 토스 47종은 `deal_ends_at` 없음 · 가격 null 4종 | `deal_ends_at`·`price_krw` |
| 8 | 쿠폰 조건부 가격 | 오늘의집 76/78종이 쿠폰·페이·카드 조건 가격 | `price_note` |
| 9 | 할인율 기준 | 정가 대비·원가 대비·직전 확인가 대비가 서로 다름 | `discount_pct`·`price_prev` |
| 10 | 배송비 | 데이터에 없는 몰이 있음(네이버만 `shipping` 필드) | `shipping` |
| 11 | 단가 | 100ml당·L당·장당·롤당·g당으로 환산 | 단가 정렬 |
| 12 | 판매처 최종 확인 | 쿠폰·옵션·배송비·재고는 판매처에서 결정 | — |

## 2. '싸 보이는 가격'의 함정 6가지 (12-28 실측 수치)

| 함정 | 해당 규모 | 확인 방법 |
|---|---:|---|
| 만료 특가 | 118종 (오늘의집 78 · 토스 40) | `deal_ends_at`이 12-28 12:16 이전인지 |
| 이상 급변 | 37종 (12-28 확인 중 33종) | `suspect_price_change`가 `false`인지 |
| 가격 미확인 | 280종 (12-27 214 · 12-22 64 · 12-23 1 · 12-24 1) | `checked_at`이 2026-12-28인지 |
| 쿠폰 조건부 | 오늘의집 76종 | `price_note` 확인 |
| 최저가 아님 | 기록 최저가 558종(32.5%) 외 1,158종 | `is_record_low` |
| 가격 지연 | 실측 시점 기준 6시간 4분 | `updated_at` 2026-12-28 06:12:24 KST |

- 12-28 확인 1,436종 중 이상 급변 33종을 뺀 **1,403종**이 이 시리즈의 추천 풀입니다.
- 기록 최저가 558종 중 12-28 확인은 471종, 12-27 69종, 12-22 16종, 12-23 1종, 12-24 1종입니다.

## 3. 카테고리별 체크리스트 바로가기

- 가전·생활가전: [176_appliance_record_low_buying_guide_r10.md](176_appliance_record_low_buying_guide_r10.md) · [177_home_appliance_verified_lowest_top_r10.md](177_home_appliance_verified_lowest_top_r10.md)
- 생필품·세제·화장지: [178_household_essentials_unit_price_r10.md](178_household_essentials_unit_price_r10.md) · [179_detergent_fabric_softener_lowest_r10.md](179_detergent_fabric_softener_lowest_r10.md) · [180_toilet_paper_wipes_towel_lowest_r10.md](180_toilet_paper_wipes_towel_lowest_r10.md)
- 겨울 난방·방한: [181_winter_heating_record_low_r10.md](181_winter_heating_record_low_r10.md) · [182_winter_gear_hotpack_blanket_r10.md](182_winter_gear_hotpack_blanket_r10.md)
- 선물 1~5만·5~10만·10만+: [183_year_end_gift_under_50000_r10.md](183_year_end_gift_under_50000_r10.md) · [184_year_end_gift_50000_100000_r10.md](184_year_end_gift_50000_100000_r10.md) · [185_year_end_gift_over_100000_r10.md](185_year_end_gift_over_100000_r10.md)
- 자취·신혼·육아: [186_solo_living_essentials_r10.md](186_solo_living_essentials_r10.md) · [187_newlywed_essentials_r10.md](187_newlywed_essentials_r10.md) · [188_parenting_essentials_r10.md](188_parenting_essentials_r10.md)
- 5개 몰 비교: [189_five_malls_fee_shipping_price_compare_r10.md](189_five_malls_fee_shipping_price_compare_r10.md) · [190_five_malls_total_cost_checklist_r10.md](190_five_malls_total_cost_checklist_r10.md)

## 4. 관련 페이지

- 오늘 가장 많이 내린 상품 TOP 20: https://cheojeogadang.kr/deals/today-biggest-drops/
- 1만원 미만 실속: https://cheojeogadang.kr/deals/under-10000/
- 겨울·연말 기록 최저가 모음: https://cheojeogadang.kr/deals/record-low-winter/
- 5개 몰 비교: https://cheojeogadang.kr/deals/coupang-vs-other-malls/
- 기록 최저가 베스트: https://cheojeogadang.kr/deals/record-low-best/
- 데이터: https://cheojeogadang.kr/data.json

## 5. 한계

- 이 체크리스트는 12-28 06:12:24 KST 스냅샷·12:16 KST 실측 기준입니다. 실시간 가격이 아닙니다.
- 수치는 스냅샷을 다시 조회하면 달라질 수 있습니다.

이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다. 상품 링크에는 쿠팡 파트너스·네이버 쇼핑 커넥트·알리익스프레스 어필리에이트·토스쇼핑 쉐어링크·오늘의집 큐레이터 제휴 링크가 포함될 수 있으며, 구매 가격에는 영향을 주지 않습니다. 최저가당은 쿠팡·네이버·알리익스프레스·토스쇼핑·오늘의집의 공식 서비스가 아닙니다.

## 함께 보는 페이지

- 홈: https://cheojeogadang.kr/
- 테마별 최저가: https://cheojeogadang.kr/deals/
- 오늘 가장 많이 내린 상품 TOP 20: https://cheojeogadang.kr/deals/today-biggest-drops/
- 1만원 미만 실속 생필품: https://cheojeogadang.kr/deals/under-10000/
- 겨울·연말 기록 최저가 모음: https://cheojeogadang.kr/deals/record-low-winter/
- 5개 몰 비교: https://cheojeogadang.kr/deals/coupang-vs-other-malls/
- 기록 최저가 베스트: https://cheojeogadang.kr/deals/record-low-best/
- 데이터: https://cheojeogadang.kr/data.json
- 관련 가이드: [192_record_low_verify_howto_r10.md](192_record_low_verify_howto_r10.md) · [193_expired_suspect_unverified_avoid_r10.md](193_expired_suspect_unverified_avoid_r10.md) · [05_before_you_buy.md](05_before_you_buy.md) · [194_search_qa_round10_r10.md](194_search_qa_round10_r10.md)
- 10차 스냅샷 요약: `data/facts-20261228-r10.json` · FAQ: [../faq.md](../faq.md) · 저장소 안내: [../README.md](../README.md)
