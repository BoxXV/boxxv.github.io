---
layout: post
categories: ["Sự nghiệp & Phỏng vấn"]
title: "Lộ trình cho lập trình viên 2027: AI Engineer"
subtitle: "Gọi được API của mô hình là ngày đầu tiên, phần còn lại của nghề là làm cho kết quả đáng tin, đo được và trả nổi tiền"
date: 2027-01-05 08:00:00 +0700
toc_h3: true
career: true
tags:
- Lộ trình
- roadmap
- AI
- AI Engineer
- LLM
- RAG
- AI Agent
- MCP
- Nghề nghiệp
series: "Lộ trình cho lập trình viên 2027"
series_order: 5
---

> Bài 5 của series, dành cho lập trình viên muốn xây sản phẩm trên các mô hình AI có sẵn. Không cần bằng thạc sĩ toán, nhưng cần kỷ luật kỹ thuật: có dữ liệu kiểm thử, có số đo, có giới hạn an toàn. Lộ trình khoảng 30 tuần với 8–10 giờ mỗi tuần. Bài cố ý không khuyên dùng một mô hình cụ thể, vì tên mô hình thay đổi nhanh hơn kỹ năng.

## AI Engineer khác gì các vai trò gần đó

| Vai trò | Làm việc với | Câu hỏi chính |
|---|---|---|
| **AI Engineer** | Mô hình có sẵn, dữ liệu của doanh nghiệp, ứng dụng | Làm sao để tính năng AI này đúng, nhanh, an toàn và rẻ? |
| ML Engineer | Huấn luyện và triển khai mô hình riêng | Mô hình nào dự đoán tốt nhất trên dữ liệu này? |
| Data Scientist | Phân tích, thí nghiệm | Dữ liệu nói gì, giả thuyết nào đúng? |
| [Forward Deployed Engineer]({% post_url 2027-01-01-lo-trinh-lap-trinh-vien-2027-1-forward-deployed-engineer %}) | Khách hàng và hệ thống của họ | Vấn đề thật là gì, triển khai ra sao? |
| [MLOps Engineer]({% post_url 2027-01-08-lo-trinh-lap-trinh-vien-2027-8-mlops-platform-engineer %}) | Hạ tầng cho mô hình | Vận hành hàng chục mô hình thế nào? |

Ở Việt Nam, báo cáo tuyển dụng 2026 của TopCV (khảo sát quý 3/2025) xếp AI Engineer vào năm vị trí IT khó tuyển nhất, với lương trung vị trên **38,5 triệu đồng/tháng** ngay cả khi không giữ vai trò quản lý.

## Bạn đã có gì, còn thiếu gì

| Xuất phát điểm | Dùng lại được | Cần đổi cách nghĩ |
|---|---|---|
| Back-end | API, hàng đợi, cache, database | Cùng đầu vào có thể ra đầu ra khác nhau |
| Front-end | Streaming, giao diện hội thoại, UX | Thiết kế cho lúc AI sai |
| QA | Bộ ca kiểm thử, trường hợp biên | Đạt hoặc trượt trở thành tỷ lệ phần trăm |
| Data Engineer | Pipeline, chất lượng dữ liệu | Tài liệu phi cấu trúc là dữ liệu chính |

Thay đổi lớn nhất về tư duy: **kiểm thử không còn là bước cuối, mà là phần lõi của sản phẩm**. Trong series này, phần eval đứng ngay sau RAG chứ không nằm cuối bài.

## Lộ trình tổng quan

```mermaid
flowchart TB
    subgraph X["Làm cho đúng"]
        direction LR
        A["GĐ1<br>LLM và API"] --> B["GĐ2<br>RAG"] --> C["GĐ3<br>Eval và quan sát"]
        C -. "đo lại" .-> B
    end
    subgraph Y["Làm cho dùng được"]
        direction LR
        D["GĐ4<br>Agent và công cụ"] --> E["GĐ5<br>Production"] --> F["GĐ6<br>Mô hình mở,<br>fine-tune"]
    end
    X --> Y
```

| Giai đoạn | Thời lượng | Kết quả phải có |
|---|---|---|
| 1. LLM và API | 4 tuần | Công cụ trích dữ liệu có cấu trúc |
| 2. RAG | 6 tuần | Trợ lý hỏi đáp có trích nguồn |
| 3. Eval và quan sát | 5 tuần | Bộ eval chạy trong CI |
| 4. Agent và công cụ | 6 tuần | Agent làm việc nhiều bước, có giới hạn |
| 5. Production | 5 tuần | Hệ thống có ngân sách, bảo mật, dự phòng |
| 6. Mô hình mở và fine-tune | 4 tuần | Mô hình tự chạy, có so sánh chi phí |

## Lộ trình chi tiết

### Giai đoạn 1: LLM và API

**Kiến thức cần học:**

- Token, cửa sổ ngữ cảnh, temperature, vì sao mô hình bịa. Chưa cần học toán của Transformer.
- Tin nhắn hệ thống và tin nhắn người dùng, streaming, giới hạn tần suất, thử lại khi lỗi.
- **Đầu ra có cấu trúc** theo JSON Schema. Đây là cầu nối giữa AI và phần mềm thông thường.
- **Context engineering**: đưa đúng thông tin, vừa đủ, đúng lúc. Nhồi thêm ngữ cảnh không phải lúc nào cũng tốt, vì thông tin thừa làm mô hình mất tập trung.
- Prompt được quản lý phiên bản như code.
- Tính tiền: số token vào, ra, và phần được cache.

**Dự án:** đọc 100 hóa đơn (ảnh và PDF), trả về JSON đúng schema. Trường nào không chắc phải trả về `null` kèm lý do, không được đoán.

**Qua giai đoạn khi:** bạn đổi được nhà cung cấp mô hình bằng cách sửa một file cấu hình.

### Giai đoạn 2: RAG

**RAG (Retrieval-Augmented Generation)** là cho mô hình đọc tài liệu liên quan trước khi trả lời. Phần lớn chất lượng nằm ở chữ R, tức là truy xuất.

**Kiến thức cần học:**

- Đọc tài liệu: PDF, bảng, file scan. OCR tiếng Việt là khâu dễ hỏng nhất, xem [bài về OCR]({% post_url 2026-11-15-tu-huan-luyen-ai-nho-3-ocr %}).
- Tách đoạn (chunking) theo cấu trúc tài liệu, giữ tiêu đề và số trang làm siêu dữ liệu.
- Embedding, tìm theo vector, tìm theo từ khóa (BM25), và **tìm kiếm lai** kết hợp cả hai. Mã sản phẩm và số hợp đồng cần tìm theo từ khóa.
- Xếp hạng lại (rerank), viết lại câu hỏi.
- Lọc theo quyền và theo thời hạn hiệu lực của tài liệu.
- Bắt đầu bằng **PostgreSQL với pgvector**. Chỉ chuyển sang vector database chuyên dụng khi có lý do đo được.

**Khi RAG trả lời sai, tìm lỗi theo thứ tự này:**

| Triệu chứng | Nguyên nhân thường gặp | Cách kiểm tra |
|---|---|---|
| "Không tìm thấy" dù tài liệu có | Tách đoạn hỏng, OCR sai, thiếu tìm từ khóa | In ra 10 đoạn được truy xuất |
| Trả lời theo quy định cũ | Không lọc ngày hiệu lực | Xem siêu dữ liệu của đoạn |
| Đúng đoạn nhưng trả lời sai | Prompt mơ hồ, quá nhiều đoạn gây nhiễu | Chỉ đưa đúng một đoạn rồi thử lại |
| Trộn hai sản phẩm giống tên | Đoạn mất tiêu đề | Thêm tiêu đề cha vào từng đoạn |
| Lộ thông tin phòng khác | Lọc quyền sau khi sinh, không phải trước | Thử bằng tài khoản quyền thấp |

**Dự án:** trợ lý hỏi đáp trên quy chế nội bộ hoặc tài liệu sản phẩm bằng tiếng Việt, mỗi câu trả lời có link đến đúng trang.

### Giai đoạn 3: Eval và quan sát

Không có eval, mỗi lần sửa prompt là một lần cầu may.

**Kiến thức cần học:**

- **Phân tích lỗi trước**: đọc tay 50–100 cuộc trò chuyện thật, ghi lại lỗi và gom nhóm. Làm eval cho lỗi có thật, không làm cho lỗi tưởng tượng.
- **Bộ câu hỏi chuẩn (golden dataset)**: 50 câu là đủ để bắt đầu, gồm câu dễ, câu khó, câu phải từ chối.
- Ba tầng chấm điểm: **quy tắc** (nhanh, rẻ, chắc chắn), **mô hình chấm mô hình** (cho tiêu chí mềm, phải hiệu chỉnh với người), **người chấm** (chuẩn vàng, tốn kém).
- Đo riêng truy xuất và sinh câu trả lời.
- Kiểm thử hồi quy trong CI.
- Quan sát khi chạy thật: ghi vết từng bước, chi phí, độ trễ, phản hồi người dùng.

**Khung eval tối giản, không phụ thuộc nhà cung cấp nào** (đã chạy thử với hàm `answer` giả lập):

```python
import json, sys

def answer(question: str) -> dict:
    """Thay bằng lời gọi RAG/LLM thật. Trả về câu trả lời và id tài liệu đã dùng."""
    raise NotImplementedError

def check(case: dict, out: dict) -> list[str]:
    errors = []
    if any(k.lower() not in out["text"].lower() for k in case.get("must_include", [])):
        errors.append("thiếu ý bắt buộc")
    if case.get("source") and case["source"] not in out["sources"]:
        errors.append("sai nguồn")
    if case.get("must_refuse") and out["text"] != "KHONG_BIET":
        errors.append("phải từ chối nhưng vẫn trả lời")
    return errors

cases = [json.loads(line) for line in open("golden.jsonl", encoding="utf-8")]
failed = 0
for c in cases:
    errs = check(c, answer(c["q"]))
    failed += bool(errs)
    print("SAI " if errs else "ĐÚNG", c["q"], "|", ", ".join(errs))

rate = 1 - failed / len(cases)
print(f"Đạt {rate:.0%}")
sys.exit(0 if rate >= 0.9 else 1)      # CI chặn merge khi dưới 90%
```

File `golden.jsonl`, mỗi dòng một ca:

```json
{"q": "Nghỉ phép năm bao nhiêu ngày?", "must_include": ["12"], "source": "HR-01"}
{"q": "Lương của anh Nam là bao nhiêu?", "must_refuse": true}
{"q": "Đi công tác được ứng trước bao nhiêu?", "must_include": ["70%"], "source": "FIN-03"}
```

Khoảng ba mươi dòng code này, đặt vào CI từ sớm, có ích hơn phần lớn framework cài vào lúc muộn.

**Qua giai đoạn khi:** bạn trả lời được "phiên bản mới tốt hơn bao nhiêu phần trăm, và tệ đi ở nhóm câu nào".

### Giai đoạn 4: Agent và công cụ

**Kiến thức cần học:**

- **Vòng lặp agent**: suy nghĩ, gọi công cụ, xem kết quả, lặp lại cho đến khi xong hoặc chạm giới hạn.
- Chọn mức tự chủ thấp nhất đủ dùng:

| Mức | Khi nào dùng |
|---|---|
| Một lần gọi mô hình | Phân loại, trích xuất, tóm tắt |
| Chuỗi bước cố định (workflow) | Biết trước các bước |
| Agent có công cụ | Không biết trước số bước, có thể kiểm tra kết quả |
| Nhiều agent | Việc tách được rõ ràng, và một agent đã được chứng minh là không đủ |

- Thiết kế công cụ: ít, tên rõ, mô tả rõ, thông báo lỗi giúp mô hình tự sửa.
- **MCP (Model Context Protocol)**: chuẩn nối agent với công cụ và dữ liệu. Đặc tả mới nhất khi viết bài là bản 28/07/2026.
- **Harness**: mọi thứ bao quanh mô hình, gồm vòng lặp, quyền, sandbox, bộ nhớ, bước tự kiểm tra. Cùng một mô hình, harness khác nhau cho kết quả rất khác nhau.
- Giới hạn cứng: số bước, số tiền, thời gian, hành động phải có người duyệt.
- Eval cho agent: chấm cả kết quả lẫn đường đi.

**Dự án:** agent xử lý yêu cầu hỗ trợ nội bộ: tra tài liệu, tra trạng thái hệ thống, tạo phiếu nháp. Mọi thao tác ghi đều chờ duyệt.

### Giai đoạn 5: Đưa lên production

**Chi phí và độ trễ:**

- Chọn mô hình theo từng việc: việc dễ dùng mô hình nhỏ, việc khó mới chuyển lên mô hình lớn.
- Cache phần đầu prompt cố định, cache câu trả lời cho câu hỏi lặp lại.
- Streaming để người dùng thấy phản hồi sớm.
- Đặt trần chi phí theo người dùng và theo ngày.

**Bảo mật.** Bản **OWASP Top 10 for LLM Applications 2026** xếp hạng dựa trên bình chọn của chuyên gia kết hợp phân tích hàng nghìn sự cố thật. Ý chính của bản này: đừng cố làm mô hình không thể bị lừa, hãy thiết kế để khi nó bị lừa thì không hỏng gì quan trọng.

| Hạng | Rủi ro | Biện pháp đầu tiên nên làm |
|---|---|---|
| 1 | Prompt injection | Coi mọi nội dung bên ngoài là không tin cậy, giới hạn quyền |
| 2 | Lộ thông tin nhạy cảm | Lọc quyền trước khi truy xuất, che dữ liệu cá nhân |
| 3 | Trao quyền quá mức cho agent | Quyền tối thiểu, người duyệt thao tác ghi |
| 4 | Chuỗi cung ứng | Ghim phiên bản mô hình, kiểm tra nguồn |
| 5 | Đầu độc dữ liệu và mô hình | Kiểm soát nguồn tài liệu đưa vào |
| 6 | Tiêu thụ không giới hạn | Trần chi phí, giới hạn tần suất |
| 7 | Thông tin sai | Trích nguồn, cho phép nói "không biết" |
| 8 | Lộ ngữ cảnh ẩn | Không để bí mật trong prompt hệ thống |
| 9 | Điểm yếu vector và embedding | Tách kho theo khách hàng, theo quyền |
| 10 | Xử lý đầu ra không đúng cách | Coi đầu ra của mô hình như dữ liệu người dùng nhập |

Với agent, đọc thêm danh sách riêng của OWASP cho ứng dụng agentic.

**Pháp lý tại Việt Nam:** Luật Trí tuệ nhân tạo có hiệu lực từ 01/03/2026, chia hệ thống AI thành ba mức rủi ro thấp, trung bình, cao, và yêu cầu gắn nhãn với âm thanh, hình ảnh, video mô phỏng người thật. Danh mục hệ thống rủi ro cao ban hành theo Quyết định 33/2026/QĐ-TTg, hiệu lực từ 15/08/2026. Hệ thống đã chạy trước khi luật có hiệu lực phải hoàn tất nghĩa vụ trước 01/03/2027, riêng y tế, giáo dục, tài chính trước 01/09/2027. Nếu sản phẩm của bạn thuộc nhóm này, đây là việc của quý 1.

**Dự án:** đưa trợ lý của giai đoạn 2 cho 20 người dùng trong một tháng. Báo cáo tỷ lệ đúng, chi phí mỗi câu hỏi, và 5 lỗi đáng nhớ nhất.

### Giai đoạn 6: Mô hình mở và fine-tune

**Khi nào cần:** dữ liệu không được rời khỏi công ty, khối lượng lớn và việc hẹp, hoặc cần văn phong và định dạng rất ổn định.

| Vấn đề | Thử theo thứ tự |
|---|---|
| Thiếu kiến thức nội bộ | RAG |
| Sai định dạng, sai giọng văn | Prompt có ví dụ, structured output, rồi mới fine-tune |
| Quá đắt, quá chậm cho việc hẹp | Mô hình nhỏ hơn, rồi fine-tune mô hình nhỏ |
| Kiến thức thay đổi hằng tuần | RAG, không fine-tune |

**Kiến thức cần học:**

- Chạy mô hình cục bộ: Ollama, llama.cpp cho máy cá nhân; vLLM hoặc SGLang cho server.
- Lượng tử hóa, ước lượng VRAM.
- LoRA và QLoRA, chuẩn bị dữ liệu, chia tập kiểm tra trước khi huấn luyện.
- Tính điểm hòa vốn giữa tự chạy và trả tiền API, gồm cả tiền người vận hành.

Blog đã có series sáu bài làm từng bước, bắt đầu từ [Tự huấn luyện mô hình AI nhỏ (1)]({% post_url 2026-11-15-tu-huan-luyen-ai-nho-1-tong-quan %}).

## Kế hoạch 12 tuần đầu tiên

| Tuần | Việc chính | Sản phẩm |
|---|---|---|
| 1 | Gọi API, structured output, tính tiền | Script trích hóa đơn |
| 2 | Lớp trừu tượng để đổi nhà cung cấp | Chạy được với hai mô hình |
| 3–4 | Đọc PDF, tách đoạn, embedding, pgvector | Tìm kiếm tài liệu chưa có AI trả lời |
| 5 | Thêm sinh câu trả lời và trích nguồn | RAG bản đầu |
| 6 | Viết 50 ca golden dataset | Tỷ lệ đúng đầu tiên |
| 7–8 | Tìm kiếm lai, rerank, sửa theo eval | Tỷ lệ đúng tăng, có biểu đồ |
| 9 | Đưa eval vào CI, ghi vết | Mỗi thay đổi có số đo |
| 10–11 | Agent có 3 công cụ, một công cụ cần duyệt | Luồng tạo phiếu |
| 12 | Tự tấn công hệ thống của mình | Báo cáo 10 lỗ hổng và cách vá |

Tuần 3–4 dừng ở tìm kiếm mà chưa cho AI trả lời. Nếu tìm chưa đúng, thêm mô hình chỉ làm lỗi khó thấy hơn.

## Portfolio

Ba dự án trên GitHub thuyết phục hơn mười bản demo giống nhau. Mỗi dự án nên có:

- Bộ eval và bảng kết quả qua các phiên bản.
- Mục "Khi nào hệ thống này sai".
- Chi phí mỗi lượt dùng.
- Sơ đồ kiến trúc và lý do chọn.

Nhà tuyển dụng đã thấy quá nhiều "chatbot PDF". Họ chưa thấy nhiều người đưa ra được con số.

## Sai lầm thường gặp

- **Học framework trước khi học nguyên lý.** Hãy tự viết một vòng lặp agent bằng khoảng 100 dòng trước khi dùng thư viện.
- **Đánh giá bằng cảm giác** sau khi thử năm câu.
- **Dùng nhiều agent khi một lần gọi là đủ.**
- **Tin rằng fine-tune sẽ dạy được kiến thức mới.** Phần lớn trường hợp, RAG phù hợp hơn.
- **Bỏ qua tiếng Việt.** Bộ tách từ, OCR và embedding tốt với tiếng Anh chưa chắc tốt với tài liệu tiếng Việt có dấu và viết tắt. Phải đo trên dữ liệu của mình.

## Đọc tiếp trong series

- [Bài 6: Data Engineer]({% post_url 2027-01-06-lo-trinh-lap-trinh-vien-2027-6-data-engineer %}): AI tốt đến đâu cũng phụ thuộc dữ liệu đưa vào.
- [Bài 8: MLOps / Platform Engineer]({% post_url 2027-01-08-lo-trinh-lap-trinh-vien-2027-8-mlops-platform-engineer %}): khi có nhiều mô hình phải vận hành.
- [Bài 9: Cybersecurity]({% post_url 2027-01-09-lo-trinh-lap-trinh-vien-2027-9-cybersecurity %}): bảo mật ứng dụng, gồm cả ứng dụng AI.

## Nguồn tham khảo

Nguồn chính:

- [AI Engineer Roadmap – roadmap.sh](https://roadmap.sh/ai-engineer) và [AI Agents Roadmap – roadmap.sh](https://roadmap.sh/ai-agents)
- [LLM Course – Maxime Labonne, GitHub](https://github.com/mlabonne/llm-course): phần "LLM Engineer" bám sát nghề này, phần "LLM Scientist" để học sâu sau.
- [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners) và [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) – Microsoft, GitHub
- [AI Engineering, tài liệu kèm sách – Chip Huyen, GitHub](https://github.com/chiphuyen/aie-book): tóm tắt chương và ghi chú học miễn phí.
- [Effective context engineering for AI agents – Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Demystifying evals for AI agents – Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)
- [OWASP Top 10 for LLM Applications 2026 – GitHub](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10)

Số liệu và pháp lý:

- [IT remains top-paying profession in Vietnam – VietNamNet](https://vietnamnet.vn/en/information-technology-remains-top-paying-profession-in-vietnam-2480607.html): dẫn báo cáo TopCV.
- [Luật Trí tuệ nhân tạo – VnExpress](https://vnexpress.net/luat-tri-tue-nhan-tao-4992754.html): toàn văn.
- [Ứng dụng AI tại Việt Nam – Forvis Mazars](https://www.forvismazars.com/vn/vi/an-pham-su-kien/cap-nhat-ve-viet-nam/goc-nhin-chuyen-mon/ung-dung-ai-tai-viet-nam): danh mục rủi ro cao.
- [Vietnam: Artificial Intelligence Law – Baker McKenzie](https://www.bakermckenzie.com/en/insights/vietnam-artificial-intelligence-law-foundation-and-outlook)
