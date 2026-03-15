# Test Plan – Swag Labs (SauceDemo)

## 1. Mục tiêu

Tài liệu này mô tả kế hoạch kiểm thử cho ứng dụng **Swag Labs** nhằm đảm bảo các chức năng chính của hệ thống hoạt động đúng theo yêu cầu đã phân tích.

Mục tiêu của đợt kiểm thử:

- Xác minh các luồng nghiệp vụ chính hoạt động đúng
- Phát hiện lỗi chức năng và lỗi giao diện quan trọng
- Đảm bảo các yêu cầu mức độ ưu tiên cao được bao phủ bởi test case
- Cung cấp kết quả kiểm thử rõ ràng phục vụ đánh giá chất lượng bản build

---

## 2. Thông tin dự án

| Thuộc tính | Giá trị |
|---|---|
| Project Name | Swag Labs Manual Testing Project |
| Application Under Test | Swag Labs (SauceDemo) |
| URL | <https://www.saucedemo.com/> |
| Test Type | Manual Functional Testing |
| Test Level | System Testing |
| Test Management Tool | Zephyr Scale |
| Bug Tracking Tool | Jira |
| Test Cycle | Sprint-01 SIT (WTSEC-R1) |

---

## 3. Phạm vi kiểm thử

### 3.1 In Scope

Các module nằm trong phạm vi kiểm thử:

| Module | Phạm vi |
|---|---|
| Authentication | Đăng nhập, validate, logout, session |
| Product Browsing | Hiển thị sản phẩm, sort, product detail |
| Cart Management | Add/remove product, cart badge, cart page |
| Checkout | Form validation, order summary, complete order |

### 3.2 Out of Scope

Các hạng mục không nằm trong phạm vi của vòng kiểm thử này:

- API Testing
- Automation Testing
- Performance Testing chuyên sâu
- Security Testing chuyên sâu
- Compatibility testing trên nhiều thiết bị di động
- Accessibility Testing

---

## 4. Test Items

Các tài liệu và thành phần được dùng làm cơ sở kiểm thử:

| Test Item | Mô tả |
|---|---|
| Business Flow | Luồng nghiệp vụ tổng thể của hệ thống |
| Requirements | Danh sách yêu cầu chức năng và phi chức năng |
| Test Cases | Bộ test case theo từng module |
| RTM | Ma trận truy vết giữa requirement và test case |
| Application Build | Web app Swag Labs production demo |

---

## 5. Chiến lược kiểm thử

Kiểm thử được thực hiện theo hướng **risk-based manual testing**, tập trung trước vào các luồng nghiệp vụ quan trọng nhất.

### 5.1 Ưu tiên kiểm thử

| Mức độ ưu tiên | Mô tả |
|---|---|
| High | Các chức năng chính ảnh hưởng trực tiếp tới luồng mua hàng |
| Medium | Các chức năng hỗ trợ, điều hướng, hiển thị |
| Low | UI/UX và các tình huống ít ảnh hưởng nghiệp vụ |

### 5.2 Kỹ thuật kiểm thử áp dụng

| Kỹ thuật | Áp dụng |
|---|---|
| Equivalence Partitioning | Phân nhóm dữ liệu hợp lệ / không hợp lệ |
| Boundary Value Analysis | Trường nhập liệu, case-sensitive |
| Negative Testing | Empty fields, invalid data |
| Error Guessing | SQL injection, checkout cart rỗng |
| Exploratory Testing | Visual bugs, behavior bất thường |
| State-based Testing | Session, logout, back button |
| Happy Path Testing | Luồng checkout end-to-end |

---

## 6. Môi trường kiểm thử

| Thuộc tính | Giá trị |
|---|---|
| OS | Windows 11 |
| Browser | Google Chrome (latest) |
| Network | Internet ổn định |
| Test Data | Tài khoản test có sẵn của SauceDemo |

### Tài khoản sử dụng

| Username | Password | Mục đích |
|---|---|---|
| standard_user | secret_sauce | Luồng chính |
| locked_out_user | secret_sauce | Negative login |
| problem_user | secret_sauce | Hành vi lỗi chức năng |
| performance_glitch_user | secret_sauce | Delay khi load |
| error_user | secret_sauce | Kiểm tra lỗi hệ thống |
| visual_user | secret_sauce | Kiểm tra lỗi UI |

---

## 7. Tiêu chí bắt đầu và kết thúc

### 7.1 Entry Criteria

Kiểm thử được bắt đầu khi:

- Ứng dụng truy cập được qua URL chính thức
- Các tài liệu requirements, business flow và test cases đã hoàn thành
- Test data sẵn sàng
- Môi trường kiểm thử ổn định

### 7.2 Exit Criteria

Kiểm thử kết thúc khi:

- Tất cả test case planned đã được thực thi
- Các lỗi phát hiện đã được ghi nhận đầy đủ
- Không còn lỗi Critical hoặc Blocker chưa được đánh giá
- Báo cáo kết quả kiểm thử đã hoàn thành

---

## 8. Deliverables

Các đầu ra của đợt kiểm thử gồm:

| Deliverable | Mô tả |
|---|---|
| business-flow.md | Mô tả luồng nghiệp vụ |
| requirements.md | Danh sách requirements |
| test-strategy.md | Chiến lược kiểm thử |
| test-plan.md | Kế hoạch kiểm thử |
| auth.xlsx | Test cases module Authentication |
| product-browsing.xlsx | Test cases module Product Browsing |
| cart-management.xlsx | Test cases module Cart Management |
| checkout.xlsx | Test cases module Checkout |
| rtm.xlsx | Requirements Traceability Matrix |
| zephyr-summary-report.pdf | Báo cáo tổng hợp test execution |
| zephyr-detailed-report.pdf | Báo cáo chi tiết test execution |
| bug-reports.md / pdf | Báo cáo lỗi |
| evidence/ | Ảnh chụp màn hình minh chứng |

---

## 9. Test Estimation

Tổng số test case planned: **54**

| Module | Số lượng TC |
|---|---|
| Authentication | 15 |
| Product Browsing | 15 |
| Cart Management | 12 |
| Checkout | 12 |
| **Tổng** | **54** |

Ước lượng effort:

| Hoạt động | Ước lượng |
|---|---|
| Requirement Analysis | 1 ngày |
| Test Design | 2 ngày |
| Test Execution | 2 ngày |
| Bug Reporting | 0.5 ngày |
| Reporting & Review | 0.5 ngày |

---

## 10. Lịch thực thi đề xuất

| Giai đoạn | Hoạt động |
|---|---|
| Day 1 | Phân tích yêu cầu, hoàn thiện business flow |
| Day 2 | Thiết kế test case |
| Day 3 | Review test case, hoàn thiện RTM |
| Day 4 | Thực thi test Authentication + Product Browsing |
| Day 5 | Thực thi test Cart + Checkout |
| Day 6 | Tổng hợp bug, evidence, báo cáo kết quả |

---

## 11. Thứ tự thực thi

Thứ tự thực thi ưu tiên:

1. Smoke Test
2. Authentication
3. Product Browsing
4. Cart Management
5. Checkout
6. Regression sau khi fix bug

### Smoke Test đề xuất

| TC ID | Mục tiêu |
|---|---|
| T16 | Login thành công |
| T46 | Add sản phẩm vào cart |
| T58 | Checkout end-to-end |

---

## 12. Rủi ro và phương án giảm thiểu

| Rủi ro | Ảnh hưởng | Giảm thiểu |
|---|---|---|
| Ứng dụng demo thay đổi behavior | Kết quả test không ổn định | Ghi rõ ngày test, dùng evidence |
| Dữ liệu test bị ảnh hưởng bởi session trước | Sai kết quả thực thi | Logout / reset session trước mỗi test |
| Lỗi có chủ đích của demo app gây nhầm lẫn | Đánh giá sai defect | Đối chiếu behavior giữa standard_user và user đặc biệt |
| Không có tài liệu chính thức từ hệ thống | Requirement có thể mang tính suy luận | Dựa trên exploratory analysis và RTM để quản lý coverage |

---

## 13. Tiêu chí đánh giá kết quả

| Tiêu chí | Mục tiêu |
|---|---|
| Tỷ lệ pass | Càng cao càng tốt |
| Critical / Blocker open defects | 0 |
| High severity defects | Được ghi nhận và theo dõi rõ |
| Requirement coverage | 100% requirement trong scope có liên kết test case |

---

## 14. Kết quả thực tế – Sprint-01 SIT (WTSEC-R1)

| Kết quả | Số lượng | Tỷ lệ |
|---|---|---|
| PASS | 51 | 94.4% |
| FAIL | 3 | 5.6% |
| **Tổng** | **54** | **100%** |

### Test case fail

| TC ID | Mô tả | Bug ID |
|---|---|---|
| T44 | visual_user – UI bugs | WTSEC-1, WTSEC-2 |
| T57 | Checkout khi giỏ hàng rỗng | WTSEC-3 |
| T66 | Cancel Step 1 không quay về Cart | WTSEC-4 |

---

## 15. Defect Summary

| Bug ID | Module | Severity | Mô tả ngắn |
|---|---|---|---|
| WTSEC-1 | Product Browsing | Medium | Hình ảnh sản phẩm hiển thị sai |
| WTSEC-2 | Product Browsing | Low | Layout trang Inventory bị lệch |
| WTSEC-3 | Cart Management | Medium | Có thể checkout khi giỏ hàng rỗng |
| WTSEC-4 | Checkout | High | Nút Cancel ở Step 1 hoạt động sai |

---
