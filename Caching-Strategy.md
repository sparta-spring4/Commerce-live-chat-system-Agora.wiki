# 캐싱 전략

이 문서는 검색 캐시와 인기 검색어 캐시의 기준을 정리합니다. 구현 인수인계는 [검색/캐싱 도메인](Domain-Search-Caching)에서 확인합니다.

## 목표

검색 요청이 반복될 때 DB 접근을 줄이고 응답 시간을 개선합니다.

## 인기 검색어

- 실시간 인기 검색어
- 일간 인기 검색어
- 주간 인기 검색어

## 검색 캐시

### TTL

- 검색 결과 캐시는 기본 TTL 5분을 사용합니다.
- 인기 검색어는 집계 기준별로 별도 TTL을 둡니다.

### 캐시 키

```text
product:search:v2:{keyword}:{regionId}:{categoryId}:{page}:{size}:{sort}
popular:keyword:realtime
popular:keyword:daily:{yyyyMMdd}
popular:keyword:weekly:{yyyyWW}
```

## 캐시 무효화

MVP에서는 단순하고 설명 가능한 정책을 우선합니다.

- 상품 등록, 수정, 삭제 시 `product:search:*` 검색 캐시를 무효화합니다.
- 인기 검색어 캐시는 검색 결과 캐시와 분리해서 관리합니다.
- 고도화 단계에서는 변경된 상품의 지역, 카테고리, 키워드와 관련된 캐시만 무효화하는 방식을 검토합니다.

## 성능 비교 기준

- 응답 시간
- TPS
- DB query count

## 비교 시나리오

- v1: 캐시 미적용 검색 API
- v2: Local Memory Cache 적용 검색 API
- Plus: Redis Cache 적용 검색 API

## 관련 문서

- 검색/캐싱 구현 기준: [검색/캐싱 도메인](Domain-Search-Caching)
- 검색 API 목록: [API 계약](API-Contracts)
- 상품 변경 시 캐시 무효화: [상품/지역 도메인](Domain-Product-Region)
- 성능 비교 작업 단위: [Issue 계획](Issue-Plan)
