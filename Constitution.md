# Constitution

아고라 프로젝트의 최상위 개발 원칙입니다. 요구사항, API, 구현, 테스트, PR 리뷰는 이 문서를 우선 기준으로 판단합니다.

## 1. 도메인 우선 설계

- 패키지는 도메인 기준으로 나눕니다.
- Controller는 요청/응답만 담당합니다.
- Service는 비즈니스 규칙을 담당합니다.
- 여러 도메인을 조합하는 흐름은 ApplicationService 또는 Facade로 분리합니다.
- Entity 상태 변경은 setter가 아니라 의미 있는 도메인 메서드로 처리합니다.

## 2. 상태 전이 명시

- 상품, 네고, 거래, 결제, 정산 상태는 enum으로 관리합니다.
- 상태 변경 API는 변경 전 조건과 변경 후 결과를 테스트해야 합니다.
- 거래/결제/정산은 임의 상태 변경을 허용하지 않습니다.
- 결제 완료 이후 판매자 일방 취소는 신뢰 점수와 관리자 검토 대상입니다.

## 3. API 계약 우선

- API 구현 전 요청, 응답, 권한, 상태 변경, 예외를 먼저 정의합니다.
- Entity를 직접 응답하지 않습니다.
- Request DTO와 Response DTO를 분리합니다.
- API 응답은 공통 Response 형식을 사용합니다.

## 4. 검증 가능한 성능 개선

- 캐싱, 인덱싱, 동시성 제어는 구현만으로 완료하지 않습니다.
- 적용 전/후 지표를 비교해야 합니다.
- 성능 비교 기준은 응답 시간, TPS, DB query count입니다.
- 동시성 기능은 실패 재현 테스트와 해결 후 성공 테스트를 모두 작성합니다.

## 5. 안전한 결제 흐름

- 결제는 PortOne 사전 등록과 결제 단건 조회 검증을 거칩니다.
- 클라이언트가 전달한 결제 금액을 신뢰하지 않습니다.
- PG 웹훅은 필수로 수신합니다.
- 거래 완료 전 결제금은 정산 보류 상태로 관리합니다.

## 6. 인증과 권한

- 인증이 필요한 API는 JWT 기반 인증을 적용합니다.
- REST API 인증은 Spring Security Filter Chain에서 `JwtAuthenticationFilter`로 처리합니다.
- `JwtAuthenticationFilter`는 `OncePerRequestFilter` 기반으로 구현하고, 유효한 토큰이면 인증 정보를 `SecurityContext`에 저장합니다.
- WebSocket/STOMP 메시지는 ChannelInterceptor에서 JWT를 검증합니다.
- REST API 인증 필터와 WebSocket ChannelInterceptor의 책임을 혼동하지 않습니다.
- 익명 사용자는 채팅 메시지와 네고 제안을 보낼 수 없습니다.
- 관리자 API는 관리자 권한을 요구합니다.
- 관리자 권한은 `ROOT_ADMIN`, `USER_ADMIN`, `PRODUCT_ADMIN`, `SETTLEMENT_ADMIN`으로 분리합니다.
- 일반 사용자 로그인과 관리자 로그인은 분리합니다.
- 관리자 로그인 후 역할에 따라 다른 관리자 화면과 API 접근 권한을 제공합니다.

## 7. 협업과 기록

- 모든 구현 작업은 GitHub Issue에서 시작합니다.
- PR은 하나의 기능 또는 하나의 이슈를 중심으로 작성합니다.
- PR에는 구현 내용, 검증 결과, 관련 Issue를 남깁니다.
- AI 도움을 받은 경우 설명 가능한 수준으로 이해하고 기록합니다.
