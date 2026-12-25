---
layout: post
categories: ["Trí tuệ nhân tạo & Dữ liệu"]
title: "Claude 3D Builds: mô tả bằng lời, nhận mô hình để in 3D"
subtitle: "Tài khoản nào dùng được, các bước từ ý tưởng đến file in, và so sánh với FreeCAD, Fusion, Tinkercad, Zoo, Meshy"
date: 2026-12-25 16:00:00 +0700
image: "img/2026/claude-3d-builds/claude-3d-builds-cover.png"
tags:
- AI
- Claude
- Anthropic
- Claude 3D Builds
- In 3D
- CAD
- FreeCAD
- So sánh
---

> **Claude 3D Builds** ra mắt bản beta ngày 21/12/2026: mô tả một vật bằng lời, Claude dựng mô hình 3D để chỉnh sửa, thử tải và xuất file in. Hiện chỉ các gói **Pro, Max, Ultra** dùng được; **Free, Team, Enterprise chưa có**. Bài này tổng hợp từ tài liệu của Anthropic và các hãng, tra cứu ngày 25/12/2026. Tôi chưa in thử sản phẩm nào từ công cụ này.

## Claude 3D Builds làm được gì

Đây là một loại **artifact** (sản phẩm mở cạnh khung chat, sửa được nhiều lần) dành cho vật thể thật: móc treo, kệ, hộp đựng, đồ chơi có bánh răng. Người dùng không cần biết **CAD** (phần mềm thiết kế kỹ thuật).

| Việc | Claude 3D Builds hỗ trợ |
|---|---|
| Bắt đầu | Mô tả bằng lời, ảnh chụp, bản phác thảo hoặc file CAD có sẵn |
| Chỉnh sửa | Nhắn trong chat, khoanh vùng cần sửa, nhập kích thước chính xác hoặc tự vẽ |
| Thử | Mô phỏng vật lý và ước tính chỗ dễ cong, gãy khi chịu tải |
| Làm ra vật thật | Danh sách chi tiết, các bước lắp, file in 3D; có cả mẫu in giấy để cắt gỗ, bìa |

Tính năng ra mắt cùng Claude Opus 5.6 và Sonnet 5.6. Anthropic cho biết hai model này nhìn hình và hình dung không gian tốt hơn trước.

## Tài khoản nào dùng được

| Gói | Dùng 3D Builds | Giá niêm yết (USD) |
|---|---|---|
| Free | **Không** | 0 |
| Pro | **Có** (beta) | 20/tháng, hoặc 200/năm |
| Max | **Có** (beta) | 100/tháng |
| Ultra | **Có** (beta) | 200/tháng |
| Team | **Chưa có** | Từ 25/người/tháng, hoặc 20 nếu trả theo năm |
| Enterprise | **Chưa có** | 20/người/tháng, cộng phí sử dụng |

- **Pro là gói rẻ nhất có 3D Builds.** Không phải mua thêm, nhưng mỗi thiết kế trừ vào hạn mức của gói và tốn hơn một cuộc chat thông thường.
- **Team và Enterprise:** Anthropic chỉ công bố Pro, Max, Ultra, chưa nói khi nào mở cho tài khoản công ty. Quản trị viên cũng không có nút nào để bật.
- **Có cả tài khoản công ty và cá nhân:** kiểm tra đang đăng nhập tài khoản nào. Đừng đưa bản vẽ của công ty vào tài khoản cá nhân khi chưa được phép.

### Đã có Pro, Max hoặc Ultra mà không thấy?

1. Vào **Settings > Capabilities**, bật **Cloud code execution and file creation** (giao diện mới ghi là **Create and edit files**).
2. Thoát chế độ chat ẩn danh (incognito). Ở đó Claude không tạo hay sửa thiết kế được.
3. Trên iPhone, iPad và Safari, cập nhật lên iOS hoặc Safari **26.2** trở lên.
4. Nếu báo lỗi WebGL 2, bật tăng tốc đồ họa của trình duyệt rồi khởi động lại.

Nên dùng bản web hoặc Claude Desktop. Ứng dụng iOS và Android vẫn chạy, nhưng không tự vẽ hình được và thiết kế lớn dễ chậm hoặc không mở nổi.

## Từ ý tưởng đến vật thật

<img src="/img/2026/claude-3d-builds/claude-3d-builds-cover.svg" alt="Bản vẽ nét của một móc treo tai nghe và chiếc móc đó đang được in 3D" title="Từ bản vẽ đến vật thể in 3D (hình minh họa, không phải ảnh chụp Claude 3D Builds)" style="width:100%">

<img src="/img/2026/claude-3d-builds/quy-trinh-3d-builds.svg" alt="Quy trình: mô tả vật, Claude dựng mô hình 3D, đo và chỉnh sửa, thử mô phỏng, cắt lớp, in 3D, thử thật; chưa ổn hoặc chưa vừa thì quay lại bước chỉnh sửa" title="Quy trình từ ý tưởng đến vật thật với Claude 3D Builds" style="width:100%">

### Bước 1: Đo trước khi mô tả

Ghi ra ba thứ: vật dùng để làm gì, kích thước nào bắt buộc phải khớp, và sẽ làm bằng cách nào. Với đồ in 3D, thêm tên máy in, cỡ bàn in và loại nhựa. Nên dùng thước kẹp cho những chỗ phải lắp vừa.

### Bước 2: Tạo thiết kế

Trong chat, yêu cầu Claude dùng **3D Builds**. Cách khác: rê chuột vào **Your library** hoặc **Artifacts** ở thanh bên, bấm **+** rồi chọn **3D Builds** (có thể nằm trong **More**). Bản đầu thường mất vài phút, vật phức tạp lâu hơn.

Nút và menu chỉ có tiếng Anh, còn chat thì dùng tiếng Việt được.

### Bước 3: Kiểm tra và chỉnh kích thước

| Công cụ | Dùng để |
|---|---|
| **Change** | Bấm hoặc khoanh một chỗ rồi tả điều muốn sửa |
| **Parts** | Chọn chi tiết và nhập số đo chính xác; đổi đơn vị trong **Units** |
| **Measure** | Đo khoảng cách |
| **Section**, **Explode** | Cắt ngang hoặc tách rời để xem bên trong |
| **Edit by hand** | Tự vẽ hình |
| Số phiên bản (ví dụ v3) | Quay lại bản cũ bằng **Restore this version** |

Chọn **Metric** trong **Units** để làm việc bằng milimét. Hãy đo lại mọi kích thước bắt buộc, đừng chỉ nhìn hình thấy hợp lý.

### Bước 4: Thử trước khi in

**Try it** đặt vật vào cảnh có mô phỏng vật lý. Muốn thử độ bền (stress test), nhắn trong chat kèm tải trọng cụ thể, ví dụ "thử với 1 kg treo ở đầu móc".

Kết quả chỉ là ước tính. Mỗi lần thử chỉ xét **một chi tiết**, không tính mối nối, nguy cơ lật hay va đập, và có thể chưa tính hết độ đặc bên trong bản in (infill).

### Bước 5: Tải file và in

1. Mở **Build it**. Không thấy bàn in thì bấm **Parts > View bed**.
2. Chọn máy in. Danh sách có một số máy Bambu, Prusa và Creality; máy khác thì chọn **Other** rồi nhập cỡ bàn in.
3. Bấm **Download 3MF**.
4. Mở file bằng **slicer** (phần mềm cắt lớp, chuyển mô hình thành lệnh cho máy in).
5. Xem lại hướng đặt, độ đặc, phần chống đỡ (support) rồi in.

Với móc và giá đỡ in bằng sợi nhựa, hướng đặt rất quan trọng: bản in thường yếu nhất ở chỗ các lớp dính vào nhau. Đặt vật sao cho lực không kéo tách các lớp, như chiếc móc nằm nghiêng ở hình minh họa phía trên.

Nếu đã sửa tay sau khi có hướng dẫn lắp, bấm **Update** để Claude cập nhật lại các bước. Máy in resin thì báo cho Claude để nhận file STL của từng chi tiết.

## Prompt mẫu

Các Prompt dưới đây do tôi soạn theo những thông tin Anthropic khuyên nên cung cấp, chưa chạy thử. Thay số đo bằng số của bạn.

**Móc treo tai nghe:**

```text
Dùng 3D Builds thiết kế móc treo tai nghe bắt vào tường.
- Phần đỡ dài 70 mm, rộng 34 mm, bo tròn để không hằn đệm tai nghe.
- Đầu móc vểnh lên 15 mm để tai nghe không trượt ra.
- Tấm lưng cao 110 mm, có 2 lỗ cho vít đường kính 4 mm.
- In bằng PETG trên máy có bàn in 220 x 220 mm, hạn chế support.
Thử tải 1 kg đặt ở đầu móc và cho tôi biết chỗ yếu nhất.
Thiếu số đo nào thì hỏi tôi trước khi dựng.
```

**In thử chỗ lắp ghép trước:**

```text
Trước khi in cả vật, tách riêng phần rãnh trượt thành một mẫu thử nhỏ.
Làm 3 mẫu với khe hở 0,2 mm, 0,3 mm và 0,4 mm, khắc số lên từng mẫu.
```

**Sửa file có sẵn:**

```text
Mở file STEP này trong 3D Builds.
Giữ nguyên vị trí 4 lỗ bắt vít. Chỉ tăng độ dày thành từ 2 mm lên 3 mm về phía ngoài.
Liệt kê những kích thước đã thay đổi.
```

## Chọn định dạng file nào

| Định dạng | Dùng khi | Lưu ý |
|---|---|---|
| **3MF** | In 3D | Giữ màu và thiết lập in; nên chọn đầu tiên |
| **STL** | Phần mềm 3D khác hoặc slicer cũ | Chỉ có hình dạng |
| **STEP** | Sửa tiếp trong FreeCAD, Fusion | Không kèm lịch sử dựng hình; không dùng được cho vật dạng lưới (mesh) như bản quét, tượng |

Xuất file tại **Share > Export**. Chiều ngược lại, 3D Builds mở được **STEP** (tối đa 400 MB), **STL**, **3MF**, **OBJ**, **DXF** và **SVG**. Định dạng CAD khác thì cần chuyển sang STEP trước.

File STEP có thể còn sót dữ liệu của chi tiết đã xóa. Thiết kế có phần cần giữ kín thì gửi STL hoặc 3MF.

## Giới hạn cần biết

- **Không thay cho kỹ sư.** Vật có thể làm người bị thương khi hỏng, như ghế, giá treo trên cao hay phụ tùng xe, cần người có chuyên môn kiểm tra và phải thử tải thật.
- **Có thứ Claude từ chối làm:** vũ khí, kể cả mô hình và đạo cụ, và nhân vật có bản quyền.
- **Người chỉ có quyền xem không tải file được.** Nếu dùng Pro, Max hoặc Ultra, họ thường có thể chọn **Duplicate** rồi tải từ bản sao. Nếu không, chủ thiết kế phải gửi file.
- **Vẫn là bản beta.** Nút bấm, hạn mức và gói được dùng có thể thay đổi.

## So sánh với công cụ khác

| Công cụ | Cách làm việc | Chi phí để bắt đầu | File ra chính |
|---|---|---|---|
| **Claude 3D Builds** | Chat, chỉnh trực tiếp | Từ gói Pro, 20 USD/tháng | 3MF, STL, STEP |
| **Tinkercad** | Kéo thả khối trên web | Miễn phí | STL, OBJ, SVG |
| **FreeCAD** | CAD tham số, cài trên máy, có Python | Miễn phí, mã nguồn mở | STEP, STL, OBJ và nhiều loại khác |
| **Autodesk Fusion** | CAD tham số chuyên nghiệp | Bản cá nhân miễn phí, có điều kiện | STEP, STL |
| **Zoo Design Studio** | AI viết mô hình CAD dạng code, sửa được | Có gói miễn phí; gói Plus 20 USD/tháng | STEP, STL, OBJ |
| **Meshy** | AI tạo lưới 3D từ chữ hoặc ảnh | Có gói miễn phí; gói Pro 20 USD/tháng | GLB, FBX, OBJ, STL, 3MF |

**CAD tham số** nghĩa là kích thước và các bước dựng được lưu lại, đổi một số thì cả mô hình cập nhật theo.

Điều kiện đáng chú ý:

- **Fusion bản cá nhân** dành cho mục đích phi thương mại, thu nhập từ thiết kế dưới 1.000 USD/năm, tối đa 10 thiết kế sửa được cùng lúc. Mô phỏng trên đám mây chỉ có ở bản trả phí.
- **FreeCAD** vừa ra bản 26.3 ngày 03/12/2026 và có sẵn công cụ phân tích độ bền (FEM).
- **Zoo** gói miễn phí có khoảng 20 phút AI mỗi tháng. Theo các bài đánh giá tháng 10 và 11/2026, Zoo được dùng thiết kế ở gói này để huấn luyện AI và không có nút từ chối.
- **Meshy** gói miễn phí có 100 credit/tháng. Theo một bài đánh giá ngày 10/12/2026, gói này chỉ tải được 10 mô hình mỗi tháng từ model cũ, theo giấy phép CC BY 4.0 (phải ghi nguồn).

### Nên chọn công cụ nào

| Nhu cầu | Gợi ý |
|---|---|
| Cần một món đồ in dùng trong nhà, không biết CAD, đã có gói Pro trở lên | **Claude 3D Builds** |
| Trẻ em hoặc người mới muốn tự tay học dựng hình, không tốn tiền | **Tinkercad** |
| Cần bản vẽ kỹ thuật, sửa thông số lâu dài, dữ liệu nằm trên máy mình | **FreeCAD** |
| Làm sản phẩm chuyên nghiệp, có gia công CNC | **Fusion** bản trả phí |
| Muốn AI dựng chi tiết cơ khí và giữ mô hình sửa được dưới dạng code | **Zoo** |
| Tượng, nhân vật tự sáng tác, đồ trang trí, tài nguyên game | **Meshy** |

Có thể kết hợp: phác nhanh bằng Claude 3D Builds, xuất STEP rồi hoàn thiện trong FreeCAD hoặc Fusion. Do STEP không kèm lịch sử dựng hình, phần cần sửa nhiều có thể phải dựng lại.

Đây là nhận định dựa trên tài liệu, không phải kết quả chạy cùng một đề bài trên cả sáu công cụ.

## Câu hỏi thường gặp

**Không có máy in 3D thì dùng được không?**
Được. Claude có thể đưa danh sách vật liệu, các bước lắp và mẫu in giấy để cắt gỗ hoặc bìa. Cũng có thể gửi file STL, 3MF cho dịch vụ in 3D.

**Có dùng qua API được không?**
Tài liệu của Anthropic chỉ nhắc đến web, Claude Desktop, iOS và Android, không nhắc đến API.

**Có nên nâng cấp lên Pro chỉ vì tính năng này?**
Nếu chỉ cần vài món đơn giản, thử Tinkercad trước vì miễn phí. Pro đáng cân nhắc hơn khi bạn cũng dùng Claude cho việc khác.

## Nguồn tham khảo

**Anthropic:**

- [Turn ideas into physical objects with Claude 3D Builds – Claude](https://claude.com/resources/articles/claude-3d-builds) (21/12/2026)
- [Get started with Claude 3D Builds – Claude Help Center](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds)
- [Design 3D parts in Claude – Claude Changelog](https://claude.com/changelog/design-3d-parts-in-claude)
- [Plans & pricing – Claude](https://claude.com/pricing)

**Công cụ so sánh:**

- [Download – FreeCAD](https://www.freecad.org/download/) và [Feature list – FreeCAD Wiki](https://wiki.freecad.org/Feature_list)
- [Fusion for personal use – Autodesk](https://www.autodesk.com/products/fusion-360/personal)
- [The 10 Document Limit for Personal Use – Autodesk](https://www.autodesk.com/products/fusion-360/blog/the-10-document-limit-for-personal-use-explained-in-7-steps/)
- [STEP export stays in Fusion for personal use – Autodesk](https://www.autodesk.com/products/fusion-360/blog/changes-to-fusion-360-for-personal-use/) (2020)
- [Tinkercad: The Online Software to Start 3D Modeling – 3Dnatives](https://www.3dnatives.com/en/tinkercad-all-you-need-to-know-120320204)
- [Pricing – Zoo](https://zoo.dev/pricing), số phút và điều khoản dữ liệu theo [Best AI CAD Software 2026 – AI BIM Tool](https://aibimtool.com/blog/best-ai-cad-software) và [Best AI CAD Generator – TechDraw AI](https://techdrawai.com/blog/best-ai-cad-generator)
- [Meshy pricing & review – Voyager](https://voyager.so/blog/meshy-ai-review) (10/12/2026) và [What Is Meshy AI? – Artificial Studio](https://app.artificialstudio.ai/articles/what-is-meshy-ai)
