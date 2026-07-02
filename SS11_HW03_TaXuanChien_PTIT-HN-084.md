# BÀI 3: ĐỌC HIỂU, DÒ LỖI & TÁI CẤU TRÚC MÃ NGUỒN

## 1. Giải thích vì sao Prompt cũ thất bại

**Prompt cũ:**

> "Tìm lỗi và sửa code giúp tôi."

### Lý do thất bại

- Prompt không cung cấp **ngữ cảnh nghiệp vụ (Business Context)**.
- AI chỉ nhìn vào cú pháp và cấu trúc chương trình mà không biết quy tắc của hệ thống.
- AI không biết rằng:
  - **Đơn hàng từ 500.000 VNĐ trở lên (>= 500000) mới được miễn phí vận chuyển.**
- Vì không có Business Rule, AI thường cho rằng điều kiện:

```java
order.getTotalAmount() > 500000
```

là hợp lệ.

Do đó AI thường chỉ:
- rút gọn if-else;
- chuyển sang toán tử ba ngôi;
- tối ưu cú pháp.

Nhưng **không phát hiện lỗi logic ở toán tử `>`**, trong khi đây mới là nguyên nhân gây lỗi nghiệp vụ.

---

# 2. Prompt nâng cao

```text
Đóng vai Senior Java Developer và Software Reviewer có kinh nghiệm bảo trì hệ thống E-commerce.

Mục tiêu:
Đọc đoạn mã Java dưới đây, đối chiếu với luật nghiệp vụ và tìm lỗi logic nếu có, sau đó Refactor theo chuẩn Clean Code.

Ngữ cảnh:
Hệ thống TechShop có chức năng kiểm tra điều kiện miễn phí vận chuyển.

Business Rule:
- Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.
- Đơn hàng dưới 500.000 VNĐ sẽ phải trả phí vận chuyển.

Ràng buộc:
- So sánh code với Business Rule trước khi Refactor.
- Nếu phát hiện sai khác thì giải thích ngắn gọn.
- Chỉ sửa những lỗi đúng theo nghiệp vụ.
- Refactor để loại bỏ if-else dư thừa.
- Giữ nguyên chức năng của chương trình.
- Mã nguồn phải tuân thủ Clean Code.

Định dạng đầu ra:
- Giải thích ngắn gọn lỗi logic.
- Sau đó trả về một code block Java chứa phiên bản đã Refactor.

Đoạn code:

public boolean isFreeShip(Order order){
    if(order.getTotalAmount() > 500000){
        return true;
    }else{
        return false;
    }
}
```

---

# 3. Kết quả Refactor của AI

**Lỗi logic được phát hiện**

- Business Rule yêu cầu đơn hàng **từ 500.000 VNĐ trở lên (>= 500000)** được miễn phí vận chuyển.
- Mã nguồn hiện tại sử dụng toán tử `>` nên các đơn hàng đúng **500.000 VNĐ** vẫn bị tính phí vận chuyển.
- Đây là lỗi logic nghiệp vụ, không phải lỗi cú pháp.

```java
public boolean isFreeShip(Order order) {
    // Đơn hàng từ 500.000 VNĐ trở lên sẽ được miễn phí vận chuyển
    return order.getTotalAmount() >= 500000;
}
```

---

# 4. Kết luận

- Prompt cũ thất bại vì không cung cấp **Business Rule**, khiến AI chỉ tối ưu cú pháp mà bỏ qua lỗi logic.
- Prompt mới đã áp dụng đầy đủ **5 thành phần của Prompt**:
  - **Role (Vai trò):** Senior Java Developer và Software Reviewer.
  - **Task (Mục tiêu):** Tìm lỗi logic và Refactor.
  - **Context (Ngữ cảnh):** Hệ thống TechShop.
  - **Constraints (Ràng buộc):** Đối chiếu Business Rule, sửa đúng lỗi và áp dụng Clean Code.
  - **Output Format (Định dạng):** Giải thích ngắn gọn và trả về mã Java đã Refactor.

Nhờ có ngữ cảnh nghiệp vụ rõ ràng, AI xác định đúng lỗi toán tử `>` cần đổi thành `>=` và đồng thời rút gọn phương thức theo chuẩn Clean Code.