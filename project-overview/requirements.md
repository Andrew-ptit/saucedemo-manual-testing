# Requirements – Swag Labs (SauceDemo)

## 1. Giới thiệu

Tài liệu này mô tả các yêu cầu chức năng (Functional Requirements) và phi chức năng (Non-Functional Requirements) của ứng dụng **Swag Labs** (<https://www.saucedemo.com/>), được rút ra từ quá trình phân tích và khám phá ứng dụng thực tế.

**Quy ước đặt ID:**

| Prefix | Module |
|---|---|
| `REQ-AUTH-xx` | Authentication |
| `REQ-INV-xx` | Inventory / Product Browsing |
| `REQ-CART-xx` | Cart Management |
| `REQ-CHK-xx` | Checkout |
| `REQ-NFR-xx` | Non-Functional Requirements |

**Mức độ ưu tiên:** `Must Have` · `Should Have` · `Nice to Have`

---

## 2. Functional Requirements

### 2.1 Authentication (REQ-AUTH)

| REQ ID | Mô tả yêu cầu | Priority | Test Cases |
|---|---|---|---|
| REQ-AUTH-01 | Hệ thống phải cho phép người dùng đăng nhập bằng username và password hợp lệ | Must Have | T16, T17 |
| REQ-AUTH-02 | Hệ thống phải từ chối đăng nhập tài khoản bị khóa (`locked_out_user`) và hiển thị thông báo lỗi rõ ràng | Must Have | T18 |
| REQ-AUTH-03 | Hệ thống phải hiển thị error message khi người dùng nhập sai username hoặc password | Must Have | T19, T20 |
| REQ-AUTH-04 | Hệ thống phải validate trường Username — không được để trống | Must Have | T21, T23 |
| REQ-AUTH-05 | Hệ thống phải validate trường Password — không được để trống | Must Have | T22, T23 |
| REQ-AUTH-06 | Khi để trống cả hai trường, hệ thống phải validate Username trước | Must Have | T23 |
| REQ-AUTH-07 | Hệ thống phải cho phép người dùng đăng xuất qua menu hamburger | Must Have | T24 |
| REQ-AUTH-08 | Sau khi đăng xuất, hệ thống phải hủy session — nút Back trình duyệt không được quay lại trang nội bộ | Must Have | T25 |
| REQ-AUTH-09 | Hệ thống phải chặn truy cập trực tiếp URL nội bộ khi chưa đăng nhập và redirect về trang Login | Must Have | T26 |
| REQ-AUTH-10 | Username phải phân biệt chữ hoa/thường — `STANDARD_USER` khác `standard_user` | Must Have | T28 |
| REQ-AUTH-11 | Hệ thống phải xử lý an toàn với username chứa ký tự đặc biệt — không được đăng nhập thành công | Must Have | T27 |
| REQ-AUTH-12 | Hệ thống phải bảo vệ form đăng nhập khỏi SQL Injection — không lộ lỗi database | Must Have | T29 |
| REQ-AUTH-13 | Người dùng có thể đóng error message bằng cách click icon X, form trở về trạng thái bình thường | Should Have | T30 |
| REQ-AUTH-14 | Sau khi đăng nhập thành công, hệ thống phải redirect về `/inventory.html` | Must Have | T16 |

**Error messages chuẩn:**

| Trường hợp | Message |
|---|---|
| Tài khoản bị khóa | `Epic sadface: Sorry, this user has been locked out.` |
| Sai thông tin | `Epic sadface: Username and password do not match any user in this service` |
| Trống username | `Epic sadface: Username is required` |
| Trống password | `Epic sadface: Password is required` |
| Truy cập URL trực tiếp | `Epic sadface: You can only access /inventory.html when you are logged in.` |

---

### 2.2 Product Browsing / Inventory (REQ-INV)

| REQ ID | Mô tả yêu cầu | Priority | Test Cases |
|---|---|---|---|
| REQ-INV-01 | Trang Inventory phải hiển thị đúng 6 sản phẩm sau khi đăng nhập thành công | Must Have | T31 |
| REQ-INV-02 | Mỗi product card phải hiển thị đủ 5 thành phần: hình ảnh, tên, mô tả, giá, nút "Add to cart" | Must Have | T32 |
| REQ-INV-03 | Giá sản phẩm phải hiển thị đúng format `$XX.XX` với ký hiệu `$` | Must Have | T33 |
| REQ-INV-04 | Tất cả hình ảnh sản phẩm phải load thành công, không có broken image | Must Have | T34 |
| REQ-INV-05 | Trạng thái sort mặc định khi vào trang phải là "Name (A to Z)" | Must Have | T35 |
| REQ-INV-06 | Dropdown sort phải có đủ 4 options: Name (A to Z), Name (Z to A), Price (low to high), Price (high to low) | Must Have | T36 |
| REQ-INV-07 | Chức năng sort "Name (Z to A)" phải sắp xếp đúng thứ tự chữ cái đảo ngược | Must Have | T37 |
| REQ-INV-08 | Chức năng sort "Price (low to high)" phải sắp xếp đúng giá tăng dần | Must Have | T38 |
| REQ-INV-09 | Chức năng sort "Price (high to low)" phải sắp xếp đúng giá giảm dần | Must Have | T39 |
| REQ-INV-10 | Sau khi sort, giá tiền phải luôn hiển thị đúng với sản phẩm tương ứng — không bị gán nhầm | Must Have | T40 |
| REQ-INV-11 | Click vào tên sản phẩm phải dẫn đến trang Product Detail của sản phẩm đó | Must Have | T41 |
| REQ-INV-12 | Click vào hình ảnh sản phẩm phải dẫn đến trang Product Detail của sản phẩm đó | Should Have | T42 |
| REQ-INV-13 | Trang Product Detail phải hiển thị đủ: tên, mô tả, giá, hình ảnh, nút "Add to cart", nút "Back to products" | Must Have | T41, T42 |
| REQ-INV-14 | Nút "Back to products" phải giữ nguyên sort option đã chọn khi quay lại Inventory | Should Have | T43 |

**Danh sách sản phẩm và giá chuẩn:**

| Sản phẩm | Giá |
|---|---|
| Sauce Labs Onesie | $7.99 |
| Sauce Labs Bike Light | $9.99 |
| Sauce Labs Bolt T-Shirt | $15.99 |
| Test.allTheThings() T-Shirt (Red) | $15.99 |
| Sauce Labs Backpack | $29.99 |
| Sauce Labs Fleece Jacket | $49.99 |

---

### 2.3 Cart Management (REQ-CART)

| REQ ID | Mô tả yêu cầu | Priority | Test Cases |
|---|---|---|---|
| REQ-CART-01 | Người dùng phải có thể thêm sản phẩm vào giỏ hàng bằng nút "Add to cart" | Must Have | T46, T47, T48 |
| REQ-CART-02 | Sau khi click "Add to cart", nút phải đổi thành "Remove" | Must Have | T46 |
| REQ-CART-03 | Cart badge trên header phải cập nhật số lượng đúng khi thêm sản phẩm | Must Have | T46, T47, T48 |
| REQ-CART-04 | Người dùng phải có thể thêm nhiều sản phẩm khác nhau, badge cộng dồn đúng | Must Have | T47, T48 |
| REQ-CART-05 | Trang Cart phải hiển thị đúng thông tin từng sản phẩm (Product name, Description, Price, Quantity) | Must Have | T49, T54 |
| REQ-CART-06 | Người dùng phải có thể xóa sản phẩm khỏi giỏ hàng từ trang Inventory (nút "Remove") | Must Have | T50 |
| REQ-CART-07 | Người dùng phải có thể xóa sản phẩm khỏi giỏ hàng từ trang Cart | Must Have | T51 |
| REQ-CART-08 | Cart badge phải giảm đúng khi xóa sản phẩm | Must Have | T50, T51 |
| REQ-CART-09 | Cart badge phải **biến mất hoàn toàn** (không hiển thị số 0) khi giỏ hàng rỗng | Must Have | T52 |
| REQ-CART-10 | Click vào cart icon phải chuyển đến trang `/cart.html` | Must Have | T53 |
| REQ-CART-11 | Nút "Continue Shopping" phải quay về `/inventory.html` và giữ nguyên giỏ hàng | Must Have | T55 |
| REQ-CART-12 | Nút "Checkout" phải chuyển đến trang Checkout Step 1 | Must Have | T56 |
| REQ-CART-13 | Giỏ hàng phải được duy trì (không bị reset) khi điều hướng giữa các trang trong cùng session | Must Have | T55 |

> ⚠️ **Bug đã phát hiện:** REQ không có — nhưng thực tế T57 xác nhận hệ thống **không chặn** việc truy cập Checkout khi giỏ hàng rỗng (WTSEC-3 — FAIL).

---

### 2.4 Checkout (REQ-CHK)

| REQ ID | Mô tả yêu cầu | Priority | Test Cases |
|---|---|---|---|
| REQ-CHK-01 | Hệ thống phải cho phép người dùng hoàn tất quy trình checkout end-to-end | Must Have | T58 |
| REQ-CHK-02 | Trường "First Name" trong form Step 1 là bắt buộc | Must Have | T59, T62 |
| REQ-CHK-03 | Trường "Last Name" trong form Step 1 là bắt buộc | Must Have | T60, T62 |
| REQ-CHK-04 | Trường "Zip/Postal Code" trong form Step 1 là bắt buộc | Must Have | T61, T62 |
| REQ-CHK-05 | Khi bỏ trống nhiều trường, hệ thống phải validate theo thứ tự từ trên xuống (First Name trước) | Must Have | T62 |
| REQ-CHK-06 | Trang Order Overview (Step 2) phải hiển thị đúng tên, giá, quantity từng sản phẩm | Must Have | T63 |
| REQ-CHK-07 | Hệ thống phải tính đúng Tax = 8% trên Item total | Must Have | T64, T65 |
| REQ-CHK-08 | Hệ thống phải tính đúng Total = Item total + Tax | Must Have | T64, T65 |
| REQ-CHK-09 | Nút "Cancel" tại Step 1 phải quay về trang Cart, giỏ hàng giữ nguyên | Must Have | T66 FAIL |
| REQ-CHK-10 | Nút "Cancel" tại Step 2 phải quay về trang Inventory, cart badge giữ nguyên | Should Have | T67 |
| REQ-CHK-11 | Sau khi hoàn tất đơn hàng, trang Complete phải hiển thị thông báo xác nhận | Must Have | T58 |
| REQ-CHK-12 | Nút "Back Home" trên trang Complete phải về `/inventory.html` và reset cart | Must Have | T68 |
| REQ-CHK-13 | Form Checkout Step 1 không được lưu lại thông tin từ lần checkout trước | Should Have | T69 |

**Error messages Checkout:**

| Trường bỏ trống | Error |
|---|---|
| First Name | `Error: First Name is required` |
| Last Name | `Error: Last Name is required` |
| Zip Code | `Error: Postal Code is required` |

**Công thức tính tiền:**

- Tax rate = **8%**
- Total = Item total + Tax
- Ví dụ: $7.99 → Tax $0.64 → **Total $8.63**
- Ví dụ: $25.98 → Tax $2.08 → **Total $28.06**

---

## 3. Non-Functional Requirements (REQ-NFR)

| REQ ID | Mô tả yêu cầu | Priority | Test Cases |
|---|---|---|---|
| REQ-NFR-01 | Ứng dụng phải hoạt động đúng trên Chrome, Firefox và Edge phiên bản mới nhất | Must Have | — |
| REQ-NFR-02 | Ứng dụng phải phản hồi ổn định, không crash ngay cả khi có delay (performance_glitch_user) | Must Have | T17, T45 |
| REQ-NFR-03 | Giao diện phải hiển thị đúng, không có broken image, layout lệch ở standard_user | Must Have | T34 |
| REQ-NFR-04 | Hệ thống phải không lộ thông tin nhạy cảm (database error) khi bị tấn công SQL Injection | Must Have | T29 |
| REQ-NFR-05 | Session phải được quản lý an toàn — hủy hoàn toàn sau logout, không thể khôi phục bằng Back button | Must Have | T25, T26 |

---

## 4. Tổng hợp Requirements

| Module | Số REQ | Must Have | Should Have | Nice to Have |
|---|---|---|---|---|
| Authentication | 14 | 13 | 1 | 0 |
| Product Browsing | 14 | 12 | 2 | 0 |
| Cart Management | 13 | 13 | 0 | 0 |
| Checkout | 13 | 11 | 2 | 0 |
| Non-Functional | 5 | 5 | 0 | 0 |
| **Tổng** | **59** | **54** | **5** | **0** |

---

## 5. Kết quả kiểm thử — Sprint-01 SIT (WTSEC-R1)

**Tổng kết:** 51 PASS · 3 FAIL / 54 Test Cases

| Issue | TC | REQ liên quan | Mô tả lỗi | Severity |
|---|---|---|---|---|
| WTSEC-1 | T44 | REQ-NFR-03 | visual_user: hình ảnh sản phẩm hiển thị sai | Medium |
| WTSEC-2 | T44 | REQ-NFR-03 | visual_user: layout trang Inventory bị lệch | Low |
| WTSEC-3 | T57 | REQ-CART | Checkout được thực hiện khi giỏ hàng rỗng | Medium |
| WTSEC-4 | T66 | REQ-CHK-09 | Nút "Cancel" Step 1 không quay về /cart.html | High |
