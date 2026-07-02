# API 명세 사전 결정

API를 만들기 전에 팀이 헷갈리지 않도록 미리 정한 규칙입니다.

이 문서는 API를 어떤 형식으로 만들지 정하는 문서입니다. 어떤 API가 필요한지는 [API 계약](API-Contracts)을 기준으로 확인하고, 상태 변경 가능 여부는 [서비스 정책](Policies)을 기준으로 확인합니다.

## 1. 경로 규칙

- REST API는 `/api`로 시작합니다.
- 리소스 이름은 복수형을 사용합니다.
- 기존 Notion SA 문서의 경로를 우선하되, 새 API는 같은 스타일로 맞춥니다.
- WebSocket 목적지는 REST API가 아니므로 `/api`를 붙이지 않습니다.

## 2. 응답 규칙

성공/실패 응답 모두 공통 `ApiResponse` 레코드(`status`, `message`, `data`)로 감쌉니다(INV-C2와 일치).

```json
{
  "status": "SUCCESS",
  "message": "요청 성공",
  "data": {}
}
```

실패 응답도 같은 포맷을 사용하며, `status`는 `"ERROR"` 고정값입니다. 도메인별 에러 코드 문자열(`"PRODUCT_001"` 등)은 `data`에 담기지 않고, 실패 사유는 `message`에 사람이 읽을 수 있는 문장으로 담깁니다. 에러 분류는 `global/exception/ErrorCode.java`의 전역 enum과 HTTP 상태 코드로 구분합니다.

```json
{
  "status": "ERROR",
  "message": "상품이 존재하지 않습니다.",
  "data": null
}
```

## 3. 인증 규칙

- Public API를 제외하면 JWT 인증이 필요합니다.
- REST API는 Spring Security Filter Chain에서 JWT 인증 필터를 적용합니다.
- JWT 인증 필터 이름은 `JwtAuthenticationFilter`를 기본으로 사용합니다.
- `JwtAuthenticationFilter`는 `Authorization: Bearer {accessToken}` 헤더를 읽고 토큰 서명, 만료 시간, 사용자 상태를 검증합니다.
- 검증에 성공하면 인증 객체를 `SecurityContext`에 저장합니다.
- 관리자 API는 관리자 권한이 필요합니다.
- 판매자 전용 작업은 상품 소유자 또는 판매자 권한 확인이 필요합니다.
- 채팅 WebSocket은 STOMP ChannelInterceptor에서 JWT를 검증합니다.
- WebSocket/STOMP 인증은 REST API용 `JwtAuthenticationFilter`가 아니라 `ChannelInterceptor` 책임입니다.

## 4. 페이지네이션

일반 목록 API는 offset 기반 페이지네이션을 사용합니다.

```text
page=0&size=20&sort=createdAt,desc
```

채팅 메시지는 메시지 양이 많아질 수 있으므로 cursor 기반 조회를 고려합니다. MVP에서는 offset으로 시작해도 되지만, 최종 목표는 cursor입니다.

## 5. 상태 전이

상태 변경 API는 반드시 다음을 명확히 합니다.

- 변경 전 필요한 상태
- 변경 후 상태
- 누가 요청할 수 있는지
- 실패할 수 있는 조건

예:

```text
NegoOffer PENDING
→ Seller accept
→ NegoOffer ACCEPTED
→ Product RESERVED
→ Trade PAYMENT_PENDING
```

## 6. 미정 항목 처리

미정 항목은 임의로 구현하지 않습니다.

문서에는 아래처럼 표시합니다.

```text
확인 필요: 스마일지수 미평가 시 60점 자동 반영 유지 여부
가정: 이미지 업로드는 Plus 범위
MVP 제외: OAuth 로그인
```

## 관련 문서

- API 목록과 MVP/Plus 범위: [API 계약](API-Contracts)
- 인증 책임 분리: [인증/회원 도메인](Domain-Auth-Member)
- 상태 enum과 상태 전이 기준: [서비스 정책](Policies)
- 거래/결제 상태 변경 예시: [거래/결제 플로우](Trade-Payment-Flow)
- WebSocket 목적지와 채팅 인증: [채팅/네고 도메인](Domain-Chat-Nego)
