# Đo chất lượng AI làm ra và số vòng cho mỗi đầu vào

Một **đầu vào** là một backlog item (user story hoặc ticket lỗi). Một **vòng** là một lần Kiro tạo hoặc sửa đầu ra, được kiểm tra (tự động hoặc người duyệt), rồi phản hồi quay lại. Vòng được đếm theo từng giai đoạn của một đầu vào.

Mọi chỉ số tách phần có AI và phần không có AI bằng dòng `AI-Assisted: Kiro` trong commit, và so với số liệu trước khi dùng AI (lấy từ Jira, Git, hệ thống quản lý lỗi, SonarQube).

## Số vòng

| Giai đoạn | Một vòng là | Nguồn dữ liệu |
|---|---|---|
| Refinement | AI viết yêu cầu → BA/PO góp ý → AI sửa | Số lần sửa file yêu cầu trong git, số lượt góp ý trên Jira, ghi chú trong merge request |
| Design | AI thiết kế → tech lead góp ý → sửa | Số lần sửa design.md, ghi chú trong merge request |
| Implementation | AI sửa code → build/test đỏ → sửa | Số lần pipeline GitLab chạy trên MR trước khi xanh; dòng `Stage ... round` trong hội thoại |
| Review | Phát hiện → sửa → review lại | Số lượt review trên MR |
| Testing | QA báo lỗi → sửa → test lại | Số lỗi QA gắn với ticket |

Số vòng được đo, không bị giới hạn. Mỗi lần phải làm lại đều ghi lý do; số vòng và lý do được tổng hợp ở các mốc báo cáo định kỳ để thấy giai đoạn nào tốn nhiều vòng nhất và vì sao.

## Chỉ số chất lượng

| Nhóm | Chỉ số | Cách tính | Nguồn |
|---|---|---|---|
| Yêu cầu | Tỷ lệ tiêu chí kiểm thử được | Số AC dạng EARS có giá trị cụ thể / tổng AC | requirements.md, review của BA |
| Yêu cầu | Câu hỏi phát sinh giữa sprint | Số câu hỏi nghiệp vụ mới sau khi item đạt DoR | Jira |
| Code | Tỷ lệ xanh ngay lần đầu | Số MR có pipeline đầu tiên xanh / tổng MR | GitLab CI |
| Code | Số vòng tới khi xanh | Trung bình số pipeline chạy trước khi xanh | GitLab CI |
| Code | Phát hiện review theo mức độ | Số phát hiện chặn merge / nên sửa, trên mỗi MR | `review-doc-lap`, review trên MR |
| Code | Code AI bị sửa khi review | Dòng trong commit AI bị thay đổi bởi commit sau review / dòng AI viết | Git |
| Code | Chất lượng tĩnh | Lỗi và code smell mới trên code mới | SonarQube |
| Test | Độ phủ trên code mới | Theo cấu hình hiện có của repo | JaCoCo / công cụ của repo |
| Test | Độ phủ tiêu chí chấp nhận | Số AC có test tham chiếu / tổng AC | `do-chat-luong-ai` |
| Kết quả | Lỗi lọt xuống UAT/production | Số lỗi gắn với item sau khi Done | Hệ thống quản lý lỗi |
| Kết quả | Thời gian hoàn thành | Từ lúc item vào sprint tới Done | Jira |
| Chi phí | Credit cho mỗi item | Credit của người làm trong thời gian làm item (ước tính, vì báo cáo Kiro tính theo người) | Báo cáo sử dụng của Kiro |
| Học hỏi | Lý do làm lại | Phân bố theo 8 nhóm lý do ghi trong merge request | Merge request |

## Ai thu, khi nào
- Mỗi item khi Done: người làm chạy `do-chat-luong-ai`, dán scorecard vào MR.
- Mỗi sprint review: tổng hợp số vòng, tỷ lệ xanh lần đầu, phát hiện review, lỗi lọt.
- Mỗi retrospective: 3 lý do làm lại nhiều nhất → quy tắc steering hoặc bước skill mới.
- Mỗi mốc báo cáo định kỳ: so với số liệu trước khi dùng AI; theo dõi số vòng trung bình mỗi giai đoạn qua các mốc.

## Giới hạn của cách đo
- Dòng `AI-Assisted` đánh dấu commit, không đánh dấu từng dòng code.
- Credit cho mỗi item là ước tính.
- Số vòng trong hội thoại do agent tự đếm và có thể sai; số liệu chính thức lấy từ lịch sử git của `docs/work/<ticket>/state.md`, pipeline GitLab và lượt review trên MR.
