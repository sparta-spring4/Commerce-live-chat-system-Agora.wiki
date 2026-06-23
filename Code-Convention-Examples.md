# 코드 컨벤션 예시

이 문서는 [코드 컨벤션](CodeConvention)을 실제 코드로 이해하기 위한 예시입니다.

## Entity 생성

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long sellerId;

    private String title;

    private int price;

    @Enumerated(EnumType.STRING)
    private ProductStatus status;

    private Product(
            Long sellerId,
            String title,
            int price
    ) {
        this.sellerId = sellerId;
        this.title = title;
        this.price = price;
        this.status = ProductStatus.SELLING;
    }

    public static Product create(
            Long sellerId,
            String title,
            int price
    ) {
        return new Product(sellerId, title, price);
    }

    public void reserve() {
        if (this.status != ProductStatus.SELLING
                && this.status != ProductStatus.NEGOTIATING) {
            throw new ServiceException(ProductErrorCode.INVALID_PRODUCT_STATUS);
        }
        this.status = ProductStatus.RESERVED;
    }
}
```

## Request DTO

```java
public record NegoOfferCreateRequest(
        @NotNull Long productId,
        @NotNull @Positive Integer offerPrice
) {
}
```

## Response DTO

```java
public record NegoOfferResponse(
        Long id,
        Long roomId,
        Integer offerPrice,
        NegoOfferStatus status,
        LocalDateTime expiresAt
) {
    public static NegoOfferResponse from(NegoOffer offer) {
        return new NegoOfferResponse(
                offer.getId(),
                offer.getRoomId(),
                offer.getOfferPrice(),
                offer.getStatus(),
                offer.getExpiresAt()
        );
    }
}
```

## Controller

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/nego-offers")
public class NegoOfferController {

    private final NegoOfferService negoOfferService;

    @PostMapping("/{offerId}/accept")
    public ApiResponse<NegoOfferResponse> acceptOffer(
            @PathVariable Long offerId,
            @AuthenticationPrincipal AuthUser authUser
    ) {
        return ApiResponse.success(
                negoOfferService.acceptOffer(offerId, authUser.getId())
        );
    }
}
```

## Service

```java
@Service
@RequiredArgsConstructor
public class NegoOfferService {

    private final NegoOfferRepository negoOfferRepository;
    private final ProductRepository productRepository;

    @Transactional
    public NegoOfferResponse acceptOffer(
            Long offerId,
            Long sellerId
    ) {
        NegoOffer offer = negoOfferRepository.findById(offerId)
                .orElseThrow(() -> new ServiceException(
                        NegoOfferErrorCode.NEGO_OFFER_NOT_FOUND
                ));

        Product product = productRepository.findById(offer.getProductId())
                .orElseThrow(() -> new ServiceException(
                        ProductErrorCode.PRODUCT_NOT_FOUND
                ));

        product.validateSeller(sellerId);
        offer.accept();
        product.reserve();

        return NegoOfferResponse.from(offer);
    }
}
```

## WebSocket 메시지

```java
@Controller
@RequiredArgsConstructor
public class ChatMessageController {

    private final ChatMessageService chatMessageService;

    @MessageMapping("/chat/rooms/{roomId}/messages")
    public void sendMessage(
            @DestinationVariable Long roomId,
            @Valid @Payload ChatMessageRequest request,
            Principal principal
    ) {
        chatMessageService.sendMessage(roomId, request, principal);
    }
}
```

## 테스트

```java
@Test
void 판매자가_제안을_수락하면_상품은_예약중이_된다() {
    // given
    Product product = Product.create(1L, "키보드", 30000);
    NegoOffer offer = NegoOffer.create(10L, product.getId(), 25000);

    // when
    offer.accept();
    product.reserve();

    // then
    assertThat(offer.getStatus()).isEqualTo(NegoOfferStatus.ACCEPTED);
    assertThat(product.getStatus()).isEqualTo(ProductStatus.RESERVED);
}
```
