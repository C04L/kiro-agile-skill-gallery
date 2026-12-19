# Kiro Agile skill gallery

Bộ steering và skill cho [Kiro](https://kiro.dev) giúp một đội phát triển phần mềm dùng AI theo cùng một cách, trong quy trình Agile. Bộ này trả lời ba câu hỏi:

1. **Đưa AI vào quy trình phát triển thế nào?** Mỗi giai đoạn của một user story (làm rõ yêu cầu, lập kế hoạch, thiết kế, viết code, review, kiểm thử, hoàn thành) có skill tương ứng, đầu ra rõ ràng và cổng duyệt của người.
2. **Đo chất lượng phần AI làm ra bằng gì?** Mỗi item khi xong có một scorecard: phần code do AI viết, số vòng làm lại, độ phủ tiêu chí chấp nhận, dấu hiệu lỗi thường gặp của code AI.
3. **Bao nhiêu vòng thì xong một đầu vào?** "Vòng" được định nghĩa và đếm theo từng giai đoạn, ghi vào hồ sơ của item.

Nội dung skill và steering viết bằng tiếng Anh (ít token hơn, agent làm theo ổn định hơn). Kiro trả lời theo ngôn ngữ người dùng; mô tả skill có từ khóa tiếng Việt để Kiro tự chọn đúng skill khi được hỏi bằng tiếng Việt. Tài liệu cho người dùng viết bằng tiếng Việt.

Giải thích bằng ngôn ngữ đời thường cho người không chuyên: [docs/giai-thich-de-hieu.pdf](docs/giai-thich-de-hieu.pdf).

## Cấu trúc

```
files/
  steering/
    security.md                 always   bảo mật dữ liệu, secrets, lệnh cần cho phép, không làm yếu kiểm soát, code an toàn
    ai-sdlc-agile.md            auto     quy trình Agile có AI: tuyến theo loại việc, cổng duyệt cứng, hồ sơ item, câu hỏi, code cũ, đếm vòng, DoR/DoD
    java-spring.md              auto     chuẩn kỹ thuật Java/Spring Boot
    angular.md                  auto     chuẩn kỹ thuật Angular/TypeScript
    ba-hoi-nghiep-vu.md         manual   chế độ hỏi đáp nghiệp vụ cho BA (#ba-hoi-nghiep-vu)
    lead-phan-tich-anh-huong.md manual   chế độ chỉ phân tích, chưa sửa code
    dev-tai-lieu-api.md         manual   khuôn mẫu tài liệu API
    qa-du-lieu-test.md          manual   quy tắc dữ liệu test giả
  skills/<tên>/SKILL.md         12 skill, gọi bằng /tên hoặc Kiro tự chọn theo mô tả
repo-template/                  mẫu copy vào từng repo
  .gitlab/merge_request_templates/Default.md   số vòng theo giai đoạn, lý do làm lại, Definition of Done
  .kiro/settings/mcp.json       Jira, Confluence, GitLab: mẫu, đang tắt, không có token
  .kiro/hooks/chay-test-khi-xong.json          chạy test khi agent báo xong: mẫu, đang tắt
docs/
  giai-thich-de-hieu.pdf        giải thích cho người không chuyên
  playbook-ai-agile.md          một user story đi qua sprint với Kiro
  chi-so-chat-luong.md          chỉ số chất lượng và cách đếm vòng
  danh-muc.md                   việc gì dùng mục nào, Vibe hay Spec, model nào
  loopforge-sang-kiro.md        đối chiếu quy trình LoopForge với Kiro
```

## Skills

| Giai đoạn | Skill | Việc |
|---|---|---|
| Refinement | `ba-lam-ro-yeu-cau` | Liệt kê câu hỏi cần hỏi lại, ghi vào file câu hỏi có ô trả lời |
| Refinement | `yeu-cau-tu-ticket` | Viết yêu cầu: user story, tiêu chí chấp nhận EARS đánh số, yêu cầu phi chức năng |
| Planning | `lead-chia-viec` | Chia việc ≤ 1 ngày, phụ thuộc, rủi ro, việc nào Kiro làm |
| Implementation | `giai-thich-code` | Giải thích code cũ, lưu bản tóm tắt để dùng lại |
| Implementation | `viet-unit-test` | Viết test có mã tiêu chí chấp nhận, chạy thật, báo kết quả thật |
| Implementation | `dev-sua-loi` | Tìm nguyên nhân gốc, test tái hiện trước, sửa nhỏ nhất |
| Review | `review-doc-lap` | Review độc lập trong phiên mới: đọc ra ngoài diff, chạy test, chứng minh từng phát hiện |
| Testing | `test-case-tu-yeu-cau` | Test case theo phân vùng, giá trị biên, bảng quyết định, chuyển trạng thái |
| Testing | `qa-tai-hien-loi` | Báo cáo lỗi tái hiện được, mức độ có định nghĩa |
| Done | `viet-commit` | Commit message theo quy ước, đánh dấu `AI-Assisted: Kiro` |
| Done | `do-chat-luong-ai` | Scorecard chất lượng cho một nhánh hoặc merge request |
| Dùng chung | `tom-tat-tai-lieu` | Tóm tắt có dẫn nguồn |

## Cài đặt

- **Cho một repo:** copy `files/steering/*` vào `.kiro/steering/` và `files/skills/*` vào `.kiro/skills/` của repo. Copy nội dung `repo-template/` vào gốc repo nếu cần mẫu MR, MCP và hook.
- **Cho cả tổ chức:** upload `files/steering` và `files/skills` lên mục Files trong Kiro Enterprise Management để mọi người dùng trong profile tự nhận.
- Chỉnh `security.md`, `java-spring.md`, `angular.md` theo chuẩn riêng của tổ chức; khi tổ chức có quy định riêng, quy định đó được ưu tiên.

## Đã thử và chưa thử

- Đã thử bằng Kiro CLI 3.12 trên một project Spring Boot 4 mẫu: steering tự nạp đúng, skill tự chọn khi hỏi tiếng Việt, review tìm được lỗi cài sẵn, cổng duyệt dừng đúng, hồ sơ item được đọc lại ở phiên mới.
- Chưa thử đầy đủ trên Kiro IDE và qua mục Files của Enterprise Management. Tên trigger hook `Stop` và tên biến môi trường của hai gói MCP mẫu cần kiểm tra lại theo tài liệu hiện hành.

## Lưu ý

Steering chỉ là chỉ dẫn cho agent; agent có thể không làm theo hoàn toàn. Số vòng chính thức nên lấy từ lịch sử git của `docs/work/<ticket>/state.md`, pipeline CI và lượt review, không chỉ từ số agent tự báo.
