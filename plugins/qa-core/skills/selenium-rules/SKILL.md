---
name: selenium-rules
description: Quy tắc riêng cho Selenium WebDriver (Java): chiến lược wait (cấm Thread.sleep và chờ cố định, dùng hàm wait trong BasePage), quản lý driver khi chạy song song. Dùng khi viết, sửa hoặc debug test Selenium.
---

# Quy tắc riêng Selenium WebDriver — Java

## 1. Wait
- Cấm `Thread.sleep()` trong mọi trường hợp, và mọi cách chờ cố định thời gian.
- Dùng explicit wait qua các hàm wait có sẵn trong `BasePage` (`waitForElementVisible`, `waitForElementClickable`, `waitForElementInvisible`...). Thiếu hàm thì bổ sung vào `BasePage`, không viết `WebDriverWait` rải rác trong page object.
- Không trộn implicit wait với explicit wait.

## 2. Driver
- Chạy song song: giữ driver trong `ThreadLocal<WebDriver>`.
