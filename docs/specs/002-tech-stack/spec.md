# Spec: 002 — Trang Tech stack

- Trạng thái: Đang triển khai (code xong, còn test thủ công)
- Cập nhật gần nhất: CR-2 · 2026-12-27 16:10 · Model: Opus 5.6

## Mục tiêu
Trang `/tech-stack/` giới thiệu công nghệ của blog cho người yêu thích công nghệ, chủ yếu bằng sơ đồ và bảng.

## Phạm vi
- Bao gồm: công nghệ của website và cách làm ra nó (build, deploy, công cụ viết bài và vẽ sơ đồ); mục trên menu.
- Ngoài phạm vi: không phải bài viết, không hiện trong các danh sách bài và RSS.

## Yêu cầu và tiêu chí nghiệm thu
| Mã | Tiêu chí nghiệm thu | Phần | CR |
|---|---|---|---|
| AC-1 | Mục "Tech stack" nằm trên menu, sau To-Do List | FE | CR-1 |
| AC-2 | 5 sơ đồ vẽ bằng Archify, mỗi sơ đồ có link bản tương tác | FE | CR-1 |
| AC-3 | Bảng công nghệ khớp với mã nguồn và cấu hình | FE | CR-1 |
| AC-4 | Trang không nằm trong `site.posts`, RSS | FE | CR-1 |
| AC-5 | Không tràn ngang trên điện thoại; sơ đồ vuốt ngang được | FE | CR-1 |
| AC-6 | Mục "Cập nhật và bảo mật": thành phần cũ, mức rủi ro, việc nên làm tiếp; không liệt kê mã lỗ hổng | FE | CR-2 |

## Giả định
- Số bài, series, chủ đề, thẻ tự đếm lúc build. Phiên bản và dung lượng file ghi tay, cần sửa khi nâng cấp. Bảng "Thành phần nào đã cũ?" là ảnh chụp ngày 27/12/2026.

## Mockup
- Trạng thái: ✅ Đã duyệt 2026-12-27 15:45

![Máy tính](../../mockups/002-tech-stack-mockup-01.png)

[Mobile](../../mockups/002-tech-stack-mockup-01-mobile.png)
