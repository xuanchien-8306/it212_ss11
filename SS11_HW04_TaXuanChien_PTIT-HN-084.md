# BÀI 4: CHIẾN LƯỢC SINH DỮ LIỆU GIẢ LẬP & TEST CASE

## 1. Mega-Prompt

```text
Đóng vai Senior Java QA Engineer và Automation Test Engineer có nhiều kinh nghiệm kiểm thử hệ thống xác thực người dùng.

Mục tiêu:
Sinh đồng thời dữ liệu giả lập và mã nguồn Unit Test cho phương thức:
login(String username, String password).

Ngữ cảnh:
Hệ thống đang phát triển tính năng đăng nhập.
Hiện chưa có Database Test nên cần sử dụng Mock Data.
Không có source code của hàm login(), hãy tự giả định logic hợp lý dựa trên tên hàm và các kịch bản kiểm thử.

Giả định logic:
- Nếu username và password đúng -> đăng nhập thành công.
- Nếu sai mật khẩu -> đăng nhập thất bại.
- Nếu tài khoản bị khóa -> đăng nhập thất bại.
- Nếu username hoặc password chứa chuỗi SQL Injection thì từ chối đăng nhập.
- Nếu mật khẩu rỗng thì từ chối đăng nhập.

Yêu cầu sinh Mock Data JSON gồm đúng 5 user:
1. Đăng nhập thành công.
2. Sai mật khẩu.
3. Tài khoản bị khóa.
4. SQL Injection.
5. Mật khẩu rỗng.

Sau đó sinh mã nguồn Unit Test bằng Java sử dụng:
- JUnit 5
- Jackson ObjectMapper để đọc file JSON
- Assertions của JUnit
- Một phương thức test cho từng kịch bản.

Định dạng đầu ra:
- Trả về 2 code block.
- Code block đầu là JSON.
- Code block thứ hai là Java.
- Không giải thích thêm.
```

---

# 2. Mock Data (JSON)

```json
[
  {
    "username": "admin",
    "password": "Admin@123",
    "locked": false,
    "expected": true,
    "description": "Đăng nhập thành công"
  },
  {
    "username": "admin",
    "password": "WrongPass",
    "locked": false,
    "expected": false,
    "description": "Sai mật khẩu"
  },
  {
    "username": "lockedUser",
    "password": "Locked@123",
    "locked": true,
    "expected": false,
    "description": "Tài khoản bị khóa"
  },
  {
    "username": "' OR '1'='1",
    "password": "' OR '1'='1",
    "locked": false,
    "expected": false,
    "description": "SQL Injection"
  },
  {
    "username": "admin",
    "password": "",
    "locked": false,
    "expected": false,
    "description": "Mật khẩu rỗng"
  }
]
```

---

# 3. Mã nguồn JUnit 5

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.io.File;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class UserAuthenticationTest {

    private UserAuthentication authentication;
    private List<UserData> users;

    @BeforeEach
    void setUp() throws Exception {
        authentication = new UserAuthentication();

        ObjectMapper mapper = new ObjectMapper();
        users = mapper.readValue(
                new File("users.json"),
                new TypeReference<List<UserData>>() {});
    }

    @Test
    void testLoginSuccess() {
        UserData user = users.get(0);
        assertTrue(authentication.login(user.getUsername(), user.getPassword()));
    }

    @Test
    void testWrongPassword() {
        UserData user = users.get(1);
        assertFalse(authentication.login(user.getUsername(), user.getPassword()));
    }

    @Test
    void testLockedAccount() {
        UserData user = users.get(2);
        assertFalse(authentication.login(user.getUsername(), user.getPassword()));
    }

    @Test
    void testSqlInjection() {
        UserData user = users.get(3);
        assertFalse(authentication.login(user.getUsername(), user.getPassword()));
    }

    @Test
    void testEmptyPassword() {
        UserData user = users.get(4);
        assertFalse(authentication.login(user.getUsername(), user.getPassword()));
    }
}

class UserData {

    private String username;
    private String password;
    private boolean locked;
    private boolean expected;
    private String description;

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public boolean isLocked() {
        return locked;
    }

    public void setLocked(boolean locked) {
        this.locked = locked;
    }

    public boolean isExpected() {
        return expected;
    }

    public void setExpected(boolean expected) {
        this.expected = expected;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }
}
```

---

# 4. Kết luận

- Mega-Prompt đã sử dụng đầy đủ **5 thành phần của Prompt**:
  - **Role (Vai trò):** Senior Java QA Engineer và Automation Test Engineer.
  - **Task (Mục tiêu):** Sinh Mock Data và Unit Test.
  - **Context (Ngữ cảnh):** Hệ thống chưa có Database Test, cần kiểm thử phương thức `login()`.
  - **Constraints (Ràng buộc):** Sinh đúng 5 kịch bản, sử dụng JSON, JUnit 5 và Jackson.
  - **Output Format (Định dạng):** Chỉ trả về hai code block gồm JSON và Java.

- Cách tiếp cận bằng Mega-Prompt giúp AI tự động tạo cả dữ liệu kiểm thử và mã nguồn Unit Test trong một lần yêu cầu, tiết kiệm thời gian và đảm bảo bao phủ các trường hợp kiểm thử quan trọng.