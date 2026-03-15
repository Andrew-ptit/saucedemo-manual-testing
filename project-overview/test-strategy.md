# Test Strategy – Swag Labs (SauceDemo)

## 1. Giới thiệu

Tài liệu này mô tả chiến lược kiểm thử cho ứng dụng **Swag Labs** tại <https://www.saucedemo.com/>. Bộ test hiện tại gồm **54 test cases** (WTSEC-T16 → T69) phân bổ trên 4 modules, tất cả đều ở trạng thái **Approved**.

---

## 2. Phân bổ Test Cases

| Module | Folder | TC | ID | Priority phân bổ |
|---|---|---|---|---|
| Authentication | `/01-Authentication` | 15 | T16–T30 | 9 High · 4 Medium · 1 Low |
| Product Browsing | `/02-Product-Browsing` | 15 | T31–T45 | 5 High · 9 Medium · 1 Low |
| Cart Management | `/03-Cart-Management` | 12 | T46–T57 | 7 High · 3 Medium · 2 sub-step rows |
| Checkout | `/04-Checkout` | 12 | T58–T69 | 5 High · 7 Medium |
| **Tổng** | | **54** | **T16–T69** | |

---

## 3. Phương pháp kiểm thử

### 3.1 Kỹ thuật áp dụng

| Kỹ thuật | Áp dụng | TC ví dụ |
|---|---|---|
| **Equivalence Partitioning** | Auth — phân nhóm valid/invalid credentials | T16–T23 |
| **Boundary Value Analysis** | Auth — ký tự đặc biệt, case-sensitive | T27, T28 |
| **Negative Testing** | Auth — empty fields; Checkout — bỏ trống form | T21–T23, T59–T62 |
| **Error Guessing** | Auth — SQL Injection; Cart — checkout rỗng | T29, T57 |
| **Exploratory Testing** | Visual user — UI bugs; Performance — delay | T44, T45 |
| **Happy Path Testing** | Checkout end-to-end hoàn chỉnh | T58 |
| **State-based Testing** | Session sau logout, Back button, URL trực tiếp | T25, T26 |

### 3.2 Công cụ

| Loại | Công cụ |
|---|---|
| Test Management | Zephyr Scale (Jira) |
| Bug Tracking | Jira |
| Execution | Trình duyệt + DevTools |
| Screenshot/Recording | ShareX / Loom |
| Automation (khuyến nghị) | Selenium / Cypress / Playwright |

---

## 4. Chi tiết test theo module

### 4.1 Authentication (T16–T30)

**Smoke test bắt buộc chạy trước:** T16 (standard_user login thành công)

| ID | Test Case | Priority | Kỹ thuật |
|---|---|---|---|
| T16 | Đăng nhập thành công — standard_user | High | Happy Path |
| T17 | Đăng nhập — performance_glitch_user (có delay) | High | Performance |
| T18 | Đăng nhập — locked_out_user (bị khóa) | High | Negative |
| T19 | Sai password, đúng username | High | Negative |
| T20 | Sai username, đúng password | High | Negative |
| T21 | Username trống | High | Boundary / Negative |
| T22 | Password trống | High | Boundary / Negative |
| T23 | Cả hai trường trống | High | Negative |
| T24 | Đăng xuất từ hamburger menu | High | Functional |
| T25 | Session hủy sau logout — Back button không vào lại được | High | State-based |
| T26 | Truy cập trực tiếp /inventory.html khi chưa login | High | Security |
| T27 | Username chứa ký tự đặc biệt | Medium | Boundary |
| T28 | Username phân biệt chữ hoa/thường | Medium | Boundary |
| T29 | SQL Injection qua form Login | High | Security |
| T30 | UI/UX: Xóa error message bằng icon X | Low | UI |

**Lưu ý T22:** Expected result đúng là `"Password is required"` (đã sửa typo `"Pasword"`).

---

### 4.2 Product Browsing (T31–T45)

**Điều kiện chung:** Đã đăng nhập bằng `standard_user / secret_sauce`, đang ở `/inventory.html`

| ID | Test Case | Priority | Kiểm tra |
|---|---|---|---|
| T31 | Hiển thị đủ 6 sản phẩm | High | Count = 6 |
| T32 | Mỗi card có đủ 5 thành phần | High | ảnh · tên · mô tả · giá · button |
| T33 | Giá hiển thị đúng format $XX.XX | High | 6 giá đúng format |
| T34 | Ảnh sản phẩm load thành công (không broken) | Medium | 6 ảnh OK |
| T35 | Default sort là Name (A to Z) | Medium | Thứ tự đúng A→Z |
| T36 | Dropdown có đủ 4 sort options | Medium | 4 options hiển thị |
| T37 | Sort Z → A | Medium | Thứ tự đảo ngược |
| T38 | Sort Price low → high | Medium | $7.99→$49.99 |
| T39 | Sort Price high → low | Medium | $49.99→$7.99 |
| T40 | Giá không bị gán nhầm sau sort | High | Giá đúng với SP sau sort |
| T41 | Click tên SP → Product Detail | High | Chuyển trang, đủ thông tin |
| T42 | Click ảnh SP → Product Detail | Medium | Chuyển trang đúng |
| T43 | "Back to products" giữ nguyên sort | Medium | Sort option không reset |
| T44 | visual_user — UI bugs **FAIL** (WTSEC-1, WTSEC-2) | Low | Bug confirmed |
| T45 | performance_glitch_user — trang load chậm nhưng đủ | Medium | Delay nhưng không crash |

---

### 4.3 Cart Management (T46–T57)

**Điều kiện chung:** Đã đăng nhập, đang ở `/inventory.html`

| ID | Test Case | Priority | Kiểm tra |
|---|---|---|---|
| T46 | Add 1 sản phẩm — nút đổi "Remove", badge = 1 | High | |
| T47 | Add 3 sản phẩm — badge = 3 | High | |
| T48 | Add tất cả 6 sản phẩm — badge = 6 | Medium | |
| T49 | Sản phẩm hiển thị đúng thông tin trong Cart | Medium | tên · mô tả · giá · qty |
| T50 | Remove từ Inventory — badge giảm, nút về "Add to cart" | High | |
| T51 | SP bị remove khỏi cart, badge giảm tương ứng | High | |
| T52 | Badge biến mất hoàn toàn khi xóa hết (không hiện "0") | Medium | |
| T53 | Click cart icon → /cart.html | High | |
| T54 | Cart hiển thị đủ thông tin 2+ sản phẩm | High | |
| T55 | "Continue Shopping" → về Inventory, cart không reset | High | |
| T56 | "Checkout" → /checkout-step-one.html | High | |
| T57 | Checkout khi giỏ rỗng **FAIL** (WTSEC-3) | Medium | Bug confirmed |

---

### 4.4 Checkout (T58–T69)

**Điều kiện chung:** Đã đăng nhập, đã add sản phẩm vào cart

| ID | Test Case | Priority | Kiểm tra |
|---|---|---|---|
| T58 | Happy Path hoàn chỉnh end-to-end | High | Complete page + "Thank you" |
| T59 | Validation: trống First Name | High | Error "First Name is required" |
| T60 | Validation: trống Last Name | High | Error "Last Name is required" |
| T61 | Validation: trống Zip Code | High | Error "Postal Code is required" |
| T62 | Validation: trống toàn bộ form | Medium | Error First Name trước |
| T63 | Order Summary hiển thị đúng tên + giá | Medium | Fleece Jacket $49.99 |
| T64 | Tax + Total tính đúng — 1 sản phẩm | High | $7.99 + $0.64 = $8.63 |
| T65 | Total tính đúng — nhiều sản phẩm | High | $25.98 + $2.08 = $28.06 |
| T66 | Cancel Step 1 → về /cart.html  **FAIL** (WTSEC-4) | Medium | Bug confirmed |
| T67 | Cancel Step 2 → về /inventory.html (badge giữ nguyên) | Medium | |
| T68 | "Back Home" → về Inventory, cart reset | Medium | Badge biến mất |
| T69 | Form không lưu thông tin lần checkout trước | Medium | Form trắng |

---

## 5. Thứ tự thực thi

```
1. Smoke Test     → T16 (login), T46 (add to cart), T58 (checkout)
2. Authentication → T16–T30
3. Product Browse → T31–T45
4. Cart Mgmt      → T46–T57
5. Checkout       → T58–T69
6. Regression     → Toàn bộ sau fix
```

---

## 6. Tiêu chí Pass / Fail

| Tiêu chí | Ngưỡng |
|---|---|
| Tỷ lệ pass | ≥ 95% |
| Critical / Blocker tồn đọng | 0 |
| High tồn đọng | ≤ 2 (có kế hoạch xử lý) |
| T45 (perf_glitch) | Không fail — ghi nhận delay |

### 🏁 Kết quả thực thi — Sprint-01 SIT (WTSEC-R1)

| Kết quả | Số TC | Tỷ lệ |
|---|---|---|
| PASS | 51 | 94.4% |
| FAIL | 3 | 5.6% |
| **Tổng** | **54** | **100%** |

| TC FAIL | Tên | Issue |
|---|---|---|
| WTSEC-1 | Visual: Kiểm tra UI lỗi với visual_user | WTSEC-1, WTSEC-2 |
| WTSEC-2 | Checkout khi giỏ hàng rỗng | WTSEC-3 |
| WTSEC-3 | Cancel Checkout — quay lại trang Cart | WTSEC-4 |

---

## 7. Bug Report Template

```
Bug ID      : BUG-XXX
Module      : [Authentication / Product Browsing / Cart / Checkout]
Test Case   : WTSEC-Txx
Severity    : [Critical / High / Medium / Low]
Priority    : [P1 / P2 / P3 / P4]
Summary     : [Mô tả ngắn]
Environment : [Browser + Version + OS]
Precondition: [...]
Steps to Reproduce:
  1. ...
  2. ...
Expected    : [...]
Actual      : [...]
```

| Severity | Định nghĩa | Ví dụ |
|---|---|---|
| Critical | App không dùng được | standard_user không login được |
| High | Chức năng chính bị sai | Không checkout được |
| Medium | Chức năng đúng nhưng sai kết quả | Sort giá không chính xác |
| Low | Lỗi UI nhỏ, không ảnh hưởng chức năng | Lỗi chính tả, margin lệch |

---

## 8. Bugs đã phát hiện — Sprint-01 SIT

| Issue | TC | Module | Mô tả | Severity |
|---|---|---|---|---|
| WTSEC-1 | T44 | Product Browsing | visual_user: hình ảnh hiển thị sai trên trang Inventory | Medium |
| WTSEC-2 | T44 | Product Browsing | visual_user: layout trang Inventory bị lệch | Low |
| WTSEC-3 | T57 | Cart Management | Có thể truy cập Checkout khi giỏ hàng rỗng | Medium |
| WTSEC-4 | T66 | Checkout | Nút "Cancel" ở Step 1 không quay lại /cart.html đúng | High |

> **Lưu ý T17 / T45:** `performance_glitch_user` có delay rõ rệt khi load — đây là behavior có chủ đích, không phải bug.
