# Định dạng bài viết trong `_posts`

> File này dành cho AI (và người) khi viết bài mới cho blog **Box XV** (https://boxxv.github.io). Đọc hết trước khi tạo bài. Quy ước được rút ra từ 278 bài hiện có, ưu tiên cách làm của các bài năm 2026.
>
> Cập nhật: 2026-12-11

## 1. Tổng quan site

- Jekyll, build bằng GitHub Actions, gem `github-pages` → **không thêm plugin ngoài whitelist**.
- Markdown: `kramdown` với `input: GFM`; tô màu code: `rouge`.
- Permalink: `/:year/:month/:day/:title/` (ví dụ `/2026/12/11/forward-deployed-engineer-lam-gi/`).
- `future: true`: bài có ngày giờ trong tương lai vẫn hiển thị.
- Plugin có sẵn: `jekyll-feed`, `jekyll-sitemap`, `jekyll-redirect-from`, `jekyll-paginate`, `jekyll-seo-tag`, `jemoji`.
- Thư mục bắt đầu bằng `_` (như `_docs`, `_plans`) không được xuất bản.

## 2. Tên file

```
_posts/YYYY-MM-DD-slug-khong-dau.md
```

- Ngày trong tên file trùng với `date` trong front matter.
- Slug: chữ thường, tiếng Việt **bỏ dấu**, nối bằng `-`, không ký tự đặc biệt. Ví dụ: `2026-11-27-thuc-don-tang-co-cho-nam-tap-gym-40-tuoi.md`.
- Bài thuộc series: chèn số phần vào slug, ví dụ `2026-11-15-tu-huan-luyen-ai-nho-3-ocr.md`.
- Ghi file UTF-8, xuống dòng LF.

## 3. Front matter

### Mẫu chuẩn (bài thường)

```yaml
---
layout: post
categories: ["Trí tuệ nhân tạo & Dữ liệu"]
title: "Forward Deployed Engineer làm gì?"
subtitle: "Một câu tóm ý chính của bài, dài hơn tiêu đề"
date: 2026-12-11 14:00:00 +0700
image: "img/2026/ten-anh-bia.png"
toc_h3: true
tags:
- AI
- FDE
- Nghề nghiệp
---
```

### Mẫu bài thuộc series

```yaml
---
layout: post
categories: ["Trí tuệ nhân tạo & Dữ liệu"]
title: "Tự huấn luyện mô hình AI nhỏ (3): Nhận diện ký tự quang học (OCR) tiếng Việt"
subtitle: "Fine-tune mô hình thị giác ngôn ngữ bằng LoRA và huấn luyện từ đầu Transformer OCR"
date: 2026-11-15 08:20:00 +0700
tags:
- AI
- OCR
series: "Tự huấn luyện mô hình AI nhỏ"
series_order: 3
---
```

### Ý nghĩa từng trường

| Trường | Bắt buộc | Quy ước |
|---|---|---|
| `layout` | Có | Luôn là `post` |
| `categories` | Có | Mảng **một** phần tử, lấy đúng tên trong danh sách mục 4, viết dạng `["Tên"]` |
| `title` | Có | Đặt trong ngoặc kép. Bài series: `"Tên series (n): Tiêu đề phần"` |
| `subtitle` | Nên có | Một câu, đặt trong ngoặc kép, bổ sung cho tiêu đề (không lặp lại tiêu đề) |
| `date` | Có | `YYYY-MM-DD HH:MM:SS +0700` (giờ Việt Nam) |
| `image` | Tùy chọn | Ảnh bìa, đường dẫn tương đối **không có `/` đầu**: `"img/2026/ten-anh.png"` |
| `tags` | Nên có | Danh sách YAML dạng `- Tag`, thường 5–8 tag (xem mục 5) |
| `series` | Khi thuộc series | Tên series, phải khớp **chính xác** với khóa trong `_data/series.yml` |
| `series_order` | Khi có `series` | Số thứ tự trong series (1, 2, 3...) |
| `toc_h3` | Tùy chọn | `true` để mục lục hiện cả H3 (mặc định chỉ H2) |
| `toc` | Tùy chọn | `false` để tắt mục lục của bài |
| `modified` | Tùy chọn | Ngày sửa bài, khi cập nhật nội dung đáng kể |
| `author`, `description`, `timestamp` | Không dùng | Chỉ có ở bài cũ, không thêm vào bài mới |

## 4. Danh sách categories

Chỉ dùng một trong các giá trị sau (viết đúng từng ký tự, kể cả dấu `&`):

| Category | Chủ đề |
|---|---|
| `Web & Frontend` | HTML, CSS, JS, framework web |
| `Đời sống & Tản mạn` | Đời sống, kế hoạch năm, gia đình, sức khỏe |
| `Trí tuệ nhân tạo & Dữ liệu` | AI, LLM, ML, dữ liệu |
| `DevOps & Hạ tầng` | Server, deploy, CI/CD, cloud |
| `Kiến trúc & Kiểm thử` | Kiến trúc phần mềm, API, testing |
| `Python & Django` | Python, Django |
| `Sách & Review` | Review sách, sản phẩm |
| `Kinh doanh & Kiếm tiền` | Kinh doanh, thu nhập |
| `Công cụ & Tổng hợp` | Công cụ, phần mềm, tổng hợp link |
| `Cơ sở dữ liệu` | SQL, NoSQL |
| `C# & .NET` | C#, .NET |
| `Tự động hóa công nghiệp` | PLC, robot, tự động hóa |
| `Sự nghiệp & Phỏng vấn` | CV, phỏng vấn, nghề nghiệp |
| `Android & Java` | Android, Java |
| `Tiếng Nhật` | Học tiếng Nhật |

Không tự tạo category mới nếu người dùng không yêu cầu.

## 5. Tags

- Viết hoa chữ đầu hoặc giữ nguyên tên riêng / viết tắt: `AI`, `AI Agent`, `Fine-tuning`, `Kỹ năng viết`.
- Trộn tiếng Việt và tiếng Anh tự nhiên, theo cách người đọc hay tìm kiếm.
- Tag rộng đứng trước (`AI`), tag cụ thể đứng sau (`VietOCR`, `Unsloth`).
- Dùng lại tag đã có nếu cùng nghĩa (kiểm tra bằng `grep -h "^- " _posts/*.md | sort | uniq -c`).

## 6. Series

Các series hiện có: `API & Tích hợp`, `Android Cookbook Review`, `HTML5 Video Player`, `Hướng nghiệp`, `Học tiếng Nhật sơ cấp`, `Phỏng vấn IT`, `Triển khai React & Node.js`, `Tự huấn luyện mô hình AI nhỏ`, `Viết tốt hơn`, `Website tài liệu kỹ thuật cho doanh nghiệp`, `Year Plans`.

- Series mới: thêm khóa mô tả vào `_data/series.yml`:

  ```yaml
  "Tên series":
    description: "Một câu mô tả series."
  ```

- Layout tự hiện sidebar "Phần x/y" và nút Bài trước / Bài sau, **không cần** tự viết điều hướng.
- Đoạn mở đầu bài series thường nói rõ "Bài n của series" và dẫn link về bài 1 hoặc bài liên quan.

## 7. Cấu trúc nội dung bài

Thứ tự thường gặp ở các bài năm 2026:

1. **Đoạn mở đầu dạng blockquote** (`> ...`), 2–4 câu: bài nói về gì, dành cho ai, phạm vi/giới hạn (ví dụ "Code là khung cốt lõi, chưa chạy kiểm chứng"). Có thể đặt ảnh bìa ngay trước đoạn này.
2. **Các phần chính bằng H2** (`## `). Không dùng H1 (`# `) trong thân bài vì tiêu đề đã là H1.
3. **H3** (`### `) cho mục con; bài nhiều H3 quan trọng thì bật `toc_h3: true`. H4 dùng rất hạn chế.
4. **Phần cuối**: `## Nguồn tham khảo` (dạng phổ biến nhất) với danh sách link `- [Tiêu đề – Tên trang](URL)`. Bài không có nguồn thì kết bằng phần tóm tắt hoặc việc cần làm tiếp.

Mục lục tự động hiện khi bài có từ 3 heading H2 trở lên → **không viết mục lục tay**.

## 8. Văn phong

- Viết tiếng Việt có dấu, câu ngắn, đi thẳng vào ý, giọng trung tính, xưng "tôi" ở bài cá nhân, không xưng hô ở bài kỹ thuật.
- Giải thích thuật ngữ tiếng Anh lần đầu xuất hiện: **Forward Deployed Engineer (FDE)**, tiếng Việt kèm thuật ngữ gốc trong ngoặc khi cần.
- In đậm từ khóa chính, không in đậm cả câu dài.
- Ưu tiên **bảng** cho so sánh, lộ trình, lịch trình; **danh sách có số** cho các bước; **danh sách gạch đầu dòng** cho ý song song.
- Nêu rõ giới hạn và mức độ chắc chắn (số liệu lấy từ đâu, chưa kiểm chứng phần nào).
- Không chép nguyên văn đoạn dài từ nguồn tham khảo; viết lại bằng lời của mình và dẫn nguồn ở cuối bài.

## 9. Ảnh

- Lưu ảnh trong `img/<năm>/`, bài nhiều ảnh dùng thư mục con: `img/2026/thap-dinh-duong-gym/`.
- Tên file ảnh mới: chữ thường, không dấu, nối `-` (tránh dấu cách và ký tự đặc biệt).
- Chèn ảnh Markdown, đường dẫn bắt đầu bằng `/` và có title:

  ```markdown
  ![Mô tả ảnh](/img/2026/ten-anh.png "Mô tả ảnh")
  ```

- Ảnh SVG (sơ đồ) cần full chiều rộng thì dùng HTML:

  ```html
  <img src="/img/2026/archify/01-architecture-rag.svg" alt="Mô tả" title="Tiêu đề sơ đồ" style="width:100%">
  ```

## 10. Code, sơ đồ, Liquid

- Code block luôn ghi ngôn ngữ: ` ```bash `, ` ```python `, ` ```csharp `, ` ```json `, ` ```yaml `, ` ```powershell `, ` ```bat `; nội dung thuần chữ thì ` ```text `.
- Sơ đồ dùng ` ```mermaid ` (site đã hỗ trợ).
- Nội dung có `{{ ... }}` hoặc `{% ... %}` (GitHub Actions, template...) phải bọc trong `{% raw %}` ... `{% endraw %}` để Liquid không xử lý.
- Link sang bài khác trong blog: dùng `{% post_url YYYY-MM-DD-slug %}` (Jekyll báo lỗi khi build nếu bài không tồn tại), hoặc đường dẫn permalink `/YYYY/MM/DD/slug/`.
- Link trang series: `{{ site.baseurl }}/series/#slug-series`.

## 11. Checklist trước khi lưu bài

- [ ] Tên file `YYYY-MM-DD-slug.md`, slug không dấu, trùng ngày với `date`.
- [ ] Front matter có `layout`, `categories` (đúng danh sách), `title`, `subtitle`, `date` (+0700), `tags`.
- [ ] Bài series: có `series` khớp `_data/series.yml` và `series_order`.
- [ ] Mở đầu bằng blockquote tóm tắt; thân bài dùng H2/H3, không có H1, không có mục lục tay.
- [ ] Code block có ngôn ngữ; `{{ }}` / `{% %}` đã bọc `raw`.
- [ ] Ảnh nằm trong `img/<năm>/`, link ảnh bắt đầu bằng `/`.
- [ ] Có `## Nguồn tham khảo` nếu bài dựa trên tài liệu bên ngoài.
- [ ] File UTF-8, xuống dòng LF.
