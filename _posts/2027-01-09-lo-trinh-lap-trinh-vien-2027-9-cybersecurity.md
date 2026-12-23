---
layout: post
categories: ["Sự nghiệp & Phỏng vấn"]
title: "Lộ trình cho lập trình viên 2027: Cybersecurity"
subtitle: "Lập trình viên có lợi thế gì khi vào ngành bảo mật, nên vào bằng cửa nào, và học sao cho không lạc giữa hàng trăm chủ đề"
date: 2027-01-09 08:00:00 +0700
toc_h3: true
career: true
tags:
- Lộ trình
- roadmap
- Cybersecurity
- Security
- OWASP
- DevSecOps
- Nghề nghiệp
series: "Lộ trình cho lập trình viên 2027"
series_order: 9
---

> Bài 9 của series. An ninh mạng rộng đến mức lộ trình của roadmap.sh có khoảng ba trăm chủ đề, và phần lớn người tự học bỏ cuộc vì cố học hết. Bài này đi đường khác: **vào bằng cửa bảo mật ứng dụng (AppSec)**, nơi kinh nghiệm viết code có giá trị ngay, rồi mới rẽ sang nhánh khác. Lộ trình khoảng 36 tuần với 8–10 giờ mỗi tuần.

## Giới hạn pháp lý và đạo đức

Đọc phần này trước khi cài bất kỳ công cụ nào.

- Chỉ kiểm thử trên hệ thống **của mình**, phòng lab, hoặc nơi có **văn bản cho phép** ghi rõ phạm vi và thời gian.
- "Chỉ thử xem có lỗi không" trên website của người khác vẫn là truy cập trái phép.
- Muốn kiểm thử hệ thống thật thì tham gia chương trình bug bounty và làm đúng luật của chương trình.
- Phát hiện lỗi tình cờ: dừng lại, không khai thác thêm, không tải dữ liệu, báo cho chủ hệ thống.
- Luật An ninh mạng 2025 (số 116/2025/QH15) có hiệu lực từ 01/07/2026, hợp nhất Luật An toàn thông tin mạng 2015 và Luật An ninh mạng 2018. Người làm nghề nên đọc nguyên văn, đặc biệt phần hành vi bị cấm và trách nhiệm của doanh nghiệp.

## Bức tranh nghề năm 2027

Khảo sát nhân lực 2026 của ISC2, công bố tháng 12/2026 với 17.332 người làm nghề trên toàn cầu, cho thấy:

- 95% nói đội bảo mật của họ thiếu ít nhất một kỹ năng, 63% nói thiếu người.
- Kỹ năng thiếu nhiều nhất: **AI và học máy (41%)**, **bảo mật cloud (31%)**, **vận hành an ninh, SecOps (28%)**.
- Cùng lúc, gần một phần ba dự đoán ngân sách và tuyển dụng sẽ bị siết trong 12 tháng tới.

Đọc cả ba dòng cùng nhau: thị trường cần **kỹ năng cụ thể**, không cần thêm người có chứng chỉ nhập môn mà chưa làm được việc. Lập trình viên biết cloud và AI, bổ sung bảo mật, đang đứng đúng chỗ.

### Các nhánh nghề và độ gần với lập trình viên

| Nhánh | Làm gì | Độ gần |
|---|---|---|
| **AppSec, Product Security** | Review code, mô hình hóa mối đe dọa, giúp đội phát triển làm đúng | Rất gần |
| **DevSecOps, Cloud Security** | Bảo mật pipeline, cloud, Kubernetes, định danh | Rất gần nếu có nền DevOps |
| **Bảo mật AI** | Kiểm thử và bảo vệ ứng dụng LLM, agent | Gần, đang thiếu người |
| Kiểm thử xâm nhập (Pentest, Red Team) | Tấn công có phép để tìm lỗ hổng | Trung bình |
| Giám sát và ứng cứu (SOC, Blue Team) | Phát hiện, điều tra, xử lý sự cố | Trung bình |
| Bảo mật công nghiệp (OT) | Nhà máy, năng lượng | Gần nếu có nền ở [bài 4]({% post_url 2027-01-04-lo-trinh-lap-trinh-vien-2027-4-tu-dong-hoa-cong-nghiep %}) |
| Quản trị, rủi ro, tuân thủ (GRC) | Chính sách, kiểm toán, đánh giá nhà cung cấp | Xa code, gần quy trình |

## Bạn đã có gì, còn thiếu gì

| Đã có | Còn thiếu |
|---|---|
| Đọc hiểu code lạ | Đọc code với câu hỏi "làm sao để lạm dụng nó?" |
| HTTP, API, session | TCP/IP, gói tin, định tuyến, DNS ở mức sâu hơn |
| SQL, database | Quyền database, nhật ký kiểm toán |
| Git, CI/CD | Bảo mật chuỗi cung ứng |
| Viết tính năng cho người dùng tốt | Hình dung người dùng xấu |

Thay đổi tư duy cốt lõi: lập trình viên chứng minh hệ thống **làm được** việc nó phải làm. Người làm bảo mật tìm xem hệ thống **còn làm được gì khác** ngoài việc đó.

## Lộ trình tổng quan

```mermaid
flowchart TD
    A["GĐ1: Nền tảng<br>mạng, hệ điều hành,<br>mật mã, định danh"] --> B["GĐ2: Bảo mật web và API"]
    B --> C["GĐ3: Phát triển an toàn,<br>mô hình mối đe dọa"]
    C --> D["GĐ4: Phát hiện<br>và ứng cứu"]
    C --> E["GĐ5: Cloud<br>và định danh"]
    D --> F["GĐ6: Chọn nhánh<br>chuyên sâu"]
    E --> F
```

| Giai đoạn | Thời lượng | Kết quả phải có |
|---|---|---|
| 1. Nền tảng | 6 tuần | Phân tích được gói tin và log của chính mình |
| 2. Bảo mật web và API | 8 tuần | 60 bài lab, một báo cáo lỗ hổng chuyên nghiệp |
| 3. Phát triển an toàn | 6 tuần | Quy trình bảo mật cho một dự án thật |
| 4. Phát hiện và ứng cứu | 6 tuần | Home lab có giám sát, một báo cáo sự cố |
| 5. Cloud và định danh | 5 tuần | Đánh giá bảo mật một môi trường cloud |
| 6. Chuyên sâu | 5 tuần trở lên | Dự án theo nhánh đã chọn |

## Lộ trình chi tiết

### Giai đoạn 1: Nền tảng

**Kiến thức cần học:**

- **Mạng**: TCP/IP, DNS, DHCP, NAT, VLAN, VPN, tường lửa. Dùng Wireshark xem chính lưu lượng của mình.
- **Linux và Windows**: quyền, tiến trình, dịch vụ, log. Lập trình viên hay bỏ qua Windows và Active Directory, trong khi phần lớn doanh nghiệp chạy trên đó.
- **Mật mã ứng dụng**: băm, mã hóa đối xứng và bất đối xứng, chữ ký số, chứng chỉ. Biết **chọn đúng** thư viện, không tự viết thuật toán. Bài [SSL, HTTPS cho localhost]({% post_url 2026-11-09-ssl-https-localhost-nodejs-openssl %}) là chỗ thực hành tốt.
- **Định danh**: xác thực và phân quyền khác nhau thế nào, MFA, passkey, OAuth2, SAML, Kerberos ở mức khái niệm.
- Khái niệm chung: bí mật, toàn vẹn, sẵn sàng; phòng thủ nhiều lớp; quyền tối thiểu; zero trust.

**Thực hành:** OverTheWire Bandit cho dòng lệnh, các phòng nhập môn của TryHackMe.

### Giai đoạn 2: Bảo mật web và API

Đây là giai đoạn dài nhất vì bạn sẽ dùng nó nhiều nhất.

**OWASP Top 10:2025 nhìn từ phía lập trình viên:**

| Hạng | Nhóm rủi ro | Việc cần làm trong code |
|---|---|---|
| A01 | Kiểm soát truy cập hỏng | Kiểm tra quyền sở hữu ở server cho **từng** yêu cầu |
| A02 | Cấu hình sai | Mặc định an toàn, cấu hình bằng code, tắt trang gỡ lỗi |
| A03 | Lỗi chuỗi cung ứng phần mềm | Khóa phiên bản, quét phụ thuộc, bảo vệ pipeline |
| A04 | Lỗi mật mã | Dùng thư viện chuẩn, TLS mọi nơi, băm mật khẩu bằng Argon2 hoặc bcrypt |
| A05 | Injection | Truy vấn tham số hóa, mã hóa đầu ra theo ngữ cảnh |
| A06 | Thiết kế không an toàn | Mô hình hóa mối đe dọa trước khi viết code |
| A07 | Lỗi xác thực | MFA, giới hạn thử, quản lý phiên |
| A08 | Lỗi toàn vẹn phần mềm hoặc dữ liệu | Ký và kiểm tra gói cập nhật, không giải tuần tự dữ liệu lạ |
| A09 | Thiếu ghi log và cảnh báo | Ghi sự kiện bảo mật, và có người nhận cảnh báo |
| A10 | Xử lý sai tình huống bất thường | Khi lỗi thì từ chối, không mở cửa |

Hai điểm mới so với bản 2021: nhóm A03 được mở rộng từ "thành phần lỗi thời" thành cả chuỗi cung ứng, và A10 là nhóm hoàn toàn mới. Lỗi SSRF được gộp vào A01.

**Ví dụ lỗi A01, nhóm đứng đầu danh sách.** Hai phiên bản của cùng một API, kèm test (đã chạy thử với FastAPI):

```python
from fastapi import Depends, FastAPI, Header, HTTPException
from fastapi.testclient import TestClient

app = FastAPI()
INVOICES = {1: {"owner": "an", "total": 500}, 2: {"owner": "binh", "total": 900}}

def current_user(x_user: str = Header()):     # demo; thực tế lấy từ token đã xác thực
    return x_user

@app.get("/v1/invoices/{invoice_id}")         # SAI: đăng nhập rồi là xem được mọi hóa đơn
def get_v1(invoice_id: int, user: str = Depends(current_user)):
    return INVOICES[invoice_id]

@app.get("/v2/invoices/{invoice_id}")         # ĐÚNG: kiểm tra chủ sở hữu ở phía server
def get_v2(invoice_id: int, user: str = Depends(current_user)):
    inv = INVOICES.get(invoice_id)
    if inv is None or inv["owner"] != user:
        raise HTTPException(404)              # không tiết lộ hóa đơn có tồn tại hay không
    return inv

client = TestClient(app)

def test_v2_chan_nguoi_khac():
    assert client.get("/v2/invoices/2", headers={"X-User": "an"}).status_code == 404
    assert client.get("/v2/invoices/2", headers={"X-User": "binh"}).status_code == 200
```

Công cụ quét tự động rất khó thấy lỗi này, vì API trả về dữ liệu hợp lệ. Người hiểu nghiệp vụ thì thấy ngay. Đó chính là lợi thế của lập trình viên.

**Tài nguyên thực hành:** **PortSwigger Web Security Academy** (miễn phí, chất lượng cao nhất cho mảng web), OWASP Juice Shop chạy trên máy mình, OWASP API Security Top 10, Web Security Testing Guide.

**Viết báo cáo lỗ hổng** là kỹ năng tách người chơi khỏi người làm nghề. Một báo cáo tốt gồm: tóm tắt cho người không kỹ thuật, mức độ nghiêm trọng kèm lý do, các bước tái hiện, tác động thực tế, cách sửa, và cách kiểm tra đã sửa.

### Giai đoạn 3: Phát triển an toàn

**Kiến thức cần học:**

- **Mô hình hóa mối đe dọa** với bốn câu hỏi: đang xây cái gì, điều gì có thể sai, sẽ làm gì với nó, làm đã đủ tốt chưa. Dùng STRIDE để không bỏ sót.
- Review code hướng bảo mật: đi theo dữ liệu không tin cậy từ lúc vào đến lúc được dùng.
- Công cụ: phân tích tĩnh (SAST), quét động (DAST), quét phụ thuộc (SCA), tìm secret.
- **Giảm nhiễu**: công cụ báo 800 lỗi, đội sẽ bỏ qua cả 800. Ưu tiên theo khả năng bị khai thác thật (danh mục KEV của CISA, điểm EPSS), không chỉ theo điểm CVSS.
- SBOM, ký artifact, khung SLSA.
- Xây thư viện và mẫu mặc định an toàn, để đội không phải nhớ.

**Dự án:** chọn dự án ở chỗ làm hoặc một dự án mã nguồn mở. Tổ chức một buổi mô hình hóa mối đe dọa 90 phút, thêm hai loại quét vào CI, viết quy trình xử lý lỗ hổng một trang.

Blog có bài [cập nhật bảo mật quan trọng 2026]({% post_url 2026-10-20-important-security-update %}) với nhiều lỗ hổng thật. Hãy thử lấy từng mục và trả lời: hệ thống của mình có bị ảnh hưởng không, làm sao biết, bao lâu thì vá xong?

### Giai đoạn 4: Phát hiện và ứng cứu

Kể cả khi theo AppSec, bạn cần biết tấn công trông thế nào từ phía người phòng thủ.

**Kiến thức cần học:**

- Sáu chức năng của **NIST Cybersecurity Framework 2.0**: quản trị, nhận diện, bảo vệ, phát hiện, ứng phó, phục hồi.
- **MITRE ATT&CK**: ngôn ngữ chung để mô tả hành vi tấn công.
- SIEM, EDR, viết luật phát hiện, giảm báo động giả.
- Quy trình ứng cứu: chuẩn bị, phát hiện, khoanh vùng, loại bỏ, phục hồi, rút kinh nghiệm.
- Điều tra cơ bản: dòng thời gian, bảo toàn bằng chứng.
- Diễn tập trên giấy (tabletop) với cả đội, gồm người không làm kỹ thuật.

**Home lab:** một máy có 16 GB RAM, vài máy ảo trong **mạng cô lập**, Wazuh hoặc Elastic Security để thu log. Tạo các hành vi bất thường vô hại trong lab, viết luật phát hiện, rồi kiểm tra luật có kêu đúng lúc không.

### Giai đoạn 5: Cloud và định danh

**Kiến thức cần học:**

- Mô hình trách nhiệm chung: nhà cung cấp lo gì, bạn lo gì.
- IAM: quyền tối thiểu, vai trò ngắn hạn, tìm quyền thừa. Trên cloud, định danh là đường biên mới.
- Lưu trữ công khai nhầm, khóa truy cập lộ trong repo, máy ảo mở cổng quản trị: ba lỗi cũ vẫn gặp thường xuyên.
- Bảo mật container và Kubernetes. Đề cương **CKS** là danh sách học tốt: chuỗi cung ứng, giảm lỗ hổng microservice và giám sát runtime mỗi phần chiếm 20%.
- Quản lý tư thế bảo mật cloud (CSPM), nhật ký kiểm toán.

**Dự án:** dựng một môi trường cloud cố ý cấu hình sai trong tài khoản riêng của mình, dùng công cụ mã nguồn mở để đánh giá, viết báo cáo và tự sửa. Nhớ xóa sau khi xong.

### Giai đoạn 6: Chọn nhánh chuyên sâu

| Nhánh | Học tiếp | Dự án chứng minh |
|---|---|---|
| **AppSec** | Khai thác nâng cao trong lab, review nhiều ngôn ngữ, xây chương trình bảo mật | Tìm và báo cáo lỗi có trách nhiệm cho dự án mở |
| **Cloud, DevSecOps** | Policy as code, danh tính máy, phát hiện trên cloud | Bộ chính sách mẫu công khai |
| **Bảo mật AI** | OWASP LLM Top 10 2026, prompt injection, bảo mật agent và MCP, kiểm thử đối kháng | Bộ kiểm thử cho một ứng dụng LLM của mình |
| **Pentest** | Active Directory, leo quyền trong lab, viết báo cáo | Hồ sơ Hack The Box, bài viết về máy đã giải và được phép công bố |
| **Blue Team** | Viết luật phát hiện, săn tìm mối đe dọa, phân tích mã độc cơ bản | Kho luật phát hiện kèm cách kiểm thử |
| **OT** | ISA/IEC 62443, giao thức công nghiệp | Thiết kế phân vùng cho nhà máy ảo |

**Về bảo mật AI:** AI là nhóm kỹ năng thiếu nhiều nhất theo khảo sát ISC2, và ít người có cả nền phần mềm lẫn bảo mật. Điểm xuất phát là bảng OWASP LLM trong [bài 5: AI Engineer]({% post_url 2027-01-05-lo-trinh-lap-trinh-vien-2027-5-ai-engineer %}). Ngoài kiểm thử prompt, hãy tập trung vào **quyền của agent**: nó đọc được gì, ghi được gì, và gửi được gì ra ngoài.

## Kế hoạch 12 tuần đầu tiên

| Tuần | Việc chính | Sản phẩm |
|---|---|---|
| 1 | Bật MFA, trình quản lý mật khẩu, rà tài khoản của chính mình | Danh sách việc đã sửa |
| 2–3 | Mạng, Wireshark, Linux | Ghi chú về một phiên HTTPS từ đầu đến cuối |
| 4–6 | PortSwigger: truy cập, xác thực, injection, XSS | 30 bài lab |
| 7 | Tìm lỗi A01 trong dự án cũ của mình | Danh sách lỗi và test |
| 8–9 | PortSwigger: SSRF, API, lỗi logic | Thêm 20 bài lab |
| 10 | Mô hình hóa mối đe dọa cho dự án đang làm | Bảng rủi ro xếp hạng |
| 11 | Thêm quét phụ thuộc và secret vào CI | Pipeline có cổng bảo mật |
| 12 | Viết một báo cáo lỗ hổng hoàn chỉnh | Báo cáo mẫu cho portfolio |

Tuần 7 thường là tuần gây sốc nhất. Hầu hết mọi người đều tìm thấy ít nhất một lỗi trong code của chính mình.

## Chứng chỉ

| Chứng chỉ | Hợp khi | Lưu ý cho 2027 |
|---|---|---|
| **CompTIA Security+** | Cần chứng chỉ nền để qua vòng hồ sơ | Bản mới **SY0-801** ra mắt 17/11/2026, thêm nội dung về AI. Bản SY0-701 tiếng Anh ngừng thi từ 11/06/2027. Bắt đầu học trong năm 2027 thì nên học thẳng 801 |
| **CKS** | Theo hướng cloud native | Cần CKA trước |
| Chứng chỉ bảo mật của AWS, Azure, GCP | Theo hướng cloud | Chọn theo cloud đang dùng |
| **OSCP** | Theo pentest | Thi thực hành, tốn thời gian và chi phí |
| CISSP | Quản lý, từ 5 năm kinh nghiệm | Không phải chứng chỉ nhập môn |

Với AppSec, một blog có năm bài phân tích lỗi tử tế và vài báo cáo lỗ hổng được ghi nhận thường nói được nhiều hơn chứng chỉ.

## Sai lầm thường gặp

- **Bắt đầu bằng Kali và hàng trăm công cụ.** Công cụ trả lời câu hỏi, và bạn chưa có câu hỏi.
- **Học khai thác mà không học sửa.** Công ty trả tiền cho phần sửa.
- **Xem người khác giải lab** thay vì tự mắc kẹt hai giờ.
- **Nói với đội phát triển bằng giọng cảnh sát.** AppSec giỏi được mời vào họp thiết kế, không phải bị né.
- **Bỏ nghề cũ quá sớm.** Hãy trở thành "người bảo mật" trong đội hiện tại trước. Đó là kinh nghiệm thật đầu tiên trên CV.

## Nhìn lại series

Các bài trong series đi qua nhiều hướng khác nhau, nhưng lặp lại cùng vài ý: làm trên bài toán thật, đo được kết quả, viết ra quyết định, thử phục hồi trước khi cần, và chỉ đi một hướng mỗi lần. Nếu vẫn phân vân, quay lại [bảng so sánh các hướng]({% post_url 2027-01-01-lo-trinh-lap-trinh-vien-2027-1-forward-deployed-engineer %}#mười-hướng-trong-series-chọn-hướng-nào), chọn một hướng gần với công việc hiện tại nhất, và bắt đầu tuần 1 ngay trong tháng này. Dù chọn hướng nào, [bài 10: Testing]({% post_url 2027-01-10-lo-trinh-lap-trinh-vien-2027-10-testing %}) cũng dùng được, kể cả phần kiểm thử bảo mật viết cho lập trình viên.

## Nguồn tham khảo

Nguồn chính:

- [Cyber Security Roadmap – roadmap.sh](https://roadmap.sh/cyber-security) và [DevSecOps Roadmap – roadmap.sh](https://roadmap.sh/devsecops)
- [Security Study Plan – jassics, GitHub](https://github.com/jassics/security-study-plan): kế hoạch học riêng cho từng vai trò (AppSec, cloud, DevSecOps, GenAI security, blue team), cập nhật tháng 12/2026. Nguồn GitHub hợp nhất với người đã có nghề IT.
- [Cybersecurity Mastery Roadmap – Hamed233, GitHub](https://github.com/Hamed233/Cybersecurity-Mastery-Roadmap): danh mục rất đầy đủ, dùng để tra cứu hơn là học tuần tự.
- [OWASP Top 10:2025 – GitHub](https://github.com/OWASP/Top10/tree/master/2025) và [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) và [Web Security Testing Guide – GitHub](https://github.com/OWASP/wstg)
- [OWASP Top 10 for LLM Applications 2026 – GitHub](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) và [MITRE ATT&CK](https://attack.mitre.org/)
- [CKS Curriculum – CNCF, GitHub](https://github.com/cncf/curriculum)

Số liệu, chứng chỉ và pháp lý:

- [ISC2 Releases 2026 Cybersecurity Workforce Study](https://www.isc2.org/Insights/2026/12/isc2-releases-2026-cybersecurity-workforce-study)
- [AI's benefits in cybersecurity depend on your rank – Help Net Security](https://helpnetsecurity.com/2026/12/15/isc2-cybersecurity-job-outlook-report): dự báo ngân sách và tuyển dụng.
- [Security+ V8 (SY0-801) – CompTIA](https://www.comptia.org/en/certifications/security/v8/)
- [SY0-701 retirement – Decryption Digest](https://www.decryptiondigest.com/blog/security-plus-sy0-701-retirement-june-11-2027-what-holders-need-to-know)
- [Luật An ninh mạng số 116/2025/QH15 – Thư viện Pháp luật](https://thuvienphapluat.vn/van-ban/EN/Cong-nghe-thong-tin/Law-116-2025-QH15-Cybersecurity/688491/tieng-anh.aspx)
- [Toàn cảnh khung pháp lý CNTT Việt Nam 2024–2026 – Caselaw Việt Nam](https://caselaw.vn/bai-viet/toan-canh-khung-phap-ly-ve-linh-vuc-cong-nghe-thong-tin-tai-viet-nam-giai-doan-2024-2026-va-luu-y-danh-cho-doanh-nghiep-co-von-dau-tu-nuoc-ngoai-phan-1-3)
