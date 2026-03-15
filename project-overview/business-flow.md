# Business Flow – Swag Labs (SauceDemo)

## 1. Tổng quan hệ thống

**Swag Labs** (<https://www.saucedemo.com/>) là ứng dụng web thương mại điện tử demo của Sauce Labs, dùng để luyện tập kiểm thử phần mềm. Hệ thống mô phỏng đầy đủ luồng mua hàng từ đăng nhập đến hoàn tất thanh toán.

---

## 2. Actors

| Username | Hành vi |
|---|---|
| `standard_user` | Người dùng chuẩn — hoạt động đầy đủ, bình thường |
| `locked_out_user` | Tài khoản bị khóa — không thể đăng nhập |
| `problem_user` | Lỗi chức năng — filter/form hoạt động sai |
| `performance_glitch_user` | Delay rõ rệt khi load trang nhưng không crash |
| `error_user` | Một số thao tác trả về lỗi |
| `visual_user` | Lỗi UI — hình ảnh sai, layout lệch (bug cố ý) |

> **Default Password:** `secret_sauce`

---

## 3. Luồng nghiệp vụ

### 3.1 Authentication — `/`

```
[Nhập Username + Password → Click "Login"]
           ↓
      [Xác thực]
     ↙          ↘
[Thành công]  [Thất bại]
     ↓               ↓
[/inventory]   [Error message, giữ trang Login]
```

| Trường hợp | Error message |
|---|---|
| Tài khoản bị khóa | `Epic sadface: Sorry, this user has been locked out.` |
| Sai user/pass | `Epic sadface: Username and password do not match any user in this service` |
| Trống username | `Epic sadface: Username is required` |
| Trống password | `Epic sadface: Password is required` |
| Trống cả hai | `Epic sadface: Username is required` |

**Bảo mật:** Session hủy ngay sau logout. Nút Back không vào lại được trang nội bộ. Truy cập thẳng `/inventory.html` khi chưa login → redirect về Login kèm error.

---

### 3.2 Product Browsing — `/inventory.html`

```
[Inventory — 6 sản phẩm, default sort: Name A→Z]
           ↓
[Dropdown sort: Name A→Z | Z→A | Price low→high | Price high→low]
           ↓ Click tên hoặc ảnh sản phẩm
[Product Detail — /inventory-item.html]
   → "Back to products" → quay lại, giữ nguyên sort
```

| Sản phẩm | Giá |
|---|---|
| Sauce Labs Onesie | $7.99 |
| Sauce Labs Bike Light | $9.99 |
| Sauce Labs Bolt T-Shirt | $15.99 |
| Test.allTheThings() T-Shirt (Red) | $15.99 |
| Sauce Labs Backpack | $29.99 |
| Sauce Labs Fleece Jacket | $49.99 |

Mỗi product card hiển thị đủ 5 thành phần: **ảnh · tên · mô tả · giá · nút "Add to cart"**

---

### 3.3 Cart Management — `/cart.html`

```
[Inventory] → Click "Add to cart" → nút đổi thành "Remove", badge +1
           ↓ Click cart icon
[Cart Page]
   → Hiển thị: tên, mô tả, giá, quantity từng sản phẩm
   ↙              ↓               ↘
[Remove]   [Continue Shopping]  [Checkout →]
Badge -1    Về /inventory        Step 1
```

- Cart badge biến mất hoàn toàn (không hiện "0") khi giỏ rỗng
- Giỏ hàng duy trì qua các trang trong cùng session

---

### 3.4 Checkout Flow

```
[Step 1 — /checkout-step-one.html]
  Nhập: First Name* / Last Name* / Zip Code*
  → "Cancel" → ❌ BUG WTSEC-4: không quay về /cart.html (expected) — xem bugs bên dưới
  → "Continue" (hợp lệ) ↓

[Step 2 — /checkout-step-two.html]
  Xem: danh sách SP · Item total · Tax (8%) · Total
  Total = Item total + Tax
  → "Cancel" → về /inventory.html (badge giữ nguyên)
  → "Finish" ↓

[Complete — /checkout-complete.html]
  "Thank you for your order!"
  → "Back Home" → về /inventory.html, cart reset
```

**Validation Step 1 (theo thứ tự):**

| Bỏ trống | Error |
|---|---|
| First Name | `Error: First Name is required` |
| Last Name | `Error: Last Name is required` |
| Zip Code | `Error: Postal Code is required` |

**Ví dụ tính tiền:**

- Onesie $7.99 → Tax $0.64 → **Total $8.63**
- Bike Light $9.99 + Bolt T-Shirt $15.99 → Item $25.98 → Tax $2.08 → **Total $28.06**

---

### 3.5 Logout

```
[Click ☰ Menu] → [Logout] → Về trang Login
   → Form trắng, session hủy, Back button không vào lại được
```

---

## 4. Sơ đồ tổng thể

```
         ┌──────────────────┐
         │    Login Page    │  (điểm vào duy nhất)
         └────────┬─────────┘
                  │ login thành công
                  ▼
   ┌──────────────────────────┐   ┌─────────────────────┐
   │    Inventory Page        │◄─►│  Product Detail     │
   │   /inventory.html        │   │ /inventory-item     │
   └──────────────┬───────────┘   └─────────────────────┘
        Add items │
                  ▼
         ┌────────────────┐
         │   Cart Page    │
         │  /cart.html    │
         └───────┬────────┘
                 │ Checkout
                 ▼
         ┌────────────────┐
         │  Step 1        │  ← Thông tin + Validation
         └───────┬────────┘
                 │ Continue
                 ▼
         ┌────────────────┐
         │  Step 2        │  ← Order Summary + Tính tiền
         └───────┬────────┘
                 │ Finish
                 ▼
         ┌────────────────┐
         │   Complete     │  ← "Thank you for your order!"
         └────────────────┘
```

---

## 5. Business Rules

| ID | Quy tắc |
|---|---|
| BR-01 | Phải đăng nhập mới truy cập được trang nội bộ |
| BR-02 | Session hủy sau logout — Back button không hoạt động |
| BR-03 | Giỏ hàng duy trì trong suốt session |
| BR-04 | Cart badge biến mất (không hiện "0") khi giỏ rỗng |
| BR-05 | 3 trường form Checkout đều bắt buộc, validate từ trên xuống |
| BR-06 | Tax = 8%; Total = Item total + Tax |
| BR-07 | Giỏ hàng reset sau khi click "Back Home" ở trang Complete |
| BR-08 | Form Checkout không lưu thông tin từ lần trước |
| BR-09 | Sort option giữ nguyên khi quay lại từ Product Detail |
| BR-10 | Default sort là "Name (A to Z)" |

---

## 6. Bugs đã phát hiện — Sprint-01 SIT (WTSEC-R1)

> Thực thi: 54 test cases · **51 PASS · 3 FAIL**

| Issue ID | TC | Module | Mô tả | Expected | Actual | Severity |
|---|---|---|---|---|---|---|
| WTSEC-1 | T44 | Product Browsing | visual_user: ảnh sản phẩm hiển thị sai | Ảnh đúng với từng sản phẩm | Ảnh bị hiển thị sai/nhầm | Medium |
| WTSEC-2 | T44 | Product Browsing | visual_user: layout trang Inventory bị lệch | Layout giống standard_user | Layout lệch, UI bị vỡ | Low |
| WTSEC-3 | T57 | Cart Management | Checkout được thực hiện khi giỏ hàng rỗng | Hệ thống cảnh báo hoặc chặn checkout | Vẫn vào được Checkout Step 1 | Medium |
| WTSEC-4 | T66 | Checkout | Nút "Cancel" ở Checkout Step 1 hoạt động sai | Quay lại /cart.html, giỏ hàng giữ nguyên | Không quay về Cart đúng | High |
