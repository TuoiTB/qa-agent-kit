---
name: locator-strategy
description: Chiến lược chọn locator cho Java + Selenium: thứ tự ưu tiên (id, data-testid, name, css, xpath), các kiểu locator bị cấm, quy trình xác minh locator. Dùng khi viết, sửa hoặc review locator và page object.
---

# Chiến lược chọn locator — Java + Selenium

Nguyên tắc: chọn theo thuộc tính có ngữ nghĩa, không theo cấu trúc DOM hay class styling.

Trong framework 3 lớp, locator ghi vào `pageUI` dạng chuỗi có tiền tố, không viết `By...` trực tiếp: `"id=username"`, `"css=[data-testid='login-btn']"`, `"name=email"`, `"xpath=//button[normalize-space()='Đăng nhập']"`. Thứ tự ưu tiên bên dưới áp dụng cho giá trị sau tiền tố.

## 1. Thứ tự ưu tiên (tuân thủ nghiêm ngặt)
1. `By.id("username")`: nhanh nhất, unique nhất
2. `data-testid` / `data-test` / `data-qa`: `By.cssSelector("[data-testid='login-btn']")`
3. `By.name("email")`
4. `cssSelector` theo thuộc tính ổn định, kể cả aria: `[aria-label='Đăng nhập']`
5. `xpath` tương đối (cuối cùng): `//button[normalize-space()='Đăng nhập']`

## 2. Yêu cầu ổn định
- Match đúng 1 element trong phạm vi tìm.
- Không gãy khi đổi layout (thêm/bớt div bọc, đổi flexbox).

## 3. Cấm
- XPath tuyệt đối theo cấu trúc DOM: `By.xpath("//div[3]/div[2]/form/div[1]/button")`
- Class động / hash (`css-1n2xyz-btn`)
- `nth-child`, `nth-of-type`, chỉ số `[3]` khi có lựa chọn khác
- ID do framework tự sinh

## 4. Xác minh trước khi đưa vào code
1. `driver.findElements(by).size() == 1` (hoặc DevTools: `$$("css")`, `$x("xpath")`).
2. Element là thứ người dùng thao tác được, không phải lớp phủ. Element trong shadow DOM: dùng `getShadowRoot()`.
3. Reload hoặc điều hướng lại, locator vẫn đúng.
4. Đúng ở mọi trạng thái trang: đang tải, đã tải, có dữ liệu, không dữ liệu.
