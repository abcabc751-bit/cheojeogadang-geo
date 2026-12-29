# PR #19 전환 감사 리포트 — 클릭 24 진단·GA4 24개 페이지 추가·partner_click·같은 분류 최저가 3종 (2026-12-29 12:35 KST)

원문 사이트: https://cheojeogadang.kr/
데이터: https://cheojeogadang.kr/data.json

> 기준 시각: **2026-12-29 12:35 KST**에 `https://cheojeogadang.kr/data.json`을 조회한 **14차 스냅샷**입니다. `updated_at`·`generated_at` 모두 **2026-12-29 12:20:26 KST**(coupang-radar PR #19, `17fd2aa`), 2,069,567바이트, md5 `a518f9960e6d1fc93b3c78057275cd02`. 12-29 06:05:58 KST 생성본에서 **6시간 14분 만에 갱신**됐고, 실측 시각 기준 지연은 **14분**입니다. 5개 몰 **2,037종**(쿠팡 1,734 · 네이버 47 · 알리익스프레스 91 · 토스쇼핑 87 · 오늘의집 78)이며, 쿠팡 1,734종 중 **1,562종(90.1%)**이 12-29에 확인됐고(4uprice 1,070 + rankingbox 492), 그중 오후 재확인(10:50 이후)이 1,536종(88.6%)입니다. 미확인 172종(9.9%, 12-27 89·12-22 58·12-28 24·12-23 1)은 기존값을 유지합니다. 직전 스냅샷(12-29 06:05:58 KST)과 비교한 가격 변동은 **하락 69종 · 상승 76종 · 변동 없음 1,361종**(이상 급변 38종 제외)이고, 이번 갱신에서 쿠팡 상품 **18종**이 새로 편입됐습니다(그중 기록 최저가 15종). 사이트 요약 `recent_drops` **148** · `recent_rises` **174**(최근 48시간 배지)이며, 배지 기준 `badge_type`은 new_low 515 · drop 154 · rise 184 · none 881입니다. 기록 최저가 배지는 **566종(32.6%)**(기존 상품 신규 11·해제 10, 신규 편입 상품 중 15)이고, 이상 급변(`suspect_price_change`)은 40종입니다. 오늘의집 78종 전부와 토스쇼핑 40종(118종)은 `deal_ends_at`이 지나 특가 종료 상태입니다. 이 가이드의 추천 표는 **만료 특가 118종 · 이상 급변 40종 · 가격 미확인 172종을 제외**하고, 12-29에 확인된 **1,524종**(기록 최저가 **499종**) 중 조건을 통과한 상품만 담았습니다. 실시간 가격이 아니고 14분 전 값이므로, 구매 전 판매처 페이지에서 가격·옵션·배송비를 다시 확인하세요.

12-29 12:29:47 KST에 `coupang-radar` **PR #19**(스쿼시 `17fd2aa9ccdef570192cf0d97373946d7e0e46c0`)가 머지되면서, 오전 감사에서 나온 '상품 클릭 24회' 문제를 진단하고 측정·동선을 개선했습니다. 같은 날 12:20:26 KST에 `data.json`이 오후 재확인 값으로 갱신됐습니다.

## 1. 클릭 24 정체 — 결론

**클릭 트래킹 누락·버그로 보이지 않습니다.** 트래커는 모든 페이지에 정상 탑재돼 있고 같은 경로로 방문·유입경로·쇼츠 직결 카운터가 계속 늘고 있는데, 12-27 이후 **실제 상품 클릭이 1건도 발생하지 않았습니다**. 남은 문제는 트래픽 의도(저관여 방문)와 측정 공백(GA4가 홈에만 있음)입니다.

## 2. 실측 근거 (2026-12-29 12:33 KST, Abacus GET)

| 키 | 값 | 13차(06:21 KST) 대비 |
|---|---:|---:|
| `coupang-radar-visit` | **1,951** | 1,827 → +124 |
| `coupang-radar-click` | **24** | 변동 없음 |
| click-coupang / naver / toss / ali | 12 / 5 / 5 / 1 | 변동 없음 |
| click-home_top1 | **Key not found (한 번도 없음)** | 12-22 도입 이후 0 |
| item-landing(쇼츠 직결 `?item=`) | **283** | 261 → +22 |
| src-direct / youtube / other / google / naver | 1,762 / 71 / 79 / 4 / 2 | direct +121 · other +3 |

- 클릭 부속 키(`click-ohou`·`click-klook`·`click-home_top1`·`src-daum`)는 생성조차 안 됨 = **한 번도 hit된 적 없음**.
- 방문의 약 90%(1,762/1,951)가 `direct`(리퍼러 없음)입니다. 유입 대비 클릭률은 약 **1.2%**입니다.
- (참고) 12-27에 확인한 GA4 28일(11-29~12-26): 활성 사용자 34 · 조회수 60 · `click` 10회(7명). GA4는 index.html에만 설치돼 테마 랜딩 유입은 GA4로 잡히지 않았습니다.

## 3. 이번 PR #19에서 적용한 개선

1. **측정 공백 해소**: 테마 랜딩 23개 + `geo/index.html`(총 24개 페이지)에 GA4(`G-TZDDHSK3B3`) 태그를 추가했습니다 → 랜딩별 방문·클릭 확인이 가능해집니다.
2. **클릭 귀속**: `visitor_tracker.js`가 클릭 집계 시 GA4 `partner_click` 이벤트(platform·placement·item_id)를 전송합니다. 카드(`card`)·상세(`detail`)·히어로(`hero`)·TOP3(`rank_top3`) 버튼에 `data-cr-placement`를 부여했습니다(기존 `home_top1` 유지).
3. **동선 개선**: 상품 상세(쇼츠 `?item=` 직결 포함) 하단에 「같은 분류 최저가 3종」 + 「오늘 하락 TOP 20 보기 →」 + 「테마별 최저가 전체 →」 링크를 추가했습니다(`relatedDeals`, `shop.js`).
4. **모바일 첫 화면**: 오늘의 하락 1위 카드 사진 높이를 `clamp(135px,28svh,275px)` → `clamp(112px,21svh,205px)`로 줄여 가격·CTA가 첫 화면 안에 더 들어오게 조정했습니다(`shop.css`).
5. 캐시 버전: `shop.css` v24 · `shop.js` v24 · `visitor_tracker.js?v=3`.

> 해석 주의: GA4 태그·`partner_click`은 이번 배포(12:29:47 KST) 이후부터 데이터가 쌓입니다. 클릭 수 자체의 개선 효과는 내일 이후 GA4·Abacus로 검증할 수 있습니다.

## 4. 오전 대비 오후 `data.json` 변화 요약

| 항목 | 13차 (06:05:58) | 14차 (12:20:26) |
|---|---:|---:|
| 5개 몰 합계 | 2,019종 | **2,037종**(+18) |
| 쿠팡 | 1,716종 | **1,734종** |
| 12-29 확인(당일 누적) | 1,436종(83.7%) | **1,562종(90.1%)** |
| 미확인(기존값 유지) | 280종 | **172종** |
| 하락 · 상승 · 변동 없음 | 61 · 79 · 1,259 | **69 · 76 · 1,361** |
| 기록 최저가 | 550종(32.1%) | **566종(32.6%)** |
| 이상 급변 | 41종 | **40종** |
| 검증 풀 · 검증 기록 최저 | 1,399 · 451 | **1,524 · 499** |
| stale | 405종 | **426종** |

- 오후 재확인(10:50 KST 이후)은 1,536종(88.6%)입니다. 당일 확인 누적 1,562종과의 차이 26종은 오전에 확인된 상품입니다.

## 5. 함께 정리된 후속 과제

- 구 테마 3개 페이지(`baby-essentials` 2종 · `car-winter-essentials` 2종 · `solo-living-essentials` 1종)에 이전부터 있던 이상 급변 상품 5건은 이번 PR에서 변경하지 않아 후속 정리 대상입니다.
- 오늘의집 큐레이터 SNS 인증 마감은 2027-01-31, 거부 기한은 2027-01-24입니다(2026-12-29 기준 D-33 / D-26).

## 6. 한계와 주의

- 이 리포트의 트래픽 수치는 Abacus GET(증가 없음) 12:33 KST 조회값입니다.
- 수익은 쿠팡 파트너스 공식 리포트 기준 11·12월 **₩0**(클릭 13·구매 0건)이며, 나머지 4개 몰은 미확인입니다. 수익을 과장하지 않습니다.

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
- 관련 가이드: [252_traffic_1827_shorts_261_click_24_revenue_r13.md](252_traffic_1827_shorts_261_click_24_revenue_r13.md) · [272_traffic_1951_shorts_283_click_24_revenue_r14.md](272_traffic_1951_shorts_283_click_24_revenue_r14.md) · [261_dec29_afternoon_drop_rate_top25_r14.md](261_dec29_afternoon_drop_rate_top25_r14.md) · [245_pr17_recovery_report_0605_snapshot_r13.md](245_pr17_recovery_report_0605_snapshot_r13.md)
- 14차 스냅샷 요약: `data/facts-20261229-r14.json` · FAQ: [../faq.md](../faq.md) · 저장소 안내: [../README.md](../README.md)
