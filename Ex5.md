# Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

## 1. Thiết kế luồng xử lý (What & Why)

**Đầu vào (Input):**
* `orderAmount` (double): Tổng giá trị đơn hàng (VNĐ).
* `isWeekend` (boolean): Xác nhận ngày mua hàng có phải là cuối tuần (Thứ 7, Chủ Nhật) hay không.
* `isVipCustomer` (boolean): Trạng thái hạng thành viên của khách hàng (Có phải VIP không).

**Đầu ra (Output):**
* `loyaltyPoints` (int): Tổng số điểm thưởng khách hàng nhận được.

**Quy trình tính toán (Logic Flow):**
1. **Kiểm tra tính hợp lệ:** Nếu `orderAmount < 0`, ném ra ngoại lệ báo lỗi vì đơn hàng không thể có giá trị âm.
2. **Tính điểm cơ sở (Base Points):** Quy đổi theo tỷ lệ `orderAmount / 100000` (lấy phần nguyên).
3. **Nhân hệ số cuối tuần (Weekend Multiplier):** Nếu `isWeekend == true`, điểm được nhân đôi (`basePoints * 2`).
4. **Cộng thưởng hạng VIP (VIP Bonus):** Nếu `isVipCustomer == true`, điểm sau khi tính ở bước 3 sẽ được nhân thêm `1.2` (tăng 20%) và làm tròn xuống số nguyên.
5. **Trả kết quả:** Trả về số điểm cuối cùng.

**Sơ đồ ASCII:**
```text
[Input]
  |-- orderAmount (VD: 500.000)
  |-- isWeekend (VD: true)
  |-- isVipCustomer (VD: true)
  v
[Validate] -> Nếu orderAmount < 0 -> Ném Exception
  |
  v
[Base Points] = orderAmount / 100.000 = 5
  |
  v
[Weekend Multiplier] -> isWeekend ? (5 * 2) : 5 -> = 10
  |
  v
[VIP Bonus] -> isVip ? (10 * 1.2) : 10 -> = 12
  |
  v
[Output] -> int finalPoints (12)
```

## 2. Xây dựng Mega-Prompt (Workflow)

```text
Đóng vai Senior AI Solution Architect & Java Developer.
Nhiệm vụ: Hiện thực hóa tính năng "Tính điểm thưởng (Loyalty Points)" từ Business Rule thô thành mã nguồn Production-ready, bao gồm Code logic, Javadoc và Unit Test.
Ngữ cảnh (Business Rules): 
1. Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng (làm tròn xuống phần nguyên).
2. Nếu mua hàng vào cuối tuần (Thứ 7, Chủ Nhật) thì tổng số điểm được nhân đôi.
3. Khách hàng thuộc hạng VIP luôn được cộng thêm 20% vào số điểm cuối cùng (sau khi đã tính các ưu đãi khác, làm tròn xuống số nguyên).
Ràng buộc:
- Viết class `LoyaltyPointService` với hàm `calculatePoints(double orderAmount, boolean isWeekend, boolean isVipCustomer)` trả về số điểm (int).
- Cung cấp Javadoc giải thích rõ logic tính toán.
- Nếu `orderAmount < 0`, ném ra `IllegalArgumentException`.
- Viết class `LoyaltyPointServiceTest` dùng framework JUnit 5. Test case phải bao phủ toàn bộ: Bình thường, Cuối tuần nhưng không VIP, Ngày thường nhưng VIP, Cuối tuần và VIP, Đơn hàng âm (Edge case), Đơn hàng dưới 100k (Edge case: không đủ điểm).
Định dạng: Trả về đúng 2 khối code Java: 1 khối cho Source Code và 1 khối cho Unit Test. Không chèn thêm văn bản giải thích ở ngoài.
```

## 3. Text Log kết quả chạy AI (Kiểm chứng thực tế)

*(Dưới đây là bản Text Log sao chép toàn bộ kết quả khi chạy Mega-Prompt trên hệ thống AI để chứng minh tính hiệu quả của Prompt)*

**[AI Response]**

```java
/**
 * Dịch vụ tính toán điểm thưởng (Loyalty Points) cho khách hàng.
 */
public class LoyaltyPointService {

    /**
     * Tính toán số điểm thưởng dựa trên giá trị đơn hàng, ngày mua và hạng thành viên.
     * 
     * Quy tắc tính:
     * 1. 100.000 VNĐ = 1 điểm.
     * 2. Mua vào cuối tuần: Nhân đôi số điểm.
     * 3. Khách hàng VIP: Cộng thêm 20% vào tổng điểm cuối cùng.
     * 
     * @param orderAmount   Tổng tiền đơn hàng (phải >= 0).
     * @param isWeekend     true nếu mua vào cuối tuần, ngược lại false.
     * @param isVipCustomer true nếu là khách VIP, ngược lại false.
     * @return Số điểm thưởng đạt được (kiểu int).
     * @throws IllegalArgumentException Nếu tổng tiền đơn hàng bị âm.
     */
    public int calculatePoints(double orderAmount, boolean isWeekend, boolean isVipCustomer) {
        if (orderAmount < 0) {
            throw new IllegalArgumentException("Giá trị đơn hàng không được âm.");
        }

        // Bước 1: Tính điểm cơ bản (lấy phần nguyên)
        int basePoints = (int) (orderAmount / 100000);

        // Bước 2: Nhân đôi nếu là cuối tuần
        int pointsAfterWeekend = isWeekend ? basePoints * 2 : basePoints;

        // Bước 3: Cộng thêm 20% nếu là khách VIP
        if (isVipCustomer) {
            // Nhân 1.2 và ép kiểu (int) để làm tròn xuống theo nghiệp vụ điểm thưởng
            return (int) (pointsAfterWeekend * 1.2); 
        }

        return pointsAfterWeekend;
    }
}
```

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

public class LoyaltyPointServiceTest {

    private LoyaltyPointService loyaltyPointService;

    @BeforeEach
    void setUp() {
        loyaltyPointService = new LoyaltyPointService();
    }

    @Test
    void testCalculatePoints_NormalCustomer_Weekday() {
        // 500,000 / 100,000 = 5 điểm
        int points = loyaltyPointService.calculatePoints(500000, false, false);
        assertEquals(5, points);
    }

    @Test
    void testCalculatePoints_NormalCustomer_Weekend() {
        // (500,000 / 100,000) * 2 = 10 điểm
        int points = loyaltyPointService.calculatePoints(500000, true, false);
        assertEquals(10, points);
    }

    @Test
    void testCalculatePoints_VipCustomer_Weekday() {
        // (500,000 / 100,000) = 5. VIP cộng 20%: 5 * 1.2 = 6 điểm
        int points = loyaltyPointService.calculatePoints(500000, false, true);
        assertEquals(6, points);
    }

    @Test
    void testCalculatePoints_VipCustomer_Weekend() {
        // (500,000 / 100,000) * 2 = 10. VIP cộng 20%: 10 * 1.2 = 12 điểm
        int points = loyaltyPointService.calculatePoints(500000, true, true);
        assertEquals(12, points);
    }

    @Test
    void testCalculatePoints_AmountLessThan100k() {
        // 99,000 -> 0 điểm
        int points = loyaltyPointService.calculatePoints(99000, true, true);
        assertEquals(0, points);
    }

    @Test
    void testCalculatePoints_NegativeAmount_ThrowsException() {
        // Edge case: Đơn hàng âm
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            loyaltyPointService.calculatePoints(-50000, false, false);
        });
        assertEquals("Giá trị đơn hàng không được âm.", exception.getMessage());
    }
}
```