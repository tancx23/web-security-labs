# AUTH-01 · Lộ tên đăng nhập qua phản hồi khác nhau

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md) · [Authentication](../README.md)

## Thông tin chung

- **Mã lab:** AUTH-01
- **Chủ đề:** Authentication
- **Độ khó:** Apprentice
- **Endpoint:** `POST /login` (`username`, `password`)
- **Công cụ:** Burp Suite Professional (Repeater, Intruder), Trình duyệt
- **Trạng thái:** Solved

## Phân tích kỹ thuật và bằng chứng

### 1. Kiểm tra baseline (`Invalid username`)
Gửi yêu cầu `POST /login` qua Burp Repeater với `username=administrator&password=123`. Phản hồi trả về trang đăng nhập kèm cảnh báo **`Invalid username`**.

![AUTH-01 Baseline Invalid Username](evidence/AUTH-01-01-baseline-invalid-username.png)

### 2. Dò tên đăng nhập qua độ dài và thông báo phản hồi
Sử dụng Burp Intruder (**Sniper**) với vị trí payload ở tham số `username`:
- Các username không tồn tại trả về `HTTP 200 OK` với độ dài `3352` byte.
- Payload **`ao`** trả về `HTTP 200 OK` với độ dài **`3354` byte** (+2 byte).
- Kiểm tra nội dung HTML xác nhận thông báo lỗi đổi thành `<p class=is-warning>Incorrect password</p>`, chứng minh `ao` là tài khoản tồn tại.

![AUTH-01 Intruder Username Enumeration](evidence/AUTH-01-02-intruder-username-enum.png)

### 3. Thiết lập và dò mật khẩu
Cố định `username=ao`, chuyển vị trí payload sang `password=§123§` trong Burp Intruder (**Sniper**).

![AUTH-01 Intruder Password Positions](evidence/AUTH-01-03-intruder-password-positions.png)

Kết quả dò mật khẩu:
- Các mật khẩu sai đều trả về `HTTP 200 OK` với độ dài `3354` byte.
- Payload **`abc123`** trả về mã **`302`** với độ dài **`184` byte**.

![AUTH-01 Intruder Password Results](evidence/AUTH-01-04-intruder-password-results.png)

### 4. Xác nhận chiếm tài khoản
Gửi lại `username=ao&password=abc123` qua Repeater nhận về `HTTP/2 302 Found`, chuyển hướng tới `Location: /my-account?id=ao` kèm cookie `session` mới (`Secure; HttpOnly; SameSite=None`).

![AUTH-01 Repeater 302 Login](evidence/AUTH-01-05-repeater-login-302.png)

Truy cập `/my-account?id=ao` trên trình duyệt hiển thị trang **My Account** của `ao` (`ao@normal-user.net`) và trạng thái lab chuyển sang **Solved**.

![AUTH-01 My Account Solved](evidence/AUTH-01-06-my-account-solved.png)

## Proof of Concept (đã ẩn session)

```http
POST /login HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<redacted-preauth-session>
Content-Type: application/x-www-form-urlencoded

username=ao&password=abc123
```

```http
HTTP/2 302 Found
Location: /my-account?id=ao
Set-Cookie: session=<redacted-authenticated-session>; Secure; HttpOnly; SameSite=None
X-Frame-Options: SAMEORIGIN
Content-Length: 0
```

## Khắc phục

1. **Chuẩn hóa thông báo lỗi:** Trả về cùng một chuỗi lỗi chung (ví dụ: `Invalid username or password`), cùng mã trạng thái HTTP và độ dài HTML cho cả hai trường hợp.
2. **Chống brute-force:** Áp dụng rate limiting và progressive backoff theo cả tài khoản lẫn địa chỉ IP; kích hoạt CAPTCHA hoặc MFA sau ngưỡng thử sai.
3. **Chống timing side-channel:** Thực hiện phép băm mật khẩu giả (dummy hash check) ngay cả khi username không tồn tại.

## Phân tích SOC

- **SPL:** [spl/login-enumeration.spl](spl/login-enumeration.spl)
- **KQL:** [kql/login-enumeration.kql](kql/login-enumeration.kql)
- **Dấu hiệu nhận biết:** Lưu lượng `POST /login` tăng đột biến với nhiều `username` khác nhau từ một IP, nối tiếp bằng nhiều lần thử trên một tài khoản duy nhất (`ao`) rồi kết thúc bằng `HTTP 302`.
- **Điểm mù log:** Nếu hệ thống log không ghi nhận kích thước response body hoặc thông báo lỗi, analyst sẽ không thể chỉ dựa vào mã `HTTP 200` để biết username nào đã dò trúng.
