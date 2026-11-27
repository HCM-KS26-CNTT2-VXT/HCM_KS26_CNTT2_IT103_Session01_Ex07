# BÀI THỰC HÀNH: THIẾT KẾ TÍNH NĂNG ĐẶT LẠI ĐƠN CŨ

## 1. Bước 1: Tính tiền đơn hàng

### 1.1. Thông tin đơn hàng

Khách hàng muốn đặt lại đơn cũ vào lúc **14:00**. Khi đặt lại, hệ thống kiểm tra và phát hiện Trà đá đã hết hàng, Cơm gà tăng giá.

| Món ăn | Số lượng | Giá cũ | Giá hiện tại |
|---|---:|---:|---:|
| Cơm gà | 2 phần | 45.000đ/phần | 48.000đ/phần |
| Nước cam | 1 ly | 20.000đ/ly | 20.000đ/ly |
| Trà đá | 1 ly | 5.000đ/ly | Hết hàng |

### 1.2. Tính tiền món

- Cơm gà: 2 × 48.000đ = **96.000đ**
- Nước cam: 1 × 20.000đ = **20.000đ**
- Trà đá: đã hết hàng nên hệ thống tự động loại khỏi giỏ.

**Tiền món thực tế:**

96.000đ + 20.000đ = **116.000đ**

### 1.3. Tính phí giao hàng và tổng thanh toán

Vì tiền món là 116.000đ, cao hơn mức 100.000đ nên khách được giảm 15.000đ phí giao hàng.

| Khoản tiền | Số tiền |
|---|---:|
| Tiền món | 116.000đ |
| Phí giao hàng | 22.000đ |
| Giảm phí giao hàng | -15.000đ |
| **Tổng thanh toán** | **123.000đ** |

**Cách tính:**

116.000đ + 22.000đ - 15.000đ = **123.000đ**

**Kết luận:** Khách hàng cần thanh toán tổng cộng **123.000đ**.

---

## 2. Bước 2: User Flow

### 2.1. Sơ đồ luồng

```mermaid
flowchart TD
    A["1. Lịch sử đơn hàng<br/>Chọn Đặt lại đơn"] --> B{"2. Món còn hàng?"}
    B -->|Hết hàng| C["3. Loại món khỏi giỏ<br/>và hiện thông báo"]
    B -->|Còn hàng| D["4. Giữ món trong giỏ<br/>Cập nhật giá nếu có"]
    C --> E["5. Xem lại giỏ"]
    D --> E
    E --> F["6. Khách xác nhận<br/>Đặt đơn"]
```

### 2.2. Giải thích User Flow

1. Khách hàng vào **Lịch sử đơn hàng** và chọn nút **Đặt lại đơn**.
2. Hệ thống kiểm tra tình trạng các món ăn.
3. Nếu món hết hàng, hệ thống tự động xóa món khỏi giỏ và hiển thị thông báo.
4. Nếu món còn hàng, hệ thống giữ lại trong giỏ và cập nhật giá mới nếu có thay đổi.
5. Cả hai trường hợp đều chuyển đến màn hình **Xem lại giỏ**.
6. Khách kiểm tra thông tin, tổng tiền và xác nhận đặt đơn.

---

## 3. Bước 3: Wireframe màn hình Xem lại giỏ

### 3.1. Nguyên tắc thiết kế

- **Nguyên tắc #1 – Hiển thị trạng thái hệ thống:** Thông báo món hết hàng và hiển thị rõ giá món đã thay đổi.
- **Nguyên tắc #10 – Trợ giúp và tài liệu:** Có mục trợ giúp để khách biết vì sao món bị gỡ hoặc giá thay đổi.

### 3.2. Wireframe minh họa

Wireframe sử dụng ba màu đen – trắng – xám, tập trung vào thông tin cần thiết để khách kiểm tra trước khi đặt hàng.

```text
┌──────────────────────────────────────┐
│  ←          XEM LẠI GIỎ HÀNG     🛒  │
├──────────────────────────────────────┤
│                                      │
│  [i] THÔNG BÁO                        │
│  Trà đá đã hết hàng và được gỡ khỏi  │
│  giỏ.                                │
│                                      │
├──────────────────────────────────────┤
│  DANH SÁCH MÓN ĂN                    │
│                                      │
│  [Ảnh]  CƠM GÀ                       │
│         Số lượng: 2 phần             │
│         Giá cũ: 45.000đ/phần         │
│         Giá mới: 48.000đ/phần        │
│         Thành tiền: 96.000đ          │
│                                      │
│  ──────────────────────────────────  │
│                                      │
│  [Ảnh]  NƯỚC CAM                     │
│         Số lượng: 1 ly               │
│         Giá: 20.000đ                 │
│                                      │
│  ──────────────────────────────────  │
│                                      │
│  [Ảnh]  TRÀ ĐÁ                       │
│         ĐÃ HẾT HÀNG                  │
│         Đã được tự động gỡ khỏi giỏ  │
│                                      │
├──────────────────────────────────────┤
│  CHI TIẾT THANH TOÁN                 │
│                                      │
│  Tiền món                 116.000đ   │
│  Phí giao hàng             22.000đ   │
│  Giảm phí giao hàng       -15.000đ   │
│  ──────────────────────────────────  │
│  TỔNG THANH TOÁN          123.000đ   │
│                                      │
├──────────────────────────────────────┤
│  (?) BẠN CẦN TRỢ GIÚP?               │
│  Giá món có thể thay đổi theo thời  │
│  điểm đặt hàng. Món hết hàng sẽ     │
│  được gỡ khỏi giỏ.                  │
│                                      │
│  Xem hướng dẫn đặt lại đơn hàng     │
│                                      │
├──────────────────────────────────────┤
│                                      │
│       [ ĐẶT ĐƠN · 123.000đ ]         │
│                                      │
└──────────────────────────────────────┘
```

### 3.3. Giải thích các thành phần

| Thành phần | Chức năng |
|---|---|
| Thông báo đầu trang | Báo cho khách biết Trà đá đã hết hàng và được gỡ khỏi giỏ. |
| Giá Cơm gà | Hiển thị cả giá cũ 45.000đ và giá mới 48.000đ/phần. |
| Danh sách món | Giúp khách kiểm tra lại những món còn trong giỏ. |
| Chi tiết thanh toán | Hiển thị tiền món, phí giao hàng, giảm phí và tổng tiền. |
| Mục trợ giúp | Giải thích lý do giá thay đổi và món bị gỡ khỏi giỏ. |
| Nút Đặt đơn | Hiển thị tổng tiền 123.000đ để khách biết số tiền cần trả trước khi xác nhận. |

**Lưu ý:** Nút Đặt đơn được đặt ở cuối màn hình, có kích thước đủ lớn để khách dễ nhìn và thao tác (tối thiểu 48 × 48 dp).

---

## 4. Tổng kết

Tính năng **Đặt lại đơn cũ** giúp khách hàng tiết kiệm thời gian khi muốn mua lại những món đã đặt trước đó.

Trong thiết kế này, hệ thống cần kiểm tra tình trạng món ăn trước khi đưa vào giỏ. Nếu món hết hàng thì tự động loại bỏ và thông báo cho khách. Nếu món thay đổi giá thì phải hiển thị cả giá cũ và giá mới để khách dễ so sánh.

Đặc biệt, hệ thống cần tính toán chính xác và hiển thị rõ tổng tiền trước khi khách xác nhận đặt hàng.

**Tổng thanh toán cuối cùng: 123.000đ.**
