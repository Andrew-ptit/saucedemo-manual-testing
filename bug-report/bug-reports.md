# Bug Reports — Swag Labs (SauceDemo)

> **Project:** WTSEC | **Sprint:** Sprint-01 SIT (WTSEC-R1)  
> **Executed by:** NGUYEN GIA LOC_PTIT_20 | **Date:** 05/Mar/26

---

## WTSEC-1

```
Bug ID      : WTSEC-1
Module      : Product Browsing
Test Case   : WTSEC-T44
Severity    : Medium
Priority    : P3
Summary     : visual_user — Hình ảnh sản phẩm hiển thị sai trên trang Inventory
Environment : Chrome (latest) / Windows 11
Precondition: Đã có tài khoản visual_user. Đang ở trang Login.

Steps to Reproduce:
  1. Truy cập https://www.saucedemo.com/
  2. Nhập Username: visual_user / Password: secret_sauce
  3. Click Login → chuyển đến /inventory.html
  4. Quan sát hình ảnh của từng sản phẩm trong danh sách
  5. So sánh với hình ảnh khi đăng nhập bằng standard_user

Expected : Hình ảnh mỗi sản phẩm hiển thị đúng với sản phẩm tương ứng,
           giống như khi dùng standard_user.
Actual   : Hình ảnh các sản phẩm bị hiển thị sai — ảnh không khớp với
           sản phẩm tương ứng (bị gán nhầm ảnh giữa các sản phẩm).
```

---

## WTSEC-2

```
Bug ID      : WTSEC-2
Module      : Product Browsing
Test Case   : WTSEC-T44
Severity    : Low
Priority    : P4
Summary     : visual_user — Layout trang Inventory bị lệch, UI bị vỡ
Environment : Chrome (latest) / Windows 11
Precondition: Đã có tài khoản visual_user. Đang ở trang Login.

Steps to Reproduce:
  1. Truy cập https://www.saucedemo.com/
  2. Nhập Username: visual_user / Password: secret_sauce
  3. Click Login → chuyển đến /inventory.html
  4. Quan sát toàn bộ layout trang Inventory (vị trí card, căn chỉnh, spacing)
  5. So sánh layout với khi đăng nhập bằng standard_user

Expected : Layout trang Inventory hiển thị đúng — các product card căn chỉnh
           đều nhau, spacing nhất quán, giống standard_user.
Actual   : Layout trang bị lệch — các product card không căn chỉnh đúng,
           UI bị vỡ, giao diện trông khác hoàn toàn so với standard_user.
```

---

## WTSEC-3

```
Bug ID      : WTSEC-3
Module      : Cart Management
Test Case   : WTSEC-T57
Severity    : Medium
Priority    : P2
Summary     : Có thể thực hiện Checkout khi giỏ hàng đang rỗng
Environment : Chrome (latest) / Windows 11
Precondition: Đã đăng nhập bằng standard_user / secret_sauce.
              Giỏ hàng đang rỗng (chưa add sản phẩm nào).

Steps to Reproduce:
  1. Đăng nhập bằng standard_user / secret_sauce
  2. Không add bất kỳ sản phẩm nào vào giỏ
  3. Truy cập trực tiếp /cart.html
  4. Quan sát trang Cart — xác nhận danh sách sản phẩm trống
  5. Click nút "Checkout"
  6. Quan sát hệ thống xử lý

Expected : Hệ thống hiển thị cảnh báo hoặc vô hiệu hóa nút "Checkout"
           khi giỏ hàng rỗng. Không cho phép tiến hành thanh toán
           khi không có sản phẩm nào trong giỏ.
Actual   : Hệ thống vẫn cho phép click "Checkout" và chuyển đến trang
           Checkout Step 1 (/checkout-step-one.html) dù giỏ hàng rỗng.
```

---

## WTSEC-4

```
Bug ID      : WTSEC-4
Module      : Checkout
Test Case   : WTSEC-T66
Severity    : High
Priority    : P2
Summary     : Nút "Cancel" tại Checkout Step 1 không quay về trang Cart
Environment : Chrome (latest) / Windows 11
Precondition: Đã đăng nhập bằng standard_user / secret_sauce.
              Đã add ít nhất 1 sản phẩm vào giỏ hàng.
              Đang ở trang Checkout Step 1 (/checkout-step-one.html).

Steps to Reproduce:
  1. Đăng nhập bằng standard_user / secret_sauce
  2. Add "Sauce Labs Backpack" vào giỏ hàng
  3. Click cart icon → vào trang /cart.html
  4. Click nút "Checkout" → chuyển đến /checkout-step-one.html
  5. Không điền bất kỳ thông tin nào vào form
  6. Click nút "Cancel" trên form điền thông tin

Expected : Hệ thống quay lại trang Cart (/cart.html).
           Sản phẩm đã add vẫn còn nguyên trong giỏ hàng.
           Cart badge vẫn hiển thị đúng số lượng.
Actual   : Hệ thống không quay về /cart.html như mong đợi.
           Hành vi điều hướng sau khi click Cancel bị sai.
```
