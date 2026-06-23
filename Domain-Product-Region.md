# 상품/지역 도메인

이 문서는 상품, 지역, 상품 상태를 구현할 때 확인하는 인수인계 문서입니다.

## 한 줄 설명

상품/지역 도메인은 "어떤 상품을 어디에서 팔고 있는가"를 관리합니다.

## 왜 중요한가요?

아고라는 지역 기반 중고거래 플랫폼입니다. 사용자는 자신의 관심 지역 또는 인접 지역에 있는 상품을 보고 거래합니다.

## 주요 책임

- 상품 등록
- 상품 목록 조회
- 상품 상세 조회
- 상품 수정
- 상품 삭제 또는 숨김
- 상품 이미지 관리
- 관심 지역 기반 상품 조회
- 찜 기능

## 상품 상태

```text
SELLING       판매중
NEGOTIATING   네고 진행중
RESERVED      예약중
SOLD          판매완료
HIDDEN        숨김
DELETED       삭제
```

## 상태 변화

```text
SELLING
→ NEGOTIATING    구매자가 네고를 시작함
→ RESERVED       판매자가 한 구매자를 최종 승인함
→ SOLD           구매자가 결제를 완료함

SELLING/HIDDEN/DELETED는 관리자나 판매자 작업에 따라 바뀔 수 있음
```

## 주요 API

- `POST /api/products`
- `GET /api/products`
- `GET /api/products/{productId}`
- `PATCH /api/products/{productId}`
- `DELETE /api/products/{productId}`
- `GET /api/users/me/products`
- `GET /api/regions`

## 구현 규칙

- 상품 수정/삭제는 판매자 본인만 가능합니다.
- 삭제는 기본적으로 soft delete 또는 숨김 처리를 우선합니다.
- `SOLD` 상태 상품은 일반 구매 흐름에서 다시 거래할 수 없습니다.
- `RESERVED` 상태 상품은 승인된 구매자만 결제할 수 있습니다.
- 상품 등록/수정/삭제 시 검색 캐시 무효화가 필요합니다.

## 예외 상황

- 상품 없음
- 판매자가 아닌 사용자의 수정/삭제 요청
- 삭제된 상품 조회
- 판매완료 상품에 대한 네고 요청
- 예약중 상품에 대한 다른 구매자의 결제 시도

## 테스트 기준

- 판매자 상품 등록 성공
- 본인 상품 수정 성공
- 타인 상품 수정 실패
- 상품 삭제 후 목록 제외
- 상품 상태가 거래 흐름에 맞게 변경되는지 검증

## 관련 문서

- 상품 상태 enum과 거래 원칙: [서비스 정책](Policies)
- 상품 API 목록: [API 계약](API-Contracts)
- 상품과 거래 상태 분리 이유: [ERD 설계 결정](ERD-Spec-Decisions)
- 상품 변경 시 검색 캐시 처리: [검색/캐싱 도메인](Domain-Search-Caching)
- 상품/검색 구현 Issue 후보: [Issue 계획](Issue-Plan)
