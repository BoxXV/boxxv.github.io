---
layout: post
categories: ["Sự nghiệp & Phỏng vấn"]
title: "Lộ trình cho lập trình viên 2027: IoT"
subtitle: "Từ cảm biến, firmware và MQTT đến nền tảng dữ liệu, edge AI và bảo mật, với hai nhánh: ứng dụng IoT và nhúng"
date: 2027-01-03 08:00:00 +0700
toc_h3: true
career: true
tags:
- Lộ trình
- roadmap
- IoT
- Embedded
- MQTT
- ESP32
- Raspberry Pi
- Nghề nghiệp
series: "Lộ trình cho lập trình viên 2027"
series_order: 3
---

> Bài 3 của series, dành cho lập trình viên phần mềm muốn bước sang thế giới có dây điện. IoT không phải một công nghệ mà là một chuỗi: cảm biến, vi điều khiển, mạng, nền tảng dữ liệu, ứng dụng. Bài này chỉ ra phần nào kỹ năng cũ dùng lại được, phần nào phải học mới, và một lộ trình khoảng 30 tuần với 8–10 giờ mỗi tuần. Code trong bài đã chạy thử trên máy với broker cục bộ. Phiên bản phần mềm được kiểm tra ngày 22/12/2026.

## Chọn nhánh trước khi mua linh kiện

| | **Nhánh A: Ứng dụng IoT** | **Nhánh B: Nhúng (Embedded)** |
|---|---|---|
| Làm gì | Thu nhận dữ liệu, lưu trữ, dashboard, cảnh báo, điều khiển từ xa | Viết firmware, làm việc với cảm biến, tối ưu pin và bộ nhớ |
| Ngôn ngữ chính | Python, C#, Java, TypeScript, Go | C, C++, dần thêm Rust |
| Dùng lại từ nghề cũ | Rất nhiều: API, database, web, cloud | Ít hơn: thuật toán, Git, kiểm thử |
| Phải học mới | Giao thức, thiết bị mất kết nối, dữ liệu chuỗi thời gian | Điện tử, thanh ghi, ngắt, RTOS, thiết bị đo |
| Thời gian để làm được việc | Khoảng 20–24 tuần | Khoảng 12 tháng trở lên |

Lộ trình dưới đây đi theo nhánh A, nhưng có đủ phần nhúng để bạn tự làm thiết bị thử nghiệm và nói chuyện được với kỹ sư phần cứng. Cuối bài có đường rẽ sang nhánh B.

Về thị trường trong nước, báo cáo ITviec 2025–2026 (khảo sát 1.839 người trong năm 2025) ghi lương trung vị của Embedded Engineer là 34,35 triệu đồng, tăng lên khoảng 60,65 triệu ở nhóm trên 8 năm kinh nghiệm. Báo cáo không có mục riêng cho IoT.

## Bạn đã có gì, còn thiếu gì

| Thói quen của lập trình viên web | Thực tế trong IoT |
|---|---|
| Server luôn bật, mạng luôn có | Thiết bị mất điện, mất sóng, ngủ để tiết kiệm pin |
| Lỗi thì deploy lại trong 5 phút | Thiết bị nằm trên nóc nhà xưởng cách 300 km |
| Dữ liệu vào là đúng kiểu | Cảm biến trôi, nhiễu, trả về −127°C khi lỏng dây |
| Bộ nhớ tính bằng GB | Vi điều khiển có vài trăm KB RAM |
| Thời gian lấy từ hệ điều hành | Đồng hồ thiết bị sai, phải đồng bộ và ghi cả thời điểm nhận |

Ai chấp nhận được bảng này sẽ học IoT rất nhanh, vì phần còn lại là phần mềm quen thuộc.

## Lộ trình tổng quan

```mermaid
flowchart TB
    subgraph X["Tại hiện trường"]
        direction LR
        S["Cảm biến,<br>cơ cấu chấp hành"] --> M["Vi điều khiển<br>ESP32, STM32"] -->|"BLE, LoRaWAN,<br>Modbus, Wi-Fi"| G["Gateway / Edge"]
    end
    subgraph Y["Trên server hoặc cloud"]
        direction LR
        B["Broker, thu nhận"] --> D[("Dữ liệu<br>chuỗi thời gian")] --> U["Dashboard,<br>cảnh báo, API"]
    end
    X -->|"Dữ liệu: MQTT qua TLS"| Y
    Y -.->|"Lệnh, OTA"| X
```

| Giai đoạn | Thời lượng | Tương ứng khối nào |
|---|---|---|
| 1. Điện tử cơ bản và thiết bị đầu tiên | 5 tuần | Cảm biến, vi điều khiển |
| 2. Giao thức và kết nối | 5 tuần | Mũi tên giữa các khối |
| 3. Thu nhận và lưu trữ dữ liệu | 6 tuần | Broker, dữ liệu |
| 4. Quản lý thiết bị và bảo mật | 5 tuần | Lệnh, OTA, TLS |
| 5. Edge và AI tại thiết bị | 5 tuần | Gateway |
| 6. Dự án hoàn chỉnh | 4 tuần | Toàn bộ |

## Lộ trình chi tiết

### Giai đoạn 1: Điện tử cơ bản và thiết bị đầu tiên

**Kiến thức cần học:**

- Điện áp, dòng, điện trở, định luật Ohm, điện trở kéo lên và kéo xuống. Khác biệt giữa mức logic 3,3 V và 5 V: nối sai là hỏng chip.
- GPIO, ADC, PWM, và ba chuẩn giao tiếp trong mạch: **UART, I2C, SPI**.
- Đọc datasheet: chỉ cần tìm được điện áp, sơ đồ chân, địa chỉ I2C và dải đo.
- Vòng lặp chính, ngắt (interrupt), không dùng `delay()` khi thiết bị phải làm hai việc cùng lúc.
- Đồng hồ vạn năng: đo điện áp và kiểm tra thông mạch.

**Mua gì:** một bo ESP32, breadboard, dây cắm, cảm biến nhiệt ẩm I2C, một relay, một đèn LED, một đồng hồ đo giá rẻ. Chưa cần mua máy hiện sóng.

**Công cụ:** bắt đầu bằng Arduino hoặc PlatformIO cho nhanh, sau đó chuyển sang **ESP-IDF** (nhánh hiện tại là 6.1) nếu làm nghiêm túc. MicroPython tiện để thử ý tưởng.

**Dự án:** trạm đo nhiệt độ, độ ẩm, tự bật quạt khi vượt ngưỡng, có vùng trễ (hysteresis) để quạt không bật tắt liên tục.

**Cảnh báo an toàn:** trong giai đoạn học chỉ dùng nguồn điện áp thấp (USB, pin). Không tự đấu relay vào điện lưới 220 V khi chưa có người có chuyên môn điện hướng dẫn.

### Giai đoạn 2: Giao thức và kết nối

**Chọn kết nối vật lý:**

| Công nghệ | Tầm xa | Tốc độ | Pin | Hợp với |
|---|---|---|---|---|
| Wi-Fi | Vài chục mét | Cao | Tốn | Nhà, văn phòng, có ổ điện |
| Bluetooth LE | Vài chục mét | Thấp | Rất tiết kiệm | Thiết bị đeo, cảm biến gần điện thoại |
| Zigbee / Thread | Dạng lưới | Thấp | Tiết kiệm | Nhà thông minh |
| LoRaWAN | Vài km | Rất thấp | Nhiều năm | Nông nghiệp, đồng hồ nước |
| 4G, LTE-M, NB-IoT | Theo nhà mạng | Từ thấp đến cao | Tùy loại | Xe, thiết bị phân tán |
| RS-485 / Ethernet | Có dây | Ổn định | Không áp dụng | Nhà máy |

**Matter** là chuẩn chung cho nhà thông minh, chạy trên Wi-Fi, Ethernet và Thread; bộ mã nguồn mở chính thức đã tới nhánh 1.6. Nếu làm sản phẩm gia dụng thì nên học, làm công nghiệp thì chưa cần.

**Giao thức ứng dụng cần nắm:**

- **MQTT** là trọng tâm: broker, topic, wildcard `+` và `#`, QoS 0/1/2, retained message, Last Will, phiên bền vững. MQTT 5 thêm mã lý do, thời hạn tin nhắn, thuộc tính người dùng.
- HTTP cho cấu hình và tải firmware. CoAP cho thiết bị rất yếu.
- **Modbus** và **OPC UA** nếu làm trong nhà máy, xem [bài 4]({% post_url 2027-01-04-lo-trinh-lap-trinh-vien-2027-4-tu-dong-hoa-cong-nghiep %}).

**Ví dụ: thiết bị giả lập gửi dữ liệu.** Không cần phần cứng, chỉ cần cài broker Mosquitto và thư viện `paho-mqtt` bản 2:

```python
import json, random, time
import paho.mqtt.client as mqtt

DEVICE = "sensor-01"
BASE = f"nha-may/kho-a/{DEVICE}"

client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, client_id=DEVICE)
# Broker tự phát "offline" nếu thiết bị mất kết nối đột ngột
client.will_set(f"{BASE}/status", "offline", qos=1, retain=True)
client.connect("localhost", 1883, keepalive=30)
client.loop_start()
client.publish(f"{BASE}/status", "online", qos=1, retain=True)

for seq in range(1, 6):
    data = {"seq": seq, "ts": time.time(), "temp_c": round(random.uniform(24, 32), 1)}
    client.publish(f"{BASE}/telemetry", json.dumps(data), qos=1).wait_for_publish()
    time.sleep(0.2)

client.publish(f"{BASE}/status", "offline", qos=1, retain=True).wait_for_publish()
client.disconnect()
```

Ba chi tiết đáng học trong đoạn này: **Last Will** để biết thiết bị chết, **retain** để người vào sau biết trạng thái mới nhất, và **số thứ tự** `seq` để phát hiện mất hoặc trùng tin.

**Qua giai đoạn khi:** bạn giải thích được vì sao QoS 1 vẫn có thể gửi trùng và ai phải xử lý việc đó.

### Giai đoạn 3: Thu nhận và lưu trữ dữ liệu

Đây là chỗ kinh nghiệm back-end phát huy.

**Kiến thức cần học:**

- Thiết kế topic theo cấu trúc địa điểm, khu vực, thiết bị, loại dữ liệu. Topic sai rất khó sửa khi đã có nghìn thiết bị ngoài hiện trường.
- **Database chuỗi thời gian**: TimescaleDB (dựa trên PostgreSQL), InfluxDB, hoặc ClickHouse khi dữ liệu lớn. Với vài trăm thiết bị, PostgreSQL thường là đủ.
- Gộp dữ liệu (downsampling) và thời hạn lưu: giữ bản gốc 30 ngày, giữ trung bình 5 phút trong 2 năm.
- Phân biệt **thời điểm đo** và **thời điểm nhận**. Dữ liệu đến muộn là chuyện bình thường.
- Lọc và cảnh báo: ngưỡng, thời gian kéo dài, mức độ, tránh báo động dồn dập.
- Dashboard với Grafana, luồng xử lý nhanh với **Node-RED** (nhánh hiện tại 5.0), hoặc nền tảng trọn gói như ThingsBoard.

**Phần thu nhận dữ liệu của ví dụ trên:**

```python
import json, sqlite3
import paho.mqtt.client as mqtt

db = sqlite3.connect("iot.db", check_same_thread=False)
db.execute("""CREATE TABLE IF NOT EXISTS telemetry(
    device TEXT, ts REAL, seq INTEGER, temp_c REAL,
    PRIMARY KEY (device, ts, seq))""")

def on_connect(client, userdata, flags, reason_code, properties):
    client.subscribe("nha-may/+/+/telemetry", qos=1)

def on_message(client, userdata, msg):
    device = msg.topic.split("/")[2]
    d = json.loads(msg.payload)
    # QoS 1 có thể gửi trùng: khóa chính + OR IGNORE giúp ghi lại nhiều lần vẫn đúng
    db.execute("INSERT OR IGNORE INTO telemetry VALUES (?,?,?,?)",
               (device, d["ts"], d["seq"], d["temp_c"]))
    db.commit()

client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, client_id="ingest-01")
client.on_connect, client.on_message = on_connect, on_message
client.connect("localhost", 1883)
client.loop_forever()
```

SQLite ở đây chỉ để thử nhanh. Lệnh `subscribe` nằm trong `on_connect` chứ không nằm ngoài, để khi mất kết nối rồi nối lại, chương trình tự đăng ký lại.

**Dự án:** viết chương trình giả lập 200 thiết bị, mỗi thiết bị gửi 10 giây một lần. Tắt dịch vụ thu nhận 5 phút rồi bật lại, sau đó kiểm tra có mất dữ liệu không và vì sao.

### Giai đoạn 4: Quản lý thiết bị và bảo mật

Đây là ranh giới giữa đồ chơi và sản phẩm.

**Kiến thức cần học:**

- **Danh tính riêng cho từng thiết bị**: chứng chỉ X.509 hoặc khóa riêng, không dùng chung một mật khẩu cho cả lô.
- MQTT qua TLS, phân quyền theo topic để thiết bị A không đọc được dữ liệu của thiết bị B.
- Cập nhật từ xa (**OTA**): firmware có ký số, hai phân vùng, tự quay lại bản cũ khi khởi động lỗi, phát hành dần theo nhóm.
- Khởi động an toàn (secure boot), mã hóa bộ nhớ flash.
- Device shadow, tức trạng thái mong muốn và trạng thái thật, để điều khiển thiết bị đang ngoại tuyến.
- Quy trình cấp phát, thu hồi, và xử lý thiết bị bị mất cắp.

**Quy định cần biết nếu sản phẩm bán sang châu Âu:** theo Cyber Resilience Act, từ **11/09/2026** nhà sản xuất phải báo cáo lỗ hổng đang bị khai thác và sự cố nghiêm trọng, kể cả với sản phẩm đã bán trước đó. Phần nghĩa vụ chính áp dụng từ **11/12/2027**. Nghĩa là sản phẩm thiết kế trong năm 2027 nên có sẵn cơ chế cập nhật, danh sách thành phần phần mềm (SBOM) và quy trình tiếp nhận lỗ hổng.

**Dự án:** thêm TLS và phân quyền topic vào hệ thống giai đoạn 3. Làm OTA cho ESP32, cố tình nạp bản lỗi và chứng minh thiết bị tự quay lại bản cũ.

### Giai đoạn 5: Edge và AI tại thiết bị

Không phải dữ liệu nào cũng nên gửi lên cloud. Xử lý tại chỗ khi cần phản hồi nhanh, đường truyền yếu, hoặc hình ảnh không được phép rời khỏi nơi lắp đặt.

**Kiến thức cần học:**

- Gateway bằng Raspberry Pi hoặc máy tính công nghiệp: chạy container, lưu đệm khi mất mạng rồi gửi bù (store and forward).
- Suy luận trên thiết bị: mô hình rất nhỏ trên vi điều khiển, mô hình thị giác trên bo có tăng tốc AI.
- Lượng tử hóa mô hình, đo độ trễ và nhiệt độ khi chạy lâu.
- Phát hiện bất thường từ rung động, dòng điện, âm thanh. Thống kê đơn giản thường đủ trước khi nghĩ đến mạng nơ-ron.

**Dự án:** camera đếm sản phẩm trên băng chuyền chạy hoàn toàn cục bộ, chỉ gửi con số lên server. Blog có bài [đọc luồng IP camera lên trình duyệt]({% post_url 2019-12-17-stream-ip-camera-to-web-browser %}) để bắt đầu phần lấy hình.

### Giai đoạn 6: Dự án hoàn chỉnh

Chọn một bài toán có người dùng thật và làm đủ chuỗi. Ba gợi ý:

| Dự án | Điểm nhấn kỹ thuật |
|---|---|
| Giám sát nhiệt độ kho lạnh, cảnh báo qua tin nhắn | Độ tin cậy, dữ liệu đến muộn, báo cáo kiểm toán |
| Đo điện năng từng máy trong xưởng | Modbus, gộp dữ liệu, tính chi phí theo ca |
| Tưới tiêu tự động chạy pin | LoRaWAN, chế độ ngủ, dự báo thời tiết |

**Tiêu chí hoàn thành:** chạy liên tục 30 ngày, có biểu đồ tỷ lệ thiết bị trực tuyến, có tài liệu lắp đặt mà người khác làm theo được.

## Kế hoạch 12 tuần đầu tiên

| Tuần | Việc chính | Sản phẩm |
|---|---|---|
| 1 | Chạy hai đoạn code trong bài này trên máy tính | Thiết bị giả lập ghi vào database |
| 2–3 | Điện cơ bản, GPIO, I2C với ESP32 | Trạm đo nhiệt ẩm |
| 4–5 | Đưa ESP32 lên MQTT, thêm Last Will | Dữ liệu thật thay dữ liệu giả |
| 6–7 | Database chuỗi thời gian, Grafana | Dashboard và cảnh báo |
| 8 | Thử mất điện, mất mạng, sai giờ | Danh sách lỗi và cách xử lý |
| 9–10 | TLS, tài khoản riêng, phân quyền topic | Hệ thống có bảo mật cơ bản |
| 11 | OTA | Cập nhật firmware từ xa |
| 12 | Cho chạy liên tục 7 ngày, viết tổng kết | Bài viết hoặc video demo |

Tuần 1 không cần mua gì. Nếu sau tuần 1 vẫn thấy hứng thú, lúc đó hãy đặt linh kiện.

## Rẽ sang nhánh nhúng

Nếu bạn thích phần thiết bị hơn phần dữ liệu, học tiếp theo thứ tự:

1. **C cho hệ nhúng**: con trỏ, thao tác bit, `volatile`, bố cục bộ nhớ, linker script.
2. **Kiến trúc ARM Cortex-M** với bo STM32: thanh ghi, ngắt, DMA, đồng hồ.
3. **RTOS**: FreeRTOS hoặc **Zephyr** (nhánh hiện tại 4.5): tác vụ, ưu tiên, semaphore, đảo ngược ưu tiên.
4. **Gỡ lỗi phần cứng**: SWD/JTAG, máy phân tích logic, máy hiện sóng.
5. **Embedded Linux**: Yocto hoặc Buildroot, device tree, viết driver.
6. **Chuẩn và chất lượng**: MISRA C, kiểm thử trên phần cứng thật trong CI.

Bộ [Embedded Engineering Roadmap](https://github.com/m3y54m/Embedded-Engineering-Roadmap) sắp xếp các chủ đề này kèm mức ưu tiên và tài liệu, nên dùng làm bản đồ chính cho nhánh này.

## Sai lầm thường gặp

- **Mua cả thùng linh kiện trước khi có bài toán.** Một ESP32 và một cảm biến đủ dùng ba tháng.
- **Gửi mọi thứ lên cloud mỗi giây.** Chi phí và pin sẽ dạy lại bài học này rất nhanh.
- **Không ghi số thứ tự và thời điểm đo.** Đến khi cần điều tra thì không còn gì để so.
- **Mật khẩu Wi-Fi và khóa API nằm trong code** đẩy lên GitHub.
- **Phụ thuộc hẳn vào một nền tảng cloud.** Google Cloud IoT Core đã ngừng từ năm 2023. Giữ MQTT chuẩn ở giữa để đổi được nhà cung cấp.

## Đọc tiếp trong series

- [Bài 4: Tự động hóa công nghiệp]({% post_url 2027-01-04-lo-trinh-lap-trinh-vien-2027-4-tu-dong-hoa-cong-nghiep %}): khi thiết bị là PLC và một phút dừng máy tính bằng tiền.
- [Bài 6: Data Engineer]({% post_url 2027-01-06-lo-trinh-lap-trinh-vien-2027-6-data-engineer %}): khi dữ liệu cảm biến lên tới hàng tỷ dòng.
- [Bài 9: Cybersecurity]({% post_url 2027-01-09-lo-trinh-lap-trinh-vien-2027-9-cybersecurity %}): đi sâu về bảo mật thiết bị.

## Nguồn tham khảo

Nguồn chính:

- [IoT for Beginners – Microsoft, GitHub](https://github.com/microsoft/IoT-For-Beginners): 24 bài theo dự án nông nghiệp, vận tải, sản xuất, bán lẻ. Giáo trình mở tốt nhất để bắt đầu, vẫn được cập nhật trong tháng 12/2026.
- [Embedded Engineering Roadmap – m3y54m, GitHub](https://github.com/m3y54m/Embedded-Engineering-Roadmap): bản đồ kỹ năng nhúng, cập nhật tháng 12/2026.
- [IoT Roadmap – Mahmood Fathy, GitHub](https://github.com/mahmoodfathy/IoT-Roadmap): cách chia hai nhánh "nhúng" và "ứng dụng" rất gọn. Repo dừng cập nhật từ tháng 3/2022, nên bài này chỉ mượn cách chia nhánh.
- [MQTT.org](https://mqtt.org/) và [Eclipse Mosquitto](https://mosquitto.org/)
- [ESP-IDF Programming Guide – Espressif](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/)
- [Zephyr Project Documentation](https://docs.zephyrproject.org/latest/)
- [Matter (connectedhomeip) – GitHub](https://github.com/project-chip/connectedhomeip)

Quy định và số liệu:

- [Cyber Resilience Act: Reporting obligations – European Commission](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting)
- [Safer and more secure digital products – European Commission, 11/09/2026](https://commission.europa.eu/news-and-media/news/safer-and-more-secure-digital-products-2026-09-11_en)
- [Báo cáo lương IT và thị trường tuyển dụng IT 2025–2026 – ITviec](https://itviec.com/bao-cao/luong-it-va-thi-truong-tuyen-dung-it-vietnam)
