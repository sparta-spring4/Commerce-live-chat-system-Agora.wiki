# 검색/캐싱 도메인

이 문서는 상품 검색, 인기 검색어, 검색 캐시를 구현할 때 확인하는 인수인계 문서입니다.

## 한 줄 설명

검색/캐싱 도메인은 "사용자가 상품을 빠르게 찾게 하는 영역"입니다.

## 왜 필요한가요?

검색은 사용자가 가장 자주 누르는 기능입니다. 매번 DB를 조회하면 느려지고 서버 부담이 커집니다. 그래서 자주 반복되는 검색 결과는 잠깐 저장해 둡니다.

## 주요 책임

- 상품 검색
- 인기 검색어 집계
- 검색 결과 캐싱
- 캐시 무효화
- 성능 비교

## 인기 검색어 기준

- 실시간 인기 검색어
- 일간 인기 검색어
- 주간 인기 검색어

## 캐시 키

검색 캐시는 Spring Cache `@Cacheable`의 캐시 이름 `productSearch`와 아래 key(SpEL)의 조합으로 Redis에 저장됩니다.

```text
search:{keyword}:{regionId}:{category}:{status}:{sido}:{sigungu}:{page}:{size}:{sort}:{direction}
search:popular
popular:keyword:daily:{yyyyMMdd}
popular:keyword:weekly:{yyyyWW}
popular:keyword:dedup:{userId}:{keyword}
```

## TTL

- 검색 결과 캐시(v2, Redis): 60초
- 인기 검색어: 실시간 1일, 일간 2일, 주간 15일, 중복 검색 방지(dedup) 1분

## 주요 API

- `GET /api/v1/products/search`
- `GET /api/v2/products/search`
- `GET /api/search/keywords/realtime`
- `GET /api/search/keywords/daily`
- `GET /api/search/keywords/weekly`

## 구현 규칙

- v1은 캐시 미적용 검색 API입니다.
- v2는 Redis 원격 캐시(`@Cacheable`, `RedisCacheManager`) 적용 검색 API입니다.
- 같은 조건의 검색 요청은 같은 캐시 키를 사용합니다.
- 상품 등록/수정/삭제 시 검색 캐시를 무효화합니다.
- 성능 비교는 응답 시간, TPS, DB query count를 사용합니다.

## 예외 상황

- 잘못된 페이지 번호
- 너무 긴 검색어
- 존재하지 않는 카테고리
- 캐시 장애 시 DB 조회 fallback 여부는 구현 시 결정해야 합니다.

## 테스트 기준

- v1 검색 성공
- v2 검색 성공
- 같은 검색 조건에서 캐시 hit 확인
- 상품 수정 후 캐시 무효화 확인
- 인기 검색어 실시간/일간/주간 집계 확인

## 관련 문서

- 검색 캐시 TTL과 성능 비교 기준: [캐싱 전략](Caching-Strategy)
- 검색 API 목록: [API 계약](API-Contracts)
- 상품 변경으로 인한 캐시 무효화 기준: [상품/지역 도메인](Domain-Product-Region)
- 검색 구현 Issue 후보: [Issue 계획](Issue-Plan)
- 기술 스택: [기술 스택](TechStack)
