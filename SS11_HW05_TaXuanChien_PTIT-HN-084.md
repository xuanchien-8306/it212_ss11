# BÀI 5: BÀI TẬP SÁNG TẠO - XÂY DỰNG WORKFLOW TÍCH HỢP

# 1. Thiết kế luồng (What & Why)

## Input

Hệ thống cần nhận các dữ liệu sau:

- totalAmount (double): Tổng tiền đơn hàng (VNĐ).
- isWeekend (boolean): Có phải mua vào Thứ 7 hoặc Chủ Nhật hay không.
- isVip (boolean): Khách hàng có thuộc hạng VIP hay không.

Ví dụ:

```
totalAmount = 850000
isWeekend = true
isVip = true
```

---

## Output

- loyaltyPoints (int): Tổng số điểm thưởng cuối cùng sau khi áp dụng tất cả quy tắc nghiệp vụ.

Ví dụ:

```
21 điểm
```

---

## Luật nghiệp vụ

- Cứ mỗi **100.000 VNĐ** được **1 điểm**.
- Nếu mua vào **Thứ 7 hoặc Chủ Nhật** thì **nhân đôi số điểm**.
- Nếu là **VIP** thì cộng thêm **20%** số điểm sau khi đã áp dụng các ưu đãi khác.
- Nếu tổng tiền âm thì ném ra `IllegalArgumentException`.

---

## Luồng xử lý

```
             +----------------------+
             |  Nhập thông tin đơn  |
             +----------+-----------+
                        |
                        v
          totalAmount < 0 ?
                 |
        +--------+--------+
        |                 |
      Có               Không
        |                 |
 IllegalArgumentException |
                          v
           Tính điểm cơ bản
     points = totalAmount / 100000
                          |
                          v
           Có phải cuối tuần?
                 |
        +--------+--------+
        |                 |
       Có               Không
        |                 |
  points = points * 2     |
        |                 |
        +--------+--------+
                 |
                 v
             Khách VIP?
                 |
        +--------+--------+
        |                 |
       Có               Không
        |                 |
 points = points * 1.2    |
        |                 |
        +--------+--------+
                 |
                 v
          Trả về số điểm
```

---

# 2. Workflow / Mega-Prompt

```text
Đóng vai AI Solution Architect và Senior Java Developer.

Nhiệm vụ:
Chuyển yêu cầu nghiệp vụ thành mã nguồn Java đạt chuẩn Production.

Ngữ cảnh:
TechShop đang phát triển tính năng Loyalty Points.

Business Rules:
- Cứ 100.000 VNĐ được 1 điểm.
- Nếu mua vào Thứ 7 hoặc Chủ Nhật thì nhân đôi điểm.
- Nếu khách hàng VIP thì cộng thêm 20% số điểm sau khi đã áp dụng ưu đãi cuối tuần.
- Nếu tổng tiền âm thì ném IllegalArgumentException.

Yêu cầu:
1. Thiết kế class LoyaltyPointCalculator.
2. Viết đầy đủ Javadoc cho class và phương thức.
3. Code theo chuẩn Java 17.
4. Clean Code.
5. Không sử dụng magic number, khai báo hằng số.
6. Viết Unit Test bằng JUnit 5.
7. Bao phủ đầy đủ các trường hợp:
   - Đơn hàng bình thường.
   - Cuối tuần.
   - VIP.
   - Cuối tuần + VIP.
   - Tổng tiền = 0.
   - Tổng tiền âm.
   - Tổng tiền rất lớn.

Định dạng đầu ra:
- Code Java.
- Sau đó là Unit Test.
- Không giải thích ngoài code.
```

---

# 3. Text Log cuộc hội thoại với AI

## Prompt

```
Đóng vai AI Solution Architect và Senior Java Developer.

Nhiệm vụ:
Chuyển yêu cầu nghiệp vụ thành mã nguồn Java đạt chuẩn Production.

Ngữ cảnh:
TechShop đang phát triển tính năng Loyalty Points.

Business Rules:
- Cứ 100.000 VNĐ được 1 điểm.
- Nếu mua vào Thứ 7 hoặc Chủ Nhật thì nhân đôi điểm.
- Nếu khách hàng VIP thì cộng thêm 20% số điểm sau khi đã áp dụng ưu đãi cuối tuần.
- Nếu tổng tiền âm thì ném IllegalArgumentException.

Yêu cầu:
1. Thiết kế class LoyaltyPointCalculator.
2. Viết đầy đủ Javadoc.
3. Java 17.
4. Clean Code.
5. Viết Unit Test bao phủ các Edge Cases.
6. Chỉ trả về code.
```

---

## AI Response (Text Log)

```
public class LoyaltyPointCalculator {

    private static final int AMOUNT_PER_POINT = 100000;

    public int calculate(double totalAmount,
                         boolean isWeekend,
                         boolean isVip){

        if(totalAmount < 0){
            throw new IllegalArgumentException("Amount cannot be negative.");
        }

        int points = (int)(totalAmount / AMOUNT_PER_POINT);

        if(isWeekend){
            points *= 2;
        }

        if(isVip){
            points = (int)Math.floor(points * 1.2);
        }

        return points;
    }
}
```

```
class LoyaltyPointCalculatorTest {

    @Test
    void testNormalOrder(){...}

    @Test
    void testWeekend(){...}

    @Test
    void testVip(){...}

    @Test
    void testWeekendVip(){...}

    @Test
    void testZeroAmount(){...}

    @Test
    void testNegativeAmount(){...}

    @Test
    void testLargeAmount(){...}
}
```

---

# 4. Kết luận

Workflow trên đáp ứng đầy đủ các yêu cầu:

- Xác định rõ **Input** và **Output**.
- Mô tả luồng xử lý bằng sơ đồ ASCII.
- Thiết kế Mega-Prompt theo cấu trúc 5 thành phần:
  - **Role (Vai trò):** AI Solution Architect, Senior Java Developer.
  - **Task (Nhiệm vụ):** Sinh mã nguồn, Javadoc và Unit Test.
  - **Context (Ngữ cảnh):** Tính năng Loyalty Points của TechShop.
  - **Constraints (Ràng buộc):** Java 17, Clean Code, xử lý ngoại lệ, bao phủ Edge Cases.
  - **Output Format (Định dạng):** Trả về mã nguồn Java và Unit Test.
- Đính kèm đầy đủ **Text Log** của cuộc hội thoại với AI theo yêu cầu của đề bài.