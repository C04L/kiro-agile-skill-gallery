## Ticket
<!-- Mã ticket, ví dụ PRJ-123. Tên nhánh và commit cũng phải có mã này. -->

## Thay đổi gì, vì sao

## AI hỗ trợ
- [ ] Có phần code do Kiro viết (các commit đó có dòng `AI-Assisted: Kiro`)
- [ ] Đã chạy `review-doc-lap` trong một phiên riêng, các phát hiện chặn merge đã xử lý

## Số vòng theo giai đoạn
<!-- Lấy từ docs/work/<mã ticket>/state.md. -->
<!-- Một vòng = AI tạo hoặc sửa → kiểm tra hoặc duyệt → phản hồi. -->
| Giai đoạn | Số vòng |
|---|---|
| Refinement | |
| Design (nếu có) | |
| Implementation (tới khi test xanh) | |
| Review | |
| Testing | |

## Lý do phải làm lại (đánh dấu tất cả lý do đã gặp)
- [ ] Yêu cầu thiếu hoặc chưa rõ
- [ ] Sai quy tắc nghiệp vụ
- [ ] Lỗi logic
- [ ] Vi phạm chuẩn hoặc quy ước
- [ ] Thiếu test hoặc test yếu
- [ ] Vấn đề bảo mật
- [ ] Vấn đề hiệu năng
- [ ] Môi trường hoặc công cụ

## Definition of Done
- [ ] Build và test xanh
- [ ] Mỗi tiêu chí chấp nhận (AC) có ít nhất một test hoặc một bước kiểm tra thủ công được ghi lại
- [ ] Không tắt, bỏ qua hay làm yếu test
- [ ] Không có secret hay dữ liệu thật
- [ ] Đã cập nhật tài liệu hoặc migration (nếu có)
