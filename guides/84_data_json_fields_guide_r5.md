# 최저가당 `data.json` 필드 읽는 법 — 2026-12-27 10:48:48 복구 스냅샷 기준

원문 사이트: https://cheojeogadang.kr/

> 기준 시각: **2026-12-27 10:59 KST**에 `https://cheojeogadang.kr/data.json`을 직접 조회한 **6차 스냅샷(가격 재확인 복구 반영)**입니다. 쿠팡 `updated_at`·`generated_at`은 모두 **2026-12-27 10:48:48 KST**로, 2026-12-22 16:04:51 KST 이후 4일 14시간 44분 만에 전수 가격 재확인이 복구됐습니다. 쿠팡 1,684종 중 **1,425종(84.6%)**을 실제 재확인(rankingbox 465 + 4uprice 960)했고, 미확인 259종은 기존값을 유지합니다. 재확인 1,425종 중 이상 급변 32종을 제외하면 **하락 143 · 상승 234 · 변동 없음 1,016**이며, 기록 최저가 배지는 **535종(31.8%)**에 붙어 있습니다. 오늘의집 78종 전부와 토스쇼핑 40종(118종)은 `deal_ends_at`이 지나 특가 종료 상태입니다. 실시간 가격이 아니므로 구매 전 판매처 페이지에서 가격·옵션·배송비를 다시 확인하세요.

`https://cheojeogadang.kr/data.json`은 2026-12-27 10:59 KST 조회 시 2,014,150바이트(md5 `cbfabb2da2a3158ddea006a61b016546`)이며, 상위 키는 `schema_version`, `site`, `updated_at`, `generated_at`, `currency`, `poll_hint_sec`, `price_note`, `disclosure`, `summary`, `categories`, `subcategories`, `items`, `naver`, `ali`, `toss`, `ohou`입니다.

## 1. 상위 메타 필드

| 필드 | 2026-12-27 10:59 KST 값 | 뜻 |
|---|---|---|
| `schema_version` | 1 | 스키마 버전 |
| `site` | 최저가당 | 사이트 이름 |
| `updated_at` | 2026-12-27T10:48:48+09:00 | 쿠팡 가격 전수 재확인이 마지막으로 끝난 시각(복구, 1,425종 재확인) |
| `generated_at` | 2026-12-26T10:01:51+09:00 | 데이터 파일이 생성된 시각 |
| `currency` | KRW | 통화 |
| `poll_hint_sec` | 300 | 갱신 안내 주기(초) |
| `summary.total` | 1,684 | 쿠팡 `items` 수 |
| `summary.recent_drops` / `recent_rises` | 143 / 234 | 최근 급락·급등 수(12-27 재확인) |

## 2. 몰별 배열

| 키 | 길이 | 2026-12-27 10:59 KST |
|---|---:|---|
| `items` | 1,684 | 쿠팡 |
| `naver` | 47 | 네이버 |
| `ali` | 91 | 알리익스프레스 |
| `toss` | 87 | 토스쇼핑 (가격 없는 상품 5종) |
| `ohou` | 78 | 오늘의집 |
| 합계 | **1,987** | |

## 3. 쿠팡 `items` 필드

| 필드 | 설명 | 스냅샷 집계 |
|---|---|---|
| `product_id` | 상품 ID | 1,684개 |
| `name` | 상품명 | — |
| `category` / `subcategory` | 카테고리 / 세부 카테고리 | 56 / 168 |
| `is_high_ticket` | 고단가 여부 | 59 |
| `price_now` | 현재 확인가 | 중간값 14,500원 |
| `price_prev` | 직전 확인가 | — |
| `delta_krw` / `delta_pct` | 직전 대비 변동 | `delta_krw` 부호 기준 하락 236 · 상승 333 · 변동 없음 1,115 · 이상 의심 34 (단, 이번 재확인 실제 변동은 `price_now`↔`price_prev` 기준 143/234/1,016·이상 32 제외) |
| `is_record_low` | 기록 최저가 여부 | 580 |
| `badge_type` | 배지 종류 | `new_low` 497 · `drop` 143 · `rise` 234 · `none` 810 |
| `lowest_price_krw` / `lowest_at` | 추적 기간 최저가 / 시각 | `lowest_at` 369종 |
| `discount_pct` | 할인율 | 중간값 24.4% |
| `rating` / `review_count` | 평점 / 리뷰 수 | 788 / 792, 리뷰 합계 4,436,172 |
| `suspect_price_change` | 이상 가격 의심 | 32 |
| `source` / `source_as_of` | 가격 출처 | 4uprice 1,219 · rankingbox 465 · stale 304 |
| `checked_at` | 마지막 확인 시각 | 최신 2026-12-26T10:00:40+09:00 |
| `sub_badge` | 보조 배지 | 33종 "역대 최저" · 1,651종 null |

## 4. 다른 몰 배열의 주요 필드

- **`naver`**: `no`, `short_url`, `affiliate_id`, `product_id`, `mall`, `final_url`, `name`, `brand`, `price`, `list_price`, `discount_pct`, `unit_text`, `rating`, `reviews`, `shipping`, `category`, `bought_text`, `verified_at`(47종 모두 2026-12-20).
- **`ali`**: `id`, `title_ko`, `category`, `price_krw`, `original_price_krw`, `discount_pct`, `commission_rate_pct`, `rating`, `review_count`, `sold`, `seller`, `price_note`, `product_url`, `affiliate_url`, `affiliate_link_verified`, `product_page_verified`, `collected_at`(12-20 70 · 12-21 21).
- **`toss`**: `id`, `title`, `category`, `price_krw`(5종 null), `original_price_krw`, `discount_pct`, `rating`, `review_count`, `deal_section`, `deal_rank`, `is_hot_deal`(79), `is_record_low`(19), `deal_ends_at`(40종, 전부 만료), `delivery_arrival_type`, `price_source`, `price_as_of`, `collected_at`(12-20 51 · 12-21 21 · 12-22 15).
- **`ohou`**: `id`, `title`, `brand`, `category`, `price_krw`, `original_price_krw`, `discount_pct`, `regular_price_krw`, `price_note`, `rating`, `review_count`, `deal_section`, `deal_ends_at`(78종, 전부 만료), `is_hot_deal`(78), `is_record_low`(0), `collected_at`(12-20 35 · 12-21 43).

## 5. 읽을 때 주의

1. `updated_at`과 `generated_at`을 먼저 확인합니다.
2. `items` 길이(1,684)는 전체 상품 수가 아니라 쿠팡 상품 수입니다. 전체는 5개 배열을 합친 1,987종입니다.
3. `deal_ends_at`이 지난 상품(118종)은 특가 종료 상태입니다.
4. 최신 집계는 저장소 `data/facts-20261227-r6.json`과 이 가이드의 수치를 참고하세요.

이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다. 상품 링크에는 쿠팡 파트너스·네이버 쇼핑 커넥트·알리익스프레스 어필리에이트·토스쇼핑 쉐어링크·오늘의집 큐레이터 제휴 링크가 포함될 수 있으며, 구매 가격에는 영향을 주지 않습니다. 최저가당은 쿠팡·네이버·알리익스프레스·토스쇼핑·오늘의집의 공식 서비스가 아닙니다.


## 함께 보는 페이지

- 홈: https://cheojeogadang.kr/
- 테마별 최저가: https://cheojeogadang.kr/deals/
- 기록 최저가 베스트: https://cheojeogadang.kr/deals/record-low-best/
- 데이터: https://cheojeogadang.kr/data.json
- 관련 가이드: [04_price_refresh.md](04_price_refresh.md) · [46_price_tracking_timestamps.md](46_price_tracking_timestamps.md) · [85_feed_delay_status_r5.md](85_feed_delay_status_r5.md)
- 6차 복구 스냅샷 요약: `data/facts-20261227-r6.json` · 5차(복구 전 06:53) 요약: `data/facts-20261227-r5.json` · FAQ: [../faq.md](../faq.md) · 저장소 안내: [../README.md](../README.md)
