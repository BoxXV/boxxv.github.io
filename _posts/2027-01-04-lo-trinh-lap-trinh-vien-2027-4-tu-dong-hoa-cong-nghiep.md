---
layout: post
categories: ["Sự nghiệp & Phỏng vấn"]
title: "Lộ trình cho lập trình viên 2027: Tự động hóa công nghiệp"
subtitle: "Đường đi từ C#, Python sang PLC, SCADA, MES và robot, dành cho người đã viết phần mềm nhưng chưa từng đứng cạnh dây chuyền"
date: 2027-01-04 08:00:00 +0700
toc_h3: true
career: true
tags:
- Lộ trình
- roadmap
- Tự động hóa
- PLC
- SCADA
- MES
- OPC UA
- Robot
- Nghề nghiệp
series: "Lộ trình cho lập trình viên 2027"
series_order: 4
---

> Bài 4 của series. Nhà máy đang cần một kiểu người khá hiếm: hiểu máy đủ để nói chuyện với kỹ sư tự động hóa, và hiểu phần mềm đủ để đưa dữ liệu máy lên hệ thống. Bài này là lộ trình khoảng 34 tuần (8–10 giờ mỗi tuần) để lập trình viên trở thành người đứng giữa hai thế giới đó. Đoạn code Python đã chạy thử; đoạn Structured Text là ví dụ minh họa, **chưa biên dịch thử**.

## Trước hết: an toàn

Lỗi phần mềm trong nhà máy có thể làm người bị thương. Ba nguyên tắc cần thuộc trước khi học bất cứ thứ gì khác:

1. **Dừng khẩn cấp không nằm trong code của bạn.** Chức năng an toàn phải do relay an toàn hoặc PLC an toàn đảm nhiệm, thiết kế theo các chuẩn như ISO 13849 và IEC 62061, bởi người có chuyên môn.
2. **Không ghi vào PLC đang chạy sản xuất** khi chưa có sự đồng ý của người phụ trách máy và chưa biết chính xác tag đó làm gì.
3. **Học trên mô phỏng và bo mẫu 24 VDC.** Đấu nối điện lưới và tủ điện công nghiệp là việc của người có chứng chỉ điện.

## Nhà máy nhìn bằng mắt lập trình viên

Mô hình ISA-95 chia hệ thống nhà máy thành các tầng. Mỗi tầng có nhịp thời gian riêng, và đó là khác biệt lớn nhất so với phần mềm văn phòng.

```mermaid
flowchart TB
    L4["Tầng 4: ERP<br>kế hoạch, đơn hàng<br>nhịp: ngày, tuần"]
    L3["Tầng 3: MES, WMS<br>lệnh sản xuất, truy xuất<br>nhịp: phút, giờ"]
    L2["Tầng 2: SCADA, HMI<br>giám sát, vận hành<br>nhịp: giây"]
    L1["Tầng 1: PLC, robot<br>điều khiển<br>nhịp: mili giây"]
    L0["Tầng 0: cảm biến, động cơ<br>quá trình vật lý"]
    L4 <--> L3 <--> L2 <--> L1 <--> L0
```

| Khái niệm phần mềm | Tương đương trong nhà máy | Khác ở đâu |
|---|---|---|
| Vòng lặp sự kiện | Chu kỳ quét (scan cycle) của PLC | Chạy lặp lại đều đặn, mỗi vòng thường vài mili giây |
| API | OPC UA, Modbus, giao thức riêng của hãng | Nhiều thiết bị cũ không có xác thực |
| Biến toàn cục | Tag, địa chỉ thanh ghi | Nhiều hệ thống cùng đọc và ghi |
| Deploy | Nạp chương trình, thường chỉ được làm khi dừng máy | Cửa sổ bảo trì có thể chỉ 2 giờ mỗi tháng |
| Downtime | Dừng chuyền | Tính bằng tiền trên từng phút |

Hai bài nên đọc trước: [SCADA và MES khác nhau ở đâu]({% post_url 2024-12-15-scada-vs-mes %}) và [WMS, WES, WCS]({% post_url 2025-10-20-warehouse-automation-wms-wes-wcs %}).

## Bạn đã có gì, còn thiếu gì

| Xuất phát điểm | Lợi thế | Cần bổ sung nhiều nhất |
|---|---|---|
| Lập trình viên .NET | Nhiều phần mềm nhà máy chạy trên Windows, C#, SQL Server | PLC, điện cơ bản, giao thức |
| Back-end | Xử lý dữ liệu, tích hợp ERP | Thời gian thực, thiết bị |
| Python, data | Phân tích, dự báo bảo trì | Hiểu nguồn gốc dữ liệu máy |
| Lập trình viên nhúng | Điện tử, thời gian thực | Chuẩn công nghiệp, quy trình nhà máy |
| Kỹ sư điện, cơ điện tử | PLC, tủ điện | Git, kiến trúc phần mềm, database |

## Lộ trình tổng quan

| Giai đoạn | Thời lượng | Kết quả phải có |
|---|---|---|
| 1. PLC và điện điều khiển cơ bản | 7 tuần | Điều khiển băng tải mô phỏng có liên động |
| 2. Truyền thông công nghiệp | 6 tuần | Phần mềm đọc dữ liệu từ ba loại nguồn khác nhau |
| 3. SCADA, HMI, dữ liệu lịch sử | 6 tuần | Màn hình giám sát kèm cảnh báo và biểu đồ |
| 4. MES, OEE, truy xuất nguồn gốc | 6 tuần | Phần mềm tính OEE theo ca |
| 5. Robot, AMR, thị giác máy | 5 tuần | Mô phỏng một cell gắp và đặt |
| 6. An ninh OT và dự án cuối | 4 tuần | Hệ thống hoàn chỉnh có phân vùng mạng |

## Lộ trình chi tiết

### Giai đoạn 1: PLC và điện điều khiển cơ bản

**Kiến thức cần học:**

- Mạch 24 VDC, cảm biến PNP và NPN, nút nhấn thường đóng và thường mở, relay, contactor, biến tần, servo.
- Chu kỳ quét: đọc đầu vào, chạy chương trình, ghi đầu ra. Hiểu điều này sẽ hết thắc mắc vì sao "biến vừa gán đã bị đổi".
- Bộ nhớ, kiểu dữ liệu, timer, counter, phát hiện cạnh xung.
- Ngôn ngữ theo chuẩn **IEC 61131-3**: Ladder (LD), Function Block (FBD), Structured Text (ST), và Sequential Function Chart (SFC) cho trình tự. Bản mới nhất là ấn bản thứ tư, phát hành tháng 5/2025, bổ sung chuỗi UTF-8 và **bỏ hẳn Instruction List**. Tài liệu nào còn dạy IL như ngôn ngữ chính thì đã cũ.
- Máy trạng thái (state machine) cho trình tự máy: chờ, chạy, dừng, lỗi, phục hồi.

Lập trình viên nên bắt đầu bằng **ST** vì giống Pascal, sau đó học đọc **Ladder** thật thạo. Kỹ thuật viên bảo trì dùng Ladder để dò lỗi lúc 2 giờ sáng, nên viết ST khó hiểu là đẩy việc cho người khác.

**Ví dụ: chạy băng tải có liên động** (minh họa, chưa biên dịch thử):

```text
PROGRAM BangTai
VAR
  NutChay     : BOOL;   (* nút nhấn thường mở *)
  NutDung     : BOOL;   (* nút nhấn thường đóng: TRUE = chưa nhấn *)
  AnToanOK    : BOOL;   (* tín hiệu từ relay an toàn *)
  QuaTai      : BOOL;   (* TRUE = relay nhiệt báo quá tải *)
  ChoPhepChay : BOOL;
  TreKhoiDong : TON;
  DongCo      : BOOL;
END_VAR

  (* Tự giữ: nhấn Chạy một lần, máy chạy đến khi có điều kiện dừng *)
  ChoPhepChay := (NutChay OR ChoPhepChay) AND NutDung AND AnToanOK AND NOT QuaTai;

  (* Báo trước 3 giây rồi động cơ mới chạy *)
  TreKhoiDong(IN := ChoPhepChay, PT := T#3s);
  DongCo := TreKhoiDong.Q;
END_PROGRAM
```

Vì sao nút Dừng là loại thường đóng? Vì nếu đứt dây, tín hiệu mất và máy **tự dừng**. Tư duy "hỏng thì về trạng thái an toàn" này là thứ đáng học nhất ở giai đoạn 1.

**Công cụ học không tốn tiền phần cứng:** CODESYS (môi trường phát triển và mô phỏng), TwinCAT 3 (chạy trong Visual Studio, có bản quyền dùng thử gia hạn được, hợp với người .NET), OpenPLC (mã nguồn mở).

### Giai đoạn 2: Truyền thông công nghiệp

Đây là nơi lập trình viên tạo giá trị nhanh nhất.

| Giao thức | Gặp ở đâu | Cần nắm |
|---|---|---|
| **Modbus RTU / TCP** | Đồng hồ điện, biến tần, thiết bị rẻ | Bảng thanh ghi, thứ tự byte, giới hạn số thanh ghi mỗi lần đọc |
| **OPC UA** | PLC và SCADA đời mới | Không gian địa chỉ, subscription, chứng chỉ, chế độ bảo mật |
| **MQTT / Sparkplug** | Đưa dữ liệu lên IT, cloud | Cấu trúc topic, trạng thái sống của thiết bị |
| S7, MELSEC (MC Protocol), EtherNet/IP | PLC Siemens, Mitsubishi, Rockwell | Dùng thư viện có sẵn, đọc theo khối |
| PROFINET, EtherCAT | Giữa PLC và thiết bị trường | Hiểu để không phá mạng, ít khi tự lập trình |

Với .NET có thư viện chính thức của OPC Foundation, S7netplus và NModbus. Blog có bài [điều khiển PLC bằng C#]({% post_url 2026-09-30-controlling-plc-with-c-tcpip-and-opc-ua-methods %}).

**Ví dụ: giả lập máy bằng server OPC UA, rồi nhận dữ liệu bằng subscription.** Không cần PLC thật, chỉ cần `pip install asyncua` (đã chạy thử với bản 3.0):

```python
# plc_server.py: giả lập máy đếm sản phẩm
import asyncio, random
from asyncua import Server

async def main():
    server = Server()
    await server.init()
    server.set_endpoint("opc.tcp://0.0.0.0:4840/demo")
    ns = await server.register_namespace("http://boxxv.github.io/line1")
    line = await server.nodes.objects.add_object(ns, "Line1")
    counter = await line.add_variable(ns, "GoodCount", 0)
    async with server:
        n = 0
        while True:
            await asyncio.sleep(0.5)
            if random.random() > 0.1:      # 10% chu kỳ không ra sản phẩm
                n += 1
                await counter.write_value(n)

asyncio.run(main())
```

```python
# collector.py: nhận dữ liệu mỗi khi giá trị thay đổi
import asyncio
from asyncua import Client

class Handler:
    def datachange_notification(self, node, value, data):
        ts = data.monitored_item.Value.SourceTimestamp
        print(f"{ts:%H:%M:%S.%f}  GoodCount = {value}")

async def main():
    async with Client("opc.tcp://localhost:4840/demo") as client:
        ns = await client.get_namespace_index("http://boxxv.github.io/line1")
        node = await client.nodes.objects.get_child_from_string(f"{ns}:Line1/{ns}:GoodCount")
        sub = await client.create_subscription(200, Handler())   # 200 ms
        await sub.subscribe_data_change(node)
        await asyncio.sleep(30)

asyncio.run(main())
```

Ví dụ này để trống phần bảo mật cho dễ hiểu. Trong nhà máy thật, phải bật ký và mã hóa, dùng chứng chỉ và tài khoản riêng.

**Bốn thói quen khi viết phần mềm đọc máy:**

- Đọc theo khối, không đọc từng tag một.
- Ghi cả **chất lượng** (quality) và thời điểm nguồn, không chỉ giá trị.
- Phân biệt "giá trị bằng 0" và "không đọc được".
- Lưu đệm tại chỗ khi mất kết nối với database.

**Dự án:** một dịch vụ nền đọc từ ba nguồn (Modbus giả lập, OPC UA, MQTT), đưa về cùng một định dạng, tự nối lại khi rút mạng.

### Giai đoạn 3: SCADA, HMI và dữ liệu lịch sử

**Kiến thức cần học:**

- Quy ước đặt tên tag theo khu vực, máy, thiết bị, tín hiệu. Làm sai từ đầu thì sửa rất đắt.
- Thiết kế HMI: nền trung tính, màu chỉ dùng cho bất thường (tinh thần của ISA-101).
- Quản lý cảnh báo: mỗi cảnh báo phải có hành động đi kèm (tinh thần của ISA-18.2). Trăm cảnh báo mỗi giờ nghĩa là không ai đọc.
- Dữ liệu lịch sử (historian): nén theo ngưỡng thay đổi, truy vấn theo ca và theo lô.
- Công cụ: Ignition, WinCC, hoặc Node-RED kết hợp Grafana cho dự án nhỏ. Nếu tự viết, WPF và web đều dùng được; [MotionBoard]({% post_url 2025-02-16-motionboard %}) là một lựa chọn BI cho xưởng.

**Dự án:** màn hình giám sát ba máy, có trạng thái, lý do dừng, biểu đồ sản lượng theo giờ và danh sách cảnh báo có xác nhận.

### Giai đoạn 4: MES, OEE và truy xuất nguồn gốc

**Kiến thức cần học:**

- Các chức năng MES theo ISA-95: lệnh sản xuất, công đoạn, vật tư, nhân sự, chất lượng, bảo trì.
- **Truy xuất nguồn gốc** hai chiều: từ thành phẩm ngược về lô nguyên liệu, và từ lô nguyên liệu xuôi ra thành phẩm.
- Mã vạch, QR, RFID, in tem, trạm kiểm tra.
- Tích hợp ERP: lệnh sản xuất đi xuống, sản lượng và tiêu hao đi lên. Phải quyết định rõ hệ thống nào là nguồn đúng.
- **OEE**, chỉ số được hỏi nhiều nhất trong nhà máy.

**Ví dụ tính OEE** cho một ca 480 phút, nghỉ theo kế hoạch 30 phút, chu kỳ chuẩn 3 giây mỗi sản phẩm:

| Thành phần | Cách tính | Kết quả |
|---|---|---|
| Thời gian theo kế hoạch | 480 − 30 | 450 phút |
| Thời gian chạy | 450 − 45 phút dừng máy | 405 phút |
| **Availability** | 405 / 450 | 90,0% |
| Sản lượng lý thuyết khi chạy | 405 phút × 20 sản phẩm/phút | 8.100 |
| **Performance** | 7.290 làm ra / 8.100 | 90,0% |
| **Quality** | 7.144 đạt / 7.290 | 98,0% |
| **OEE** | 0,90 × 0,90 × 0,98 | **79,4%** |

Công thức dễ, phần khó là thống nhất định nghĩa: dừng dưới 1 phút có tính không, đổi khuôn thuộc nhóm nào, sản phẩm làm lại tính là đạt hay hỏng. Hãy viết các định nghĩa này ra giấy và xin quản đốc ký trước khi viết code.

**Dự án:** phần mềm ghi nhận lý do dừng máy trên máy tính bảng, tính OEE theo ca, xuất báo cáo sáng hôm sau.

### Giai đoạn 5: Robot, AMR và thị giác máy

**Kiến thức cần học:**

- Robot công nghiệp: hệ tọa độ, điểm, đường đi, điểm kỳ dị, giao tiếp robot và PLC.
- **ROS 2** cho robot di động và nghiên cứu. Bản hỗ trợ dài hạn mới nhất là **Lyrical Luth** (05/2026, hỗ trợ đến 05/2031). Humble hết hỗ trợ vào **05/2027**, nên không bắt đầu dự án mới trên bản này.
- **AMR và AGV**: xem [so sánh robot AMR và AGV]({% post_url 2025-02-25-so-sanh-robot-amr-va-agv-trong-nha-may-thong-minh %}). Chuẩn **VDA 5050** (bản hiện tại 3.0.1) cho phép một hệ thống điều phối quản lý robot của nhiều hãng. Người có nền web sẽ thấy quen, vì chuẩn này dùng MQTT và JSON.
- Thị giác máy: ánh sáng và ống kính quyết định phần lớn chất lượng, thuật toán đến sau. OpenCV trước, học sâu sau.

**Dự án:** mô phỏng một robot trong Gazebo nhận lệnh từ hệ thống kho giả lập, trả về trạng thái pin, vị trí và lỗi.

### Giai đoạn 6: An ninh OT và dự án cuối

**Kiến thức cần học:**

- Ưu tiên của OT khác IT: **an toàn và liên tục** trước, bảo mật thông tin sau. Khởi động lại để vá lỗi không phải lúc nào cũng được phép.
- **ISA/IEC 62443**: chia hệ thống thành vùng (zone) và đường nối (conduit), bốn mức bảo mật từ SL 1 đến SL 4 theo năng lực kẻ tấn công.
- Vùng đệm (DMZ) giữa mạng nhà máy và mạng văn phòng. Không có máy nào ở tầng PLC ra thẳng internet.
- Truy cập từ xa có kiểm soát, tài khoản riêng cho từng nhà thầu, ghi nhật ký.
- Sao lưu chương trình PLC, quản lý phiên bản, biết bản nào đang chạy trên máy nào.
- NIST SP 800-82 là tài liệu miễn phí tốt để đọc song song.

**Dự án cuối:** một chuyền ảo gồm PLC mô phỏng, OPC UA, dịch vụ thu thập, database, màn hình giám sát, OEE, và sơ đồ phân vùng mạng. Quay video 5 phút trình bày cho người không làm kỹ thuật.

## Kế hoạch 12 tuần đầu tiên

| Tuần | Việc chính | Sản phẩm |
|---|---|---|
| 1 | Xin đi xem một nhà máy, kho tự động, hoặc xem video quy trình | Sơ đồ các tầng của nhà máy đó |
| 2–4 | CODESYS hoặc TwinCAT mô phỏng: ST, timer, máy trạng thái | Băng tải có liên động |
| 5 | Đọc và sửa chương trình Ladder có sẵn | Ghi chú giải thích từng mạch |
| 6–7 | OPC UA với hai đoạn code trong bài | Dữ liệu vào SQL Server hoặc PostgreSQL |
| 8 | Modbus với thiết bị giả lập | Dịch vụ đọc hai giao thức |
| 9–10 | Màn hình giám sát và cảnh báo | Dashboard |
| 11 | Tính OEE từ dữ liệu đã thu | Báo cáo theo ca |
| 12 | Rút mạng, tắt server, sửa lỗi | Hệ thống tự phục hồi |

## Sai lầm thường gặp

- **Coi PLC là một cái API chậm.** PLC điều khiển vật thật. Ghi sai một thanh ghi có thể làm trục máy chạy.
- **Đưa logic điều khiển lên server.** Mạng chậm 2 giây thì ai dừng máy? Điều khiển phải nằm ở tầng 1.
- **Hỏi vòng (poll) quá nhanh** làm PLC đời cũ quá tải.
- **Làm phần mềm mà không ngồi với công nhân một ca.** Người đeo găng tay không bấm được nút 20 pixel.
- **Quên hai tuần chạy thử tại xưởng.** Trong nhà máy, lắp đặt và chỉnh sửa tại chỗ thường lâu hơn viết code.

## Đọc tiếp trong series

- [Bài 3: IoT]({% post_url 2027-01-03-lo-trinh-lap-trinh-vien-2027-3-iot %}): thiết bị ngoài nhà máy, MQTT chi tiết hơn.
- [Bài 6: Data Engineer]({% post_url 2027-01-06-lo-trinh-lap-trinh-vien-2027-6-data-engineer %}): xử lý dữ liệu máy ở quy mô nhiều nhà máy.
- [Bài 9: Cybersecurity]({% post_url 2027-01-09-lo-trinh-lap-trinh-vien-2027-9-cybersecurity %}): nền tảng bảo mật trước khi đi sâu vào OT.

## Nguồn tham khảo

roadmap.sh hiện chưa có lộ trình riêng cho tự động hóa công nghiệp, nên bài này dựa trên tiêu chuẩn và tài liệu của các tổ chức trong ngành:

- [IEC 61131-3:2025 – IEC Webstore](https://webstore.iec.ch/en/publication/68533) và [tóm tắt thay đổi – Wikipedia](https://en.wikipedia.org/wiki/IEC_61131-3)
- [Quick Start Guide: An Overview of ISA/IEC 62443 Standards – ISA](https://www.isa.org/documents/d/isa-public/isagca-quick-start-guide)
- [IEC 62443 Background – IEC](https://syc-se.iec.ch/deliveries/cybersecurity-guidelines/security-standards-and-best-practices/iec-62443/): giải thích zone, conduit và bốn mức bảo mật.
- [Awesome OPC UA – ISW Đại học Stuttgart, GitHub](https://github.com/iswunistuttgart/awesome-opcua): thư viện, công cụ thử và server mô phỏng.
- [Awesome Industrial Protocols – Orange Cyberdefense, GitHub](https://github.com/Orange-Cyberdefense/awesome-industrial-protocols): tra cứu hàng chục giao thức công nghiệp.
- [OPC UA .NET Standard – OPC Foundation, GitHub](https://github.com/OPCFoundation/UA-.NETStandard)
- [VDA 5050 – GitHub](https://github.com/VDA5050/VDA5050)
- [ROS 2 Distributions – ROS 2 Documentation](https://docs.ros.org/en/rolling/Releases.html)
- [Eclipse Sparkplug – GitHub](https://github.com/eclipse-sparkplug/sparkplug)
- [OpenPLC – GitHub](https://github.com/thiagoralves/OpenPLC_v3)
