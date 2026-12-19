# Mẫu cấu hình cho từng repo (không phân phối qua policy Files)

Mục Files của Enterprise Management chỉ phân phối steering, skills và powers. Hooks và cấu hình MCP phải nằm trong repo, nên tách ra đây. Copy thư mục `.kiro/` này vào gốc repo qua merge request.

## `.kiro/settings/mcp.json`
- Hai server đều đang `"disabled": true`. Chỉ bật khi tổ chức cấp token và bộ phận an toàn thông tin duyệt chính gói server MCP được dùng.
- `mcp-atlassian` (Jira, Confluence) và `@zereight/mcp-gitlab` là gói mã nguồn mở bên thứ ba, chọn làm mẫu. Kiểm tra lại tên biến môi trường theo tài liệu của gói trước khi bật, và cách lấy gói qua kho thư viện nội bộ nếu máy không ra internet.
- Không ghi token vào file. Token đặt trong biến môi trường của người dùng; Kiro chỉ mở rộng `${VAR}` với biến đã được duyệt.
- Để chế độ chỉ đọc khi mới bắt đầu.
- Nếu policy của tổ chức giới hạn danh sách MCP, chỉ các server trong danh sách mới chạy được.

## `.kiro/hooks/chay-test-khi-xong.json`
- Trigger `Stop`: chạy khi agent báo xong. Hai hook đang `"enabled": false`; bật hook hợp với repo (Java hoặc Angular).
- Đây là mẫu khởi đầu; hooks chính thức (lint, unit test, quét secret) nên được bổ sung theo chuẩn của team.
- Lệnh chạy trên máy người dùng. Mặc định cho Windows: `mvnw.cmd -q test` (repo cần có Maven wrapper; nếu không, đổi thành `mvn -q test`). Trên Linux/macOS dùng `./mvnw -q test`. Repo Angular: kiểm tra script `test` trong `package.json` (Karma hay Vitest) và cờ chạy một lần tương ứng.
- Thư viện phải lấy được từ kho nội bộ (Maven repository, npm registry nội bộ).
