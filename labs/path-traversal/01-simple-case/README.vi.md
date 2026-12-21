# Lab 01 · Lỗi Path Traversal trong chức năng tải ảnh sản phẩm

[English](README.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Bản tóm tắt](summary.vi.md) · [Bằng chứng](#bằng-chứng) · [Phân tích SOC](#phân-tích-soc)

**Dịch vụ tải ảnh sản phẩm trả về dữ liệu tài khoản Linux từ tệp `/etc/passwd` nhưng vẫn khai báo nội dung là ảnh JPEG.** Khi đối chiếu bốn phản hồi trong Burp Suite, tôi thấy ảnh sản phẩm hợp lệ và tệp hệ thống có cùng mã HTTP và kiểu nội dung. Phần thân phản hồi cho thấy dữ liệu nào thực sự được trả về.

| Phạm vi | Chi tiết |
| --- | --- |
| Môi trường | Bài thực hành [File path traversal, simple case](https://portswigger.net/web-security/file-path-traversal/lab-simple) trên PortSwigger Web Security Academy |
| Chức năng | Tải ảnh sản phẩm qua `GET /image`, tham số `filename` |
| Phân loại | [CWE-22 · Path Traversal](https://cwe.mitre.org/data/definitions/22.html) |
| Bằng chứng | Bốn ảnh chụp từ Proxy HTTP history và Repeater trong Burp Suite |
| Trạng thái | Đã xác nhận lộ dữ liệu trong lab. Chưa xác minh kết quả khắc phục. |

## Bằng chứng

Dịch vụ chỉ được phép trả về ảnh trong danh mục sản phẩm. Ảnh 1 ghi nhận một phản hồi hợp lệ. Ảnh 4 cho thấy dịch vụ đã trả về dữ liệu ngoài danh mục.

| Ảnh | Mã HTTP | Kiểu nội dung khai báo | Content-Length (byte) | Nội dung thực tế |
| :---: | --- | --- | ---: | --- |
| [1](evidence/PT-01-01-product-image.png) | 200 OK | `image/jpeg` | 166.515 | Dữ liệu nhị phân của ảnh sản phẩm `9.jpg` |
| [2](evidence/PT-01-02-file-error.png) | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [3](evidence/PT-01-03-file-error.png) | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [4](evidence/PT-01-04-response.png) | 200 OK | `image/jpeg` | 2.316 | Các bản ghi tài khoản Linux ở dạng văn bản |

### Ảnh 1 · Phản hồi tải ảnh hợp lệ

Sau phần tiêu đề HTTP là dữ liệu nhị phân của ảnh JPEG. Bảng trên sử dụng giá trị 166.515 byte từ trường `Content-Length`. Cột `Length` trong lịch sử HTTP của Burp hiển thị riêng giá trị 166.611.

![Phản hồi trong Burp Proxy có mã 200, kiểu image/jpeg, Content-Length 166515 và dữ liệu nhị phân](evidence/PT-01-01-product-image.png)

### Ảnh 2 và 3 · Thông báo không tìm thấy tệp

Cả hai phản hồi đều chứa cùng một thông báo lỗi JSON dài 14 byte. Hai yêu cầu này đã thất bại, nhưng chưa đủ dữ liệu để kết luận ứng dụng có kiểm tra giới hạn thư mục khi đọc tệp hay không.

| Ảnh 2 | Ảnh 3 |
| --- | --- |
| ![Ảnh 2 hiển thị mã 400 và thông báo No such file](evidence/PT-01-02-file-error.png) | ![Ảnh 3 hiển thị mã 400 và thông báo No such file](evidence/PT-01-03-file-error.png) |

### Ảnh 4 · Dữ liệu tài khoản trong phản hồi mang nhãn JPEG

Máy chủ vẫn trả mã `200 OK` và khai báo `image/jpeg`. Một ảnh thu nhỏ hợp lệ cũng có thể có kích thước 2.316 byte, nên riêng dung lượng chưa đủ để xác định sự cố.

![Ảnh 4 trong Burp Repeater. Phản hồi khai báo ảnh JPEG nhưng phần thân chứa các dòng văn bản về tài khoản hệ thống.](evidence/PT-01-04-response.png)

**Căn cứ xác nhận lộ dữ liệu.** Ngay bên dưới tiêu đề HTTP, từ dòng 6, phần thân phản hồi hiển thị các bản ghi văn bản có bảy trường phân cách bằng dấu hai chấm. Mỗi dòng gồm tên tài khoản, ký hiệu giữ chỗ cho mật khẩu, UID, GID, mô tả, thư mục cá nhân và shell đăng nhập. Cấu trúc này phù hợp với nội dung tệp `/etc/passwd`.

> Bốn hình được trích từ phần Response trong Burp Suite. Ảnh 4 chỉ hiển thị các bản ghi hệ thống mặc định. Phần yêu cầu, cookie phiên, tên máy lab và các bản ghi của người dùng riêng trong lab đã được lược bỏ.

## Tác động và nguyên nhân

**Tác động đã xác nhận.** Dịch vụ làm lộ tên tài khoản cục bộ, mã định danh, thư mục cá nhân và shell đăng nhập. Trường mật khẩu chỉ chứa ký hiệu giữ chỗ. Bốn ảnh chưa cho thấy mật khẩu dạng rõ bị lộ, tệp bị sửa đổi hoặc lệnh được thực thi trên máy chủ.

**Nguyên nhân dự kiến.** Ứng dụng chưa giới hạn được tệp trả về trong phạm vi thư mục ảnh. Do chưa có mã nguồn và nhật ký máy chủ, tôi chưa thể xác định chính xác cách ứng dụng xử lý đường dẫn hoặc phạm vi quyền đọc của tài khoản dịch vụ.

## Khắc phục và nghiệm thu

Các tiêu chí dưới đây dành cho đội vận hành ứng dụng. Tất cả đều đang chờ xác minh.

| Biện pháp đề xuất | Tiêu chí nghiệm thu |
| --- | --- |
| Ánh xạ mã ảnh tới danh mục được phép trên máy chủ và kiểm tra quyền trước khi mở tệp. | Yêu cầu hợp lệ trả đúng ảnh sản phẩm. Yêu cầu ngoài danh mục không nhận được nội dung tệp. |
| Nếu cần nhận tên tệp, xác định đường dẫn thực sau khi xử lý liên kết tượng trưng và dùng API hệ thống tệp để kiểm tra phạm vi thư mục. | Kết quả kiểm thử ứng dụng xác nhận tài nguyên ngoài thư mục cho phép bị từ chối trước khi đọc. |
| Giới hạn quyền đọc của tài khoản dịch vụ theo nhu cầu tải ảnh. | Kết quả rà soát phân quyền xác nhận dịch vụ không đọc được tệp ngoài phạm vi cần thiết. |
| Ghi nhận quyết định cấp quyền và loại bỏ dữ liệu nhạy cảm khỏi nhật ký. | SOC có thể đối chiếu một yêu cầu bị từ chối qua mã yêu cầu. Nhật ký không chứa giá trị phiên hay toàn bộ nội dung phản hồi. |

## Phân tích SOC

Nếu chỉ dựa vào `200 OK` và `image/jpeg`, quy tắc giám sát sẽ phân loại ảnh 1 và ảnh 4 giống nhau. SOC cần thêm thông tin về **tài nguyên mà ứng dụng thực sự trả về**.

Tôi đề xuất dùng mã yêu cầu do máy chủ tạo để đối chiếu nhật ký truy cập với sự kiện ứng dụng. Ứng dụng nên ghi loại tài nguyên, kết quả kiểm tra quyền và trạng thái trả dữ liệu tệp. Bốn ảnh hiện có chưa cung cấp các trường này.

| Bằng chứng sau khi đối chiếu | Hướng xử lý của SOC |
| --- | --- |
| Ảnh thuộc danh mục, quyền truy cập hợp lệ và nội dung trả về đúng là ảnh | Phù hợp với hoạt động bình thường, kể cả khi ảnh có dung lượng nhỏ. |
| Ứng dụng từ chối trước khi đọc và không trả nội dung tệp | Ghi nhận yêu cầu bị từ chối. Rà soát sự kiện liên quan trước khi chuyển cấp. |
| Dịch vụ đã đọc và trả nội dung tài nguyên ngoài danh mục ảnh | Chuyển cấp điều tra dấu hiệu lộ dữ liệu và xác định phạm vi tài nguyên bị ảnh hưởng. |
| Chỉ có mã HTTP, kiểu nội dung và số byte | Giữ trạng thái chưa xác minh cho đến khi có thêm bằng chứng từ ứng dụng. |

## Tài liệu tham khảo

- [PortSwigger · Phòng ngừa Path Traversal](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack)
- [MITRE · CWE-22](https://cwe.mitre.org/data/definitions/22.html)
