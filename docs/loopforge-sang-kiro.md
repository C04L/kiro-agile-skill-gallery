# Quy trình LoopForge của bạn trong Kiro

Dành cho lead đang dùng LoopForge. Trang này trả lời câu hỏi: quy trình nhiều bước có cổng duyệt bạn đã dựng còn giữ được khi chuyển sang Kiro không?

Câu trả lời ngắn: phần lớn giữ được, nhưng theo cách khác. LoopForge điều phối nhiều agent theo một đồ thị. Kiro cho một agent đi qua các bước của spec, mỗi bước có người duyệt. Phần review và test được thêm bằng skill và hook.

## Đối chiếu từng bước

| Bước trong LOOP | Trong Kiro | Ai duyệt |
|---|---|---|
| Requirement, Clarify | Phiên **Spec**: Kiro viết `requirements.md`, tiêu chí chấp nhận dạng EARS. Có thể bắt đầu từ skill `/yeu-cau-tu-ticket`. | BA hoặc lead duyệt trước khi sang bước sau |
| Design | Spec: `design.md` (kiến trúc, dữ liệu, API, xử lý lỗi). Prompt `#lead-phan-tich-anh-huong` để xem ảnh hưởng trước. | Tech lead |
| Implement | Spec: `tasks.md`, agent làm từng task; người dùng chọn chạy từng task hay nhiều task. | Người dùng theo dõi từng task |
| Review (agent review riêng) | Skill `/review-doc-lap` chạy trong **một phiên mới**, model Opus, không dùng chung phiên với người viết code. | Lead đọc danh sách phát hiện |
| Test (Script node: build, test, lint) | Hook trigger `Stop` chạy test khi agent báo xong (mẫu trong `repo-template`). Pipeline GitLab giữ nguyên vai trò cổng cuối. | Tự động |
| Human gate | Bước duyệt giữa requirements, design và tasks của spec. | Người được chỉ định ở từng bước |
| Accept | Người nghiệm thu theo tiêu chí chấp nhận trong `requirements.md`; skill `/test-case-tu-yeu-cau` sinh test case để nghiệm thu. | QA, BA |
| Delivery (mở PR) | Người dùng tự commit (skill `/viet-commit` soạn message) và tự push, mở merge request. Policy chặn agent chạy `git push`. | Quy trình merge request hiện có |

Việc nhỏ (giải thích code, viết test cho một class, sửa lỗi nhỏ) không cần đi qua spec: làm trong phiên chat thường (Vibe).

## Những gì Kiro không làm như LoopForge

Nói thẳng để không ai bất ngờ:

- **Không điều phối nhiều agent theo đồ thị.** Không có node, sub-LOOP hay rẽ nhánh có điều kiện như LoopForge.
- **Không tự quay lại bước trước khi một kiểm tra trượt.** Hook test báo đỏ thì agent và người dùng xử lý tiếp trong phiên, không có vòng lặp tự động gửi về Implement.
- **Không chạy trong Docker sandbox riêng cho mỗi lần chạy.** Kiro chạy trên máy người dùng, trong sandbox cục bộ theo policy của tổ chức.
- **Không chạy Kiro bên trong LoopForge.** Danh sách executor của LoopForge (Codex, Claude Code, Cursor CLI, CodeBuddy…) hiện không có Kiro.

## Đổi lại, Kiro có

- Quản trị tập trung: policy, giới hạn credit, nhật ký và báo cáo sử dụng do tổ chức giữ.
- Steering, skills dùng chung cho mọi người qua policy, không ai phải tự cấu hình.
- Dấu vết từ yêu cầu tới code nằm trong repo (`requirements.md`, `design.md`, `tasks.md`), review được như code.
