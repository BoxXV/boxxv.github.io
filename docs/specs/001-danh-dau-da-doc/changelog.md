# Changelog: 001 — Đánh dấu đã đọc

## CR-1 · 2026-12-27 15:21 · Model: Opus 5.6
- **Loại:** Tạo tính năng

### Prompt
```text
C:\Github\boxxv.github.io
thêm chức năng: Đánh dấu đã đọc:

* Đánh dấu cả bài là đã đọc
* Đánh dấu các mục đã đọc:
   * Bài có các thẻ H1, H2, H3 .v.v. thì chỉ đánh dấu các mục H1 này
   * Bài có các thẻ H2, H3, H4 .v.v. thì chỉ đánh dấu các mục H2 này
   * Bài có các thẻ #, ##, ### .v.v. thì chỉ đánh dấu các mục # này
   * Bài có các thẻ ##, ###, #### .v.v. thì chỉ đánh dấu các mục ## này
* Đánh dấu cả bài là chưa đọc
* Đánh dấu các mục là chưa đọc
* Danh sách bài cũng hiển thị trạng thái là đã đọc hay chưa
   * Danh sách ở trang home /
   * Danh sách ở trang Archive /archive/
   * Danh sách ở trang Career /career/
   * Danh sách ở trang Series /series/
   * Danh sách ở trang Categories /categories/
   * Danh sách ở trang Tags /tags/
```

### Câu hỏi làm rõ
| # | Câu hỏi | Trả lời của người dùng |
|---|---|---|
| 1 | Duyệt mockup và cách hiểu yêu cầu? | Duyệt, ghi code vào blog (2026-12-27 15:24) |

## Nhật ký triển khai
- 2026-12-27 15:24 — T2, T3 hoàn thành (Opus 5.6) · CR-1. File ghi vào repo giống hệt bản đã chạy thử.
- 2026-12-27 15:21 — T1 hoàn thành (Opus 5.6) · CR-1
