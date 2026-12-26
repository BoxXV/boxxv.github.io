# Bàn giao blog Box XV sang tài khoản Claude khác

> Ngày 2026-12-26 · Model: Opus 5.6 · Repo: `C:\Github\boxxv.github.io`
> Phạm vi: chỉ xóa Project "XVBX" trên Claude. GitHub giữ nguyên.

## Kết luận

**Chưa nên xóa ngay. Xóa được sau khi bạn làm xong 4 việc sau:**

1. Commit và push các file ở mục "Đã lưu những gì".
2. Tải file thông tin cá nhân mà Claude gửi trong chat. File này không nằm trong repo.
3. Lướt qua 24 chat mà Claude không đọc được (mục "Chưa lưu được"), chép ra những gì còn cần.
4. Mở repo trên tài khoản mới, chạy prompt 1 trong `docs/PROMPTS.md`, thấy trả lời đúng.

Xóa Project là vĩnh viễn: toàn bộ chat, file, hướng dẫn và bộ nhớ của Project mất theo, kể cả chat đang bàn giao này. Nếu chưa chắc, có thể lưu trữ (archive) thay vì xóa; Project đã lưu trữ thì phải bỏ lưu trữ mới xóa được.

## Đã lưu những gì

| File | Nội dung |
|---|---|
| `CLAUDE.md` | Bổ sung bảng "đọc file nào, khi nào" và quy tắc làm việc. Phần cũ giữ nguyên |
| `docs/ARCHITECTURE.md` | Cấu trúc site, thành phần tự viết, cách build, lỗi hay gặp |
| `docs/PROGRESS.md` | Hiện trạng, 12 mục chờ chốt, phần chưa test, quyết định đã chốt |
| `docs/PROMPTS.md` | 14 nhóm prompt theo quy trình của repo |
| `docs/project-knowledge/` | Bản chép đủ 4 tài liệu của Project |
| `docs/HANDOVER.md` | File này |
| `_config.yml` | Thêm `docs` vào `exclude` để thư mục này không lên web |

Không tạo riêng PRD, RULES, TASKS và Design: mục đích và giao diện nằm trong ARCHITECTURE, quy tắc trong CLAUDE.md, việc còn lại trong PROGRESS. Ít file thì ít chỗ lệch nhau.

Đã build thử bằng Jekyll 4.3.2 với cấu hình thật và một trang mẫu: `docs/` không xuất hiện trong site. Chưa build cả site.

Không sửa bài viết, layout, `TODO.md`. Không commit, không push.

## Chưa lưu được

**24 chat từ 06/11 đến 27/11/2026** không cho công cụ đọc, vì có thể đã tắt bộ nhớ lúc chat. Bài viết và code từ các chat đó hầu hết đã thấy trong repo, nhưng phần trao đổi, bản nháp và lý do chọn thì không. Bạn tự mở được trên Claude.

| Ngày | Chat | Dấu vết trong repo |
|---|---|---|
| 06/11 | Blog post Vietnamese translation; Danh mục và thẻ bài viết | Bài Claude Skills; Categories, Tags |
| 09/11 | SSL HTTPS localhost Node.js; Bảng không có bo viền | Bài SSL; CSS bảng |
| 10/11 | Archify Vietnamese blog post | Bài Archify, `project-knowledge/archify-svg-pipeline.md` |
| 13/11 | Claude Fable và Mythos 5.2; Claude Code markdown files guide | Hai bài cùng chủ đề |
| 14/11 | Inno Setup alternatives; Viết tốt hơn; Huấn luyện mô hình AI nhỏ; Technical documentation website; Blog series feature | Các bài và series tương ứng, `_plans/2026-11-13-series.md` |
| 15/11 | Hai chat hướng nghiệp; Website 2027 year plans; API terminology blog post | Series Hướng nghiệp, Year Plans, API |
| 27/11 | Free note-taking tools; Morning prompt commands; Thực đơn tăng cơ; Kế hoạch kiếm tiền cho AI; node-sass; Sáu dạng chênh lệch; Danh sách mục lục sidebar | Các bài tương ứng, commit `f6a402b`, `_plans/2026-11-27-toc.md` |
| 27/11 | **Hình vuông chiếm màn hình** | **Không tìm thấy dấu vết rõ ràng, nên xem chat này trước** |

Cột cuối là đối chiếu theo tên và ngày, không phải theo nội dung chat.

**Chỉ có trên máy này, không có trên GitHub:** `img/2026/phan_tich_kinh_te_AI_2026_2036` (thư mục và file `.zip`) và 2 bản nháp trong `Claude outputs/`. Đổi máy hoặc clone lại thì phải tự chép. Hai bản nháp gần như trùng với bài đã đăng.

**Ảnh và file bạn từng đính kèm trong chat** không xem lại được từ đây.

## Các bước chuyển

1. **Commit và push** từ máy của bạn. Lúc bàn giao còn 1 commit cũ chưa push (`ccc0f9f`). Xem trước hai thay đổi có sẵn từ trước (`.gitignore`, bài thực đơn), rồi commit riêng nếu muốn. Gợi ý cho phần bàn giao: `Add handover docs, prompts and project knowledge`.
2. **Xem GitHub Actions** chạy xong. Mở `https://boxxv.github.io/docs/HANDOVER.md`, phải ra trang 404.
3. **Cất file thông tin cá nhân** ở nơi riêng tư. Không chép vào repo.
4. **Trên tài khoản mới:** cài skill theo thứ tự bên dưới, tạo Project mới, gắn thư mục `C:\Github\boxxv.github.io` trong ứng dụng Claude trên máy.
5. **Chạy prompt 1** trong `docs/PROMPTS.md`.
6. **Thử một việc nhỏ**, ví dụ prompt 12, để chắc chắn quyền đọc file và skill hoạt động.
7. **Xóa Project cũ.** Tài khoản cũ còn dùng thì TODO chung và skill ở đó không bị ảnh hưởng.

## Skill cần cài và thứ tự

Bạn đã có bản lưu, nên ở đây chỉ có danh sách. Cài skill nền trước vì các skill sau gọi đến chúng.

| # | Skill | Dùng để | Cần có trước |
|---|---|---|---|
| 1 | `clarify-before-acting` | Hỏi từng câu, xác nhận yêu cầu | Không |
| 2 | `model-routing-plan` | Định dạng Plan, phân công Model | 1 |
| 3 | `code-change-plan` | Thêm tính năng, sửa code | 1, 2 |
| 4 | `issue-investigation` | Điều tra bug | 1, 2, 3 |
| 5 | `test-checklist` | Chạy checklist test | 2, 3 |
| 6 | `archify` (bản gốc `tt-a1i/archify`) | Vẽ sơ đồ | Không |
| 7 | `archify-vi` | Lệnh tiếng Việt cho Archify | 6 |
| 8 | `plan-explain-doc` | Tài liệu minh họa cho Plan | 2, nên có 6 |
| 9 | `todo` | TODO chung | Không |

- **Kiểm tra bản lưu có mới không.** TODO chung ngày 26/12 còn mục "đồng bộ 5 skill cũ và thêm `todo` vào repo" đang chờ bạn chốt, nên repo skill có thể thiếu `todo` hoặc cũ hơn bản đang dùng. `todo` và `model-routing-plan` vừa được sửa ngày 26/12.
- **`todo` phải sửa sau khi cài.** Skill ghi cứng link và mã của tài liệu TODO thuộc tài khoản cũ. Tài khoản mới không mở được tài liệu riêng tư đó. Cần tạo tài liệu TODO mới, chép nội dung sang, rồi thay link và các mã trong mục "Nơi lưu" của skill.
- `code-change-plan` và `plan-explain-doc` có thêm thư mục con (`assets`, `references`). Cài cả thư mục, không chỉ `SKILL.md`.
- `archify-vi` viết cho Claude Code trên Windows. Dùng ở chat thường thì theo cách trong `docs/project-knowledge/archify-svg-pipeline.md`.

## Lưu ý trên tài khoản mới

- **Không có gì tự chuyển sang.** Chat, bộ nhớ, Project, skill, tài liệu TODO và kết nối đều phải làm lại. Dữ liệu xuất ra từ Claude không nhập được vào tài khoản cá nhân khác.
- **Repo là nguồn chính.** Quyết định quan trọng thì ghi vào `docs/`, đừng để trong chat hay tài liệu của Project, để lần chuyển sau không phải làm lại việc này.
- **Đừng chép `docs/` vào phần tài liệu của Project mới.** Hai bản sẽ lệch nhau. Chỉ cần gắn thư mục repo. Ô hướng dẫn của Project có thể ghi một dòng: `Repo C:\Github\boxxv.github.io. Đầu phiên đọc CLAUDE.md và docs/PROGRESS.md.`
- **Đường dẫn:** các chat cũ có lúc dùng `G:\GitHub\boxxv.github.io`, hiện tại là `C:\Github\boxxv.github.io`. Có hai bản trên hai máy thì `git pull` trước khi làm.
- **Hai tài khoản cùng sửa một repo** thì dễ ghi đè nhau. Chỉ mở một phiên tại một thời điểm, commit xong mới chuyển.
- **Repo công khai.** Mọi file trong `docs/` vẫn xem được trên GitHub, dù không lên web.
- **Tài khoản Team:** tổ chức có thể xem dữ liệu của thành viên. Xem bài `2026-12-26-quyen-rieng-tu-claude-team-enterprise.md`.
- **Gói và Model khác nhau** thì giới hạn sử dụng và Model có sẵn cũng khác. Nhãn `[OPUS]`, `[SONNET]` trong Plan hiểu là Model cao hơn và thấp hơn đang có.
- **Đọc lại giả định của Claude** trong vài phiên đầu, vì bộ nhớ mới chưa biết thói quen của bạn.

## Mục chờ bạn chốt

12 mục, C1 đến C12, nằm trong `docs/PROGRESS.md`. Không mục nào chặn việc xóa Project, trừ khi bạn muốn giữ các file ở C12 mà chưa chép đi. Dùng prompt 13 để xử lý lần lượt.

## Nguồn về xóa Project và chuyển dữ liệu

Tra ngày 26/12/2026:

- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Use Claude's chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)
- [Export your Claude data](https://support.claude.com/en/articles/9450526-export-your-claude-data)
