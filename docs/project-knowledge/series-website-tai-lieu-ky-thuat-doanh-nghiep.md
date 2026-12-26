# Series "Website tài liệu kỹ thuật cho doanh nghiệp" (2 bài, 2026-11-15)

File trong `_posts/` của repo boxxv.github.io:

1. `2026-11-15-website-tai-lieu-ky-thuat-doanh-nghiep-1-tong-quan.md`: yêu cầu, bố cục ba cột, technical stack, bảng công cụ (Docusaurus, VitePress, Starlight, MkDocs/Zensical, Hugo, wiki động), triển khai nội bộ, 8 cách triển khai online xếp theo độ dễ và độ kín source, lưu ý.
2. `2026-11-15-website-tai-lieu-ky-thuat-doanh-nghiep-2-docusaurus-aapanel.md`: từng bước Docusaurus 3.10.2 + aaPanel (Nginx) + HTTP Basic Auth, ghi chú cPanel, CI tùy chọn, bản nội bộ.

Front matter: `categories: ["DevOps & Hạ tầng"]`, `series: "Website tài liệu kỹ thuật cho doanh nghiệp"`, `series_order: 1..2`.

## Quyết định đã chốt với tác giả

- Người viết tài liệu: dev, Markdown + Git (web tĩnh, không phải wiki).
- Đăng nhập online: vài tài khoản dùng chung (Basic Auth).
- Server chính: aaPanel trên VPS với Nginx; cPanel chỉ ghi chú khác biệt.
- Cách được chọn: build tại máy, chỉ chép thư mục `build/` lên server (server không giữ source).

## Đã kiểm chứng và chưa kiểm chứng

- Đã chạy thử: cấu hình Docusaurus, wrapper cột phải (`src/theme/TOC`), build, cấu hình Nginx Basic Auth.
- Phát hiện khi thử: đặt `auth_basic` trong `location /` làm lọt file ảnh và JS vì các `location` regex mặc định của aaPanel được ưu tiên; phải đặt ở cấp `server` và tắt cho `/.well-known/acme-challenge/`.
- Chưa chạy thử: thao tác trên giao diện aaPanel và cPanel thật, lệnh tạo user `deploy`, workflow GitHub Actions.

## Quy ước Jekyll cần nhớ khi viết bài có code

- Không dùng `title="..."` sau tên ngôn ngữ ở rào code (kramdown không hiểu); ghi tên file ở dòng phía trên.
- Bọc `{% raw %}...{% endraw %}` quanh code có `{{ }}` (ví dụ GitHub Actions).
- Không dùng danh sách checkbox `- [ ]`.
