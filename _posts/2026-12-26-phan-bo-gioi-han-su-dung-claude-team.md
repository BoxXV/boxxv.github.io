---
layout: post
categories: ["Trí tuệ nhân tạo & Dữ liệu"]
title: "Cách phân bổ giới hạn sử dụng Claude Team để đủ việc cả tuần, không bỏ phí"
subtitle: "Chia theo phiên 5 giờ, theo ngày, theo tuần, và cách tính lại khi có thêm một lượt reset"
date: 2026-12-26 15:30:00 +0700
toc_h3: true
tags:
- AI
- Claude
- Anthropic
- Claude Team
- Claude Code
- Giới hạn sử dụng
- Token
- Năng suất
---

> **Tóm tắt:** dành 16% giới hạn tuần cho mỗi ngày làm việc, tổng 80%. Giữ 20% còn lại làm dự phòng, và chỉ mở cho việc cá nhân khi đã chắc chắn thừa: tối Thứ 2 và tối Thứ 3, hoặc một phần vào cuối tuần. Nếu có một lượt reset, để dành đến khi thanh tuần gần đầy mà vẫn còn vài ngày mới tới kỳ reset. Bài dành cho người dùng Claude Team ở chỗ làm, với giới hạn tuần reset lúc 00:00 Thứ 4. Quy định của Anthropic được tra cứu ngày 26/12/2026; các mức phần trăm là đề xuất của tôi, không phải số liệu của Anthropic.

## Hai giới hạn chạy song song

Claude Team có hai thanh giới hạn, xem tại **Cài đặt → Mức sử dụng**. Mỗi tin nhắn trừ vào cả hai, và thanh nào đầy trước sẽ chặn bạn trước.

| | Phiên 5 giờ | Giới hạn tuần |
|---|---|---|
| **Bắt đầu tính** | Từ tin nhắn đầu tiên bạn gửi | Theo giờ cố định gắn với tài khoản |
| **Reset** | Đúng 5 giờ sau tin nhắn đầu tiên | Mỗi tuần một lần, trong bài là 00:00 Thứ 4 |
| **Dùng để** | Chia việc trong ngày | Chia việc giữa các ngày |

- **Không có giới hạn cá nhân theo ngày.** Mốc 5 giờ là của phiên, và một ngày có thể có nhiều phiên. "Phân bổ theo ngày" là mức bạn tự đặt ra từ giới hạn tuần.
- **Giờ reset tuần khác nhau giữa các tài khoản.** Nếu của bạn không phải 00:00 Thứ 4, hãy đổi ngày trong [công cụ tính](#công-cụ-tính-nhanh) bên dưới.
- **Phần chưa dùng coi như mất.** Tài liệu của Anthropic không nhắc đến việc cộng dồn sang tuần sau.
- **Dùng chung một giới hạn.** Chat trên web, ứng dụng Claude và Claude Code đều trừ vào cùng một chỗ.

### Vì sao tính bằng phần trăm, không tính bằng token

Anthropic không công bố số token của gói Team. Họ chỉ cho biết mức tương đối: mỗi phiên, ghế **Standard** được gấp 1,25 lần gói Pro, còn ghế **Premium** được gấp 6,25 lần. Lượng tiêu hao của một tin nhắn còn tùy vào độ dài cuộc chat, model, mức suy luận (effort) và công cụ đang bật. Vì vậy, phần trăm trên trang Mức sử dụng là đơn vị duy nhất đủ tin cậy để lập kế hoạch.

### Đo một phiên bằng bao nhiêu phần trăm của tuần

Đây là con số quan trọng nhất để chia ngân sách. Ghi lại hai thanh ở đầu và cuối một phiên làm việc, rồi tính:

```text
k = (% tuần tăng thêm) ÷ (% phiên tăng thêm) × 100
```

Ví dụ: thanh phiên tăng từ 0% lên 50%, thanh tuần tăng từ 20% lên 25%. Khi đó k = 5 ÷ 50 × 100 = **10%**, tức một phiên dùng hết sẽ tốn 10% của tuần, và cả tuần tương đương khoảng 10 phiên đầy.

Các ví dụ trong bài đều giả định **k = 10%**. Con số của bạn có thể khác, nên hãy đo hai, ba phiên rồi lấy trung bình.

## Phân bổ khi không có lượt reset

Nguyên tắc: **công ty trước, cá nhân sau**. Trong giờ hành chính, giới hạn dành cho việc công ty. Việc cá nhân chỉ dùng phần chắc chắn thừa.

### Theo tuần: việc cá nhân dồn vào buổi tối

Tuần giới hạn chạy từ Thứ 4 đến hết Thứ 3, nên bảng cũng xếp theo thứ tự đó.

| Ngày | Việc công ty | Việc cá nhân | Thanh tuần cuối ngày | Tổng dùng trong ngày |
|---|---|---|---|---|
| **Thứ 4** | 16% | 0% | 16% | 16% |
| **Thứ 5** | 16% | 0% | 32% | 16% |
| **Thứ 6** | 16% | 0% | 48% | 16% |
| **Thứ 7, Chủ nhật** | 0% | 0% | 48% | 0% |
| **Thứ 2** | 16% | 8%, buổi tối | 72% | 24% |
| **Thứ 3** | 16% | 12%, buổi tối | 100% | 28% |
| **Tổng** | **80%** | **20%** | | **100%** |

<div style="overflow-x:auto"><img src="/img/2026/claude-gioi-han-su-dung/phan-bo-tuan.svg" alt="Biểu đồ bậc thang: mức dùng cộng dồn tăng 16% mỗi ngày làm việc từ Thứ 4, thêm 8% tối Thứ 2 và 12% tối Thứ 3 để đạt 100%" title="Phân bổ giới hạn tuần theo ngày" style="width:100%;min-width:600px"></div>

Cột "Thanh tuần cuối ngày" là **mức trần để so sánh**. Nếu cuối Thứ 6 thanh tuần ở 60% thay vì 48%, bạn đang dùng quá 12%, và phần dự phòng đã hụt đi chừng đó.

### Theo ngày

Với k = 10%, mức 16% một ngày tương đương 1,6 phiên đầy. Nếu gửi tin đầu tiên lúc 8:00, giờ hành chính chạm hai phiên:

| Phiên | Mức nên dùng cho việc công ty | Loại việc phù hợp |
|---|---|---|
| **8:00–13:00** | Khoảng 80% của phiên (8% tuần) | Việc nặng: lập kế hoạch, code, phân tích |
| **13:00–18:00** | Khoảng 80% của phiên (8% tuần) | Làm tiếp, review, viết tài liệu |

**Mở phiên sớm khi hay bị chặn giữa buổi.** Giờ gửi tin đầu tiên quyết định giờ hành chính của bạn chạm được mấy phiên:

| Tin đầu tiên | Các phiên | Số phiên chạm giờ hành chính |
|---|---|---|
| 8:00 | 8:00–13:00, 13:00–18:00 | 2 |
| 6:30 | 6:30–11:30, 11:30–16:30, 16:30–21:30 | 3 |

Phiên mới chỉ bắt đầu khi bạn gửi tin tiếp theo, nên bảng trên giả định bạn nhắn ngay khi phiên cũ kết thúc. Cách này giúp đỡ bị chặn trong ngày, nhưng **không làm giới hạn tuần tăng thêm**. Một câu ngắn là đủ để mở phiên; xem các mẫu trong bài [câu lệnh khởi đầu ngày mới với Claude]({% post_url 2026-11-27-cau-lenh-prompt-khoi-dau-ngay-moi-voi-claude %}).

### Khi nào mới là "chắc chắn thừa"

Trước khi dùng cho việc cá nhân, tính ba bước:

1. **Còn lại** = 100% − mức tuần đã dùng.
2. **Phần công ty còn cần** = số ngày làm việc còn lại × 16%.
3. **Phần thừa** = còn lại − phần công ty còn cần. Trừ thêm một khoản đệm bằng 25% phần công ty còn cần, phòng khi có việc gấp.

Ví dụ lúc 17:00 Thứ 2, thanh tuần ở 64%: còn lại 36%, công ty cần 16% cho Thứ 3, thừa 20%. Trừ đệm 4%, phần an toàn là **16%**.

```mermaid
flowchart TD
    A["Muốn dùng cho<br>việc cá nhân"] --> B{"Đã hết giờ<br>hành chính?"}
    B -- "Chưa" --> X["Để dành<br>cho công ty"]
    B -- "Rồi" --> C{"Còn thừa sau khi trừ<br>phần công ty và đệm?"}
    C -- "Không" --> X
    C -- "Có" --> D{"Các tối sau có<br>dùng hết phần thừa?"}
    D -- "Có" --> E["Chờ đến<br>tối Thứ 2, Thứ 3"]
    D -- "Không" --> F["Dùng ngay phần<br>vượt sức chứa"]
```

### Tối Thứ 3 không chứa được nhiều như bạn nghĩ

Dồn việc cá nhân vào tối Thứ 3 là hợp lý, vì lúc đó việc công ty của tuần đã xong. Nhưng **giới hạn phiên vẫn áp dụng**, nên bạn không thể dùng hết phần thừa trong một lần.

<div style="overflow-x:auto"><img src="/img/2026/claude-gioi-han-su-dung/phien-ngay-thu-3.svg" alt="Dòng thời gian Thứ 3: phiên 1 từ 8:00 đến 13:00, phiên 2 từ 13:00 đến 18:00, phiên 3 từ 18:00 đến 23:00, phiên 4 bắt đầu 23:00; việc cá nhân từ 17:00" title="Các phiên 5 giờ trong ngày Thứ 3" style="width:100%;min-width:600px"></div>

| Khung giờ | Dùng được thêm (k = 10%) |
|---|---|
| 17:00–18:00, phần còn lại của phiên 2 | Khoảng 2% |
| 18:00–23:00, một phiên đầy | Khoảng 10% |
| **Tổng nếu ngủ lúc 23:00** | **Khoảng 12%** |
| 23:00–0:00, phiên mới | Tối đa thêm 10%, thực tế khó dùng hết trong một giờ |

Vì vậy, thừa 20% mà chỉ chờ tối Thứ 3 thì sẽ bỏ phí khoảng 8%. Bảng phân bổ ở trên chuyển 8% đó sang **tối Thứ 2**. Nếu muốn làm vào Thứ 7, Chủ nhật, xem phương án ngay dưới đây.

Để tối Thứ 3 trôi chảy, hãy chuẩn bị sẵn danh sách việc cá nhân từ trước, kèm file và mô tả rõ ràng. Việc dài và độc lập, như viết tài liệu hay làm một tính năng nhỏ, hợp với khung này hơn những câu hỏi lắt nhắt.

### Theo tuần: làm việc cá nhân vào cuối tuần

Nếu cuối tuần mới có thời gian cho việc cá nhân, bạn vẫn giữ 80% cho công ty và chuyển phần lớn 20% còn lại sang Thứ 7, Chủ nhật.

Điểm khác biệt là cuối tuần nằm **giữa** tuần giới hạn: sau đó vẫn còn Thứ 2 và Thứ 3 phải làm việc công ty. Vì vậy chưa thể dùng hết phần thừa, mà phải giữ lại khoản đệm:

| Tính vào tối Thứ 6 | Mức |
|---|---|
| Còn lại (thanh tuần ở 48%) | 52% |
| Giữ cho công ty, Thứ 2 và Thứ 3 | 32% |
| Đệm 25% của phần công ty | 8% |
| **Dùng được cho cả cuối tuần** | **12%** |

Đến 17:00 Thứ 3, việc công ty đã xong nên 8% đệm cũng được mở ra. Tối Thứ 3 chứa được khoảng 12%, đủ để dùng hết.

| Ngày | Việc công ty | Việc cá nhân | Thanh tuần cuối ngày | Tổng dùng trong ngày |
|---|---|---|---|---|
| **Thứ 4** | 16% | 0% | 16% | 16% |
| **Thứ 5** | 16% | 0% | 32% | 16% |
| **Thứ 6** | 16% | 0% | 48% | 16% |
| **Thứ 7** | 0% | 6% | 54% | 6% |
| **Chủ nhật** | 0% | 6% | 60% | 6% |
| **Thứ 2** | 16% | 0% | 76% | 16% |
| **Thứ 3** | 16% | 8%, buổi tối | 100% | 24% |
| **Tổng** | **80%** | **20%** | | **100%** |

<div style="overflow-x:auto"><img src="/img/2026/claude-gioi-han-su-dung/phan-bo-tuan-cuoi-tuan.svg" alt="Biểu đồ bậc thang: 16% mỗi ngày làm việc, thêm 6% Thứ 7, 6% Chủ nhật và 8% tối Thứ 3 để đạt 100%" title="Phân bổ giới hạn tuần khi làm việc cá nhân cuối tuần" style="width:100%;min-width:600px"></div>

**Mốc cần nhớ là 60%.** Sáng Thứ 2, thanh tuần không nên vượt mức này. Nhờ vậy, phần dùng được cho cuối tuần tính rất nhanh: lấy 60% trừ đi mức đã dùng vào tối Thứ 6.

| Thanh tuần tối Thứ 6 | Dùng được cho cả cuối tuần | Quy ra phiên (k = 10%) |
|---|---|---|
| 35% | 25% | 2,5 phiên |
| 48%, đúng kế hoạch | 12% | Hơn 1 phiên |
| 55% | 5% | Nửa phiên |
| Từ 60% | 0% | Để dành cho công ty |

- **Dồn vào một buổi cũng được.** 12% là hơn một phiên đầy, nên có thể làm trọn trong Thứ 7 thay vì chia đôi.
- **Đặt điểm dừng trước khi bắt đầu.** Cuối tuần không có việc công ty chen vào nên rất dễ dùng quá tay. Việc dài trong Claude Code nên chia nhỏ và xem lại thanh tuần sau mỗi phần.
- **Lỡ vượt 60%** thì bớt việc cá nhân tối Thứ 3 đúng bằng phần vượt. Vượt 68% là đã lấn vào phần của công ty.

**Nên chọn cách nào?**

| | Dồn vào buổi tối | Cuối tuần |
|---|---|---|
| **Việc cá nhân nằm ở** | Tối Thứ 2 (8%), tối Thứ 3 (12%) | Thứ 7, Chủ nhật (12%), tối Thứ 3 (8%) |
| **Rủi ro cho việc công ty** | Thấp nhất, vì tuần làm việc gần xong | Cao hơn, vì còn hai ngày làm việc phía sau |
| **Hợp với** | Việc ngắn, đã chuẩn bị sẵn | Việc cần tập trung nhiều giờ liền |
| **Nên tránh khi** | Buổi tối bận | Thứ 2, Thứ 3 có việc gấp hoặc hạn chót |

## Phân bổ khi có thêm một lượt reset

Thỉnh thoảng Anthropic tặng một lượt **limit reset**, dùng bằng nút **"Đặt lại miễn phí"** trong trang Mức sử dụng. Trước khi bấm, cần biết:

- **Có nhiều loại.** Loại 5 giờ chỉ làm đầy phiên, loại tuần làm đầy giới hạn tuần, loại Fable chỉ hoàn lại phần đã dùng cho model Fable. Đợt lễ 2026 tặng loại xóa cả phiên lẫn tuần. Phần dưới đây nói về lượt reset có làm đầy giới hạn tuần.
- **Lịch reset tuần không đổi.** Bấm vào Thứ 6 thì 00:00 Thứ 4 vẫn reset như thường.
- **Không hoàn tác được, và có hạn dùng.** Ngày hết hạn hiện trong trang Mức sử dụng.
- **Không bấm được từ Claude Code** trong terminal hay IDE. Hãy mở web, ứng dụng máy tính hoặc điện thoại.

### Một lượt reset đáng giá bao nhiêu

Reset đưa thanh tuần về 0%, nên chỉ trả lại **phần đã dùng**. Phần trả lại cũng chỉ có ích nếu bạn kịp dùng trước 00:00 Thứ 4:

```text
Lợi ích = phần sẽ dùng từ giờ đến kỳ reset − phần còn lại trên thanh
          (nhỏ nhất là 0, lớn nhất là % đã dùng)
```

"Phần sẽ dùng" gồm việc công ty còn lại, cộng khoảng 12% cho mỗi tối Thứ 2 và Thứ 3. Bảng dưới chưa tính việc cá nhân cuối tuần; nếu có, hãy cộng thêm.

| Lúc định bấm | Đã dùng | Còn lại | Sẽ dùng | Lợi ích | Nên bấm? |
|---|---|---|---|---|---|
| Thứ 4, 9:00 | 5% | 95% | 100% | 5% | Không, còn quá sớm |
| Thứ 6, 17:00 | 90% | 10% | 56% | **46%** | **Có** |
| Thứ 2, 8:00 | 48% | 52% | 56% | 4% | Không, gần như không thiếu |
| Thứ 3, 12:00 | 95% | 5% | 20% | 15% | Chỉ khi đang bị chặn hoặc lượt sắp hết hạn |
| Thứ 3, 22:00 | 98% | 2% | 3% | 1% | Không, chờ 2 giờ là tự reset |

Tóm lại, thời điểm tốt nhất là khi **thanh tuần gần đầy và còn ít nhất hai, ba ngày** mới tới Thứ 4.

### Cách 1: giữ làm bảo hiểm

Dùng khi lượt reset còn hạn qua tuần sau. Bạn vẫn chia 80/20 như bình thường và chỉ bấm khi việc công ty bị chặn. Nhờ có bảo hiểm, bạn có thể bỏ khoản đệm 25% và mở việc cá nhân mạnh tay hơn vào tối Thứ 2.

### Cách 2: dùng hết trong tuần này

Dùng khi lượt reset sẽ hết hạn trước 00:00 Thứ 4. Lúc này bạn có gần **200%** cho một tuần, nên cần dùng nhanh hơn ngay từ đầu:

| Ngày | Việc công ty | Việc cá nhân | Thanh tuần cuối ngày | Tổng dùng trong ngày |
|---|---|---|---|---|
| **Thứ 4** | 16% | 14% | 30% | 30% |
| **Thứ 5** | 16% | 14% | 60% | 30% |
| **Thứ 6** | 16% | 14% | 90%, rồi **bấm reset** → 0% | 30% |
| **Thứ 7** | 0% | 20% | 20% | 20% |
| **Chủ nhật** | 0% | 20% | 40% | 20% |
| **Thứ 2** | 16% | 14% | 70% | 30% |
| **Thứ 3** | 16% | 14% | 100% | 30% |
| **Tổng** | **80%** | **110%** | | **190%** |

<div style="overflow-x:auto"><img src="/img/2026/claude-gioi-han-su-dung/phan-bo-tuan-co-reset.svg" alt="Đồ thị răng cưa: thanh tuần tăng 30% mỗi ngày đến 90% tối Thứ 6, về 0% khi bấm reset, rồi tăng đến 100% cuối Thứ 3" title="Thanh giới hạn tuần khi có thêm một lượt reset" style="width:100%;min-width:600px"></div>

- **Đây là mức tối đa, không phải mục tiêu.** Mỗi ngày làm việc cần dùng cạn ba phiên, cuối tuần cần hai phiên mỗi ngày. Không có đủ việc thì cứ bỏ phí, không sao cả.
- **Việc công ty vẫn an toàn**, vì sau khi bấm reset bạn có lại 100%, trong khi việc công ty Thứ 2 và Thứ 3 chỉ cần 32%.
- **Lượt hết hạn sớm hơn Thứ 6** thì bấm ngay trước giờ hết hạn, với điều kiện bảng lợi ích ở trên cho ra con số đáng kể.

## Công cụ tính nhanh

Nhập số liệu trên trang Mức sử dụng của bạn. Công cụ chạy ngay trong trình duyệt và không gửi dữ liệu đi đâu. Giờ hành chính được tính là 8:00–12:00 và 13:00–17:00, Thứ 2 đến Thứ 6.

{::nomarkdown}
<style>
.cq{border:1px solid #d9dee5;border-radius:8px;padding:20px;margin:24px 0;font-family:"Open Sans",Arial,sans-serif;font-size:15px;line-height:1.5}
.cq-f{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:14px}
.cq label{display:block;font-weight:600;font-size:14px;margin:0}
.cq input[type=number],.cq input[type=time],.cq select{display:block;width:100%;height:40px;margin-top:4px;padding:6px 10px;border:1px solid #8a97a8;border-radius:5px;font-size:16px;font-weight:400;background:#fff;color:#191919}
.cq label.cq-c{display:flex;align-items:center;gap:8px;margin-top:14px}
.cq label.cq-c input{margin:0;width:18px;height:18px}
.cq-bar{position:relative;height:16px;border-radius:4px;background:#e8ecf1;margin:20px 0 6px}
.cq-bar i{display:block;height:100%;border-radius:4px;background:#257de0}
.cq-bar b{position:absolute;top:-5px;width:3px;height:26px;background:#191919}
.cq-o dl{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px;margin:16px 0}
.cq-o dt{font-weight:400;font-size:13px;color:#5f5f5f}
.cq-o dd{margin:0;font-size:22px;font-weight:600;color:#191919}
.cq-o p{margin:8px 0 0}
.cq-n{font-size:13px;color:#5f5f5f}
</style>
<div class="cq" id="cq">
<div class="cq-f">
<label>Reset tuần lúc 00:00 ngày<select id="cq-r"><option value="1">Thứ 2</option><option value="2">Thứ 3</option><option value="3" selected>Thứ 4</option><option value="4">Thứ 5</option><option value="5">Thứ 6</option><option value="6">Thứ 7</option><option value="0">Chủ nhật</option></select></label>
<label>Hôm nay là<select id="cq-d"><option value="1">Thứ 2</option><option value="2">Thứ 3</option><option value="3">Thứ 4</option><option value="4">Thứ 5</option><option value="5">Thứ 6</option><option value="6">Thứ 7</option><option value="0">Chủ nhật</option></select></label>
<label>Bây giờ là<input type="time" id="cq-t" value="17:00"></label>
<label>Giới hạn tuần đã dùng (%)<input type="number" id="cq-u" min="0" max="100" value="64"></label>
<label>Việc công ty mỗi ngày (%)<input type="number" id="cq-p" min="0" max="100" value="16"></label>
<label>Một buổi tối dùng được (%)<input type="number" id="cq-e" min="0" max="100" value="12"></label>
</div>
<label class="cq-c"><input type="checkbox" id="cq-x"> Tôi có một lượt reset làm đầy giới hạn tuần</label>
<label class="cq-c"><input type="checkbox" id="cq-w"> Tôi làm việc cá nhân vào cuối tuần</label>
<div class="cq-o" id="cq-o" aria-live="polite"></div>
</div>
<script>
(function () {
  function $(id) { return document.getElementById('cq-' + id); }
  function num(id) { var v = parseFloat($(id).value); return isNaN(v) ? 0 : Math.min(100, Math.max(0, v)); }
  function clamp(v, a, b) { return Math.min(b, Math.max(a, v)); }
  function f(v) { return (Math.round(v * 10) / 10).toString().replace('.', ',') + '%'; }
  function work(day) { return day >= 1 && day <= 5; }
  var now = new Date();
  $('d').value = now.getDay();
  $('t').value = ('0' + now.getHours()).slice(-2) + ':' + ('0' + now.getMinutes()).slice(-2);

  function calc() {
    var r = +$('r').value, d = +$('d').value, p = num('p'), e = num('e'), used = num('u');
    var hm = ($('t').value || '00:00').split(':'), h = +hm[0] + hm[1] / 60;
    var pos = (d - r + 7) % 7, i, after = 0, before = 0;
    var wk = $('w').checked, weekend = -1, afterWeekend = 0, laterPersonal = 0;
    for (i = 0; i < 7; i++) {
      if (!work((r + i) % 7)) {
        if (i > pos && weekend < 0) weekend = i;
        if (i > pos && (wk || i >= 5)) laterPersonal++;
        continue;
      }
      if (i > pos && i >= 5) laterPersonal++;
      if (weekend >= 0) afterWeekend += p;
      if (i < pos) before += p;
      if (i > pos) after += p;
    }
    var done = work(d) ? (clamp(h, 8, 12) - 8 + clamp(h, 13, 17) - 13) / 8 : 1;
    var today = work(d) ? p * (1 - done) : 0;
    var plan = Math.min(100, before + (work(d) ? p * done : 0));
    var left = 100 - used, need = today + after, spare = left - need;
    var evening = !work(d) || h >= 17;
    var tonight = work(d) ? e * clamp((24 - h) / 7, 0, 1) : e;
    var laterEvenings = Math.min(6 - pos, 2);
    var safe = Math.max(0, spare - 0.25 * after);
    var use = clamp(spare - laterEvenings * e, 0, safe);
    var ahead = wk && work(d) && weekend >= 0;
    if (wk && !work(d)) use = safe;
    if (ahead) use = 0;
    var out = [], when = evening ? 'ngay bây giờ' : 'sau 17:00 hôm nay';

    if (spare < 0) {
      out.push('<p><b>Thiếu ' + f(-spare) + ' cho việc công ty.</b> Chưa nên dùng cho việc cá nhân. Để đủ đến kỳ reset, việc công ty chỉ nên dùng khoảng ' + f(p * left / need) + ' mỗi ngày.</p>');
    } else if (ahead) {
      var we = Math.max(0, spare - 0.25 * afterWeekend);
      out.push(we < 0.5 ? '<p><b>Cuối tuần này chưa có phần thừa cho việc cá nhân.</b> Nên giữ lại cho công ty.</p>'
        : '<p><b>Cuối tuần dùng được khoảng ' + f(we) + ' cho việc cá nhân</b>, nếu từ giờ đến đó việc công ty đúng kế hoạch. Hãy tính lại trước khi bắt đầu.</p>');
    } else if (wk && !work(d) && after > 0 && use >= 0.5) {
      out.push('<p><b>Có thể dùng ' + f(use) + ' cho việc cá nhân từ giờ đến hết cuối tuần.</b> Dừng khi thanh tuần chạm ' + f(used + use) + '.</p>');
    } else if (use >= 0.5) {
      out.push('<p><b>Có thể dùng ' + f(use) + ' cho việc cá nhân ' + when + '.</b>' + (pos < 6 ? ' Phần thừa còn lại để cho các tối sau.' : '') + '</p>');
      if (pos === 6 && use > tonight + 0.5) out.push('<p>Từ giờ đến 0:00 chỉ dùng được khoảng ' + f(tonight) + ', nên khoảng ' + f(use - tonight) + ' có thể bị bỏ phí. Tuần sau hãy mở việc cá nhân sớm hơn một tối.</p>');
    } else if (spare < 0.5) {
      out.push('<p><b>Vừa đủ cho việc công ty.</b> Chưa có phần thừa cho việc cá nhân.</p>');
    } else {
      out.push(wk && !work(d) ? '<p><b>Nên dừng việc cá nhân.</b> Phần còn lại cần giữ cho công ty và khoản đệm.</p>' : '<p><b>Chưa cần mở việc cá nhân.</b> ' + (safe < 0.5 ? 'Phần thừa hiện còn mỏng, nên giữ làm dự phòng.' : 'Các tối cuối kỳ đủ sức dùng hết phần thừa.') + '</p>');
    }

    if ($('x').checked) {
      var demand = Math.min(100, need + laterPersonal * e + (pos >= 5 || (wk && !work(d)) ? tonight : 0));
      var gain = clamp(demand - left, 0, used);
      var t = '<p><b>Lượt reset:</b> bấm lúc này lợi khoảng ' + f(gain) + '. ';
      if (gain < 10) t += 'Nên giữ lại.';
      else if (used < 80) t += 'Nên đợi thanh tuần gần đầy rồi mới bấm.';
      else if (gain >= 30) t += 'Đây là lúc đáng bấm.';
      else t += 'Chỉ nên bấm khi đang bị chặn hoặc lượt sắp hết hạn.';
      out.push(t + '</p>');
    }

    $('o').innerHTML = '<div class="cq-bar"><i style="width:' + used + '%"></i><b style="left:calc(' + plan + '% - 1px)"></b></div>' +
      '<div class="cq-n">Thanh xanh: đã dùng ' + f(used) + '. Vạch đen: mức việc công ty theo kế hoạch lúc này, ' + f(plan) + '.</div>' +
      '<dl><div><dt>Còn lại</dt><dd>' + f(left) + '</dd></div><div><dt>Giữ cho công ty</dt><dd>' + f(need) + '</dd></div><div><dt>' + (spare < 0 ? 'Thiếu' : 'Thừa') + '</dt><dd>' + f(Math.abs(spare)) + '</dd></div></dl>' + out.join('');
  }
  $('r').parentNode.parentNode.parentNode.addEventListener('input', calc);
  $('r').parentNode.parentNode.parentNode.addEventListener('change', calc);
  calc();
})();
</script>
{:/nomarkdown}

Ô "Một buổi tối dùng được" là con số 12% ở phần trên. Nếu k của bạn khác 10%, hãy nhập lại cho đúng.

## Những điều dễ làm lệch kế hoạch

### Ưu đãi 2x kết thúc ngày 04/01/2027

Từ 21/12/2026, mỗi lượt dùng trên các gói đủ điều kiện, trong đó có Team, chỉ bị tính một nửa vào cả hai giới hạn. Ưu đãi kết thúc lúc **07:00 ngày 04/01/2027** giờ Việt Nam. Lượt reset tặng kèm đã hết hạn lúc 14:59 ngày 25/12/2026.

Ngày 04/01 là Thứ 2, rơi vào giữa tuần giới hạn 30/12–05/01. Nếu mức 16% mỗi ngày được đo trong thời gian ưu đãi, cùng khối lượng việc đó từ Thứ 2 sẽ tốn 32%:

| Tuần 30/12–05/01 | Ngày | Mức tiêu hao |
|---|---|---|
| Trong ưu đãi | Thứ 4, Thứ 5 | 16% × 2 = 32% |
| Nghỉ Tết Dương lịch, cuối tuần | Thứ 6 đến Chủ nhật | 0% |
| Hết ưu đãi | Thứ 2, Thứ 3 | 32% × 2 = 64% |
| **Tổng** | | **96%** |

Tuần đó gần như không có phần thừa, kể cả cho cuối tuần 02–03/01 lẫn tối Thứ 3. Nên làm việc nặng **trước 07:00 Thứ 2**, rồi đo lại k sau ngày 04/01.

### Giới hạn chung của cả team

Giới hạn trên gói Team tính theo từng người: đồng nghiệp dùng hết phần của họ không ảnh hưởng đến bạn. Tuy vậy, **một số team có thêm giới hạn chung** theo ngày và theo tuần. Khi team chạm mức này, bạn có thể bị chặn dù thanh cá nhân còn trống, và lượt reset cá nhân không xóa được giới hạn chung.

### Usage credits: hết giới hạn chưa chắc đã dừng

Nếu công ty bật **usage credits** (tín dụng trả thêm), Claude có thể chạy tiếp sau khi hết giới hạn và **tính tiền vào công ty**. Khi dùng cho việc cá nhân tối Thứ 3, hãy dừng trước mốc 100%. Riêng model Fable trên ghế Standard luôn chạy bằng credits.

### Dùng tài khoản công ty cho việc cá nhân

- **Hỏi quy định trước.** Phần giới hạn thừa vẫn thuộc tài khoản công ty trả tiền.
- **Không đưa dữ liệu nhạy cảm của bạn vào.** Công ty có cách lấy nội dung chat, kể cả chat ẩn danh. Xem bài [quyền riêng tư trên Claude Team và Enterprise]({% post_url 2026-12-26-quyen-rieng-tu-claude-team-enterprise %}).

## Cách làm giới hạn bền hơn

| Việc nên làm | Vì sao |
|---|---|
| **Mở chat mới khi đổi chủ đề** | Chat càng dài, mỗi tin nhắn càng tốn |
| **Chọn model và effort vừa đủ** | Việc thường ngày không cần model mạnh nhất hay mức suy luận cao |
| **Tắt connector và tìm kiếm web khi không cần** | Các công cụ này tốn nhiều token |
| **Đưa tài liệu dùng lại vào dự án** | Dự án lớn chỉ nạp phần liên quan thay vì toàn bộ |
| **Viết chỉ dẫn dự án ngắn, xóa file thừa** | Giảm phần phải đọc lại mỗi lần |
| **Gộp yêu cầu vào một tin nhắn rõ ràng** | Đỡ phải hỏi qua lại nhiều lượt |

## Lịch kiểm tra mỗi tuần

| Thời điểm | Việc cần làm |
|---|---|
| **Sáng Thứ 4** | Xem thanh tuần đã về 0% chưa, có lượt reset mới hay không |
| **Chiều Thứ 6** | So với mốc 48%. Muốn làm việc cá nhân cuối tuần thì lấy 60% trừ mức đã dùng. Nếu có lượt reset và thanh trên 80%, cân nhắc bấm |
| **Sáng Thứ 2** | Nếu cuối tuần có dùng, kiểm tra thanh tuần không vượt 60% |
| **17:00 Thứ 2** | Tính phần thừa. Vượt 12% thì dùng bớt ngay tối nay |
| **17:00 Thứ 3** | Dùng phần còn lại cho việc cá nhân, dừng trước 100% |

## Nguồn tham khảo

Trừ phần đề xuất phân bổ của tôi, các quy định trong bài lấy từ Claude Help Center:

- [How do usage and length limits work?](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work): phiên 5 giờ, giới hạn tuần, cách tiết kiệm
- [What is the Team plan?](https://support.claude.com/en/articles/9266767-what-is-the-team-plan): mức dùng của ghế Standard và Premium, giới hạn chung của team
- [What is a limit reset?](https://support.claude.com/en/articles/17007452-what-is-a-limit-reset): các loại reset và cách dùng
- [Holiday 2026 usage promotion](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion): ưu đãi 2x và lượt reset dịp lễ
- [Manage usage credits for Team and seat-based Enterprise plans](https://support.claude.com/en/articles/12005970): tín dụng trả thêm trên gói Team
