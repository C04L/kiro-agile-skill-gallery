# Danh mục skill và steering

Mọi thứ dưới đây đã có sẵn trong Kiro của bạn, được quản trị viên phân phối tự động. Bạn không phải cài gì.

- **Skill**: gõ `/` trong chat, chọn tên skill. Kiro cũng tự dùng skill khi câu hỏi của bạn khớp với mô tả.
- **Chế độ và khuôn mẫu** (`#tên`): gõ `#` rồi chọn tên. Áp dụng cho các câu hỏi tiếp theo trong cuộc trò chuyện, tới khi bạn nói dừng.
- **Bảo mật và chuẩn code**: tự áp dụng, không cần gọi.

## Việc gì dùng gì

| Vai trò | Bạn muốn | Dùng | Phiên | Model nên chọn |
|---|---|---|---|---|
| Dev | Hiểu một module, một luồng code cũ | `/giai-thich-code` | Vibe | Auto |
| Dev | Viết unit test cho class đang mở | `/viet-unit-test` | Vibe | Sonnet |
| Dev | Sửa lỗi từ log, stack trace | `/dev-sua-loi` | Vibe | Auto |
| Dev | Viết tài liệu API theo khuôn mẫu chung | `#dev-tai-lieu-api` | Vibe | Haiku / Auto |
| Mọi người | Viết commit message | `/viet-commit` | Vibe | Haiku |
| Mọi người | Tóm tắt tài liệu dài | `/tom-tat-tai-lieu` | Vibe | Haiku |
| BA | Biến ticket thành yêu cầu, tiêu chí chấp nhận | `/yeu-cau-tu-ticket` | Spec | Sonnet |
| BA | Tìm chỗ chưa rõ trong yêu cầu | `/ba-lam-ro-yeu-cau` | Vibe | Auto |
| BA | Chế độ hỏi đáp nghiệp vụ: hỏi nhiều câu về cách code xử lý nghiệp vụ | `#ba-hoi-nghiep-vu` | Vibe | Auto |
| QA | Viết test case từ yêu cầu | `/test-case-tu-yeu-cau` | Vibe | Auto |
| QA | Quy tắc dữ liệu test giả cho cả phiên | `#qa-du-lieu-test` | Vibe | Haiku |
| QA | Viết báo cáo lỗi | `/qa-tai-hien-loi` | Vibe | Haiku |
| Lead | Review thay đổi trước khi merge | `/review-doc-lap` (phiên mới) | Vibe | Opus, hoặc model khác với model đã viết code |
| Lead | Chế độ chỉ phân tích ảnh hưởng, chưa viết code | `#lead-phan-tich-anh-huong` | Vibe | Opus |
| Lead | Chấm chất lượng một item: phần AI viết, số vòng, test, độ phủ AC | `/do-chat-luong-ai` | Vibe | Auto |
| Lead | Chia yêu cầu thành việc | `/lead-chia-viec` | Vibe | Sonnet |

## Đi theo quy trình
Hỏi Kiro "tôi bắt đầu làm story PRJ-123, bước tiếp theo là gì" để Kiro dẫn theo quy trình Agile (refinement → planning → design → implementation → review → testing → done). Sau mỗi lượt, Kiro ghi một dòng `Stage ... - round n`. Kiro tạo hồ sơ `docs/work/<mã ticket>/` (trạng thái, câu hỏi, yêu cầu, thiết kế), dừng ở cuối mỗi giai đoạn để bạn duyệt, và đọc lại hồ sơ khi bạn tiếp tục ở phiên khác. Chi tiết: [playbook-ai-agile.md](playbook-ai-agile.md).

## Vibe hay Spec?

- **Vibe (chat thường)**: việc nhỏ, làm xong trong một lần hỏi đáp. Ví dụ giải thích code, viết test, sửa lỗi nhỏ.
- **Spec**: việc lớn hoặc rủi ro: tính năng mới, thay đổi nhiều module, migration SQL, bảo mật, thay đổi lên production. Spec đi qua requirements → design → tasks, có người duyệt ở mỗi bước.

## Chọn model: vì sao không nên luôn chọn model mạnh nhất

Credit của mỗi người có giới hạn. Hết credit thì phải chờ, không dùng tiếp được.

| Model | Credit so với Auto | Dùng cho |
|---|---|---|
| Haiku | Thấp nhất | Tóm tắt, commit message, dữ liệu test, sửa nhỏ |
| Auto | 1x (mặc định) | Phần lớn việc hằng ngày |
| Sonnet | 1,3x | Viết spec, viết code và test cần suy luận |
| Opus | 2x | Review khó, phân tích ảnh hưởng, việc nhiều bước |

Quy tắc đơn giản: bắt đầu bằng model ghi trong bảng. Chỉ đổi lên model mạnh hơn khi kết quả thật sự chưa đủ.

## Nhớ
- Không dán dữ liệu khách hàng thật, mật khẩu, token vào chat.
- Kiro không tự `git push`; bạn tự commit và push.
- Code do Kiro viết vẫn phải được review trước khi merge.
- Cần hỗ trợ: hỏi champion của bạn trước, sau đó tới đội hỗ trợ.
