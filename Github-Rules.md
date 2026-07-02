# GitHub 규칙

## 기본 원칙

- 모든 작업은 Issue 생성 후 진행합니다.
- 작업 브랜치는 `dev` 브랜치를 기준으로 생성합니다.
- `main` 브랜치는 최종 배포/제출 브랜치입니다.
- 작업 완료 후 Pull Request를 생성합니다.
- PR은 리뷰와 테스트 확인 후 merge합니다.

## 브랜치 전략

| 브랜치 | 설명 |
| --- | --- |
| `main` | 최종 배포/제출 |
| `dev` | 통합 개발 |
| `feature/*` | 기능 개발 |
| `fix/*` | 버그 수정 |
| `docs/*` | 문서 수정 |
| `chore/*` | 설정 및 기타 작업 |

## Issue 규칙

- 작업 단위는 가능한 작게 나눕니다.
- 담당자를 지정합니다.
- 제목은 `[도메인] 작업 내용` 형식을 사용합니다.

예시:

```text
[Payment] 결제 승인 API 구현
[Chat] STOMP JWT 인증 구현
[Product] 상품 검색 캐시 적용
[Coupon] Redis Lock 기반 쿠폰 발급 구현
```

## PR 규칙

- PR 대상 브랜치는 `dev`입니다.
- 하나의 PR은 하나의 기능 또는 하나의 이슈를 중심으로 작성합니다.
- 리뷰 요청 전 로컬 테스트와 기본 검증을 완료합니다.
- 관련 Issue 번호를 연결합니다(`close #<번호>`).
- 리뷰가 어려울 정도로 큰 PR은 지양합니다.

## PR 설명 템플릿

저장소의 [`.github/pull_request_template.md`](https://github.com/sparta-spring4/Commerce-live-chat-system-Agora/blob/dev/.github/pull_request_template.md)가 실제 PR 생성 시 자동으로 채워지는 템플릿입니다.

```markdown
# 작업 내용

## 작업 요약

-
-
-

---

# 변경 이유

-
-

---

# 주요 변경 사항

-
-
-

---

# 테스트 및 확인

- [ ] 로컬 실행 확인
- [ ] API 동작 확인
- [ ] 기존 기능 영향 여부 확인
- [ ] 예외 상황 테스트 확인

---

# 리뷰 포인트

-
-

---

# 참고 사항

-
```

- 별도의 "관련 Issue" 항목은 없으며, `close #<번호>`는 "변경 이유" 또는 "참고 사항"에 적습니다.
- "참고 사항"에는 AI를 활용해 작업했다면 무엇을 AI로 했는지(작업/검증 내용)도 함께 적습니다.

## 관련 문서

- Issue 후보와 작업 단위: [Issue 계획](Issue-Plan)
- API 구현 전 확인 문서: [API 계약](API-Contracts)
- 상태 변경 구현 전 확인 문서: [서비스 정책](Policies)
- AI를 활용한 작업 요청 기준: [AI 워크플로우](AI-Workflow)
