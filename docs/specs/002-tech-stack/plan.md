# Plan: 002 — Trang Tech stack

- Model lập Plan: Opus 5.6 · Trạng thái: Code xong, còn test thủ công
- Đồng bộ với spec: CR-1

## Thiết kế
Chỉ có FE, không thêm thư viện hay plugin, không sửa Sass và layout. Trang dùng layout `page`, CSS viết ngay trong trang.

| File | Thay đổi |
|---|---|
| `tech-stack.html` | Mới |
| `img/tech-stack/` | Mới: 5 sơ đồ, mỗi sơ đồ gồm `.json` (nguồn), `.svg` (nhúng), `.html` (tương tác) |
| `_data/navigation.yml` | Thêm mục "Tech stack" |

## Rủi ro và rollback
- Màn hình 992–1199px: menu dài thêm một dòng.
- Trang không được chứa mã emoji dạng chữ, vì jemoji sẽ làm hỏng đường dẫn JS (lỗi có sẵn, ghi trong `TODO.md`).
- Rollback: xóa trang, thư mục ảnh và dòng trong `_data/navigation.yml`.

## Git (người dùng tự làm)
- English: `Add Tech stack page`
- Tiếng Việt: `Thêm trang Tech stack`
