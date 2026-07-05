# Phân tích nghiệp vụ mở tài khoản trực tuyến eKYC

## 1. Actors

| Actor | Vai trò |
|--------|----------|
| Khách hàng | Đăng ký mở tài khoản trực tuyến |
| Mobile App | Thu thập dữ liệu từ khách hàng |
| eKYC Service | Xử lý OCR và nhận diện khuôn mặt |
| Core Banking System | Tạo tài khoản ngân hàng |
| Notification Service | Gửi thông báo kết quả |

---

# 2. Business Flow

1. Khách hàng tải ứng dụng.
2. Đăng ký thông tin cá nhân.
3. Chụp mặt trước CCCD.
4. Chụp mặt sau CCCD.
5. OCR đọc dữ liệu trên CCCD.
6. Khách hàng thực hiện quét khuôn mặt.
7. Hệ thống kiểm tra Liveness.
8. So sánh khuôn mặt với ảnh CCCD.
9. Kiểm tra dữ liệu hợp lệ.
10. Tạo tài khoản nếu hợp lệ.
11. Gửi thông báo thành công.

---

# 3. Functional Requirements

- Đăng ký tài khoản mới.
- Nhập thông tin cá nhân.
- Chụp ảnh CCCD.
- OCR nhận dạng thông tin CCCD.
- Quét khuôn mặt.
- Kiểm tra Liveness.
- So khớp khuôn mặt.
- Kiểm tra dữ liệu.
- Sinh số tài khoản tự động.
- Gửi thông báo kết quả.

---

# 4. Non-Functional Requirements

## Bảo mật

- Mã hóa dữ liệu.
- Kết nối HTTPS.
- Không lưu ảnh gốc quá thời gian quy định.

## Hiệu năng

- OCR dưới 5 giây.
- Face Matching dưới 3 giây.
- Toàn bộ quy trình dưới 60 giây.

## Độ tin cậy

- Độ chính xác Face Matching ≥ 95%.
- Hệ thống hoạt động 24/7.

## Khả năng mở rộng

- Hỗ trợ hàng nghìn người dùng đồng thời.

---

# 5. Assumptions

- Khách hàng có CCCD còn hiệu lực.
- Điện thoại có camera.
- Có kết nối Internet.
- Thiết bị hỗ trợ chụp ảnh.

---

# 6. Business Rules

- CCCD phải còn hiệu lực.
- Face Matching phải đạt ngưỡng quy định.
- Liveness Check phải thành công.
- Không cho phép mở nhiều tài khoản với cùng CCCD.
- Nếu xác thực thất bại thì không cấp tài khoản.

---

# 7. User Stories

### User Story 1

As a customer

I want to register online

So that I can open a bank account without visiting a branch.

---

### User Story 2

As a customer

I want to upload both sides of my ID card

So that the system can verify my identity.

---

### User Story 3

As a customer

I want to complete face verification

So that my identity is authenticated securely.

---

### User Story 4

As a banking system

I want to validate customer information automatically

So that manual processing is minimized.

---

### User Story 5

As a customer

I want to receive an account number immediately

So that I can start using banking services.

---

# 8. Use Cases

| ID | Use Case |
|----|----------|
| UC01 | Đăng ký tài khoản |
| UC02 | Nhập thông tin cá nhân |
| UC03 | Chụp CCCD |
| UC04 | OCR nhận dạng CCCD |
| UC05 | Quét khuôn mặt |
| UC06 | Liveness Check |
| UC07 | So khớp khuôn mặt |
| UC08 | Kiểm tra thông tin |
| UC09 | Tạo tài khoản |
| UC10 | Gửi thông báo kết quả |

---

# Kết luận

Hệ thống eKYC giúp khách hàng mở tài khoản trực tuyến hoàn toàn tự động, đáp ứng mục tiêu "Zero Manual Operation" của ABC Bank bằng cách sử dụng OCR, Face Matching và Liveness Check để xác thực danh tính trước khi cấp số tài khoản.