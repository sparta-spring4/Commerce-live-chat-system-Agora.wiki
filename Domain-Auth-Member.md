# 인증/회원 도메인

이 문서는 REST API와 WebSocket/STOMP에서 사용자를 식별하고 권한을 확인하는 기준 문서입니다. API 인증 규칙은 [API 명세 사전 결정](API-Spec-Decisions)과 함께 확인합니다.

## 한 줄 설명

인증/회원 도메인은 "이 요청을 보낸 사람이 누구인가"를 확인하는 영역입니다.

## 왜 필요한가요?

중고거래 서비스에서는 아무나 남의 상품을 수정하거나, 남의 채팅방에 들어가거나, 결제하면 안 됩니다. 그래서 모든 중요한 요청은 로그인한 사용자인지 확인해야 합니다.

## 주요 책임

- 회원가입
- 로그인
- 로그아웃
- 토큰 재발급
- 내 정보 조회
- 관심 지역 관리
- 사용자 권한 확인
- 관리자 로그인
- 관리자 역할 확인

## 주요 상태

```text
ACTIVE      정상 사용자
SUSPENDED   정지된 사용자
BLOCKED     차단된 사용자
DELETED     탈퇴/삭제된 사용자
```

## 주요 API

- `POST /api/auth/signup`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `POST /api/auth/reissue`
- `GET /api/users/me`
- `PUT /api/users/me/regions`
- `POST /api/admin/auth/login`
- `GET /api/admin/me`

## 구현 규칙

- 비밀번호는 평문으로 저장하지 않습니다.
- Access Token은 API 인증에 사용합니다.
- Refresh Token은 재발급 또는 로그인 유지에 사용합니다.
- REST API 인증은 Spring Security Filter Chain에서 처리합니다.
- REST API 요청은 `JwtAuthenticationFilter` 또는 같은 역할의 `OncePerRequestFilter` 구현체에서 JWT를 검증합니다.
- JWT가 유효하면 필터에서 인증 객체를 만들고 `SecurityContext`에 저장합니다.
- 관리자 로그인은 일반 사용자 로그인과 분리합니다.
- 관리자 권한은 `ROOT_ADMIN`, `USER_ADMIN`, `PRODUCT_ADMIN`, `SETTLEMENT_ADMIN`으로 나눕니다.
- 요청 body에 들어온 `userId`를 인증 근거로 믿지 않습니다.
- 로그인한 사용자 ID는 SecurityContext 또는 인증 객체에서 꺼냅니다.
- WebSocket/STOMP 인증은 HTTP Filter가 아니라 STOMP `ChannelInterceptor`에서 JWT를 검증합니다.
- `ACTIVE` 상태이고 `deletedAt`이 없는 사용자만 새 행동을 할 수 있습니다.
- 정지/차단/탈퇴 사용자는 상품 등록·수정, 채팅방 생성, 메시지 전송, 네고 제안, 신고 생성, 거래 시작, 쿠폰 발급 같은 새 행동을 할 수 없습니다.
- 과거 거래·채팅·신고처럼 기록 보존이 필요한 조회는 별도 정책에 따라 참여자 또는 관리자에게 허용할 수 있습니다.

## 인증 흐름

### REST API

```text
Client
→ Authorization: Bearer {accessToken}
→ Spring Security Filter Chain
→ JwtAuthenticationFilter
→ JWT 서명/만료/사용자 상태 검증
→ SecurityContext 저장
→ Controller 진입
```

REST API에서는 Controller나 Service가 요청 body의 `userId`를 신뢰하면 안 됩니다. 반드시 `SecurityContext`에 저장된 로그인 사용자 정보를 기준으로 본인 여부와 권한을 확인합니다.

### WebSocket/STOMP

```text
Client
→ STOMP CONNECT 헤더에 JWT 전달
→ ChannelInterceptor
→ JWT 서명/만료/사용자 상태 검증
→ 인증된 사용자만 채팅방 입장/메시지 전송/네고 제안 허용
```

WebSocket은 일반 REST 요청처럼 `JwtAuthenticationFilter`를 매 메시지마다 타지 않습니다. 그래서 STOMP 연결과 메시지 처리 단계에서 `ChannelInterceptor` 검증이 필요합니다.

## 예외 상황

- 이메일 중복
- 비밀번호 불일치
- 토큰 만료
- 토큰 위조
- 정지된 계정
- 차단된 계정
- 탈퇴한 계정
- 권한 없는 관리자 화면 접근

## 테스트 기준

- 회원가입 성공
- 이메일 중복 실패
- 로그인 성공
- 잘못된 비밀번호 로그인 실패
- 토큰 없는 내 정보 조회 실패
- 정지 사용자 접근 실패
- 관리자 역할별 접근 제어 성공/실패

## 관련 문서

- API 인증 규칙과 공통 응답: [API 명세 사전 결정](API-Spec-Decisions)
- 인증/관리자 API 목록: [API 계약](API-Contracts)
- 관리자 역할과 화면 정책: [서비스 정책](Policies)
- 관리자 계정 분리 이유: [ERD 설계 결정](ERD-Spec-Decisions)
- 채팅 WebSocket 인증 적용 위치: [채팅/네고 도메인](Domain-Chat-Nego)
