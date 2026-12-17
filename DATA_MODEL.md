# 데이터 구조

구현 기술에 맞게 조정할 수 있지만, 아래 정보는 유지해야 합니다.

## Product

- `id`
- `name` 제품명
- `memo` 옵션·수량 메모
- `targetPrice` 알림 기준가, 없으면 null
- `status` `active` | `paused` | `purchased`
- `purchasedAt` 구매함 버튼을 누른 시각, 구매하지 않았으면 null
- `danawaId`, `danawaUrl`
- `enuriId`, `enuriUrl`
- `kakaoId`, `kakaoUrl`
- `naverId`, `naverUrl`
- `linkStatus` `pending` | `done` | `needs_review` | `failed`
- `linkRequestedAt`, `linkCompletedAt`, `linkNote`
- `linkResults[]` 사이트별 연결 결과
- `currentOffer` 현재 최저 판매처
- `offers[]` 다른 판매처 목록
- `lowestTotal`, `lowestAt` 역대 최저
- `lastAlertedTotal` 이미 알린 최저 총액
- `lastCheckedAt`, `checkCount`, `lastError`
- `attempts[]` 최근 조회 시도 기록
- `verificationStatus`, `verificationNote`, `verifiedAt`
- `history[]` 날짜별 총액 기록
- `createdAt`, `updatedAt`

## Offer

- `merchant` 판매처
- `title` 상품 제목
- `price` 상품가
- `shipping` 배송비
- `total` 상품가+배송비
- `url` 구매 링크
- `source` `danawa` | `enuri` | `kakao` | `naver` | `verified` | `manual`
- `note`
- `observedAt`

## LinkResult

- `site` `danawa` | `enuri` | `kakao` | `naver`
- `label` 사이트 표시명
- `status` `linked` | `existing` | `needs_review` | `not_found` | `blocked` | `failed`
- `id`, `url`, `title`, `detail`
- `candidates[]` 후보 제목, 상세, ID, URL

## CheckAttempt

- `site`, `label`
- `status` `success` | `failed` | `skipped`
- `detail` 성공 요약 또는 실패 사유
- `at`

## CheckSettings

- `checkTimes[]` `HH:MM` 형식, 최대 24개, 중복 없음
- `scheduleSync` `applied` | `pending` | `failed`
- `nextCheckAt`
- `updatedAt`

## 규칙

- 총액은 항상 상품가+배송비로 계산한다.
- 역대 최저는 검증·수동·스크립트 기록 중 가장 낮은 총액을 유지한다.
- 이미 알린 가격은 별도로 저장해 중복 알림을 막는다.
- 실패한 조회는 기존 가격을 지우지 않는다.
- 개인 제품 목록과 가격 기록은 다른 사용자에게 복사하지 않는다.
