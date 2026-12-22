---
layout: post
categories: ["Sự nghiệp & Phỏng vấn"]
title: "Lộ trình cho lập trình viên 2027: MLOps / Platform Engineer"
subtitle: "Hai nghề chung một gốc: xây con đường trải nhựa để người khác đi nhanh, một bên cho lập trình viên, một bên cho người làm mô hình"
date: 2027-01-08 08:00:00 +0700
toc_h3: true
career: true
tags:
- Lộ trình
- roadmap
- MLOps
- Platform Engineer
- DevOps
- Kubernetes
- Machine Learning
- LLM
- Nghề nghiệp
series: "Lộ trình cho lập trình viên 2027"
series_order: 8
---

> Bài 8 của series. Đây là bài duy nhất **không dành cho người bắt đầu từ số không**: bạn nên có nền tương đương giai đoạn 1 đến 4 của [bài 7: DevOps]({% post_url 2027-01-07-lo-trinh-lap-trinh-vien-2027-7-devops %}). Từ nền đó, đi trọn cả hai nhánh mất khoảng 30 tuần với 8–10 giờ mỗi tuần, đi một nhánh mất khoảng 19–24 tuần. Code trong bài đã chạy thử. Phiên bản công cụ kiểm tra ngày 22/12/2026.

## Hai nghề, một ý tưởng

| | **Platform Engineer** | **MLOps Engineer** |
|---|---|---|
| Khách hàng nội bộ | Lập trình viên | Data scientist, ML và AI Engineer |
| Vấn đề phải giải | Mỗi đội tự dựng lại cùng một thứ | Mô hình chạy tốt trong notebook, chết ở production |
| Sản phẩm | Nền tảng tự phục vụ cho nhà phát triển | Đường ống từ dữ liệu, huấn luyện đến phục vụ và giám sát |
| Thước đo | Thời gian đưa dịch vụ mới lên chạy, mức độ được dùng | Thời gian đưa mô hình mới lên chạy, chất lượng sau triển khai |
| Đến từ | DevOps, back-end | DevOps, Data Engineer, ML Engineer |

Điểm chung: cả hai làm **sản phẩm cho đồng nghiệp**. Và hai nghề đang tiến lại gần nhau, vì nền tảng nội bộ nào cũng bị hỏi "cho tôi GPU", "cho tôi gọi LLM an toàn".

Quy mô nhu cầu: báo cáo DORA 2025 ghi nhận 90% tổ chức trong khảo sát đã áp dụng platform engineering ở mức nào đó, và coi nền tảng nội bộ chất lượng là nền để AI phát huy hiệu quả. Đây là khảo sát toàn cầu nên tỷ lệ ở Việt Nam có thể khác nhiều.

### DevOps, SRE và Platform Engineer khác nhau thế nào

- **DevOps** là cách làm việc: đội tự chịu trách nhiệm từ viết đến vận hành.
- **SRE** áp dụng kỹ thuật phần mềm vào độ tin cậy, dùng SLO và ngân sách lỗi.
- **Platform Engineer** giảm tải cho các đội bằng một lớp tự phục vụ, để "tự vận hành" không có nghĩa là mỗi đội phải thành chuyên gia Kubernetes.

## Lộ trình tổng quan

```mermaid
flowchart TB
    N["Nền: DevOps<br>container, CI/CD,<br>IaC, Kubernetes"] --> A["GĐ1<br>Kubernetes nâng cao<br>và chính sách"]
    A --> B["GĐ2<br>Nền tảng như sản phẩm"]
    A --> C["GĐ3<br>Vòng đời mô hình"]
    C --> D["GĐ4<br>Phục vụ và<br>giám sát mô hình"]
    B --> E["GĐ5<br>Nền tảng cho AI và LLM"]
    D --> E
    E --> F["GĐ6<br>Dự án cuối"]
```

| Giai đoạn | Thời lượng | Platform | MLOps |
|---|---|---|---|
| 1. Kubernetes nâng cao và chính sách | 5 tuần | Bắt buộc | Bắt buộc |
| 2. Nền tảng như sản phẩm | 6 tuần | Bắt buộc | Đọc lướt |
| 3. Vòng đời mô hình | 5 tuần | Đọc lướt | Bắt buộc |
| 4. Phục vụ và giám sát mô hình | 6 tuần | Đọc lướt | Bắt buộc |
| 5. Nền tảng cho AI và LLM | 5 tuần | Bắt buộc | Bắt buộc |
| 6. Dự án cuối | 3 tuần | Bắt buộc | Bắt buộc |
| **Tổng** | **30 tuần** | **19 tuần** | **24 tuần** |

## Lộ trình chi tiết

### Giai đoạn 1: Kubernetes nâng cao và chính sách

**Kiến thức cần học:**

- Vòng lặp điều hòa (reconciliation): trạng thái mong muốn, trạng thái thật, liên tục kéo về khớp nhau. Hiểu điều này là hiểu gần hết hệ sinh thái.
- **CRD và operator**: mở rộng API của Kubernetes bằng kiểu tài nguyên của riêng mình.
- Nhiều đội dùng chung cluster: namespace, hạn mức tài nguyên, cô lập mạng, khi nào phải tách cluster.
- Chính sách dạng code: Kyverno hoặc OPA Gatekeeper.
- Hạ tầng qua Kubernetes: Crossplane, hoặc Terraform chạy phía sau một API.
- Chi phí theo đội: OpenCost, gắn nhãn, báo cáo hằng tháng.

**Dự án:** viết một CRD đơn giản tên `AppEnvironment`: lập trình viên khai báo tên và kích cỡ, hệ thống tự tạo namespace, hạn mức, quyền và database thử.

### Giai đoạn 2: Nền tảng như một sản phẩm

Sai lầm lớn nhất của platform team là xây thứ mình thích rồi bắt mọi người dùng.

**Kiến thức cần học:**

- **Phỏng vấn người dùng**, và ở đây người dùng là lập trình viên trong công ty. Họ mất thời gian nhất ở đâu?
- **Golden path**: con đường mặc định, có sẵn mẫu, tài liệu, CI/CD, giám sát. Dùng thì nhanh, không dùng cũng được nhưng phải tự lo.
- **Cổng nội bộ (developer portal)** như Backstage: danh mục dịch vụ, ai sở hữu, tài liệu, mẫu tạo dự án.
- Giao diện tự phục vụ: portal, CLI, API hoặc một file YAML trong repo.
- **Nền tảng mỏng nhất đủ dùng**: bản đầu tiên có thể chỉ là một trang wiki và ba mẫu repo.
- Đo lường: thời gian từ "có ý tưởng" đến "chạy trên môi trường thử", tỷ lệ đội tự nguyện dùng, số phiếu hỗ trợ giảm.

CNCF có **mô hình trưởng thành** cho platform engineering, đánh giá năm mặt theo bốn mức. Dùng để tự xem mình đang ở đâu, không phải để chạy lên mức cao nhất:

| Mặt đánh giá | Mức khởi đầu | Mức cao |
|---|---|---|
| Đầu tư | Ai rảnh thì làm | Hệ sinh thái nhiều đội cùng đóng góp |
| Mức độ sử dụng | Rời rạc | Người dùng cùng tham gia phát triển |
| Giao diện | Quy trình riêng từng việc | Tích hợp thẳng vào công cụ hằng ngày |
| Vận hành | Làm theo yêu cầu | Dịch vụ được quản lý |
| Đo lường | Tùy hứng | Kết hợp số liệu và phản hồi |

**Dự án:** tạo mẫu "dịch vụ web mới". Từ lúc bấm nút đến lúc có URL chạy được, kèm log, dashboard và CI, phải dưới 15 phút. Nhờ một đồng nghiệp chưa biết gì thử, bạn ngồi im quan sát.

### Giai đoạn 3: Vòng đời mô hình

**Kiến thức cần học:**

- Học máy ở mức hiểu được: chia dữ liệu, quá khớp, precision, recall, F1. Xem [lộ trình học machine learning]({% post_url 2023-09-13-lo-trinh-hoc-machine-learning %}).
- Vì sao ML khác phần mềm thường: kết quả phụ thuộc **code, dữ liệu và tham số**. Phải quản lý phiên bản cả ba.
- Theo dõi thí nghiệm và kho mô hình với **MLflow**.
- Phiên bản dữ liệu: DVC, hoặc tính năng xem lại phiên bản cũ của bảng Iceberg.
- Pipeline huấn luyện: Airflow, Kubeflow Pipelines, hoặc Dagster.
- Ba mức tự động hóa thường được nhắc đến: làm tay toàn bộ, tự động huấn luyện lại, và tự động cả CI/CD cho chính pipeline. Nhiều công ty chỉ cần mức hai.

**Ví dụ: huấn luyện có ghi vết và cổng chất lượng** (đã chạy với MLflow 3.19 và scikit-learn 1.9):

```python
import mlflow, mlflow.sklearn
from sklearn.datasets import load_breast_cancer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import f1_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

X, y = load_breast_cancer(return_X_y=True, as_frame=True)
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)
params = {"C": 0.5, "max_iter": 1000}

mlflow.set_tracking_uri("sqlite:///mlflow.db")
mlflow.set_experiment("demo-phan-loai")
with mlflow.start_run():
    model = make_pipeline(StandardScaler(), LogisticRegression(**params)).fit(X_tr, y_tr)
    f1 = f1_score(y_te, model.predict(X_te))
    mlflow.log_params(params)
    mlflow.log_metric("f1", f1)
    if f1 >= 0.95:                       # cổng chất lượng trước khi đăng ký
        mlflow.sklearn.log_model(model, name="model", registered_model_name="demo-phan-loai")
    print(f"F1 = {f1:.3f}")
```

Mỗi lần chạy đạt ngưỡng tạo ra một phiên bản mô hình mới trong kho. Một chi tiết gặp phải khi thử: nếu thay bằng `RandomForestClassifier`, MLflow 3.19 từ chối lưu cho đến khi bạn khai báo kiểu dữ liệu được tin cậy (`skops_trusted_types`). Lý do là file mô hình lạ có thể gây hại khi nạp vào. Đó là bài học bảo mật tốt: **đừng nạp file mô hình không rõ nguồn gốc**.

**Dự án:** lấy một notebook bất kỳ của người khác, biến nó thành pipeline chạy lại được bằng một lệnh, cho ra cùng kết quả.

### Giai đoạn 4: Phục vụ và giám sát mô hình

**Kiến thức cần học:**

- Bốn kiểu phục vụ: theo lô ban đêm, trực tuyến qua API, theo luồng, chạy trên thiết bị. **Theo lô** rẻ nhất và đủ cho nhiều bài toán.
- **KServe** hoặc BentoML; tự co giãn, kể cả về 0.
- Triển khai an toàn: chạy bóng (shadow), canary, A/B, quay lại phiên bản trước.
- Lệch giữa lúc huấn luyện và lúc phục vụ (training-serving skew): tính đặc trưng bằng hai đoạn code khác nhau là nguồn lỗi kinh điển.
- **Trôi dữ liệu (data drift)** và **trôi khái niệm (concept drift)**: đầu vào thay đổi, hoặc quan hệ giữa đầu vào và kết quả thay đổi.
- Khi nào huấn luyện lại: theo lịch, theo ngưỡng, hay theo phán đoán của người.

**Ví dụ: đo độ lệch phân bố bằng PSI** (đã chạy thử):

```python
import numpy as np

def psi(expected, actual, bins=10):
    """Population Stability Index: độ lệch phân bố giữa dữ liệu train và dữ liệu thật."""
    edges = np.quantile(expected, np.linspace(0, 1, bins + 1))
    edges[0], edges[-1] = -np.inf, np.inf
    e = np.histogram(expected, edges)[0] / len(expected)
    a = np.histogram(actual, edges)[0] / len(actual)
    e, a = np.clip(e, 1e-6, None), np.clip(a, 1e-6, None)
    return float(np.sum((a - e) * np.log(a / e)))

rng = np.random.default_rng(0)
train = rng.normal(50, 10, 5000)
print("Không đổi :", round(psi(train, rng.normal(50, 10, 5000)), 3))   # 0.005
print("Lệch nhẹ  :", round(psi(train, rng.normal(53, 10, 5000)), 3))   # 0.098
print("Lệch mạnh :", round(psi(train, rng.normal(60, 12, 5000)), 3))   # 0.757
```

Quy ước hay dùng: dưới 0,1 là ổn, từ 0,1 đến 0,25 cần theo dõi, trên 0,25 cần xem xét. Đây là kinh nghiệm chung, không phải định luật. Drift chỉ nói "đầu vào khác trước", chưa chắc mô hình đã sai.

**Dự án:** phục vụ mô hình của giai đoạn 3 qua API trên Kubernetes, chạy canary 10%, dựng dashboard PSI cho năm đặc trưng quan trọng nhất.

### Giai đoạn 5: Nền tảng cho AI và LLM

Đây là chỗ hai nhánh gặp nhau, và là phần được hỏi nhiều nhất hiện nay.

**Kiến thức cần học:**

- **Cổng LLM (LLM gateway)**: một điểm vào chung cho mọi mô hình, có xác thực, hạn mức theo đội, ghi log, che dữ liệu cá nhân, chuyển dự phòng.
- Tự chạy mô hình: vLLM, SGLang. Các chỉ số cần theo dõi: thời gian đến token đầu tiên, số token mỗi giây, mức dùng bộ nhớ GPU.
- Chia sẻ và lập lịch GPU trên Kubernetes, hàng đợi cho việc huấn luyện, tránh GPU nằm không.
- **Eval như một dịch vụ**: đội nào cũng chạy được bộ kiểm tra trong CI. Phần eval được viết kỹ ở [bài 5: AI Engineer]({% post_url 2027-01-05-lo-trinh-lap-trinh-vien-2027-5-ai-engineer %}).
- Quản lý phiên bản prompt, theo dõi chi phí theo tính năng.
- Kho công cụ và MCP server được duyệt, có quyền tối thiểu.
- Golden path cho ứng dụng AI: mẫu dự án có sẵn cổng LLM, eval, ghi vết, giới hạn chi phí.

**Tính trước khi mua GPU.** So sánh theo tháng: tiền API ở mức dùng hiện tại, đối chiếu với tiền thuê hoặc khấu hao GPU, cộng điện, cộng thời gian người vận hành. Tự chạy thường chỉ có lợi khi mức dùng cao và đều, hoặc khi dữ liệu không được phép ra ngoài.

**Dự án:** dựng cổng LLM cho hai "đội" giả lập, mỗi đội có hạn mức riêng. Khi một nhà cung cấp lỗi, tự chuyển sang nhà cung cấp khác. Có bảng chi phí theo đội.

### Giai đoạn 6: Dự án cuối

Chọn theo nhánh:

- **Platform:** một nền tảng nhỏ gồm portal, hai golden path, chính sách bảo mật, bảng chi phí. Có ba người dùng thử và bản tổng hợp phản hồi.
- **MLOps:** một mô hình đi trọn vòng: dữ liệu mới đến, tự huấn luyện, qua cổng chất lượng, canary, giám sát, quay lại khi xấu đi.
- **Cả hai:** thêm golden path "tính năng AI mới" vào nền tảng.

## Kế hoạch 12 tuần đầu tiên

| Tuần | Nhánh Platform | Nhánh MLOps |
|---|---|---|
| 1 | Phỏng vấn 5 lập trình viên về chỗ mất thời gian | Phỏng vấn 3 người làm dữ liệu, xem notebook của họ |
| 2–3 | CRD, operator, chính sách | Nền ML, MLflow |
| 4–5 | Mẫu dự án đầu tiên, CI dùng chung | Biến notebook thành pipeline |
| 6–7 | Danh mục dịch vụ với Backstage | Phục vụ mô hình trên Kubernetes |
| 8–9 | Tự phục vụ database thử | Drift, dashboard, cảnh báo |
| 10 | Chi phí theo đội | Canary và quay lại phiên bản cũ |
| 11 | Cho 3 đội dùng thử | Huấn luyện lại tự động |
| 12 | Đo trước và sau, trình bày | Đo trước và sau, trình bày |

## Chứng chỉ

| Chứng chỉ | Hợp khi | Nội dung |
|---|---|---|
| **CNPA** (CNCF) | Nhánh Platform, mức nền | Khái niệm nền tảng 36%, quan sát và bảo mật 20%, phân phối liên tục 16%, còn lại là API, trải nghiệm và đo lường |
| **CNPE** (CNCF) | Nhánh Platform, thi thực hành | GitOps 25%, API và tự phục vụ 25%, quan sát 20%, kiến trúc 15%, chính sách bảo mật 15% |
| CKA | Cả hai nhánh | Nền Kubernetes, nên có trước |
| AWS Machine Learning Engineer – Associate | Nhánh MLOps trên AWS | Đề cũ MLA-C01 bản tiếng Anh dừng sau ngày 28/09/2026, thay bằng **MLA-C02**. Kiểm tra mã đề trước khi mua tài liệu |

Đề cương CNPE là danh sách kỹ năng tốt để tự kiểm tra, kể cả khi bạn không định thi.

## Sai lầm thường gặp

- **Xây nền tảng cho 50 đội khi công ty có 5.** Với công ty nhỏ, ba mẫu repo tốt hơn một portal.
- **Bắt buộc dùng.** Nền tảng tốt thì người ta tự tìm đến. Nếu phải ép, hãy hỏi vì sao.
- **Bê nguyên Kubeflow về** cho một mô hình chạy mỗi tuần một lần.
- **Giám sát hạ tầng mà quên giám sát chất lượng mô hình.** API trả về 200 với kết quả sai vẫn là hỏng.
- **Không có người sở hữu mô hình.** Mô hình cũ chạy ba năm không ai dám tắt.

## Đọc tiếp trong series

- [Bài 7: DevOps]({% post_url 2027-01-07-lo-trinh-lap-trinh-vien-2027-7-devops %}): nền bắt buộc của bài này.
- [Bài 6: Data Engineer]({% post_url 2027-01-06-lo-trinh-lap-trinh-vien-2027-6-data-engineer %}): đường ống dữ liệu đứng trước mô hình.
- [Bridging DataOps and MLOps]({% post_url 2023-08-12-bridging-dataops-mlops %}): các thành phần chính của MLOps.

## Nguồn tham khảo

Nguồn cho nhánh Platform:

- [CNCF Platforms White Paper – GitHub](https://github.com/cncf/tag-app-delivery/blob/main/platforms-whitepaper/v1/index.md)
- [Platform Engineering Maturity Model – CNCF, GitHub](https://github.com/cncf/tag-app-delivery/tree/main/platforms-maturity-model)
- [CNPA, CNPE Curriculum – CNCF, GitHub](https://github.com/cncf/curriculum)
- [Backstage – GitHub](https://github.com/backstage/backstage)
- [2025 State of AI-assisted Software Development – DORA](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)

Nguồn cho nhánh MLOps:

- [MLOps Roadmap – roadmap.sh](https://roadmap.sh/mlops)
- [MLOps Zoomcamp – DataTalksClub, GitHub](https://github.com/DataTalksClub/mlops-zoomcamp): khóa miễn phí tự học, từ theo dõi thí nghiệm đến giám sát.
- [MLflow – GitHub](https://github.com/mlflow/mlflow) và [KServe – GitHub](https://github.com/kserve/kserve)
- [vLLM – GitHub](https://github.com/vllm-project/vllm)
- [September 2026 new offerings – AWS Training and Certification Blog](https://aws.amazon.com/blogs/training-and-certification/september-2026-new-offerings/)

Sách nên có: *Designing Machine Learning Systems* (Chip Huyen), *Team Topologies* (Matthew Skelton, Manuel Pais).
