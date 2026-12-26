# Hiện trạng và việc còn lại

> Cập nhật: 2026-12-26. Đọc đầu mỗi phiên, sửa cuối mỗi phiên. Danh sách này gom từ repo, tài liệu Project và các chat cũ đọc được. AI không tự chọn thay cho các mục chờ chốt.

## Đã có

- 301 bài, 15 series, các trang Archive, Career, Series, Categories, Tags, To-Do List.
- Tính năng tự viết: series, mục lục, Career và tự gắn link, bảng so sánh, bảng To-Do (xem `docs/ARCHITECTURE.md`).
- Việc gần nhất (22–26/12/2026): chọn framework JavaScript và series cùng tên; series Lộ trình 2027 (10 bài); so sánh xe đạp gấp; định dạng dữ liệu cho AI; Claude 3D Builds; quyền riêng tư Claude Team và Enterprise; phân bổ giới hạn Claude Team.

## Chưa commit (lúc 2026-12-26)

| File | Thay đổi |
|---|---|
| `.gitignore` | Bỏ dòng `package-lock.json`, thêm `/Claude outputs` và `/img/2026/phan_tich_kinh_te_AI_2026_2036`. File đang lẫn CRLF và LF, nên có công cụ báo diff cả file |
| `_posts/2026-11-27-thuc-don-tang-co-cho-nam-tap-gym-40-tuoi.md` | Thêm `toc_h3: true` |
| `CLAUDE.md`, `_config.yml`, `docs/` | Tài liệu bàn giao; `_config.yml` chỉ thêm `docs` vào `exclude` |

Ngoài ra còn 1 commit trên máy chưa push (`ccc0f9f`).

## Chờ bạn chốt

| # | Mục | Nguồn |
|---|---|---|
| C1 | `_data/series.yml` chưa có mô tả cho "Tự huấn luyện mô hình AI nhỏ" và "Website tài liệu kỹ thuật cho doanh nghiệp". Có thêm không? | Đối chiếu 26/12 |
| C2 | Mục 6 của `_docs/dinh-dang-bai-viet.md` thiếu 3 series: hai series FPT IS và "Lộ trình cho lập trình viên 2027". Có cập nhật không? | Đối chiếu 26/12 |
| C3 | `_docs/dinh-dang-bai-viet.md` ghi "xuống dòng LF", còn file trên máy đa số là CRLF. Có thống nhất bằng `.gitattributes` hoặc `core.autocrlf` không? | Chat framework JavaScript |
| C4 | Heading chứa thẻ HTML thô trong `2019-10-15-front-end-interview-questions.md` làm vỡ lưới. Có sửa bằng backtick không? | `_plans/2026-11-27-toc.md` |
| C5 | Khoảng 40 bài cũ có mục lục viết tay, trùng với mục lục tự động. Xóa dần, đặt `toc: false`, hay để nguyên? | `_plans/2026-11-27-toc.md` |
| C6 | Font Awesome 4.3 tải từ `maxcdn.bootstrapcdn.com`. Có đổi CDN không? | `_plans/2026-11-13-series.md` |
| C7 | `2023-01-10-testing-best-practices.md` ghi ngược Functional và Non Functional Testing. Có sửa không? | Series Lộ trình 2027 |
| C8 | Series JavaScript Framework: có thêm bài full-stack React, Express, MongoDB, Docker làm phần 11 không? Có lập series riêng cho nhóm bài viết thư viện JavaScript không? | Chat framework JavaScript |
| C9 | `2026-12-13-fpt-is-tuyen-thuc-tap-sinh-dev-fullstack.md` dùng ảnh bằng URL tuyệt đối và có 7 ảnh; các bài sau dùng đường dẫn `/img/job/` và đa số có 11 ảnh. Có thống nhất không? | Đối chiếu 26/12 |
| C10 | `2026-12-24-loai-du-lieu-than-thien-voi-ai.md`: giữ hay bỏ các bảng tự đo số token, mục TOON và ví dụ thư mục WCS/WMS? | Chat định dạng dữ liệu |
| C11 | Dự án có dùng `docs/TODO.md` theo skill `model-routing-plan` không? Hiện việc còn lại nằm ở file này | Skill |
| C12 | Hai mục chỉ có trên máy, không có trên GitHub: `img/2026/phan_tich_kinh_te_AI_2026_2036` (3 file, kèm bản `.zip` 3,1 MB) và 2 bản nháp trong `Claude outputs/`. Giữ, chép đi hay bỏ? | Đối chiếu 26/12 |

## Chưa kiểm thử

- 13 mục trong `_plans/2026-11-13-series.md` và 14 mục trong `_plans/2026-11-27-toc.md` đều đang "Chưa test". Một phần đã lỗi thời: cột Pending nay là Plan, menu có thêm Career.
- `2026-12-26-phan-bo-gioi-han-su-dung-claude-team.md`: xem bảng 5 cột trên điện thoại và thử công cụ tính trên trang thật.
- `2026-12-26-quyen-rieng-tu-claude-team-enterprise.md`: thử link ở mục 4 của "Nên làm gì", xem bảng 7 phương án trên điện thoại. Prompt mẫu trong bài chưa chạy thử.

## Cần kiểm chứng khi cập nhật bài

- Series AI nhỏ và Lộ trình 2027: xem phần cuối của file tương ứng trong `docs/project-knowledge/`.
- `2026-12-22-lua-chon-framework-javascript-phu-hop.md`: số liệu Stack Overflow 2026 lấy qua trang tổng hợp trung gian; chưa có ảnh bìa.
- `2026-12-25-claude-3d-builds.md`: viết theo tài liệu, chưa dùng thử; một phần dữ liệu Zoo, Meshy, Tinkercad từ bên thứ ba.
- `2026-12-26-quyen-rieng-tu-claude-team-enterprise.md`: tài liệu của Anthropic chưa thống nhất về file tải lên trong bản xuất.
- `2026-12-26-phan-bo-gioi-han-su-dung-claude-team.md`: số liệu là giả định; có nhắc khuyến mãi 2x kết thúc 04/01/2027.
- `2026-12-11-forward-deployed-engineer-lam-gi.md`: hai link LinkedIn không đọc được, chưa có số liệu lương Việt Nam.

## Ý tưởng bài tiếp theo

Danh sách "Tìm hiểu 2027" (1), (2), (3) và Year Plans nằm trong `TODO.md`. Bài Year Plans cần cập nhật % Đạt và Trạng thái mỗi tối chủ nhật.

## Quyết định đã chốt (ngoài các file khác)

- Career nhận diện bằng `career: true`, không tạo category "Career". Link từ khóa gắn tự động lúc hiển thị, mặc định chỉ cho bài Career.
- Trang `/todo/`: Doing bên trái, Plan ở giữa, Finished bên phải từ 1200px; màn hẹp thì xếp dọc.
- Mỗi bài chỉ thuộc một series.
- Bài tuyển dụng FPT IS: lấy bài mới nhất cùng series làm mẫu, giữ khối liên hệ, slider ảnh trong `img/job`; tin gốc tiếng Anh thì có nút chuyển sang tiếng Việt (`lang-en`, `lang-vi`). Chỗ sai hoặc bị cắt trong tin gốc thì sửa hợp lý và báo lại.
- Bài kỹ thuật: ưu tiên nguồn chính thức và mới nhất, ghi rõ phần chưa kiểm chứng.
- Tài liệu bàn giao nằm ở `docs/` và không xuất bản lên web (26/12/2026).
