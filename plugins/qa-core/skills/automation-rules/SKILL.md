---
name: automation-rules
description: Quy tắc chung bắt buộc khi viết, sửa hoặc review code test automation Java + Selenium + TestNG: kiến trúc POM 3 lớp (pageUI, pageObjects, test), test data, assertion bằng verifyTrue/verifyEquals, tính độc lập, đặt tên, chất lượng code, quản lý file. Dùng kèm java-selenium-framework, locator-strategy và selenium-rules.
---

# Quy tắc chung QA Automation — Java + Selenium + TestNG

Khi viết code automation, nạp thêm `qa-core:java-selenium-framework` (cấu trúc, mẫu code), `qa-core:locator-strategy` (chọn locator) và `qa-core:selenium-rules` (wait, driver).

## 1. Kiến trúc (POM 3 lớp)
- `pageUI/XxxPageUI`: chỉ chứa locator (hằng String có tiền tố `xpath=`, `css=`, `id=`...).
- `pageObjects/XxxPageObject extends BasePage`: method thao tác UI. Không chứa assertion. Đăng ký trong `PageGeneratorManager`.
- `XxxTest extends BaseTest`: kịch bản + assertion.
- Test data: tách khỏi code (JSON, Excel, `@DataProvider`, class utils).
- Method của page trả về page kế tiếp khi điều hướng: `loginPage.loginToSystem(...)` → `DashBoardPageObject`.

## 2. Test data
- Trường unique (email, username, mã KH...) phải sinh động bằng UUID, timestamp hoặc Faker. Không hardcode.
- Phải truy vết được: `[prefix]_[testName]_[timestamp]_[random]`, ví dụ `auto_createCustomer_20260402_A3F2@test.com`.
- Mỗi test method có data riêng để chạy song song không xung đột.

## 3. Assertion
- Mỗi test có ít nhất 1 assertion ở cuối. Bước quan trọng nên assert xen kẽ.
- Dùng soft assert của `BaseTest`: `verifyTrue`, `verifyFalse`, `verifyEquals` (lỗi được ghi lại, test chạy tiếp, `MethodListener` đánh FAIL ở cuối).
- Đặt `log.info("Step xx: Verify ...")` ngay trước mỗi verify để report nói rõ đang kiểm điều gì.
- Bước mà fail thì không thể chạy tiếp: dùng hard assert `Assert.assertTrue(condition, "message mô tả expected")`.

## 4. Tính độc lập
- Browser mở một lần mỗi class trong `@BeforeClass`, đóng trong `@AfterClass(alwaysRun = true)` bằng `quitBrowserDriver()`.
- Mỗi `@Test` tự đưa trang về trạng thái biết trước (mở URL hoặc `refreshCurrentPage`) trước khi thao tác, không dựa vào trang mà test trước để lại.
- Không phụ thuộc kết quả test class khác. Không dùng biến `static` để truyền data giữa các test class; data dùng chung lấy từ file data hoặc tự tạo trong test.

## 5. Đặt tên (theo Oracle Java Code Conventions + Google Java Style)
| Thành phần | Quy tắc | Ví dụ |
|---|---|---|
| Package | toàn chữ thường, không gạch dưới | `pageobjects`, `pageui`, `login`, `signup` |
| Class / enum | UpperCamelCase, danh từ | `LoginPageObject`, `BrowserList` |
| Locator class | UpperCamelCase + `PageUI` | `LoginPageUI` |
| Hằng số (`static final` bất biến), giá trị enum, locator | UPPER_SNAKE_CASE; locator kết thúc bằng loại element | `LONG_TIMEOUT`, `CHROME`, `EMAIL_TEXTBOX`, `DYNAMIC_LINK_BY_TEXT` |
| Method | lowerCamelCase, bắt đầu bằng động từ; hàm kiểm tra bắt đầu `is`/`get` | `inputToEmail`, `sendKeyToElement`, `isEmailErrorDisplayed` |
| Test method | lowerCamelCase mô tả hành vi, không tiền tố `test`; được tách phần logic bằng `_` (mỗi phần vẫn lowerCamelCase) | `loginWithInvalidEmail`, `login_withInvalidEmail_showsError` |
| Field, biến, tham số | lowerCamelCase, có nghĩa (không viết tắt 1 ký tự trừ biến vòng lặp) | `loginPage`, `textToSend` |
| Từ viết tắt | giữ thống nhất trong project (đang dùng chữ hoa: `PageUI`, `ByJS`, `windowID`) | |
| Log bước | `Step xx: <hành động>` | `log.info("Step 01: Input to Email")` |

## 6. Convention code Java
- Mỗi file 1 class top-level, tên file trùng tên class.
- Thứ tự trong class: hằng số → field `static` → field instance → constructor → method.
- Field luôn `private` (cần thì `private final`), truy cập qua method. Hằng số `public static final`.
- Thứ tự modifier: `public protected private abstract static final transient volatile synchronized native strictfp`.
- Class chỉ chứa hằng số / hàm static: `final class` + constructor `private`.
- Import tường minh từng class, không dùng `import x.*;`, không để import thừa.
- Thụt lề 4 dấu cách, không dùng tab. Dấu cách trước `{`, sau `if`/`for`/`while`/`switch`/`catch`, sau dấu phẩy. Một dòng trống giữa các method, không nhiều dòng trống liền nhau.
- Luôn dùng `{}` cho `if`/`for`/`while`, kể cả khi chỉ có 1 câu lệnh.
- Luôn ghi `@Override` khi override.
- Không nuốt exception: không `e.printStackTrace()`, không `catch` rỗng trừ khi có comment giải thích. `InterruptedException` thì gọi `Thread.currentThread().interrupt()`.
- Dùng `StringBuilder` thay `StringBuffer`; dùng diamond `new ArrayList<>()`.
- Javadoc cho class và method `public` dùng chung (BasePage, BaseTest, utils).

## 7. Chất lượng code
- Không lặp logic: hành động lặp lại đưa vào helper hoặc BasePage.
- Log bằng logger (log4j), không dùng `System.out.println`.
- Trước khi bàn giao: xoá print debug, code bị comment, `TODO` tự sinh của IDE, locator, field, import và biến không dùng.

## 8. File và thư mục
- Không tự xoá file source khi chưa hỏi user.
- Xem cấu trúc thư mục hiện có trước khi tạo file mới, tránh trùng lặp.
- Đặt file đúng thư mục theo kiến trúc project (xem `plan/automation/0_project_architecture`).
