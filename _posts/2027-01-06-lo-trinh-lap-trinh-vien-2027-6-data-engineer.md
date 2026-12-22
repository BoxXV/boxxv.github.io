---
layout: post
categories: ["Sự nghiệp & Phỏng vấn"]
title: "Lộ trình cho lập trình viên 2027: Data Engineer"
subtitle: "SQL, mô hình dữ liệu, pipeline chạy lại được và lakehouse: học theo thứ tự ít lỗi thời nhất, không theo danh sách công cụ"
date: 2027-01-06 08:00:00 +0700
toc_h3: true
career: true
tags:
- Lộ trình
- roadmap
- Data Engineer
- SQL
- Big Data
- Python
- Database
- Nghề nghiệp
series: "Lộ trình cho lập trình viên 2027"
series_order: 6
---

> Bài 6 của series, dành cho lập trình viên thấy vui khi con số ở hai báo cáo khớp nhau. Data Engineer xây đường ống đưa dữ liệu từ nơi sinh ra đến nơi được dùng, sao cho đúng, đúng giờ và chạy lại được. Lộ trình khoảng 32 tuần với 8–10 giờ mỗi tuần. Hầu hết bài tập chạy được trên một laptop, không cần thuê cloud. Phiên bản công cụ kiểm tra ngày 22/12/2026.

## Công việc thật trông như thế nào

Vòng đời dữ liệu gồm năm bước: **sinh ra, thu nhận, lưu trữ, biến đổi, phục vụ**. Data Engineer chịu trách nhiệm phần giữa và chịu trận khi hai đầu có vấn đề.

| Lúc | Việc thường gặp |
|---|---|
| Sáng | Pipeline đêm qua lỗi vì hệ thống nguồn đổi tên một cột |
| Trưa | Kế toán hỏi vì sao doanh thu trên dashboard lệch 0,3% so với ERP |
| Chiều | Thiết kế bảng cho báo cáo mới, viết kiểm tra chất lượng |
| Tối | Chạy lại dữ liệu ba tháng vì định nghĩa "khách hàng mới" thay đổi |

Hai kỹ năng cứu bạn nhiều nhất trong bảng này là **mô hình dữ liệu** và **pipeline chạy lại được mà không sai**. Tên công cụ đứng sau.

**Thị trường:** báo cáo ITviec 2025–2026 ghi lương trung vị Data Engineer là 41,3 triệu đồng, cao hơn Back-end (37,8) và Full-stack (37,25) trong cùng khảo sát 1.839 người thực hiện năm 2025.

## Bạn đã có gì, còn thiếu gì

| Xuất phát điểm | Dùng lại được | Thiếu nhiều nhất |
|---|---|---|
| Back-end | SQL, API, Git, deploy | Mô hình phân tích, xử lý khối lượng lớn |
| DBA, SQL Developer | SQL sâu, hiệu năng | Python, điều phối, CI/CD |
| Data Analyst | Hiểu nghiệp vụ, SQL, dashboard | Kỹ thuật phần mềm, hạ tầng |
| QA | Kiểm tra dữ liệu | SQL nâng cao, pipeline |
| Người làm BI, Excel | Hiểu báo cáo | Lập trình, tự động hóa |

Khác biệt lớn với back-end: bảng nghiệp vụ (OLTP) được chuẩn hóa để **ghi** đúng, bảng phân tích (OLAP) được thiết kế để **đọc** nhanh và dễ hiểu. Hai mục tiêu này trái ngược nhau.

## Lộ trình tổng quan

```mermaid
flowchart TB
    subgraph X["Thu nhận"]
        direction LR
        S1["Database nghiệp vụ"] --> I["Batch, CDC"]
        S2["API, file, sự kiện"] --> I
        I --> R[("Raw<br>giữ bản gốc")]
    end
    subgraph Y["Biến đổi và phục vụ"]
        direction LR
        T["Staging<br>làm sạch, đổi kiểu"] --> M[("Mart<br>fact, dimension")]
        M --> B["Dashboard"]
        M --> AI["AI, ML"]
        M --> O["Đẩy ngược về<br>CRM, ERP"]
    end
    X --> Y
```

| Giai đoạn | Thời lượng | Kết quả phải có |
|---|---|---|
| 1. SQL nâng cao và Python cho dữ liệu | 5 tuần | Pipeline đọc API vào database, chạy lại không trùng |
| 2. Mô hình dữ liệu và kho dữ liệu | 6 tuần | Star schema cho một nghiệp vụ thật |
| 3. Biến đổi, kiểm thử, chất lượng | 5 tuần | Dự án dbt có test và tài liệu |
| 4. Điều phối và vận hành | 5 tuần | Pipeline theo lịch, có cảnh báo và chạy bù |
| 5. Lakehouse và xử lý phân tán | 6 tuần | Bảng Iceberg trên object storage |
| 6. CDC và streaming | 5 tuần | Dữ liệu gần thời gian thực từ PostgreSQL |

## Lộ trình chi tiết

### Giai đoạn 1: SQL nâng cao và Python

**Kiến thức cần học:**

- **SQL**: window function (`row_number`, `lag`, tổng lũy kế), CTE, `QUALIFY`, `MERGE`, xử lý `NULL`, múi giờ.
- Đọc kế hoạch thực thi, index, phân vùng. Xem [quy tắc thiết kế cơ sở dữ liệu]({% post_url 2024-04-15-quy-tac-thiet-ke-co-so-du-lieu %}).
- **Python**: gọi API có phân trang, xử lý file lớn theo khối, ghi log, cấu hình, test.
- Định dạng file: CSV, JSON, **Parquet**. Hiểu vì sao lưu theo cột đọc nhanh hơn cho phân tích.
- **DuckDB**: kho dữ liệu nhỏ chạy ngay trong laptop, dùng để học gần như mọi khái niệm.

**Khái niệm quan trọng nhất của cả nghề: idempotency.** Chạy một lần hay năm lần thì kết quả vẫn như nhau. Ví dụ dưới đây nạp đơn hàng theo ngày, đã chạy thử với DuckDB 2.0:

```python
import duckdb, sys

run_date = sys.argv[1]                      # ví dụ 2027-01-05
con = duckdb.connect("kho.duckdb")
con.execute("""CREATE TABLE IF NOT EXISTS fct_orders(
    order_id INTEGER, order_date DATE, store_id INTEGER, amount DECIMAL(12,2))""")

con.execute("BEGIN")
con.execute("DELETE FROM fct_orders WHERE order_date = ?", [run_date])
con.execute("""
    INSERT INTO fct_orders
    SELECT order_id, order_date, store_id, amount
    FROM read_csv('raw/orders.csv', header = true)
    WHERE order_date = CAST(? AS DATE)
    QUALIFY row_number() OVER (PARTITION BY order_id ORDER BY updated_at DESC) = 1
""", [run_date])
bad = con.execute("""SELECT count(*) FROM fct_orders
                     WHERE order_date = ? AND (amount < 0 OR store_id IS NULL)""",
                  [run_date]).fetchone()[0]
if bad:
    con.execute("ROLLBACK")
    sys.exit(f"Dừng: {bad} dòng sai chất lượng, dữ liệu cũ được giữ nguyên")
con.execute("COMMIT")
```

Bốn ý trong 25 dòng: xóa rồi ghi lại đúng **một ngày**, chỉ lấy **phiên bản mới nhất** của mỗi đơn, **kiểm tra trước khi chốt**, và **hoàn tác** nếu dữ liệu xấu. Pipeline lớn ở công ty nào cũng xoay quanh bốn ý này.

### Giai đoạn 2: Mô hình dữ liệu và kho dữ liệu

Đây là phần ít thay đổi nhất trong mấy chục năm, và cũng là phần người tự học hay bỏ qua nhất.

**Kiến thức cần học:**

- **Star schema** theo Kimball: bảng sự kiện (fact) ở giữa, bảng chiều (dimension) xung quanh.
- **Độ mịn (grain)**: một dòng đại diện cho cái gì. Viết câu này trước khi tạo bảng, ví dụ "một dòng là một mặt hàng trong một đơn".
- Chiều thay đổi chậm (**SCD**): loại 1 ghi đè, loại 2 thêm dòng mới có ngày hiệu lực.
- Khóa thay thế, chiều thời gian, chiều dùng chung giữa nhiều fact.
- Các lớp raw, staging, mart. Luôn giữ bản gốc để tính lại được.
- Kiến trúc: data warehouse, data lake, lakehouse, và khi nào chỉ cần PostgreSQL.

**Ví dụ vì sao cần SCD loại 2:** nhân viên An chuyển từ chi nhánh Hà Nội sang Đà Nẵng ngày 01/07. Nếu ghi đè, doanh số nửa đầu năm của An tự động chạy sang Đà Nẵng và báo cáo cũ không bao giờ khớp lại được.

| employee_key | employee_id | branch | valid_from | valid_to |
|---|---|---|---|---|
| 101 | AN | Hà Nội | 2026-01-01 | 2026-06-30 |
| 245 | AN | Đà Nẵng | 2026-07-01 | 9999-12-31 |

**Dự án:** mô hình hóa bán hàng cho một chuỗi cửa hàng: đơn, trả hàng, khuyến mãi, tồn kho cuối ngày. Trả lời được "doanh thu theo chi nhánh tại thời điểm bán".

**Qua giai đoạn khi:** bạn giải thích được vì sao không nối trực tiếp hai bảng fact có độ mịn khác nhau.

### Giai đoạn 3: Biến đổi, kiểm thử, chất lượng

**Kiến thức cần học:**

- **dbt**: mô hình SQL có phụ thuộc, test, tài liệu, chạy tăng dần (incremental).
- Test: không trùng, không rỗng, đúng tập giá trị, khớp khóa ngoại, độ tươi của nguồn.
- **Hợp đồng dữ liệu (data contract)** với đội làm hệ thống nguồn: đổi cột phải báo trước.
- Nguồn gốc dữ liệu (lineage): sửa một cột thì báo cáo nào bị ảnh hưởng.
- CI cho dữ liệu: mỗi pull request chạy test trên dữ liệu mẫu.
- Dùng AI viết SQL thì được, nhưng phải có test chặn lại trước khi vào mart.

**Lưu ý phiên bản:** dbt 2.0 là bản viết lại bằng Rust, phân phối dạng một file chạy, không cần Python. Nhánh 1.x viết bằng Python được giữ riêng. Nhiều khóa học vẫn dạy 1.x; khái niệm như nhau nhưng cài đặt và một số cú pháp chặt hơn ở bản mới. Kiểm tra bản mà dự án đang dùng trước khi làm theo hướng dẫn.

**Dự án:** chuyển toàn bộ SQL của giai đoạn 2 sang dbt với DuckDB, có ít nhất 20 test, xuất trang tài liệu.

### Giai đoạn 4: Điều phối và vận hành

**Kiến thức cần học:**

- **Airflow** hoặc Dagster, Prefect. Khái niệm chung: DAG, phụ thuộc, thử lại, chạy bù (backfill), hạn chót.
- Airflow 2 đã **hết hỗ trợ từ 22/04/2026**. Học thẳng Airflow 3 (hiện tại 3.4), bỏ qua tài liệu cũ.
- Tham số theo ngày chạy, không dùng "hôm nay" trong code. Đây là lý do số một khiến chạy bù bị sai.
- Cảnh báo có ý nghĩa: trễ hạn, thiếu dòng, lệch bất thường so với trung bình.
- Docker, CI/CD, quản lý secret. Học thêm ở [bài 7: DevOps]({% post_url 2027-01-07-lo-trinh-lap-trinh-vien-2027-7-devops %}).
- Runbook: mỗi pipeline có một trang ghi rõ hỏng thì làm gì, báo ai.

**Dự án:** lập lịch pipeline giai đoạn 3 chạy hằng đêm. Cố tình làm hỏng nguồn ba ngày, sau đó chạy bù và chứng minh số liệu đúng.

### Giai đoạn 5: Lakehouse và xử lý phân tán

**Kiến thức cần học:**

- Object storage (S3 hoặc tương đương), phân vùng, vấn đề quá nhiều file nhỏ.
- **Định dạng bảng mở**: Apache Iceberg, Delta Lake. Chúng thêm giao dịch, xem lại phiên bản cũ và đổi cấu trúc bảng cho file Parquet.
- Catalog, phân quyền theo cột và theo dòng.
- **Spark**: shuffle, lệch dữ liệu (skew), số phân vùng, đọc giao diện theo dõi.
- Một nền tảng cloud: BigQuery, Snowflake, Databricks, Redshift hoặc Fabric. Học một, hiểu mô hình tính tiền của nó.

**Chọn công cụ theo khối lượng, không theo mốt** (mốc ước lượng, tùy cấu hình và cách truy vấn):

| Dữ liệu cần xử lý mỗi lần | Thử trước tiên |
|---|---|
| Dưới 10 GB | PostgreSQL hoặc DuckDB |
| 10 GB – 1 TB | DuckDB trên máy mạnh, hoặc kho dữ liệu cloud |
| Trên 1 TB, hoặc cần nhiều máy | Spark, kho dữ liệu cloud lớn |

Rất nhiều công ty Việt Nam nằm ở hai dòng đầu. Nói được "hệ thống này chưa cần Spark" trong buổi phỏng vấn là một điểm cộng.

**Dự án:** đưa 100 GB dữ liệu mở lên bảng Iceberg, so sánh thời gian và chi phí giữa DuckDB và Spark cho cùng năm câu truy vấn.

### Giai đoạn 6: CDC và streaming

**Kiến thức cần học:**

- **CDC (Change Data Capture)** với Debezium: đọc nhật ký giao dịch của database thay vì quét bảng.
- **Kafka**: topic, partition, consumer group, thời hạn lưu, khóa tin nhắn quyết định thứ tự. Từ bản 4.0, Kafka chạy không cần ZooKeeper, nên hướng dẫn nào còn yêu cầu cài ZooKeeper thì đã cũ.
- Thời điểm xảy ra và thời điểm xử lý, cửa sổ thời gian, dữ liệu đến muộn, watermark.
- Flink hoặc Spark Structured Streaming.
- Ít nhất một lần cộng idempotency thường thực tế hơn "đúng một lần".

**Hỏi trước khi làm streaming:** người dùng sẽ **hành động khác đi** nếu dữ liệu mới hơn 10 phút không? Nếu không, chạy batch mỗi 15 phút rẻ hơn và dễ sửa hơn nhiều.

**Dự án:** đồng bộ đơn hàng từ PostgreSQL sang kho dữ liệu qua Debezium và Kafka, hiển thị tồn kho gần thời gian thực.

## Dữ liệu cá nhân và pháp lý

Từ 01/01/2026, Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15 có hiệu lực, bên cạnh Luật Dữ liệu có hiệu lực từ 01/07/2025. Với Data Engineer, việc cần làm rất cụ thể:

- Đánh dấu cột chứa dữ liệu cá nhân ngay ở lớp staging.
- Che hoặc băm trước khi đưa vào mart dùng chung.
- Xóa được dữ liệu của một người ở mọi lớp, kể cả bản sao lưu và file raw.
- Ghi nhật ký ai truy vấn gì.
- Không dùng bản sao dữ liệu thật để phát triển.

Thiết kế từ đầu thì mất vài ngày, làm bù sau hai năm thì mất cả quý.

## Kế hoạch 12 tuần đầu tiên

| Tuần | Việc chính | Sản phẩm |
|---|---|---|
| 1–2 | Window function, `QUALIFY`, 40 bài SQL | Repo lời giải |
| 3 | Python gọi API, ghi Parquet | Lớp raw |
| 4 | Pipeline idempotent với DuckDB | Chạy 5 lần, kết quả không đổi |
| 5–6 | Star schema, SCD loại 2 | Sơ đồ và bảng |
| 7–8 | dbt, test, tài liệu | Dự án dbt |
| 9–10 | Airflow 3, chạy bù | Pipeline theo lịch |
| 11 | Dashboard, đối soát với nguồn | Báo cáo khớp số |
| 12 | Viết bài giải thích thiết kế | Bài viết và repo |

**Mốc thời gian đáng chú ý:** khóa miễn phí **Data Engineering Zoomcamp 2027** bắt đầu ngày **18/01/2027**, có bài tập chấm điểm, dự án và chứng nhận khi học theo đợt. Giáo trình năm nay đi theo hướng DuckDB, điều phối, lakehouse với Iceberg, dbt, và vận hành pipeline, khớp khá sát với giai đoạn 1 đến 5 ở trên. Học cùng một đợt có hạn nộp bài dễ giữ nhịp hơn tự học.

## Sai lầm thường gặp

- **Học Spark và Kafka trước khi vững SQL.** Phỏng vấn gần như luôn bắt đầu bằng SQL.
- **Bỏ qua bước định nghĩa số liệu.** "Doanh thu" có trừ hàng trả, có thuế, tính theo ngày đặt hay ngày giao?
- **Sửa tay dữ liệu trong bảng cuối.** Lần chạy sau sẽ ghi đè, và không ai biết vì sao số đổi.
- **Dashboard đẹp, không có đối soát.** Mất niềm tin một lần, người dùng quay về Excel.
- **Pipeline không ai sở hữu.** Mỗi bảng quan trọng cần một cái tên người.

## Đọc tiếp trong series

- [Bài 5: AI Engineer]({% post_url 2027-01-05-lo-trinh-lap-trinh-vien-2027-5-ai-engineer %}): người dùng dữ liệu mới của bạn.
- [Bài 8: MLOps / Platform Engineer]({% post_url 2027-01-08-lo-trinh-lap-trinh-vien-2027-8-mlops-platform-engineer %}): khi pipeline phục vụ mô hình.
- [Bài 4: Tự động hóa công nghiệp]({% post_url 2027-01-04-lo-trinh-lap-trinh-vien-2027-4-tu-dong-hoa-cong-nghiep %}): nguồn dữ liệu máy móc trong nhà máy.

## Nguồn tham khảo

Nguồn chính:

- [Data Engineer Roadmap – roadmap.sh](https://roadmap.sh/data-engineer)
- [Data Engineering Zoomcamp – DataTalksClub, GitHub](https://github.com/DataTalksClub/data-engineering-zoomcamp): khóa miễn phí có dự án cuối khóa, giáo trình 2027.
- [Data Engineer Handbook – DataExpert, GitHub](https://github.com/DataExpert-io/data-engineer-handbook): tổng hợp sách, cộng đồng, dự án, câu hỏi phỏng vấn, cập nhật thường xuyên.
- [Apache Airflow – GitHub](https://github.com/apache/airflow): bảng vòng đời phiên bản.
- [dbt – GitHub](https://github.com/dbt-labs/dbt-core): thông tin bản 2.0.
- [Apache Iceberg](https://iceberg.apache.org/), [Apache Kafka](https://kafka.apache.org/), [DuckDB](https://duckdb.org/docs/)

Sách nên có: *Fundamentals of Data Engineering* (Joe Reis, Matt Housley), *The Data Warehouse Toolkit* (Ralph Kimball, Margy Ross), *Designing Data-Intensive Applications* (Martin Kleppmann).

Số liệu và pháp lý:

- [Báo cáo lương IT và thị trường tuyển dụng IT 2025–2026 – ITviec](https://itviec.com/bao-cao/luong-it-va-thi-truong-tuyen-dung-it-vietnam)
- [Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15 – Thư viện Pháp luật](https://thuvienphapluat.vn/van-ban/Bo-may-hanh-chinh/Law-91-2025-QH15-Personal-Data-Protection-665440.aspx?tab=1)
- [Khung pháp lý dữ liệu và an ninh mạng 2024–2026 – Kinh tế Sài Gòn](https://thesaigontimes.vn/chi-thi-57-va-co-hoi-cho-san-pham-an-ninh-mang-make-in-vietnam/)
