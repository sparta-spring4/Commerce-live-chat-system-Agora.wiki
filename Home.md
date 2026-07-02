# 아고라 Wiki

아고라는 7판 팀이 개발하는 지역 기반 중고거래 플랫폼입니다.

구매자와 판매자는 채팅방에서 가격을 협상하고, 판매자가 특정 구매자의 제안을 최종 승인하면 해당 구매자에게만 24시간 동안 결제 권한이 부여됩니다. 결제 이후에는 안전거래 흐름에 따라 결제금이 보류되고, 거래 완료 후 정산됩니다.

## 핵심 목표

- 단순 CRUD보다 실제 커머스 환경에서 발생하는 성능, 동시성, 실시간 통신, 결제/정산 문제를 직접 설계하고 검증합니다.
- 검색 캐싱, Redis Lock 기반 동시성 제어, WebSocket/STOMP 채팅, PortOne 결제 검증, 내부 정산 보류 흐름을 핵심 구현 대상으로 둡니다.
- Wiki를 최종 설계 문서로 사용하고, GitHub Issue와 PR을 실제 작업 기록으로 사용합니다.

## 핵심 기능

- 지역 기반 상품 등록/조회/검색
- 상품 검색 및 인기 검색어
- Redis 원격 캐시 기반 검색 성능 개선
- 선착순 이벤트 쿠폰 발급
- Redis Lock 기반 동시성 제어
- 구매자-판매자 실시간 채팅
- 채팅방 안에서 네고 제안/연장/수락/거절/만료
- 판매자 최종 승인 후 24시간 결제권 부여
- PortOne 기반 PG 결제 사전 등록 및 결제 검증
- PG 결제 + 내부 정산 보류 기반 안전거래
- 거래 완료 후 후기/스마일지수
- 관리자 상품/신고/결제/정산 관리
- Docker, AWS, GitHub Actions 기반 CI/CD

## 문서

### 문서 사용 기준

Wiki는 같은 내용을 여러 곳에 반복해서 적기보다, 각 문서가 맡는 기준을 분리하고 서로 참조하는 방식으로 관리합니다.

| 확인하려는 것 | 기준 문서 | 함께 볼 문서 |
| --- | --- | --- |
| 서비스 전체 흐름 | [온보딩 가이드](Onboarding-Guide) | [도메인 개요](Domain-Overview), [용어 사전](Glossary) |
| 상태 enum과 핵심 정책 | [서비스 정책](Policies) | [거래/결제 플로우](Trade-Payment-Flow), [채팅/네고 플로우](Chat-Nego-Flow) |
| API 목록과 권한 | [API 계약](API-Contracts) | [API 명세 사전 결정](API-Spec-Decisions), [각 도메인 문서](#도메인별-인수인계) |
| Entity 관계 | [ERD](ERD) | [ERD 설계 결정](ERD-Spec-Decisions), [각 도메인 문서](#도메인별-인수인계) |
| 구현 시 주의할 업무 규칙 | [각 도메인 문서](#도메인별-인수인계) | [서비스 정책](Policies), [API 계약](API-Contracts) |
| 실제 작업 단위 | [Issue 계획](Issue-Plan) | [MVP](MVP), [API 계약](API-Contracts) |

### 처음 읽는 순서

- [온보딩 가이드](Onboarding-Guide): 새 팀원이나 인턴이 프로젝트를 처음 이해할 때 읽는 문서
- [용어 사전](Glossary): 아고라에서 쓰는 상품, 네고, 거래, 결제, 정산 용어 설명
- [Spec Kit 검증](Spec-Kit-Validation)
- [Constitution](Constitution)
- [프로젝트 범위](Agora)
- [요구사항](Requirements)
- [MVP](MVP)
- [기술 스택](TechStack)

### 설계와 정책

- [서비스 정책](Policies)
- [거래/결제 플로우](Trade-Payment-Flow)
- [채팅/네고 플로우](Chat-Nego-Flow)
- [캐싱 전략](Caching-Strategy)
- [동시성 전략](Concurrency-Strategy)
- [ERD](ERD)
- [ERD 설계 결정](ERD-Spec-Decisions)

### 도메인별 인수인계

- [도메인 개요](Domain-Overview)
- [인증/회원 도메인](Domain-Auth-Member)
- [상품/지역 도메인](Domain-Product-Region)
- [검색/캐싱 도메인](Domain-Search-Caching)
- [채팅/네고 도메인](Domain-Chat-Nego)
- [거래/결제/정산 도메인](Domain-Trade-Payment-Settlement)
- [쿠폰/동시성 도메인](Domain-Coupon-Concurrency)
- [후기/스마일지수/신고/관리자 도메인](Domain-Review-Admin)

### API와 작업

- [API 범위](API-Scope)
- [API 계약](API-Contracts)
- [API 명세 사전 결정](API-Spec-Decisions)
- [Issue 계획](Issue-Plan)

### 개발 규칙

- [코드 컨벤션](CodeConvention)
- [코드 컨벤션 예시](Code-Convention-Examples)
- [GitHub 규칙](Github-Rules)
- [AI 워크플로우](AI-Workflow)

### 정책 결정과 검증 기준

- [Decisions](Decisions)
- [Invariants](Invariants)
- [State-Transitions](State-Transitions)

## 운영 원칙

- Notion은 회의, SA 초안, 임시 정리 공간으로 사용합니다.
- GitHub Wiki는 최종 정리된 프로젝트 공식 문서로 사용합니다.
- Wiki에는 큰 설계와 정책을 남깁니다.
- GitHub Issue에는 실제 구현할 세부 작업을 남깁니다.
- PR에는 구현 결과, 검증 내용, 리뷰 기록을 남깁니다.
- 새로 합류한 팀원은 [온보딩 가이드](Onboarding-Guide)부터 읽고, [자신이 맡은 도메인 문서](#도메인별-인수인계)를 이어서 읽습니다.
