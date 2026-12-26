# Archify → SVG cho blog boxxv.github.io

Bài: `_posts/2026-11-10-archify-code-to-interactive-architecture-diagrams.md` (20 sơ đồ, 10 loại × 2 tab: tab 1 ví dụ lĩnh vực khác, tab 2 WMS).

- Ảnh: `img/2026/archify/NN-<type>-<topic>.svg`; JSON nguồn: `img/2026/archify/json/`.
- Quy trình: viết JSON IR (meta.locale "vi" + meta.translations cho chú giải) → `archify finalize <type> x.json x.html --quality showcase` → mở HTML, phím E → `button[data-format="svg-light"]` (tự động bằng Playwright) → bỏ @font-face Cyrillic/Greek để giảm ~25KB/file (khối @font-face đứng sau comment `/* cyrillic */`, `/* greek */`... nên xoá theo comment).
- Cách nhanh hơn để xuất SVG: `node archify/bin/export-svg.mjs x.html x.svg light` (file đích phải chưa tồn tại).
- Tab trong bài: Bootstrap 3 `nav-tabs` + `tab-pane fade` (blog đã có jquery + bootstrap.min.js), HTML thuần, không dòng trống bên trong khối.
- Waterfall của Archify chỉ nhận đơn vị us/ms/s → mô hình SDLC Thác nước vẽ bằng Workflow bậc thang.
- Workflow giới hạn col 0–5; ERD domain phải là hình chữ nhật liền trong lưới.
- Archify không có loại "tháp" (pyramid): vẽ bằng Architecture đặt `pos` thủ công, mỗi tầng 1 boundary `region` (nhãn tầng), số node giảm dần lên đỉnh, không có connection; đổi tên chú giải qua `meta.legend.entries.<type>.label`, `icon: "none"` để bỏ biểu tượng kỹ thuật.
- Thư mục `~/.claude` trên máy Windows là vùng bảo vệ, phiên Cowork không mở được → clone `tt-a1i/archify` ở cloud (skill nằm ở `archify/archify/`, cần `npm install` trong đó) và chạy `node archify/archify/bin/archify.mjs` (Playwright có sẵn).
- Chụp xem trước SVG: chụp trực tiếp file .svg bị timeout (animation) → bọc trong `<img>` của 1 file HTML rồi chụp với `animations='disabled'`.
- Blog không có thư mục `docs/` → HTML tương tác để cùng thư mục với SVG trong `img/2026/<slug>/` và link từ bài.
- Permalink blog: `/:year/:month/:day/:title/` (link nội bộ có dấu `/` cuối, không `.html`).

## Các sơ đồ khác
- Bài `2026-11-10-claude-fable-5-2-and-mythos-5-2.md`: Tree "Phân công Model: Fable 5.2, Opus 5.5 và Sonnet 5.5" → `img/2026/claude-fable-5-2/model-routing-tree.{svg,json}` (688×1135, hiển thị max-width 688px).
- Bài `2026-11-27-thuc-don-tang-co-cho-nam-tap-gym-40-tuoi.md`: tháp dinh dưỡng 6 tầng (Architecture) → `img/2026/thap-dinh-duong-gym/thap-dinh-duong-gym.{svg,json}` (1228×830).
- Bài `2026-11-27-toi-da-pha-san-ai-hay-tu-kiem-tien-mua-tai-khoan-ai.md`: Architecture "AI tự nuôi mình" (layout auto, 7 node, 1 region) → `img/2026/ai-tu-nuoi-minh/ai-tu-nuoi-minh.{svg,json,html}` (1075×664).
