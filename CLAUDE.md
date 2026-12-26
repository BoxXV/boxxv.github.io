# CLAUDE.md

## Giai đoạn dự án
- Giai đoạn: Đang phát triển   <!-- Đang phát triển | Maintain -->
- Cập nhật: 2026-11-13

## Viết bài mới
- Trước khi tạo hoặc sửa bài trong `_posts`, đọc `_docs/dinh-dang-bai-viet.md` và làm theo định dạng trong đó.
- Bài về tuyển dụng, việc làm, công việc: thêm `career: true` vào front matter (bài tự vào trang Career và tự gắn link từ khóa sang Categories/Tags, xem mục 11 của `_docs/dinh-dang-bai-viet.md`). Áp dụng cả khi sửa bài cũ.

## Đọc file nào, khi nào
| Khi | Đọc |
|---|---|
| Đầu mỗi phiên | `docs/PROGRESS.md` (việc dở, mục chờ chốt) |
| Tạo hoặc sửa bài trong `_posts` | `_docs/dinh-dang-bai-viet.md` |
| Sửa layout, include, CSS, cấu hình, thêm trang | `docs/ARCHITECTURE.md` và Plan liên quan trong `_plans/` |
| Viết tiếp hoặc cập nhật một series, vẽ sơ đồ Archify | File cùng chủ đề trong `docs/project-knowledge/` |
| Cần mẫu prompt | `docs/PROMPTS.md` |

`TODO.md` ở thư mục gốc là nội dung trang `/todo/` (công khai trên web), không phải nơi ghi việc nội bộ.

## Cách làm việc
- Hỏi rõ trước khi làm: mỗi lượt một câu, đánh số "Câu x/y". Việc nhiều bước thì nhắc lại "Yêu cầu theo cách hiểu của AI" (mục tiêu, yêu cầu, giả định, ngoài phạm vi) và chờ xác nhận.
- Không commit, không push. Người dùng tự làm; chỉ gợi ý commit message.
- Không quyết định thay người dùng các mục đang chờ chốt trong `docs/PROGRESS.md`.
- Sửa ít nhất, theo convention có sẵn, không format lại code. Lỗi thấy thêm thì ghi vào `docs/PROGRESS.md`, không tự sửa.
- Không thêm plugin ngoài whitelist của GitHub Pages, không thêm thư viện khi chưa hỏi.
- Chạy thử, build thử khi được. Phần nào chưa kiểm chứng thì nói rõ, cả trong bài viết.
- Giữ kiểu xuống dòng (CRLF hoặc LF) đang có của file khi sửa.
- Repo công khai: không ghi mật khẩu, token, thông tin riêng của gia đình hay công ty vào các file tài liệu.
- Plan một file lưu ở `_plans/YYYY-MM-DD-ten.md`. Tính năng mới dùng `docs/specs/NNN-ten/`, bug từ mức Trung bình dùng `docs/issues/NNN-ten/` (theo các skill).
- Cuối phiên: cập nhật `docs/PROGRESS.md`. Quyết định hay kinh nghiệm dùng lại được thì ghi vào repo, không chỉ để trong chat.
