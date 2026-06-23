# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

## 1. Phân tích lỗ hổng của đoạn code ban đầu

Đoạn code tuy chạy được nhưng chưa đáp ứng tiêu chuẩn Production vì có nhiều rủi ro:

- Không kiểm tra dữ liệu đầu vào (`order` hoặc `order.getItems()` có thể `null` hoặc rỗng).
- `findById(...).orElse(null)` có thể trả về `null`, dễ gây `NullPointerException`.
- Không kiểm tra số lượng tồn kho trước khi trừ kho, có thể dẫn đến số lượng âm.
- Không xử lý ngoại lệ khi gọi `PaymentGateway`, nếu thanh toán thất bại chương trình có thể dừng giữa chừng.
- Không sử dụng `@Transactional`, dẫn đến mất tính nguyên tử (Atomicity). Nếu đã trừ kho nhưng thanh toán thất bại thì dữ liệu bị sai lệch.
- Không ghi log nên khó theo dõi và truy vết khi xảy ra lỗi.
- Không có đối tượng kết quả chuẩn để trả về cho tầng Controller.
- Chưa có Unit Test để kiểm thử các trường hợp lỗi.

---

# 2. Chuỗi Prompt cải tiến

## Vòng 1 – Robustness

```text
Role:
Bạn là Java Backend Developer.

Goal:
Refactor hàm placeOrder() để tăng tính an toàn.

Context:
Đây là service xử lý đặt hàng của hệ thống thương mại điện tử.

Constraint:
- Kiểm tra order và danh sách items không được null hoặc rỗng.
- Kiểm tra Product tồn tại.
- Nếu tồn kho không đủ thì ném OutOfStockException.
- Nếu Payment Gateway lỗi thì ném PaymentFailedException.
- Không sử dụng orElse(null).
- Sinh mã nguồn Java hoàn chỉnh.
```

---

## Vòng 2 – Maintainability & Clean Code

```text
Role:
Bạn là Senior Spring Boot Developer.

Goal:
Nâng cấp service theo chuẩn Production.

Constraint:
- Thêm @Transactional để đảm bảo ACID.
- Nếu thanh toán thất bại phải rollback việc trừ kho.
- Sử dụng Lombok (@RequiredArgsConstructor).
- Sử dụng @Slf4j để log INFO và ERROR.
- Không thay đổi nghiệp vụ.
```

---

## Vòng 3 – Context-specific Tuning

```text
Role:
Bạn là Senior Java Engineer kiêm QA Engineer.

Goal:
Hoàn thiện OrderPlacementService.

Constraint:
- Trả về OrderPlacementResult gồm:
  + status
  + message
  + orderId
- Viết JUnit 5 + Mockito.
- Mock InventoryRepository, PaymentGateway và OrderRepository.
- Viết test case thanh toán thất bại.
- Đảm bảo PaymentFailedException được ném ra và transaction rollback.
```

---

# 3. Minh chứng chạy thực tế (lượt chat cuối)

## OrderPlacementService

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional
    public OrderPlacementResult placeOrder(Order order) {

        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Order is invalid");
        }

        log.info("Start placing order...");

        for (OrderItem item : order.getItems()) {

            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() ->
                            new RuntimeException("Product not found"));

            if (product.getStock() < item.getQuantity()) {
                throw new OutOfStockException("Product out of stock");
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }

        try {
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        } catch (Exception ex) {
            log.error("Payment failed", ex);
            throw new PaymentFailedException("Payment failed");
        }

        orderRepository.save(order);

        log.info("Order placed successfully");

        return new OrderPlacementResult(
                "SUCCESS",
                "Order placed successfully",
                order.getId()
        );
    }
}
```

---

## JUnit Test

```java
@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService service;

    @Test
    void paymentFailed_shouldThrowException() {

        Product product = new Product();
        product.setStock(10);

        OrderItem item = new OrderItem();
        item.setProductId(1L);
        item.setQuantity(2);

        Order order = new Order();
        order.setCustomerId(100L);
        order.setTotalAmount(500000.0);
        order.setItems(List.of(item));

        when(inventoryRepository.findById(1L))
                .thenReturn(Optional.of(product));

        doThrow(new RuntimeException("Gateway Error"))
                .when(paymentGateway)
                .charge(anyLong(), anyDouble());

        assertThrows(
                PaymentFailedException.class,
                () -> service.placeOrder(order)
        );

        verify(inventoryRepository).save(any(Product.class));
    }
}
```

---

## Kết luận

Chuỗi Refinement gồm 3 vòng giúp cải thiện dần chất lượng mã nguồn:

- **Vòng 1:** Tăng tính an toàn (Robustness) bằng kiểm tra dữ liệu và ngoại lệ.
- **Vòng 2:** Bổ sung `@Transactional`, `@Slf4j`, Lombok để đảm bảo ACID và dễ bảo trì.
- **Vòng 3:** Chuẩn hóa kết quả trả về và bổ sung JUnit + Mockito để kiểm thử, giúp mã nguồn sẵn sàng triển khai trên môi trường Production.