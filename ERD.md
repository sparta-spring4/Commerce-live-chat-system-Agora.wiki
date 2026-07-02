# ERD

이 문서는 현재 SA 문서의 ERD를 Wiki 기준으로 풀어쓴 설명입니다. 실제 ERD 이미지를 추가할 수 있으면 이 페이지 상단에 첨부합니다.

이 문서는 Entity 목록과 관계를 확인하는 기준 문서입니다. 왜 이렇게 나누었는지는 [ERD 설계 결정](ERD-Spec-Decisions)에서 확인합니다.

## 핵심 엔티티

실제 JPA `@Entity` 클래스(`src/main/java/com/team7/agora/domain/**/entity`) 기준입니다.

```text
USERS
ADMINS
ADMIN_APPROVAL_REQUESTS
REFRESH_TOKENS
REGIONS
USER_REGIONS
PRODUCTS
PRODUCT_IMAGES
PRODUCT_LIKES
CHAT_ROOMS
CHAT_MESSAGES
NEGO_OFFERS
TRADES
PAYMENTS
SETTLEMENTS
REVIEWS
REPORTS
COUPON_EVENTS
COUPONS
ADMIN_COUPON_APPROVAL_PAYLOADS
```

상품 카테고리는 별도 엔티티가 아니라 `PRODUCTS.category` 문자열 컬럼입니다. 환불(`PAYMENTS.refundedAt`), 스마일지수(`USERS.smileScore`)도 별도 엔티티 없이 각각 `Payment`, `User`의 컬럼으로 관리됩니다. 사용자 차단/정지는 별도 테이블이 아니라 `USERS.status`(`ACTIVE`/`SUSPENDED`/`BLOCKED`/`DELETED`) 값으로 관리됩니다. 쿠폰은 슬롯 모델(`COUPONS` 한 행 = 발급 가능한 쿠폰 슬롯 하나)로 구현되어 있어 별도의 발급 이력/배치 엔티티가 없습니다.

## 관계 설명

- 사용자는 여러 관심 지역을 선택할 수 있습니다.
- 관리자 계정(`ADMINS`)은 일반 사용자 계정과 분리합니다.
- 관리자 계정은 `ROOT_ADMIN`, `USER_ADMIN`, `PRODUCT_ADMIN`, `SETTLEMENT_ADMIN` 중 하나의 역할을 가지며, 역할별 기본 권한 외에 개별 권한을 추가로 부여받을 수 있습니다.
- 관리자의 상품 숨김, 역할 변경, 쿠폰 이벤트 생성/발급/중단은 `ADMIN_APPROVAL_REQUESTS`에 승인 요청으로 먼저 생성되고, `ROOT_ADMIN`이 승인/반려합니다.
- 지역에는 여러 상품이 등록될 수 있습니다.
- 사용자는 여러 상품을 판매할 수 있습니다.
- 상품은 여러 이미지를 가질 수 있습니다.
- 사용자는 여러 상품을 찜할 수 있습니다(`PRODUCT_LIKES`).
- 상품 하나에는 여러 채팅방이 생길 수 있습니다.
- 채팅방에는 여러 메시지가 저장됩니다.
- 채팅방에는 여러 네고 제안이 생길 수 있습니다.
- 판매자가 네고 제안을 최종 승인하면 거래가 생성됩니다.
- 거래는 결제와 1:1로 연결됩니다.
- 결제는 정산과 연결됩니다.
- 거래 완료 후 후기가 생성됩니다.
- 사용자는 다른 사용자 또는 상품을 신고할 수 있습니다(`REPORTS`, 상품 신고는 `product` 컬럼이 채워짐).
- `USER_ADMIN`은 사용자 제재와 유저 신고를 처리합니다.
- `PRODUCT_ADMIN`은 상품 숨김 요청과 상품 신고를 처리합니다.
- `SETTLEMENT_ADMIN`은 결제, 환불, 정산, 쿠폰을 처리합니다.
- `ROOT_ADMIN`은 모든 관리자 기능과 승인 요청 최종 승인/반려를 처리합니다.
- 쿠폰 이벤트는 여러 쿠폰 슬롯을 가집니다.
- 쿠폰은 선착순(`FIRST_COME`) 또는 관리자 개별 발급(`ADMIN_INDIVIDUAL`) 방식으로 발급됩니다.
- 관리자 개별 발급은 승인 페이로드(`ADMIN_COUPON_APPROVAL_PAYLOADS`)에 대상 사용자 목록을 담아 승인 요청과 함께 저장합니다.

## Mermaid 초안

```mermaid
erDiagram
    USERS ||--o{ USER_REGIONS : selects
    USERS ||--o{ REFRESH_TOKENS : holds
    ADMINS ||--o{ ADMIN_APPROVAL_REQUESTS : requests
    ADMINS ||--o{ ADMIN_APPROVAL_REQUESTS : approves
    REGIONS ||--o{ USER_REGIONS : has
    USERS ||--o{ PRODUCTS : sells
    REGIONS ||--o{ PRODUCTS : located_in
    PRODUCTS ||--o{ PRODUCT_IMAGES : has
    USERS ||--o{ PRODUCT_LIKES : marks
    PRODUCTS ||--o{ PRODUCT_LIKES : liked_by
    PRODUCTS ||--o{ CHAT_ROOMS : about
    CHAT_ROOMS ||--o{ CHAT_MESSAGES : contains
    CHAT_ROOMS ||--o{ NEGO_OFFERS : contains
    PRODUCTS ||--o{ NEGO_OFFERS : negotiated_for
    PRODUCTS ||--o{ TRADES : results_in
    TRADES ||--|| PAYMENTS : paid_by
    PAYMENTS ||--o{ SETTLEMENTS : settled_by
    TRADES ||--o{ REVIEWS : generates
    USERS ||--o{ REPORTS : reports_or_reported
    PRODUCTS ||--o{ REPORTS : reported_for
    COUPON_EVENTS ||--o{ COUPONS : provides
    COUPONS ||--o{ PAYMENTS : applied_to
    ADMIN_APPROVAL_REQUESTS ||--o| ADMIN_COUPON_APPROVAL_PAYLOADS : carries
```

## 관련 문서

- Entity 분리 이유와 구현 판단 기준: [ERD 설계 결정](ERD-Spec-Decisions)
- 상태 enum과 soft delete 정책: [서비스 정책](Policies)
- 거래/결제/정산 Entity 사용 흐름: [거래/결제/정산 도메인](Domain-Trade-Payment-Settlement)
- 쿠폰 Entity 사용 흐름: [쿠폰/동시성 도메인](Domain-Coupon-Concurrency)
- 관리자 계정과 역할 정책: [인증/회원 도메인](Domain-Auth-Member)
