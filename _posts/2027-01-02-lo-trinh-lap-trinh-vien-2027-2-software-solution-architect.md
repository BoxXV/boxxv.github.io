---
layout: post
categories: ["Sự nghiệp & Phỏng vấn"]
title: "Lộ trình cho lập trình viên 2027: Software Solution Architect"
subtitle: "Học cách ra quyết định có đánh đổi, viết ra được và bảo vệ được, thay vì học thêm một danh sách công nghệ"
date: 2027-01-02 08:00:00 +0700
toc_h3: true
career: true
tags:
- Lộ trình
- roadmap
- Solution Architect
- Kiến trúc phần mềm
- Microservices
- Architecture
- Nghề nghiệp
series: "Lộ trình cho lập trình viên 2027"
series_order: 2
---

> Bài 2 của series, dành cho lập trình viên đã có vài năm kinh nghiệm và bắt đầu được hỏi "nên thiết kế thế nào". Solution Architect (SA) không phải là lập trình viên biết nhiều công nghệ hơn, mà là người **chịu trách nhiệm cho các quyết định khó đảo ngược**. Lộ trình dưới đây xoay quanh năng lực đó. Số tuần tính theo 8–10 giờ học mỗi tuần và chỉ là ước lượng.

## Solution Architect đứng ở đâu

Chữ "architect" được dùng cho ba phạm vi khác nhau. Học nhầm phạm vi là lý do nhiều người đọc xong sách mà không dùng được.

| Vai trò | Phạm vi | Câu hỏi hằng ngày | Sản phẩm chính |
|---|---|---|---|
| **Application Architect** | Bên trong một ứng dụng | Chia module thế nào, dữ liệu đi qua lớp nào? | Cấu trúc code, quy ước, ADR |
| **Solution Architect** | Nhiều hệ thống cho một bài toán nghiệp vụ | Mua hay xây, nối các hệ thống ra sao, tốn bao nhiêu? | Tài liệu giải pháp, sơ đồ, ước lượng, PoC |
| **Enterprise Architect** | Cả tổ chức | Năm năm nữa hệ thống CNTT nên trông thế nào? | Nguyên tắc, chuẩn chung, lộ trình chuyển đổi |

Bài này viết về vai trò ở giữa. Để hình dung yêu cầu thật ở Việt Nam, có thể đọc [tin FPT IS tuyển Software Solution Architect]({% post_url 2026-12-13-fpt-is-tuyen-software-solution-architect-tm %}): từ 5 năm kinh nghiệm, Microservices, OpenShift/Kubernetes, tư vấn chuyển đổi số, viết đề xuất kỹ thuật.

Về thị trường, báo cáo tuyển dụng 2026 của TopCV (khảo sát quý 3/2025) xếp Solution Architect vào năm vị trí IT khó tuyển nhất, với lương trung vị khoảng **56,3 triệu đồng/tháng** cho người trên 5 năm kinh nghiệm.

**Nói thẳng về thời gian:** khoảng 40 tuần học giúp bạn nghĩ và viết như một SA, nhưng không thay được số lần chịu hậu quả của quyết định mình đưa ra. Vì vậy mỗi giai đoạn dưới đây đều có việc làm ngay ở dự án hiện tại, kể cả khi chức danh chưa đổi.

## Bạn đã có gì, còn thiếu gì

| Xuất phát điểm | Đã có | Thiếu nhiều nhất |
|---|---|---|
| Senior Back-end | API, dữ liệu, hiệu năng một dịch vụ | Chi phí, bảo mật tổng thể, thuyết trình |
| Tech Lead | Chia việc, review, quyết định trong đội | Tích hợp nhiều hệ thống, làm việc với khách |
| Senior Front-end / Mobile | Trải nghiệm người dùng, tích hợp API | Dữ liệu, hệ phân tán, hạ tầng |
| DevOps | Hạ tầng, độ tin cậy, chi phí cloud | Phân tích nghiệp vụ, mô hình dữ liệu |
| Business Analyst | Yêu cầu, quy trình, giao tiếp | Chiều sâu kỹ thuật, ước lượng |

Tự kiểm tra nhanh: hãy chọn hệ thống bạn đang làm và viết một trang trả lời "vì sao nó được thiết kế như vậy, và điều gì khiến ta phải thiết kế lại?". Nếu không viết nổi, hãy bắt đầu từ giai đoạn 1.

## Lộ trình tổng quan

```mermaid
flowchart TD
    A["GĐ1: Yêu cầu và<br>thuộc tính chất lượng"] --> B["GĐ2: Ngôn ngữ thiết kế<br>C4, ADR, pattern"]
    B --> C["GĐ3: Dữ liệu và<br>hệ phân tán"]
    B --> D["GĐ4: Tích hợp<br>và bảo mật"]
    C --> E["GĐ5: Cloud, độ tin cậy<br>và chi phí"]
    D --> E
    E --> F["GĐ6: Đề xuất, ước lượng,<br>thuyết phục"]
```

| Giai đoạn | Thời lượng | Kết quả phải có |
|---|---|---|
| 1. Yêu cầu và thuộc tính chất lượng | 5 tuần | Danh sách yêu cầu phi chức năng đo được cho một hệ thống thật |
| 2. Ngôn ngữ thiết kế | 6 tuần | Bộ sơ đồ C4 và 5 ADR |
| 3. Dữ liệu và hệ phân tán | 9 tuần | Bản thiết kế chịu lỗi, có PoC chứng minh |
| 4. Tích hợp và bảo mật | 7 tuần | Thiết kế nối ba hệ thống, có mô hình mối đe dọa |
| 5. Cloud, độ tin cậy, chi phí | 8 tuần | Kiến trúc cloud kèm bảng chi phí và kế hoạch khôi phục |
| 6. Đề xuất, ước lượng, thuyết phục | 5 tuần | Tài liệu giải pháp hoàn chỉnh, trình bày trước hội đồng |

## Lộ trình chi tiết

### Giai đoạn 1: Yêu cầu và thuộc tính chất lượng

Kiến trúc được quyết định bởi **yêu cầu phi chức năng** và **ràng buộc**, không phải bởi danh sách tính năng. Hai ứng dụng bán hàng cùng tính năng nhưng một cái phục vụ 200 người, một cái phục vụ 2 triệu người sẽ có kiến trúc khác nhau.

**Kiến thức cần học:**

- Phân biệt yêu cầu chức năng, thuộc tính chất lượng (hiệu năng, sẵn sàng, bảo mật, dễ thay đổi, chi phí) và ràng buộc (ngân sách, hạn chót, đội ngũ, luật, hệ thống có sẵn).
- Viết yêu cầu **đo được** bằng kịch bản: ai làm gì, trong điều kiện nào, hệ thống phản hồi ra sao, đo bằng gì.
- Tìm ra 3–5 yêu cầu thực sự định hình kiến trúc. Phần còn lại không cần bàn ở mức này.
- Ước lượng nhanh trên giấy (back-of-the-envelope).

| Viết mơ hồ | Viết đo được |
|---|---|
| Hệ thống phải nhanh | 95% yêu cầu tra cứu đơn hàng trả về dưới 300 ms khi có 500 yêu cầu đồng thời |
| Hệ thống phải luôn chạy | Sẵn sàng 99,9% trong giờ hành chính, khôi phục trong 30 phút, mất tối đa 5 phút dữ liệu |
| Dễ mở rộng | Thêm một kênh bán hàng mới trong 2 tuần, không sửa dịch vụ đơn hàng |

**Ví dụ ước lượng:** 200.000 người dùng, 15% đặt một đơn mỗi ngày.

- 30.000 đơn/ngày, trung bình 0,35 đơn/giây. Giờ cao điểm gấp 10 lần cũng chỉ khoảng 3,5 đơn/giây.
- Mỗi người xem 20 trang mỗi ngày: trung bình 46 lượt đọc/giây, cao điểm khoảng 460.
- Mỗi đơn 2 KB: khoảng 22 GB mỗi năm.

Kết luận: phần ghi rất nhẹ, một PostgreSQL là đủ. Phần đọc cần cache. Chưa có lý do gì để dùng Kafka hay chia hai mươi dịch vụ. Năm phút tính toán này tránh được nhiều tháng làm thừa.

**Việc làm ngay ở dự án hiện tại:** viết lại 5 yêu cầu phi chức năng của hệ thống đang chạy dưới dạng đo được, rồi đối chiếu với số liệu giám sát thật.

### Giai đoạn 2: Ngôn ngữ thiết kế

**Kiến thức cần học:**

- **C4 model**: bốn mức sơ đồ Context, Container, Component, Code. SA dùng hai mức đầu là chính. Có thể vẽ bằng code với [Mermaid]({% post_url 2026-10-28-mermaid-diagrams-as-code %}) hoặc [Archify]({% post_url 2026-11-10-archify-code-to-interactive-architecture-diagrams %}).
- **ADR (Architecture Decision Record)**: mỗi quyết định quan trọng một trang, lưu cùng code.
- Phong cách kiến trúc: phân lớp, modular monolith, microservices, hướng sự kiện, serverless. Với mỗi loại cần nhớ **khi nào không nên dùng**.
- **Domain-Driven Design** ở mức chiến lược: bounded context, ngôn ngữ chung, quan hệ giữa các miền. Đây là công cụ tốt nhất để quyết định cắt hệ thống ở đâu. Xem thêm [DDD]({% post_url 2024-07-02-ddd %}).
- Nguyên lý thiết kế: gắn kết cao, phụ thuộc thấp, SOLID, phụ thuộc hướng vào trong.

**Mẫu ADR ngắn:**

```markdown
# ADR-007: Dùng modular monolith cho giai đoạn 1

Ngày: 2027-01-20 · Trạng thái: Đã chấp nhận

## Bối cảnh
Đội 5 người, ra mắt sau 4 tháng, ước tính cao điểm 460 lượt đọc/giây.
Ranh giới nghiệp vụ giữa Đơn hàng và Kho chưa rõ.

## Quyết định
Một ứng dụng triển khai chung, chia module theo nghiệp vụ.
Module chỉ gọi nhau qua interface công khai, không đọc bảng của nhau.

## Phương án đã loại
- Microservices ngay từ đầu: đội chưa có người vận hành, ranh giới còn thay đổi.
- Monolith không chia module: rẻ nhất lúc đầu, khó tách về sau.

## Hệ quả
+ Triển khai đơn giản, giao dịch trong một database.
- Mọi module phát hành cùng nhau, một lỗi nặng có thể kéo sập tất cả.

## Xem lại khi
Có hơn 3 đội cùng phát hành, hoặc một module cần co giãn riêng.
```

Hai mục "Phương án đã loại" và "Xem lại khi" là phần giá trị nhất, và cũng là phần hay bị bỏ trống nhất.

**Việc làm ngay:** viết ADR cho 5 quyết định **đã có** trong dự án hiện tại. Bạn sẽ thấy nhiều quyết định không ai nhớ lý do.

### Giai đoạn 3: Dữ liệu và hệ phân tán

**Kiến thức cần học:**

- Chọn kiểu lưu trữ theo cách truy cập: quan hệ, tài liệu, key-value, tìm kiếm toàn văn, chuỗi thời gian, vector. Xem [NoSQL]({% post_url 2022-08-04-nosql %}) và [quy tắc thiết kế cơ sở dữ liệu]({% post_url 2024-04-15-quy-tac-thiet-ke-co-so-du-lieu %}).
- Sao chép (replication), phân mảnh (partitioning), mức cô lập giao dịch, nhất quán cuối cùng.
- **CAP hiểu cho đúng**: khi mạng bị chia cắt, phải chọn giữa trả lời có thể cũ và từ chối trả lời. Khi mạng bình thường, đánh đổi thật là giữa độ trễ và nhất quán.
- Giao tiếp đồng bộ và bất đồng bộ, hàng đợi và luồng sự kiện: RabbitMQ hợp với chia việc, Kafka hợp với nhật ký sự kiện đọc lại được.
- Các mẫu chịu lỗi: timeout, retry có giãn cách, circuit breaker, bulkhead, **transactional outbox**, saga, idempotency.
- CQRS và Event Sourcing: biết để từ chối đúng lúc. Phần lớn hệ thống không cần Event Sourcing.

**Bài tập suy luận:** với mỗi mũi tên nối hai hộp trong sơ đồ, trả lời ba câu. Nếu bên kia chậm 30 giây thì sao? Nếu nhận được tin hai lần thì sao? Nếu đã ghi dữ liệu nhưng gửi tin thất bại thì sao?

**Dự án (PoC):** hai dịch vụ Đơn hàng và Kho giao tiếp qua hàng đợi, dùng outbox. Tắt broker trong 5 phút, gửi trùng 100 tin, rồi chứng minh số tồn kho vẫn đúng.

Trước khi chọn microservices, nên đọc bài [microservices có thể làm giảm hiệu năng]({% post_url 2026-01-20-microservices-are-killing-your-performance %}).

### Giai đoạn 4: Tích hợp và bảo mật

**Kiến thức cần học:**

- Kiểu API: REST, gRPC, GraphQL, SOAP, webhook. Xem [các kiến trúc API phổ biến]({% post_url 2023-09-11-top-most-popular-api-architecture-styles %}).
- API Gateway, quản lý phiên bản, hợp đồng API (OpenAPI, AsyncAPI), kiểm thử hợp đồng.
- Tích hợp với phần mềm đóng gói: ERP, CRM, cổng thanh toán. Phần này chiếm nhiều thời gian thật hơn phần viết dịch vụ mới.
- Danh tính: OAuth2, OpenID Connect, SSO, phân quyền theo vai trò và theo thuộc tính.
- **Mô hình hóa mối đe dọa** với STRIDE: giả mạo, sửa đổi, chối bỏ, lộ thông tin, từ chối dịch vụ, leo thang quyền. Làm trên sơ đồ Container của giai đoạn 2.
- Mã hóa khi truyền và khi lưu, quản lý khóa, quản lý secret, nhật ký kiểm toán.
- Luật liên quan tại Việt Nam: bảo vệ dữ liệu cá nhân, an ninh mạng, và Luật Trí tuệ nhân tạo nếu giải pháp có AI.

**Dự án:** thiết kế tích hợp giữa website bán hàng, ERP và đơn vị vận chuyển. Nêu rõ hệ thống nào là nguồn đúng của từng loại dữ liệu, và xử lý thế nào khi ERP bảo trì 4 giờ.

### Giai đoạn 5: Cloud, độ tin cậy và chi phí

**Kiến thức cần học:**

- **Một** cloud ở mức vững: mạng, định danh, tính toán, lưu trữ, database quản lý sẵn, hàng đợi. Hai cloud còn lại chỉ cần biết dịch vụ tương đương.
- Khung **Well-Architected** của AWS gồm sáu trụ: vận hành, bảo mật, tin cậy, hiệu năng, chi phí, bền vững. Azure và Google Cloud có khung tương tự. Dùng như danh sách câu hỏi khi review, không phải để học thuộc.
- Container và Kubernetes ở mức quyết định được có cần hay không.
- **RTO, RPO** và bốn mức khôi phục thảm họa: sao lưu và phục hồi, pilot light, warm standby, chạy song song nhiều vùng.
- SLO và ngân sách lỗi.
- **Chi phí** là một thuộc tính chất lượng: tính theo tháng, theo người dùng, và theo kịch bản tăng gấp 10.

| Mức sẵn sàng | Thời gian ngừng tối đa trong 30 ngày | Thường đòi hỏi |
|---|---|---|
| 99% | 7,2 giờ | Một máy chủ, sao lưu tốt, người trực giờ hành chính |
| 99,9% | 43 phút | Nhiều bản chạy song song, tự khởi động lại, cảnh báo |
| 99,95% | 22 phút | Nhiều vùng sẵn sàng, database tự chuyển đổi |
| 99,99% | 4,3 phút | Tự động gần như hoàn toàn, diễn tập thường xuyên, chi phí cao |

Khi khách yêu cầu "99,99%", hãy đưa bảng này kèm giá của từng mức. Phần lớn sẽ tự hạ xuống mức họ thật sự cần.

**Dự án:** thiết kế cho cùng một ứng dụng với ba mức ngân sách, ví dụ 5 triệu, 30 triệu và 150 triệu đồng mỗi tháng. Ghi rõ mỗi mức mất đi điều gì.

### Giai đoạn 6: Đề xuất, ước lượng, thuyết phục

**Kiến thức cần học:**

- **Tài liệu giải pháp**: bối cảnh, yêu cầu định hình kiến trúc, phương án, sơ đồ, rủi ro, chi phí, lộ trình triển khai.
- Mua, thuê hay tự xây (build vs buy), và chi phí sở hữu nhiều năm.
- Ước lượng: chia nhỏ, ước lượng theo khoảng, nêu giả định, cộng phần dự phòng cho tích hợp và dữ liệu.
- PoC có mục đích: mỗi PoC trả lời **một** câu hỏi rủi ro nhất, có hạn thời gian và có tiêu chí dừng.
- Trình bày cho hai nhóm: lãnh đạo cần biết tiền, rủi ro và thời gian; đội kỹ thuật cần biết ranh giới, hợp đồng và lý do.
- Nghe phản biện mà không phòng thủ. ADR tồn tại để sửa được.

**Khung một trang cho lãnh đạo:**

1. Vấn đề đang tốn bao nhiêu.
2. Đề xuất trong hai câu.
3. Ba phương án, mỗi phương án một dòng về chi phí, thời gian, rủi ro.
4. Khuyến nghị và lý do.
5. Quyết định cần đưa ra hôm nay, và điều gì xảy ra nếu hoãn.

**Dự án cuối:** viết trọn một tài liệu giải pháp cho một bài toán thật, rồi mời hai người có kinh nghiệm phản biện trong một giờ. Ghi lại những câu bạn không trả lời được. Đó là danh sách học tiếp theo.

## Vẫn phải viết code

SA không viết code sẽ dần thiết kế những thứ không chạy được. Không cần nhận tính năng gấp, nhưng nên giữ ba việc: viết PoC, review các thay đổi chạm vào ranh giới hệ thống, và tham gia xử lý sự cố lớn. Sự cố là nơi kiến trúc thật lộ ra.

AI hỗ trợ lập trình làm việc này dễ hơn: dựng PoC nhanh hơn trước nhiều. Nhưng cũng vì thế mà việc quyết định **xây cái gì và cắt ở đâu** trở thành phần khó và đáng tiền nhất.

## Kế hoạch 12 tuần đầu tiên

| Tuần | Việc chính | Sản phẩm |
|---|---|---|
| 1–2 | Vẽ sơ đồ Context và Container của hệ thống đang làm | 2 sơ đồ, được đồng nghiệp xác nhận |
| 3 | Viết lại yêu cầu phi chức năng dạng đo được | Bảng 5–7 yêu cầu |
| 4–5 | Viết ADR cho quyết định cũ | 5 ADR |
| 6–7 | Học retry, outbox, idempotency | PoC hai dịch vụ qua hàng đợi |
| 8 | Làm STRIDE trên sơ đồ Container | Danh sách mối đe dọa xếp hạng |
| 9–10 | Tính chi phí hiện tại và khi tăng gấp 10 | Bảng chi phí |
| 11 | Viết đề xuất cải tiến một điểm yếu | Tài liệu 3–5 trang |
| 12 | Trình bày cho đội, nhận phản biện | Bản sửa và ADR mới |

Toàn bộ kế hoạch này dùng chính hệ thống ở chỗ làm. Đó là cách nhanh nhất để người khác bắt đầu nhìn bạn như một architect.

## Chứng chỉ

Chứng chỉ giúp qua vòng lọc hồ sơ và ép mình học có hệ thống, nhưng không thay được portfolio thiết kế.

| Chứng chỉ | Hợp khi | Lưu ý |
|---|---|---|
| **AWS Solutions Architect – Associate** | Muốn nền cloud có cấu trúc | Hướng dẫn thi chính thức khi tra cứu là SAA-C03. Nhiều trang luyện thi nói về bản C04, hãy kiểm tra trên trang AWS trước khi mua tài liệu |
| **AWS Solutions Architect – Professional** | Đã làm cloud 2 năm trở lên | Đề mới **SAP-C03** áp dụng từ 17/11/2026, thêm kiến trúc AI và khả năng phục hồi. Tránh tài liệu C02 cũ |
| Azure Solutions Architect Expert | Khách hàng dùng hệ sinh thái Microsoft | Phù hợp đội .NET |
| **TOGAF** | Làm với tập đoàn, ngân hàng, dự án lớn | Thiên về kiến trúc doanh nghiệp, nên học sau |

## Sai lầm thường gặp

- **Bắt đầu từ công nghệ.** "Ta dùng Kafka" không phải là kiến trúc, đó là một câu trả lời chưa có câu hỏi.
- **Thiết kế cho quy mô của Netflix** với lượng người dùng của một công ty 200 nhân viên.
- **Vẽ một sơ đồ cho mọi người xem.** Mỗi sơ đồ chỉ nên phục vụ một nhóm người đọc.
- **Không ghi lại phương án đã loại.** Sáu tháng sau cả đội tranh luận lại từ đầu.
- **Quên người vận hành.** Kiến trúc mà đội không vận hành nổi là kiến trúc sai, dù đúng sách.

## Đọc tiếp trong series

- [Bài 1: Forward Deployed Engineer]({% post_url 2027-01-01-lo-trinh-lap-trinh-vien-2027-1-forward-deployed-engineer %}): cùng làm việc với khách nhưng ở giai đoạn sau khi bán, tự tay triển khai.
- [Bài 7: DevOps]({% post_url 2027-01-07-lo-trinh-lap-trinh-vien-2027-7-devops %}): phần hạ tầng mà SA cần đủ hiểu để không thiết kế trên giấy.
- [Bài 9: Cybersecurity]({% post_url 2027-01-09-lo-trinh-lap-trinh-vien-2027-9-cybersecurity %}): đi sâu hơn về mô hình hóa mối đe dọa.

## Nguồn tham khảo

Nguồn chính:

- [Software Architect Roadmap – roadmap.sh](https://roadmap.sh/software-architect) và [System Design Roadmap – roadmap.sh](https://roadmap.sh/system-design)
- [The System Design Primer – Donne Martin, GitHub](https://github.com/donnemartin/system-design-primer): nền về hệ phân tán, có bài tập ước lượng.
- [Awesome Software Architecture – Mehdi Hadeli, GitHub](https://github.com/mehdihadeli/awesome-software-architecture): danh mục bài viết theo từng mẫu kiến trúc, cập nhật thường xuyên.
- [Architecture Decision Record – Joel Parker Henderson, GitHub](https://github.com/joelparkerhenderson/architecture-decision-record): nhiều mẫu ADR.
- [Cloud Design Patterns – Microsoft Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [C4 model](https://c4model.com/)
- [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/)
- [Solution Architect Roadmap – vvsevolodovich, GitHub](https://github.com/vvsevolodovich/solution-architect-roadmap): sơ đồ tư duy gọn về vai trò và kỹ năng mềm, nhưng cập nhật lần cuối tháng 7/2022, nên chỉ dùng làm khung.

Sách nên có: *Fundamentals of Software Architecture* (Mark Richards, Neal Ford), *Designing Data-Intensive Applications* (Martin Kleppmann), *Software Architecture in Practice* (Len Bass và cộng sự).

Số liệu và chứng chỉ:

- [IT remains top-paying profession in Vietnam – VietNamNet](https://vietnamnet.vn/en/information-technology-remains-top-paying-profession-in-vietnam-2480607.html): dẫn báo cáo TopCV.
- [September 2026 new offerings – AWS Training and Certification Blog](https://aws.amazon.com/blogs/training-and-certification/september-2026-new-offerings/): thông tin SAP-C03.
- [Exam Guide SAA-C03 – AWS](https://docs.aws.amazon.com/pdfs/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.pdf)
