---
layout: post
categories: ["Sự nghiệp & Phỏng vấn"]
title: "Lộ trình cho lập trình viên 2027: Forward Deployed Engineer"
subtitle: "Từ người viết code theo đặc tả thành người mang hệ thống AI vào chạy thật ở khách hàng, qua sáu giai đoạn và một bộ mẫu làm việc dùng được ngay"
date: 2027-01-01 08:00:00 +0700
toc_h3: true
career: true
tags:
- Lộ trình
- roadmap
- Forward Deployed Engineer
- FDE
- AI Agent
- LLM
- Nghề nghiệp
series: "Lộ trình cho lập trình viên 2027"
series_order: 1
---

> Đây là bài 1 của series 10 bài về các hướng bổ sung kiến thức cho lập trình viên trong năm 2027. Series viết cho người **đã đi làm lập trình khoảng một năm trở lên**, học thêm ngoài giờ khoảng 8–10 giờ mỗi tuần. Số tuần trong bài là ước lượng để lập kế hoạch, không phải cam kết. Nếu chưa biết nên chọn hướng nào, hãy xem trước phần [Mười hướng trong series](#mười-hướng-trong-series-chọn-hướng-nào) ở cuối bài.

Forward Deployed Engineer (FDE) là ai, một ngày làm gì, lương ra sao đã có trong bài [Forward Deployed Engineer làm gì?]({% post_url 2026-12-11-forward-deployed-engineer-lam-gi %}). Bài này không lặp lại phần đó mà trả lời câu hỏi tiếp theo: **một lập trình viên đang đi làm cần bổ sung những gì, theo thứ tự nào, và làm sao biết mình đã đủ**.

## Vì sao nên xem xét hướng này trong 2027

Nhu cầu tăng rất nhanh, ít nhất là ở thị trường quốc tế:

- Theo dữ liệu Lightcast được Fortune dẫn lại, số tin tuyển FDE từ tháng 1 đến tháng 8/2026 tăng **hơn 1.000%** so với cùng kỳ 2025, trong khi tin tuyển công nghệ nói chung tăng 13%.
- Indeed ghi nhận 5.330 tin trong tháng 4/2026, so với 643 tin một năm trước đó.

Hai điểm cần giữ tỉnh táo. Thứ nhất, mức tăng phần trăm lớn vì điểm xuất phát rất thấp. Thứ hai, phần lớn số liệu này là của Mỹ. Ở Việt Nam chức danh FDE còn ít, nhưng công việc tương tự đã có dưới các tên như kỹ sư triển khai, solution engineer, kỹ sư AI cho khách hàng doanh nghiệp.

Giá trị của hướng này không nằm ở chức danh. Bộ kỹ năng "code được, hiểu nghiệp vụ, nói chuyện được với khách, chịu trách nhiệm đến khi chạy thật" dùng được ở mọi công ty làm dự án.

### Ba kiểu FDE, ba bộ kỹ năng

roadmap.sh chia thị trường FDE thành ba nhóm. Nên chọn nhóm nhắm tới trước khi học, vì trọng tâm khác nhau khá nhiều.

| Nhóm | Làm ở đâu | Cần mạnh nhất | Hợp với người đang là |
|---|---|---|---|
| **Phòng lab AI** | Công ty làm mô hình AI | Agent, đánh giá mô hình (eval), hiểu sâu LLM | AI Engineer, ML Engineer |
| **Phần mềm doanh nghiệp** | Công ty bán nền tảng dữ liệu, ERP, CRM, SaaS | Tích hợp hệ thống, dữ liệu, cloud | Back-end, Full-stack, Data Engineer |
| **Tư vấn, dịch vụ** | Công ty outsource, tích hợp hệ thống | Thiết kế giải pháp rộng, quản lý khách hàng | Tech Lead, BA có nền kỹ thuật |

Với lập trình viên Việt Nam làm outsource hoặc làm sản phẩm nội bộ doanh nghiệp, nhóm hai và nhóm ba là đích gần nhất.

## Bạn đã có gì, còn thiếu gì

| Xuất phát điểm | Đã có | Thiếu nhiều nhất | Nên bắt đầu ở |
|---|---|---|---|
| Back-end | API, SQL, tích hợp, deploy | LLM, phỏng vấn người dùng, trình bày | Giai đoạn 2 |
| Front-end | Giao diện, cảm nhận người dùng, làm demo nhanh | SQL, tích hợp, xác thực doanh nghiệp, cloud | Giai đoạn 1 |
| Full-stack | Làm trọn một tính năng | Eval cho AI, tính ROI, hệ thống cũ | Giai đoạn 2 |
| Mobile | Sản phẩm cho người dùng cuối | Back-end, dữ liệu, cloud | Giai đoạn 1 |
| Data Engineer | Pipeline, SQL, kho dữ liệu | Làm ứng dụng hoàn chỉnh, giao tiếp khách hàng | Giai đoạn 2 |
| QA, Tester | Tư duy trường hợp biên, UAT | Viết code production, tích hợp | Giai đoạn 1 |

Có một lợi thế ít người để ý: **hiểu sâu một ngành**. Người từng làm phần mềm kho vận, bảo hiểm hay sản xuất vài năm nói chuyện với khách trong ngành đó dễ hơn nhiều so với người giỏi AI nhưng chưa từng thấy một phiếu nhập kho.

## Lộ trình tổng quan

```mermaid
flowchart TB
    subgraph X["Nền kỹ thuật"]
        direction LR
        A["GĐ1<br>Nền tích hợp"] --> B["GĐ2<br>LLM và RAG"] --> C["GĐ3<br>Agent và eval"]
    end
    subgraph Y["Đưa vào thực tế"]
        direction LR
        D["GĐ4<br>Khám phá khách hàng"] --> E["GĐ5<br>Triển khai, vận hành"] --> F["GĐ6<br>Portfolio, phỏng vấn"]
    end
    X --> Y
```

| Giai đoạn | Thời lượng | Kết quả phải có |
|---|---|---|
| 1. Nền tích hợp doanh nghiệp | 6 tuần | Dịch vụ nối hai hệ thống, có đăng nhập SSO, tự thử lại khi lỗi |
| 2. LLM và RAG trên dữ liệu thật | 6 tuần | Trợ lý hỏi đáp tài liệu có trích nguồn và phân quyền |
| 3. Agent, công cụ và eval | 7 tuần | Agent làm được một việc có thao tác ghi, có bộ eval chặn lỗi |
| 4. Khám phá và chốt phạm vi | 5 tuần | Hồ sơ khảo sát một quy trình thật, có số đo ban đầu |
| 5. Triển khai, vận hành, bàn giao | 6 tuần | Hệ thống chạy cho người dùng thật ít nhất hai tuần |
| 6. Portfolio và phỏng vấn | 4 tuần | Hai case study, luyện tình huống khách hàng |

Tổng khoảng 34 tuần. Người đã mạnh back-end có thể bỏ phần lớn giai đoạn 1 và còn khoảng 28 tuần. Riêng kỹ năng quan sát và phỏng vấn người dùng của giai đoạn 4 nên tập ngay từ tuần 1, song song với phần kỹ thuật.

## Lộ trình chi tiết

### Giai đoạn 1: Nền tích hợp doanh nghiệp

Phần khó của FDE thường không nằm ở mô hình AI mà ở chỗ nối nó vào hệ thống của khách. Vì vậy học tích hợp trước.

**Kiến thức cần học:**

- **Python** hoặc **TypeScript** ở mức viết được dịch vụ có test. Python được dùng nhiều hơn trong mảng AI.
- **API**: REST, webhook, phân trang, giới hạn tần suất (rate limit), khóa chống trùng (idempotency key), thử lại có giãn cách (exponential backoff). Nếu còn mơ hồ các thuật ngữ, xem [thuật ngữ thiết kế và tích hợp API]({% post_url 2026-11-06-api-design-and-integration-glossary %}).
- **Xác thực kiểu doanh nghiệp**: OAuth2, OpenID Connect, SAML, tài khoản dịch vụ (service account), phân quyền theo vai trò.
- **Hệ thống cũ (legacy)**: đọc database không có tài liệu, SOAP, trao đổi file qua SFTP, file Excel làm "cơ sở dữ liệu". Nguyên tắc là **bọc bên ngoài, không thay ruột**: đọc từ bản sao, ghi qua một lớp API mỏng.
- **System of record**: với mỗi loại dữ liệu, xác định hệ thống nào là nguồn đúng duy nhất. Lấy nhầm bản sao cũ là lỗi rất phổ biến khi làm AI cho doanh nghiệp.

**Dự án:** đồng bộ đơn hàng từ một API giả lập sang một phần mềm mã nguồn mở như Odoo hoặc ERPNext. Tắt mạng giữa chừng rồi bật lại, dữ liệu vẫn phải đúng và không trùng.

**Qua giai đoạn khi:** bạn giải thích được với người khác vì sao gửi lại một request không tạo ra hai đơn hàng.

### Giai đoạn 2: LLM và RAG trên dữ liệu thật

**Kiến thức cần học:**

- Cách LLM hoạt động ở mức đủ để giải thích cho khách: token, cửa sổ ngữ cảnh, vì sao mô hình bịa, vì sao cùng câu hỏi có thể ra hai câu trả lời khác nhau.
- Chọn mô hình theo bốn tiêu chí: chất lượng trên việc cụ thể, độ trễ, chi phí, và **dữ liệu được phép đi đâu**. Tiêu chí thứ tư thường quyết định ba tiêu chí còn lại.
- Đầu ra có cấu trúc (structured output), prompt hệ thống, quản lý ngữ cảnh.
- **RAG**: tách tài liệu, embedding, tìm kiếm lai (từ khóa kết hợp vector), xếp hạng lại (rerank), trích dẫn nguồn.
- **Phân quyền trong RAG**: lọc theo quyền người dùng ngay ở bước truy xuất, không trông chờ mô hình tự giữ bí mật.

Phần này được viết sâu hơn ở [bài 5: AI Engineer]({% post_url 2027-01-05-lo-trinh-lap-trinh-vien-2027-5-ai-engineer %}). FDE cần rộng hơn là sâu: đủ để chọn đúng cách làm trước mặt khách.

**Dự án:** trợ lý hỏi đáp trên khoảng 200 tài liệu tiếng Việt, trong đó có file scan và bảng biểu. Hai người dùng khác quyền phải nhận hai kết quả khác nhau.

**Qua giai đoạn khi:** hệ thống nói "không tìm thấy trong tài liệu" thay vì bịa, và bạn đo được tỷ lệ đó.

### Giai đoạn 3: Agent, công cụ và eval

**Kiến thức cần học:**

- **Workflow và agent khác nhau ở đâu.** Workflow: code quyết định các bước. Agent: mô hình quyết định bước tiếp theo. Biết trước các bước thì dùng workflow, vì rẻ hơn và dễ gỡ lỗi hơn.
- Gọi công cụ (tool calling), **Model Context Protocol (MCP)**, giới hạn số vòng lặp, xử lý khi công cụ báo lỗi.
- **Eval**: xây bộ câu hỏi chuẩn (golden dataset) từ việc thật, chấm bằng quy tắc trước, dùng mô hình chấm sau, người duyệt mẫu để hiệu chỉnh.
- **An toàn**: prompt injection, quyền tối thiểu cho từng công cụ, con người duyệt với thao tác ghi. Một quy tắc dễ nhớ là "bộ ba nguy hiểm": một agent không nên cùng lúc đọc được dữ liệu riêng tư, nhận nội dung không tin cậy, và gửi được dữ liệu ra ngoài.
- Ghi vết (tracing) để xem lại từng bước agent đã làm.

**Dự án:** agent xử lý email yêu cầu báo giá: đọc email, tra tồn kho, soạn báo giá nháp, chờ người duyệt rồi mới gửi. Có ít nhất 50 ca kiểm thử, trong đó 10 ca cố tình phá.

**Qua giai đoạn khi:** đổi mô hình hoặc sửa prompt, bạn biết ngay trong vài phút là tốt lên hay xấu đi.

### Giai đoạn 4: Khám phá khách hàng và chốt phạm vi

Đây là phần lập trình viên hay bỏ qua, nhưng nó tách FDE khỏi kỹ sư phần mềm thông thường.

**Kiến thức cần học:**

- **Quan sát trước, hỏi sau.** Quy trình người ta kể và quy trình người ta làm thường khác nhau. Hãy ngồi cạnh xem họ làm một ca thật.
- Vẽ quy trình hiện tại, đánh dấu chỗ chờ, chỗ nhập lại, chỗ phải hỏi người khác.
- **Đo trước khi xây** (baseline): số ca mỗi tháng, phút mỗi ca, tỷ lệ sai.
- Tính lợi ích và nói thẳng điều AI không làm được.
- Trình bày phương án: đưa 2–3 lựa chọn, nêu đánh đổi, khuyến nghị một lựa chọn.
- Quản lý kỳ vọng: xác định sớm ai là người hoài nghi, và cho họ xem số liệu eval thay vì slide.

**Bộ câu hỏi khảo sát dùng được ngay:**

1. Cho tôi xem ca gần nhất anh chị vừa làm, từ đầu đến cuối.
2. Bước nào anh chị ngại nhất? Vì sao?
3. Khi hệ thống báo sai, anh chị tin vào nguồn nào?
4. Mỗi tháng có bao nhiêu ca như vậy? Bao nhiêu ca là ngoại lệ?
5. Nếu làm sai thì hậu quả là gì, ai phát hiện, sau bao lâu?
6. Đã từng thử tự động hóa việc này chưa? Vì sao dừng?
7. Sau ba tháng, nhìn vào con số nào thì anh chị nói dự án này đáng tiền?

**Ví dụ tính lợi ích** (số liệu giả định):

| Đại lượng | Giá trị |
|---|---|
| Số hóa đơn đầu vào mỗi tháng | 1.500 |
| Thời gian nhập tay | 12 phút một hóa đơn, tức 300 giờ mỗi tháng |
| Tỷ lệ AI xử lý được, người chỉ duyệt | 60% |
| Thời gian duyệt | 2 phút một hóa đơn, tức 30 giờ cho 900 hóa đơn |
| **Thời gian tiết kiệm ròng** | 180 − 30 = **150 giờ mỗi tháng** |

Nhiều bản đề xuất ghi 180 giờ và quên trừ thời gian duyệt. Khách phát hiện ra điều đó là mất niềm tin.

**Dự án:** tìm một quy trình thật ở công ty đang làm, cửa hàng của người quen hoặc một tổ chức nhỏ. Viết bản khảo sát hai trang: hiện trạng, số đo, đề xuất, phần sẽ **không** làm.

**Qua giai đoạn khi:** người trong quy trình đọc bản khảo sát và nói "đúng là như vậy".

### Giai đoạn 5: Triển khai, vận hành, bàn giao

**Kiến thức cần học:**

- Docker, CI/CD, một cloud, Terraform cơ bản, quản lý secret. Học sâu hơn ở [bài 7: DevOps]({% post_url 2027-01-07-lo-trinh-lap-trinh-vien-2027-7-devops %}).
- Triển khai trong môi trường của khách: VPN, mạng nội bộ không ra internet, proxy, chính sách không cho cài phần mềm.
- **UAT**: thống nhất tiêu chí nghiệm thu bằng văn bản từ đầu, không đợi đến tuần cuối.
- **Vận hành sau khi chạy (Day 2)**: cảnh báo, chi phí mỗi ngày, tỷ lệ chuyển cho người, công tắc tắt nhanh.
- Bàn giao: runbook, sơ đồ kiến trúc, buổi đào tạo, và một lần cho đội khách tự xử lý sự cố giả lập.
- **Pháp lý tại Việt Nam**: Luật Bảo vệ dữ liệu cá nhân (hiệu lực 01/01/2026), Luật Trí tuệ nhân tạo (hiệu lực 01/03/2026) và Luật An ninh mạng 2025 (hiệu lực 01/07/2026).

**Mốc cần nhớ trong 2027:** hệ thống AI đã chạy trước ngày 01/03/2026 có thời gian chuyển tiếp đến **01/03/2027**, riêng lĩnh vực y tế, giáo dục và tài chính đến **01/09/2027**. Khách hàng doanh nghiệp sẽ hỏi về việc này. Bạn không cần thay luật sư, nhưng cần biết hệ thống mình làm thuộc nhóm rủi ro nào và ai chịu trách nhiệm hồ sơ.

**Dự án:** đưa sản phẩm của giai đoạn 3 cho 3–5 người dùng thật trong hai tuần. Ghi lại mọi lần họ bỏ qua hệ thống và quay về làm tay.

**Qua giai đoạn khi:** hệ thống vẫn chạy trong một tuần bạn không động vào.

### Giai đoạn 6: Portfolio và phỏng vấn

Portfolio của FDE không phải danh sách repo. Mỗi dự án nên là một **case study** một trang:

1. Vấn đề và số đo ban đầu.
2. Ràng buộc: dữ liệu, bảo mật, thời gian, con người.
3. Phương án đã cân nhắc và lý do chọn.
4. Kết quả eval và kết quả thực tế.
5. Điều đã sai và cách sửa.

Phần phỏng vấn đặc trưng là tình huống khách hàng, ví dụ: "Khách muốn AI tự động duyệt khoản vay. Tuần đầu tiên bạn làm gì?". Câu trả lời tốt bắt đầu bằng câu hỏi về rủi ro, dữ liệu và người chịu trách nhiệm, không bắt đầu bằng tên mô hình.

## Kế hoạch 12 tuần đầu tiên

Dành cho người có nền back-end hoặc full-stack:

| Tuần | Việc chính | Sản phẩm |
|---|---|---|
| 1 | Ngồi xem một đồng nghiệp bộ phận khác làm việc 1 giờ, ghi lại quy trình | Bản ghi một trang |
| 2–3 | OAuth2, webhook, idempotency | Dịch vụ đồng bộ hai hệ thống |
| 4–5 | Gọi LLM API, structured output | Công cụ trích dữ liệu từ hóa đơn |
| 6–7 | RAG có trích nguồn | Trợ lý hỏi đáp tài liệu nội bộ |
| 8 | Viết 50 ca eval | Báo cáo tỷ lệ đúng |
| 9–10 | Agent có hai công cụ, người duyệt | Luồng báo giá nháp |
| 11 | Cho 3 người dùng thử, ghi phản hồi | Danh sách lỗi thật |
| 12 | Viết case study và trình bày 10 phút | Case study đầu tiên |

Tuần 1 cố ý không có dòng code nào. Đó là thói quen quan trọng nhất của nghề.

## Sai lầm thường gặp

- **Học hết mọi framework agent trước khi gặp một người dùng thật.** Framework thay đổi theo quý, kỹ năng làm rõ vấn đề thì không.
- **Demo đẹp, không có eval.** Khách sẽ thử đúng trường hợp bạn chưa thử.
- **Nhận mọi yêu cầu.** Phạm vi phình ra là lý do dự án chậm nhiều hơn lỗi kỹ thuật.
- **Ghi thẳng vào hệ thống lõi của khách từ tuần đầu.** Bắt đầu bằng chế độ chỉ đọc, sau đó là đề xuất để người duyệt, cuối cùng mới tự động.
- **Bỏ rơi nền tảng phần mềm.** FDE yếu code sẽ trở thành người chuyển lời giữa khách và đội kỹ thuật.

## Mười hướng trong series: chọn hướng nào

| Bài | Hướng | Hợp nhất với người | Phần khó nhất | Ước lượng |
|---|---|---|---|---|
| 1 | Forward Deployed Engineer | Thích gặp khách, chịu được mơ hồ | Kỹ năng khảo sát, thuyết phục | 28–34 tuần |
| 2 | [Software Solution Architect]({% post_url 2027-01-02-lo-trinh-lap-trinh-vien-2027-2-software-solution-architect %}) | Đã có 3–5 năm, hay được hỏi ý kiến thiết kế | Ra quyết định có đánh đổi, viết tài liệu | 40 tuần, cộng kinh nghiệm dự án |
| 3 | [IoT]({% post_url 2027-01-03-lo-trinh-lap-trinh-vien-2027-3-iot %}) | Thích phần cứng, thấy sản phẩm chạy ngoài đời | Lỗi nằm ở điện, sóng, pin chứ không chỉ ở code | 30 tuần |
| 4 | [Tự động hóa công nghiệp]({% post_url 2027-01-04-lo-trinh-lap-trinh-vien-2027-4-tu-dong-hoa-cong-nghiep %}) | Làm gần nhà máy, kho vận, .NET | Tư duy an toàn và thời gian thực | 34 tuần |
| 5 | [AI Engineer]({% post_url 2027-01-05-lo-trinh-lap-trinh-vien-2027-5-ai-engineer %}) | Back-end, full-stack muốn làm sản phẩm AI | Đánh giá chất lượng, không phải gọi API | 30 tuần |
| 6 | [Data Engineer]({% post_url 2027-01-06-lo-trinh-lap-trinh-vien-2027-6-data-engineer %}) | Giỏi SQL, thích sự ngăn nắp | Mô hình dữ liệu, chất lượng dữ liệu | 32 tuần |
| 7 | [DevOps]({% post_url 2027-01-07-lo-trinh-lap-trinh-vien-2027-7-devops %}) | Thích tự động hóa, hay lo phần deploy | Mạng, gỡ lỗi hệ thống phân tán | 34 tuần |
| 8 | [MLOps / Platform Engineer]({% post_url 2027-01-08-lo-trinh-lap-trinh-vien-2027-8-mlops-platform-engineer %}) | Đã có nền DevOps hoặc ML | Làm nền tảng như một sản phẩm | 28–30 tuần sau khi có nền DevOps |
| 9 | [Cybersecurity]({% post_url 2027-01-09-lo-trinh-lap-trinh-vien-2027-9-cybersecurity %}) | Tò mò "nó hỏng thế nào", kiên nhẫn | Kiến thức rộng, phải thực hành liên tục | 36 tuần |
| 10 | [Testing]({% post_url 2027-01-10-lo-trinh-lap-trinh-vien-2027-10-testing %}) | Muốn chắc code đúng, nhất là code do AI viết | Viết test bắt được lỗi thật, không chỉ tăng độ phủ | 30 tuần, thêm 12 tuần cho nhánh SDET |

### Cách chọn trong ba câu hỏi

1. **Công việc hiện tại chạm vào hướng nào nhiều nhất?** Hướng áp dụng được ngay ở chỗ làm sẽ đi nhanh hơn hướng phải tự tạo môi trường.
2. **Bạn thích loại lỗi nào?** Mỗi nghề là một loại lỗi phải sống chung: sai yêu cầu (FDE, SA), sai tín hiệu (IoT, tự động hóa), sai chất lượng đầu ra (AI), sai số liệu (data), sập hệ thống (DevOps, platform), bị tấn công (security), sai mà không ai hay (testing).
3. **Bạn muốn đi xa bàn phím đến đâu?** FDE và SA dành nhiều thời gian cho con người và tài liệu. DevOps, data, security gần với hệ thống hơn.

Chọn **một** hướng chính, đi hết 12 tuần đầu rồi mới đánh giá lại. Hai hướng cùng lúc với 8–10 giờ mỗi tuần thường kết thúc bằng không hướng nào.

### Nền chung cho cả mười hướng

Trước khi vào bất kỳ hướng nào, hãy chắc các mục sau. Thiếu mục nào thì bù trong 4–6 tuần đầu:

- **Git**: branch, rebase, xử lý xung đột, đọc lịch sử.
- **Linux và dòng lệnh**: file, tiến trình, log, SSH, viết script ngắn.
- **Mạng cơ bản**: DNS, HTTP, TLS, cổng, tường lửa.
- **SQL**: join, group by, window function, đọc kế hoạch thực thi.
- **Docker**: viết Dockerfile, chạy nhiều container. Xem [Docker cơ bản]({% post_url 2022-03-05-docker-co-ban %}).
- **Kiểm thử**: viết unit test và test tích hợp như một phần của công việc. Học có hệ thống ở [bài 10: Testing]({% post_url 2027-01-10-lo-trinh-lap-trinh-vien-2027-10-testing %}).
- **Dùng AI hỗ trợ lập trình có kiểm soát**: giao việc nhỏ, đọc hết code trước khi nhận. Xem [vai trò của kỹ sư phần mềm trong kỷ nguyên AI]({% post_url 2026-10-15-the-software-engineers-role-in-the-ai-era %}).
- **Đọc tiếng Anh kỹ thuật** và viết được một trang tài liệu rõ ràng.

## Nguồn tham khảo

Nguồn chính:

- [Forward Deployed Engineer Roadmap – roadmap.sh](https://roadmap.sh/forward-deployed-engineer): khung kỹ năng, ba nhóm FDE, các giai đoạn khảo sát, eval, triển khai.
- [Forward Deployed Engineer Roadmap – Amit Shekhar, GitHub](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap): 14 bước, mỗi khái niệm AI có một bài giải thích ngắn. Mạnh về phần AI, ít nói về làm việc với khách.
- [AI Agents Roadmap – roadmap.sh](https://roadmap.sh/ai-agents)
- [Generative AI for Beginners – Microsoft, GitHub](https://github.com/microsoft/generative-ai-for-beginners)

Số liệu và pháp lý:

- [Forward-deployed engineers – Fortune, 03/09/2026](https://fortune.com/2026/09/03/forward-deployed-engineers-fast-growing-six-figure-silicon-valley-job-integrate-ai-with-customers-tech-careers-palantir/)
- [Embedded AI Engineer Hiring Soars – CPO Magazine](https://www.cpomagazine.com/?p=42726): số liệu Lightcast và Indeed.
- [Vietnam: Artificial Intelligence Law – Baker McKenzie](https://www.bakermckenzie.com/en/insights/vietnam-artificial-intelligence-law-foundation-and-outlook): thời gian chuyển tiếp của Luật Trí tuệ nhân tạo.
- [Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15 – Thư viện Pháp luật](https://thuvienphapluat.vn/van-ban/Bo-may-hanh-chinh/Law-91-2025-QH15-Personal-Data-Protection-665440.aspx?tab=1)
- [Luật An ninh mạng 2025: các điểm chính – EY Việt Nam](https://www.ey.com/vi_vn/technical/tax/tax-and-law-updates/luat-an-ninh-mang-2025-cua-viet-nam-cac-diem-chinh-va-yeu-cau-tuan-thu)
