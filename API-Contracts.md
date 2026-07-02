# API 계약

Issue 생성 전 검토용 API 목록입니다. `MVP`는 제출 전 필수 구현 후보이고, `Plus`는 시간이 허용될 때 구현합니다.

이 문서는 API의 목록, 권한, MVP/Plus 구분을 확인하는 기준 문서입니다. 요청/응답 포맷과 인증 처리 규칙은 [API 명세 사전 결정](API-Spec-Decisions)을 따르고, 상태 변경 조건은 [서비스 정책](Policies)과 각 도메인 문서를 함께 확인합니다.

## 공통 규칙

- 인증 필요 API는 `Authorization: Bearer {accessToken}` 헤더를 사용합니다.
- REST API 인증은 Spring Security Filter Chain의 `JwtAuthenticationFilter`에서 처리합니다.
- JWT 검증 성공 시 인증 정보를 `SecurityContext`에 저장하고, 이후 API 권한 검사는 이 정보를 기준으로 합니다.
- WebSocket/STOMP 인증은 REST API 필터가 아니라 STOMP `ChannelInterceptor`에서 처리합니다.
- 응답은 공통 응답 포맷을 사용합니다.
- 페이지 조회 API는 `page`, `size`, `sort` 쿼리 파라미터를 사용합니다.
- 삭제는 기본적으로 soft delete 또는 숨김 처리를 우선합니다.

## 인증/인가

| 우선순위 | Method | Path | 기능 | 권한 |
| --- | --- | --- | --- | --- |
| MVP | POST | `/api/auth/signup` | 회원가입 | Public |
| MVP | POST | `/api/auth/login` | 로그인 | Public |
| MVP | POST | `/api/auth/logout` | 로그아웃 | User |
| MVP | POST | `/api/auth/reissue` | 토큰 재발급/로그인 유지 | Public 또는 Refresh Token |
| MVP | GET | `/api/users/me` | 내 정보 조회 | User |
| Plus | PATCH | `/api/users/me/password` | 비밀번호 변경 | User |
| Plus | PATCH | `/api/users/me/profile` | 프로필 수정 | User |
| Plus | PUT | `/api/users/me/regions` | 관심 지역 수정 | User |

## 지역

| 우선순위 | Method | Path | 기능 | 권한 |
| --- | --- | --- | --- | --- |
| MVP | GET | `/api/regions` | 선택 가능한 지역 목록 검색 | Public 또는 User |
| MVP | GET | `/api/regions/sido` | 시/도 목록 조회 | Public 또는 User |
| MVP | GET | `/api/regions/sigungu` | 시/군/구 목록 조회 | Public 또는 User |
| MVP | GET | `/api/regions/dong` | 읍/면/동 목록 조회 | Public 또는 User |

## 상품

| 우선순위 | Method | Path | 기능 | 권한 |
| --- | --- | --- | --- | --- |
| MVP | POST | `/api/products` | 상품 등록 | User |
| MVP | GET | `/api/products` | 관심 지역/인접 지역 기준 상품 목록 조회 | Public 또는 User |
| MVP | GET | `/api/products/{productId}` | 상품 상세 조회 | Public 또는 User |
| MVP | PATCH | `/api/products/{productId}` | 상품 수정 | Seller |
| MVP | DELETE | `/api/products/{productId}` | 상품 삭제/숨김 | Seller |
| MVP | GET | `/api/users/me/products` | 내가 등록한 상품 목록 | User |
| Plus | POST | `/api/products/{productId}/images` | 상품 이미지 업로드 | Seller |
| Plus | POST | `/api/products/{productId}/likes` | 찜 등록 | User |
| Plus | DELETE | `/api/products/{productId}/likes` | 찜 취소 | User |
| Plus | GET | `/api/users/me/likes` | 찜 목록 조회 | User |

## 검색/캐싱

| 우선순위 | Method | Path | 기능 | 권한 |
| --- | --- | --- | --- | --- |
| MVP | GET | `/api/v1/products/search` | 상품 검색 - 캐시 미적용 | Public 또는 User |
| MVP | GET | `/api/v2/products/search` | 상품 검색 - Redis 원격 캐시(`@Cacheable`) 적용 | Public 또는 User |
| MVP | GET | `/api/search/keywords/realtime` | 실시간 인기 검색어 | Public |
| MVP | GET | `/api/search/keywords/daily` | 일간 인기 검색어 | Public |
| MVP | GET | `/api/search/keywords/weekly` | 주간 인기 검색어 | Public |
| Plus | GET | `/api/admin/search/performance` | 검색 성능 비교 결과 조회 | ROOT_ADMIN |

## 채팅

| 우선순위 | Method | Path | 기능 | 권한 |
| --- | --- | --- | --- | --- |
| MVP | POST | `/api/chat/rooms` | 채팅방 생성 | User |
| MVP | POST | `/api/chat/rooms/products/{productId}` | 상품 기준 채팅방 생성/조회 | User |
| MVP | GET | `/api/chat/rooms` | 내 채팅방 목록 | User |
| MVP | GET | `/api/chat/rooms/{roomId}/messages` | 채팅 메시지 조회 | Participant |
| MVP | PATCH | `/api/chat/rooms/{roomId}/read` | 메시지 읽음 처리 | Participant |
| Plus | POST | `/api/chat/rooms/{roomId}/images` | 이미지 메시지 업로드 | Participant |
| MVP | WS | `/ws` | WebSocket/STOMP 연결 | User |
| MVP | WS | `/pub/chat/rooms/{roomId}/messages` | 메시지 전송 | Participant |
| MVP | WS | `/sub/chat/rooms/{roomId}` | 채팅방 메시지 구독 | Participant |

## 네고

| 우선순위 | Method | Path | 기능 | 권한 |
| --- | --- | --- | --- | --- |
| MVP | POST | `/api/chat/rooms/{roomId}/nego-offers` | 네고 제안 | Buyer |
| MVP | GET | `/api/chat/rooms/{roomId}/nego-offers/current` | 채팅방의 현재 진행 중인 네고 제안 조회 | Participant |
| MVP | POST | `/api/nego-offers/{offerId}/accept` | 판매자 최종 승인 | Seller |
| MVP | POST | `/api/nego-offers/{offerId}/reject` | 판매자 거절 | Seller |
| MVP | POST | `/api/nego-offers/{offerId}/cancel` | 제안 취소(수락된 제안 취소 시 결제 대기 거래도 함께 취소) | Participant |
| MVP | POST | `/api/nego-offers/{offerId}/extension-request` | 구매자 제안 연장 요청(1회 제한) | Buyer |
| MVP | POST | `/api/nego-offers/{offerId}/extension-approve` | 판매자 연장 승인(24시간 추가) | Seller |
| MVP | POST | `/api/nego-offers/{offerId}/extension-reject` | 판매자 연장 거절 | Seller |
| MVP | POST | `/api/nego-offers/{offerId}/expire` | 네고 만료 처리 | System/ROOT_ADMIN |

## 거래/결제

| 우선순위 | Method | Path | 기능 | 권한 |
| --- | --- | --- | --- | --- |
| MVP | POST | `/api/trades` | 거래 생성 | System |
| MVP | GET | `/api/trades/{tradeId}` | 거래 상세 조회 | Participant |
| MVP | POST | `/api/payments/prepare` | 결제 사전 등록 | Buyer |
| MVP | POST | `/api/payments/confirm` | 결제 검증 및 확정 | Buyer |
| MVP | POST | `/api/payments/webhook` | PG 웹훅 수신 | PortOne |
| MVP | POST | `/api/trades/{tradeId}/complete` | 거래 완료 처리 | Participant |
| MVP | POST | `/api/trades/{tradeId}/expire-reservation` | 구매자 미결제 예약 만료 처리 | System/ROOT_ADMIN |
| MVP | POST | `/api/payments/{paymentId}/refund` | 결제 환불 요청 | Participant/SETTLEMENT_ADMIN/ROOT_ADMIN |
| Plus | GET | `/api/payments/{paymentId}/refund` | 환불 상태 조회 | Participant/SETTLEMENT_ADMIN/ROOT_ADMIN |

## 후기/스마일지수

| 우선순위 | Method | Path | 기능 | 권한 |
| --- | --- | --- | --- | --- |
| MVP | POST | `/api/reviews` | 거래 후기 작성 | Participant |
| MVP | GET | `/api/trades/{tradeId}/reviews` | 거래 후기 조회 | Participant |
| MVP | GET | `/api/users/{userId}/smile-score` | 스마일지수 조회 | User |
| MVP | POST | `/api/trades/{tradeId}/rating-request-message` | 평가 요청 메시지 자동 발송 | System |

## 선착순 이벤트/쿠폰

| 우선순위 | Method | Path | 기능 | 권한 |
| --- | --- | --- | --- | --- |
| MVP | GET | `/api/coupon-events` | 진행중 이벤트 목록 | Public 또는 User |
| MVP | POST | `/api/coupon-events/{eventId}/issue` | 선착순 쿠폰 발급 | User |
| MVP | GET | `/api/users/me/coupons` | 내 쿠폰 목록 | User |
| MVP | POST | `/api/admin/coupon-events/requests` | 관리자 쿠폰 이벤트 생성 승인 요청 | SETTLEMENT_ADMIN/ROOT_ADMIN |
| MVP | GET | `/api/admin/coupon-events` | 관리자 쿠폰 이벤트 목록 조회 | SETTLEMENT_ADMIN/ROOT_ADMIN |
| MVP | GET | `/api/admin/coupon-events/{eventId}` | 관리자 쿠폰 이벤트 상세 조회 | SETTLEMENT_ADMIN/ROOT_ADMIN |
| MVP | POST | `/api/admin/coupon-events/{eventId}/issue-requests` | 관리자가 지정 사용자들에게 쿠폰 개별 발급 승인 요청(최대 100명) | SETTLEMENT_ADMIN/ROOT_ADMIN |
| MVP | POST | `/api/admin/coupon-events/{eventId}/stop-requests` | 관리자 쿠폰 이벤트 중단 승인 요청 | SETTLEMENT_ADMIN/ROOT_ADMIN |
| MVP | GET | `/api/admin/coupon-events/{eventId}/coupons` | 관리자 쿠폰 이벤트 발급 현황 조회 | SETTLEMENT_ADMIN/ROOT_ADMIN |

## 신고/관리자

| 우선순위 | Method | Path | 기능 | 권한 |
| --- | --- | --- | --- | --- |
| Plus | POST | `/api/reports/users` | 유저 신고 | User |
| Plus | POST | `/api/reports/products` | 상품 신고 | User |
| MVP | POST | `/api/admin/auth/login` | 관리자 로그인 | Public |
| MVP | POST | `/api/admin/auth/logout` | 관리자 로그아웃 | ANY_ADMIN |
| MVP | GET | `/api/admin/me` | 내 관리자 정보와 역할 조회 | ANY_ADMIN |
| MVP | GET | `/api/admin/dashboard` | 역할별 관리자 대시보드 정보 조회 | ANY_ADMIN |
| MVP | GET | `/api/admin/users` | 사용자 목록/상태 조회 | USER_ADMIN/ROOT_ADMIN |
| MVP | PATCH | `/api/admin/users/{userId}/status` | 사용자 정지/해제/상태 변경 | USER_ADMIN/ROOT_ADMIN |
| MVP | GET | `/api/admin/products` | 상품 목록/신고 상품 조회 | PRODUCT_ADMIN/ROOT_ADMIN |
| MVP | POST | `/api/admin/products/{productId}/hide-requests` | 상품 숨김 승인 요청 생성 | PRODUCT_ADMIN/ROOT_ADMIN |
| MVP | GET | `/api/admin/approval-requests` | 승인 요청 목록 조회 | ROOT_ADMIN |
| MVP | GET | `/api/admin/approval-requests/{requestId}` | 승인 요청 상세 조회 | ROOT_ADMIN |
| MVP | POST | `/api/admin/approval-requests/{requestId}/approve` | 승인 요청 승인(상품 숨김 등 실제 처리 실행) | ROOT_ADMIN |
| MVP | POST | `/api/admin/approval-requests/{requestId}/reject` | 승인 요청 반려 | ROOT_ADMIN |
| MVP | GET | `/api/admin/my-approval-requests` | 내가 생성한 승인 요청 목록 조회 | ANY_ADMIN |
| MVP | GET | `/api/admin/payments` | 결제 목록/상태 조회 | SETTLEMENT_ADMIN/ROOT_ADMIN |
| MVP | POST | `/api/admin/payments/{paymentId}/verify` | 관리자 결제 재검증/PG 상태 동기화 | SETTLEMENT_ADMIN/ROOT_ADMIN |
| MVP | GET | `/api/admin/refunds` | 환불 목록 조회 | SETTLEMENT_ADMIN/ROOT_ADMIN |
| MVP | POST | `/api/admin/settlements/{settlementId}/settle` | 판매자 정산 실행 | SETTLEMENT_ADMIN/ROOT_ADMIN |
| Plus | GET | `/api/admin/reports/users` | 유저 신고 내역 조회 | USER_ADMIN/ROOT_ADMIN |
| Plus | POST | `/api/admin/reports/users/{reportId}/resolve` | 유저 신고 처리 | USER_ADMIN/ROOT_ADMIN |
| Plus | GET | `/api/admin/reports/products` | 상품 신고 내역 조회 | PRODUCT_ADMIN/ROOT_ADMIN |
| Plus | POST | `/api/admin/reports/products/{reportId}/resolve` | 상품 신고 처리 | PRODUCT_ADMIN/ROOT_ADMIN |
| MVP | PATCH | `/api/admin/accounts/{userId}/role` | 관리자 권한 변경 | ROOT_ADMIN |

## 관련 문서

- API 경로, 응답, 인증, 페이지네이션 규칙: [API 명세 사전 결정](API-Spec-Decisions)
- 상태 enum과 권한 정책: [서비스 정책](Policies)
- 인증과 관리자 권한 구현 기준: [인증/회원 도메인](Domain-Auth-Member)
- 쿠폰 발급 방식과 중복 방지: [쿠폰/동시성 도메인](Domain-Coupon-Concurrency)
- 거래/결제 상태 변경 흐름: [거래/결제 플로우](Trade-Payment-Flow)
- API 구현 작업 후보: [Issue 계획](Issue-Plan)
