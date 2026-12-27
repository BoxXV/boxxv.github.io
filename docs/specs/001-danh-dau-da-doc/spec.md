# Spec: 001 — Đánh dấu đã đọc

- Trạng thái: Đang triển khai (code xong, còn test thủ công)
- Cập nhật gần nhất: CR-1 · 2026-12-27 15:21 · Model: Opus 5.6

## Mục tiêu
Người đọc đánh dấu được cả bài hoặc từng mục là đã đọc / chưa đọc, và nhìn danh sách bài là biết bài nào đã đọc.

## Phạm vi
- Bao gồm: trang bài viết và 6 trang danh sách (Home, Archive, Career, Series, Categories, Tags).
- Ngoài phạm vi: đồng bộ giữa các thiết bị, tự đánh dấu khi cuộn hết bài, trạng thái trong hộp series và mục lục, trang Search.

## Yêu cầu và tiêu chí nghiệm thu
| Mã | Tiêu chí nghiệm thu | Phần | CR |
|---|---|---|---|
| AC-1 | Đánh dấu cả bài là đã đọc: bài và mọi mục thành đã đọc | FE | CR-1 |
| AC-2 | Đánh dấu cả bài là chưa đọc: bài và mọi mục thành chưa đọc | FE | CR-1 |
| AC-3 | Mỗi mục có nút đổi qua lại giữa đã đọc và chưa đọc | FE | CR-1 |
| AC-4 | Mục là heading cấp cao nhất có trong nội dung bài: có H1 (`#`) thì chỉ H1, không có H1 thì chỉ H2 (`##`), tương tự với cấp thấp hơn | FE | CR-1 |
| AC-5 | 6 trang danh sách hiện trạng thái đã đọc / chưa đọc của từng bài | FE | CR-1 |
| AC-6 | Tải lại trang, mở tab khác hoặc bấm Back thì trạng thái vẫn đúng | FE | CR-1 |

## Giả định
- Trạng thái lưu trong trình duyệt của từng người đọc (localStorage), vì site tĩnh không có backend. Đổi máy, đổi trình duyệt hoặc xóa dữ liệu duyệt web thì mất.
- Đọc hết các mục thì cả bài tự thành đã đọc. Bỏ đánh dấu một mục thì cả bài về chưa đọc, các mục khác giữ nguyên.
- Tiêu đề bài do layout tạo không tính là một mục. Heading "Mục lục" và "Table of Contents" bị bỏ qua, dùng chung `toc.skip_titles` trong `_config.yml`.
- Bài không có heading thì chỉ có nút cho cả bài.
- Danh sách chỉ có hai trạng thái; bài đọc dở vẫn là chưa đọc.
- Trạng thái gắn với URL bài và `id` heading: đổi ngày, đổi tên file bài hoặc sửa tiêu đề mục thì phải đánh dấu lại.

## Mockup

- Trạng thái: ✅ Đã duyệt 2026-12-27 15:24
- Thư mục: `docs/mockups/`

### M1. Trang bài viết (sửa)
- Thay đổi: thanh trạng thái ở đầu và cuối nội dung, nút cạnh tiêu đề từng mục

![M1](../../mockups/001-danh-dau-da-doc-mockup-01-bai-viet.png)

[Xem mockup chi tiết (HTML)](../../mockups/001-danh-dau-da-doc-mockup-01-bai-viet.html) · [Mobile](../../mockups/001-danh-dau-da-doc-mockup-01-bai-viet-mobile.png)

### M2. Trang danh sách (sửa)
- Thay đổi: icon trước mỗi bài; trang Home hiện icon kèm chữ sau thời gian đọc

![M2](../../mockups/001-danh-dau-da-doc-mockup-02-danh-sach.png)
![M2 Home](../../mockups/001-danh-dau-da-doc-mockup-02-danh-sach-home.png)
