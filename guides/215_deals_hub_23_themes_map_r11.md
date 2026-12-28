# 23개 테마 랜딩 전체 지도 — `/deals/` 허브 완전 정리 (2026-12-28 13:51 KST)

원문 사이트: https://cheojeogadang.kr/
테마 허브: https://cheojeogadang.kr/deals/

> 기준 시각: **2026-12-28 13:51 KST**에 `https://cheojeogadang.kr/data.json`을 직접 조회한 **11차 스냅샷**입니다. `data.json`은 `updated_at`·`generated_at` 모두 **2026-12-28 13:19:09 KST**, 2,052,268바이트, md5 `a9679c5545465b9d57d9adfccedcab12`로 10차(06:12:24 KST, 2,049,979바이트)에서 갱신됐습니다. 실측 시각 기준 `updated_at` 이후 **32분**으로 10차의 6시간 지연 경고가 해제됐습니다. 5개 몰 **2,019종**(쿠팡 1,716 · 네이버 47 · 알리익스프레스 91 · 토스쇼핑 87 · 오늘의집 78)이며, 쿠팡 1,716종 중 **1,467종(85.5%)**이 12-28에 확인됐고(12:00~13:18 배치 1,444종=84.15% + 오전 05~06시 23종), 미확인 249종(14.5%, 12-27 187·12-22 61·12-23 1)은 기존값을 유지합니다. 12:16 스냅샷과 비교해 가격이 바뀐 상품은 144종(하락 69·상승 75)이고, 12-28 배치 안에서 이상 급변을 뺀 비교는 **하락 69종 · 상승 75종 · 변동 없음 1,272종**입니다. 사이트 요약 `recent_drops` **214** · `recent_rises` **281**(최근 48시간 배지)이며, 배지 기준 `badge_type`은 new_low 484 · drop 214 · rise 281 · none 737입니다. 기록 최저가 배지는 **561종(32.7%)**으로 10차 558종에서 신규 18종·해제 15종이 바뀌었습니다. 이상 급변(`suspect_price_change`)은 31종(12-28 확인 중 28종), 오늘의집 78종 전부와 토스쇼핑 40종(118종)은 `deal_ends_at`이 지나 특가 종료 상태입니다. 이 가이드의 추천 표는 **만료 특가 118종 · 이상 급변 31종 · 가격 미확인 249종을 제외**하고, 12-28에 확인된 **1,439종**(기록 최저가 **474종**) 중 조건을 통과한 상품만 담았습니다. 실시간 가격이 아니므로 구매 전 판매처 페이지에서 가격·옵션·배송비를 다시 확인하세요.

`coupang-radar` PR #15(`eda16077`)로 테마 랜딩이 19개에서 **23개**로 늘었습니다. 12-28 13:19 KST 실측으로 새로 만들거나 갱신한 8개 테마와 기존 15개 테마를 합친 23개 테마를 정리합니다. 허브 페이지에는 **오늘 검증된 하락 TOP 4 · 기록 최저 TOP 4**와 공통 검증 스트립이 붙었습니다.

## 1. 한 줄 요약

- 테마 **23개** = 12-28 13:19 갱신·신규 **8개** + 기존 **15개**(2026-12-20 12:35 기준)
- 신규 4개: 연말·새해 선물(`/deals/new-year-gifts/`) · 생필품·반복구매 특가(`/deals/living-essentials/`) · 소형·생활가전(`/deals/home-appliances/`) · 12/28 신규 32종(`/deals/new-arrivals-1228/`)
- 허브 상단 '오늘 검증된 하락·기록 최저': 하락 TOP 4 + 기록 최저 TOP 4
- 사이트맵 URL **39개**(PR #15 추가 4개 포함)
- 데이터 기준: `updated_at`·`generated_at` 2026-12-28 13:19:09 KST · 실측 13:51 KST(**32분 지연**) · 실시간 가격 아님

## 2. 12-28 13:19 갱신·신규 8개 테마

| 테마 | URL | 상품 수 | 페이지 표기 |
|---|---|---:|---|
| 오늘 최대 하락 | https://cheojeogadang.kr/deals/today-biggest-drops/ | 20 | 하락 배지 214종 · 확인일 12-27~28 검증 97종 · 선정 20종 · 기록 최저 동반 11종 |
| 연말·새해 선물 | https://cheojeogadang.kr/deals/new-year-gifts/ | 20 | 검증 선정 20종 · 기록 최저 조건 통과 20종 · 참고가 대비 절약 표시 16종 · 최대 절감률 69.2% |
| 생필품·반복구매 특가 | https://cheojeogadang.kr/deals/living-essentials/ | 24 | 검증 선정 24종 · 기록 최저 동반 8종 · 참고가 대비 절약 표시 19종 · 5,770~27,230원 |
| 소형·생활가전 기록 최저 | https://cheojeogadang.kr/deals/home-appliances/ | 20 | 검증 선정 20종 · 기록 최저 조건 통과 20종 · 참고가 대비 절약 표시 16종 · 최대 절감률 69.2% |
| 12/28 신규 특가 32종 | https://cheojeogadang.kr/deals/new-arrivals-1228/ | 32 | 기록 최저 표시 18종 · 검증 배지 15종 · 1만원 미만 8종 · 할인 50%↑ 9종 · 절약 표시 31종 |
| 겨울·연말 기록 최저가 | https://cheojeogadang.kr/deals/record-low-winter/ | 20 | 기록 최저 배지 561종 · 조건 검증 통과 177종 · 12-26 이후 확인 32종 · 선정 20종 |
| 1만원 미만 생필품 | https://cheojeogadang.kr/deals/under-10000/ | 24 | 1만원 미만(이상가·stale 제외) 413종 · 이 중 리뷰순 24종 · 기록 최저 동반 4종 |
| 5개 몰 비교 | https://cheojeogadang.kr/deals/coupang-vs-other-malls/ | 16 | 5개 몰 2,019종 · 특가 종료 제외 118종 |

## 3. 기존 15개 테마 (2026-12-20 12:35 기준)

| 테마 | URL | 상품 수 |
|---|---|---:|
| 겨울 가습기 | https://cheojeogadang.kr/deals/winter-humidifier/ | 4 |
| 다리·목·어깨 마사지기 | https://cheojeogadang.kr/deals/massage-leg-neck/ | 7 |
| 무선·로봇청소기 | https://cheojeogadang.kr/deals/cordless-vacuum/ | 7 |
| 음식물처리기 | https://cheojeogadang.kr/deals/food-waste-disposer/ | 3 |
| 자취·원룸 생필품 | https://cheojeogadang.kr/deals/solo-living-essentials/ | 12 |
| 육아·출산 용품 | https://cheojeogadang.kr/deals/baby-essentials/ | 12 |
| 반려동물 용품 | https://cheojeogadang.kr/deals/pet-supplies/ | 12 |
| 모니터·노트북·태블릿 | https://cheojeogadang.kr/deals/gaming-laptop-monitor/ | 13 |
| 겨울 차량 용품 | https://cheojeogadang.kr/deals/car-winter-essentials/ | 15 |
| 네이버 쇼핑 | https://cheojeogadang.kr/deals/naver-deals-47/ | 47 |
| 겨울 난방 용품 | https://cheojeogadang.kr/deals/winter-heating/ | 16 |
| 건강기능식품 | https://cheojeogadang.kr/deals/health-supplements/ | 12 |
| 주방 가전 | https://cheojeogadang.kr/deals/kitchen-appliances/ | 14 |
| 생활용품·가전 | https://cheojeogadang.kr/deals/record-low-best/ | 15 |
| 대용량 화장지 | https://cheojeogadang.kr/deals/toilet-paper-deals/ | 5 |

- 기존 15개 테마는 12-20 12:35 기준 가격으로 만들어져 12-28 13:19 스냅샷으로 다시 계산되지 않았습니다. 최신 가격은 홈·`data.json`에서 확인하세요.

## 4. 허브 페이지의 '오늘 검증된 하락·기록 최저' (13:19 실측)

### 하락 TOP 4

| 순위 | 상품 | 현재가 | 하락 | 확인 시각 |
|---:|---|---:|---:|---|
| 1 | 피씨오브플레이어 컴퓨터 게이밍 조립컴퓨터 | 2,029,000원 | ▼120,000원 | 12:44 |
| 2 | 마이디어 창문형 UV 식기세척기 3인용 | 247,670원 | ▼54,000원 | 12:29 |
| 3 | 라이더링크 올인원 스마트 헬멧 | 121,410원 | ▼46,590원 | 12:50 |
| 4 | 프리쉐 접이식 열선 빨래 건조대 | 60,580원 | ▼46,410원 | 12:52 |

### 기록 최저 TOP 4

| 순위 | 상품 | 현재가 | 기록 최저 | 확인 시각 |
|---:|---|---:|---|---|
| 1 | 발로나 무가당 코코아파우더 100g | 10,600원 | 추적 최고가 대비 54,510원 낮음 | 12:46 |
| 2 | 팔도도시락 컵라면 86g, 12개 | 4,240원 | 추적 최고가 대비 14,810원 낮음 | 12-27 11:42 |
| 3 | 울샴푸 오리지널 본품 2L | 8,000원 | 추적 최고가 대비 19,200원 낮음 | 12:27 |
| 4 | 코멧 와이드 습기제거제 250g 6개 | 5,490원 | 추적 최고가 대비 13,000원 낮음 · 절약 13,000원 | 12:39 |

- 허브의 '오늘 검증된 하락'은 12:16 스냅샷 대비 변동만 센 `205_drops_1319_batch_top_r11.md`의 69종과 다릅니다. 하락 배지 214종 가운데 확인일이 12-27~28인 검증 97종을 하락액 순으로 줄 세운 목록이라, 3위 라이더링크 스마트 헬멧(168,000원→121,410원, −46,590원)과 4위 프리쉐 빨래 건조대(106,990원→60,580원, −46,410원)는 같은 날 오전 05:32 하락 뒤 12:50~12:52에 재확인만 된 상품입니다(12:16 스냅샷과 가격 동일).
- '기록 최저' TOP 4 중 2위 팔도도시락 컵라면은 12-27 11:42 확인값으로 12-28 배치에서 재확인되지 않았습니다. 페이지 표기 그대로 옮겼습니다.

## 5. 테마 페이지 공통 검증 스트립

- 모든 테마 페이지가 `partner-links.js?v=4`를 불러와 'N원 절약 · 쿠팡 보기' CTA의 절약액을 검증합니다(조건은 `209_verified_savings_cta_check_r11.md`).
- 만료된 특가(118종)와 이상 가격 의심·확인 지연 상품은 테마 페이지에서 뺍니다.
- 허브 페이지 상단에 '오늘 검증된 하락·기록 최저'(하락 TOP 4·기록 최저 TOP 4)가 붙습니다.

## 6. 테마 랜딩 이용 체크리스트

1. **기준 시각을 본다.** 신규·갱신 8개는 2026.12.28 13:19 KST, 기존 15개는 2026.12.20 12:35 기준입니다.
2. **상품 수를 확인한다.** 테마마다 3~47종으로 다릅니다.
3. **기록 최저가인지 본다.** 기록 최저가 배지는 561종(32.7%)입니다.
4. **절약 문구는 참고가 기준이다.** `price_ref − price_now`이며 실제 결제가와 다를 수 있습니다.
5. **이상 급변·미확인·만료를 섞지 않는다.** 31종·249종·118종 제외입니다.
6. **네이버 특가 47종은 12-20 기준이다.** 특가 기한(`deal_ends_at`)이 없습니다.
7. **기존 15개 테마의 가격은 오래됐을 수 있다.** 12-20 기준입니다.
8. **같은 상품이 여러 테마에 나올 수 있다.** 테마별 선정 기준이 다릅니다.
9. **상세 페이지에서 최종 확인한다.** `https://cheojeogadang.kr/?item=상품ID`.
10. **판매처에서 최종 확인한다.** 스냅샷은 실시간이 아닙니다.

## 7. 한계와 주의

- 테마 페이지의 선정 기준은 페이지마다 다르며, 최저가당이 모든 상품을 추천·보증하는 것은 아닙니다.
- 기존 15개 테마는 12-20 12:35 기준으로 갱신되지 않았습니다.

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
- 관련 가이드: [201_new_year_gifts_verified_lowest_20_r11.md](201_new_year_gifts_verified_lowest_20_r11.md) · [202_living_essentials_repeat_purchase_24_r11.md](202_living_essentials_repeat_purchase_24_r11.md) · [203_home_appliances_record_low_20_r11.md](203_home_appliances_record_low_20_r11.md) · [204_new_arrivals_1228_32_r11.md](204_new_arrivals_1228_32_r11.md) · [208_snapshot_1319_full_breakdown_r11.md](208_snapshot_1319_full_breakdown_r11.md)
- 11차 스냅샷 요약: `data/facts-20261228-r11.json` · FAQ: [../faq.md](../faq.md) · 저장소 안내: [../README.md](../README.md)
