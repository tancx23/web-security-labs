# PT-02 · Lộ thông tin tài khoản Linux qua chức năng tải ảnh sản phẩm

[English](README.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Bản tóm tắt](summary.vi.md) · [Bằng chứng](#bằng-chứng) · [Phân tích SOC](#phân-tích-soc)

Chức năng tải ảnh sản phẩm trả về nội dung tệp `/etc/passwd` trên máy chủ Linux. Dù máy chủ khai báo `Content-Type: image/jpeg`, body phản hồi lại chứa thông tin tài khoản cục bộ.

| Phạm vi | Chi tiết |
| --- | --- |
| Môi trường | PortSwigger Web Security Academy · Bài thực hành PT-02 |
| Tên lab trên PortSwigger | File path traversal, traversal sequences blocked with absolute path bypass |
| Chức năng | Tải ảnh sản phẩm qua `GET /image` |
| Chủ đề trên PortSwigger | Path Traversal |
| Dạng lỗi trong lab | File path traversal với đường dẫn tuyệt đối |
| Đối chiếu MITRE CWE | [CWE-36 · Absolute Path Traversal](https://cwe.mitre.org/data/definitions/36.html) thuộc nhóm [CWE-22 · Path Traversal](https://cwe.mitre.org/data/definitions/22.html) |
| Kết luận | Đã xác nhận lộ thông tin tài khoản cục bộ |
| Khắc phục | Đã đề xuất biện pháp, chưa xác minh kết quả |

## Bằng chứng

| Ảnh | Mã HTTP | Content-Type | Content-Length (byte) | Body phản hồi |
| :---: | --- | --- | ---: | --- |
| [1](evidence/PT-02-01-product-image.png) | 200 OK | `image/jpeg` | 146.454 | Dữ liệu ảnh dạng nhị phân có chuỗi Exif |
| [2](evidence/PT-02-02-file-error.png) | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [3](evidence/PT-02-03-response.png) | 200 OK | `image/jpeg` | 2.316 | Bản ghi tài khoản Linux ở dạng văn bản |

### Ảnh 1 · Phản hồi khi tải ảnh sản phẩm

Khi tải ảnh sản phẩm `10.jpg`, ứng dụng trả về `200 OK` và khai báo `Content-Type: image/jpeg`. Ở dòng 6, body phản hồi chứa dữ liệu nhị phân và chuỗi `Exif`, phù hợp với định dạng JPEG. Đây là mẫu đối chiếu cho ảnh 3.

![Burp Suite hiển thị phản hồi 200 OK và chuỗi Exif trong dữ liệu ảnh đối chiếu](evidence/PT-02-01-product-image.png)

### Ảnh 2 · Lỗi 400 khi kiểm tra đường dẫn tương đối

Với đường dẫn tương đối, ứng dụng trả về `400 Bad Request`. Body phản hồi chỉ chứa thông báo `"No such file"`.

Theo mô tả của lab, ứng dụng chặn các tham chiếu đến thư mục cha. Đây là một nguyên nhân có thể dẫn đến lỗi trên. Riêng thông báo `"No such file"` chưa đủ để xác định ứng dụng đã chặn yêu cầu hay máy chủ không tìm thấy tệp.

![Phản hồi 400 Bad Request với thông báo JSON No such file](evidence/PT-02-02-file-error.png)

### Ảnh 3 · Chức năng tải ảnh làm lộ nội dung tệp `/etc/passwd`

Trong bài lab **Path Traversal** của PortSwigger, lỗi xử lý đường dẫn tuyệt đối cho phép đọc tệp `/etc/passwd` trên máy chủ Linux qua chức năng tải ảnh sản phẩm.

Ảnh 1 và ảnh 3 đều ghi nhận `200 OK` và `Content-Type: image/jpeg`. Điểm khác biệt nằm ở body phản hồi. Từ dòng 6 của ảnh 3, mỗi bản ghi có bảy trường phân cách bằng dấu hai chấm. Tên tài khoản, UID, GID, thư mục cá nhân và shell đăng nhập là những trường đặc trưng của tệp `/etc/passwd`.

![Trong cùng một khung phản hồi, tiêu đề HTTP 200 và image/jpeg nằm ngay trên các dòng dữ liệu tài khoản hệ thống Linux](evidence/PT-02-03-response.png)

## Tác động và nguyên nhân

**Tác động.** Ứng dụng đã làm lộ thông tin tài khoản cục bộ trên máy chủ Linux. Ký tự `x` ở trường mật khẩu là ký hiệu giữ chỗ. Chưa có bằng chứng cho thấy mật khẩu dạng rõ bị lộ, tệp bị sửa đổi hoặc lệnh được thực thi.

**Nguyên nhân.** Ứng dụng đã cho phép dịch vụ tải ảnh đọc tệp nằm ngoài thư mục được phép. Việc kiểm tra chuỗi ký tự đầu vào chỉ xử lý một số dạng đường dẫn. Để bảo đảm quyền truy cập, ứng dụng cần kiểm tra cả vị trí thực của tệp trước khi đọc.

## Khắc phục và nghiệm thu

Ba biện pháp dưới đây cần được kiểm chứng sau khi triển khai.

| Biện pháp đề xuất | Tiêu chí nghiệm thu |
| --- | --- |
| Nhận mã ảnh và tra cứu tài nguyên trong danh mục do máy chủ quản lý. | Sản phẩm hợp lệ hiển thị đúng ảnh. Mã ngoài danh mục không nhận được nội dung tệp. |
| Nếu dịch vụ phải nhận đường dẫn, từ chối đường dẫn tuyệt đối và kiểm tra vị trí thực của tệp sau khi xử lý liên kết tượng trưng. | Ứng dụng từ chối mọi tài nguyên ngoài thư mục cho phép trước khi đọc tệp. |
| Chỉ cấp quyền đọc những tài nguyên cần thiết cho tài khoản dịch vụ. | Rà soát phân quyền xác nhận dịch vụ ảnh không đọc được các tệp hệ thống ngoài phạm vi. |

## Phân tích SOC

Mã HTTP và `Content-Type` trong access log giống nhau ở ảnh 1 và ảnh 3. Để xác định tài nguyên mà dịch vụ đã trả về, SOC cần đối chiếu access log với log ứng dụng theo `request_id`.

| Bằng chứng đối chiếu | Hướng xử lý |
| --- | --- |
| HTTP 400, ứng dụng chưa ghi nhận lý do | Chưa kết luận nguyên nhân. Ảnh sản phẩm bị thiếu cũng có thể gây lỗi này. |
| Ứng dụng từ chối trước khi mở tệp và không trả dữ liệu tệp | Ghi nhận truy cập đã bị ngăn chặn, sau đó rà soát các sự kiện liên quan. |
| Dịch vụ đã đọc tệp ngoài danh mục và trả nội dung cho bên yêu cầu | Chuyển cấp điều tra lộ dữ liệu và xác định các tài nguyên khác có thể bị ảnh hưởng. |

Log ứng dụng nên ghi loại tài nguyên, quyết định cấp quyền, lý do và trạng thái trả dữ liệu. Cần loại bỏ giá trị cookie phiên và nội dung tệp khỏi log giám sát.

## Tài liệu tham khảo

- [PortSwigger · Phòng ngừa Path Traversal](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack)
- [MITRE · CWE-36 – Absolute Path Traversal](https://cwe.mitre.org/data/definitions/36.html)
- [MITRE · CWE-22](https://cwe.mitre.org/data/definitions/22.html)
