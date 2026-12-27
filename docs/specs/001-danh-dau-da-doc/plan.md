# Plan: 001 — Đánh dấu đã đọc

- Model lập Plan: Opus 5.6 · Trạng thái: Code xong, còn test thủ công
- Đồng bộ với spec: CR-1

## Thiết kế
- Giai đoạn dự án: Đang phát triển (theo CLAUDE.md). Chỉ có FE, không có API, không thêm thư viện hay plugin, không sửa Sass, không sửa bài viết.
- Một include `_includes/read-status.html` chứa cả `<style>` và `<script>`, nạp trong `_layouts/default.html`. Trang chỉ đặt thẻ trống `data-read-url` hoặc `data-read-post`, script tự điền. Tắt JS thì blog hiển thị như cũ.
- Dữ liệu: `localStorage["boxxv:read"] = { "<url bài>": true | ["<id heading>", ...] }`.
- Chữ của nút cạnh heading nằm trong CSS, vì mục lục lấy tiêu đề từ `textContent` của heading.

| File | Thay đổi |
|---|---|
| `_includes/read-status.html` | Mới |
| `_layouts/default.html` | Nạp include |
| `_layouts/post.html` | 2 thanh trạng thái, trước và sau `.post-content` |
| `index.html`, `archive.html`, `career.html`, `series.html`, `_includes/taxonomy.html` | Thẻ trạng thái cho mỗi bài |

## Tổng quan phân công Model
| Model | Số việc | Công sức (điểm) | Tỷ lệ công sức |
|---|---|---|---|
| SONNET | 2 | 3 | 38% |
| OPUS | 1 | 5 | 62% |

## Danh sách công việc
> Sonnet KHÔNG được triển khai các việc gắn nhãn [OPUS].

### Phần FE / UI
#### T1. Mockup `[SONNET]`
- **AC:** AC-1 đến AC-5 · **Công sức:** 1 · **Phụ thuộc:** —
- **Trạng thái:** ✅ Hoàn thành

#### T2. `_includes/read-status.html` và thanh đánh dấu trong bài `[OPUS]`
- **AC:** AC-1, AC-2, AC-3, AC-4, AC-6 · **Công sức:** 5 · **Phụ thuộc:** T1
- **Lý do cần Opus:** logic nhiều điều kiện giữa bài và mục, đồng bộ giữa các tab
- **Trạng thái:** ✅ Hoàn thành

#### T3. Thẻ trạng thái ở 6 trang danh sách `[SONNET]`
- **AC:** AC-5 · **Công sức:** 2 · **Phụ thuộc:** T2
- **Trạng thái:** ✅ Hoàn thành

## Phát hiện thêm (chưa sửa, cần xác nhận)
Không có.

## Rủi ro và rollback
- 12 bài cũ chỉ có đúng một heading H1: theo AC-4 thì các bài đó chỉ có một mục, dù bên dưới có nhiều H2.
- Rollback: xóa `_includes/read-status.html` và các thẻ `data-read-*`.

## Git (người dùng tự làm)
- Branch gợi ý: `feature/read-status`
- English: `Add read/unread status for posts and sections`
- Tiếng Việt: `Thêm đánh dấu đã đọc cho bài viết và từng mục`
