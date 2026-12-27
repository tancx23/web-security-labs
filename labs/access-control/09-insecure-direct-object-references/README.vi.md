# AC-09 · Lộ mật khẩu qua bản ghi Live Chat (IDOR)

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md) · [Access Control](../README.md) · [Trang chính](../../../README.vi.md)

**PortSwigger Web Security Academy** · Apprentice · Lỗi phân quyền theo đối tượng (IDOR) · Burp Suite

## Tóm tắt phát hiện

Chức năng **View transcript** cho phép tải nội dung cuộc trò chuyện dưới dạng tệp văn bản. Trong cùng một phiên, máy chủ trả về cả cuộc trò chuyện vừa tạo và một bản ghi của người khác chứa **mật khẩu của tài khoản `carlos` ở dạng rõ**.

## Phân tích kỹ thuật và bằng chứng

### 01 · Xuất nội dung Live Chat

Sau khi gửi tin nhắn `hello` trong **Live Chat**, người dùng chọn **View transcript** để tải nội dung hội thoại. Trong HTTP history của Burp Suite, hai lần xuất bản ghi liên tiếp tạo ra hai tệp có tên `2.txt` và `3.txt`.

![Xuất nội dung Live Chat](evidence/AC-09-01-http-history.png)

*Ảnh 1. Các dòng 811–816 cho thấy tên tệp tăng từ 2.txt lên 3.txt qua hai lần xuất.*

### 02 · Đối chiếu nội dung tệp 2.txt

Với tệp `2.txt`, máy chủ trả về `200 OK`. Phần body chứa dòng `You: hello`, trùng với tin nhắn vừa gửi. Chi tiết này xác nhận bản ghi thuộc cuộc trò chuyện của phiên hiện tại.

![Đối chiếu nội dung tệp 2.txt](evidence/AC-09-02-session-transcript.png)

*Ảnh 2. Response của 2.txt có kiểu text/plain và Content-Length bằng 120 byte.*

### 03 · Tệp 1.txt làm lộ mật khẩu

Trong cùng phiên, máy chủ cũng trả về `200 OK` cho tệp `1.txt`. Thay vì tin nhắn `hello`, phần body chứa cuộc trò chuyện của người khác với nhân viên hỗ trợ. Tại dòng 12, người dùng đã gửi mật khẩu ở dạng rõ.

![Tệp 1.txt làm lộ mật khẩu](evidence/AC-09-03-private-transcript.png)

*Ảnh 3. Response của 1.txt dài 520 byte và chứa nội dung hội thoại ngoài phạm vi được phép đọc.*

### 04 · Tài khoản được kiểm tra

Form đăng nhập hiển thị username `carlos`, tài khoản được nêu trong mục tiêu của lab. Ở thời điểm này, trình duyệt chưa hiển thị kết quả xác thực.

![Tài khoản được kiểm tra](evidence/AC-09-04-login.png)

*Ảnh 4. Trường Username trên form đăng nhập hiển thị carlos.*

### 05 · Xác nhận tác động đối với tài khoản carlos

Sau khi đăng nhập, trang **My Account** hiển thị `Your username is: carlos`. Đồng thời, PortSwigger chuyển trạng thái lab sang **Solved**, xác nhận quyền truy cập vào tài khoản này.

![Xác nhận tác động đối với tài khoản carlos](evidence/AC-09-05-lab-result.png)

*Ảnh 5. Trang tài khoản và trạng thái hoàn thành lab.*

## Nguyên nhân và tác động

Hai lần xuất liên tiếp tạo ra `2.txt` và `3.txt`, cho thấy tên tệp có thể dự đoán được. Dù tên tệp được đặt theo quy luật nào, máy chủ vẫn phải xác minh quyền đọc trước khi trả dữ liệu.

**Lỗi IDOR nằm ở việc máy chủ trả về nội dung `1.txt` cho phiên không có quyền đọc bản ghi đó.** Cả hai response đều có mã `200 OK`. Nội dung hội thoại và quyền của phiên đối với từng bản ghi mới là căn cứ xác định truy cập trái phép.

Trong lab, lỗi phân quyền làm lộ lịch sử trò chuyện và mật khẩu của `carlos`. Trang My Account xác nhận tác động đã vượt ra ngoài việc đọc bản ghi và ảnh hưởng trực tiếp đến tài khoản.

## Khắc phục và tiêu chí nghiệm thu

- Kiểm tra quyền đọc trên server cho từng bản ghi trước khi trả dữ liệu. Với khách chưa đăng nhập, ràng buộc bản ghi với phiên đã tạo cuộc trò chuyện.
- Lưu tệp trong vùng riêng tư và áp dụng cùng chính sách phân quyền cho mọi đường dẫn tải tệp. Từ chối mặc định nếu không xác định được quyền.
- Không yêu cầu người dùng cung cấp mật khẩu qua chat. Chuyển yêu cầu hỗ trợ tài khoản sang quy trình đặt lại mật khẩu và xử lý các thông tin xác thực đã bị lộ.

| Trường hợp | Kết quả mong đợi sau khi sửa |
| --- | --- |
| Chủ sở hữu có phiên hợp lệ | Chỉ nhận đúng bản ghi được phép đọc. |
| Người dùng khác không được cấp quyền | Không nhận được nội dung bản ghi, kể cả một phần. |
| Phiên khách hết hạn hoặc không xác định được chủ sở hữu | Từ chối truy cập và ghi nhận quyết định phân quyền. |

## Phân tích SOC

[Splunk SPL](spl/transcript-access-review.spl) · [Microsoft Sentinel KQL](kql/transcript-access-review.kql)

Hai truy vấn mẫu sử dụng audit log ứng dụng từ `app_audit` hoặc `AppAudit`. Cần ánh xạ tên trường theo log thực tế. `content_delivered=true` có nghĩa là ứng dụng đã trả nội dung bản ghi. Mã người yêu cầu và mã chủ sở hữu phải dùng cùng hệ định danh.

Ưu tiên điều tra **delivered_after_denial** và **cross_account**. Với **missing_identity** hoặc **verify_delegation**, đối chiếu chủ sở hữu bản ghi và quyền được ủy quyền tại thời điểm phát sinh. Dùng request ID và thời gian để đối chiếu với log authentication. Không đưa mật khẩu, giá trị cookie hay nội dung chat vào SIEM.

## Tài liệu tham khảo

[OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [OWASP Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
