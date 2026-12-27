# Kiến trúc site Box XV

> Cập nhật: 2026-12-26. Đọc trước khi sửa layout, include, CSS, cấu hình hoặc thêm trang. Cách viết bài nằm ở `_docs/dinh-dang-bai-viet.md`, không lặp lại ở đây.

## Mục đích

Blog cá nhân tiếng Việt về lập trình, AI, tự động hóa, nghề nghiệp và đời sống: https://boxxv.github.io. Site tĩnh, không có backend, không có API, chưa có test framework.

## Công nghệ

| Phần | Dùng gì |
|---|---|
| Tạo site | Jekyll qua gem `github-pages` (chỉ plugin trong whitelist) |
| Deploy | Push lên `master` → `.github/workflows/jekyll.yml` (Ruby 3.3) → GitHub Pages |
| Giao diện | Theme Clean Blog, Bootstrap 3, jQuery, Font Awesome 4.3 |
| CSS | Sass trong `sass/`, biên dịch bằng Grunt và Dart Sass ra `css/`. Trang nạp `css/clean-blog.css`, không phải bản `.min` |
| Code và sơ đồ | Rouge, Prism; Mermaid 11.4.1 nạp từ jsDelivr trong `_includes/footer.html` khi bài có khối `mermaid` |
| Bình luận, thống kê | Disqus, Google Analytics (mã trong `_config.yml`) |

Màu chính `#1177cc`, chữ phụ `#666` (`sass/_variables.scss`). Font: Open Sans cho tiêu đề, Lora cho nội dung. Khung nội dung rộng tối đa 1400px từ màn hình 1200px.

## Thư mục

| Đường dẫn | Vai trò | Lên web? |
|---|---|---|
| `_posts/` | Bài viết (301 bài ngày 2026-12-26) | Có |
| `_layouts/`, `_includes/` | Khung trang và thành phần | Gián tiếp |
| `_data/navigation.yml` | Thứ tự menu, khớp theo `title` của trang | Gián tiếp |
| `_data/series.yml` | Mô tả từng series (tùy chọn) | Gián tiếp |
| `img/<năm>/` | Ảnh, SVG và JSON nguồn của sơ đồ | Có |
| `TODO.md` | Nội dung trang `/todo/` | Qua `todo.html` |
| `_docs/`, `_plans/` | Quy ước viết bài, Plan đã làm | Không, vì tên bắt đầu bằng `_` |
| `docs/` | Tài liệu bàn giao, prompt, specs, issues | Không, vì nằm trong `exclude` |
| `Claude outputs/` | File Claude xuất ra trước đây | Có (4 ảnh đã commit), phần còn lại bị `.gitignore` |

## Thành phần tự viết

| File | Làm gì | Bật bằng |
|---|---|---|
| `_includes/toc.html` | Mục lục cột trái, tô sáng khi cuộn; trên mobile là hộp thu gọn | Tự động khi đủ 3 heading; `toc: false`, `toc_h3: true` |
| `_includes/series-nav.html`, `series-pager.html` | Hộp "Phần x/y" bên phải, nút bài trước và sau trong series | `series`, `series_order` |
| `_includes/autolink.html` | Gắn link từ khóa sang Categories và Tags lúc hiển thị | `career: true` hoặc `autolink: true` |
| `_includes/compare.html` | So sánh 2 sản phẩm, không cần JS | Khối `compare:` trong front matter |
| `_includes/read-status.html` | Đánh dấu đã đọc cho bài, từng mục và các trang danh sách; lưu trong localStorage `boxxv:read` | Tự động; trang danh sách mới thì đặt `<span data-read-url="{{ post.url }}"></span>` cạnh mỗi bài |
| `_includes/taxonomy.html` | Danh sách Categories, Tags | Dùng ở `categories.html`, `tags.html` |
| `career.html` | Gom bài `career: true` theo năm | Tự động |
| `series.html` | Liệt kê mọi series | Tự động |
| `tech-stack.html` | Trang giới thiệu công nghệ; sơ đồ Archify ở `img/tech-stack/`. Nâng cấp công nghệ hay sửa quy trình build thì cập nhật bảng và sơ đồ ở đây | Số bài, series, chủ đề, thẻ tự đếm |
| `todo.html` | Bảng Doing, Plan, Finished từ `TODO.md` | `##` là cột, `###` là thẻ |

Lưới bài viết trong `_layouts/post.html` có 4 trường hợp: không có gì, chỉ mục lục, chỉ series, cả hai (3 cột). Sửa layout thì kiểm tra đủ 4 trường hợp ở 1366px, 1024px và 375px.

Convention code: thụt lề bằng tab, `<style>` và `<script>` viết ngay trong include, comment tiếng Việt trong `{% comment %}`. Nhờ vậy không phải chạy Grunt khi thêm include.

## Chạy và build

```bash
bundle install
bundle exec jekyll serve      # xem thử tại http://localhost:4000
npm install && npx grunt      # chỉ khi sửa Sass hoặc JS gốc; xem các task trong Gruntfile.js
```

Khi Claude build trong môi trường cloud:

- Cài bằng `apt-get update && apt-get install -y jekyll` (bản 4.3, không phải bản của `github-pages`); RubyGems thường bị chặn. Kết quả chỉ gần đúng, nên người dùng vẫn cần chạy `bundle exec jekyll serve` hoặc xem GitHub Actions.
- Đặt `LANG=C.UTF-8 LC_ALL=C.UTF-8`, nếu không sẽ lỗi tiếng Việt.
- Dùng bản sao và ghi đè `plugins` để bỏ gem không cài được, như `jemoji`. Không sửa `_config.yml` thật.
- Chụp màn hình bằng Playwright, chặn hoặc giả lập các request ra ngoài.

## Lỗi hay gặp

- **Slug tiếng Việt:** anchor dùng `slugify: 'latin'` ("Tiếng Nhật" → `ti-ng-nh-t`). Không tự viết tay; lấy từ site đã build.
- **Liquid:** không dùng filter trong ngoặc bên trong tham số; `assign` ra biến trước. Tên thẻ có thể là số (`2024`), nên ép chuỗi bằng `append: ''`.
- **Code có `{{ }}` hoặc `{% %}` trong bài:** bọc bằng `raw`.
- **Khối code:** không viết `title="..."` sau tên ngôn ngữ. Không dùng `- [ ]` trong bài.
- **HTML thô trong heading** (như `<header>`) làm vỡ lưới; bọc trong backtick.
- **Mermaid:** nhãn không bắt đầu bằng "1. " (viết "Bước 1: "); ngắt dòng dài bằng `<br>`; sơ đồ ngang quá 4 node thì chia `subgraph`.
- **Menu:** thêm trang mới thì khai báo `title` của trang trong `_data/navigation.yml`.
- **`future: true`:** bài ghi ngày tương lai hiện trên web ngay khi push.
- **Xuống dòng:** trong Git là LF, trên máy Windows nhiều file là CRLF. Ghi sai kiểu làm `git diff` báo đổi cả file.
- **SVG từ Archify:** xem `docs/project-knowledge/archify-svg-pipeline.md`.
