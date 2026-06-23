# Issue 계획

이 문서는 GitHub Issue 생성 전 검토용입니다. 사용자가 API 목록과 작업 단위를 승인한 뒤 Issue로 생성합니다.

Issue를 만들 때는 이 문서만 보고 바로 구현하지 않습니다. 작업 대상 도메인 문서, [API 계약](API-Contracts), [서비스 정책](Policies)을 함께 확인한 뒤 Issue 본문에 성공 조건과 예외 조건을 적습니다.

## Issue 생성 원칙

- Issue 하나는 하나의 도메인 기능 또는 검증 가능한 작업 단위로 만듭니다.
- API 구현 Issue에는 요청/응답 DTO, 권한, 예외, 테스트가 포함되어야 합니다.
- 캐싱, 동시성, 결제, 채팅은 구현 Issue와 테스트/검증 Issue를 분리할 수 있습니다.

## 1차 MVP Issue 후보

### Global/Auth

- [Global] 공통 응답/예외 처리 구성
- [Auth] Spring Security 설정 및 JWT Filter Chain 구성
- [Auth] 회원가입/로그인/로그아웃/토큰 재발급 구현
- [Member] 내 정보 조회 구현

### Product/Search

- [Product] 상품 등록/목록/상세/수정/삭제 구현
- [Region] 지역 목록 조회 구현
- [Search] 상품 검색 v1 캐시 미적용 구현
- [Search] 상품 검색 v2 Local Cache 적용 구현
- [Search] 인기 검색어 실시간/일간/주간 조회 구현
- [Search] 캐시 적용 전/후 성능 비교 문서화

### Chat/Nego

- [Chat] WebSocket/STOMP 기본 설정
- [Chat] STOMP ChannelInterceptor JWT 인증 구현
- [Chat] 채팅방 생성/목록/메시지 조회 구현
- [Chat] 메시지 송수신/읽음 처리 구현
- [Chat] Redis Pub/Sub 기반 메시지 전달 구현
- [Nego] 네고 제안/거절/최종 승인 구현
- [Nego] 네고 24시간 만료 및 12시간 연장 구현
- [Nego] 판매자 최종 승인 시 다른 제안 자동 만료 처리

### Trade/Payment

- [Trade] 거래 생성/상세 조회 구현
- [Payment] PortOne 결제 사전 등록 구현
- [Payment] 결제 검증 및 확정 구현
- [Payment] PG 웹훅 수신 구현
- [Trade] 24시간 미결제 예약 만료 처리 구현
- [Trade] 거래 완료 처리 및 정산 가능 상태 전환 구현
- [Payment] 환불 요청 구현

### Coupon/Concurrency

- [Coupon] 선착순 이벤트 목록 조회 구현
- [Coupon] 사용자당 1회 쿠폰 발급 구현
- [CouponAdmin] 관리자 쿠폰 정책 생성/조회 구현
- [CouponAdmin] 지정 사용자 쿠폰 발급 구현
- [CouponAdmin] 전체 사용자 쿠폰 발송 구현
- [CouponAdmin] 쿠폰 발급 내역 조회 구현
- [Concurrency] 동시성 실패 재현 테스트 작성
- [Concurrency] Redis Lock 기반 쿠폰 발급 제어 구현
- [Concurrency] 100명 동시 요청/30개 발급 검증 테스트 작성

### Review/Admin

- [Review] 거래 후기 작성/조회 구현
- [SmileScore] 스마일지수 조회 및 평가 반영 구현
- [Admin] 관리자 로그인/로그아웃/내 정보 조회 구현
- [Admin] 역할별 관리자 대시보드 분기 구현
- [UserAdmin] 사용자 목록/상태 변경 구현
- [ProductAdmin] 상품 목록/숨김 처리 구현
- [SettlementAdmin] 결제/환불 목록 조회 구현
- [SettlementAdmin] 판매자 정산 실행 구현
- [RootAdmin] 관리자 권한 변경 구현

## Plus Issue 후보

- [Product] 상품 이미지 업로드 구현
- [Like] 찜 등록/취소/목록 구현
- [Report] 유저/상품 신고 구현
- [UserAdmin] 유저 신고 처리 구현
- [ProductAdmin] 상품 신고 처리 구현
- [Deploy] Docker/AWS/GitHub Actions CI/CD 구성
- [Index] 검색 쿼리 인덱스 최적화 및 EXPLAIN 비교

## 관련 문서

- API 목록과 권한: [API 계약](API-Contracts)
- 상태 enum과 정책: [서비스 정책](Policies)
- 작업 브랜치와 PR 규칙: [GitHub 규칙](Github-Rules)
- MVP/Plus 범위: [MVP](MVP)
- 도메인별 구현 기준: [도메인 개요](Domain-Overview)
