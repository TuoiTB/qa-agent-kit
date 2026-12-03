# qa-agent-kit — Hướng dẫn sử dụng

Bộ rule QA automation đóng gói thành **plugin Claude Code**. Cài một lần là mọi dự án trên máy đều dùng được. Cài được trên nhiều máy và với bất kỳ tài khoản Claude nào.

- Repo: https://github.com/TuoiTB/qa-agent-kit (private)
- Marketplace: `qa-agent-kit` · Plugin: `qa-core`

## 1. Có gì trong plugin

| Skill | Nội dung | Gọi tay |
|---|---|---|
| `automation-rules` | Quy tắc chung Java + Selenium + TestNG: POM 3 lớp, test data, assertion (`verifyTrue`), tính độc lập, đặt tên và convention code Java, chất lượng code, file | `/qa-core:automation-rules` |
| `locator-strategy` | Thứ tự ưu tiên locator, các kiểu bị cấm, cách xác minh, cách ghi vào `pageUI` | `/qa-core:locator-strategy` |
| `selenium-rules` | Wait (cấm `Thread.sleep`), driver khi chạy song song | `/qa-core:selenium-rules` |
| `java-selenium-framework` | Framework 3 lớp hoạt động thế nào, mẫu code pageUI / page object / test, các bước áp cho site mới, cách chạy và xem report | `/qa-core:java-selenium-framework` |

Chi phí token (theo `claude plugin details qa-core@qa-agent-kit`):
- Luôn tốn khoảng **540 token mỗi phiên**, chỉ cho tên và mô tả của 4 skill.
- Nội dung skill chỉ được nạp khi dùng: `java-selenium-framework` khoảng 2,6k, `automation-rules` khoảng 2,4k, `locator-strategy` khoảng 770, `selenium-rules` khoảng 250 token.

## 2. Cài đặt trên máy mới

Yêu cầu: Claude Code đã đăng nhập, git đăng nhập được GitHub bằng tài khoản `TuoiTB` (vì repo private).

Trong Claude Code:

```
/plugin marketplace add TuoiTB/qa-agent-kit
/plugin install qa-core@qa-agent-kit
```

Hoặc trong terminal:

```
claude plugin marketplace add TuoiTB/qa-agent-kit
claude plugin install qa-core@qa-agent-kit
```

Sau đó **mở phiên Claude Code mới** để nạp skill.

Kiểm tra:
- Gõ `/plugin` để thấy `qa-core@qa-agent-kit` đang bật.
- Gõ `/` để thấy 3 lệnh `qa-core:...`.

Máy dùng proxy công ty: nếu lệnh `marketplace add` báo không kết nối được GitHub, cấu hình proxy cho git trước, ví dụ:

```
git config --global http.proxy http://<proxy-host>:<port>
```

Chỉ cài cho một dự án (không cài cho cả máy): chạy trong thư mục dự án

```
claude plugin install qa-core@qa-agent-kit --scope project
```

## 3. Sử dụng

- **Tự động:** khi bạn nhờ Claude viết, sửa hoặc review code Selenium, locator hay page object, Claude tự nạp skill phù hợp dựa vào mô tả.
- **Gọi tay:** muốn chắc chắn Claude áp rule thì gõ lệnh trước khi giao việc, ví dụ `/qa-core:automation-rules`, rồi nhờ "viết test login theo rule".
- **Review code theo rule:** "review `LoginTest.java` theo `qa-core:automation-rules` và `qa-core:locator-strategy`".

## 4. Sửa rule hoặc thêm rule mới

Mỗi rule là một thư mục trong `plugins/qa-core/skills/`, bên trong có file `SKILL.md`:

```markdown
---
name: ten-rule-moi
description: Rule này nói về gì và Claude dùng khi nào. Viết rõ để Claude tự nạp đúng lúc.
---

# Tiêu đề

Nội dung rule...
```

- `name`: chữ thường, số, dấu gạch ngang; trùng với tên thư mục.
- `description`: quan trọng nhất. Claude chỉ đọc dòng này để quyết định có nạp rule hay không.

Sau khi sửa:

1. Kiểm tra: `claude plugin validate .` (chạy trong thư mục repo).
2. Tăng `version` ở **cả hai** file `plugins/qa-core/.claude-plugin/plugin.json` và `.claude-plugin/marketplace.json`, ví dụ `1.0.0` lên `1.1.0`.
3. Commit và push:
   ```
   git add -A
   git commit -m "Mô tả thay đổi"
   git push
   ```

## 5. Cập nhật trên các máy đã cài

```
claude plugin marketplace update qa-agent-kit
claude plugin update qa-core@qa-agent-kit
```

Sau đó mở phiên Claude Code mới.

Riêng máy gốc (cài từ thư mục local `D:\CLAUDE_WORK\qa-agent-kit`): plugin đọc thẳng từ thư mục này, sửa file là có hiệu lực ở phiên mới.

## 6. Tắt hoặc gỡ

| Việc | Lệnh |
|---|---|
| Tắt tạm thời | `claude plugin disable qa-core@qa-agent-kit` |
| Bật lại | `claude plugin enable qa-core@qa-agent-kit` |
| Gỡ plugin | `claude plugin uninstall qa-core@qa-agent-kit` |
| Gỡ marketplace | `claude plugin marketplace remove qa-agent-kit` |

Có thể làm tất cả qua giao diện: gõ `/plugin` trong Claude Code.

## 7. Cấu trúc repo

```
qa-agent-kit/
  .claude-plugin/marketplace.json        ← khai báo marketplace và danh sách plugin
  plugins/qa-core/
    .claude-plugin/plugin.json           ← tên, version, mô tả plugin
    skills/automation-rules/SKILL.md
    skills/locator-strategy/SKILL.md
    skills/selenium-rules/SKILL.md
  README.md                              ← file này
```

## 8. Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| Không thấy lệnh `qa-core:...` | Mở phiên Claude Code mới; kiểm tra `/plugin` xem plugin có đang bật không |
| `marketplace add` báo lỗi quyền hoặc 404 | Repo private: máy chưa đăng nhập GitHub đúng tài khoản `TuoiTB` |
| `marketplace add` báo không kết nối được | Thiếu proxy cho git (xem mục 2) |
| Sửa rule nhưng máy khác chưa nhận | Chưa tăng `version` hoặc chưa chạy lệnh cập nhật ở mục 5 |
| Claude không tự áp rule | Viết `description` rõ hơn, hoặc gọi tay bằng `/qa-core:<tên>` |
