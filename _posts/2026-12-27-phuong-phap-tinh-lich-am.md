---
layout: post
categories: ["C# & .NET"]
title: "Phương pháp để tính Lịch Âm"
subtitle: "Ba hướng lập trình lịch âm Việt Nam: bảng tra cứu, thuật toán thiên văn, thư viện có sẵn, kèm quy tắc tháng nhuận và khung thiết kế C#"
date: 2026-12-27 14:10:00 +0700
toc_h3: true
tags:
- Algorithm
- C#
- .NET
- API
- Lịch âm
- Thiên văn
---

> Bài này dành cho người muốn tự viết chức năng đổi ngày dương sang ngày âm Việt Nam và ngược lại. Nội dung gồm thuật ngữ tiếng Anh, ba phương pháp lập trình, quy tắc xác định tháng nhuận, khung thiết kế C# và các lỗi dễ gặp. Các mốc ngày trong bài đã được tính lại bằng thư viện thiên văn Astronomy Engine. Code C# chỉ minh họa thiết kế, chưa phải bản cài đặt hoàn chỉnh.

## Lịch âm tiếng Anh là gì?

| Tiếng Việt | Tiếng Anh | Ý nghĩa |
|---|---|---|
| Lịch âm | Lunar Calendar | Lịch dựa trên chu kỳ Mặt Trăng |
| Lịch âm dương | Lunisolar Calendar | Tháng theo Mặt Trăng, năm chỉnh theo Mặt Trời |
| Lịch dương | Solar Calendar / Gregorian Calendar | Lịch dương hiện đại |
| Âm lịch Việt Nam | Vietnamese Lunar Calendar | Lịch âm dùng tại Việt Nam |
| Âm lịch Trung Quốc | Chinese Calendar | Lịch âm dương Trung Quốc |
| Ngày âm lịch | Lunar Date | Ngày theo lịch âm |
| Tháng âm lịch | Lunar Month | Tháng theo lịch âm |
| Năm âm lịch | Lunar Year | Năm theo lịch âm |
| Năm nhuận âm lịch | Leap Lunar Year | Năm âm lịch có 13 tháng |
| Tháng nhuận | Leap Month | Tháng được thêm vào năm nhuận |

Nói chính xác, "lịch âm" của Việt Nam là **lịch âm dương**: ngày và tháng theo Mặt Trăng, còn tháng nhuận được thêm vào để năm không lệch khỏi mùa.

Lịch Việt Nam cũng không phải lịch Trung Quốc dịch sang tiếng Việt. Hai lịch dùng chung quy tắc nhưng khác múi giờ, nên có lúc lệch nhau một ngày, thậm chí một tháng.

## Ba phương pháp lập trình lịch âm

### Phương pháp 1: Bảng tra cứu (Lookup Table)

Tạo sẵn dữ liệu cho một khoảng thời gian, ví dụ 1900–2100, rồi lưu trong database hoặc file JSON. Khi người dùng chọn ngày dương, chương trình chỉ cần tìm dòng tương ứng.

```json
[
  {
    "solarDate": "2026-02-17",
    "lunarDay": 1,
    "lunarMonth": 1,
    "lunarYear": 2026,
    "isLeapMonth": false
  }
]
```

| Ưu điểm | Nhược điểm |
|---|---|
| Dễ lập trình | Phải chuẩn bị dữ liệu trước |
| Truy vấn rất nhanh | Muốn thêm năm thì phải thêm dữ liệu |
| Kết quả ổn định nếu dữ liệu chuẩn | Tốn dung lượng nếu lưu từng ngày |
| Không cần tính toán thiên văn | Dữ liệu sai thì kết quả sai theo |

Cách này phù hợp với ứng dụng có phạm vi năm cố định. Để giảm dung lượng, có thể chỉ lưu cho mỗi năm: ngày mùng 1 Tết, số ngày của từng tháng và vị trí tháng nhuận.

### Phương pháp 2: Tính toán thiên văn (Astronomical Algorithm)

Chương trình tự tính vị trí Mặt Trời và Mặt Trăng, rồi áp dụng quy tắc lịch. Có hai đại lượng cần tính.

**Ngày Sóc (New Moon)**

- **Sóc** là thời điểm Mặt Trăng và Mặt Trời có cùng kinh độ hoàng đạo, khi Mặt Trăng nằm gần giữa Trái Đất và Mặt Trời.
- Hai lần Sóc liên tiếp cách nhau trung bình khoảng 29,53 ngày.
- Ngày chứa thời điểm Sóc theo giờ Việt Nam (UTC+7) là ngày mùng 1.

**Trung khí (Principal Solar Terms)**

- Một năm có 24 tiết khí, cách nhau 15 độ kinh độ Mặt Trời. Trong đó có 12 **trung khí**, cách nhau 30 độ: 0°, 30°, 60°... **Đông Chí** là trung khí ở 270°.
- Trung khí tính theo kinh độ biểu kiến của Mặt Trời và cũng quy về ngày theo UTC+7.
- Trung khí dùng để xác định tháng 11 và tháng nhuận.

### Phương pháp 3: Thư viện hoặc API có sẵn

Đây là cách tích hợp nhanh nhất. Đặc điểm dưới đây lấy từ tài liệu của từng dự án, chưa chạy thử để so kết quả.

| Tài nguyên | Công nghệ | Đặc điểm |
|---|---|---|
| [Hồ Ngọc Đức](https://honguyenviet.com/amlich/calrules.html) | JavaScript / thuật toán | Tài liệu được nhiều thư viện dùng lại |
| [vnlunar](https://github.com/nguyen703/vnlunar) | Dart | Chuyển từ mã của Hồ Ngọc Đức, hỗ trợ 1800–2199 |
| [vn_lunar_calendar](https://github.com/vuhaininh/vn_lunar_calendar) | Python | Âm lịch, Can Chi, tiết khí, giấy phép MIT |
| [vn-lunar-calendar](https://github.com/FelixTNG/vn-lunar-calendar) | Rust, có bản JavaScript và Python | Thuật toán Meeus, 1900–2100, có C ABI để gọi từ C# |
| [Vietnamese Lunar Calendar API](https://apibox.io.vn/docs/lunar-calendar/) | REST API | Gọi qua HTTP, cần API key, 1800–2199 |

## Quy tắc xác định tháng âm và tháng nhuận

Các quy tắc sau theo tài liệu của Hồ Ngọc Đức:

1. Ngày đầu tháng âm là ngày chứa thời điểm Sóc.
2. **Đông Chí luôn nằm trong tháng 11 âm lịch.**
3. Đếm số tháng từ tháng 11 này đến ngay trước tháng 11 kế tiếp. Có 12 tháng thì không nhuận, có **13 tháng** thì phải có một tháng nhuận.
4. Chỉ khi có 13 tháng, **tháng đầu tiên sau tháng 11 mà không chứa trung khí** là tháng nhuận. Tháng này mang số của tháng liền trước.
5. Mọi phép tính dùng kinh tuyến 105° Đông, tức UTC+7.

Quy tắc 4 hay bị rút gọn thành "tháng không có trung khí là tháng nhuận". Cách nói đó **sai** nếu bỏ qua bước đếm 13 tháng.

### Ví dụ năm 2033: thiếu trung khí nhưng không nhuận

Tính theo UTC+7, giai đoạn 2033–2034 có ba tháng không chứa trung khí:

| Tháng bắt đầu | Có trung khí? | Kết quả |
|---|---|---|
| 23/09/2033 | Không | Tháng 9 thường, vì giữa hai Đông Chí 2032 và 2033 chỉ có 12 tháng |
| 22/12/2033 | Không | **Tháng 11 nhuận**, tháng thiếu trung khí đầu tiên trong chu kỳ 13 tháng |
| 19/02/2034 | Không | Tháng Giêng thường, vì chu kỳ này đã có tháng nhuận |

Chương trình chỉ tìm tháng thiếu trung khí sẽ báo nhuận sai vào tháng 9/2033. Đây là một ca kiểm thử tốt.

### Vì sao Việt Nam và Trung Quốc có lúc khác nhau

Quyết định 121-CP năm 1967 quy định âm lịch Việt Nam tính theo giờ chính thức, tức múi giờ thứ 7, có hiệu lực từ 01/01/1968. Trung Quốc tính theo kinh tuyến 120° Đông, tức UTC+8. Khi Sóc hoặc trung khí rơi vào khoảng 23 giờ đến 24 giờ ở Việt Nam, bên Trung Quốc đã sang ngày hôm sau.

| Năm | Tết Việt Nam | Tết Trung Quốc | Nguyên nhân |
|---|---|---|---|
| 1985 | 21/01/1985 | 20/02/1985 | Đông Chí 1984 rơi vào hai ngày khác nhau |
| 2007 | 17/02/2007 | 18/02/2007 | Sóc lúc 23:14 giờ Việt Nam |
| 2030 | 02/02/2030 | 03/02/2030 | Sóc lúc 23:08 giờ Việt Nam |
| 2053 | 18/02/2053 | 19/02/2053 | Sóc lúc 23:31 giờ Việt Nam |

Trường hợp 1985 đáng chú ý nhất. Đông Chí xảy ra lúc 23:23 ngày 21/12/1984 theo giờ Việt Nam, tức 00:23 ngày 22/12 theo giờ Bắc Kinh, còn Sóc rơi vào ngày 22/12 ở cả hai nơi. Vì vậy tháng 11 của hai nước lệch nhau một tháng, kéo theo Tết cũng lệch một tháng. Sau đó Việt Nam nhuận tháng 2 năm 1985 và hai lịch khớp trở lại.

## Các thuật toán cần tìm hiểu

| Thuật toán | Chức năng |
|---|---|
| Julian Day Number (JDN) | Đổi ngày dương lịch thành số ngày liên tục |
| Meeus New Moon Algorithm | Tính thời điểm Sóc |
| Solar Longitude Algorithm | Tính kinh độ Mặt Trời |
| Lunar Phase Calculation | Tính pha Mặt Trăng |
| Leap Month Detection | Xác định tháng nhuận |
| Solar-to-Lunar Conversion | Đổi dương lịch sang âm lịch |
| Lunar-to-Solar Conversion | Đổi âm lịch sang dương lịch |

Cuốn sách nên đọc là **Astronomical Algorithms** của Jean Meeus, tài liệu nền tảng cho các phép tính thiên văn. Theo trang phương pháp của Qelunai, chương 49 nói về pha Mặt Trăng và chương 25 nói về vị trí Mặt Trời.

## Quy trình lập trình lịch âm Việt Nam

```mermaid
flowchart TD
    A["Ngày dương lịch"] --> B["Đổi sang<br/>Julian Day Number"]
    B --> C["Tính ngày Sóc theo UTC+7"]
    C --> D["Tính kinh độ Mặt Trời,<br/>tìm Đông Chí<br/>và trung khí"]
    D --> E["Xác định hai tháng 11<br/>quanh ngày cần đổi"]
    E --> F{"Có 13 tháng?"}
    F -->|"Có"| G["Tìm tháng nhuận"]
    F -->|"Không"| H["Đánh số tháng"]
    G --> H
    H --> I["Ngày, tháng, năm,<br/>có nhuận hay không"]
```

### Cấu trúc thư viện C#

Nên tách thành một thư viện độc lập, không phụ thuộc giao diện hay database.

```text
VietnameseLunarCalendar/
│
├── Astronomy/
│   ├── JulianDay.cs
│   ├── NewMoonCalculator.cs
│   └── SolarLongitudeCalculator.cs
│
├── Calendar/
│   ├── LunarMonthCalculator.cs
│   ├── LeapMonthCalculator.cs
│   ├── SolarToLunarConverter.cs
│   └── LunarToSolarConverter.cs
│
├── Models/
│   ├── SolarDate.cs
│   └── LunarDate.cs
│
└── VietnameseLunarCalendar.cs
```

Model kết quả:

```csharp
public class LunarDate
{
    public int Day { get; set; }
    public int Month { get; set; }
    public int Year { get; set; }

    public bool IsLeapMonth { get; set; }
}
```

Cách gọi:

```csharp
var lunar = VietnameseLunarCalendar
    .SolarToLunar(new DateTime(2026, 2, 17));

var solar = VietnameseLunarCalendar
    .LunarToSolar(day: 1, month: 1, year: 2026, isLeapMonth: false);
```

Hàm `LunarToSolar` cần tham số `isLeapMonth`. Ví dụ năm 2025 có cả tháng 6 thường và tháng 6 nhuận, nên chỉ có ngày, tháng, năm thì chưa đủ để biết là ngày nào.

## Những lỗi dễ khiến chương trình tính sai

1. **Múi giờ.** Phải quy Sóc và trung khí về ngày theo UTC+7. Dùng UTC hoặc UTC+8 sẽ sai ở một số tháng.
2. **Tháng nhuận.** Không thể cứ 2–3 năm thêm một tháng theo lịch cố định. Phải đếm số tháng giữa hai Đông Chí rồi mới xét trung khí.
3. **Năm âm lịch.** Năm âm không trùng năm dương. Tết 2026 là ngày 17/02/2026, nên các ngày trước đó vẫn thuộc năm âm 2025.
4. **Độ chính xác thiên văn.** Công thức thiên văn cho kết quả theo giờ **TT** (Terrestrial Time), còn lịch dùng giờ **UT**. Hai loại giờ lệch nhau một khoảng **ΔT**, hiện hơn một phút, nên phải hiệu chỉnh. Khi Sóc hoặc trung khí rơi sát nửa đêm, sai số nhỏ cũng làm lệch cả ngày.
5. **Ngày trước năm 1968.** Quy định tính theo múi giờ thứ 7 có hiệu lực từ 01/01/1968. Với ngày cũ hơn, cần đối chiếu lịch sử thay vì chỉ tin công thức.

Các ngày nên đưa vào unit test: Tết 1985, 2007, 2026, 2030; tháng 2 nhuận năm 2023; tháng 6 nhuận năm 2025; tháng 11 nhuận năm 2033.

## Nên chọn hướng nào?

Với mục tiêu là một thư viện C# dùng lại được cho nhiều dự án:

| Tiêu chí | Bảng tra cứu | Thuật toán Meeus | API |
|---|---|---|---|
| Chạy offline | Có | Có | Không |
| Tự tính toán | Không | Có | Không |
| Mở rộng nhiều năm | Cần thêm dữ liệu | Có | Tùy API |
| Phụ thuộc bên ngoài | Không | Không | Có |
| Kiểm soát thuật toán | Thấp | Cao | Thấp |

**Lựa chọn của tôi: Meeus kết hợp thuật toán Hồ Ngọc Đức.** Phần thiên văn theo Meeus, phần quy tắc lịch theo tài liệu của Hồ Ngọc Đức, rồi viết lại bằng C#. Nên xem điều kiện sử dụng của mã gốc trước khi phát hành.

## Xác định phạm vi trước khi bắt đầu

Trước khi viết code, cần trả lời ba câu hỏi:

| Câu hỏi | Các lựa chọn |
|---|---|
| Mục tiêu là gì? | Chỉ đổi ngày âm và dương; thư viện C# .NET độc lập; hệ thống lịch vạn niên hoàn chỉnh |
| Cần chức năng nào? | Đổi âm dương hai chiều; tháng nhuận; Can Chi ngày, tháng, năm; 24 tiết khí; pha Mặt Trăng; ngày lễ, Tết truyền thống |
| Phạm vi năm nào? | 1900–2100; 1800–2200; rộng nhất có thể |

Từ câu trả lời, có thể xây dựng thư viện `VietnameseLunarCalendar` thuần C#, chạy offline, có unit test và đóng gói thành NuGet để dùng trong nhiều dự án.

## Phần đã và chưa kiểm chứng

- **Đã tính lại** bằng Astronomy Engine: các ngày Tết, giờ Sóc và Đông Chí, tháng nhuận nêu trong bài. Bốn năm Tết lệch nhau trong bảng khớp với tài liệu của Hồ Ngọc Đức. Riêng ví dụ 2033 theo giờ Việt Nam là kết quả tự tính, chưa đối chiếu với lịch in chính thức.
- **Chưa kiểm chứng:** độ chính xác của các thư viện và API ở phương pháp 3; trang honguyenviet.com không mở được lúc viết bài, nên quy tắc được đối chiếu qua bản tiếng Anh ở hai trang khác.

## Nguồn tham khảo

- [Computing the Vietnamese Lunar Calendar – Hồ Ngọc Đức, bản trên maphuong.com](https://maphuong.com/apps/amlich45/calrules_en.html)
- [Computing the Vietnamese lunar calendar – Hồ Ngọc Đức, Đại học Leipzig](https://informatik.uni-leipzig.de/%7Educ/amlich/calrules_en.html)
- [Thuật toán tính âm lịch – Hồ Ngọc Đức](https://honguyenviet.com/amlich/calrules.html)
- [Quyết định 121-CP năm 1967 về tính lịch và quản lý lịch của Nhà nước – Thư viện Pháp luật](https://thuvienphapluat.vn/van-ban/Linh-vuc-khac/Quyet-dinh-121-CP-tinh-lich-quan-ly-lich-cua-Nha-nuoc-18212.aspx?tab=7)
- [Rules for the Chinese Calendar – ytliu0](https://ytliu0.github.io/ChineseCalendar/rules.html)
- [Phương pháp tính theo Meeus – Qelunai](https://qelunai.com/en/phuong-phap/)
- [24 Solar Terms – ExcelNotes](https://excelnotes.com/24-solar-terms/)
- [Astronomy Engine – GitHub](https://github.com/cosinekitty/astronomy)
