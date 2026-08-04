# Đề Thi Tự Luận Số 5 - Giải Đáp Chi Tiết

## **Câu 1 (5 điểm): Các vấn đề về hiệu năng, thiết kế và giải thích hiện tượng N+1 Query**

Trong đoạn mã trên có ít nhất **2 vấn đề nghiêm trọng** về hiệu năng và thiết kế:

1. **Sử dụng `FetchType.EAGER` cho quan hệ `@OneToMany`:**
   - Mặc định, quan hệ `@OneToMany` trong JPA là `LAZY`. Việc cố tình đổi sang `EAGER` sẽ buộc JPA phải **luôn luôn tải** toàn bộ danh sách `OrderItem` mỗi khi một `Order` được truy vấn. Kể cả khi logic ứng dụng hoặc API của bạn chỉ cần lấy thông tin cơ bản của đơn hàng (như ngày tạo, tổng tiền, trạng thái) mà không cần xem chi tiết sản phẩm, database vẫn phải thực hiện query lấy dữ liệu `OrderItem`. Điều này gây lãng phí bộ nhớ của ứng dụng và băng thông mạng.
   
2. **Trả trực tiếp Entity ra ngoài Controller (REST API):**
   - Hàm `getUserOrders` trả trực tiếp `List<Order>` (Entity) cho client. Điều này dễ dẫn đến lỗi **Infinite Recursion (StackOverflowError)** khi parse ra JSON nếu `OrderItem` cũng có tham chiếu ngược `@ManyToOne` về `Order`. Ngoài ra, nó làm lộ thiết kế cơ sở dữ liệu và có thể trả về những thông tin nhạy cảm/dư thừa không cần thiết cho client.

**Giải thích hiện tượng N+1 Query và hậu quả:**
- **Hiện tượng N+1 Query là gì?** Khi gọi method `orderRepo.findByUserId(userId)`, JPA sẽ thực hiện **1** câu SQL truy vấn chính (`SELECT * FROM orders WHERE user_id = ?`). Giả sử câu lệnh này tìm thấy **N** đơn hàng. Do Entity `Order` đang được cấu hình `@OneToMany(fetch = FetchType.EAGER)`, JPA sẽ tự động thực hiện thêm **N** câu SQL truy vấn phụ nữa (mỗi câu `SELECT * FROM order_items WHERE order_id = ?`) để nạp danh sách `OrderItem` cho từng đơn hàng tương ứng.
- **Tổng số query:** 1 (câu chính) + N (câu phụ) = N + 1 câu lệnh.
- **Hậu quả khi lượng đơn hàng lớn:** Nếu một người dùng có 1,000 đơn hàng, JPA sẽ bắn 1,001 câu query vào database cùng một lúc. Việc này làm tắc nghẽn connection pool, tiêu tốn CPU/RAM của hệ quản trị cơ sở dữ liệu, làm tăng độ trễ (latency) của API một cách khủng khiếp, và trong nhiều trường hợp có thể làm "sập" cả database.

---

## **Câu 2 (3 điểm): Đề xuất các giải pháp khắc phục cụ thể**

Để khắc phục hiện tượng trên, ta cần áp dụng kết hợp các giải pháp sau:

**1. Sửa Entity: Chuyển lại FetchType thành LAZY (Khuyên dùng)**
Sửa lại cấu hình trong class `Order` để dữ liệu con chỉ được tải khi thực sự cần:
```java
@OneToMany(mappedBy = "order", fetch = FetchType.LAZY)
private List<OrderItem> items;
```

**2. Xử lý N+1 Query: Sử dụng `JOIN FETCH` hoặc `@EntityGraph`**
Nếu API của bạn **thực sự cần trả về cả thông tin OrderItem**, bạn phải dùng một câu query duy nhất kết hợp JOIN thay vì để JPA tự bắn N câu query. Bạn có thể chọn 1 trong 2 cách cài đặt trong Repository:

*   **Cách A: Dùng `@Query` với `JOIN FETCH`**
    ```java
    public interface OrderRepository extends JpaRepository<Order, Long> {
        @Query("SELECT o FROM Order o LEFT JOIN FETCH o.items WHERE o.userId = :userId")
        List<Order> findByUserIdWithItems(@Param("userId") Long userId);
    }
    ```
*   **Cách B: Dùng `@EntityGraph`**
    ```java
    public interface OrderRepository extends JpaRepository<Order, Long> {
        @EntityGraph(attributePaths = {"items"}) // Tên property danh sách order item trong class Order
        List<Order> findByUserId(Long userId);
    }
    ```

**3. Khắc phục thiết kế API: Sử dụng DTO (Data Transfer Object)**
Không nên trả Entity ra Controller. Hãy tạo ra các lớp DTO như `OrderDto`, `OrderItemDto` và map dữ liệu từ Entity sang DTO ở tầng Service trước khi trả về.
```java
@GetMapping("/users/{userId}/orders")
public List<OrderDto> getUserOrders(@PathVariable Long userId) {
    return orderService.getUserOrders(userId); // Trả về DTO thay vì Entity
}
```

---

## **Câu 3 (2 điểm): Các kỹ thuật tối ưu hóa giảm tải cho Database trong Spring Data JPA**

Nếu sử dụng Spring Data JPA, ngoài việc xử lý triệt để N+1 query, bạn nên kết hợp các kỹ thuật sau để hệ thống chịu tải tốt hơn:

1. **Sử dụng Phân trang (Pagination):**
   - API không bao giờ nên trả về một danh sách (List) vô hạn. Nếu user có 10,000 đơn hàng, việc load hết ra RAM sẽ gây OutOfMemory.
   - **Cách làm:** Sử dụng `Pageable` của Spring Data JPA.
   - *Code ví dụ:* `Page<Order> findByUserId(Long userId, Pageable pageable);`

2. **Sử dụng Projections (Lọc cột ở DB):**
   - Nếu API chỉ cần hiển thị `orderId`, `orderDate`, và `totalAmount` mà không cần các thông tin khác, hãy định nghĩa một Interface Projection hoặc DTO Projection để Spring Data tự gen ra câu lệnh SQL `SELECT id, date, total_amount FROM...` thay vì `SELECT *`. Giảm dung lượng dữ liệu truyền qua mạng.

3. **Sử dụng Caching (Bộ nhớ đệm):**
   - **Tầng Ứng dụng (Spring Cache):** Dùng annotation `@Cacheable` trên các Service methods để lưu lại những truy vấn ít bị thay đổi vào Redis hoặc in-memory (như danh mục sản phẩm).
   - **Tầng Database (Hibernate 2nd-Level Cache):** Cấu hình L2 Cache (kết hợp với Ehcache hoặc Hazelcast) để Hibernate tự động cache các Entity đã được query, tránh phải query xuống DB nhiều lần cho cùng một bản ghi.

4. **Sử dụng `@BatchSize` (Batch Fetching):**
   - Trong trường hợp không thể dùng `JOIN FETCH` (ví dụ do phân trang bị cảnh báo query in-memory), bạn có thể dùng annotation `@BatchSize(size = 50)` đặt trên collection trong Entity. JPA sẽ gộp N câu query rời rạc thành các câu truy vấn gộp sử dụng mệnh đề `IN (id1, id2, ..., id50)`, giúp giảm số lượng query từ N xuống `N / size`.

5. **Lập chỉ mục (Indexing) Database:**
   - Dù tối ưu JPA tốt đến đâu, cột `user_id` trong bảng `orders` bắt buộc phải được đánh Index (`CREATE INDEX idx_user_id ON orders(user_id)`) để câu lệnh query diễn ra tức thì mà không phải quét toàn bộ bảng (Table Scan).
