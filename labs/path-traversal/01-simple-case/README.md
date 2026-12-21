# File path traversal, simple case

[Danh sách báo cáo](../../../README.md) · [Path Traversal](../README.md) · [English](README.en.md) · [PortSwigger Web Security Academy](https://portswigger.net/web-security/file-path-traversal/lab-simple) · [CWE-22](https://cwe.mitre.org/data/definitions/22.html) · Báo cáo phân tích

**Chức năng tải ảnh sản phẩm đã trả về nội dung tệp hệ thống `/etc/passwd` trong môi trường lab.** Phản hồi vẫn mang nhãn `image/jpeg`. Dấu hiệu xác nhận sự cố nằm ở phần nội dung, nơi xuất hiện các bản ghi tài khoản Linux.

## Bằng chứng từ Burp Suite

Bốn ảnh chụp ghi lại phản hồi của `GET /image` với các giá trị khác nhau của tham số `filename`. Bảng dưới đây đối chiếu dữ liệu theo thứ tự ảnh. Cột dung lượng lấy từ trường `Content-Length`.

| Ảnh | HTTP | Kiểu nội dung khai báo | Số byte | Nội dung quan sát được |
| --- | --- | --- | ---: | --- |
| 1 | 200 OK | `image/jpeg` | 166 515 | Dữ liệu nhị phân của ảnh sản phẩm `9.jpg` |
| 2 | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| 3 | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| 4 | 200 OK | `image/jpeg` | 2 316 | Văn bản chứa thông tin tài khoản hệ thống |

**Điểm đáng chú ý ở ảnh 4.** Các dòng văn bản có cùng cấu trúc, gồm tên tài khoản, trường mật khẩu, UID, GID, mô tả, thư mục cá nhân và shell. Cấu trúc này phù hợp với tệp `/etc/passwd`. Hai phản hồi lỗi chỉ cho biết từng yêu cầu tương ứng đã thất bại. Chúng chưa đủ để kết luận ứng dụng giới hạn được phạm vi đọc tệp.

## Tác động và phạm vi

Ứng dụng đã để lộ tên tài khoản, mã định danh, đường dẫn thư mục cá nhân và shell đăng nhập trong lab. Ký hiệu `x` ở trường mật khẩu không phải mật khẩu của tài khoản. Bốn ảnh chưa cho thấy mật khẩu bị lộ, tệp bị sửa đổi hay có lệnh được thực thi trên máy chủ.

Kết quả phù hợp với lỗi giới hạn đường dẫn khi ứng dụng chọn tệp để trả về. Cần xem mã nguồn để xác định cách ứng dụng xử lý tên tệp và vị trí thiếu kiểm soát.

## Khắc phục

1. **Ánh xạ mã ảnh ở máy chủ.** Chỉ nhận mã ảnh có trong danh mục sản phẩm. Máy chủ tra cứu tệp tương ứng và kiểm tra quyền truy cập trước khi đọc.
2. **Giới hạn thư mục được phép đọc.** Nếu cần giữ tham số tên tệp, chỉ chấp nhận tên hợp lệ trong danh mục. Xác định đường dẫn thực sau khi xử lý liên kết tượng trưng và kiểm tra tệp thuộc thư mục ảnh bằng API đường dẫn của hệ điều hành.
3. **Giảm quyền của dịch vụ ảnh.** Cô lập kho ảnh và chỉ cấp quyền đọc các tài nguyên cần thiết. Khi từ chối yêu cầu, trả về thông báo chung và ghi lý do vào nhật ký nội bộ.

## Tiêu chí nghiệm thu

- [ ] Ảnh hợp lệ hiển thị đúng sản phẩm và bộ giải mã ảnh đọc được nội dung trả về.
- [ ] Tài nguyên ngoài danh mục hoặc ngoài thư mục cho phép bị từ chối trước khi dịch vụ đọc tệp. Phản hồi không chứa dữ liệu tệp hay đường dẫn nội bộ.
- [ ] Nhật ký ghi nhận mã yêu cầu và lý do từ chối, đồng thời loại bỏ cookie phiên.

## Ghi chú cho SOC

Ảnh 1 và ảnh 4 có cùng mã HTTP và cùng kiểu nội dung. Nếu nhật ký truy cập chỉ lưu hai trường này, SOC khó phân biệt hai phản hồi. Nên ghi thêm mã tài nguyên, kết quả kiểm tra quyền và mã yêu cầu để đối chiếu với nhật ký ứng dụng. Chênh lệch dung lượng chỉ là dấu hiệu hỗ trợ vì kích thước ảnh có thể thay đổi.

---

Báo cáo dựa trên bốn ảnh chụp do người thực hành cung cấp. Bản công khai lược bỏ cookie phiên, địa chỉ máy lab, chuỗi truy vấn và danh sách tài khoản.

**Tài liệu tham khảo** · [PortSwigger – Phòng ngừa path traversal](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack) · [MITRE – CWE-22](https://cwe.mitre.org/data/definitions/22.html)
