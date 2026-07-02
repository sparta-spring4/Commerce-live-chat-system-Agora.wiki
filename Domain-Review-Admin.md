# 후기/스마일지수/신고/관리자 도메인

이 문서는 거래 이후 신뢰 점수, 신고, 관리자 운영 기능을 구현할 때 확인하는 인수인계 문서입니다.

## 한 줄 설명

후기/관리자 도메인은 "거래가 끝난 뒤 신뢰를 기록하고, 문제가 생기면 운영자가 처리하는 영역"입니다.

## 왜 필요한가요?

중고거래는 서로 믿고 거래해야 합니다. 거래 후 평가와 신고, 관리자 처리가 있어야 서비스 신뢰를 유지할 수 있습니다.

## 주요 책임

- 거래 후기 작성
- 후기 조회
- 스마일지수 반영
- 평가 요청 메시지 발송
- 사용자 신고
- 상품 신고
- 관리자 상품 숨김 승인 요청/승인·반려
- 관리자 결제/환불/정산 조회
- 관리자 결제 재검증
- 관리자 권한 변경
- 역할별 관리자 화면 분리

## 스마일지수

거래 완료 후 사용자가 남긴 평가를 기반으로 신뢰 점수를 관리합니다.

SA 문서에는 사용자가 평가하지 않으면 기본 60점을 자동 반영하는 흐름이 있습니다. 구현 시 이 정책을 유지할지 팀 확인이 필요합니다.

## 주요 API

- `POST /api/reviews`
- `GET /api/trades/{tradeId}/reviews`
- `GET /api/users/{userId}/smile-score`
- `POST /api/trades/{tradeId}/rating-request-message`
- `POST /api/reports/users`
- `POST /api/reports/products`
- `POST /api/admin/auth/login`
- `GET /api/admin/me`
- `GET /api/admin/dashboard`
- `GET /api/admin/users`
- `PATCH /api/admin/users/{userId}/status`
- `GET /api/admin/products`
- `POST /api/admin/products/{productId}/hide-requests`
- `GET /api/admin/approval-requests`
- `GET /api/admin/approval-requests/{requestId}`
- `POST /api/admin/approval-requests/{requestId}/approve`
- `POST /api/admin/approval-requests/{requestId}/reject`
- `GET /api/admin/my-approval-requests`
- `GET /api/admin/payments`
- `POST /api/admin/payments/{paymentId}/verify`
- `GET /api/admin/refunds`
- `POST /api/admin/settlements/{settlementId}/settle`
- `GET /api/admin/reports/users`
- `POST /api/admin/reports/users/{reportId}/resolve`
- `GET /api/admin/reports/products`
- `POST /api/admin/reports/products/{reportId}/resolve`
- `PATCH /api/admin/accounts/{userId}/role`

## 구현 규칙

- 거래 참여자만 후기를 작성할 수 있습니다.
- 거래 완료 후에만 후기를 작성할 수 있습니다.
- 같은 거래에 같은 사용자가 중복 후기를 작성할 수 없습니다.
- 관리자 API는 관리자 권한이 필요합니다.
- `ROOT_ADMIN`은 모든 관리자 기능에 접근할 수 있습니다.
- `USER_ADMIN`은 사용자 목록, 사용자 상태 변경, 유저 신고 처리만 담당합니다.
- `PRODUCT_ADMIN`은 상품 목록, 신고 상품 조회, 상품 숨김, 상품 신고 처리만 담당합니다.
- `SETTLEMENT_ADMIN`은 결제 목록, 환불 목록, 정산 실행만 담당합니다.
- `SETTLEMENT_ADMIN`은 결제 상태를 직접 `PAID`로 바꾸지 않고 PG 재검증으로 상태를 동기화합니다.
- 관리자 로그인 후 역할에 따라 다른 관리자 화면을 보여줍니다.
- 상품 숨김은 삭제와 구분합니다.
- 상품 숨김은 단일 API로 즉시 처리되지 않고, 2단계 승인 절차를 거칩니다: `PRODUCT_ADMIN`/`ROOT_ADMIN`이 숨김 승인 요청을 생성하면(`POST /api/admin/products/{productId}/hide-requests`), `ROOT_ADMIN`만 해당 요청을 승인/반려할 수 있습니다(`POST /api/admin/approval-requests/{requestId}/approve|reject`). 승인 시점에 실제 상품 숨김 처리가 실행됩니다.
- 이미 숨김 처리된 상품이나 이미 대기 중인 숨김 요청이 있는 상품에는 중복 요청을 생성할 수 없습니다.
- 결제 후 판매자 일방 취소는 관리자 검토 대상입니다.

## 예외 상황

- 거래 참여자가 아닌 사용자의 후기 작성
- 완료되지 않은 거래의 후기 작성
- 중복 후기 작성
- 일반 사용자의 관리자 API 접근
- 권한 없는 관리자의 다른 관리자 기능 접근
- 이미 처리된 신고 재처리

## 테스트 기준

- 거래 완료 후 후기 작성 성공
- 거래 미완료 상태 후기 작성 실패
- 중복 후기 실패
- 스마일지수 반영 확인
- 관리자 상품 숨김 성공
- 일반 사용자 관리자 API 접근 실패
- 관리자 역할별 접근 제어 성공/실패

## 관련 문서

- 관리자 역할과 화면 정책: [서비스 정책](Policies)
- 관리자 계정 분리 이유: [ERD 설계 결정](ERD-Spec-Decisions)
- 관리자 API 목록: [API 계약](API-Contracts)
- 관리자 로그인과 역할 확인: [인증/회원 도메인](Domain-Auth-Member)
- 결제 재검증과 정산 운영: [거래/결제/정산 도메인](Domain-Trade-Payment-Settlement)
- 후기/관리자 구현 Issue 후보: [Issue 계획](Issue-Plan)
