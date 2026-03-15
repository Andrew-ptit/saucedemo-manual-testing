# Swag Labs – Dự án Kiểm thử Thủ công (Manual Testing)

Đây là dự án QA cá nhân nhằm thực hành **quy trình kiểm thử phần mềm hoàn chỉnh** cho ứng dụng web **Swag Labs (SauceDemo)**.

Dự án mô phỏng một vòng kiểm thử thực tế bao gồm:

* Phân tích yêu cầu (Requirement Analysis)
* Xây dựng chiến lược kiểm thử (Test Strategy)
* Thiết kế Test Case
* Lập Requirements Traceability Matrix (RTM)
* Thực thi kiểm thử
* Báo cáo lỗi (Bug Report)

Mục tiêu của dự án là thể hiện **kỹ năng kiểm thử phần mềm thủ công (Manual Testing)** theo quy trình tiêu chuẩn trong các dự án phần mềm thực tế.

---

# Ứng dụng được kiểm thử

| Thuộc tính    | Giá trị                           |
| ------------- | --------------------------------- |
| Ứng dụng      | Swag Labs (SauceDemo)             |
| Website       | <https://www.saucedemo.com>         |
| Loại hệ thống | Web Application (E-commerce demo) |
| Mục đích      | Luyện tập kiểm thử phần mềm       |

Swag Labs mô phỏng quy trình mua hàng trực tuyến gồm:

* Đăng nhập
* Duyệt sản phẩm
* Quản lý giỏ hàng
* Thanh toán

Ứng dụng này thường được sử dụng để luyện tập **Manual Testing và Automation Testing**.

---

# Cấu trúc thư mục dự án

```
QA - Saucedemo
│
├── bug-report
│   ├── bug-reports.md
│   └── bug-reports.pdf
│
├── project-overview
│   ├── business-flow.md
│   ├── requirements.md
│   └── test-strategy.md
│
├── test-design
│   ├── web
│   │   ├── auth.xlsx
│   │   ├── product-browsing.xlsx
│   │   ├── cart-management.xlsx
│   │   └── checkout.xlsx
│   │
│   ├── requirements.md
│   └── rtm.xlsx
│
├── test-execution
│   ├── evidence
│   │   ├── Cart Management
│   │   ├── Checkout
│   │   └── Product Browsing
│   │
│   ├── zephyr-detailed-report.pdf
│   └── zephyr-summary-report.pdf
│
└── README.md
```

---

# Phạm vi kiểm thử (Scope)

Các module chính được kiểm thử trong dự án:

| Module           | Mô tả                            |
| ---------------- | -------------------------------- |
| Authentication   | Đăng nhập và xác thực người dùng |
| Product Browsing | Hiển thị danh sách sản phẩm      |
| Cart Management  | Quản lý giỏ hàng                 |
| Checkout         | Quy trình thanh toán             |

Các chức năng ngoài phạm vi kiểm thử:

* Performance testing
* Security testing
* API testing
* Automation testing

---

# Phân tích yêu cầu

Do ứng dụng không cung cấp tài liệu đặc tả chính thức, các yêu cầu được **rút ra từ quá trình khám phá hệ thống (Exploratory Analysis)**.

Tổng số yêu cầu được xác định:

| Loại                        | Số lượng |
| --------------------------- | -------- |
| Functional Requirements     | 54       |
| Non-functional Requirements | 5        |
| **Tổng**                    | **59**   |

Các yêu cầu được lưu trong:

```
project-overview/requirements.md
```

---

# Thiết kế Test Case

Tổng cộng **54 Test Case** được thiết kế cho 4 module.

| Module           | Số lượng Test Case |
| ---------------- | ------------------ |
| Authentication   | 15                 |
| Product Browsing | 15                 |
| Cart Management  | 12                 |
| Checkout         | 12                 |
| **Tổng**         | **54**             |

Các Test Case được lưu tại:

```
test-design/web/
```

Mỗi module có một file riêng:

| File                  | Module           |
| --------------------- | ---------------- |
| auth.xlsx             | Authentication   |
| product-browsing.xlsx | Product Browsing |
| cart-management.xlsx  | Cart Management  |
| checkout.xlsx         | Checkout         |

---

# Kỹ thuật kiểm thử áp dụng

Các kỹ thuật kiểm thử được áp dụng trong dự án:

| Kỹ thuật                 | Mục đích                                |
| ------------------------ | --------------------------------------- |
| Equivalence Partitioning | Phân nhóm dữ liệu hợp lệ / không hợp lệ |
| Boundary Value Analysis  | Kiểm thử giá trị biên                   |
| Negative Testing         | Kiểm thử dữ liệu sai                    |
| Error Guessing           | Dự đoán lỗi                             |
| Exploratory Testing      | Kiểm thử khám phá                       |
| Happy Path Testing       | Kiểm thử luồng chính                    |

Các kỹ thuật này giúp tăng **độ bao phủ kiểm thử (Test Coverage)**.

---

# Requirements Traceability Matrix (RTM)

File **RTM (rtm.xlsx)** giúp liên kết giữa:

| Thành phần   | Mô tả                |
| ------------ | -------------------- |
| Requirements | Các yêu cầu hệ thống |
| Test Cases   | Test Case kiểm thử   |
| Coverage     | Mức độ bao phủ test  |

RTM giúp đảm bảo:

* Tất cả yêu cầu đều được kiểm thử
* Không có requirement bị bỏ sót

File nằm tại:

```
test-design/rtm.xlsx
```

---

# Thực thi kiểm thử

Test được thực hiện thủ công trên môi trường sau:

| Thuộc tính      | Giá trị                   |
| --------------- | ------------------------- |
| Trình duyệt     | Google Chrome             |
| Hệ điều hành    | Windows 10                |
| Phương pháp     | Manual Functional Testing |
| Test Management | Zephyr Scale              |

---

# Kết quả kiểm thử

Kết quả thực thi test case:

| Kết quả  | Số lượng | Tỷ lệ    |
| -------- | -------- | -------- |
| Pass     | 51       | 94.4%    |
| Fail     | 3        | 5.6%     |
| **Tổng** | **54**   | **100%** |

Báo cáo chi tiết nằm tại:

```
test-execution/
 ├── zephyr-detailed-report.pdf
 └── zephyr-summary-report.pdf
```

Evidence kiểm thử:

```
test-execution/evidence/
```

---

# Báo cáo lỗi (Bug Report)

Trong quá trình kiểm thử, **4 lỗi đã được phát hiện**.

| Bug ID  | Module           | Mô tả                             | Severity |
| ------- | ---------------- | --------------------------------- | -------- |
| WTSEC-1 | Product Browsing | Hình ảnh sản phẩm hiển thị sai    |          |
| WTSEC-2 | Product Browsing | Layout trang Inventory bị lỗi     |          |
| WTSEC-3 | Cart Management  | Có thể checkout khi giỏ hàng rỗng |          |
| WTSEC-4 | Checkout         | Nút Cancel không quay về Cart     |          |

Bug reports được lưu tại:

```
bug-report/
```

---

# Tài khoản kiểm thử

| Username                | Password     | Mục đích               |
| ----------------------- | ------------ | ---------------------- |
| standard_user           | secret_sauce | Test luồng bình thường |
| locked_out_user         | secret_sauce | Test tài khoản bị khóa |
| problem_user            | secret_sauce | Test lỗi chức năng     |
| performance_glitch_user | secret_sauce | Test hiệu năng         |
| error_user              | secret_sauce | Test lỗi hệ thống      |
| visual_user             | secret_sauce | Test lỗi UI            |

---

# Kết quả đạt được

Dự án thể hiện khả năng:

| Kỹ năng              | Mô tả                          |
| -------------------- | ------------------------------ |
| Requirement Analysis | Phân tích yêu cầu hệ thống     |
| Test Case Design     | Thiết kế test case có cấu trúc |
| Traceability         | Xây dựng RTM                   |
| Test Execution       | Thực thi kiểm thử              |
| Bug Reporting        | Báo cáo lỗi chi tiết           |
| Test Documentation   | Tổ chức tài liệu kiểm thử      |

---

# Hướng phát triển thêm

Trong tương lai dự án có thể mở rộng:

* Thêm **Automation Testing (Selenium / Playwright)**
* Thêm **API Testing**
* Tích hợp **CI/CD pipeline**
* Thêm **Test Data Management**
