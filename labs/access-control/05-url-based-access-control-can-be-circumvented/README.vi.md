# AC-05 · Lỗi phân quyền cho phép xem danh sách và xóa tài khoản người dùng

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md) · [Mục lục Access Control](../README.md)

## Tổng quan

**Phạm vi kiểm thử** : Chức năng quản lý người dùng trong môi trường thực hành PortSwigger Web Security Academy. Bằng chứng gồm bốn ảnh trình duyệt và ba trích đoạn phản hồi HTTP từ Burp Suite.

**Kết quả** : Trong phiên kiểm thử không có quyền quản trị, ứng dụng trả về danh sách gồm `wiener` và `carlos`, sau đó xác nhận đã xóa `carlos`. Đối chiếu [danh sách trước khi xóa](#ảnh-5) với [kết quả sau khi xóa](#ảnh-7) cho thấy chỉ còn `wiener`.

## Mô tả lỗ hổng

Quyền xem danh sách và quyền xóa tài khoản cần được kiểm tra riêng tại từng chức năng. Khi truy cập trực tiếp trang quản trị, trình duyệt nhận được thông báo `Access denied`. Tuy nhiên, trong cùng phạm vi kiểm thử, ứng dụng vẫn cung cấp dữ liệu người dùng và xử lý thao tác xóa. Kết quả này xác nhận lỗi **Broken Access Control** ở cả chức năng đọc và chức năng thay đổi dữ liệu.

## Phân tích kỹ thuật và bằng chứng

### Ảnh 1

**Xác định chức năng cần kiểm tra:** Trang chủ hiển thị liên kết **Admin panel** bên cạnh **Home** và **My account**. Tại thời điểm này, chỉ có thể xác nhận giao diện cung cấp liên kết đến khu vực quản trị. Cần đánh giá quyền truy cập dựa trên phản hồi của máy chủ.

![Thanh điều hướng trang chủ có liên kết Admin panel](evidence/AC-05-01-home.webp)

### Ảnh 2

**Ghi nhận phản hồi từ chối:** Khi truy cập trực tiếp `/admin`, trình duyệt chỉ hiển thị `"Access denied"`. Đây là phản hồi dùng để đối chiếu với những yêu cầu tiếp theo. Ảnh trình duyệt không hiển thị mã trạng thái HTTP nên chưa thể xác định máy chủ có trả về `403` hay không.

![Trình duyệt hiển thị Access denied tại đường dẫn quản trị](evidence/AC-05-02-denied.webp)

### Ảnh 3

**Đối chiếu cách xử lý lỗi:** Burp Suite ghi nhận `HTTP/2 404 Not Found` với kiểu nội dung `application/json`. Phản hồi này khác thông báo từ chối ở ảnh 2. Sự khác biệt đặt ra giả thuyết về cách hệ thống định tuyến và kiểm tra quyền. Riêng mã `404` chưa cho biết thành phần nào đã xử lý yêu cầu.

![Trích đoạn phản hồi 404 Not Found trong Burp Suite](evidence/AC-05-03-not-found.png)

### Ảnh 4

**Xác nhận dữ liệu quản trị trong phản hồi:** Thẻ **Render** của Burp Suite hiển thị mục **Users** với hai tài khoản `wiener` và `carlos`. Đây là bằng chứng đầu tiên cho thấy máy chủ đã trả về dữ liệu thuộc phạm vi quản trị. Liên kết **Delete** bên cạnh mỗi tài khoản chưa đủ để kết luận máy chủ sẽ chấp nhận thao tác xóa.

![Burp Suite hiển thị hai tên tài khoản và các liên kết Delete](evidence/AC-05-04-burp-render.png)

### Ảnh 5

**Ghi nhận trạng thái trước khi xóa:** Danh sách trên trình duyệt khớp với nội dung phản hồi ở ảnh 4. Cả `wiener` và `carlos` đều có mặt. Đây là cơ sở để xác định tài khoản nào bị tác động sau thao tác xóa.

![Danh sách trước khi xóa có cả wiener và carlos](evidence/AC-05-05-users.webp)

### Ảnh 6

**Đánh giá phản hồi của yêu cầu xóa:** Burp Suite ghi nhận `HTTP/2 302 Found`. Trường `Location` trỏ về trang quản trị và `Content-Length` bằng `0`. Máy chủ yêu cầu trình duyệt chuyển hướng mà không trả về nội dung xác nhận kết quả. Vì vậy, cần kiểm tra lại trạng thái tài khoản.

![Phản hồi chuyển hướng có phần thân rỗng](evidence/AC-05-06-redirect.png)

### Ảnh 7

**Xác nhận thay đổi dữ liệu:** Ứng dụng hiển thị thông báo `User deleted successfully!`. So với ảnh 5, danh sách chỉ còn `wiener`. Thông báo thành công và việc `carlos` không còn trong danh sách xác nhận ứng dụng đã xử lý thao tác xóa tài khoản này.

![Thông báo xóa thành công và danh sách chỉ còn wiener](evidence/AC-05-07-result.webp)

## Phân tích nguyên nhân

**Điểm kiểm soát không hiệu quả:** Hệ thống từ chối truy cập trực tiếp vào trang quản trị nhưng vẫn cho phép thực hiện hai chức năng được bảo vệ. Quyết định phân quyền đối với đường dẫn bên ngoài chưa bảo đảm rằng người gửi có quyền thực hiện chức năng mà ứng dụng xử lý.

**Giả thuyết kỹ thuật:** Kết quả phù hợp với trường hợp proxy kiểm tra một đường dẫn trong khi ứng dụng xử lý đường dẫn khác. Cần rà soát cách hệ thống tin cậy thông tin định tuyến như `X-Original-URL` và vị trí thực hiện kiểm tra quyền sau khi ứng dụng xác định chức năng đích.

**Cách xác minh:** Đối chiếu đường dẫn tại proxy, chức năng thực tế tại ứng dụng và quyết định phân quyền theo cùng mã yêu cầu. Bộ ảnh hiện có chưa đủ để xác định chính xác quy tắc proxy hoặc đoạn mã gây lỗi.

## Tác động bảo mật

- **Tính bảo mật** : Hai tên tài khoản nội bộ bị lộ trong phạm vi kiểm thử.
- **Tính toàn vẹn** : Ứng dụng cho phép xóa một tài khoản khi người gửi không có quyền quản trị.
- **Khả năng truy cập dịch vụ** : Người dùng bị xóa tài khoản có thể mất quyền truy cập. Chưa có bằng chứng về thời gian gián đoạn, khả năng khôi phục hoặc ảnh hưởng đến tài khoản khác.

## Khuyến nghị khắc phục

| Ưu tiên | Biện pháp | Tiêu chí nghiệm thu |
| --- | --- | --- |
| 1 | Kiểm tra danh tính và quyền tại từng chức năng xem danh sách và xóa tài khoản. Mặc định từ chối khi thiếu quyền. | Khách chưa đăng nhập và người dùng thường không xem được danh sách. Tài khoản chỉ có quyền xem không thể xóa người dùng. |
| 2 | Loại bỏ thông tin ghi đè đường dẫn do máy khách gửi. Chỉ nhận thông tin định tuyến nội bộ từ proxy tin cậy. | Quyết định phân quyền áp dụng cho đúng chức năng ứng dụng thực thi, kể cả khi proxy chuyển đổi đường dẫn. |
| 3 | Ghi nhật ký người thực hiện, đối tượng bị tác động, quyết định cấp quyền và kết quả thao tác. | Sau yêu cầu xóa bị từ chối, tài khoản đích vẫn tồn tại và nhật ký ghi rõ lý do từ chối. |

## Phân tích SOC

Khi điều tra, ưu tiên bản ghi xóa tài khoản thành công trong nhật ký quản trị. Từ mã yêu cầu do hạ tầng tin cậy cấp, đối chiếu các trường sau để xác định quyền và danh tính người thực hiện.

| Nguồn | Trường cần đối chiếu | Mục đích |
| --- | --- | --- |
| Nhật ký quản trị | `action`, `target_id`, `result` | Xác định tài khoản bị tác động và kết quả cuối cùng. |
| Ứng dụng | `actor_id`, `authn_state`, `authz_decision`, `app_route` | Xác định người thực hiện, trạng thái xác thực và quyền đối với chức năng đã xử lý. |
| Proxy hoặc WAF | `request_id`, `src_ip`, `edge_path`, `edge_decision` | Đối chiếu nguồn truy cập và quyết định tại lớp tiếp nhận yêu cầu. |

**Dấu hiệu cần ưu tiên** · Nhật ký ghi nhận thao tác thành công trong khi ứng dụng xác định người gửi chưa đăng nhập hoặc từ chối cấp quyền cho chính thao tác đó. Chênh lệch đường dẫn có thể xuất phát từ cấu hình chuyển tiếp hợp lệ. Việc `wiener` còn trong danh sách không xác định được ai đã xóa `carlos`.

[Truy vấn SPL mẫu](spl/01-request-review.spl) nhóm dữ liệu theo `request_id` và chỉ giữ những nhóm có thao tác `user_list` hoặc `user_delete`. Hai thao tác này có thể mang mã yêu cầu khác nhau. Cần ánh xạ tên index và trường theo log thực tế, đồng thời rà soát riêng sự kiện thiếu mã yêu cầu hoặc thiếu trường thao tác. Truy vấn chưa được chạy trên dữ liệu vận hành.

[OWASP · Kiểm soát truy cập](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [OWASP · Ghi nhật ký](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
