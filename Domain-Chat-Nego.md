# 채팅/네고 도메인

이 문서는 채팅방, STOMP 메시지, 네고 제안과 승인 흐름을 구현할 때 확인하는 인수인계 문서입니다.

## 한 줄 설명

채팅/네고 도메인은 "구매자와 판매자가 대화하고 가격을 정하는 영역"입니다.

## 왜 중요한가요?

아고라의 핵심 차별점은 채팅방 안에서 가격을 협상하고, 판매자가 한 구매자를 최종 승인해야 결제가 가능하다는 점입니다.

## 주요 책임

- 채팅방 생성
- 실시간 메시지 전송
- 메시지 조회
- 읽음 처리
- 이미지 메시지
- 네고 제안
- 네고 거절
- 네고 연장
- 네고 최종 승인
- 다른 제안 자동 만료

## 네고 상태

```text
PENDING               판매자 응답 대기
EXTENSION_REQUESTED   구매자가 연장 요청
EXTENDED              판매자가 연장 승인
ACCEPTED              판매자가 최종 승인
REJECTED              판매자가 거절
EXPIRED               유효시간 만료
CANCELLED             취소
```

## 기본 흐름

```text
구매자 채팅방 생성
→ 구매자 네고 제안
→ 24시간 타이머 시작
→ 구매자가 연장 요청(제안당 1회 제한) → 판매자가 연장 승인/거절
→ 판매자가 수락/거절
→ 수락 시 해당 구매자에게만 결제하기 버튼 노출
→ 다른 제안은 자동 만료 또는 거절 처리
```

## 주요 API

- `POST /api/chat/rooms`
- `POST /api/chat/rooms/products/{productId}`
- `GET /api/chat/rooms`
- `GET /api/chat/rooms/{roomId}/messages`
- `POST /api/chat/rooms/{roomId}/images`
- `PATCH /api/chat/rooms/{roomId}/read`
- `POST /api/chat/rooms/{roomId}/nego-offers`
- `GET /api/chat/rooms/{roomId}/nego-offers/current`
- `POST /api/nego-offers/{offerId}/accept`
- `POST /api/nego-offers/{offerId}/reject`
- `POST /api/nego-offers/{offerId}/cancel`
- `POST /api/nego-offers/{offerId}/extension-request`
- `POST /api/nego-offers/{offerId}/extension-approve`
- `POST /api/nego-offers/{offerId}/extension-reject`
- `POST /api/nego-offers/{offerId}/expire`

## WebSocket

```text
연결: /ws
발신: /pub/chat/rooms/{roomId}/messages
구독: /sub/chat/rooms/{roomId}
```

## 구현 규칙

- 익명 사용자는 메시지를 보낼 수 없습니다.
- STOMP ChannelInterceptor에서 JWT를 검증합니다.
- 채팅방 참여자만 메시지를 조회하고 보낼 수 있습니다.
- 새 채팅방 생성, 텍스트 메시지 전송, 이미지 메시지 전송은 `ACTIVE` 사용자만 가능합니다.
- 삭제/정지/차단된 회원도 과거 기록 보존 목적의 채팅방 목록과 메시지 조회는 참여자 기준으로 허용합니다.
- 메시지 응답에는 `senderId`, `senderNickname`, `messageType`을 포함해 판매자와 구매자 중 누가 보냈는지 구분합니다.
- 메시지는 최대 3개월 보관합니다.
- Redis Pub/Sub으로 여러 서버 간 메시지를 전달합니다.
- 판매자가 최종 승인하면 해당 채팅방의 네고 제안 기능은 비활성화됩니다.
- 네고 제안 생성은 상품 row lock을 잡은 뒤 상품이 `RESERVED` 또는 `SOLD`인지 확인합니다.
- 네고 수락과 새 제안 생성이 동시에 들어와도 동일 상품에 accepted offer 외 활성 오퍼가 남으면 안 됩니다.

## 예외 상황

- 채팅방 없음
- 채팅방 참여자가 아님
- 이미 수락된 제안에 다시 응답
- 만료된 제안 수락
- 판매자가 아닌 사용자가 수락/거절
- 구매자가 아닌 사용자가 연장 요청
- 판매자가 아닌 사용자가 연장 승인/거절
- 같은 제안에 두 번째 연장 요청

## 테스트 기준

- 인증 사용자의 메시지 전송 성공
- 익명 메시지 전송 실패
- 비참여자 메시지 조회 실패
- 비활성 사용자의 새 채팅방 생성/메시지 전송 실패
- 삭제 사용자의 기존 채팅방 목록 조회 유지
- 네고 제안 24시간 만료 처리
- 판매자 수락 시 다른 제안 자동 만료
- 수락된 구매자에게만 결제 가능 상태 생성
- 네고 수락과 새 제안 생성 동시 요청 후 상품/거래/오퍼 상태 invariant 유지

## 관련 문서

- 채팅/네고 단계별 정책: [채팅/네고 플로우](Chat-Nego-Flow)
- 네고 상태 enum과 거래 원칙: [서비스 정책](Policies)
- WebSocket 인증 책임: [인증/회원 도메인](Domain-Auth-Member)
- 채팅/네고 API 목록: [API 계약](API-Contracts)
- 네고와 거래 Entity 분리 이유: [ERD 설계 결정](ERD-Spec-Decisions)
- 채팅/네고 구현 Issue 후보: [Issue 계획](Issue-Plan)
