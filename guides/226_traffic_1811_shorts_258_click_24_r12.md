# 트래픽 재측정 (12차) — 방문 1,811회 · 쇼츠 직결 258회 · 클릭 24회 그대로 (2026-12-29 04:54 KST)

원문 사이트: https://cheojeogadang.kr/

> 기준 시각: **2026-12-29 04:54 KST**에 `https://cheojeogadang.kr/data.json`을 다시 조회한 **12차 스냅샷**입니다. 응답은 11차 스냅샷과 **완전히 동일**했습니다 — `updated_at`·`generated_at` 모두 **2026-12-28 13:19:09 KST**, 2,052,268바이트, md5 `a9679c5545465b9d57d9adfccedcab12`. 즉 2026-12-28 13:19:09 KST 생성 이후 약 **15시간 35분** 동안 `data.json` 갱신이 없었고, 실측 시각 기준 `updated_at` 이후 **15시간 35분 지연**으로 11차(32분)의 신선도는 유지되지 않습니다. 5개 몰 **2,019종**(쿠팡 1,716 · 네이버 47 · 알리익스프레스 91 · 토스쇼핑 87 · 오늘의집 78)이며, 쿠팡 1,716종 중 **1,467종(85.5%)**이 12-28에 확인된 상태 그대로이고(12:00~13:18 배치 1,444종=84.15% + 오전 05~06시 23종), 미확인 249종(14.5%, 12-27 187·12-22 61·12-23 1)도 그대로입니다. 11차 스냅샷(13:19:09 KST)과 비교한 가격 변동은 **0종**이며, 12-28 배치 안에서 이상 급변을 뺀 비교는 **하락 69종 · 상승 75종 · 변동 없음 1,272종**(11차 기록)입니다. 사이트 요약 `recent_drops` **214** · `recent_rises` **281**(최근 48시간 배지)이며, 배지 기준 `badge_type`은 new_low 484 · drop 214 · rise 281 · none 737입니다. 기록 최저가 배지는 **561종(32.7%)**이고, 이상 급변(`suspect_price_change`)은 31종(12-28 확인 중 28종)입니다. 오늘의집 78종 전부와 토스쇼핑 40종(118종)은 `deal_ends_at`이 지나 특가 종료 상태입니다. 이 가이드의 추천 표는 **만료 특가 118종 · 이상 급변 31종 · 가격 미확인 249종을 제외**하고, 12-28에 확인된 **1,439종**(기록 최저가 **474종**) 중 조건을 통과한 상품만 담았습니다. 실시간 가격이 아니고 15시간 35분 지연된 값이므로, 구매 전 판매처 페이지에서 가격·옵션·배송비를 다시 확인하세요.

2026-12-29 04:54 KST에 Abacus 카운터를 GET(증가 없음)으로 다시 읽었습니다. 방문은 11차(12-28 13:51 KST) 1,588회에서 **1,811회**로 늘었지만, 상품 클릭은 24회 그대로입니다.

## 1. Abacus 실측 비교

| 지표 | 12-28 12:16 KST | 12-28 13:51 KST(11차) | 12-29 04:54 KST(12차) | 11차 대비 |
|---|---:|---:|---:|---:|
| 누적 방문(`coupang-radar-visit`) | 1,569 | 1,588 | **1,811** | +223 |
| 쇼츠 직결(`coupang-radar-item-landing`) | 223 | 225 | **258** | +33 |
| 상품 클릭(`coupang-radar-click`) | 24 | 24 | **24** | 0 |
| 유입 direct | 1,387 | 1,405 | **1,625** | +220 |
| 유입 youtube | 71 | 71 | **71** | 0 |
| 유입 other | 72 | 73 | **76** | +3 |
| 유입 google | 4 | 4 | **4** | 0 |
| 유입 naver | 2 | 2 | **2** | 0 |

- 조회 방법: `https://abacus.jasoncameron.dev/get/abcabc751-bit.github.io/<키>` (GET, 값 증가 없음). 네임스페이스 `abcabc751-bit.github.io`.
- 클릭 플랫폼별: 쿠팡 12 · 네이버 5 · 토스 5 · 알리 1 · 미분류 1 = 24회(11차와 동일).
- 유입원 합계는 1,625+71+76+4+2 = **1,778회**로, 총 방문 1,811회와 33회 차이가 있습니다(11차에도 1,555 vs 1,588로 같은 33회 차이).

## 2. 이 숫자를 읽는 법

- 방문은 11차 대비 **+223회** 늘었지만, 상품 클릭은 **24회 그대로**입니다. 방문 대비 클릭률은 24 ÷ 1,811 = 약 **1.3%** 입니다(11차 1.5%).
- 쇼츠 직결은 225 → 258회(+33)로 방문의 약 **14.2%** 입니다.
- 방문 증가분(+223) 가운데 유입 direct가 +220, other가 +3입니다. youtube·google·naver는 변동이 없습니다.
- 클릭이 늘지 않은 이유는 이 데이터로 알 수 없습니다. 추측하지 않습니다.

## 3. GA4와 수익 (공식 확인분)

| 항목 | 값 | 비고 |
|---|---:|---|
| GA4 활성 사용자 (2026-11-30~12-27, 28일) | 36명(한국 20명) | 이번 라운드 재조회 없음(10차와 동일) |
| GA4 조회수 | 69 | 〃 |
| GA4 `click` 이벤트 | 10회 | 〃 |
| 쿠팡 파트너스 수익 | 11월 ₩0 · 12월 ₩0 | 클릭 13회 · 구매 0건 |
| 네이버·토스·오늘의집·알리 수익 | 미확인 | 로그인 확인 전 |

- 확인된 수익은 **₩0**이며, 확인되지 않은 몰의 수익을 추정하지 않습니다.
- 쿠팡 파트너스 리포트의 클릭 13회(11·12월)와 Abacus 상품 클릭 24회는 집계 주체·기간이 다릅니다.

## 4. 한계와 주의

- Abacus는 공개 카운터이며, 봇·중복 방문을 걸러내는 정교한 분석 도구가 아닙니다.
- 수치는 2026-12-29 04:54 KST의 점시점 측정값입니다.
- GA4·수익 수치는 이번 라운드에서 새로 조회하지 않았습니다.

이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다. 상품 링크에는 쿠팡 파트너스·네이버 쇼핑 커넥트·알리익스프레스 어필리에이트·토스쇼핑 쉐어링크·오늘의집 큐레이터 제휴 링크가 포함될 수 있으며, 구매 가격에는 영향을 주지 않습니다. 최저가당은 쿠팡·네이버·알리익스프레스·토스쇼핑·오늘의집의 공식 서비스가 아닙니다.

## 함께 보는 페이지

- 홈: https://cheojeogadang.kr/
- 테마별 최저가 허브(23개 테마): https://cheojeogadang.kr/deals/
- 연말·새해 선물 검증 최저가 20종: https://cheojeogadang.kr/deals/new-year-gifts/
- 생필품·반복구매 특가 24종: https://cheojeogadang.kr/deals/living-essentials/
- 소형·생활가전 기록 최저 20종: https://cheojeogadang.kr/deals/home-appliances/
- 12월 28일 신규 특가 32종: https://cheojeogadang.kr/deals/new-arrivals-1228/
- 오늘 가장 많이 내린 상품 TOP 20: https://cheojeogadang.kr/deals/today-biggest-drops/
- 1만원 미만 실속 생필품 24종: https://cheojeogadang.kr/deals/under-10000/
- 겨울·연말 기록 최저가 20종: https://cheojeogadang.kr/deals/record-low-winter/
- 5개 몰 비교: https://cheojeogadang.kr/deals/coupang-vs-other-malls/
- 데이터: https://cheojeogadang.kr/data.json
- 관련 가이드: [210_traffic_conversion_revenue_honest_r11.md](210_traffic_conversion_revenue_honest_r11.md) · [225_round12_remeasurement_data_unchanged_15h35m_r12.md](225_round12_remeasurement_data_unchanged_15h35m_r12.md) · [240_english_shipping_returns_points_checklist_traffic_r12.md](240_english_shipping_returns_points_checklist_traffic_r12.md) · [220_english_traffic_revenue_citation_r11.md](220_english_traffic_revenue_citation_r11.md)
- 12차 스냅샷 요약: `data/facts-20261229-r12.json` · FAQ: [../faq.md](../faq.md) · 저장소 안내: [../README.md](../README.md)
