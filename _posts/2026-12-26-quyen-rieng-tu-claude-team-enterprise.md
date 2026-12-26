---
layout: post
categories: ["Trí tuệ nhân tạo & Dữ liệu"]
title: "Quyền riêng tư trên Claude Team và Enterprise: công ty xem được gì của bạn?"
subtitle: "Đoạn chat, dự án riêng tư, Claude Meetings, Docs, 3D Builds, Cowork: ai xem được, bằng cách nào, và hai gói khác nhau ở đâu"
date: 2026-12-26 11:30:00 +0700
tags:
- AI
- Claude
- Anthropic
- Claude Team
- Claude Enterprise
- Quyền riêng tư
- Bảo mật
- So sánh
compare:
  label: "Claude Team và Enterprise"
  products:
  - name: "Claude Team"
    price: "20–25 USD/người/tháng"
    image: "/img/2026/claude-quyen-rieng-tu/team.svg"
    alt: "Hình minh họa một nhóm nhỏ"
    url: "https://claude.com/pricing"
  - name: "Claude Enterprise"
    price: "20 USD/người/tháng + phí sử dụng"
    image: "/img/2026/claude-quyen-rieng-tu/enterprise.svg"
    alt: "Hình minh họa tòa nhà công ty có khiên bảo vệ"
    url: "https://claude.com/pricing"
  verdict:
    title: "Khác nhau ở đâu?"
    text: "Ở cả hai gói, công ty đều có cách lấy nội dung chat. Với <strong>Team</strong>, đó là một bản xuất dữ liệu. Với <strong>Enterprise</strong>, công ty có thêm công cụ đọc và kiểm tra tự động."
    label: "Phù hợp nếu công ty"
    items:
    - - "Có từ 2 đến 150 người dùng"
      - "Chỉ cần đăng nhập chung và quản lý cơ bản"
      - "Không bắt buộc lưu vết để kiểm toán"
    - - "Có từ 20 người dùng trở lên"
      - "Phải tuân thủ quy định, cần nhật ký kiểm toán"
      - "Muốn tự đặt thời hạn lưu dữ liệu"
  groups:
  - title: "Công ty xem được gì của bạn"
    rows:
    - label: "Xuất toàn bộ chat"
      hint: "Gồm cả chat ẩn danh"
      values: ["Có, Primary Owner", "Có, Primary Owner hoặc vai trò được cấp quyền"]
    - label: "Đọc chat, file, dự án qua API"
      hint: "Compliance API"
      values: ["Không", "Có, nếu công ty bật"]
    - label: "Nội dung Claude Docs"
      values: ["Bản xuất chỉ có tên và link", "Tải được phần chữ qua Compliance API (beta)"]
    - label: "Bản ghi Claude Meetings"
      values: ["Có thể nằm trong bản xuất", "Có thể nằm trong bản xuất"]
    - label: "Cowork, Claude Code"
      values: ["Cowork: nhật ký hoạt động, nếu công ty bật", "Bản ghi phiên làm việc qua Compliance API"]
    - label: "Kiểm tra prompt trước khi gửi"
      hint: "Inference hooks"
      values: ["Không", "Có, nếu công ty bật"]
    - label: "Báo cáo tóm tắt cách dùng"
      hint: "Smart reports"
      values: ["Không", "Có, mặc định ẩn tên"]
    - label: "Claude 3D Builds"
      values: ["Chưa có tính năng này", "Chưa có tính năng này"]
  - title: "Quản trị và bảo vệ dữ liệu"
    rows:
    - label: "Dùng dữ liệu để huấn luyện AI"
      values: ["Mặc định không", "Mặc định không"]
    - label: "Đăng nhập một lần (SSO)"
      values: ["Có", "Có"]
    - label: "Nhật ký kiểm toán"
      hint: "Audit logs"
      values: ["Không", "Có, 180 ngày gần nhất"]
      best: 2
    - label: "Tự đặt thời hạn lưu dữ liệu"
      values: ["Không", "Có, ngắn nhất 30 ngày"]
      best: 2
    - label: "Phân quyền theo vai trò"
      values: ["Không", "Có"]
      best: 2
    - label: "Khóa mã hóa riêng (CMEK)"
      values: ["Không", "Có"]
      best: 2
  - title: "Chi phí và quy mô"
    rows:
    - label: "Giá mỗi người"
      hint: "Chưa gồm thuế"
      values: ["25 USD/tháng, hoặc 20 USD nếu trả theo năm (ghế Standard)", "20 USD/tháng, trả theo năm, cộng phí sử dụng theo giá API"]
    - label: "Số người dùng"
      values: ["2–150", "Từ 20"]
---

> **Tài khoản Claude do công ty cấp không kín với công ty.** Đồng nghiệp không tự mở được chat hay dự án riêng tư của bạn, nhưng công ty có cách lấy nội dung, kể cả chat ẩn danh. Bài này dành cho người đang dùng Claude Team hoặc Enterprise ở chỗ làm. Thông tin lấy từ tài liệu của Anthropic, tra cứu ngày 26/12/2026; tôi chưa thử trên tài khoản quản trị thật.

## Ai là "công ty" trong Claude

"Công ty xem được" không có nghĩa là sếp nào cũng xem được. Quyền tùy vào vai trò:

| Vai trò | Quyền liên quan đến dữ liệu của bạn |
|---|---|
| **Đồng nghiệp, quản lý trực tiếp** | Chỉ thấy những gì bạn chia sẻ |
| **Owner** (người quản lý) | Bật, tắt tính năng và quyền chia sẻ; cấu hình công cụ giám sát |
| **Primary Owner** (chủ tài khoản, chỉ một người) | Xuất dữ liệu của cả công ty |
| **Đội bảo mật, tuân thủ** (Enterprise) | Đọc nội dung qua Compliance API nếu được cấp khóa truy cập |

Trên Enterprise, công ty còn có thể trao quyền xuất dữ liệu cho người khác bằng một vai trò tùy chỉnh.

Tài liệu của Anthropic không mô tả màn hình nào để quản trị viên mở và đọc trực tiếp chat của từng người. Nội dung đi ra bằng file xuất hoặc API.

## Từng loại dữ liệu

| Dữ liệu | Đồng nghiệp | Công ty dùng Team | Công ty dùng Enterprise |
|---|---|---|---|
| **Đoạn chat** | Không, trừ khi bạn chia sẻ | **Có**, qua bản xuất | **Có**, qua bản xuất và API |
| **Chat ẩn danh** (incognito) | Không | **Có**, qua bản xuất | **Có**, qua bản xuất |
| **Dự án riêng tư** | Không, trừ khi được mời | **Có**, qua bản xuất | **Có**, qua bản xuất và API |
| **Claude Meetings** (beta) | Người trong công ty có tên trong lời mời | **Có thể có** trong bản xuất | **Có thể có** trong bản xuất |
| **Claude Docs riêng tư** | Không | Chỉ tên, link, ngày tháng | **Có**, đọc được phần chữ qua API |
| **Claude 3D Builds** | Chưa có trên Team | Chưa có | Chưa có |
| **Cowork, Claude Code** | Không, trừ khi bạn chia sẻ | Cowork: nhật ký hoạt động | **Có**, đọc được bản ghi qua API |
| **Bộ nhớ của Claude** (memory) | Không | **Có**, qua bản xuất | **Có**, qua bản xuất |

### Đoạn chat

- **Chat ẩn danh không ẩn với công ty.** Chế độ này chỉ giúp chat không hiện trong lịch sử và không vào bộ nhớ. Dữ liệu vẫn được giữ ít nhất 30 ngày và có trong bản xuất của công ty.
- **Chat đã xóa** không nằm trong các bản xuất tạo sau đó. Trên Enterprise, API vẫn cho thấy từng có một chat bị xóa, nhưng không còn tên và nội dung. File Claude tạo cho bạn trước ngày 08/10/2026 có thể còn sót.
- **Xóa không có tác dụng ngược.** Nếu công ty đã xuất dữ liệu trước khi bạn xóa, bản đó vẫn còn.
- **Chia sẻ chat** chỉ tạo bản chụp tại thời điểm đó. Tin nhắn sau đó vẫn riêng tư cho đến khi bạn cập nhật bản chia sẻ.

### Dự án riêng tư

"Riêng tư" nghĩa là riêng tư với đồng nghiệp. Mặc định chỉ người tạo mở được dự án. Khi dự án được chia sẻ, chat của bạn trong đó vẫn không hiện cho người khác.

Với công ty thì khác: bản xuất có các dự án còn tồn tại, còn Compliance API trả về cả dự án lẫn tài liệu đính kèm. Tài liệu của Anthropic không nêu ngoại lệ nào cho dự án riêng tư.

Về **file bạn tải lên**, hai trang của Anthropic chưa khớp nhau: một trang nói bản xuất có thể chứa file, trang khác nói không kèm file gốc. An toàn nhất là coi như công ty có thể xem được.

### Claude Meetings

Claude Meetings vào cuộc gọi Google Meet để ghi chép, hiện là bản beta cho Team và Enterprise.

- **Lưu gì:** bản chép lời, tóm tắt và mô tả nội dung trên màn hình. Anthropic nói không lưu âm thanh.
- **Ai xem ngay được:** người trong công ty có tên trong lời mời. Họ nhận email tóm tắt, và trang cuộc họp có thể được chia sẻ tiếp trong công ty.
- **Khách bên ngoài** không nhận được trang này, nhưng lời họ nói vẫn vào bản chép. Nên hỏi ý kiến mọi người trước khi mời Claude vào họp.
- **Công ty:** bản xuất có thể kèm thư mục riêng chứa người dự, bản chép lời và câu trả lời của Claude. Anthropic đang bổ sung dần nên có thể thiếu.
- **Chưa rõ:** tài liệu Compliance API tôi đọc không nhắc đến Meetings.

### Claude Docs và các artifact khác

**Artifact** là sản phẩm Claude tạo để mở và sửa riêng, như tài liệu, bản trình chiếu, bản thiết kế. Khi mới tạo, chỉ bạn mở được.

- **Trong bản xuất (cả hai gói):** có tên, loại, ngày tháng và link của cả artifact riêng tư. Link không cấp quyền mở, và nội dung không kèm theo.
- **Trên Enterprise:** API tải được phần chữ của Claude Docs thành file Word (beta), không gồm bình luận và lịch sử sửa. Tài liệu không nói Docs riêng tư được loại trừ.
- **Tên tài liệu cũng là thông tin.** "Đơn xin nghỉ việc" đã nói đủ, dù không ai mở được nội dung.
- **Đoạn chat dùng để viết tài liệu** vẫn là chat, nên vẫn nằm trong bản xuất.

### Claude 3D Builds

Hiện chỉ có trên Pro, Max và Ultra, **chưa có trên Team và Enterprise**. Vì vậy chưa có gì để công ty xem trong tài khoản công ty. Nếu dùng bằng tài khoản cá nhân thì thiết kế nằm ngoài quyền quản trị của công ty, nhưng đừng đưa bản vẽ của công ty vào đó khi chưa được phép. Xem thêm [bài về Claude 3D Builds]({% post_url 2026-12-25-claude-3d-builds %}).

### Cowork và Claude Code

- **Team và Enterprise** có thể gửi nhật ký hoạt động của Cowork về hệ thống giám sát qua **OpenTelemetry**. Nhật ký có email của bạn, công cụ đã dùng, chi phí. Mặc định không có nội dung prompt, nhưng công ty có thể bật thêm.
- **Enterprise** đọc được bản ghi phiên làm việc qua Compliance API, kể cả phiên chạy trên máy của bạn khi đăng nhập bằng tài khoản công ty. Bản ghi không che mật khẩu hay dữ liệu cá nhân, nên đừng dán chúng vào.

## Ví dụ: một ngày của Lan

Lan là nhân vật giả định, làm kinh doanh và dùng Claude bằng tài khoản công ty.

| Lan làm gì | Công ty dùng Team | Công ty dùng Enterprise |
|---|---|---|
| Hỏi cách viết email cho khách | Có trong bản xuất | Có trong bản xuất và API |
| Mở **chat ẩn danh** hỏi về bệnh của mình | Vẫn có trong bản xuất | Vẫn có trong bản xuất |
| Tạo **dự án riêng tư** "Tìm việc mới" và tải CV lên | Có dự án và chat; CV thì nên coi như xem được | Có dự án, chat và tài liệu đính kèm |
| Viết Claude Docs "Đề xuất tăng lương", chưa chia sẻ | Thấy tên tài liệu và đoạn chat liên quan | Đọc được cả nội dung |
| Mời Claude vào họp với khách | Người được mời xem ngay; bản xuất có thể có bản chép | Tương tự; Owner phải cho phép họp có khách ngoài |
| Hỏi chuyện riêng bằng **tài khoản cá nhân**, trên điện thoại của mình | Không thấy | Không thấy |

Ba việc ở giữa bảng là chuyện cá nhân. Lan nên làm bằng tài khoản và thiết bị của mình.

## So sánh Team và Enterprise

Dấu ✓ chỉ dùng cho nhóm quản trị, nghĩa là gói đó có nhiều công cụ hơn. Với nhân viên, nhiều công cụ hơn cũng có nghĩa là công ty xem được nhiều hơn.

{% include compare.html %}

Vài điểm dễ hiểu nhầm:

- **Nhật ký kiểm toán không chứa nội dung chat.** Nó ghi ai làm gì, lúc nào, còn chat và dự án chỉ hiện bằng mã số.
- **Smart reports** đọc một phần các phiên để viết báo cáo chung. Tên người dùng mặc định bị ẩn, nhưng Owner có thể cho phép hiện. Anthropic nói công cụ này không dùng để đánh giá từng cá nhân.
- **"Không huấn luyện AI" khác với "công ty không xem được".** Vế đầu nói về Anthropic, vế sau nói về nơi bạn làm việc.

## Nên làm gì

**Nếu bạn là nhân viên:**

1. Coi tài khoản Claude công ty như email công ty. Việc riêng thì dùng tài khoản riêng, trên thiết bị riêng.
2. Kiểm tra đang ở tài khoản nào trước khi hỏi: bấm vào tên ở góc dưới bên trái.
3. Không dán mật khẩu, khóa API hay giấy tờ cá nhân vào chat.
4. Đặt tên dự án và tài liệu trung tính, vì tên cũng lộ thông tin. Các cách khác có ở [phần bảo vệ dự án và đoạn chat](#cách-bảo-vệ-dự-án-riêng-tư-và-đoạn-chat-trên-gói-team).
5. Hỏi công ty ba câu: đang dùng gói nào, có bật Compliance API không, giữ dữ liệu bao lâu. Tôi không thấy tài liệu nào nói nhân viên sẽ được báo khi dữ liệu bị xuất.

**Nếu bạn quản trị tài khoản:** viết rõ cho nhân viên biết công ty xem được gì và xem khi nào, đồng thời giới hạn số người có quyền xuất dữ liệu. Quy định pháp luật về theo dõi nhân viên nằm ngoài phạm vi bài này, nên hỏi người có chuyên môn.

## Cách bảo vệ dự án riêng tư và đoạn chat trên gói Team

**Nên ưu tiên ba việc:** chuyển việc cá nhân sang tài khoản riêng, xuất rồi xóa dự án đã xong, và che thông tin nhạy cảm trước khi gửi. Đổi tên và nén dự án chỉ là lớp phụ, vì công ty vẫn đọc được nội dung.

### So sánh các phương án

| Phương án | Che với đồng nghiệp nhìn màn hình | Che trong bản xuất của công ty | Công sức | Nhược điểm |
|---|---|---|---|---|
| **1. Không đưa việc riêng vào tài khoản công ty** | Có | **Có** | Thấp | Cần tài khoản và thiết bị riêng |
| **2. Xuất file rồi xóa dự án, chat** | Có | **Có**, với bản xuất tạo sau khi xóa | Vừa | Không khôi phục được |
| **3. Thay thông tin thật bằng mã** (Khách A, Dự án X) | Một phần | **Phần lớn**, nếu làm trước khi gửi | Vừa | Ngữ cảnh vẫn có thể lộ |
| **4. Nén dự án thành một bản tóm tắt** | Không | Chỉ khi xóa bản gốc và cất bản tóm tắt ở ngoài | Vừa | Mất chi tiết |
| **5. Đổi tên dự án thành mã** (001-Rb) | Có | **Không**, chỉ che tên | Rất thấp | Dễ quên mã |
| **6. Dùng chat ẩn danh** | Có | **Không** | Rất thấp | Dễ tưởng nhầm là an toàn |
| **7. Đặt mật khẩu cho file trước khi tải lên** | Có | Có | Thấp | Claude cũng không đọc được, nên không có ích |

- **Đổi tên không làm Claude trả lời kém đi**, vì Claude không đọc tên và mô tả dự án. Nên sửa cả tên chat, tên file, phần mô tả, và giữ bảng tra mã ở ngoài Claude.
- **Xóa cần thời gian.** Anthropic xóa chat khỏi hệ thống lưu trữ trong vòng 30 ngày, trừ một số ngoại lệ như vi phạm chính sách hoặc yêu cầu pháp lý.

### Thứ tự nên làm

1. **Phân loại dự án** thành ba nhóm: việc cá nhân, việc công ty đã xong, việc công ty đang làm.
2. **Việc cá nhân:** lưu về máy riêng, xóa khỏi tài khoản công ty, từ nay dùng tài khoản riêng.
3. **Việc công ty đã xong:** lưu vào kho tài liệu của công ty, rồi xóa nếu quy định cho phép.
4. **Việc công ty đang làm:** giữ lại, đổi tên thành mã, thay tên khách, giá và số liệu bằng ký hiệu trước khi gửi.
5. **Dọn mỗi tháng:** tóm tắt dự án dài, lưu bản tóm tắt ra ngoài, xóa bản gốc.

### Xuất rồi xóa an toàn

1. **Lưu nội dung.** Thành viên chỉ tự xuất được khi Owner đã cho phép, tại **Settings > Privacy > Export data**. Nếu không có nút này, nhờ Claude viết bản tổng hợp dự án thành file Markdown hoặc Word rồi tải về.
2. **Tải riêng các file.** Bản tự xuất không kèm file gốc đã tải lên.
3. **Mở thử** mọi file đã lưu.
4. **Xóa chat và dự án.** Xóa dự án là xóa luôn chat và file bên trong, không lấy lại được.
5. **Kiểm tra hai chỗ hay sót:** bộ nhớ (memory) và các artifact như Docs, Slides. Xóa chat không xóa bộ nhớ đã lưu từ chat đó, còn artifact thường phải xóa riêng.

Prompt mẫu để tổng hợp trước khi xóa (chưa chạy thử):

```text
Tổng hợp dự án này thành một file Markdown để tôi lưu trữ.
Gồm: mục tiêu, các quyết định và lý do, kết quả cuối cùng, việc còn lại, danh sách file cần tải riêng.
Thay tên khách hàng và số liệu nhạy cảm bằng ký hiệu (Khách A, Số liệu 1).
Chỗ nào không chắc hoặc không đọc được thì ghi rõ, không tự đoán.
```

### Hai điều cần cẩn thận

- **Dữ liệu công việc thường thuộc về công ty.** Hỏi quy định trước khi xóa hoặc chép sang tài khoản cá nhân. Không xóa gì khi đang có tranh chấp, kiểm toán hoặc yêu cầu giữ dữ liệu.
- **Đừng dựa vào dự án kiểu mới (beta) để che dữ liệu.** Anthropic ghi rằng bản xuất hiện chưa gồm loại dự án này, nhưng điều đó có thể thay đổi.

## Tổng hợp nhanh

<a href="/img/2026/claude-quyen-rieng-tu/cong-ty-xem-duoc-gi.svg"><img src="/img/2026/claude-quyen-rieng-tu/cong-ty-xem-duoc-gi.svg" alt="Sơ đồ năm con đường dữ liệu Claude đến người xem: bạn tự chia sẻ, bản xuất dữ liệu và OpenTelemetry có ở cả Team và Enterprise; Compliance API và Inference hooks chỉ có ở Enterprise" title="Công ty xem được gì trong Claude của bạn (bấm để phóng to)" style="width:100%"></a>

| Mức độ | Team | Enterprise |
|---|---|---|
| **Công ty lấy được nội dung** | Chat, chat ẩn danh, dự án, bộ nhớ; có thể có Meetings | Như Team, thêm Docs, Cowork, Claude Code |
| **Chỉ thấy một phần** | Tên và link của Docs, hoạt động Cowork | Chat đã xóa (chỉ biết là từng có) |
| **Chưa có tính năng** | 3D Builds | 3D Builds |
| **Không thấy qua Claude** | Tài khoản cá nhân của bạn | Tài khoản cá nhân của bạn |

Công ty vẫn có thể theo dõi máy tính và mạng nội bộ bằng công cụ khác, không liên quan đến Claude.

## Nguồn tham khảo

Tất cả đều là tài liệu của Anthropic. Tính năng beta thay đổi nhanh, nên kiểm tra lại trước khi dựa vào để ra quyết định.

**Dữ liệu và quyền xem:**

- [Who owns and manages the data of my team? – Claude Help Center](https://support.claude.com/en/articles/9265372-who-owns-and-manages-the-data-of-my-team)
- [Export your organization's data – Claude Help Center](https://support.claude.com/en/articles/13346720-export-your-organization-s-data)
- [Export your Claude data – Claude Help Center](https://support.claude.com/en/articles/9450526)
- [Use incognito chats – Claude Help Center](https://support.claude.com/en/articles/12260368-use-incognito-chats)
- [Use Claude's chat search and memory – Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)
- [Hiển thị và chia sẻ dự án – Claude Help Center](https://support.claude.com/en/articles/9519189)
- [How long do you store my organization's data? – Anthropic Privacy Center](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data)
- [What happens to a user's data when they are removed – Claude Help Center](https://support.claude.com/en/articles/12053672-what-happens-to-a-user-s-data-when-they-are-removed-from-a-team-or-enterprise-organization)
- [Tạo và quản lý dự án – Claude Help Center](https://support.claude.com/en/articles/9519177)

**Meetings, Docs, 3D Builds, Cowork:**

- [Claude Meetings – Claude Help Center](https://support.claude.com/en/articles/18325154)
- [Artifacts admin guide for Team and Enterprise plans – Claude Help Center](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans)
- [Share session output as artifacts – Claude Code Docs](https://code.claude.com/docs/en/artifacts)
- [Get started with Claude 3D Builds – Claude Help Center](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds)
- [Monitor Claude Cowork activity with OpenTelemetry – Claude Help Center](https://support.claude.com/en/articles/14477985-monitor-claude-cowork-activity-with-opentelemetry)

**Công cụ quản trị và giá:**

- [Compliance API – Claude Platform Docs](https://platform.claude.com/docs/en/manage-claude/compliance-api)
- [Retrieve and delete chats, files, and projects – Claude Platform Docs](https://platform.claude.com/docs/en/manage-claude/compliance-content-data)
- [Retrieve session transcripts – Claude Platform Docs](https://platform.claude.com/docs/en/manage-claude/compliance-sessions)
- [Inference hooks overview – Claude Help Center](https://support.claude.com/en/articles/16059458-inference-hooks-overview)
- [Smart reports – Claude Help Center](https://support.claude.com/en/articles/16893491)
- [Access audit logs – Claude Help Center](https://support.claude.com/en/articles/9970975-access-audit-logs)
- [Custom data retention controls for Claude Enterprise – Anthropic Privacy Center](https://privacy.anthropic.com/en/articles/10440198-custom-data-retention-controls-for-claude-enterprise)
- [Plans & pricing – Claude](https://claude.com/pricing)
