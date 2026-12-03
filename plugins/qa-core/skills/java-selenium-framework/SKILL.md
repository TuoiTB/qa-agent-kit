---
name: java-selenium-framework
description: Cách hoạt động và cách mở rộng framework Java + Selenium + TestNG 3 lớp (pageUI → pageObjects → test, BasePage, BaseTest, PageGeneratorManager, Run.xml, Allure, log4j2). Dùng khi viết page object hoặc test mới, áp framework cho một site mới, hoặc cần hiểu luồng chạy của framework.
---

# Framework Java + Selenium + TestNG (3 lớp)

Dùng kèm `qa-core:automation-rules`, `qa-core:locator-strategy`, `qa-core:selenium-rules`.

## 1. Cấu trúc
```
src/main/java/
  commons/      BasePage, BaseTest, GlobalConstants, BrowserList, ServerList,
                MethodListener + VerificationFailures (soft assert), TestNGAppender (log → TestNG)
  pageui/       XxxPageUI: chỉ chứa locator (hằng String)
  pageobjects/  XxxPageObject extends BasePage + PageGeneratorManager
  reportconfig/ AllureTestListener (chụp ảnh khi fail)
  utilities/    DataFaker (javafaker), ExcelConfig (đọc Excel theo tên cột)
src/test/java/<module>/XxxTest.java   (extends BaseTest, package viết thường)
src/test/resources/  Run.xml (suite), log4j2.xml, allure.properties
```

## 2. Luồng chạy
1. `mvn test` → Surefire chạy `src/test/resources/Run.xml` (tham số `browser`, `server`, listener).
2. `@BeforeSuite deleteFileInReport()` xoá `allure-json/`, `logs/` của lần trước.
3. `@BeforeClass`: `getBrowserEnvironment(browser, server)` mở browser 1920x1080, mở URL theo `ServerList` (map trong `BaseTest.getUrlByServerName`).
4. Mỗi `@Test` (theo `priority`): `log.info("Step xx: ...")` → gọi page object → `verifyTrue/verifyEquals`.
5. `verifyXxx` là soft assert: ghi lỗi và chạy tiếp. `MethodListener` đánh FAIL sau khi test kết thúc. `AllureTestListener` chụp màn hình.
6. `@AfterClass(alwaysRun = true) quitBrowserDriver()`.

## 3. Viết locator (pageui)
- Hằng `public static final String TEN_HANG = "<tiền tố>=<giá trị>";`, tên viết HOA_GẠCH_DƯỚI.
- Tiền tố được `BasePage.getByLocator` hiểu: `xpath=`, `css=`, `id=`, `name=`, `class=`, `tagname=` (không phân biệt hoa thường).
- Locator động dùng `%s`: `"xpath=//a[text()='%s']"`, truyền giá trị qua tham số `String... restParams` của hàm BasePage.
```java
public class LoginPageUI {
    public static final String EMAIL_TEXTBOX = "css=input#email";
    public static final String DYNAMIC_MENU_BY_TEXT = "xpath=//nav//a[normalize-space()='%s']";
}
```

## 4. Viết page object
- `XxxPageObject extends BasePage`, giữ `WebDriver driver` nhận qua constructor.
- Mỗi hàm = 1 thao tác nghiệp vụ: `waitForElement...` rồi hành động. Không assert trong page object; hàm kiểm tra trả về `boolean`/`String` (`isXxxDisplayed`, `getXxxText`).
- Đăng ký trong `PageGeneratorManager`: `public static XxxPageObject getXxxPage(WebDriver driver)`.
```java
public class LoginPageObject extends BasePage {
    private final WebDriver driver;
    public LoginPageObject(WebDriver driver) { this.driver = driver; }

    public void inputToEmail(String email) {
        waitForElementVisible(driver, LoginPageUI.EMAIL_TEXTBOX);
        sendKeyToElement(driver, LoginPageUI.EMAIL_TEXTBOX, email);
    }
    public boolean isEmailErrorDisplayed() {
        waitForElementVisible(driver, LoginPageUI.EMAIL_ERROR);
        return isElementDisplayed(driver, LoginPageUI.EMAIL_ERROR);
    }
}
```

## 5. Viết test class
```java
public class LoginTest extends BaseTest {
    private WebDriver driver;
    private LoginPageObject loginPage;

    @Parameters({"browser", "server"})
    @BeforeClass
    public void beforeClass(String browserName, String serverName) {
        driver = getBrowserEnvironment(browserName, serverName);
        loginPage = PageGeneratorManager.getLoginPage(driver);
    }

    @Test(priority = 1)
    public void loginWithInvalidEmail() {
        log.info("Step 01: Input invalid email");
        loginPage.inputToEmail("email.test");
        log.info("Step 02: Verify email error displayed");
        verifyTrue(loginPage.isEmailErrorDisplayed());
    }

    @AfterClass(alwaysRun = true)
    public void afterClass() { quitBrowserDriver(); }
}
```
Allure (tuỳ chọn): `@Epic`, `@Feature`, `@Story`, `@Severity`, `@Description`.

## 6. Áp framework cho một site mới
1. `BaseTest.getUrlByServerName`: điền URL cho `DEV/TEST/STAGING/LIVE`.
2. `Run.xml`: sửa tham số `server`, `browser`, thêm `<class name="module.XxxTest"/>`; tham số riêng (URL phụ...) khai báo thêm `<parameter>` và `@Parameters`.
3. Mỗi màn hình: tạo `XxxPageUI` → `XxxPageObject` → đăng ký `PageGeneratorManager` → `XxxTest`.
4. Xoá hoặc bỏ dùng page object/locator của site cũ để tránh nhầm.

## 7. Chạy và xem kết quả
- Chạy suite: `mvn test`. Chạy 1 class: `mvn test -Dtest=LoginTest` (bỏ qua Run.xml, tham số lấy giá trị mặc định nếu có `@Optional`).
- Log: console, `logs/Fixed.log`, `logs/Random.<thời-gian>.log`.
- Allure: kết quả ở `allure-json/`, xem bằng `allure serve allure-json` (cần cài Allure CLI).

## 8. Điểm yếu đã biết của framework gốc
- `ExcelConfig` đọc `src/main/java/utilities/datadriventesting/userData.xlsx`; phải gọi `switchToSheet` trước khi đọc. `SignUpWithDataDrivenTest` chưa khởi tạo `excelConfig` nên đang lỗi.
- `GlobalConstants.OS_NAME` đang lấy `user.dir` (đúng ra là `os.name`), nên `quitBrowserDriver` chạy `pkill` trên Windows.
- `BasePage` có `sleepInSecond` và implicit wait 30s: trái với `qa-core:selenium-rules`, không dùng trong code mới.
- Chưa có retry, đọc file config, kết nối DB: cần thì tự bổ sung vào `utilities/` hoặc `commons/`.
