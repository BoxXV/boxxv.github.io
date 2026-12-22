---
layout: post
categories: ["Sự nghiệp & Phỏng vấn"]
title: "Lộ trình cho lập trình viên 2027: DevOps"
subtitle: "Từ người viết code thành người đưa code ra chạy thật nhiều lần mỗi ngày mà vẫn ngủ ngon, với Linux, CI/CD, cloud, Kubernetes và khả năng quan sát"
date: 2027-01-07 08:00:00 +0700
toc_h3: true
career: true
tags:
- Lộ trình
- roadmap
- DevOps
- CI/CD
- Docker
- Kubernetes
- Cloud
- Monitoring
- Nghề nghiệp
series: "Lộ trình cho lập trình viên 2027"
series_order: 7
---

> Bài 7 của series, dành cho lập trình viên hay là người cuối cùng trong đội biết server đang chạy cái gì. DevOps là cách làm việc giúp thay đổi đi từ máy lập trình viên đến người dùng **nhanh và an toàn**, không phải danh sách ba mươi công cụ. Lộ trình khoảng 34 tuần với 8–10 giờ mỗi tuần. Phiên bản công cụ kiểm tra ngày 22/12/2026.

## Đo DevOps bằng gì

Trước khi học công cụ, hãy biết đích đến. Nhóm nghiên cứu DORA dùng năm chỉ số, chia thành hai nhóm:

| Nhóm | Chỉ số | Câu hỏi đơn giản |
|---|---|---|
| Tốc độ | Thời gian từ commit đến production | Sửa một dòng chữ mất bao lâu mới tới người dùng? |
| Tốc độ | Tần suất triển khai | Bao lâu phát hành một lần? |
| Tốc độ | Thời gian khôi phục sau lần triển khai lỗi | Hỏng thì bao lâu chạy lại được? |
| Ổn định | Tỷ lệ thay đổi gây lỗi | Bao nhiêu lần triển khai phải sửa gấp? |
| Ổn định | Tỷ lệ triển khai để chữa cháy | Bao nhiêu lần triển khai nằm ngoài kế hoạch vì sự cố? |

Điều đáng nhớ trong kết quả nhiều năm của họ: **tốc độ và ổn định không đánh đổi nhau**. Đội giỏi thường tốt ở cả hai, vì thay đổi nhỏ và thường xuyên thì dễ kiểm tra và dễ quay lại.

**AI thay đổi gì?** Báo cáo DORA 2025 (gần 5.000 người trả lời) ghi nhận khoảng 90% người làm phần mềm đã dùng AI. Code được viết nhanh hơn, nên chỗ nghẽn dồn về kiểm thử, triển khai và vận hành. AI khuếch đại điều đang có: quy trình tốt thì tốt hơn, quy trình rối thì rối nhanh hơn. Nhu cầu người làm chủ phần này vì thế không giảm.

## Bạn đã có gì, còn thiếu gì

| Xuất phát điểm | Dùng lại được | Thiếu nhiều nhất |
|---|---|---|
| Back-end | Hiểu ứng dụng, database, log | Mạng, Linux sâu, IaC |
| Front-end | Build, CDN, npm | Gần như toàn bộ phần hạ tầng |
| .NET trên Windows | IIS, Azure DevOps | Linux, container |
| Sysadmin | Mạng, server, xử lý sự cố | Lập trình, Git, tự động hóa |
| QA tự động | CI, script | Hạ tầng, cloud |

Lập trình viên có một lợi thế rõ so với sysadmin truyền thống: bạn đọc được code của ứng dụng đang hỏng.

## Lộ trình tổng quan

```mermaid
flowchart TB
    subgraph X["Xây"]
        direction LR
        C["Code<br>Git"] --> CI["CI<br>build, test, quét lỗi"] --> R[("Registry<br>image có phiên bản")]
    end
    subgraph Y["Chạy"]
        direction LR
        CD["CD, GitOps"] --> K["Kubernetes<br>hoặc cloud"] --> O["Quan sát<br>metric, log, trace"]
        IaC["IaC<br>Terraform, OpenTofu"] --> K
    end
    X <-->|"phát hành xuống,<br>phản hồi lên"| Y
```

| Giai đoạn | Thời lượng | Kết quả phải có |
|---|---|---|
| 1. Linux và mạng | 6 tuần | Tự dựng và gỡ lỗi một server web có HTTPS |
| 2. Container và CI/CD | 5 tuần | Mỗi lần merge là một image đã test |
| 3. Cloud và hạ tầng bằng code | 7 tuần | Dựng lại toàn bộ môi trường bằng một lệnh |
| 4. Kubernetes và GitOps | 8 tuần | Ứng dụng chạy trên cluster, triển khai qua Git |
| 5. Quan sát và độ tin cậy | 5 tuần | SLO, cảnh báo, biên bản sự cố |
| 6. Bảo mật trong pipeline | 3 tuần | Quét lỗ hổng, SBOM, ký image |

## Lộ trình chi tiết

### Giai đoạn 1: Linux và mạng

Phần này ít hào nhoáng nhất và được dùng mỗi ngày.

**Kiến thức cần học:**

- Linux: quyền file, tiến trình, systemd, cron, quản lý gói, đọc log với `journalctl`.
- Lệnh chẩn đoán: `ss`, `curl -v`, `dig`, `df`, `free`, `top`, `lsof`, `strace` ở mức cơ bản.
- Mạng: IP, subnet, định tuyến, DNS, TCP, HTTP, TLS, tường lửa.
- Reverse proxy và cân bằng tải với Nginx hoặc Caddy.
- SSH bằng khóa, không dùng mật khẩu, không dùng root.
- Bash đủ để tự động hóa việc lặp lại; Python hoặc Go khi script dài hơn 100 dòng.

**Bài tập gỡ lỗi:** nhờ người khác (hoặc AI) làm hỏng server của bạn theo cách bạn không biết: đầy ổ đĩa, sai DNS, hết hạn chứng chỉ, sai quyền file, trùng cổng. Tập đi theo một trình tự cố định: DNS, kết nối, TLS, proxy, ứng dụng, database.

**Dự án:** đưa một ứng dụng web lên VPS, có HTTPS tự gia hạn, tự khởi động lại, sao lưu hằng ngày. Sau đó **phục hồi thử** từ bản sao lưu. Chưa phục hồi thử thì coi như chưa có sao lưu.

### Giai đoạn 2: Container và CI/CD

**Kiến thức cần học:**

- Dockerfile nhiều bước (multi-stage), image nhỏ, chạy bằng người dùng không phải root. Xem [Docker cơ bản]({% post_url 2022-03-05-docker-co-ban %}).
- Tối ưu cache khi build, gắn phiên bản theo commit, **không dùng tag `latest`** cho production.
- GitHub Actions hoặc GitLab CI: job, cache, secret, môi trường, phê duyệt.
- Chiến lược nhánh đơn giản: nhánh ngắn, merge thường xuyên, dùng cờ tính năng (feature flag).
- Build một lần, đưa **cùng một image** qua các môi trường. Khác nhau chỉ ở cấu hình.

**Ví dụ pipeline** (minh họa, chưa chạy thử trên GitHub):

{% raw %}
```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - name: Chạy test
        run: make test
      - name: Build image
        run: docker build -t ghcr.io/${{ github.repository }}:${{ github.sha }} .
      - name: Đẩy image khi đã merge vào main
        if: github.ref == 'refs/heads/main'
        env:
          TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          echo "$TOKEN" | docker login ghcr.io -u ${{ github.actor }} --password-stdin
          docker push ghcr.io/${{ github.repository }}:${{ github.sha }}
```
{% endraw %}

Ba điểm nên để ý: quyền được khai báo tối thiểu ở đầu file, tag theo mã commit, và image chỉ được đẩy khi đã vào nhánh chính. Với action của bên thứ ba, nên ghim theo mã commit thay vì theo tag, vì tag có thể bị thay nội dung.

**Qua giai đoạn khi:** người mới vào đội phát hành được bản sửa đầu tiên trong ngày đầu tiên.

### Giai đoạn 3: Cloud và hạ tầng bằng code

**Kiến thức cần học:**

- Một cloud: mạng ảo, định danh và quyền (IAM), máy ảo, lưu trữ, database quản lý sẵn, cân bằng tải, log.
- **Terraform** hoặc **OpenTofu**: state, module, plan và apply, khóa state, xử lý khi hạ tầng thật lệch với code (drift).
- Tách môi trường thử và production bằng tài khoản hoặc project riêng, không chỉ bằng tên.
- Chi phí: đặt cảnh báo ngân sách **ngay ngày đầu tiên**, gắn nhãn tài nguyên, tắt môi trường thử ngoài giờ.
- Ansible cho cấu hình máy chủ, nếu còn dùng máy ảo.
- Serverless: khi nào rẻ, khi nào đắt.

**Dự án:** viết code hạ tầng cho ứng dụng giai đoạn 2 gồm mạng riêng, database, cân bằng tải. Xóa toàn bộ rồi dựng lại. Ghi thời gian, mục tiêu dưới 30 phút.

**Mẹo tiết kiệm:** thực hành mỗi buổi rồi xóa ngay bằng `terraform destroy`. Hóa đơn cloud bất ngờ là lý do nhiều người bỏ dở lộ trình.

### Giai đoạn 4: Kubernetes và GitOps

**Hỏi trước:** ứng dụng của bạn có cần Kubernetes không? Với vài dịch vụ, một máy chủ với Docker Compose hoặc một dịch vụ container quản lý sẵn thường rẻ và ít việc hơn. Nhưng nếu muốn đi làm DevOps, Kubernetes gần như bắt buộc: riêng trên blog này, nhiều tin tuyển dụng đã đăng có nhắc đến nó.

**Kiến thức cần học:**

- Pod, Deployment, Service, ConfigMap, Secret, Job, volume, namespace.
- Probe, requests và limits, tự co giãn, ngân sách gián đoạn (PodDisruptionBudget).
- RBAC, NetworkPolicy, Pod Security Standards.
- Helm và Kustomize.
- **GitOps** với Argo CD hoặc Flux, theo bốn nguyên tắc: mô tả dạng khai báo, có phiên bản và bất biến, tự động kéo về, liên tục đối chiếu.
- Triển khai dần: rolling, blue-green, canary.

**Thay đổi quan trọng cần biết:** dự án **Ingress NGINX đã ngừng bảo trì từ tháng 3/2026**, không còn bản vá bảo mật. Rất nhiều khóa học và hướng dẫn cũ vẫn dùng nó. Hướng thay thế được khuyến nghị là **Gateway API**, và đề thi CKA hiện hành cũng đã có phần này. Khi viết bài, bản Kubernetes mới nhất là 1.38.

**Một Deployment tử tế** (đã kiểm tra cấu trúc theo lược đồ Kubernetes 1.37):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  replicas: 3
  selector:
    matchLabels: { app: orders-api }
  template:
    metadata:
      labels: { app: orders-api }
    spec:
      securityContext:
        runAsNonRoot: true
      containers:
        - name: api
          image: ghcr.io/vi-du/orders-api:1.4.2   # không dùng tag latest
          ports: [{ containerPort: 8080 }]
          readinessProbe:            # chưa sẵn sàng thì không nhận traffic
            httpGet: { path: /health/ready, port: 8080 }
          livenessProbe:             # treo thì khởi động lại
            httpGet: { path: /health/live, port: 8080 }
            initialDelaySeconds: 10
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { memory: 256Mi }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
```

Lỗi hay gặp là để `livenessProbe` kiểm tra cả database. Khi database chậm, mọi pod bị khởi động lại cùng lúc và sự cố nhỏ thành sự cố lớn. Phần kiểm tra phụ thuộc nên nằm ở `readinessProbe`. Với .NET, xem [health check trong .NET 8]({% post_url 2024-11-25-implementing-health-checks-in-net-8 %}).

**Luyện tập:** dùng kind, k3d hoặc minikube trên máy cá nhân. Mỗi tuần một lần, cố tình làm hỏng một thứ rồi tự sửa.

### Giai đoạn 5: Quan sát và độ tin cậy

**Kiến thức cần học:**

- Ba loại tín hiệu: **metric, log, trace**. **OpenTelemetry** là chuẩn chung để thu thập, không phụ thuộc nhà cung cấp.
- Prometheus, Grafana, Loki hoặc bộ công cụ tương đương.
- Bốn tín hiệu vàng của Google SRE: độ trễ, lưu lượng, lỗi, mức bão hòa.
- **SLI, SLO, ngân sách lỗi.**
- Cảnh báo theo triệu chứng người dùng thấy, không theo CPU. Mỗi cảnh báo phải có việc để làm.
- Xử lý sự cố: vai trò, kênh liên lạc, biên bản không đổ lỗi (blameless postmortem).

**Ví dụ ngân sách lỗi:** dịch vụ nhận 2 triệu yêu cầu mỗi tháng, SLO 99,9%. Ngân sách lỗi là 2.000 yêu cầu. Giữa tháng đã dùng 1.700, đội dừng phát hành tính năng mới và tập trung vào độ ổn định. Nhờ con số này, cuộc tranh luận giữa "phát hành tiếp" và "dừng lại" có căn cứ thay vì dựa vào ai nói to hơn.

**Dự án:** gắn OpenTelemetry vào hai dịch vụ, dựng dashboard một màn hình, viết hai cảnh báo. Sau đó tạo sự cố giả và viết biên bản một trang.

### Giai đoạn 6: Bảo mật trong pipeline

**Kiến thức cần học:**

- Quét phụ thuộc, quét image, phân tích mã tĩnh, tìm secret lọt vào Git.
- **SBOM**, ký image bằng Sigstore, chứng thực nguồn gốc build theo khung **SLSA**.
- Quản lý secret bằng Vault hoặc dịch vụ của cloud, tốt hơn nữa là dùng danh tính ngắn hạn (OIDC) thay cho khóa dài hạn.
- Chính sách dạng code với Kyverno hoặc OPA: chặn image không ký, chặn container chạy root.

Chuỗi cung ứng phần mềm đã lên hạng 3 trong OWASP Top 10:2025. Pipeline là nơi có quyền cao nhất trong công ty, nên cũng là mục tiêu hấp dẫn nhất. Đi sâu hơn ở [bài 9: Cybersecurity]({% post_url 2027-01-09-lo-trinh-lap-trinh-vien-2027-9-cybersecurity %}).

## Kế hoạch 12 tuần đầu tiên

| Tuần | Việc chính | Sản phẩm |
|---|---|---|
| 1–2 | Linux, systemd, SSH, log | VPS chạy ứng dụng |
| 3 | DNS, TLS, Nginx | HTTPS tự gia hạn |
| 4 | Sao lưu và **phục hồi thử** | Biên bản phục hồi có thời gian |
| 5–6 | Dockerfile nhiều bước, Compose | Image dưới 200 MB, không chạy root |
| 7–8 | CI/CD | Merge là tự triển khai lên môi trường thử |
| 9–10 | Terraform trên một cloud | Hạ tầng dựng lại được |
| 11 | Metric, log, một dashboard | Cảnh báo gửi về điện thoại |
| 12 | Tạo sự cố giả, viết biên bản | Postmortem một trang |

Kubernetes không nằm trong 12 tuần này. Người nắm chắc 12 tuần trên học Kubernetes nhanh hơn nhiều so với người nhảy thẳng vào.

## Chứng chỉ

| Chứng chỉ | Hợp khi | Ghi chú |
|---|---|---|
| AWS, Azure hoặc GCP mức Associate | Sau giai đoạn 3 | Chọn theo cloud mà công ty dùng |
| **CKA** | Sau giai đoạn 4 | Thi thực hành. Tỷ trọng: gỡ lỗi 30%, kiến trúc cluster 25%, mạng 20%, workload 15%, lưu trữ 10% |
| CKS | Muốn theo hướng bảo mật | Cần có CKA trước |
| Terraform Associate | Cần chứng minh IaC | Ngắn, dễ ôn |

CKA đáng học nhất vì phần gỡ lỗi chiếm tỷ trọng cao nhất, giống việc thật.

## Dùng AI trong DevOps thế nào

- **Nên:** giải thích log, viết nháp Terraform, sinh truy vấn, tóm tắt sự cố.
- **Cẩn thận:** không để agent có quyền ghi vào production mà không có người duyệt. Không dán secret và log có dữ liệu cá nhân vào công cụ bên ngoài.
- **Đừng:** chấp nhận cấu hình IAM do AI viết mà chưa đọc từng dòng. AI thường cấp quyền rộng để "chạy được".

## Sai lầm thường gặp

- **Sưu tầm công cụ.** Biết một công cụ mỗi loại và hiểu nguyên lý là đủ. Đổi Jenkins sang GitHub Actions mất vài ngày nếu hiểu CI.
- **Sửa tay trên server** rồi quên đưa vào code.
- **Cảnh báo mọi thứ.** Sau hai tuần cả đội tắt thông báo.
- **Không thử phục hồi.** Biết bản sao lưu hỏng vào đúng ngày cần nó.
- **Trở thành "người deploy".** Mục tiêu là để đội tự triển khai được, không phải làm hộ họ mãi mãi.

## Đọc tiếp trong series

- [Bài 8: MLOps / Platform Engineer]({% post_url 2027-01-08-lo-trinh-lap-trinh-vien-2027-8-mlops-platform-engineer %}): bước tiếp theo tự nhiên sau DevOps.
- [Bài 2: Software Solution Architect]({% post_url 2027-01-02-lo-trinh-lap-trinh-vien-2027-2-software-solution-architect %}): nếu bạn thích phần thiết kế hơn vận hành.

## Nguồn tham khảo

Nguồn chính:

- [DevOps Roadmap – roadmap.sh](https://roadmap.sh/devops), [Kubernetes Roadmap – roadmap.sh](https://roadmap.sh/kubernetes) và [DevSecOps Roadmap – roadmap.sh](https://roadmap.sh/devsecops)
- [DevOps Roadmap 2026 – Milan Milanović, GitHub](https://github.com/milanm/DevOps-Roadmap): 12 bước, tài nguyên phần lớn miễn phí, cập nhật tháng 12/2026.
- [90DaysOfDevOps – Michael Cade, GitHub](https://github.com/MichaelCade/90DaysOfDevOps): học theo từng ngày.
- [DevOps Exercises – GitHub](https://github.com/bregman-arie/devops-exercises): câu hỏi và bài tập phỏng vấn.
- [DORA's software delivery performance metrics](https://dora.dev/guides/dora-metrics/) và [báo cáo DORA 2025](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
- [Monitoring Distributed Systems – Google SRE Book](https://sre.google/sre-book/monitoring-distributed-systems/)
- [GitOps Principles – OpenGitOps, GitHub](https://github.com/open-gitops/documents)
- [Ingress NGINX Retirement – Kubernetes Blog](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) và [Gateway API](https://gateway-api.sigs.k8s.io/)
- [CNCF Certification Curriculum – GitHub](https://github.com/cncf/curriculum): đề cương CKA, CKS chính thức.
- [SLSA – GitHub](https://github.com/slsa-framework/slsa)
