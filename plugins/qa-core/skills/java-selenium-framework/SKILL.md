---
name: java-selenium-framework
description: Cách hoạt động và cách mở rộng framework Java + Selenium + TestNG 3 lớp (pageUI → pageObjects → test, BasePage, BaseTest, PageGeneratorManager, Run.xml, Allure, log4j2). Dùng khi viết page object hoặc test mới, áp framework cho một site mới, hoặc cần hiểu luồng chạy của framework.
---

# Framework Java + Selenium + TestNG (3 lớp)

Dùng kèm `qa-core:automation-rules`, `qa-core:locator-strategy`, `qa-core:selenium-rules`.

## 1. Cấu trúc
```
src/main/java/
  commons/      BasePage (abstract, giữ driver, hàm protected), BaseTest (abstract), GlobalConstants,
                BrowserList, ServerList (enum kèm URL từng môi trường),
                DriverFactory (tạo driver), DriverManager (giữ driver theo luồng bằng ThreadLocal),
                MethodListener + VerificationFailures (soft assert), TestNGAppender (log → TestNG)
  pageui/       XxxPageUI: chỉ chứa locator (hằng String)
    components/   XxxComponentUI: locator của component
  pageobjects/  XxxPageObject extends BasePage + PageGeneratorManager
    components/   XxxComponent extends BasePage: phần giao diện dùng lại ở nhiều trang
                  hoặc một khối lớn trong trang (thanh menu admin, form Contact...)
  reportconfig/ AllureTestListener (chụp ảnh khi fail)
  utilities/    DataFaker (tên, đoạn văn, email không trùng, số điện thoại), ExcelReader (đọc datadriventesting/testData.xlsx theo tên cột),
                TestDataReader (đọc testdata.properties)
src/test/java/<module>/XxxTest.java   (extends BaseTest, package viết thường)
src/test/resources/  Run.xml (suite), testdata.properties, log4j2.xml, allure.properties
```

## 2. Luồng chạy
1. `mvn test` → Surefire chạy `src/test/resources/Run.xml` (tham số `browser`, `server`, listener).
2. `@BeforeSuite deleteFileInReport()` xoá `allure-json/`, `logs/` của lần trước.
3. `@BeforeClass`: `getBrowserEnvironment(browser, server)` → `DriverManager.createDriver` (gọi `DriverFactory`, mở browser 1920x1080, cất driver vào ThreadLocal) → mở URL lấy từ `ServerList.getUrl()`. URL này lấy lại được bằng `getBaseUrl()`. Không có implicit wait.
4. `@BeforeMethod`: đưa trang về trạng thái biết trước bằng hàm của BaseTest (`deleteAllCookies()`, `openUrl(getBaseUrl())`), rồi tạo page object và mở form cần test.
5. Mỗi `@Test` (theo `priority`): `log.info("Step xx: ...")` → gọi page object → `verifyTrue/verifyEquals`.
6. `verifyXxx` là soft assert: ghi lỗi và chạy tiếp. `MethodListener` đánh FAIL sau khi test kết thúc. `AllureTestListener` chụp màn hình.
7. `@AfterClass(alwaysRun = true) quitBrowserDriver()` → `DriverManager.quitDriver()` (quit và xoá khỏi ThreadLocal).

## 3. Viết locator (pageui)
- `public final class XxxPageUI` + constructor `private`, hằng `public static final String TEN_HANG = "<tiền tố>=<giá trị>";`, tên viết HOA_GẠCH_DƯỚI, kết thúc bằng loại element (`_TEXTBOX`, `_BUTTON`, `_MESSAGE`...).
- Tiền tố được `BasePage.getByLocator` hiểu: `xpath=`, `css=`, `id=`, `name=`, `class=`, `tagname=` (không phân biệt hoa thường).
- Element có id thì viết `id=xxx`, không viết `css=input#xxx` (theo thứ tự ưu tiên của `qa-core:locator-strategy`).
- Locator động: tên bắt đầu `DYNAMIC_..._BY_...`, dùng `%s`, truyền giá trị qua tham số `String... restParams` của hàm BasePage.
```java
public final class LoginPageUI {
    public static final String EMAIL_TEXTBOX = "id=email";
    public static final String DYNAMIC_MENU_LINK_BY_TEXT = "xpath=//nav//a[normalize-space()='%s']";

    private LoginPageUI() {
    }
}
```

## 4. Viết page object
- `XxxPageObject extends BasePage`, constructor nhận `WebDriver driver` và gọi `super(driver)`. Không khai báo field driver riêng: dùng field `protected final WebDriver driver` của BasePage (để truyền cho `PageGeneratorManager`).
- Hàm của BasePage không nhận driver: `waitForElementVisible(LOCATOR)`, `clickToElement(LOCATOR)`, `sendKeyToElement(LOCATOR, value)`.
- Hàm của `BasePage` đều `protected`: chỉ page object/component gọi được, test gọi là lỗi biên dịch. Muốn test làm việc gì thì viết hàm nghiệp vụ `public` trong page object.
- Mỗi hàm = 1 thao tác nghiệp vụ: `waitForElement...` trước rồi mới thao tác (không có implicit wait nên thiếu wait là lỗi `NoSuchElementException`).
- Không assert trong page object; hàm kiểm tra trả về `boolean`/`String` (`isXxxDisplayed`, `getXxxText`).
- Hàm điều hướng sang trang khác **phải trả về page object của trang đích**, tạo qua `PageGeneratorManager`. Thao tác không chuyển trang (ví dụ bấm Login với dữ liệu sai để xem lỗi) thì trả về `void`.
- Hàm mở tab mới: lấy `getAllWindowIDs()` trước khi bấm, sau khi bấm gọi `switchToNewWindow(windowIDsBefore)`.
- Đăng ký trong `PageGeneratorManager`: `public static XxxPageObject getXxxPage(WebDriver driver)`.

### Component
- Tách thành component khi một phần giao diện xuất hiện ở nhiều trang (thanh menu admin: Report, Front Page, Logout) hoặc là một khối lớn riêng trong trang (form Contact). Tránh chép locator/hàm giữa các trang và tránh page object phình to.
- `pageui/components/XxxComponentUI` + `pageobjects/components/XxxComponent extends BasePage`, viết hàm giống page object (wait rồi thao tác, điều hướng thì trả về page đích).
- Đăng ký trong `PageGeneratorManager` (`getXxxComponent(driver)`). Page chứa component tạo nó trong constructor, giữ ở field `private final` và mở ra bằng getter.
```java
public class AdminRoomsPageObject extends BasePage {
    private final AdminNavComponent adminNav;

    public AdminRoomsPageObject(WebDriver driver) {
        super(driver);
        this.adminNav = PageGeneratorManager.getAdminNavComponent(driver);
    }

    public AdminNavComponent getAdminNav() {
        return adminNav;
    }
}
// Trong test:
homePage = adminRoomsPage.getAdminNav().clickToLogoutButton();
```
```java
public class LoginPageObject extends BasePage {
    public LoginPageObject(WebDriver driver) {
        super(driver);
    }

    public void inputToEmail(String email) {
        waitForElementVisible(LoginPageUI.EMAIL_TEXTBOX);
        sendKeyToElement(LoginPageUI.EMAIL_TEXTBOX, email);
    }

    public DashBoardPageObject loginToSystem(String email, String password) {
        inputToEmail(email);
        inputToPassword(password);
        clickToLoginButton();
        return PageGeneratorManager.getDashBoardPage(driver);
    }

    public boolean isEmailErrorMessageDisplayed() {
        return isElementDisplayedAfterWaiting(LoginPageUI.EMAIL_ERROR_MESSAGE);
    }
}
```

## 5. Hàm BasePage hay dùng
| Mục đích | Hàm |
|---|---|
| Chờ trước thao tác | `waitForElementVisible`, `waitForElementClickable`, `waitForElementInvisible`, `waitForElementPresence`, `waitForListElementVisible`, `waitForAlertPresence`, `waitForPageLoaded` |
| Hàm `isXxxDisplayed` của page object | `isElementDisplayedAfterWaiting(locator, params...)`: một lần chờ visible (LONG_TIMEOUT), hết giờ trả false. Không viết `waitForElementVisible` rồi `isElementDisplayed`: trang React render lại giữa hai lần tìm sẽ ném lỗi "Node ... does not belong to the document" |
| Element có thể có hoặc không (popup, banner) | `isElementDisplayedWithin(locator, timeoutInSecond, params...)`: hết giờ trả về false, không ném lỗi |
| Element phải biến mất (sau khi lọc, xoá) | `isElementUndisplayedWithin(locator, timeoutInSecond, params...)`: chờ tới khi ẩn, hết giờ trả false |
| Kiểm tra element không hiển thị (không chờ) | `isElementUndisplayed` |
| Ô nhập mà `clear()` không xoá được (datepicker React) | `replaceTextInElement` (Ctrl/Cmd+A rồi gõ đè), sau đó `waitForElementAttributeToBe(locator, "value", text)` để chắc ô đã nhận giá trị |
| Chờ có thao tác lặp (refresh tới khi có dữ liệu) | `waitForCondition(condition, timeoutInSecond, pollingInSecond)` |
| Iframe | `switchToFrame` (đã tự chờ iframe sẵn sàng), `switchToDefaultContent` |
| Element bị thanh nav dính (sticky) che khi bấm | `scrollToElementOnCenter` (cuộn tức thì, bỏ qua smooth scroll) rồi mới `clickToElement` |
| Window/tab | `getAllWindowIDs`, `switchToNewWindow`, `switchToWindowById`, `switchToWindowByTitle`, `closeAllWindowWithoutExpectedID` |

Thiếu hàm wait thì bổ sung vào `BasePage` (`getWait` là private), không tạo `WebDriverWait` trong page object.

## 6. Viết test class
- Mở browser 1 lần trong `@BeforeClass`, đưa trang về trạng thái đầu trong `@BeforeMethod`, đóng trong `@AfterClass(alwaysRun = true)`.
- Việc chuẩn bị trạng thái (xoá cookie, mở URL) dùng hàm `protected` của BaseTest (`deleteAllCookies()`, `openUrl(url)`) và chỉ gọi trong `@Before...`/`@After...`. Trong thân `@Test` chỉ gọi hàm nghiệp vụ của page object/component; test không gọi được hàm của BasePage.
- Bước fail mà không thể chạy tiếp (ví dụ đăng ký không thành công thì không xác nhận mail được): `Assert.assertTrue(condition, "message")`. Còn lại dùng `verifyXxx`.
- Data unique sinh bằng `DataFaker` (field `private final DataFaker dataFaker = new DataFaker();`): `dataFaker.getUniqueEmail("<testName>")` → `auto_<testName>_<yyyyMMddHHmmss>_<4 ký tự>@test.com`; `dataFaker.getPhoneNumber()` (11 số); `getFullName()`, `getParagraph()`, `getFutureDate()` (ngày ngẫu nhiên 1–3 năm tới, tránh trùng ngày đặt phòng giữa các lần chạy). Data dùng chung (tài khoản có sẵn, mật khẩu hợp lệ) đọc bằng `TestDataReader.getValue("key")`; key thiếu hoặc rỗng sẽ ném lỗi rõ ràng.
- Không lấy data từ test class khác (biến `static`, hằng của class test khác).
```java
public class LoginTest extends BaseTest {
    private static final String INVALID_EMAIL = "email.test";

    private WebDriver driver;
    private HomePageObject homePage;
    private LoginPageObject loginPage;
    private DashBoardPageObject dashBoardPage;

    @Parameters({"browser", "server"})
    @BeforeClass
    public void beforeClass(String browserName, String serverName) {
        driver = getBrowserEnvironment(browserName, serverName);
    }

    @BeforeMethod
    public void openLoginForm() {
        deleteAllCookies();
        openUrl(getBaseUrl());
        homePage = PageGeneratorManager.getHomePage(driver);
        loginPage = homePage.clickToLoginButton();
    }

    @Test(priority = 1)
    public void loginWithInvalidEmail() {
        log.info("Step 01: Input invalid email: " + INVALID_EMAIL);
        loginPage.inputToEmail(INVALID_EMAIL);

        log.info("Step 02: Click to Login button");
        loginPage.clickToLoginButton();

        log.info("Step 03: Verify email error message displayed");
        verifyTrue(loginPage.isEmailErrorMessageDisplayed());
    }

    @Test(priority = 2)
    public void loginWithValidEmailAndPassword() {
        log.info("Step 01: Login with registered account");
        dashBoardPage = loginPage.loginToSystem(TestDataReader.getValue("login.email"),
                TestDataReader.getValue("login.password"));

        log.info("Step 02: Verify login successfully");
        verifyTrue(dashBoardPage.isLoginSuccessfully());
    }

    @AfterClass(alwaysRun = true)
    public void afterClass() {
        quitBrowserDriver();
    }
}
```
- Tên test method: lowerCamelCase mô tả hành vi (`loginWithInvalidEmail`).
- Allure (tuỳ chọn): `@Epic`, `@Feature`, `@Story`, `@Severity`, `@Description`.
- `@DataProvider` cần data sinh ngẫu nhiên: sinh trong `@BeforeClass`, lưu vào field, provider trả về field đó (để các test dùng chung provider nhận cùng data).

## 7. Áp framework cho một site mới
1. `ServerList`: điền URL cho `DEV/TEST/STAGING/LIVE` (để `""` nếu môi trường chưa có; chạy vào sẽ báo lỗi rõ ràng).
2. `Run.xml`: sửa tham số `server`, `browser`, thêm `<class name="module.XxxTest"/>`; tham số riêng (URL phụ...) khai báo thêm `<parameter>` và `@Parameters`.
3. `testdata.properties`: điền tài khoản có sẵn, mật khẩu hợp lệ... của site mới.
4. Mở site bằng Selenium, liệt kê element (id, data-testid, name, text) và đếm số element khớp trước khi ghi locator.
5. Mỗi màn hình: tạo `XxxPageUI` → `XxxPageObject` → đăng ký `PageGeneratorManager` → `XxxTest`.
6. Xoá hoặc bỏ dùng page object/locator của site cũ để tránh nhầm.

## 8. Chạy và xem kết quả
- Biên dịch không cần mạng: `mvn -o test-compile`.
- Chạy suite: `mvn test`. Chạy 1 class: `mvn test -Dtest=LoginTest` (bỏ qua Run.xml, tham số lấy giá trị mặc định nếu có `@Optional`).
- Log: console, `logs/Fixed.log`, `logs/Random.<thời-gian>.log`.
- Allure: kết quả ở `allure-json/`, xem bằng `allure serve allure-json` (cần cài Allure CLI).

## 9. Giới hạn hiện tại của framework
- Chạy song song: hỗ trợ `parallel="classes"` (hoặc `"tests"`) với `thread-count` tuỳ máy, vì driver giữ trong ThreadLocal và `VerificationFailures` an toàn đa luồng. Không hỗ trợ `parallel="methods"`: browser mở trong `@BeforeClass` và page object nằm ở field của test class, nên các method cùng class không được chạy cùng lúc.
- `ExcelReader` đọc cố định `src/main/java/utilities/datadriventesting/testData.xlsx` (cần dependency `poi-ooxml`); gọi `switchToSheet` trước `getDataRowCount`/`getCellData`. Ô số điện thoại, mã... ghi dạng chữ (Text) để giữ số 0 đầu.
- Chưa có retry, đọc file config theo môi trường, kết nối DB: cần thì tự bổ sung vào `utilities/` hoặc `commons/`.
