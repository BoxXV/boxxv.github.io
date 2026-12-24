---
layout: post
categories: ["Trí tuệ nhân tạo & Dữ liệu"]
title: "Loại dữ liệu thân thiện với AI: JSON, Markdown, CSV, XML hay PDF?"
subtitle: "Chọn định dạng theo hình dạng dữ liệu, dựa trên các nghiên cứu năm 2026, tài liệu chính thức của OpenAI, Anthropic và số token tự đo"
date: 2026-12-24 14:30:00 +0700
toc_h3: true
tags:
- AI
- LLM
- RAG
- JSON
- Markdown
- CSV
- XML
- PDF
- WMS
---

> Không có định dạng tốt nhất cho mọi trường hợp. Dữ liệu nhiều cấp hợp với JSON, tài liệu và quy trình hợp với Markdown, bảng phẳng hợp với CSV hoặc bảng Markdown, còn PDF nên là bản gốc để đối chiếu. Bài này tổng hợp các nghiên cứu công bố hoặc cập nhật trong năm 2026 và tài liệu chính thức của OpenAI, Anthropic. Phần lớn nghiên cứu là bản thảo trên arXiv, có thể chưa qua bình duyệt. Số token là số tự đo, cách đo ghi rõ bên dưới.

## Chọn nhanh

| Dữ liệu đang có | Nên đưa cho AI dưới dạng | Lý do chính |
|---|---|---|
| Máy móc, đơn hàng, trạng thái có nhiều cấp | **JSON** | Giữ được quan hệ cha con, có JSON Schema để kiểm tra |
| Quy trình, hướng dẫn, quy tắc nghiệp vụ | **Markdown** | Có heading và danh sách, người và AI cùng đọc được |
| Bảng phẳng, ít dòng | **Bảng Markdown** hoặc **CSV** | Ít token, dễ đối chiếu theo cột |
| Bảng lớn, cần đếm, cộng, lọc | **CSV** hoặc **SQL**, để AI viết truy vấn | AI đếm trực tiếp trên văn bản dễ sai |
| Cấu hình, workflow | **YAML** | Gọn, dễ sửa tay |
| Báo cáo, bản vẽ, tài liệu scan | **Markdown đã trích xuất**, kèm PDF gốc | Trích xuất từ PDF có thể sai, cần bản gốc để kiểm tra |
| Prompt gồm nhiều tài liệu | Nội dung như trên, bọc trong **thẻ XML** | Tách rõ dữ liệu và chỉ dẫn |

## "Thân thiện với AI" nghĩa là gì

Một định dạng thuận tiện cho mô hình ngôn ngữ lớn (**LLM**) thường đạt bốn điều:

1. **Giữ được cấu trúc.** AI biết giá trị nào thuộc trường nào, đối tượng nào thuộc đối tượng nào.
2. **Tốn ít token.** Token là đơn vị văn bản mà mô hình đọc và tính phí. Phần cú pháp càng ít thì càng còn chỗ cho dữ liệu.
3. **Không cần đoán.** Văn bản thuần đọc được ngay. PDF scan phải qua nhận dạng ký tự (**OCR**) nên có thêm một chỗ để sai.
4. **Kiểm tra được.** Có schema để phát hiện dữ liệu thiếu hoặc sai kiểu trước khi đưa cho AI.

Không định dạng nào đứng đầu ở cả bốn. CSV ít token nhất nhưng không diễn tả được dữ liệu lồng nhau. XML diễn tả tốt và có schema chặt nhưng dài nhất.

## Các nghiên cứu mới nhất nói gì

### Mô hình mạnh: định dạng ít quan trọng hơn thường nghĩ

McMillan (tháng 2/2026) chạy 9.649 thử nghiệm trên 11 mô hình, giao việc viết câu lệnh SQL khi schema được lưu ở bốn định dạng.

| Định dạng | Độ chính xác trung bình (agent tự đọc file) |
|---|---:|
| YAML | 75,4% |
| Markdown | 74,9% |
| JSON | 72,3% |
| TOON | 72,3% |

Tính chung, chênh lệch này **không có ý nghĩa thống kê** (p = 0,484). Khoảng cách giữa nhóm mô hình hàng đầu và nhóm mã nguồn mở lớn hơn nhiều: 21 điểm phần trăm.

Tuy vậy, định dạng vẫn đáng chú ý khi dùng mô hình mã nguồn mở. Ở nhóm này, định dạng tốt nhất và kém nhất cách nhau 9,8 đến 20,1 điểm, so với 1,6 đến 5,4 điểm ở nhóm hàng đầu. Nghiên cứu chỉ dùng một bộ schema (TPC-DS) và 100 câu hỏi.

### Mô hình nhỏ đọc bảng: Markdown tốt, JSON kém

TQA-Bench (bản cập nhật tháng 6/2026) cho mô hình trả lời câu hỏi trên nhiều bảng liên quan nhau. Phần so sánh định dạng dùng ba mô hình cỡ 7 đến 8 tỷ tham số. Kết quả ở mức ngữ cảnh ngắn nhất (8K):

| Định dạng | Số token | Qwen2.5-7B | Qwen2.5-Coder-7B | Llama3.1-8B |
|---|---:|---:|---:|---:|
| Markdown | 5.400 | **49,9%** | **48,0%** | **46,6%** |
| CSV | 3.730 | 40,6% | 47,6% | 44,3% |
| HTML | 10.500 | 46,6% | 44,9% | 44,0% |
| JSON | 5.750 | 41,0% | 36,6% | 34,3% |

JSON có độ chính xác thấp nhất ở gần như mọi mô hình và độ dài. Vì vậy, với **bảng phẳng** và mô hình chạy cục bộ, không nên mặc định chọn JSON.

### Ô gộp và tiêu đề nhiều tầng

Nghiên cứu LTEM (tháng 10/2026) cho thấy với một bộ câu hỏi, Markdown, CSV và HTML đạt điểm gần như bằng nhau (0,808 đến 0,812). Nhưng Markdown chuẩn và CSV **không biểu diễn được ô gộp**, và kết quả giảm khi bảng có ô gộp hoặc tiêu đề nhiều tầng.

Cách xử lý thực tế: tách ô gộp, lặp lại giá trị ở từng dòng và ghép tiêu đề nhiều tầng thành một tên cột, ví dụ `Q1_Planned`, `Q1_Actual`. Nếu phải giữ nguyên bố cục, dùng bảng HTML.

### PDF: khâu trích xuất quyết định chất lượng

Hai nghiên cứu năm 2026 bổ sung cho nhau:

- **Trích xuất bảng.** Horn và Keuper thử 21 công cụ trên 451 bảng, đặt trong các trang PDF dựng sẵn để có đáp án chuẩn. Điểm trung bình trải từ 2,10 đến 9,55 trên thang 10. Công cụ tốt nhất vẫn có lỗi.
- **Hỏi đáp trên tài liệu.** Một nghiên cứu dùng 36 file PDF hành chính (1.706 trang) đo độ chính xác của hệ thống **RAG** (truy xuất tài liệu liên quan rồi mới trả lời). Đọc PDF theo cách đơn giản đạt 86,2%, Markdown do người biên tập đạt 91,3%, cấu hình chuyển đổi tự động tốt nhất đạt 94,1%.

Trong nghiên cứu thứ hai, riêng việc chia đoạn theo cấp tiêu đề và gắn đường dẫn mục vào từng đoạn đã nâng kết quả của cùng một công cụ từ 84,7% lên 91,2%. Đây là lý do nên giữ heading rõ ràng trong tài liệu. Phạm vi còn hẹp: một bộ tài liệu, 50 câu hỏi, một mô hình.

### AI đếm kém ở mọi định dạng

Trong thử nghiệm ONTO (tháng 4/2026) với 50 bản ghi mỗi lần hỏi, câu hỏi **đếm** chỉ đúng 15 đến 40%, dù dữ liệu ở dạng JSON, YAML hay dạng cột rút gọn. Trong khi đó, câu hỏi liệt kê và tìm giá trị lớn nhất đúng gần như tuyệt đối.

Đổi định dạng không giải quyết được việc này. Cần tổng, trung bình hay số lượng thì để AI viết SQL hoặc Python, rồi chạy trên dữ liệu gốc.

## Đo thử số token

Cùng một dữ liệu được ghi ra nhiều định dạng rồi đếm bằng bộ tách token `o200k_base` của OpenAI (thư viện `gpt-tokenizer` 4.1.2). Mô hình khác dùng bộ tách khác, nên hãy đọc theo **tỷ lệ**, không đọc theo số tuyệt đối.

**Bảng phẳng:** 100 đơn hàng, 6 cột, dữ liệu giả lập.

| Định dạng | Token | So với CSV |
|---|---:|---:|
| CSV | 1.913 | 1,00 |
| TOON | 2.018 | 1,05 |
| Bảng Markdown | 2.351 | 1,23 |
| JSON bỏ khoảng trắng | 3.403 | 1,78 |
| YAML | 4.322 | 2,26 |
| JSON có thụt dòng | 5.602 | 2,93 |
| XML có thụt dòng | 6.913 | 3,61 |

**Dữ liệu nhiều cấp:** một máy kèm lịch bảo trì và hai đơn hàng (ví dụ ở phần sau).

| Định dạng | Token | So với JSON bỏ khoảng trắng |
|---|---:|---:|
| JSON bỏ khoảng trắng | 84 | 1,00 |
| TOON | 88 | 1,05 |
| Markdown | 98 | 1,17 |
| YAML | 103 | 1,23 |
| JSON có thụt dòng | 146 | 1,74 |
| XML có thụt dòng | 172 | 2,05 |

Hai điều rút ra:

- Với bảng phẳng, JSON và XML tốn token vì **lặp lại tên trường ở mỗi dòng**.
- Bỏ khoảng trắng thừa giúp JSON giảm khoảng 40% token mà không mất dữ liệu. Nên lưu bản có thụt dòng cho người đọc và gửi bản rút gọn cho AI.

## Phân tích từng định dạng

### Bảng tổng hợp

Đánh giá dưới đây là định tính, nói về độ thuận tiện khi đưa dữ liệu cho AI, không phải điểm năng lực của mô hình.

| Định dạng | Mức phù hợp | Phù hợp nhất với | Điểm cần chú ý |
|---|---|---|---|
| `.json` | Rất tốt | Dữ liệu phân cấp, API, object lồng nhau | Tốn token với bảng phẳng lớn |
| `.md` | Rất tốt | Kiến thức, hướng dẫn, mô tả nghiệp vụ | Không có schema, không có ô gộp |
| `.yaml` | Rất tốt | Cấu hình, workflow | Sai thụt dòng là sai cấu trúc |
| `.csv` | Tốt | Bảng phẳng, danh sách, thống kê | Không có kiểu dữ liệu, không lồng nhau |
| `.sql` | Tốt | Schema cơ sở dữ liệu, truy vấn | Cần mô tả thêm ý nghĩa bảng và cột |
| `.xml` | Tốt | Dữ liệu có XSD, hệ thống cũ, bọc prompt | Dài nhất trong các định dạng văn bản |
| `.txt` | Tốt | Văn bản thuần, log | Không có cấu trúc để bám vào |
| `.html` | Khá tốt | Trang web, bảng có ô gộp | Nên bỏ menu, script và CSS |
| `.docx` | Khá | Tài liệu nghiệp vụ, báo cáo | Hình ảnh có thể bị bỏ qua |
| `.xlsx` | Khá | Bảng tính nhiều sheet | Có thể chỉ được đọc một phần |
| `.pdf` | Trung bình | Báo cáo, bản vẽ, hồ sơ giữ bố cục | Tốn token, bảng dễ trích xuất sai |
| `.jpg`, `.png` | Tùy nội dung | Sơ đồ, biểu đồ, ảnh hiện trường | Kiểm tra lại số và chữ nhỏ |

### JSON: dữ liệu nhiều cấp

```json
{
  "machine": {
    "machineNo": "MC001",
    "machineName": "CNC Machine 01",
    "status": "Running",
    "maintenance": {
      "lastDate": "2026-12-01",
      "nextDate": "2026-12-31",
      "intervalDays": 30
    },
    "production": {
      "orders": [
        { "orderNo": "ORD001", "quantity": 100, "completed": 60 },
        { "orderNo": "ORD002", "quantity": 200, "completed": 50 }
      ]
    }
  }
}
```

- **Điểm mạnh:** nhìn cấu trúc là biết đơn hàng thuộc máy nào. C#, JavaScript và Python đều đọc được ngay. Anthropic cũng khuyên dùng JSON khi AI cần theo dõi trạng thái có cấu trúc, như kết quả test hay tình trạng công việc.
- **Điểm yếu:** lặp tên trường, cú pháp nghiêm ngặt, file lớn khó đọc bằng mắt.
- **Khi AI xuất ra JSON:** đúng cú pháp chưa phải là đúng nội dung. Trong một benchmark tháng 4/2026 với 21 mô hình, GPT-5.4 xuất JSON hợp lệ 99,9% nhưng chỉ 48,6% câu trả lời đúng hoàn toàn mọi giá trị. Vẫn phải kiểm tra giá trị, không chỉ kiểm tra schema.

### Markdown: kiến thức và quy trình

```markdown
# Machine MC001

## Maintenance
- Last date: 2026-12-01
- Next date: 2026-12-31
- Interval: 30 days

## Production Orders

| Order No | Quantity | Completed |
|---|---:|---:|
| ORD001 | 100 | 60 |
| ORD002 | 200 | 50 |

## Business Rules
- Machine must stop during maintenance.
```

- **Điểm mạnh:** chứa được cả số liệu, quy tắc và lời giải thích. Heading giúp chia đoạn cho RAG. Dễ sửa, dễ quản lý bằng Git.
- **Điểm yếu:** không có cách chuẩn để kiểm tra dữ liệu. Không nên dùng làm nơi lưu chính cho dữ liệu mà phần mềm phải đọc và ghi.
- **Ví dụ áp dụng:** [quản lý tài liệu robot HIK và PUDU bằng Obsidian]({% post_url 2026-11-27-huong-dan-su-dung-obsidian-quan-ly-tai-lieu-robot-hik-pudu %}).

### CSV và SQL: bảng phẳng và dữ liệu lớn

```text
machineNo,machineName,status
MC001,CNC Machine 01,Running
MC002,CNC Machine 02,Stopped
```

- **Điểm mạnh:** ít token nhất, công cụ nào cũng đọc được.
- **Điểm yếu:** mọi giá trị đều là chữ. AI không biết `01` là số hay mã, cột `time` tính bằng giây hay phút. Quan hệ một nhiều phải tách thành nhiều file có khóa chung.
- **Cách dùng tốt:** kèm một file Markdown ngắn mô tả ý nghĩa, đơn vị và khóa của từng cột. Với dữ liệu lớn, đưa cho AI câu lệnh `CREATE TABLE`, vài dòng mẫu và quyền **chỉ đọc** để chạy truy vấn.

### XML: schema chặt và thẻ bọc prompt

```xml
<Machine>
  <MachineNo>MC001</MachineNo>
  <Status>Running</Status>
  <Orders>
    <Order>
      <OrderNo>ORD001</OrderNo>
      <Quantity>100</Quantity>
    </Order>
  </Orders>
</Machine>
```

XML hợp khi hệ thống đã dùng sẵn, ví dụ dịch vụ SOAP, hoặc khi cần kiểm tra bằng **XSD**. Nếu được chọn từ đầu và chỉ để AI đọc, JSON thường gọn hơn.

XML còn một vai trò khác: **bọc các phần của prompt**. Anthropic khuyên đặt từng tài liệu trong thẻ riêng kèm nguồn, đưa tài liệu dài lên trước và để câu hỏi ở cuối. Theo thử nghiệm của hãng, đặt câu hỏi ở cuối có thể tăng chất lượng trả lời tới 30%.

```xml
<documents>
  <document index="1">
    <source>quy-trinh-bao-tri.md</source>
    <document_content>(nội dung Markdown)</document_content>
  </document>
  <document index="2">
    <source>machines.json</source>
    <document_content>(nội dung JSON)</document_content>
  </document>
</documents>

Máy nào sắp đến hạn bảo trì? Trích dẫn quy định liên quan trước khi trả lời.
```

### PDF, Word và Excel: phụ thuộc vào công cụ đọc

Cùng một file có thể được xử lý khác nhau tùy nền tảng. Bảng dưới lấy từ tài liệu API, ứng dụng chat có thể khác.

| File | OpenAI (Responses API) | Claude API (document block) |
|---|---|---|
| PDF | Gửi cả văn bản và ảnh từng trang | Gửi cả văn bản và ảnh từng trang; riêng phần chữ khoảng 1.500 đến 3.000 token mỗi trang |
| Word | Chỉ lấy chữ, **bỏ qua hình và biểu đồ nhúng** | Không nhận trực tiếp, phải đổi sang văn bản hoặc PDF |
| Excel | Đọc tối đa **1.000 dòng đầu mỗi sheet**, kèm phần tóm tắt do mô hình tạo | Không nhận trực tiếp, phải đổi sang văn bản hoặc PDF |
| CSV | Xử lý như bảng tính, cùng giới hạn 1.000 dòng | Dùng trực tiếp như văn bản thuần |
| Markdown | Dùng như văn bản | Dùng trực tiếp như văn bản thuần |

Hệ quả là một file Excel 20.000 dòng có thể nhận được câu trả lời rất trôi chảy dựa trên 1.000 dòng đầu. Với file lớn, hãy dùng công cụ chạy code hoặc nạp vào cơ sở dữ liệu.

PDF vẫn cần thiết cho bản vẽ, hồ sơ có chữ ký và tài liệu scan. Nếu còn dữ liệu gốc dạng JSON, CSV hay Markdown, hãy đưa bản gốc đó thay vì chỉ có PDF. Với tài liệu scan tiếng Việt, xem thêm bài về [OCR tiếng Việt]({% post_url 2026-11-15-tu-huan-luyen-ai-nho-3-ocr %}).

### Có nên dùng TOON để tiết kiệm token

**TOON (Token-Oriented Object Notation)** là định dạng mới, chuyển đổi qua lại được với JSON và gộp tên trường lên đầu bảng. Trong phép đo ở trên, TOON gần bằng CSV. Nhưng khi dùng thật, kết quả không đơn giản như vậy:

- Trong nghiên cứu của McMillan, file TOON nhỏ hơn YAML khoảng 25%, nhưng tổng token khi agent làm việc lại **cao hơn 38%**. Một nguyên nhân là mô hình chưa quen cú pháp nên phải tìm kiếm nhiều lần.
- Một nghiên cứu khác về AI agent (tháng 5/2026) với năm cấu hình mô hình mở ghi nhận TOON giảm 2 đến 18% token nhưng mất khoảng 1 đến 9 điểm chính xác. Tác giả khuyên không dùng TOON làm mặc định cho agent nhiều lượt.

Vì vậy, chỉ nên thử TOON khi phải gửi nhiều bảng đồng nhất, và phải đo trên dữ liệu của chính mình.

## Thiết kế kho dữ liệu cho AI

Không cần chọn một định dạng duy nhất. Mỗi loại thông tin giữ ở dạng hợp nhất, rồi nối với nhau bằng mã chung như `machineNo`.

```mermaid
flowchart TD
    A["JSON<br>thông tin, quan hệ"] --> E
    B["Markdown<br>kiến thức, quy trình"] --> E
    C["PDF, ảnh<br>tài liệu gốc"] -->|"Trích xuất, kiểm tra"| B
    D["CSV, SQL<br>số liệu lớn"] --> F["Truy vấn<br>SQL hoặc Python"]
    E["Chia đoạn, lập chỉ mục,<br>truy xuất (RAG)"] --> G["LLM<br>phân tích, trả lời"]
    F --> G
    G --> H["Kết quả kèm nguồn"]
```

Số liệu lớn đi theo đường **truy vấn**, không đi theo đường chia đoạn. Cắt một bảng nghìn dòng thành nhiều đoạn sẽ làm AI chỉ thấy một phần khi tính tổng. Phần RAG được trình bày kỹ hơn trong bài [Lộ trình AI Engineer]({% post_url 2027-01-05-lo-trinh-lap-trinh-vien-2027-5-ai-engineer %}).

### Ví dụ cho hệ thống WCS/WMS và robot

```text
ai-data/
├── README.md                  # Có gì, đơn vị nào, cập nhật khi nào
├── schema/
│   └── machine.schema.json    # Định nghĩa và kiểm tra dữ liệu
├── data/
│   ├── machines.json          # Máy, robot, trạng thái, quan hệ
│   └── orders.csv             # Đơn hàng, lịch sử
├── docs/
│   ├── maintenance.md         # Quy trình bảo trì
│   └── error-codes.md         # Mã lỗi và cách xử lý
└── originals/
    └── layout-2026.pdf        # Bản vẽ gốc để đối chiếu
```

| Nội dung | Định dạng |
|---|---|
| Máy, robot, vị trí kho, trạng thái | JSON |
| Đơn hàng, lịch sử di chuyển, sản lượng | CSV hoặc SQL |
| Quy trình vận hành, mã lỗi, quy tắc nghiệp vụ | Markdown |
| Cấu hình luồng xử lý | YAML hoặc JSON |
| Bản vẽ mặt bằng, tài liệu của hãng | PDF gốc kèm Markdown trích xuất |

## Tám nguyên tắc quan trọng hơn định dạng

Một file JSON đặt tên trường mơ hồ vẫn khó hiểu hơn một file CSV được mô tả kỹ.

1. **Đặt tên rõ nghĩa.** `machineNo` tốt hơn `m1`.
2. **Ghi đơn vị.** Dùng `cycleTimeSec`, `widthMm`. Không trộn mm với cm, giây với phút.
3. **Thống nhất ngày giờ** theo ISO 8601, kèm múi giờ: `2026-12-24T14:00:00+07:00`.
4. **Phân biệt `0`, `null` và thiếu trường.** `0` là đo được bằng không, `null` là biết là chưa có, thiếu trường là không rõ. Ghi quy ước này vào tài liệu.
5. **Mô tả quan hệ** bằng mã ổn định: máy thuộc nhà máy nào, đơn hàng chạy trên máy nào.
6. **Có schema và mô tả từng trường.**
7. **Loại bỏ mâu thuẫn.** Nếu chu kỳ là 30 ngày mà ngày bảo trì kế tiếp cách 31 ngày, AI không biết nên tin số nào.
8. **Ghi nguồn và thời điểm cập nhật**, đồng thời bỏ mật khẩu, khóa API và dữ liệu cá nhân trước khi gửi đi.

Ví dụ một schema vừa kiểm tra dữ liệu, vừa giải thích cho AI:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Machine",
  "type": "object",
  "required": ["machineNo", "status", "cycleTimeSec"],
  "properties": {
    "machineNo": {
      "type": "string",
      "pattern": "^MC[0-9]{3}$",
      "description": "Mã máy, duy nhất trong toàn nhà máy"
    },
    "status": {
      "enum": ["Running", "Stopped", "Maintenance"],
      "description": "Trạng thái tại thời điểm updatedAt"
    },
    "cycleTimeSec": {
      "type": ["number", "null"],
      "minimum": 0,
      "description": "Thời gian một chu kỳ, tính bằng giây; null là chưa đo"
    },
    "updatedAt": {
      "type": "string",
      "format": "date-time"
    }
  }
}
```

## Tự kiểm tra trên dữ liệu của mình

Các nghiên cứu ở trên dùng dữ liệu tiếng Anh hoặc tiếng Bồ Đào Nha và mô hình khác nhau, nên thứ hạng có thể đổi với dữ liệu tiếng Việt. Một phép thử nhỏ là đủ để quyết định:

1. Chọn 20 đến 30 câu hỏi thật, có sẵn đáp án đúng. Gồm cả câu tra cứu, so sánh, tính tổng và câu mà dữ liệu **không** có đáp án.
2. Ghi cùng một dữ liệu ra hai hoặc ba định dạng.
3. Chạy trên đúng mô hình sẽ dùng, mỗi câu vài lần.
4. Ghi lại tỷ lệ đúng và số token.
5. Nếu kết quả gần nhau, chọn định dạng dễ bảo trì nhất.

## Kết luận

- **JSON** cho dữ liệu có cấu trúc nhiều cấp.
- **Markdown** cho kiến thức, quy trình và ngữ cảnh.
- **CSV hoặc SQL** cho bảng và dữ liệu lớn, để AI viết truy vấn thay vì tự đếm.
- **PDF** giữ làm bản gốc, kèm bản Markdown đã kiểm tra.

Nếu muốn nhiều AI như ChatGPT, Claude, Gemini, DeepSeek hay Qwen cùng đọc, hãy ưu tiên các định dạng mở và phổ biến này. Với mô hình mạnh, công sức bỏ ra để làm sạch dữ liệu, đặt tên rõ và mô tả quan hệ thường đáng giá hơn việc đổi từ định dạng này sang định dạng khác.

## Nguồn tham khảo

**Nghiên cứu**

- [Structured Context Engineering for File-Native Agentic Systems – McMillan, arXiv 2602.05447 (02/2026)](https://arxiv.org/abs/2602.05447)
- [TQA-Bench: Evaluating LLMs for Multi-Table Question Answering – arXiv 2411.19504 (bản 06/2026)](https://arxiv.org/abs/2411.19504)
- [LTEM: LLM-Friendly Table-Enhanced Markdown – arXiv 2610.29188 (10/2026)](https://arxiv.org/abs/2610.29188)
- [Benchmarking Document Parsers on Table Extraction – Horn và Keuper, arXiv 2603.18652 (bản 06/2026)](https://arxiv.org/abs/2603.18652)
- [From PDF to RAG-Ready – arXiv 2604.04948 (bản 05/2026)](https://arxiv.org/abs/2604.04948)
- [ONTO: A Token-Efficient Columnar Notation – arXiv 2604.17512 (04/2026)](https://arxiv.org/abs/2604.17512)
- [Notation Matters: Token-Optimized Formats in Agentic AI Systems – arXiv 2605.29676 (05/2026)](https://arxiv.org/abs/2605.29676)
- [The Structured Output Benchmark – arXiv 2604.25359 (04/2026)](https://arxiv.org/abs/2604.25359)

**Tài liệu chính thức**

- [File inputs – OpenAI](https://developers.openai.com/api/docs/guides/file-inputs)
- [PDF support – Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/pdf-support)
- [Prompting best practices, phần XML tags – Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/use-xml-tags)
