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

- 검색 결과 캐시(v2, Redis)는 TTL 60초를 사용합니다(`CacheConfig.cacheManager`).
- 인기 검색어는 집계 기준별로 별도 TTL을 둡니다: 실시간 1일, 일간 2일, 주간 15일, 중복 검색 방지(dedup) 1분.

### 캐시 키

검색 캐시는 Spring Cache `@Cacheable`의 캐시 이름 `productSearch`와 아래 key(SpEL)의 조합으로 Redis에 저장됩니다(`ProductSearchCacheLoader`).

```text
search:{keyword}:{regionId}:{category}:{status}:{sido}:{sigungu}:{page}:{size}:{sort}:{direction}
search:popular
popular:keyword:daily:{yyyyMMdd}
popular:keyword:weekly:{yyyyWW}
popular:keyword:dedup:{userId}:{keyword}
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

- v1(`GET /api/v1/products/search`): 캐시 미적용 검색 API. 매 요청 DB 조회.
- v2(`GET /api/v2/products/search`): Redis 원격 캐시(`RedisCacheManager`, `@Cacheable`) 적용 검색 API. 캐시 미스일 때만 DB를 조회합니다(Cache-aside).

## 관련 문서

- 검색/캐싱 구현 기준: [검색/캐싱 도메인](Domain-Search-Caching)
- 검색 API 목록: [API 계약](API-Contracts)
- 상품 변경 시 캐시 무효화: [상품/지역 도메인](Domain-Product-Region)
- 성능 비교 작업 단위: [Issue 계획](Issue-Plan)
