# BÀI 2: TỐI ƯU PROMPT SINH DOCSTRING & GIẢI THÍCH LOGIC

## 1. Phân tích lỗ hổng của Prompt cũ

**Prompt cũ:**

> "Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"

### Lỗ hổng

- Không chỉ định **vai trò (Role)** của AI nên AI chỉ giải thích ở mức chung chung.
- Không nêu rõ **mục tiêu (Task)** là phải dịch ngược logic nghiệp vụ và sinh Javadoc chuẩn.
- Không có **ngữ cảnh (Context)** của dự án nên AI không biết ý nghĩa các biến và quy tắc kinh doanh.
- Không có **ràng buộc (Constraints)** như:
  - phải map biến b = 1 là Silver;
  - b = 2 là Gold;
  - c là voucher freeship;
  - không được thay đổi logic chương trình.
- Không quy định **định dạng đầu ra (Output Format)** nên AI có thể vừa giải thích vừa chèn nhiều nội dung không cần thiết.

Những thiếu sót trên làm AI dễ hiểu sai nghiệp vụ, sinh comment không chính xác hoặc không đúng chuẩn Javadoc.

---

# 2. Prompt tối ưu

```text
Đóng vai một Senior Java Developer có kinh nghiệm bảo trì hệ thống E-commerce.

Mục tiêu:
Phân tích đoạn mã Java dưới đây, dịch ngược logic nghiệp vụ và bổ sung tài liệu để đội phát triển dễ bảo trì.

Ngữ cảnh:
Đây là hàm tính chiết khấu được viết bởi một lập trình viên cũ đã nghỉ việc.
Tên biến bị đặt rất khó hiểu:
- b = 1 tương ứng khách hàng Silver.
- b = 2 tương ứng khách hàng Gold.
- c biểu thị khách hàng có voucher Freeship.
Các quy tắc này phải được sử dụng khi giải thích code.

Ràng buộc:
- Không thay đổi bất kỳ logic xử lý nào.
- Không đổi tên biến.
- Giải thích đúng theo ngữ cảnh nghiệp vụ.
- Sinh đầy đủ Javadoc cho phương thức.
- Thêm comment inline cho các đoạn xử lý quan trọng hoặc khó hiểu.
- Nếu có điều kiện if hoặc phép tính phức tạp thì giải thích ngay phía trên dòng đó.

Định dạng đầu ra:
- Chỉ trả về một code block Java.
- Không giải thích ngoài code.

Đoạn code:
[Đoạn code cần phân tích]
```

---

# 3. Kết quả AI sinh ra

```java
/**
 * Tính số tiền sau khi áp dụng chính sách giảm giá.
 *
 * <p>Quy tắc nghiệp vụ:
 * <ul>
 *     <li>b = 1: Khách hàng Silver được giảm 5%.</li>
 *     <li>b = 2: Khách hàng Gold được giảm 10%.</li>
 *     <li>c = true: Có voucher Freeship, được giảm thêm 20.000 đồng.</li>
 * </ul>
 *
 * @param a Tổng tiền đơn hàng.
 * @param b Loại khách hàng.
 * @param c Trạng thái voucher Freeship.
 * @return Số tiền cuối cùng sau khi áp dụng ưu đãi.
 */
public double cD(double a, int b, boolean c) {

    double d = a;

    // Khách hàng Silver được giảm 5%
    if (b == 1) {
        d = d * 0.95;
    }

    // Khách hàng Gold được giảm 10%
    if (b == 2) {
        d = d * 0.90;
    }

    // Nếu có voucher Freeship thì giảm thêm 20.000 đồng
    if (c) {
        d = d - 20000;
    }

    return d;
}
```

---

# 4. Kết luận

- Prompt mới đã áp dụng đầy đủ **5 thành phần**:
  - **Role (Vai trò):** Senior Java Developer.
  - **Task (Mục tiêu):** Phân tích logic và sinh tài liệu.
  - **Context (Ngữ cảnh):** Hệ thống E-commerce, ý nghĩa các biến.
  - **Constraints (Ràng buộc):** Không đổi logic, sinh Javadoc và comment inline.
  - **Output Format (Định dạng):** Chỉ trả về mã Java trong code block.

- So với prompt cũ, prompt mới giúp AI hiểu đúng nghiệp vụ, giảm nguy cơ giải thích sai (hallucination), tạo Javadoc và comment rõ ràng, thuận tiện cho việc bảo trì và phát triển hệ thống.