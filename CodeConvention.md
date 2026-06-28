# 코드 컨벤션

## 패키지 구조

- 패키지는 도메인 기준으로 분리합니다.
- 공통 설정, 응답, 예외, 보안은 `global` 패키지에 둡니다.
- 도메인 내부는 역할별 패키지로 분리합니다.

```text
global/
 ├─ config/
 ├─ exception/
 ├─ response/
 └─ security/

domain/
 ├─ payment/
 │   ├─ controller/
 │   ├─ service/
 │   ├─ repository/
 │   ├─ entity/
 │   ├─ dto/
 │   │   ├─ request/
 │   │   └─ response/
 │   └─ exception/
 ├─ auth/
 ├─ product/
 └─ member/
```

## 클래스 네이밍

| 구분 | 규칙 |
| --- | --- |
| Controller | `XxxController` |
| Service | `XxxService` |
| Repository | `XxxRepository` |
| Entity | `Xxx` |
| Request DTO | `XxxRequest` |
| Response DTO | `XxxResponse` |
| ErrorCode | `XxxErrorCode` |
| Exception | `XxxException` |

## Controller

- 요청/응답만 담당합니다.
- 비즈니스 로직은 Service에 위임합니다.
- Entity를 직접 반환하지 않습니다.
- Request/Response DTO를 사용합니다.
- API 응답은 공통 Response 형식을 사용합니다.

## Service

- 비즈니스 로직을 담당합니다.
- 여러 도메인의 흐름 조합은 ApplicationService 또는 Facade로 분리합니다.
- 트랜잭션은 필요한 범위에서만 사용합니다.
- Entity 상태 변경은 setter보다 도메인 메서드를 사용합니다.

## Entity

- `@Setter` 사용을 지양합니다.
- JPA 기본 생성자는 `protected`로 설정합니다.
- 객체 생성은 정적 팩토리 메서드 사용을 권장합니다.
- 상태 변경은 의미 있는 메서드로 처리합니다.

## 예외

- 공통 예외는 `global.exception` 패키지에서 관리합니다.
- 도메인 예외는 각 도메인의 `exception` 패키지에서 관리합니다.
- ErrorCode는 `{DOMAIN}_{3자리 숫자}` 형식을 권장합니다.

## 테스트

- 핵심 비즈니스 로직은 테스트를 작성합니다.
- 테스트 코드는 given/when/then 패턴을 사용합니다.
- 동시성 기능은 실패 재현 테스트와 해결 후 성공 테스트를 모두 작성합니다.
- Repository slice 테스트는 공통 테스트 설정을 사용해 Querydsl 인프라를 import하고 기본 `data.sql` 로딩으로 인한 fixture 충돌을 피합니다.
