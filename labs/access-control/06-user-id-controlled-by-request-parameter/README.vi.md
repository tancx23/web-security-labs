# AC-06 · Lỗi IDOR làm lộ API key của người dùng khác

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md) · [Mục lục Access Control](../README.md)

## Tổng quan

**Phát hiện** · Trong phiên đăng nhập của `wiener`, chức năng **My Account** trả về hồ sơ và API key của `carlos`. Hai request ghi nhận trong Burp Suite có cùng cookie phiên, trong khi hai response hiển thị dữ liệu của hai tài khoản khác nhau.

**Phạm vi** · Chức năng xem hồ sơ cá nhân trong môi trường thực hành PortSwigger Web Security Academy. Bản công khai giữ các phần ảnh cần để đối chiếu username và lược bỏ cookie, email cùng giá trị API key. Nhận định về phiên và khóa dựa trên bốn ảnh gốc.

## Mô tả lỗ hổng

Ứng dụng sử dụng tham số `id` trong request để xác định hồ sơ cần đọc. Với chức năng xem hồ sơ cá nhân, máy chủ phải kiểm tra tài khoản đang đăng nhập có quyền đọc hồ sơ đó hay không. Kết quả cho thấy kiểm tra này không ngăn được truy cập chéo giữa hai người dùng cùng cấp quyền. Đây là lỗi **Insecure Direct Object Reference (IDOR)**, một dạng lỗi phân quyền theo chiều ngang.

## Phân tích kỹ thuật và bằng chứng

### Xác định tài khoản đang đăng nhập

Trang **My Account** hiển thị username `wiener`. Trong bản gốc, trang còn hiển thị đầy đủ API key của chính tài khoản này. Đây là dữ liệu đối chiếu để xác định hồ sơ mà phiên hiện tại được phép xem.

![Trang My Account của wiener trên trình duyệt](evidence/AC-06-profile.png)

### Đối chiếu response của chính chủ

Trong Burp Suite, định danh hồ sơ trong request đầu tiên khớp với username `wiener` ở thẻ **Render**. API key trong response cũng khớp với khóa trên trình duyệt. Kết quả này xác nhận ứng dụng trả về đúng hồ sơ trong trường hợp truy cập của chính chủ.

![Nội dung response hiển thị hồ sơ wiener trong Burp Suite](evidence/AC-06-own-account.png)

### Xác nhận dữ liệu của tài khoản khác

Cookie phiên trong hai request gốc giữ nguyên. Tuy nhiên, response tiếp theo hiển thị `Your username is: carlos` và một API key khác với khóa của `wiener`. Cả username lẫn giá trị khóa đều khác, cho thấy dữ liệu của hồ sơ thứ hai đã được trả về trong phiên ban đầu.

![Nội dung response hiển thị username carlos trong Burp Suite](evidence/AC-06-other-account.png)

### Kiểm tra lại danh tính trên trình duyệt

Ở lần ghi nhận cuối, trang **My Account** vẫn hiển thị `wiener`. Khi đối chiếu với hai response trên, bằng chứng xác nhận việc đọc dữ liệu ngoài phạm vi được phép. Chưa có dấu hiệu cho thấy người kiểm thử đã đăng nhập với danh tính `carlos` hoặc thay đổi quyền của tài khoản.

![Trang tài khoản cuối phiên vẫn hiển thị wiener](evidence/AC-06-final-view.png)

## Phân tích nguyên nhân

**Authentication** xác định người gửi request. **Authorization** quyết định người đó có được đọc hồ sơ cụ thể hay không. Ở đây, ứng dụng trả về đối tượng thuộc người dùng khác trong khi phiên vẫn giữ nguyên. Điểm kiểm soát quyền ở cấp đối tượng đã không bảo vệ được dữ liệu hồ sơ.

Việc đưa toàn bộ API key vào response của trang hồ sơ làm tăng tác động của lỗi. Để xác định chính xác vị trí cần sửa, cần rà soát điều kiện truy vấn hồ sơ, chính sách cấp quyền đọc và danh sách trường được đưa vào response.

## Tác động bảo mật

**Đã xác nhận** · Phiên của `wiener` đọc được username và API key của `carlos`. Phạm vi bằng chứng giới hạn ở một hồ sơ khác.

**Chưa xác nhận** · Chưa có log cho thấy khóa đã được sử dụng, dữ liệu bị sửa hoặc tài khoản bị chiếm quyền. Tác động tiếp theo phụ thuộc vào hiệu lực và phạm vi quyền của khóa.

## Khuyến nghị khắc phục

| Hạng mục | Biện pháp | Tiêu chí nghiệm thu |
| --- | --- | --- |
| Quyền đọc hồ sơ | Với **My Account**, xác định chủ hồ sơ từ phiên đã xác thực. Kiểm tra quyền ở cấp đối tượng đối với mọi trường hợp đọc thay người khác. | Chính chủ xem được hồ sơ. Người không có quyền không nhận được dữ liệu của tài khoản khác trong response body. |
| Bảo vệ API key | Loại giá trị khóa đầy đủ khỏi response hồ sơ thông thường. Chỉ hiển thị mã tham chiếu hoặc giá trị đã che khi cần. | Response không chứa khóa đầy đủ, kể cả trong dữ liệu ẩn của giao diện. |
| Xử lý khóa bị lộ | Trên hệ thống vận hành, thu hồi và cấp lại khóa bị lộ, sau đó rà soát lịch sử sử dụng theo mã khóa. | Khóa cũ hết hiệu lực và các sự kiện sử dụng trong khoảng thời gian ảnh hưởng đã được kiểm tra. |

## Phân tích SOC

[Truy vấn SPL mẫu](spl/profile-access-review.spl) đối chiếu `actor_id` lấy từ phiên đã xác thực với `owner_id` của hồ sơ **thực sự trả về**. Hai trường phải dùng cùng hệ định danh. Nếu chỉ có tham số `id` do máy khách gửi, chưa thể kết luận dữ liệu đã bị lộ.

Ưu tiên các lượt đọc thành công có chủ hồ sơ khác người thực hiện. Dùng `request_id` để đối chiếu quyết định cấp quyền và loại trừ trường hợp hỗ trợ khách hàng hoặc ủy quyền hợp lệ. Trường `api_key_in_response` chỉ ghi nhận có hay không dữ liệu khóa. Không ghi giá trị khóa hoặc cookie vào log.

Nếu xác nhận có lộ khóa, đối chiếu mã khóa với nhật ký API để đánh giá việc sử dụng sau thời điểm lộ. Truy vấn dùng tên index và trường minh họa, chưa chạy trên dữ liệu vận hành.

[OWASP · Phòng tránh IDOR](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) · [OWASP · Quản lý thông tin bí mật](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
