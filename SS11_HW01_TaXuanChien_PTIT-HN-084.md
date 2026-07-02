# BÀI 1: PHÂN TÍCH & LỰA CHỌN PHƯƠNG ÁN TẠO MÃ NGUỒN (Lesson 01)

## Đáp án lựa chọn

**Chọn phương án B.**

## Lý do lựa chọn

Phương án B là lựa chọn tối ưu vì đáp ứng đầy đủ cấu trúc của một Prompt hiệu quả gồm 5 thành phần:

- **Vai trò (Role)**
  - AI được yêu cầu đóng vai **Senior Java Developer**.
  - Điều này giúp AI tạo mã nguồn theo tư duy của một lập trình viên có kinh nghiệm, tuân thủ chuẩn lập trình tốt hơn.

- **Nhiệm vụ (Task)**
  - Xác định rõ nhiệm vụ là viết class **PaymentValidator** để kiểm tra tính hợp lệ của thẻ tín dụng.
  - Không gây mơ hồ về mục tiêu cần thực hiện.

- **Ngữ cảnh (Context)**
  - Đưa ra bối cảnh là hệ thống **E-commerce** cần kiểm tra thẻ trước khi gọi API thanh toán.
  - AI hiểu mục đích sử dụng nên tạo mã phù hợp với dự án thực tế.

- **Ràng buộc (Constraints)**
  - Sử dụng **Java 17**.
  - Áp dụng **thuật toán Luhn**.
  - Ném **IllegalArgumentException** nếu dữ liệu rỗng hoặc chứa chữ cái.
  - Những yêu cầu này giúp kết quả đúng với tiêu chuẩn kỹ thuật của dự án.

- **Định dạng đầu ra (Output Format)**
  - Chỉ trả về mã nguồn Java trong một code block.
  - Không giải thích thêm.
  - Giúp dễ sao chép vào dự án và tránh nội dung dư thừa.

## Phân tích các phương án bị loại

### Phương án A

**Prompt:**

> "Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. Code ngắn gọn thôi nhé."

**Nhược điểm**

- Không chỉ định vai trò của AI.
- Không có ngữ cảnh dự án.
- Không quy định phiên bản Java.
- Không yêu cầu xử lý lỗi.
- Không quy định định dạng kết quả.
- Cụm từ **"code ngắn gọn"** khiến AI có thể bỏ qua nhiều bước kiểm tra cần thiết.

**Rủi ro Hallucination hoặc sai lệch ngữ cảnh**

- AI có thể:
  - Không sử dụng Java 17.
  - Không xử lý dữ liệu rỗng.
  - Không kiểm tra ký tự chữ.
  - Không ném ngoại lệ.
  - Sinh mã nguồn quá đơn giản, không đáp ứng yêu cầu của hệ thống thực tế.

---

### Phương án C

**Prompt:**

> "Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC luôn nhé."

**Nhược điểm**

- Yêu cầu quá nhiều nội dung ngoài mục tiêu chính.
- Trộn nhiều nhiệm vụ:
  - Viết Java.
  - Thiết kế SQL.
  - Hướng dẫn cài đặt Database.
  - Hướng dẫn JDBC.
- Không quy định thuật toán Luhn.
- Không quy định xử lý ngoại lệ.
- Không quy định Java 17.
- Không quy định định dạng đầu ra.

**Rủi ro Hallucination hoặc sai lệch ngữ cảnh**

- AI dễ tập trung vào Database thay vì thuật toán Luhn.
- Có thể sinh SQL hoặc JDBC không cần thiết.
- Kết quả dài, lan man và không đúng yêu cầu bài toán.
- Làm tăng khả năng AI tạo thông tin không chính xác do phải xử lý nhiều nhiệm vụ cùng lúc.

## Kết luận

- **Phương án B** là lựa chọn tốt nhất vì đáp ứng đầy đủ 5 thành phần của Prompt:
  - Role (Vai trò)
  - Task (Nhiệm vụ)
  - Context (Ngữ cảnh)
  - Constraints (Ràng buộc)
  - Output Format (Định dạng đầu ra)

- Nhờ đó, AI có thể tạo mã nguồn chính xác, đúng yêu cầu dự án, giảm nguy cơ sinh nội dung sai lệch (hallucination) và giúp kết quả nhất quán, dễ sử dụng trong môi trường phát triển phần mềm.