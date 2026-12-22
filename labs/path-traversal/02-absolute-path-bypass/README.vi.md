# PT-02 · Lộ thông tin tài khoản Linux qua chức năng tải ảnh sản phẩm

[English](README.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Bản tóm tắt](summary.vi.md) · [Bằng chứng](#bằng-chứng) · [Phân tích SOC](#phân-tích-soc)

**Dịch vụ tải ảnh trả về các bản ghi tài khoản Linux dù máy chủ khai báo nội dung là ảnh JPEG.** Tôi xác nhận dữ liệu bị lộ khi đối chiếu phần thân phản hồi trong Burp Suite. Một yêu cầu khác gặp lỗi tệp, nhưng chưa đủ thông tin để xác định nguyên nhân lỗi.

| Phạm vi | Chi tiết |
| --- | --- |
| Môi trường | PortSwigger Web Security Academy · Bài thực hành PT-02 |
| Tên gốc | File path traversal, traversal sequences blocked with absolute path bypass |
| Chức năng | Tải ảnh sản phẩm qua `GET /image` |
| Phân loại | [CWE-22 · Path Traversal](https://cwe.mitre.org/data/definitions/22.html) |
| Kết luận | Đã xác nhận lộ thông tin tài khoản cục bộ |
| Khắc phục | Đã đề xuất biện pháp, chưa xác minh kết quả |

## Bằng chứng

Ảnh 2 và 3 được ghi lại trong cùng một phiên lab. Tôi dùng ảnh 1 từ lần thực hành trước để đối chiếu với phản hồi tải ảnh bình thường. Số thứ tự trong bảng dùng để nhận diện từng ảnh qua hai lần thực hành.

| Ảnh | Mã HTTP | Kiểu nội dung khai báo | Số byte¹ | Nội dung thực tế |
| :---: | --- | --- | ---: | --- |
| [1](evidence/PT-02-01-product-image.png) | 200 OK | `image/jpeg` | 146.454 | Dữ liệu ảnh dạng nhị phân có chuỗi Exif |
| [2](evidence/PT-02-02-file-error.png) | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [3](evidence/PT-02-03-response.png) | 200 OK | `image/jpeg` | 2.316 | Bản ghi tài khoản Linux ở dạng văn bản |

¹ Dung lượng lấy từ trường `Content-Length`. Các ảnh công khai đã lược bỏ phần yêu cầu HTTP, cookie phiên, tên máy lab và các bản ghi của người dùng riêng trong lab.

### Ảnh 1 · Ảnh sản phẩm từ lần thực hành trước

Phần thân phản hồi của ảnh `10.jpg` bắt đầu bằng dữ liệu nhị phân. Dòng 6 có chuỗi Exif, phù hợp với kiểu ảnh JPEG được khai báo.

![Burp Suite hiển thị phản hồi 200 OK và chuỗi Exif trong dữ liệu ảnh đối chiếu](evidence/PT-02-01-product-image.png)

### Ảnh 2 · Có thể kết luận gì từ thông báo lỗi?

Burp hiển thị thông báo JSON dài 14 byte. Từ phía trình duyệt, trường hợp thiếu tệp và trường hợp ứng dụng từ chối truy cập có thể cho cùng một thông báo. Tôi xác nhận phản hồi này không chứa dữ liệu tệp. Muốn biết máy chủ đã xử lý yêu cầu theo quy tắc nào, cần đối chiếu thêm nhật ký ứng dụng.

![Phản hồi 400 Bad Request với thông báo JSON No such file](evidence/PT-02-02-file-error.png)

### Ảnh 3 · Căn cứ xác nhận lộ dữ liệu

Máy chủ vẫn khai báo `image/jpeg`. Tuy nhiên, từ dòng 6, mỗi dòng văn bản hiển thị đều có cấu trúc bảy trường của một bản ghi tài khoản Linux. Các trường gồm tên tài khoản, mã người dùng, mã nhóm, thư mục cá nhân và shell đăng nhập. Cấu trúc này phù hợp với nội dung tệp `/etc/passwd`.

![Trong cùng một khung phản hồi, tiêu đề HTTP 200 và image/jpeg nằm ngay trên các dòng dữ liệu tài khoản hệ thống Linux](evidence/PT-02-03-response.png)

Phần thân phản hồi là bằng chứng quyết định. Một ảnh thu nhỏ hợp lệ cũng có thể dài 2.316 byte. Chỉ dựa vào dung lượng và mã thành công thì chưa thể xác định máy chủ đã trả về tài nguyên gì.

## Tác động và nguyên nhân

**Tác động đã xác nhận.** Dịch vụ làm lộ thông tin tài khoản cục bộ. Ký tự `x` trong trường mật khẩu là ký hiệu giữ chỗ. Các ảnh chưa cho thấy mật khẩu dạng rõ bị lộ, tệp bị sửa đổi hoặc máy chủ thực thi lệnh.

**Kiểm soát chưa hiệu quả.** Dịch vụ đã trả về một tệp ngoài kho ảnh sản phẩm. Việc lọc chuỗi trong tên tệp chưa bảo đảm tệp mà máy chủ thực sự mở nằm trong danh mục được phép. Các ảnh chưa cho biết chính xác cách bộ lọc hoạt động hoặc toàn bộ phạm vi quyền đọc của tài khoản dịch vụ.

## Khắc phục và nghiệm thu

Đội phụ trách ứng dụng cần xác minh từng biện pháp trước khi đóng phát hiện này.

| Biện pháp đề xuất | Tiêu chí nghiệm thu |
| --- | --- |
| Nhận mã ảnh và tra cứu tài nguyên trong danh mục do máy chủ quản lý. | Sản phẩm hợp lệ hiển thị đúng ảnh. Mã ngoài danh mục không nhận được nội dung tệp. |
| Nếu dịch vụ phải nhận đường dẫn, từ chối đường dẫn tuyệt đối và kiểm tra vị trí thực của tệp sau khi xử lý liên kết tượng trưng. | Ứng dụng từ chối mọi tài nguyên ngoài thư mục cho phép trước khi đọc tệp. |
| Chỉ cấp quyền đọc những tài nguyên cần thiết cho tài khoản dịch vụ. | Rà soát phân quyền xác nhận dịch vụ ảnh không đọc được các tệp hệ thống ngoài phạm vi. |

## Phân tích SOC

Tôi đề xuất đối chiếu nhật ký truy cập với sự kiện ứng dụng qua mã yêu cầu do máy chủ tạo. Bảng dưới đây mô tả cách xử lý khi có log trên hệ thống thực tế. Các ảnh Burp Suite không chứa những log này.

| Bằng chứng đối chiếu | Hướng xử lý |
| --- | --- |
| HTTP 400, ứng dụng chưa ghi nhận lý do | Chưa kết luận nguyên nhân. Ảnh sản phẩm bị thiếu cũng có thể gây lỗi này. |
| Ứng dụng từ chối trước khi mở tệp và không trả dữ liệu tệp | Ghi nhận truy cập đã bị ngăn chặn, sau đó rà soát các sự kiện liên quan. |
| Dịch vụ đã đọc tệp ngoài danh mục và trả nội dung cho bên yêu cầu | Chuyển cấp điều tra lộ dữ liệu và xác định các tài nguyên khác có thể bị ảnh hưởng. |

Nên ghi loại tài nguyên, quyết định cấp quyền, lý do và kết quả trả dữ liệu. Loại bỏ thông tin phiên và nội dung tệp khỏi nhật ký thông thường.

## Tài liệu tham khảo

- [PortSwigger · Phòng ngừa Path Traversal](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack)
- [MITRE · CWE-22](https://cwe.mitre.org/data/definitions/22.html)
