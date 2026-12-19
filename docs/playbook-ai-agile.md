# Playbook: đưa AI vào quy trình Agile của team

Một user story đi qua sprint như thế nào khi có Kiro: mỗi giai đoạn AI làm gì, dùng mục nào trong gallery, ra cái gì, ai duyệt, và số vòng được đếm thế nào. Steering `ai-sdlc-agile` đưa đúng quy trình này vào Kiro, nên Kiro tự gợi ý bước tiếp theo.

| Giai đoạn | AI làm gì | Mục trong gallery | Đầu ra | Cổng duyệt |
|---|---|---|---|---|
| Refinement | Tìm chỗ chưa rõ, viết yêu cầu và tiêu chí chấp nhận | `/ba-lam-ro-yeu-cau`, `/yeu-cau-tu-ticket`, `#ba-hoi-nghiep-vu` | requirements.md, AC đánh số dạng EARS | PO/BA duyệt, đạt DoR |
| Sprint planning | Chia task, phân tích ảnh hưởng | `/lead-chia-viec`, `#lead-phan-tich-anh-huong` | Task ≤ 1 ngày, đánh dấu Kiro hay người làm | Cả team |
| Design (item lớn, rủi ro) | Thiết kế theo chuẩn | Spec của Kiro, steering `java-spring`, `angular` | design.md | Tech lead |
| Implementation | Viết code và test, sửa lỗi | Spec/chat, `/viet-unit-test`, `/dev-sua-loi`, `/giai-thich-code`, hook test | Code, test tham chiếu mã AC | Build và test xanh |
| Review | Review độc lập trước người review | `/review-doc-lap` (phiên mới) | Danh sách phát hiện, kết luận | Tech lead duyệt MR |
| Testing | Test case, dữ liệu test, báo cáo lỗi | `/test-case-tu-yeu-cau`, `#qa-du-lieu-test`, `/qa-tai-hien-loi` | Test case truy vết tới AC | Mọi AC đạt |
| Done, retro | Chấm chất lượng, rút kinh nghiệm | `/do-chat-luong-ai`, `/viet-commit` | Scorecard trong MR | DoD |

## Tuyến theo loại việc
Khi bắt đầu một item, Kiro đề xuất tuyến và hỏi xác nhận:
- **Bug fix**: refinement ngắn (kỳ vọng và thực tế, cách tái hiện) → implementation (test hồi quy trước) → review → testing → done.
- **Story nhỏ** (một module, không chuyển tiền, không đổi schema hay bảo mật): bỏ design.
- **Story lớn hoặc rủi ro** (nhiều module, chuyển tiền, migration SQL, bảo mật, hành vi production): đủ các giai đoạn.

## Hồ sơ của mỗi item
Thư mục `docs/work/<mã ticket>/`, commit cùng code:
- `state.md`: tuyến, giai đoạn hiện tại, số vòng theo giai đoạn, ai duyệt và khi nào, lý do làm lại, quyết định. Chỉ ghi thêm, không sửa lịch sử.
- `questions.md`: câu hỏi làm rõ (đáp án chữ cái, có lựa chọn "Khác", ô `[Answer]:` ghi nguyên văn câu trả lời).
- `requirements.md`, `design.md`, `tasks.md`.

Khi tiếp tục một item ở phiên khác, Kiro đọc `state.md` để biết đang ở đâu; thiếu bằng chứng thì hỏi, không đoán.

## Cổng duyệt
Hết mỗi giai đoạn Kiro dừng và hỏi: "<Giai đoạn> đã xong. Bạn muốn làm gì tiếp?" với hai lựa chọn **Duyệt** và **Yêu cầu sửa**. Kiro không tự sang bước sau, không tự suy ra là đã duyệt; tên người duyệt và ngày được ghi vào `state.md`.

## Code cũ
Trước khi sửa một module, Kiro tìm bản tóm tắt trong `docs/knowledge/`. Chưa có thì giải thích module trước và đề nghị lưu lại (`docs/knowledge/<module>.md`); quy ước phát hiện được, sau khi người dùng xác nhận, ghi vào `docs/knowledge/conventions.md` để lần sau làm theo.

## Bổ sung vào Definition of Ready
- Tiêu chí chấp nhận đánh số, kiểm thử được, dạng EARS.
- Câu hỏi chặn từ refinement đã có trả lời.
- Đã biết cần dữ liệu test gì (chỉ dữ liệu giả).

## Bổ sung vào Definition of Done
- Build và test xanh; mỗi AC có ít nhất một test hoặc bước kiểm tra thủ công được ghi lại.
- Đã chạy `review-doc-lap` trong phiên riêng, phát hiện chặn merge đã xử lý; có người duyệt MR.
- Commit có code do AI viết kết thúc bằng `AI-Assisted: Kiro`.
- MR ghi số vòng theo giai đoạn và lý do làm lại (mẫu MR trong `repo-template`).
- Không làm yếu test, không có secret hay dữ liệu thật.

## Đếm vòng
Một vòng là một lần Kiro tạo hoặc sửa đầu ra, được kiểm tra, rồi phản hồi quay lại. Sau mỗi vòng Kiro ghi một dòng `Stage ... - round n`. Số vòng chính thức lấy từ git, GitLab và Jira, ghi vào mẫu MR cùng lý do làm lại; lý do lặp lại ở retrospective trở thành quy tắc steering mới, để item sau cần ít vòng hơn.

## Truy vết
Tên nhánh và commit có mã ticket (`feature/PRJ-123-...`, `PRJ-123: ...`) để nối commit, pipeline, số vòng và credit với đúng item. Cách đo chi tiết: [chi-so-chat-luong.md](chi-so-chat-luong.md).
