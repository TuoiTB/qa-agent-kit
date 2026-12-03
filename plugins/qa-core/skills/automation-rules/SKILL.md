---
name: automation-rules
description: Quy tắc chung bắt buộc khi viết, sửa hoặc review code test automation Java + Selenium + TestNG: kiến trúc POM, test data, assertion, tính độc lập, đặt tên, chất lượng code, quản lý file. Dùng kèm locator-strategy và selenium-rules.
---

# Quy tắc chung QA Automation — Java + Selenium + TestNG

Khi viết code automation, nạp thêm `qa-core:locator-strategy` (chọn locator) và `qa-core:selenium-rules` (wait, driver).

## 1. Kiến trúc (POM)
- Page class: locator + method thao tác UI. Không chứa assertion.
- Test class: kịch bản + assertion.
- Test data: tách khỏi code (JSON, Excel, `@DataProvider`, class utils).
- Method của page trả về page kế tiếp khi điều hướng: `LoginPage.login()` → `DashboardPage`.

## 2. Test data
- Trường unique (email, username, mã KH...) phải sinh động bằng UUID, timestamp hoặc Faker. Không hardcode.
- Phải truy vết được: `[prefix]_[testName]_[timestamp]_[random]`, ví dụ `auto_createCustomer_20260402_A3F2@test.com`.
- Mỗi test method có data riêng để chạy song song không xung đột.

## 3. Assertion
- Mỗi test có ít nhất 1 assertion ở cuối. Bước quan trọng nên assert xen kẽ.
- Luôn kèm message mô tả expected:
  `Assert.assertTrue(dashboardPage.isDisplayed(), "Dashboard phải hiển thị sau khi đăng nhập");`
- Cần kiểm nhiều điểm trong 1 test: dùng `SoftAssert` và gọi `assertAll()` ở cuối.

## 4. Tính độc lập
- Mỗi test chạy độc lập, không phụ thuộc kết quả test khác. Không dùng biến `static` để truyền data giữa các test class.
- Setup/teardown bằng `@BeforeMethod` / `@AfterMethod`. Teardown dùng `alwaysRun = true`.

## 5. Đặt tên
| Thành phần | Quy tắc | Ví dụ |
|---|---|---|
| Page class | PascalCase + `Page` | `LoginPage` |
| Test class | PascalCase + `Test` | `LoginTest` |
| Test method | `test` + hành vi | `testLoginWithValidCredentials()` |
| Locator | lowerCamelCase + loại element | `loginButton`, `usernameInput` |
| Utils | PascalCase + chức năng | `DataGenerator`, `WaitHelper` |

## 6. Chất lượng code
- Không lặp logic: hành động lặp lại đưa vào helper hoặc BasePage.
- Log bằng logger (log4j), không dùng `System.out.println`.
- Trước khi bàn giao: xoá print debug, code bị comment, locator và biến không dùng.

## 7. File và thư mục
- Không tự xoá file source khi chưa hỏi user.
- Xem cấu trúc thư mục hiện có trước khi tạo file mới, tránh trùng lặp.
- Đặt file đúng thư mục theo kiến trúc project (xem `plan/automation/0_project_architecture`).
