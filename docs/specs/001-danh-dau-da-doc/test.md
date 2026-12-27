# Test: 001 — Đánh dấu đã đọc

- Đồng bộ với spec: CR-1

## Test tự động
- Dự án chưa có test framework, không tự thêm.
- 2026-12-27 15:21, chạy thử trong bản sao trên cloud (Jekyll 4 và Playwright, không phải gem `github-pages`): Pass toàn bộ AC-1 đến AC-6; số thẻ trạng thái khớp số bài ở cả 6 trang; 4 kiểu lưới bài viết ở 1366, 1024 và 375px không tràn; localStorage bị chặn thì nút vẫn bấm được. Không kiểm được Mermaid vì cloud chặn jsDelivr.

## Checklist test thủ công

### FE / UI

Lần test gần nhất: chưa test

| # | Mục kiểm thử | Kết quả | Thời gian | Ghi chú |
|---|---|---|---|---|
| FE-1 | Bấm "Đánh dấu cả bài là đã đọc" → mọi mục và cả hai thanh thành Đã đọc (AC-1) | ⬜ Chưa test | | |
| FE-2 | Bấm "Đánh dấu cả bài là chưa đọc" → mọi mục về Chưa đọc (AC-2) | ⬜ Chưa test | | |
| FE-3 | Bấm nút cạnh một mục hai lần → Đã đọc rồi về Chưa đọc, số đếm trên thanh đổi theo (AC-3) | ⬜ Chưa test | | |
| FE-4 | Bài có H1 (vd. "Thiết kế cơ sở dữ liệu Music Web App") → chỉ H1 có nút (AC-4) | ⬜ Chưa test | | |
| FE-5 | Bài "Công ty Không Người" → chỉ H2 có nút, H3 không có (AC-4) | ⬜ Chưa test | | |
| FE-6 | Đánh dấu một bài thuộc series và có `career: true` → cả 6 trang danh sách hiện Đã đọc (AC-5) | ⬜ Chưa test | | |
| FE-7 | Tải lại trang, bấm Back về danh sách → trạng thái vẫn đúng (AC-6) | ⬜ Chưa test | | |
| FE-8 | Bài có sơ đồ Mermaid và mục lục → sơ đồ và mục lục vẫn như cũ (AC-3) | ⬜ Chưa test | | |
| FE-9 | Xem trên điện thoại → thanh và nút không tràn màn hình (AC-1, AC-3) | ⬜ Chưa test | | |
