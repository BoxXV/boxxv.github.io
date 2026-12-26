# Series "Lộ trình cho lập trình viên 2027" (blog boxxv.github.io)

Tạo ngày 2026-12-22 (bài 1–9, đã push ở commit `9298dfb`), thêm bài 10 ngày 2026-12-23. 10 bài trong `_posts/`, ngày đăng 01/01 đến 10/01/2027, 08:00 +0700. Front matter: `categories: ["Sự nghiệp & Phỏng vấn"]`, `career: true`, `toc_h3: true`, `series_order` 1 đến 10. Mô tả series đã thêm vào `_data/series.yml`.

| # | Slug (sau ngày) | Thời lượng lộ trình |
|---|---|---|
| 1 | `lo-trinh-lap-trinh-vien-2027-1-forward-deployed-engineer` | 28–34 tuần; có bảng so sánh 10 hướng và nền chung (anchor `#mười-hướng-trong-series-chọn-hướng-nào`, bài 9 dẫn tới) |
| 2 | `...-2-software-solution-architect` | 40 tuần |
| 3 | `...-3-iot` | 30 tuần |
| 4 | `...-4-tu-dong-hoa-cong-nghiep` | 34 tuần |
| 5 | `...-5-ai-engineer` | 30 tuần |
| 6 | `...-6-data-engineer` | 32 tuần |
| 7 | `...-7-devops` | 34 tuần |
| 8 | `...-8-mlops-platform-engineer` | 30 tuần (Platform 19, MLOps 24), cần nền DevOps |
| 9 | `...-9-cybersecurity` | 36 tuần |
| 10 | `...-10-testing` | 30 tuần, chuyên đề cân bằng tải thêm 4 tuần, nhánh SDET thêm 12 tuần; khoảng 8.600 từ |

## Quyết định đã chốt với người dùng
- Mỗi hướng một bài riêng trong 1 series (ban đầu là 1 bài), viết rất chi tiết.
- Bài 10 (Testing) có ba đích: dev tự test tốt; dev hướng dẫn và giám sát AI viết test; nhánh SDET. Có giai đoạn Security Testing riêng. Code ví dụ C#, TypeScript, Java. Dẫn link sang 5 bài testing cũ, không sửa các bài đó.
- Bài 10 có phần riêng "Kiểm thử cân bằng tải (load balancing)", thêm ngày 2026-12-23: kiến thức, lộ trình 4 tuần, test tự động, test thủ công, Prompt mẫu, `SKILL.md` tên `load-balancing-test`. Nằm trong bài 10, không tách thành bài 11.
- Người đọc: đã đi làm lập trình từ khoảng 1 năm, học 8–10 giờ/tuần.
- 5 repo GitHub người dùng đưa chỉ là ví dụ, được thay bằng nguồn tốt hơn.

## Khuôn mỗi bài
Blockquote → bối cảnh nghề → "Bạn đã có gì, còn thiếu gì" → tổng quan (Mermaid + bảng giai đoạn) → giai đoạn chi tiết (kiến thức, dự án, "qua giai đoạn khi") → 12 tuần đầu → chứng chỉ (nếu có) → sai lầm thường gặp → nguồn tham khảo.

## Nguồn đã đánh giá
- Giữ làm nguồn chính: amitshekhariitbhu (FDE), milanm (DevOps).
- Chỉ dùng làm khung vì dừng cập nhật năm 2022: mahmoodfathy/IoT-Roadmap, vvsevolodovich/solution-architect-roadmap.
- Thay hoặc bổ sung: microsoft/IoT-For-Beginners, m3y54m/Embedded-Engineering-Roadmap, jassics/security-study-plan, DataTalksClub (data, MLOps), cncf/curriculum, OWASP Top 10:2025 và LLM Top 10 2026.
- roadmap.sh không có lộ trình cho IoT và tự động hóa công nghiệp.

## Đã kiểm chứng và chưa kiểm chứng
- Đã chạy: MQTT (paho 2.2), OPC UA (asyncua 3.0), nạp dữ liệu DuckDB 2.0, khung eval, MLflow 3.19, PSI, test phân quyền FastAPI; YAML Deployment kiểm theo lược đồ Kubernetes 1.37.
- Bài 10, đã chạy: Vitest, fast-check 5, Playwright, JUnit 5.10, Stryker (bộ test yếu 43%, bộ tốt 100%, cùng độ phủ 100%).
- Phần cân bằng tải (bài 10), đã chạy trên NGINX 1.30.9 với ba máy chủ giả: 8 test tự động, 8 lỗi cấu hình cài sẵn đều bị bắt, 8 ca thủ công (TC8 không đạt vì `whoami` không rút khách), k6 2.4. Chưa chạy: Docker Compose (chỉ kiểm tra cú pháp), workflow CI. Skill mới kiểm tra định dạng, chưa đo chất lượng kết quả.
- Chưa chạy: Structured Text (bài 4), workflow GitHub Actions (bài 7), Testcontainers C# và C# qua trình chạy test xUnit (bài 10). Đã ghi rõ trong bài.
- Build thử bằng Jekyll 4.3 (không phải bản github-pages), 11 sơ đồ Mermaid 11.4.1 render đúng.

## Cần xem lại khi cập nhật
- Lương: số liệu khảo sát năm 2025 (TopCV, ITviec). ITviec dự kiến ra báo cáo 2026–2027 đầu năm 2027.
- Mốc 2027: 01/03 và 01/09 (chuyển tiếp Luật Trí tuệ nhân tạo), 11/06 (Security+ SY0-701 ngừng thi), 11/12 (Cyber Resilience Act).
- Mermaid: node dài quá khoảng 24 ký tự một dòng bị ngắt giữa từ, nên tự thêm `<br>`; sơ đồ LR quá 4 node bị thu nhỏ, nên chia thành hai subgraph; nhãn bắt đầu bằng "1. " hiện "Unsupported markdown: list", nên viết "Bước 1: ".
- Bài cũ `2023-01-10-testing-best-practices` ghi ngược tên Functional và Non Functional Testing, chưa sửa (ngoài phạm vi).
