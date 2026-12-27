# AC-08 · Lộ API key trong nội dung phản hồi chuyển hướng

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md) · [Access Control](../README.md) · [Trang chính](../../../README.vi.md)

**PortSwigger Web Security Academy** · Apprentice · Lỗi phân quyền theo đối tượng (IDOR) · Burp Suite

## Tóm tắt phát hiện

Trong cùng phiên đăng nhập của `wiener`, máy chủ trả về hai hồ sơ khác nhau. Một response chứa tên tài khoản `carlos` và toàn bộ API key của tài khoản này. **Dữ liệu riêng đã đến máy khách ngay trong body của response**, dù ứng dụng có cơ chế chuyển hướng người dùng về trang chủ.

## Phân tích kỹ thuật và bằng chứng

### Hồ sơ của tài khoản đang đăng nhập

Trong Burp Suite, phần **Pretty** hiển thị HTML của trang **My Account**. Khối `account-content` chứa username `wiener` và trường *Your API Key*. Bên dưới là biểu mẫu cập nhật email. Các trường này cho thấy response mang nội dung hồ sơ cá nhân.

Hồ sơ `wiener` là mốc đối chiếu. Tài khoản đang đăng nhập và chủ hồ sơ trùng nhau, phù hợp với chức năng xem thông tin cá nhân.

![Phần account-content trong response chứa username wiener](evidence/AC-08-own-profile.png)

### Dữ liệu của tài khoản khác trong cùng phiên

Hai request có cùng cookie phiên. Tuy nhiên, trong response còn lại, khối `account-content` hiển thị username `carlos` và giá trị API key khác với khóa của `wiener`. Cả hai trường nằm trong cùng phần thông tin tài khoản của HTML.

Sự khác biệt giữa hai response cho thấy máy chủ đã gửi dữ liệu riêng của một người dùng khác cho phiên hiện tại. Tham số `id` cho biết hồ sơ được yêu cầu. Quyết định cho phép đọc hồ sơ đó phải dựa trên quyền của người dùng đã xác thực.

![Phần account-content trong response chứa username carlos](evidence/AC-08-other-profile.png)

### Copy và Submit API

![Hộp thoại xác nhận trên trang My Account của wiener](evidence/AC-08-account-context.png)

### Kết quả xác nhận và phạm vi tác động

Nền tảng xác nhận kết quả hợp lệ trong khi trang **My Account** vẫn hiển thị `wiener`. Kết quả này củng cố nhận định rằng giá trị trong hồ sơ `carlos` đã bị lộ. Chưa có dữ liệu cho thấy khóa đã được dùng để gọi dịch vụ API hoặc địa chỉ email của tài khoản đã thay đổi.

![Trạng thái xác nhận thành công và hồ sơ wiener trên cùng giao diện](evidence/AC-08-validation.png)

## Vì sao chuyển hướng vẫn có thể làm lộ dữ liệu?

Chỉ dẫn chuyển hướng cho trình duyệt biết cần tải trang nào tiếp theo. Body đi kèm vẫn là dữ liệu mà máy chủ gửi cho máy khách. Khi trình duyệt tải trang đích, giao diện mới có thể khiến người dùng không nhìn thấy nội dung của response chuyển hướng.

| Dữ liệu đối chiếu | Kết quả | Ý nghĩa |
| --- | --- | --- |
| Cookie phiên của hai request | Trùng nhau | Hai giao dịch dùng cùng phiên |
| Username trong HTML | `wiener` và `carlos` | Hai hồ sơ khác nhau được trả về |
| Trường API key | Hai giá trị khác nhau | Phạm vi lộ dữ liệu bao gồm khóa riêng của tài khoản khác |
| Dòng trạng thái và header `Location` | Nằm ngoài phần response hiển thị trong Burp Suite | Chưa thể xác nhận mã HTTP cụ thể và giá trị header từ dữ liệu hiện có |

[PortSwigger](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect) mô tả đích chuyển hướng là trang chủ. Giao diện **My Account** tại thời điểm xác nhận kết quả không xác định đích của lần chuyển hướng trước đó.

### Nguyên nhân cần xác minh

Ứng dụng có thể đã tạo nội dung hồ sơ trước khi hoàn tất kiểm tra quyền, hoặc vẫn tiếp tục tạo nội dung sau khi quyết định chuyển hướng. Để xác định chính xác, cần đối chiếu thứ tự xử lý trong mã nguồn với log phân quyền và thời điểm máy chủ hoàn tất response.

## Tác động và phạm vi

- **Đã xác nhận** · Phiên của một người dùng nhận được API key của tài khoản khác.
- **Chưa xác minh** · Phạm vi quyền của khóa, lịch sử sử dụng khóa, khả năng sửa hồ sơ và số tài khoản chịu ảnh hưởng.
- **Rủi ro tiếp theo** · Nếu khóa còn hiệu lực, mức độ ảnh hưởng phụ thuộc vào các quyền mà dịch vụ cấp cho khóa và các yêu cầu xác thực bổ sung.

## Khắc phục và nghiệm thu

Thực hiện kiểm tra quyền trước khi đọc các trường nhạy cảm và tạo nội dung hồ sơ. Khi từ chối truy cập, kết thúc xử lý ngay sau khi tạo response an toàn. Nếu sản phẩm cần chuyển về trang chủ, chỉ trả nội dung điều hướng chung. Với khóa đang hoạt động đã bị lộ, thu hồi, cấp lại và rà soát lịch sử sử dụng theo mã quản lý khóa.

| Trường hợp | Kết quả cần đạt |
| --- | --- |
| Chủ tài khoản xem hồ sơ cá nhân | Chỉ nhận dữ liệu của chính mình trong phạm vi chức năng cho phép |
| Người dùng không có quyền đọc hồ sơ | Response từ chối hoặc chuyển hướng không chứa API key, email hay dữ liệu riêng của chủ hồ sơ |
| Trình duyệt chuyển đến trang chủ | Cả response chuyển hướng và trang đích đều không chứa dữ liệu riêng ngoài quyền truy cập |

**Tiêu chí nghiệm thu quan trọng nhất** là nội dung máy chủ gửi đi ở từng response. Việc trình duyệt trở về đúng trang đích chỉ xác nhận chức năng điều hướng.

## Phân tích SOC

### Dữ liệu cần đối chiếu

Access log có thể cho biết một request đã dẫn đến chuyển hướng. Để xác định có lộ khóa hay không, SOC cần thêm sự kiện từ ứng dụng tại thời điểm hoàn tất response.

| Trường đề xuất | Nguồn và mục đích |
| --- | --- |
| `request_id`, thời gian | Liên kết sự kiện ứng dụng với giao dịch tương ứng tại reverse proxy |
| `actor_id`, `owner_id` | So sánh tài khoản đã xác thực với chủ bản ghi thực tế bằng cùng hệ định danh |
| `authz_decision`, `delegated_access` | Kiểm tra quyết định phân quyền và phạm vi ủy quyền có hiệu lực |
| `http_status`, `response_kind` | Xác định response nào là chuyển hướng |
| `api_key_in_body` | Cờ do ứng dụng ghi nhận khi nội dung gửi đi chứa giá trị khóa đầy đủ |

Chỉ ghi giá trị đúng hoặc sai cho `api_key_in_body`. Loại bỏ API key, cookie phiên và toàn bộ body khỏi log. Tên trường và nguồn log trong báo cáo là đề xuất triển khai.

### Phát hiện và xử lý

[Splunk SPL](spl/redirect-disclosure-review.spl) · [KQL](kql/redirect-disclosure-review.kql)

Hai truy vấn mẫu chọn sự kiện đọc hồ sơ có chuyển hướng và có cờ báo khóa xuất hiện trong body. Ưu tiên các trường hợp ứng dụng ghi nhận từ chối hoặc người nhận khác chủ hồ sơ. Khi thiếu thông tin về chủ sở hữu, cần bổ sung log trước khi kết luận. Các truy vấn chưa được chạy trên hệ thống thực tế.

Nếu chỉ có access log, phân loại sự kiện ở mức cần xác minh. Khi đã xác định khóa bị lộ, đối chiếu thời điểm trả response với lịch sử sử dụng khóa tại dịch vụ API. Ghi nhận riêng kết quả điều tra việc lộ khóa và việc sử dụng khóa sau đó.

## Tài liệu tham khảo

- [RFC 9110 · Location và đích chuyển hướng](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.2)
- [OWASP · Kiểm tra quyền truy cập](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP · Ghi log ứng dụng](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
