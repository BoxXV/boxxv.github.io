---
layout: post
categories: ["Sự nghiệp & Phỏng vấn"]
title: "Lộ trình cho lập trình viên 2027: Testing"
subtitle: "Tự test tốt code của mình, giám sát được test do AI viết, và con đường sang nghề kiểm thử tự động (SDET)"
date: 2027-01-10 08:00:00 +0700
toc_h3: true
career: true
tags:
- Lộ trình
- roadmap
- Testing
- Automation
- TDD
- QA
- Security
- AI
- Nghề nghiệp
series: "Lộ trình cho lập trình viên 2027"
series_order: 10
---

> Bài 10 của series, dành cho lập trình viên đã đi làm và muốn biết chắc code của mình chạy đúng, kể cả phần do AI viết. Lộ trình chính khoảng 30 tuần với 8–10 giờ mỗi tuần, nhánh SDET thêm khoảng 12 tuần; các con số này là ước lượng. Ví dụ dùng C#, TypeScript và Java. Code TypeScript và Java (JUnit 5.10) đã chạy thử. Code C# mới chạy phần logic và câu lệnh `Assert`, chưa chạy qua trình chạy test của xUnit. Phiên bản công cụ kiểm tra ngày 23/12/2026.

## Vì sao lập trình viên cần học kiểm thử trong 2027

AI viết code nhanh hơn người đọc kịp. Khi đó câu hỏi "code này viết xong chưa?" ít quan trọng hơn câu hỏi **"làm sao biết nó đúng?"**. Người trả lời được câu thứ hai là người quyết định code nào được phát hành.

Một thí nghiệm nhỏ làm cho bài này cho thấy vấn đề. Cùng một hàm tính phí giao hàng dài năm dòng, viết hai bộ test:

| | Bộ test A | Bộ test B |
|---|---|---|
| Cách viết | Gọi đủ các nhánh, kiểm tra lỏng: "có kết quả", "lớn hơn 0" | Kiểm tra giá trị chính xác, có giá trị biên |
| Tất cả test đều xanh | Có | Có |
| Độ phủ dòng và nhánh | **100%** | **100%** |
| Bắt được lỗi cài sẵn (mutation score) | **43%** | **100%** |

Nhìn báo cáo độ phủ, hai bộ giống hệt nhau. Thực tế bộ A để lọt hơn một nửa số lỗi. Đây cũng là kiểu test mà người vội và AI hay viết nhất. Cách đo và cách sửa nằm ở phần [giám sát AI](#hướng-dẫn-và-giám-sát-ai-viết-test).

### Ba đích của bài

| Đích | Dành cho | Đọc phần nào |
|---|---|---|
| **1. Tự test tốt** | Mọi lập trình viên | Kiến thức nền, các loại test bắt buộc, giai đoạn 1 đến 7 |
| **2. Hướng dẫn và giám sát AI viết test** | Người dùng Claude Code, Copilot, Cursor hằng ngày | Đọc thêm phần giám sát AI, sau khi xong giai đoạn 1 |
| **3. Nhánh SDET** | Người muốn chuyển sang nghề kiểm thử tự động | Cả bài, trọng tâm giai đoạn 3 đến 7 và phần SDET |

Đích 2 phụ thuộc đích 1. Không tự viết được một test tốt thì không nhận ra được một test tồi.

## Bạn đã có gì, còn thiếu gì

| Xuất phát điểm | Đã có | Thiếu nhiều nhất |
|---|---|---|
| Back-end | Hiểu API, database | Test tích hợp với database thật, test phân quyền |
| Front-end | Hiểu giao diện, trình duyệt | Test theo hành vi thay vì theo cấu trúc, xử lý test chập chờn |
| Full-stack | Nhìn được cả luồng | Biết đặt test ở tầng nào cho rẻ |
| Mobile, desktop | Kinh nghiệm test tay nhiều thiết bị | Tách logic khỏi giao diện để test được |
| Tester thủ công | Tư duy trường hợp biên, nghiệp vụ | Lập trình, Git, CI |

Thay đổi tư duy lớn nhất: test không phải để chứng minh code đúng, mà để **tìm cách làm nó sai**, và để báo ngay khi ai đó làm hỏng nó sáu tháng sau.

## Kiến thức nền

Blog đã có bài [Testing Best Practices]({% post_url 2023-01-10-testing-best-practices %}) liệt kê quy trình, cấp độ và loại kiểm thử từ góc nhìn của tester. Phần này chỉ lấy những gì lập trình viên dùng hằng ngày.

### Tám nguyên tắc viết test tốt

1. **Test hành vi, không test cách cài đặt.** Đổi tên hàm nội bộ mà test đỏ thì test đó đang cản việc cải tiến code.
2. **Ba phần rõ ràng**: chuẩn bị, thực hiện, kiểm tra (Arrange, Act, Assert).
3. **Một lý do để đỏ.** Nhìn tên test là biết cái gì hỏng.
4. **Độc lập.** Chạy một mình, chạy ngược thứ tự, chạy song song đều ra cùng kết quả.
5. **Lặp lại được.** Không phụ thuộc giờ hệ thống, mạng, số ngẫu nhiên không cố định.
6. **Nhanh.** Unit test chạy trong vài giây, để ai cũng muốn chạy.
7. **Không có logic trong test.** Có `if` và vòng lặp phức tạp thì ai kiểm tra bài kiểm tra?
8. **Từng thấy nó đỏ.** Test chưa bao giờ đỏ thì chưa biết nó có bắt được gì không.

### Chọn ca kiểm thử có phương pháp

Không cần nghĩ ra ca kiểm thử bằng cảm hứng. Các kỹ thuật dưới đây cho danh sách gần như tự động:

| Kỹ thuật | Cách làm | Ví dụ với quy tắc "đơn từ 500.000đ miễn phí giao hàng" |
|---|---|---|
| Phân vùng tương đương | Chia đầu vào thành nhóm được xử lý giống nhau, lấy một đại diện | Âm, dưới ngưỡng, trên ngưỡng |
| Giá trị biên | Thử ngay dưới, đúng, ngay trên ngưỡng | 499.999, 500.000, 500.001 |
| Bảng quyết định | Liệt kê tổ hợp điều kiện | Ngưỡng × nội thành hay ngoại thành × khách VIP |
| Chuyển trạng thái | Vẽ trạng thái, thử cả bước không hợp lệ | Đơn đã hủy thì có giao được không? |
| Đoán lỗi | Danh sách lỗi hay gặp | Rỗng, `null`, trùng, quá dài, tiếng Việt có dấu, múi giờ |
| Kiểm thử thuộc tính | Nêu quy luật luôn đúng, máy tự sinh dữ liệu | "Mua thêm không bao giờ làm phí tăng" |

Giá trị biên cho nhiều lỗi nhất trên mỗi phút bỏ ra. Nếu chỉ học một kỹ thuật, hãy học kỹ thuật này.

## Các loại test phải có

### Bắt buộc với mọi dự án

| Loại | Trả lời câu hỏi | Chạy khi nào |
|---|---|---|
| **Kiểm tra tĩnh** (kiểu dữ liệu, linter) | Có lỗi thấy được mà không cần chạy? | Mỗi lần lưu file |
| **Unit test** | Quy tắc nghiệp vụ tính đúng không? | Mỗi lần lưu, mỗi commit |
| **Test tích hợp** (integration) | Code nói chuyện đúng với database, hàng đợi, file? | Mỗi pull request |
| **Test API** | Đúng mã trạng thái, dữ liệu, lỗi, quyền? | Mỗi pull request |
| **Test hồi quy** (regression) | Lỗi cũ có quay lại không? | Mỗi pull request |
| **Test bảo mật cơ bản** | Sai quyền có vào được không? Thư viện có lỗ hổng? | Mỗi pull request |
| **End-to-end cho luồng sống còn** | Khách có đăng nhập, đặt hàng, trả tiền được không? | Trước và ngay sau khi phát hành (smoke test) |

Test hồi quy không phải một công cụ riêng mà là một quy tắc: **mỗi lỗi lọt ra ngoài phải để lại một test**, viết trước khi sửa, đỏ trước khi sửa, xanh sau khi sửa.

### Thêm tùy hệ thống

| Loại | Cần khi |
|---|---|
| Hiệu năng, tải | Có giờ cao điểm, có cam kết tốc độ |
| Hợp đồng (contract) | Nhiều dịch vụ do nhiều đội viết |
| Khả năng tiếp cận (accessibility) | Có giao diện cho công chúng |
| So sánh hình ảnh (visual) | Có thư viện giao diện dùng chung |
| Tương thích | Nhiều trình duyệt, thiết bị, phiên bản hệ điều hành |
| Di chuyển dữ liệu (migration) | Đổi cấu trúc database đang có dữ liệu thật |
| Khôi phục và chịu lỗi | Ngừng hoạt động gây thiệt hại lớn |
| Đánh giá đầu ra AI (eval) | Sản phẩm có LLM, xem [bài 5]({% post_url 2027-01-05-lo-trinh-lap-trinh-vien-2027-5-ai-engineer %}) |
| Nghiệm thu với người dùng (UAT) | Làm cho khách hàng hoặc bộ phận nghiệp vụ |

### Bao nhiêu test ở mỗi tầng

Có nhiều hình vẽ nổi tiếng: tháp kiểm thử (nhiều unit, ít end-to-end), cúp (nhiều test tích hợp), tổ ong. Chúng không mâu thuẫn, chỉ hợp với loại hệ thống khác nhau:

- **Nhiều quy tắc tính toán** (lương, thuế, giá): nghiêng về unit test.
- **Phần lớn là đọc ghi dữ liệu** (CRUD, API): nghiêng về test tích hợp, vì lỗi nằm ở chỗ nối.
- **Thư viện dùng chung**: unit test và test thuộc tính.

Quy tắc chung cho mọi hình: **đặt test ở tầng rẻ nhất mà vẫn bắt được lỗi đó.** Lỗi tính sai phần trăm không cần mở trình duyệt để phát hiện.

## Lộ trình tổng quan

```mermaid
flowchart TB
    subgraph X["Nền tảng"]
        direction LR
        A["GĐ1<br>Unit test"] --> B["GĐ2<br>TDD, test double"] --> C["GĐ3<br>Tích hợp, API"]
    end
    subgraph Y["Mở rộng"]
        direction LR
        D["GĐ4<br>Giao diện,<br>framework"] --> E["GĐ5<br>Bảo mật"] --> F["GĐ6<br>Hiệu năng"] --> G["GĐ7<br>CI, số đo"]
    end
    X --> Y
```

| Giai đoạn | Thời lượng | Kết quả phải có |
|---|---|---|
| 1. Unit test | 5 tuần | Module nghiệp vụ có test giá trị biên |
| 2. TDD và test double | 4 tuần | Một tính năng làm trọn theo TDD |
| 3. Test tích hợp và API | 6 tuần | Bộ test API chạy với database thật |
| 4. Giao diện và framework tự động | 5 tuần | 5 luồng end-to-end ổn định |
| 5. Kiểm thử bảo mật | 4 tuần | Ma trận quyền và bốn loại quét trong CI |
| 6. Hiệu năng và phi chức năng | 3 tuần | Kịch bản tải có ngưỡng đạt, trượt |
| 7. CI, số đo, code cũ | 3 tuần | Pipeline phân tầng, có mutation score |

Việc giám sát AI viết test không phải giai đoạn riêng. Bắt đầu áp dụng ngay sau giai đoạn 1 và dùng xuyên suốt.

## Lộ trình chi tiết

### Giai đoạn 1: Unit test

**Kiến thức cần học:** cấu trúc test, đặt tên, test có tham số, kiểm tra ngoại lệ, tách logic khỏi thời gian, file và mạng để test được.

**Framework theo ngôn ngữ:**

| Ngôn ngữ | Framework chính | Lựa chọn khác |
|---|---|---|
| C# | **xUnit** v3 | NUnit 5, MSTest, TUnit |
| TypeScript, JavaScript | **Vitest** 5 | Jest 30, `node:test` |
| Java, Kotlin | **JUnit** 6 | TestNG, Kotest |
| Python | **pytest** | unittest |
| Go, Rust | Có sẵn trong ngôn ngữ | |

Riêng .NET hiện có hai nền tảng chạy test: VSTest (cũ, tương thích rộng) và `Microsoft.Testing.Platform` (mới). Microsoft khuyên chọn một cho cả repo và không trộn hai loại.

**Cùng một test, ba ngôn ngữ.** Quy tắc: đơn từ 500.000đ miễn phí giao hàng; dưới mức đó nội thành 30.000đ, ngoại thành 50.000đ; tổng tiền âm là lỗi.

TypeScript với Vitest:

```typescript
import { describe, expect, it } from "vitest";
import { phiGiaoHang } from "../src/phi-giao-hang";

describe("Phí giao hàng", () => {
  it.each([
    [0, 30_000],
    [499_999, 30_000],   // ngay dưới ngưỡng
    [500_000, 0],        // đúng ngưỡng
    [500_001, 0],        // ngay trên ngưỡng
  ])("nội thành, đơn %i thì phí %i", (tongTien, phi) => {
    expect(phiGiaoHang(tongTien, "noi-thanh")).toBe(phi);
  });

  it("ngoại thành dưới ngưỡng tính 50.000", () => {
    expect(phiGiaoHang(100_000, "ngoai-thanh")).toBe(50_000);
  });

  it("từ chối tổng tiền âm", () => {
    expect(() => phiGiaoHang(-1, "noi-thanh")).toThrow("không được âm");
  });
});
```

C# với xUnit:

```csharp
using Xunit;

public class PhiGiaoHangTests
{
    [Theory]
    [InlineData(0, 30_000)]
    [InlineData(499_999, 30_000)]   // ngay dưới ngưỡng
    [InlineData(500_000, 0)]        // đúng ngưỡng
    [InlineData(500_001, 0)]        // ngay trên ngưỡng
    public void NoiThanh_QuanhNguongMienPhi(int tongTien, int phiMongDoi)
    {
        Assert.Equal(phiMongDoi, PhiGiaoHang.Tinh(tongTien, "noi-thanh"));
    }

    [Fact]
    public void TongTienAm_BaoLoi()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => PhiGiaoHang.Tinh(-1, "noi-thanh"));
    }
}
```

Java với JUnit:

```java
class PhiGiaoHangTest {
    @ParameterizedTest(name = "đơn {0} thì phí {1}")
    @CsvSource({"0, 30000", "499999, 30000", "500000, 0", "500001, 0"})
    void noiThanh_quanhNguongMienPhi(int tongTien, int phi) {
        assertEquals(phi, PhiGiaoHang.tinh(tongTien, "noi-thanh"));
    }

    @Test
    @DisplayName("Từ chối tổng tiền âm")
    void tongTienAm_baoLoi() {
        assertThrows(IllegalArgumentException.class, () -> PhiGiaoHang.tinh(-1, "noi-thanh"));
    }
}
```

Ba framework, một cấu trúc. Học kỹ một cái thì chuyển sang cái khác trong một buổi.

**Bước nâng cao: test thuộc tính.** Thay vì liệt kê ví dụ, nêu quy luật và để thư viện tự sinh hàng trăm bộ dữ liệu. Có FsCheck cho .NET, jqwik cho Java, fast-check cho TypeScript:

```typescript
import * as fc from "fast-check";
import { expect, it } from "vitest";
import { phiGiaoHang } from "../src/phi-giao-hang";

it("phí từ 0 đến 50.000, và mua thêm không làm phí tăng", async () => {
  const tien = fc.integer({ min: 0, max: 100_000_000 });
  const vung = fc.constantFrom("noi-thanh" as const, "ngoai-thanh" as const);

  await fc.assert(                                 // xem lưu ý bên dưới
    fc.property(tien, tien, vung, (a, them, v) => {
      const phi = phiGiaoHang(a, v);
      expect(phi).toBeGreaterThanOrEqual(0);
      expect(phi).toBeLessThanOrEqual(50_000);
      expect(phiGiaoHang(a + them, v)).toBeLessThanOrEqual(phi);
    }),
  );
});
```

Khi cố tình đảo dấu so sánh trong hàm, test này báo đúng ca lỗi nhỏ nhất: đơn 0đ, mua thêm **500.000đ**. Máy tự tìm ra ngưỡng mà không ai nói cho nó biết.

**Lưu ý thật khi viết bài:** từ fast-check 5, `fc.assert` chạy bất đồng bộ. Bản nháp đầu tiên thiếu `await`, và Vitest vẫn đếm test đó là **đạt** dù code sai, chỉ có dòng "Unhandled Errors" bên trên. Bài học: luôn làm hỏng code một lần để xem test có đỏ không, và để CI dừng khi có lỗi không được xử lý (Vitest mặc định đã trả mã thoát lỗi, đừng tắt).

**Dự án:** chọn module nhiều quy tắc nhất ở chỗ làm (giá, lương, tồn kho). Viết test cho mọi ngưỡng. Ghi lại số lỗi tìm được.

**Qua giai đoạn khi:** đồng nghiệp đọc tên các test là hiểu quy tắc nghiệp vụ mà không cần mở code.

### Giai đoạn 2: TDD và test double

**TDD (Test-Driven Development)** là viết test trước, theo vòng ngắn: **đỏ** (viết test, thấy nó hỏng), **xanh** (viết ít code nhất để qua), **cải tiến** (dọn code, test vẫn xanh). Khái niệm, ba điều luật và ví dụ C# đã có trong bài [mô hình TDD và cách áp dụng]({% post_url 2023-02-01-tim-hieu-mo-hinh-tdd-test-driven-development-va-cach-ap-dung %}).

Một vòng ngắn với mã giảm giá "10%, tối đa 50.000đ":

| Bước | Việc làm | Trạng thái |
|---|---|---|
| 1 | Test: giảm 10% của 200.000 là 20.000 | Đỏ, hàm chưa tồn tại |
| 2 | `return tongTien * phanTram / 100` | Xanh |
| 3 | Test: đơn 900.000 chỉ giảm 50.000 | Đỏ, hàm trả về 90.000 |
| 4 | Thêm `Math.min(..., toiDa)` | Xanh |
| 5 | Đổi tên biến, làm tròn, tách hàm | Vẫn xanh |

**TDD có đáng không?** Nghiên cứu bốn đội ở Microsoft và IBM ghi nhận mật độ lỗi trước phát hành giảm **40–90%** so với dự án tương tự, đổi lại thời gian phát triển ban đầu tăng khoảng **15–35%** theo cảm nhận của đội. Đây là nghiên cứu tình huống từ năm 2008 với số đội ít, nên coi là tham khảo.

| Nên dùng TDD | Không cần cố |
|---|---|
| Quy tắc nghiệp vụ rõ, nhiều nhánh | Thử nghiệm giao diện, còn đang tìm ý tưởng |
| Sửa lỗi: viết test tái hiện trước | Code dùng một lần rồi bỏ |
| Hàm xử lý dữ liệu, bộ phân tích | Phần chỉ nối các thư viện với nhau |
| Giao cho AI viết phần cài đặt | Khi chưa hiểu yêu cầu (hỏi lại trước) |

Dòng cuối cột trái là lý do TDD đáng học lại trong 2027: **test viết trước là bản đặc tả tốt nhất để giao việc cho AI.**

**Test double**, tức vật đóng thế cho thành phần thật:

| Loại | Là gì | Dùng khi |
|---|---|---|
| Stub | Trả về giá trị định sẵn | Cần đầu vào từ nơi khác |
| Fake | Bản đơn giản nhưng hoạt động thật, ví dụ kho dữ liệu trong bộ nhớ | Hành vi quan trọng hơn lời gọi |
| Mock | Kiểm tra có được gọi đúng không | Chính lời gọi là kết quả, ví dụ gửi email |
| Spy | Ghi lại lời gọi của đối tượng thật | Hiếm khi cần |

**Ví dụ Java: dùng fake để thử tình huống khó tái hiện.** Mạng đứt sau khi cổng thanh toán đã thu tiền, dịch vụ thử lại. Khách có bị trừ tiền hai lần không?

```java
interface CongThanhToan { void thu(String maGiaoDich, int soTien); }

class MatKetNoi extends RuntimeException {}

/** Fake: hoạt động thật trong bộ nhớ, mô phỏng được sự cố mất mạng sau khi đã thu tiền. */
class CongThanhToanGia implements CongThanhToan {
    final Map<String, Integer> daThu = new HashMap<>();
    int soLanMatMang = 0;

    public void thu(String maGiaoDich, int soTien) {
        daThu.putIfAbsent(maGiaoDich, soTien);          // cổng thật cũng chống trùng theo mã
        if (soLanMatMang-- > 0) throw new MatKetNoi();  // đã thu tiền nhưng không kịp trả lời
    }
}

class DichVuThanhToan {
    private final CongThanhToan cong;
    DichVuThanhToan(CongThanhToan cong) { this.cong = cong; }

    void thanhToan(String maDon, int soTien) {
        String maGiaoDich = "don-" + maDon;             // cố định theo đơn, không sinh mới mỗi lần thử
        for (int lan = 1; ; lan++) {
            try { cong.thu(maGiaoDich, soTien); return; }
            catch (MatKetNoi e) { if (lan == 3) throw e; }
        }
    }
}

class ThanhToanTest {
    @Test
    void matMangSauKhiThu_thuLai_khongThuHaiLan() {
        var cong = new CongThanhToanGia();
        cong.soLanMatMang = 1;

        new DichVuThanhToan(cong).thanhToan("A12", 450_000);

        assertEquals(Map.of("don-A12", 450_000), cong.daThu);
    }
}
```

Nếu dùng mock và chỉ kiểm tra "hàm `thu` được gọi hai lần", test sẽ xanh cả khi khách bị trừ tiền hai lần. **Mock quá nhiều là kiểm tra chính những gì mình vừa viết ra.** Nguyên tắc: chỉ thay thế những thứ nằm ngoài hệ thống của mình, chậm, hoặc tốn tiền.

**Dự án:** làm trọn một tính năng nhỏ theo TDD, commit riêng từng bước đỏ và xanh. Viết một fake cho dịch vụ bên ngoài hay lỗi nhất.

**Qua giai đoạn khi:** nói được vì sao mỗi test double trong dự án là stub, fake hay mock, và bỏ được ít nhất một mock không cần thiết.

### Giai đoạn 3: Test tích hợp và API

**Kiến thức cần học:**

- **Dùng database thật**, đúng loại và đúng phiên bản như production, chạy trong container bằng **Testcontainers**. Database giả trong bộ nhớ khác về kiểu dữ liệu, ràng buộc, khóa và múi giờ, nên hay cho kết quả xanh giả.
- Tạo cấu trúc bảng bằng chính migration của dự án, để migration cũng được kiểm tra.
- **Mỗi test tự tạo dữ liệu của mình** với mã riêng, không dựa vào dữ liệu có sẵn hoặc dữ liệu của test khác.
- Không chép dữ liệu khách hàng thật vào môi trường test. Cần dữ liệu giống thật thì sinh giả hoặc ẩn danh.
- Dịch vụ bên thứ ba: chặn ở tầng HTTP bằng server giả (WireMock, MSW), và chủ động thử lỗi 500, chậm, trả dữ liệu sai cấu trúc.

Khung C# với Testcontainers (theo tài liệu chính thức, **chưa chạy thử** vì môi trường viết bài không có Docker):

```csharp
public sealed class KhoDonHangTests : IAsyncLifetime
{
    // Ghim đúng phiên bản đang chạy ở production
    private readonly PostgreSqlContainer _pg = new PostgreSqlBuilder("postgres:17").Build();

    public async ValueTask InitializeAsync()
    {
        await _pg.StartAsync();
        await Migration.ChayAsync(_pg.GetConnectionString());   // migration thật của dự án
    }

    public ValueTask DisposeAsync() => _pg.DisposeAsync();

    [Fact]
    public async Task HaiNguoiMuaMonCuoiCung_ChiMotNguoiThanhCong()
    {
        var kho = new KhoDonHang(_pg.GetConnectionString());
        await kho.NhapHangAsync("SP1", soLuong: 1);

        var ketQua = await Task.WhenAll(kho.DatHangAsync("SP1"), kho.DatHangAsync("SP1"));

        Assert.Equal(1, ketQua.Count(thanhCong => thanhCong));
    }
}
```

Test "hai người mua món cuối cùng" là loại lỗi unit test không bao giờ thấy, vì nó nằm ở khóa và giao dịch của database.

**Kiểm thử API: danh sách cần có cho mỗi endpoint**

| Nhóm | Câu hỏi |
|---|---|
| Thành công | Đúng mã trạng thái, đúng cấu trúc, dữ liệu đã được lưu? |
| Đầu vào sai | Thiếu trường, sai kiểu, âm, quá dài có trả về 400 với lỗi dễ hiểu? |
| Xác thực, phân quyền | Không đăng nhập, sai vai trò, tài nguyên của người khác? |
| Không tìm thấy | 404 mà không tiết lộ thông tin? |
| Gửi trùng | Thử lại có tạo hai bản ghi? |
| Đồng thời | Hai người cùng sửa một bản ghi? |
| Phân trang, sắp xếp | Trang cuối, trang vượt quá, trang rỗng? |
| Tương thích | Client cũ có hỏng khi thêm trường mới? |

**Ví dụ TypeScript: test API thật qua HTTP**

```typescript
import type { AddressInfo } from "node:net";
import { afterAll, beforeAll, describe, expect, it } from "vitest";
import { taoApp } from "../src/app";

const app = taoApp();
let url = "";
beforeAll(async () => {
  await new Promise<void>((ok) => app.listen(0, ok));       // cổng ngẫu nhiên
  url = `http://localhost:${(app.address() as AddressInfo).port}`;
});
afterAll(() => { app.close(); });

const goi = (duongDan: string, token?: string, init: RequestInit = {}) =>
  fetch(url + duongDan, {
    ...init,
    headers: { ...init.headers, ...(token && { authorization: `Bearer ${token}` }) },
  });

describe("POST /don-hang", () => {
  const tao = (tong: unknown, khoa: string) =>
    goi("/don-hang", "tk-an", {
      method: "POST",
      headers: { "idempotency-key": khoa },
      body: JSON.stringify({ tong }),
    });

  it("gửi trùng cùng một khóa chỉ tạo một đơn", async () => {
    const lan1 = await tao(150_000, "k1");
    const lan2 = await tao(150_000, "k1");
    expect(lan1.status).toBe(201);
    expect(await lan2.json()).toEqual(await lan1.json());
  });

  it.each([-1, 1.5, "100", null])("từ chối tổng tiền %s", async (tong) => {
    expect((await tao(tong, `sai-${tong}`)).status).toBe(400);
  });
});
```

**Công cụ kiểm thử API:**

| Nhu cầu | Công cụ |
|---|---|
| Khám phá và lưu request trong Git | **Bruno** (file văn bản trong repo, có dòng lệnh cho CI), Postman |
| Test trong code | Supertest hoặc `fetch`, REST Assured (Java), `WebApplicationFactory` (ASP.NET Core) |
| Tự sinh ca từ file OpenAPI | Schemathesis |
| Hợp đồng giữa các đội | Pact |
| SOAP, hệ thống cũ | SoapUI |

So sánh chi tiết hơn: [các công cụ kiểm thử API]({% post_url 2024-03-26-so-sanh-cong-cu-kiem-thu-api %}).

**Test hợp đồng (contract testing)** giải quyết việc đội A đổi API làm hỏng đội B. Bên dùng viết ra điều mình cần, bên cung cấp chạy bản đó trong CI của mình. Hai bên không phải dựng cả hệ thống để biết có còn khớp nhau.

**Dự án:** chọn 5 endpoint quan trọng nhất ở chỗ làm, viết đủ tám nhóm ở bảng trên, chạy với database trong container.

**Qua giai đoạn khi:** người mới vào đội chạy được toàn bộ test tích hợp bằng một lệnh, không cần xin tài khoản database.

### Giai đoạn 4: Giao diện và framework kiểm thử tự động

**Kiến thức cần học:**

- Test component (từng phần giao diện) trước, end-to-end sau.
- Tìm phần tử **như người dùng tìm**: theo vai trò, nhãn, chữ hiển thị. Không theo CSS class hoặc XPath dài.
- Chờ theo điều kiện, **không dùng `sleep`**.
- Đăng nhập qua API rồi dùng lại phiên, không gõ mật khẩu trong mọi test.
- Lưu ảnh, video, bản ghi (trace) khi test hỏng.

```typescript
import { expect, test } from "@playwright/test";

test("khách áp mã giảm giá và thấy tổng tiền mới", async ({ page }) => {
  await page.goto("/gio-hang");
  await page.getByLabel("Mã giảm giá").fill("GIAM10");
  await page.getByRole("button", { name: "Áp dụng" }).click();

  // Tự chờ đến khi đúng, không dùng sleep
  await expect(page.getByRole("status")).toHaveText("Đã áp dụng mã GIAM10");
  await expect(page.getByTestId("tong")).toContainText("180.000đ");
});
```

Một lợi ích phụ: nếu `getByRole` và `getByLabel` không tìm thấy phần tử thì trình đọc màn hình cũng không tìm thấy. Test tốt kéo theo giao diện dễ tiếp cận hơn.

**Chọn công cụ:**

| Nền tảng | Nên thử trước | Ghi chú |
|---|---|---|
| Web, dự án mới | **Playwright** | Hỗ trợ TypeScript, C#, Java, Python |
| Web, hệ thống đã có | Selenium, Cypress | Không cần chuyển nếu đang chạy ổn |
| Mobile | Appium, Maestro, Espresso, XCUITest | |
| Desktop Windows (WPF, WinForms) | FlaUI, Appium | Coded UI Test đã bị Microsoft ngừng, Visual Studio 2019 là bản cuối. Xem [so sánh công cụ cũ]({% post_url 2024-07-01-comparing-automated-testing-tools-codedui-qtp-selenium %}) |
| Nghiệp vụ viết bằng câu | Reqnroll (.NET), Cucumber, Robot Framework | Chỉ đáng khi người nghiệp vụ thật sự đọc |

**Test automation framework là gì?** Thư viện như Playwright cho khả năng điều khiển trình duyệt. *Framework kiểm thử* là cách tổ chức mọi thứ xung quanh để hàng trăm test vẫn sửa được:

| Lớp | Chứa gì | Khi giao diện đổi thì sửa |
|---|---|---|
| Kịch bản | Hành vi nghiệp vụ, không có selector | Không sửa |
| Đối tượng trang (Page Object) hoặc hàm thao tác | Cách bấm, cách điền | **Chỉ sửa ở đây** |
| Dữ liệu và fixture | Tạo người dùng, đơn hàng qua API | Hiếm khi |
| Cấu hình | Địa chỉ, tài khoản, trình duyệt theo môi trường | Hiếm khi |
| Báo cáo | Ảnh, video, trace, lịch sử | Không |

Các kiểu tổ chức hay được nhắc trong phỏng vấn:

| Kiểu | Ý chính | Nhận xét |
|---|---|---|
| Tuyến tính (record and playback) | Ghi thao tác rồi phát lại | Nhanh để thử, khó bảo trì |
| Theo module | Chia hàm dùng lại | Nền của mọi kiểu khác |
| Theo dữ liệu (data-driven) | Một kịch bản, nhiều bộ dữ liệu | Rất đáng dùng |
| Theo từ khóa (keyword-driven) | Người không code viết bằng từ khóa | Tốn công xây |
| BDD | Kịch bản dạng Given, When, Then | Giá trị nằm ở cuộc trao đổi, không ở file |
| Lai (hybrid) | Kết hợp các kiểu trên | Thực tế phổ biến nhất |

Đừng tự xây framework từ số không. Bắt đầu với những gì Playwright có sẵn, chỉ thêm lớp khi thấy lặp lại lần thứ ba. Các khái niệm nền về kiểm thử tự động có trong bài [tìm hiểu về Kiểm Thử Tự Động]({% post_url 2023-01-17-tim-hieu-ve-automation-testing %}).

**Test chập chờn (flaky)** là test lúc xanh lúc đỏ dù code không đổi. Google từng công bố khoảng 1,5% lượt chạy test của họ có kết quả chập chờn, và gần 16% số test có mức chập chờn nào đó. Tác hại lớn nhất là cả đội quen bấm "chạy lại" và bỏ qua lỗi thật.

| Nguyên nhân | Cách sửa |
|---|---|
| Chờ bằng `sleep` | Chờ theo điều kiện |
| Test dùng chung dữ liệu | Mỗi test tạo dữ liệu riêng |
| Phụ thuộc giờ, ngày, múi giờ | Truyền đồng hồ giả vào code |
| Phụ thuộc thứ tự chạy | Chạy ngẫu nhiên thứ tự để lộ lỗi |
| Gọi dịch vụ ngoài | Server giả |
| Lỗi chạy song song thật trong code | **Sửa code**, đây là lỗi thật |

Quy trình: phát hiện, tách sang nhóm riêng trong ngày, giao người chịu trách nhiệm, sửa hoặc xóa trong một tuần.

**Dự án:** 5 luồng sống còn của một ứng dụng thật, chạy 50 lần liên tục không có lần nào chập chờn.

**Qua giai đoạn khi:** đổi bố cục một trang mà chỉ phải sửa một file trong bộ test.

### Giai đoạn 5: Kiểm thử bảo mật

Lập trình viên không cần thành chuyên gia tấn công để bắt được phần lớn lỗi bảo mật thường gặp. Nhiều lỗi viết được thành test bình thường.

**Giới hạn:** chỉ kiểm thử hệ thống của mình hoặc nơi có văn bản cho phép. Không quét website của người khác, không chạy công cụ tấn công trên production khi chưa thống nhất. Chi tiết pháp lý ở [bài 9: Cybersecurity]({% post_url 2027-01-09-lo-trinh-lap-trinh-vien-2027-9-cybersecurity %}).

**Phần 1: test bảo mật viết như test thường**

Kiểm soát truy cập hỏng đứng đầu OWASP Top 10:2025, và công cụ quét rất khó thấy, vì API trả về dữ liệu hợp lệ cho sai người. Cách phòng tốt nhất là **ma trận quyền**: mỗi hàng là một loại người dùng kèm kết quả mong đợi.

```typescript
describe("Ma trận quyền: GET /don-hang/d1 (đơn của An)", () => {
  it.each([
    ["chủ đơn", "tk-an", 200],
    ["khách khác", "tk-binh", 404],
    ["quản trị", "tk-admin", 200],
    ["chưa đăng nhập", undefined, 401],
    ["token giả", "abc", 401],
  ])("%s nhận mã đúng", async (_ai, token, ma) => {
    expect((await goi("/don-hang/d1", token)).status).toBe(ma);
  });
});
```

Khi thử bỏ câu lệnh kiểm tra chủ đơn khỏi server, đúng một hàng chuyển đỏ: "khách khác". Đó là lỗi có thể làm lộ toàn bộ đơn hàng của công ty.

Các test bảo mật khác nên có trong bộ test thường ngày:

| Nhóm | Kiểm tra |
|---|---|
| Xác thực | Token hết hạn, bị sửa, đã đăng xuất đều bị từ chối. Sai mật khẩu nhiều lần thì bị giới hạn |
| Đầu vào | Ký tự đặc biệt của SQL và HTML được lưu và hiển thị như chữ thường |
| Gán thừa trường | Gửi thêm `"vaiTro": "quan-tri"` khi cập nhật hồ sơ không có tác dụng |
| Tải file | Sai loại, quá lớn, tên file chứa `../` bị từ chối |
| URL do người dùng nhập | Không gọi được vào địa chỉ nội bộ (SSRF) |
| Thông báo lỗi | Không lộ câu lệnh SQL, đường dẫn, phiên bản |
| Log | Có ghi sự kiện đăng nhập sai, không ghi mật khẩu và token |

**Phần 2: công cụ quét trong pipeline**

| Loại | Tìm gì | Công cụ mở | Chạy khi |
|---|---|---|---|
| **SAST** (quét mã nguồn) | Mẫu code nguy hiểm | Semgrep, CodeQL, bộ phân tích có sẵn của .NET | Pull request |
| **SCA** (quét thư viện) | Thư viện có lỗ hổng đã biết | OWASP Dependency-Check, `npm audit`, `dotnet list package --vulnerable` | Pull request và hằng đêm |
| **Quét secret** | Khóa, mật khẩu lọt vào Git | Gitleaks | Trước khi commit |
| **DAST** (quét khi đang chạy) | Cấu hình sai, thiếu header, lỗi phản hồi | OWASP ZAP | Hằng đêm, trên môi trường thử |
| **Fuzzing** | Đầu vào lạ làm treo hoặc sập | Schemathesis cho API, OSS-Fuzz cho thư viện | Hằng đêm |

Để công cụ không bị cả đội tắt sau hai tuần: ngày đầu chỉ chặn lỗi **mới**, ghi lỗi cũ thành danh sách nợ, và chỉ chặn merge với mức nghiêm trọng cao.

**Phần 3: dùng chuẩn làm danh sách kiểm tra**

- **OWASP ASVS 5.0** là danh sách yêu cầu bảo mật kiểm chứng được, 17 chương, ba mức. Mức 1 để bắt đầu, mức 2 là đích của phần lớn ứng dụng, mức 3 cho hệ thống như ngân hàng. Chọn 20–30 yêu cầu phù hợp và biến thành test.
- **OWASP WSTG** hướng dẫn cách kiểm từng loại lỗi, gồm phân quyền, đăng nhập, phiên, chèn mã, logic nghiệp vụ và API.
- **OWASP Juice Shop** là ứng dụng cố ý có lỗi để luyện tập trên máy mình.

**Dự án:** viết ma trận quyền cho 10 endpoint nhạy cảm nhất, thêm bốn loại quét vào CI. Lần quét đầu thường có phát hiện, nên dành sẵn thời gian để phân loại.

**Qua giai đoạn khi:** thêm một endpoint mới mà quên khai báo quyền thì CI báo đỏ.

### Giai đoạn 6: Hiệu năng và phi chức năng

**Kiểm thử hiệu năng:**

| Loại | Mục đích |
|---|---|
| Smoke | Kịch bản chạy đúng với 1–2 người dùng ảo |
| Load | Mức tải bình thường và cao điểm |
| Stress | Tăng dần đến khi hỏng, xem hỏng ở đâu và có tự hồi phục |
| Spike | Tăng vọt đột ngột, ví dụ mở bán lúc 0 giờ |
| Soak | Chạy nhiều giờ để lộ rò rỉ bộ nhớ, cạn kết nối |

- Công cụ: **k6**, JMeter, Gatling, NBomber (.NET), Locust.
- Đặt **ngưỡng đạt hoặc trượt** trước khi chạy, ví dụ 95% yêu cầu dưới 300 ms và lỗi dưới 1%. Không có ngưỡng thì chỉ thu được biểu đồ đẹp.
- Nhìn phân vị p95, p99, không nhìn trung bình.
- Dữ liệu trong database phải nhiều gần như thật. Truy vấn nhanh với 100 dòng không nói lên gì.
- Báo trước cho người vận hành, và không bắn tải vào dịch vụ của bên thứ ba.

**Khả năng tiếp cận:** axe-core tích hợp được vào Playwright và bắt được nhiều lỗi kỹ thuật như thiếu nhãn, tương phản thấp. Phần còn lại phải thử tay: chỉ dùng bàn phím, bật trình đọc màn hình.

**So sánh hình ảnh:** hữu ích cho thư viện giao diện. Chạy trong container cố định, vì phông chữ khác nhau giữa các máy cũng làm test đỏ.

**Di chuyển dữ liệu:** thử trên bản sao đã ẩn danh, đo thời gian khóa bảng, và **thử cả đường quay lui**.

**Dự án:** viết kịch bản tải cho luồng đặt hàng, tìm điểm nghẽn đầu tiên, sửa, đo lại.

**Qua giai đoạn khi:** trả lời được bằng số "hệ thống chịu được bao nhiêu người dùng, và hỏng ở đâu trước".

### Giai đoạn 7: CI, số đo và code cũ

**Chia tầng để không ai phải chờ lâu:**

| Khi nào | Chạy gì | Mục tiêu thời gian |
|---|---|---|
| Trước khi commit | Định dạng, linter, quét secret | Dưới 10 giây |
| Pull request | Unit, tích hợp, API, SAST, SCA | Dưới 10 phút |
| Sau khi merge | End-to-end luồng chính trên môi trường thử | Dưới 20 phút |
| Hằng đêm | End-to-end đầy đủ, DAST, fuzzing, hiệu năng, mutation | Vài giờ |
| Sau khi phát hành | Smoke test trên production, theo dõi lỗi | Vài phút |

Phần pipeline được viết kỹ ở [bài 7: DevOps]({% post_url 2027-01-07-lo-trinh-lap-trinh-vien-2027-7-devops %}).

**Đo cái gì:**

| Số đo | Dùng để | Đừng dùng để |
|---|---|---|
| Độ phủ (coverage) | Tìm chỗ **chưa** test | Chứng minh chất lượng, đặt chỉ tiêu 100% |
| Độ phủ trên phần code thay đổi | Cổng cho pull request, ví dụ 80% | |
| **Mutation score** | Biết test có thật sự bắt lỗi | Chạy cho toàn bộ code mỗi lần commit |
| Số lỗi lọt ra production | Biết chiến lược có hiệu quả | Trách phạt cá nhân |
| Thời gian chạy, tỷ lệ chập chờn | Giữ niềm tin vào bộ test | |

**Mutation testing** cố tình sửa hỏng code từng chút (đổi `>=` thành `>`, đổi `true` thành `false`) rồi chạy test. Test vẫn xanh nghĩa là lỗi đó lọt lưới. Công cụ: Stryker cho TypeScript và .NET, PIT cho Java. Chạy trên file vừa thay đổi thì đủ nhanh để dùng hằng ngày.

**Thêm test cho code cũ chưa có test nào:**

1. **Không dừng lại viết test cho tất cả.** Chỉ làm ở nơi sắp sửa.
2. Viết **test đặc tả hiện trạng** (characterization test): ghi lại đúng những gì code đang làm, kể cả chỗ có vẻ sai. Công cụ như Verify hoặc ApprovalTests lưu cả kết quả lớn thành file để so sánh.
3. Tìm chỗ tách được phụ thuộc: truyền đồng hồ, kho dữ liệu, client HTTP từ ngoài vào.
4. Sửa, rồi viết test đúng nghĩa cho phần mới.
5. Hỏi người nghiệp vụ về những chỗ "có vẻ sai". Có khi khách hàng đang dựa vào nó.

**Dự án:** lấy module đáng sợ nhất trong dự án, thêm 20 test đặc tả hiện trạng, sau đó cải tiến một hàm dài mà không làm đỏ test nào.

**Qua giai đoạn khi:** pull request có phản hồi dưới 10 phút, và cả đội tin rằng đỏ nghĩa là có lỗi thật.

## Hướng dẫn và giám sát AI viết test

AI viết test rất nhanh, và đây là một trong những việc nên giao cho nó. Rủi ro nằm ở chỗ **AI viết cả code lẫn test từ cùng một hiểu lầm**, nên cả hai đều sai và đều xanh.

### Bằng chứng cho thấy cần giám sát

Bộ test A ở đầu bài trông như thế này. Chạy qua, phủ 100%, và gần như vô dụng:

```typescript
it("tính phí giao hàng", () => {
  expect(phiGiaoHang(100_000, "noi-thanh")).toBeDefined();
  expect(phiGiaoHang(100_000, "ngoai-thanh")).toBeGreaterThan(0);
  expect(phiGiaoHang(900_000, "noi-thanh")).toBeLessThan(1_000_000);
  expect(() => phiGiaoHang(-1, "noi-thanh")).toThrow();
});
```

Stryker tạo 14 lỗi nhỏ trong hàm, bộ test này chỉ bắt được 6. Nó không nhận ra khi nội thành và ngoại thành bị đổi giá cho nhau, hay khi bỏ hẳn quy tắc miễn phí. Bộ B với sáu ca, có giá trị biên, bắt đủ 14.

Nghiên cứu cho kết quả cùng hướng:

- Một nghiên cứu trên **216.300 test** do bốn mô hình đời trước (GPT-3.5, GPT-4, Mistral, Mixtral) sinh ra cho thấy test dễ đọc nhưng tỷ lệ không biên dịch được có khi lên tới 86%, và lặp lại các lỗi thiết kế như số không giải thích.
- Nghiên cứu GEM (2026) ghi nhận **khoảng cách kéo dài giữa độ phủ và mutation score** ở test do LLM sinh ra, và thử đưa kết quả mutation cho AI viết lại: điểm tăng rõ ở Python, rất ít ở Java, không đổi ở C++.
- Một nghiên cứu lặp lại năm 2026 (bản thảo) cho thấy độ phủ và mutation score có ích khi code được coi là đúng, nhưng **không đáng tin khi code đang có sẵn lỗi**.

Ý cuối quan trọng nhất. Nếu nhờ AI "viết test cho hàm này" trong khi hàm đang sai, AI sẽ viết test khẳng định cái sai đó là đúng. Số đo đẹp không cứu được. **Kết quả mong đợi phải đến từ yêu cầu, không phải từ code.**

### Ai quyết định cái gì

| Việc | Người | AI |
|---|---|---|
| Quy tắc nghiệp vụ, kết quả mong đợi | **Quyết định** | Đặt câu hỏi về chỗ mơ hồ |
| Danh sách ca kiểm thử | Duyệt, bổ sung | Đề xuất, tìm ca bị sót |
| Chọn loại test cho từng rủi ro | **Quyết định** | Gợi ý |
| Viết code test, dữ liệu mẫu | Đọc hết | **Làm** |
| Chạy, đọc log, sửa lỗi kỹ thuật | Kiểm tra kết luận | **Làm** |
| Sửa kỳ vọng của test đang đỏ | **Chỉ người được quyết** | Không được tự làm |
| Chấp nhận rủi ro không test | **Quyết định** | Không |

### Quy trình năm bước

```mermaid
flowchart TD
    A["Bước 1: người viết<br>yêu cầu và ví dụ"] --> B["Bước 2: AI đề xuất<br>danh sách ca"]
    B --> C["Bước 3: người duyệt<br>danh sách ca"]
    C --> D["Bước 4: AI viết test,<br>chứng minh đã đỏ"]
    D --> E["Bước 5: kiểm tra bằng<br>mutation và review"]
    E -->|"còn lỗi lọt"| B
```

1. **Viết yêu cầu kèm ví dụ có số cụ thể.** "Đơn đúng 500.000 thì miễn phí" tốt hơn "đơn lớn thì miễn phí".
2. **Yêu cầu danh sách ca trước, chưa viết code.** Đọc 15 dòng danh sách nhanh hơn đọc 300 dòng test.
3. **Duyệt danh sách.** Thêm ca mà chỉ người trong nghề mới biết.
4. **Yêu cầu AI chứng minh test đã từng đỏ**: chạy trước khi có code, hoặc làm hỏng code rồi chạy lại.
5. **Đo bằng mutation testing trên file vừa đổi**, đưa danh sách lỗi lọt lưới cho AI bổ sung.

### Mẫu yêu cầu

```text
Nhiệm vụ: đề xuất ca kiểm thử cho tính năng tính phí giao hàng. CHƯA viết code.

Quy tắc nghiệp vụ (nguồn đúng duy nhất, không suy ra từ code hiện có):
- Đơn từ 500.000đ: miễn phí.
- Dưới 500.000đ: nội thành 30.000đ, ngoại thành 50.000đ.
- Tổng tiền âm: báo lỗi.

Yêu cầu:
1. Bảng gồm: ca, đầu vào, kết quả mong đợi, kỹ thuật dùng (biên, phân vùng,
   bảng quyết định), loại test (unit, tích hợp, API, end-to-end, bảo mật).
2. Đặt mỗi ca ở tầng rẻ nhất vẫn bắt được lỗi.
3. Liệt kê riêng những chỗ quy tắc còn mơ hồ để tôi trả lời. Không tự đoán.
4. Nếu code hiện có khác với quy tắc, báo cho tôi. Không viết test theo code.
```

Sau khi duyệt danh sách:

```text
Viết test cho các ca đã duyệt, theo mẫu trong thư mục test/ hiện có.
- Kiểm tra giá trị chính xác, không dùng "khác null" hoặc "lớn hơn 0" thay cho giá trị.
- Chỉ thay thế thành phần bên ngoài hệ thống. Không mock module của chính dự án.
- Chạy test. Sau đó tạm làm hỏng code ở ba chỗ, cho tôi xem test nào đỏ, rồi khôi phục.
- Không sửa code sản phẩm để test xanh. Thấy lỗi thì dừng và báo.
```

### Luật cố định trong repo

Đặt vào `CLAUDE.md`, `AGENTS.md` hoặc file hướng dẫn tương đương để không phải nhắc lại:

```markdown
## Kiểm thử
- Sửa lỗi: viết test tái hiện, chạy cho thấy đỏ, rồi mới sửa.
- Không xóa, bỏ qua (skip) hoặc nới lỏng test đang có. Cần đổi kỳ vọng thì hỏi trước.
- Endpoint mới phải có ma trận quyền.
- Không dùng sleep. Không gọi mạng thật trong unit test.
- Báo cáo đúng số test đã chạy, đạt, hỏng, bỏ qua. Không nói "đã test" khi chưa chạy.
```

### AI mạnh và yếu ở loại test nào

| Loại test | AI làm tốt | Hay sai | Người cần kiểm tra |
|---|---|---|---|
| Unit | Sinh nhiều ca, test có tham số | Kiểm tra lỏng, chép lại công thức của code | Giá trị mong đợi, giá trị biên |
| Tích hợp | Dựng container, dữ liệu mẫu | Mock luôn database, thiếu ca đồng thời | Có dùng database thật không |
| API | Đọc OpenAPI, sinh ca đầu vào sai | Quên phân quyền | Ma trận quyền |
| End-to-end | Viết khung nhanh, chuyển từ mô tả | Selector mong manh, thêm `sleep` | Luồng có đúng thực tế không |
| Bảo mật | Liệt kê ca theo OWASP | Bỏ qua lỗi logic nghiệp vụ, báo động giả | Quyền theo từng vai trò |
| Hiệu năng | Viết kịch bản k6 | Tự bịa ngưỡng | Ngưỡng lấy từ yêu cầu thật |
| Code cũ | Đọc code khó, viết test hiện trạng | Coi lỗi hiện có là đúng | Hỏi người nghiệp vụ |

### Danh sách review test do AI viết

- **Tên test:** đọc lên có ra một quy tắc nghiệp vụ không?
- **Giá trị:** con số mong đợi lấy từ yêu cầu hay từ kết quả chạy thử?
- **Từng đỏ:** có bằng chứng test từng đỏ không?
- **Mock:** có mock đúng thứ đang cần kiểm tra không?
- **Bất đồng bộ:** có thiếu `await` không?
- **Thay đổi:** pull request có sửa hoặc xóa test cũ không? Vì sao?
- **Thừa:** có 20 test kiểm tra cùng một nhánh không?

**Cổng tự động trong CI** bổ sung cho mắt người: chặn khi có test bị thêm `skip`, khi tổng số test giảm mà không có giải thích, khi mutation score của file thay đổi dưới ngưỡng, và đánh dấu để người xem kỹ khi một pull request sửa cả code lẫn kỳ vọng của test cũ.

## Nhánh SDET: nghề kiểm thử tự động

**SDET (Software Development Engineer in Test)** là lập trình viên mà sản phẩm là hệ thống kiểm thử: framework, môi trường, dữ liệu, pipeline và công cụ để cả đội phát hành tự tin.

| | Lập trình viên giỏi test | SDET |
|---|---|---|
| Phạm vi | Tính năng của mình | Chất lượng của cả sản phẩm |
| Sản phẩm | Code kèm test | Framework, công cụ, chiến lược |
| Câu hỏi hằng ngày | Tính năng này đúng chưa? | Rủi ro nào chưa ai nhìn? Vì sao pipeline mất 40 phút? |
| Làm việc với | Đội phát triển | Phát triển, vận hành, nghiệp vụ, khách hàng |

**Thị trường:** báo cáo ITviec 2025–2026 ghi lương trung vị nhóm QA/QC là 31,2 triệu đồng mỗi tháng và Tester là 28,8 triệu đồng, thấp hơn Back-end (37,8). Báo cáo không tách riêng SDET, nên không có số để so trực tiếp. Lợi thế của lập trình viên khi sang nhánh này là khả năng lập trình, phần mà nhiều tester phải học thêm.

**Học thêm khoảng 12 tuần, sau khi xong giai đoạn 1 đến 7:**

| Tuần | Nội dung | Sản phẩm |
|---|---|---|
| 1–2 | Kiểm thử thăm dò, phân tích rủi ro, viết báo cáo lỗi tốt | 10 báo cáo lỗi trên một ứng dụng mở |
| 3–5 | Thiết kế framework: fixture, dữ liệu, chạy song song, báo cáo | Framework Playwright có README |
| 6–7 | Môi trường thử tạo theo từng pull request, dữ liệu sinh tự động | Môi trường dựng trong 10 phút |
| 8–9 | Test hợp đồng, hiệu năng, mobile hoặc desktop | Một mảng chuyên sâu |
| 10 | Bảng theo dõi chất lượng: chập chờn, thời gian, lỗi lọt | Dashboard |
| 11 | Kiểm thử sản phẩm có AI: eval, ca tấn công, trôi chất lượng | Bộ eval 50 ca |
| 12 | Viết chiến lược kiểm thử, trình bày | Tài liệu và bài nói 15 phút |

**AI có thay thế tester không?** Phần thao tác lặp lại và viết kịch bản đơn giản đang được tự động hóa nhanh. Phần còn giá trị là hỏi đúng câu, đánh giá rủi ro, thiết kế hệ thống kiểm chứng và chịu trách nhiệm kết luận "phát hành được". Vì vậy nhánh này nên đi theo hướng kỹ sư, không theo hướng ghi và phát lại thao tác.

**Portfolio:** một repo framework chạy được bằng một lệnh, có CI công khai, có báo cáo mẫu, và một trang giải thích vì sao chọn test ở tầng nào. Thêm một đóng góp test cho dự án mã nguồn mở là rất thuyết phục.

## Mẫu chiến lược kiểm thử một trang

Mỗi dự án nên có một trang, cả đội cùng viết trong một giờ:

```markdown
# Chiến lược kiểm thử: [Tên dự án]

Rủi ro lớn nhất (tối đa 5, xếp theo thiệt hại):
1. Tính sai tiền · 2. Lộ đơn của khách khác · 3. Không đặt được hàng giờ cao điểm

| Rủi ro | Loại test bắt lỗi này | Chạy khi | Người phụ trách |
|---|---|---|---|
| Tính sai tiền | Unit, giá trị biên | Mỗi commit | Đội Giá |
| Lộ đơn | API, ma trận quyền | Pull request | Đội Đơn hàng |
| Quá tải | Tải, ngưỡng p95 < 300 ms | Hằng đêm | Đội Nền tảng |

Không test, và chấp nhận rủi ro: trang giới thiệu, Internet Explorer.
Điều kiện chặn phát hành: test đỏ, lỗ hổng mức cao, mutation score file đổi < 70%.
Dữ liệu: sinh giả, không dùng dữ liệu khách thật.
Test chập chờn: tách trong ngày, sửa hoặc xóa trong 1 tuần.
```

Mục "Không test, và chấp nhận rủi ro" là mục trưởng thành nhất. Không ai test được mọi thứ, nên hãy chọn có chủ đích.

## Kế hoạch 12 tuần đầu tiên

| Tuần | Việc chính | Sản phẩm |
|---|---|---|
| 1 | Cài framework, viết 10 unit test cho một hàm có ngưỡng | Test giá trị biên |
| 2 | Chạy mutation testing cho module đó | Điểm trước và sau |
| 3 | Quy tắc: mỗi lỗi mới sửa phải kèm test | Bắt đầu áp dụng tại chỗ làm |
| 4–5 | Một tính năng nhỏ làm trọn theo TDD | Lịch sử commit đỏ, xanh |
| 6 | Quy trình năm bước với AI, thêm luật vào repo | File hướng dẫn |
| 7–8 | Test tích hợp với database trong container | 10 test |
| 9 | Test API cho 3 endpoint, đủ tám nhóm | Bộ test API |
| 10 | Ma trận quyền, quét thư viện và secret | Cổng bảo mật trong CI |
| 11 | 2 luồng end-to-end với Playwright | Chạy ổn 50 lần |
| 12 | Viết chiến lược kiểm thử, trình bày cho đội | Một trang, được duyệt |

Tuần 2 đặt sớm có chủ đích. Nhìn thấy test của mình để lọt lỗi thay đổi cách viết test nhanh hơn mọi bài đọc.

## Chứng chỉ

| Chứng chỉ | Hợp khi | Lưu ý |
|---|---|---|
| **ISTQB CTFL 4.0** | Nhánh SDET, dự án yêu cầu | Thuật ngữ và phương pháp chung, là điều kiện cho các chứng chỉ bên dưới |
| ISTQB CTAL-TAE 2.0 | Đã làm automation | Thiết kế giải pháp kiểm thử tự động |
| ISTQB CT-GenAI | Dùng AI trong kiểm thử | Đề cương 1.1 áp dụng từ 27/04/2026 |
| ISTQB CT-AI 2.0 | Kiểm thử hệ thống có AI | Khác CT-GenAI: đối tượng kiểm thử là AI |

Lập trình viên theo đích 1 và 2 không cần chứng chỉ. Một repo có bộ test tốt nói rõ hơn.

## Sai lầm thường gặp

- **Đặt chỉ tiêu độ phủ 90%** rồi nhận về hàng trăm test không kiểm tra gì.
- **Test tất cả qua giao diện**, bộ test chạy 3 giờ và luôn có vài cái đỏ.
- **Mock mọi thứ**, test xanh trong khi hệ thống không khởi động được.
- **Để dành test cho tuần cuối.** Tuần cuối không bao giờ có thời gian.
- **Bấm chạy lại cho đến khi xanh.**
- **Để AI sửa test cho khớp với code.** Đó là tắt chuông báo cháy, không phải dập lửa.
- **Coi kiểm thử là việc của người khác.** Tester giỏi tìm được lỗi khó khi lập trình viên đã tự bắt hết lỗi dễ.

## Đọc tiếp trong series

- [Bài 7: DevOps]({% post_url 2027-01-07-lo-trinh-lap-trinh-vien-2027-7-devops %}): nơi bộ test được chạy tự động.
- [Bài 9: Cybersecurity]({% post_url 2027-01-09-lo-trinh-lap-trinh-vien-2027-9-cybersecurity %}): đi sâu hơn về bảo mật ứng dụng.
- [Bài 5: AI Engineer]({% post_url 2027-01-05-lo-trinh-lap-trinh-vien-2027-5-ai-engineer %}): kiểm thử sản phẩm có LLM bằng eval.

## Nguồn tham khảo

Nguồn chính:

- [QA Roadmap – roadmap.sh](https://roadmap.sh/qa): bản đồ đầy đủ các chủ đề kiểm thử.
- [Node.js Testing Best Practices – Yoni Goldberg, GitHub](https://github.com/goldbergyoni/nodejs-testing-best-practices): hướng dẫn thực hành test back-end, áp dụng được cho mọi ngôn ngữ.
- [Awesome Testing – TheJambo, GitHub](https://github.com/TheJambo/awesome-testing): danh mục công cụ, sách, blog, cập nhật tháng 12/2026.
- [How They Test – abhivaikar](https://abhivaikar.github.io/howtheytest/): cách các công ty phần mềm tổ chức kiểm thử.
- [The Practical Test Pyramid – martinfowler.com](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Unit testing best practices for .NET – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices) và [Mutation testing – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/core/testing/mutation-testing)

Công cụ:

- [Playwright](https://playwright.dev/), [Vitest – GitHub](https://github.com/vitest-dev/vitest), [xUnit.net](https://xunit.net), [JUnit – GitHub](https://github.com/junit-team/junit-framework), [fast-check – GitHub](https://github.com/dubzzz/fast-check)
- [Testcontainers for .NET – GitHub](https://github.com/testcontainers/testcontainers-dotnet), [Bruno – GitHub](https://github.com/usebruno/bruno), [Pact](https://docs.pact.io/), [Schemathesis – GitHub](https://github.com/schemathesis/schemathesis), [k6](https://k6.io/)
- [StrykerJS – GitHub](https://github.com/stryker-mutator/stryker-js), [Stryker.NET – GitHub](https://github.com/stryker-mutator/stryker-net), [PIT – GitHub](https://github.com/hcoles/pitest)

Bảo mật:

- [OWASP ASVS 5.0 – GitHub](https://github.com/OWASP/ASVS) và [OWASP Web Security Testing Guide – GitHub](https://github.com/OWASP/wstg)
- [Authorization Cheat Sheet – OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP Juice Shop – GitHub](https://github.com/juice-shop/juice-shop), [ZAP – GitHub](https://github.com/zaproxy/zaproxy), [Semgrep – GitHub](https://github.com/semgrep/semgrep), [Gitleaks – GitHub](https://github.com/gitleaks/gitleaks)

Nghiên cứu và số liệu:

- [Realizing quality improvement through test driven development – Nagappan và cộng sự, 2008](https://doi.org/10.1007/s10664-008-9062-z)
- [Flaky Tests at Google and How We Mitigate Them – Google Testing Blog](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html)
- [Prompt engineering in LLMs for automated unit test generation – Empirical Software Engineering, 2026](https://doi.org/10.1007/s10664-026-10840-4)
- [GEM: Strengthening LLM-Generated Unit Tests Using Mutation Feedback – CIbSE](https://sol.sbc.org.br/index.php/cibse/article/download/42441/42208/)
- [Do Coverage and Mutation Scores of LLM-Generated Test Suites Correlate with Their Effectiveness? – arXiv, 2026](https://arxiv.org/abs/2607.22880)
- [Báo cáo lương IT và thị trường tuyển dụng IT 2025–2026 – ITviec](https://itviec.com/bao-cao/luong-it-va-thi-truong-tuyen-dung-it-vietnam)
- [ISTQB](https://www.istqb.org) và [CT-GenAI – iSQI](https://isqi.org/ISTQB-Certified-Tester-Testing-with-Generative-AI-CT-GenAI/CT-GenAI)
