# Bộ prompt cho blog Box XV

> Cập nhật: 2026-12-26. Chép khối cần dùng, thay phần trong `[ ]`, xóa dòng không cần. Các prompt này được soạn theo quy trình của repo và chưa chạy thử trên tài khoản mới.

| Muốn làm gì | Prompt |
|---|---|
| Mở phiên đầu tiên trên tài khoản mới | [1](#1-phiên-đầu-tiên-trên-tài-khoản-mới) |
| Viết một bài mới | [2](#2-bài-viết-mới) |
| Tạo hoặc viết tiếp series | [3](#3-series) |
| Đăng tin tuyển dụng | [4](#4-tin-tuyển-dụng-career) |
| Bài so sánh 2 sản phẩm | [5](#5-so-sánh-2-sản-phẩm) |
| Sửa hoặc cập nhật bài cũ | [6](#6-sửa-hoặc-cập-nhật-bài-cũ) |
| Vẽ sơ đồ Archify | [7](#7-sơ-đồ-archify) |
| Thêm tính năng cho site | [8](#8-thêm-tính-năng-cho-site) |
| Đổi yêu cầu giữa chừng | [9](#9-đổi-yêu-cầu-của-tính-năng) |
| Chỉnh giao diện nhỏ | [10](#10-chỉnh-sửa-nhỏ) |
| Báo lỗi | [11](#11-báo-lỗi) |
| Kiểm tra trước khi push | [12](#12-kiểm-tra-trước-khi-push) |
| Xử lý mục chờ chốt | [13](#13-xử-lý-mục-chờ-chốt) |
| Kết thúc phiên | [14](#14-kết-thúc-phiên) |

Quy trình chung: đọc tài liệu → hỏi từng câu → nhắc lại yêu cầu, chờ duyệt → làm → kiểm tra → cập nhật `docs/PROGRESS.md` → bạn tự commit và push.

`CLAUDE.md` đã có sẵn các quy tắc chung, nên prompt không lặp lại. Nếu Claude không tự đọc file này (ví dụ chat không gắn thư mục repo), thêm dòng đầu: `Đọc CLAUDE.md ở thư mục gốc repo và làm theo.`

## 1. Phiên đầu tiên trên tài khoản mới

```text
Repo: C:\Github\boxxv.github.io
Đây là phiên đầu tiên trên tài khoản mới. Chỉ đọc, không sửa file nào.
1. Đọc CLAUDE.md, docs/HANDOVER.md, docs/PROGRESS.md, docs/ARCHITECTURE.md, _docs/dinh-dang-bai-viet.md.
2. Báo cho tôi: site này là gì, quy tắc viết bài, việc đang dở, mục chờ tôi chốt.
3. Kiểm tra các skill liệt kê trong docs/HANDOVER.md đã có đủ chưa, thiếu skill nào.
4. Đối chiếu docs/PROGRESS.md với repo hiện tại, nêu chỗ đã lỗi thời.
```

## 2. Bài viết mới

```text
Repo: C:\Github\boxxv.github.io
Thêm 1 bài viết tiếng Việt vào _posts về: [chủ đề]
- Người đọc: [ví dụ lập trình viên đã đi làm 1 năm]
- Cần có: [các ý chính]
- Nguồn: ưu tiên trang chính thức, mới nhất. Tham khảo thêm: [link]
- Minh họa: [bảng / Mermaid / Archify / ảnh bìa SVG / không cần]
- Ngày đăng: [YYYY-MM-DD HH:MM, hoặc hôm nay]
Kiểm tra trước xem blog đã có bài trùng hoặc liên quan chưa, có thì dẫn link sang.
Ngoài phạm vi: không sửa bài cũ, không commit hoặc push.
```

## 3. Series

Tạo series mới:

```text
Repo: C:\Github\boxxv.github.io
Tạo series "[tên series]" gồm [n] bài tiếng Việt:
1. [tiêu đề bài 1]
2. [tiêu đề bài 2]
- Ngày đăng: [bài 1 ngày nào, cách nhau mấy ngày]
- Độ sâu: [gọn / vừa / rất chi tiết]
- Khuôn mỗi bài: [tự đề xuất, hoặc giống series "..."]
Đề xuất dàn ý cả series để tôi duyệt trước khi viết bài 1.
Thêm mô tả vào _data/series.yml và tên series vào mục 6 của _docs/dinh-dang-bai-viet.md.
Viết xong thì ghi quyết định, nguồn và phần chưa kiểm chứng vào docs/project-knowledge/series-[ten].md.
```

Thêm bài vào series có sẵn:

```text
Repo: C:\Github\boxxv.github.io
Thêm bài [n] vào series "[tên series]": [tiêu đề]
Đọc trước các bài trong series và file cùng tên trong docs/project-knowledge/ (nếu có), giữ đúng khuôn và giọng văn.
Tìm mọi chỗ ghi tổng số bài hoặc "bài cuối" trong series và _data/series.yml, liệt kê cho tôi duyệt rồi mới sửa.
```

## 4. Tin tuyển dụng (Career)

```text
Repo: C:\Github\boxxv.github.io
Thêm 1 tin tuyển dụng vào _posts, series "[FPT IS Tuyển Dụng CNTT tại Hà Nội]".
Lấy bài mới nhất trong series làm mẫu: front matter, khối thông tin nhanh, bảng kỹ năng, khối liên hệ, slider ảnh trong img/job.
Tin gốc tiếng Anh thì có nút chuyển sang bản tiếng Việt như bài mẫu.
Không tự thêm link sang /categories/ hay /tags/.
Chỗ nào trong tin gốc sai hoặc bị cắt thì sửa hợp lý và báo lại cho tôi.
Nội dung tin:
[dán tin tuyển dụng và link nguồn]
```

## 5. So sánh 2 sản phẩm

```text
Repo: C:\Github\boxxv.github.io
Thêm 1 bài so sánh: [sản phẩm A] và [sản phẩm B]
Dùng _includes/compare.html theo mục 13 của _docs/dinh-dang-bai-viet.md. Bài mẫu: _posts/2026-12-23-lua-chon-xe-dap-gap-4-trieu.md
- Nhu cầu của tôi: [ngân sách, mục đích dùng]
- Link sản phẩm: [link A], [link B]
Thông số lấy từ trang hãng hoặc nơi bán, không có thì ghi "Chưa công bố". Kết luận rõ nên chọn cái nào và vì sao.
```

## 6. Sửa hoặc cập nhật bài cũ

```text
Repo: C:\Github\boxxv.github.io
Sửa bài: _posts/[tên file].md
Cần đổi: [nội dung cần thêm, bớt, cập nhật]
- Chỉ sửa phần liên quan, giữ nguyên phần còn lại và kiểu xuống dòng của file.
- Sửa xong thì đọc lại cả bài, tìm câu, bảng, số liệu nào không còn khớp với phần vừa đổi.
- Bài về việc làm mà thiếu career: true thì báo tôi.
- Cho tôi xem tóm tắt git diff.
```

## 7. Sơ đồ Archify

```text
/archify-[a|w|s|d|l|e|c|t|tl|wf]
Vẽ sơ đồ [nội dung] cho bài _posts/[tên file].md
Đọc docs/project-knowledge/archify-svg-pipeline.md trước.
Lưu SVG và JSON nguồn vào img/[năm]/[slug]/, nhãn tiếng Việt, chèn vào bài ở [vị trí].
Xem lại sơ đồ ở cỡ thật trước khi chèn.
```

## 8. Thêm tính năng cho site

Chia ba lượt. Không gộp, để bạn duyệt được từng bước. Lượt A và việc `[OPUS]` nên dùng Opus.

**Lượt A: lập Plan**

```text
Repo: C:\Github\boxxv.github.io
Tôi muốn thêm tính năng: [mô tả, ai dùng, dùng ở trang nào]
Ví dụ tham khảo: [link hoặc ảnh, nếu có]
Chỉ lập Plan, chưa sửa code.
1. Đọc docs/ARCHITECTURE.md và các Plan trong _plans/.
2. Hỏi tôi các điểm chưa rõ, từng câu một.
3. Tạo docs/specs/NNN-[ten-tinh-nang]/ gồm spec.md, plan.md, test.md, changelog.md theo skill model-routing-plan và code-change-plan.
4. Trong Plan nêu: phần có sẵn được dùng lại, file sẽ sửa, ảnh hưởng đến 4 kiểu lưới của post.html, rủi ro và cách quay lại.
5. Làm mockup desktop và mobile, chờ tôi duyệt.
Ràng buộc: Bootstrap 3, include có style và script inline, thụt lề tab, không thêm plugin hay thư viện, không sửa bài cũ.
```

**Lượt B: triển khai**

```text
Repo: C:\Github\boxxv.github.io
Tôi đã duyệt spec và mockup của docs/specs/[NNN-ten]. Triển khai theo plan.md.
- Code khớp mockup. Cần khác đi thì dừng và hỏi.
- Chỉ làm việc có nhãn đúng với Model đang dùng.
- Build thử, chụp màn hình 1366px, 1024px, 375px, kiểm tra các trang cũ có bị ảnh hưởng không.
- Lỗi thấy thêm thì ghi vào "Phát hiện thêm", không tự sửa.
- Cập nhật trạng thái trong plan.md, docs/ARCHITECTURE.md, docs/PROGRESS.md. Có trường front matter mới thì thêm vào _docs/dinh-dang-bai-viet.md.
- Không commit hoặc push. Gợi ý commit message.
```

**Lượt C: test**

```text
/test-checklist [NNN]
```

## 9. Đổi yêu cầu của tính năng

```text
Repo: C:\Github\boxxv.github.io
Đổi yêu cầu của docs/specs/[NNN-ten]: [nội dung mới]
Thêm CR mới vào changelog.md, sửa spec.md trước, rồi plan.md và test.md.
Liệt kê code đã làm bị ảnh hưởng, chờ tôi duyệt rồi mới sửa.
```

## 10. Chỉnh sửa nhỏ

```text
Repo: C:\Github\boxxv.github.io
Chỉnh giao diện: [trang nào, chỗ nào, đang thế nào, muốn thế nào]
Sửa ít dòng nhất. Cho tôi xem ảnh trước và sau ở desktop và mobile.
Nếu phải sửa từ 2 file trở lên hoặc đụng layout chung thì dừng, lập Plan 1 file trong _plans/ trước.
```

## 11. Báo lỗi

```text
Repo: C:\Github\boxxv.github.io
Lỗi: [hiện tượng]
- Trang: [URL]
- Các bước: [1, 2, 3]
- Mong đợi: [...]  Thực tế: [...]
- Thiết bị, trình duyệt: [...]
- Log GitHub Actions hoặc Console: [dán vào đây]
Tìm nguyên nhân gốc trước, chưa sửa. Đề xuất mức độ. Từ Trung bình trở lên thì lập hồ sơ docs/issues/NNN-ten/ và chờ tôi xác nhận.
```

## 12. Kiểm tra trước khi push

```text
Repo: C:\Github\boxxv.github.io
Kiểm tra các thay đổi chưa commit, chỉ đọc, không sửa:
1. git diff: có file nào đổi ngoài ý muốn, hoặc đổi cả file do kiểu xuống dòng không.
2. Bài mới: đối chiếu checklist mục 12 của _docs/dinh-dang-bai-viet.md.
3. Link nội bộ, post_url, ảnh, tên series có đúng không.
4. Build thử trên bản sao, báo lỗi và cảnh báo.
5. Có mật khẩu, token hoặc thông tin riêng nào không.
Báo kết quả dạng bảng, gợi ý commit message.
```

## 13. Xử lý mục chờ chốt

```text
Repo: C:\Github\boxxv.github.io
Đọc bảng "Chờ bạn chốt" trong docs/PROGRESS.md. Kiểm tra mục nào còn đúng với repo hiện tại.
Hỏi tôi lần lượt từng mục, kèm ưu nhược điểm ngắn gọn. Tôi chốt mục nào thì mới làm mục đó.
Làm xong thì chuyển mục đó sang "Quyết định đã chốt".
```

## 14. Kết thúc phiên

```text
Tổng kết phiên này trước khi tôi đóng chat:
1. Cập nhật docs/PROGRESS.md: việc xong, việc dở, mục chờ chốt, phần chưa kiểm chứng.
2. Quyết định hoặc kinh nghiệm kỹ thuật dùng lại được: ghi vào docs/ARCHITECTURE.md, _docs/dinh-dang-bai-viet.md hoặc docs/project-knowledge/.
3. Liệt kê thông tin nào vẫn chỉ nằm trong chat này.
4. Liệt kê file đã đổi và gợi ý commit message.
```
