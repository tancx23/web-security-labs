# AUTH-02 · Vượt qua xác thực hai yếu tố (2FA simple bypass)

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md) · [Authentication](../README.md)

## Thông tin chung

- **Mã lab:** AUTH-02
- **Chủ đề:** Authentication
- **Độ khó:** Apprentice
- **Endpoints:** `POST /login`, `GET /login2`, `GET /my-account`
- **Công cụ:** Trình duyệt
- **Trạng thái:** Solved

## Phân tích kỹ thuật và bằng chứng

### 1. Luồng 2FA bình thường với tài khoản `wiener:peter`
Sau khi đăng nhập bằng `wiener:peter`, ứng dụng chuyển hướng sang `/login2` yêu cầu nhập mã bảo mật 4 chữ số.

![AUTH-02 Wiener 2FA Prompt](evidence/AUTH-02-01-wiener-2fa-prompt.png)

Mở **Email client** lấy mã bảo mật **`1146`** gửi cho `wiener`.

![AUTH-02 Wiener Email Code](evidence/AUTH-02-02-wiener-email-code.png)

Nhập mã `1146` tại `/login2` để hoàn tất 2FA và vào trang `/my-account?id=wiener`.

![AUTH-02 Wiener Enter Code](evidence/AUTH-02-03-wiener-enter-code.png)

![AUTH-02 Wiener My Account](evidence/AUTH-02-04-wiener-my-account.png)

### 2. Bỏ qua 2FA trên tài khoản `carlos:montoya`
Đăng xuất khỏi `wiener`, sau đó đăng nhập bằng thông tin nạn nhân `carlos:montoya`. Ứng dụng chuyển sang trang nhập mã bảo mật `/login2`.

![AUTH-02 Carlos Login](evidence/AUTH-02-05-carlos-login.png)

![AUTH-02 Carlos 2FA Prompt](evidence/AUTH-02-06-carlos-2fa-prompt.png)

Không nhập mã xác thực, đổi trực tiếp URL trên trình duyệt thành **`/my-account`**. Trang **My Account** của `carlos` (`carlos@carlos-montoya.net`) tải thành công và trạng thái lab chuyển sang **Solved**.

![AUTH-02 Carlos My Account Solved](evidence/AUTH-02-07-carlos-my-account-solved.png)

## Nguyên nhân gốc (Root Cause)

Ứng dụng cấp quyền truy cập phiên ngay sau khi bước `POST /login` hợp lệ và chỉ dựa vào việc chuyển hướng người dùng sang `/login2`. Các endpoint được bảo vệ như `/my-account` không kiểm tra cờ trạng thái `mfa_verified=true` ở phía máy chủ trước khi trả về dữ liệu tài khoản.

## Khắc phục

1. **Quản lý trạng thái MFA phía máy chủ:** Giữ phiên ở trạng thái hạn chế (`auth_stage=password_verified`) sau `POST /login`, chỉ cho phép gọi `/login2` và `/logout`.
2. **Chặn truy cập sớm:** Từ chối mọi yêu cầu tới `/my-account` và các endpoint được bảo vệ khác cho đến khi hoàn tất bước 2FA (`auth_stage=authenticated`).
3. **Đổi session ID:** Tạo mới session identifier ngay sau khi xác minh 2FA thành công.

## Phân tích SOC

- **SPL:** [spl/2fa-bypass.spl](spl/2fa-bypass.spl)
- **KQL:** [kql/2fa-bypass.kql](kql/2fa-bypass.kql)
- **Dấu hiệu nhận biết:** Cùng một phiên có `POST /login` và `GET /my-account` trả về `HTTP 200` nhưng không hề có `POST /login2`.
- **Điểm mù log:** Nếu không đối chiếu `session_id` giữa `/login`, `/login2` và `/my-account`, log truy cập thông thường sẽ chỉ ghi nhận `HTTP 200` hợp lệ tại `/my-account`.
