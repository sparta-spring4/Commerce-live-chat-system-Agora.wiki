# 인증/회원 도메인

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
WITHDRAWN   탈퇴한 사용자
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
- 관리자 로그인은 일반 사용자 로그인과 분리합니다.
- 관리자 권한은 `ROOT_ADMIN`, `USER_ADMIN`, `PRODUCT_ADMIN`, `SETTLEMENT_ADMIN`으로 나눕니다.
- 요청 body에 들어온 `userId`를 인증 근거로 믿지 않습니다.
- 로그인한 사용자 ID는 SecurityContext 또는 인증 객체에서 꺼냅니다.

## 예외 상황

- 이메일 중복
- 비밀번호 불일치
- 토큰 만료
- 토큰 위조
- 정지된 계정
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
