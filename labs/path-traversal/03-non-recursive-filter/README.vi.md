# PT-03 · Lộ thông tin tài khoản Linux dù ứng dụng đã lọc tên tệp

[English](README.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Tóm tắt](summary.vi.md) · [Bằng chứng](#bằng-chứng) · [Phân tích SOC](#phân-tích-soc)

Hai phản hồi từ chức năng tải ảnh sản phẩm cùng có mã `200 OK` và khai báo `image/jpeg`. Ở ảnh 3, body phản hồi chứa dữ liệu JPEG. Ở ảnh 6, body phản hồi chứa các bản ghi tài khoản từ tệp `/etc/passwd` trên máy chủ Linux. **Nội dung trả về xác nhận ứng dụng đã làm lộ dữ liệu ngoài thư mục ảnh.**

| Phạm vi | Chi tiết |
| --- | --- |
| Bài thực hành | File path traversal, traversal sequences stripped non-recursively |
| Chủ đề và cấp độ | PortSwigger Web Security Academy · Path Traversal · Practitioner |
| Chức năng | Tải ảnh sản phẩm qua `GET /image` |
| Cơ chế theo mô tả lab | Ứng dụng lọc chuỗi trong tên tệp một lần, không kiểm tra lại kết quả sau khi lọc. |
| Đối chiếu MITRE CWE | [CWE-22 · Không giới hạn đúng đường dẫn trong thư mục cho phép](https://cwe.mitre.org/data/definitions/22.html) |
| Phạm vi xác nhận | Đã ghi nhận lộ dữ liệu trong lab. Chưa có kết quả kiểm chứng sau khắc phục. |

## Bằng chứng

### Ảnh 1 : Tệp ảnh của sản phẩm Hologram Stand In

Trong HTML, thẻ `img` phía trên tên sản phẩm tham chiếu đến `12.jpg` qua chức năng `/image`. Thẻ bên dưới dùng tệp `rating1.png` để hiển thị đánh giá. Vì vậy, `12.jpg` là ảnh sản phẩm dùng để đối chiếu các phản hồi trong bài.

![Thẻ ảnh 12.jpg phía trên tên sản phẩm và ảnh đánh giá phía dưới](evidence/PT-03-01-product-html.png)

### Ảnh 2 : Cấu trúc tài nguyên trong DevTools

Trong mục **Sources**, các ảnh sản phẩm cùng dùng đường dẫn URL `/image` và được phân biệt bằng giá trị `filename`. Mục `12.jpg` trùng với tên ảnh trong HTML. Danh sách này thể hiện cách trình duyệt truy cập tài nguyên. Từ đó chưa thể suy ra vị trí lưu tệp trên máy chủ.

![DevTools hiển thị 12.jpg cùng các tài nguyên ảnh khác](evidence/PT-03-02-browser-resources.png)

### Ảnh 3 : Phản hồi khi tải ảnh hợp lệ

Ứng dụng trả về `200 OK` với `Content-Type: image/jpeg` và `Content-Length: 236166`. Ở dòng 6, body phản hồi chứa dữ liệu nhị phân và chuỗi `Exif`, phù hợp với định dạng JPEG đã khai báo.

![Burp Suite hiển thị phản hồi thông thường của ảnh 12.jpg](evidence/PT-03-03-product-image.png)

### Ảnh 4 : Đường dẫn tuyệt đối

Ứng dụng trả về `400 Bad Request`. Body phản hồi chỉ chứa thông báo JSON `"No such file"` dài 14 byte. Phản hồi này không chứa dữ liệu tệp và cũng không cho biết máy chủ đã xử lý đường dẫn như thế nào.

![Phản hồi 400 Bad Request với thông báo No such file cho đường dẫn tuyệt đối](evidence/PT-03-04-absolute-path.png)

### Ảnh 5 : Đường dẫn tương đối

Trường hợp này cũng trả về `400 Bad Request` và `"No such file"`. Theo mô tả của lab, ứng dụng lọc tên tệp trước khi sử dụng. Đây có thể là nguyên nhân khiến yêu cầu không trả về dữ liệu. Hai phản hồi ở ảnh 4 và 5 có cùng thông báo lỗi, nhưng chưa đủ bằng chứng để kết luận hai yêu cầu thất bại vì cùng một nguyên nhân.

![Phản hồi 400 Bad Request với thông báo No such file cho đường dẫn tương đối](evidence/PT-03-05-relative-path.png)

### Ảnh 6 : Đường dẫn tương đối có chuỗi lồng nhau

Đây là trường hợp đặc trưng của lab **File path traversal, traversal sequences stripped non-recursively**. Cụm *chuỗi lồng nhau* mô tả dữ liệu đầu vào, còn *lọc không đệ quy* mô tả cách ứng dụng xử lý tên tệp.

Máy chủ trả về `200 OK` và khai báo `image/jpeg` như ở ảnh 3. Tuy nhiên, từ dòng 6, body phản hồi chứa các bản ghi văn bản gồm bảy trường phân cách bằng dấu hai chấm. Tên tài khoản, UID, GID, thư mục cá nhân và shell đăng nhập phù hợp với cấu trúc của `/etc/passwd`. Kết quả xác nhận chức năng tải ảnh đã làm lộ thông tin tài khoản trên máy chủ Linux qua lỗi **Path Traversal**.

![Phản hồi khai báo image/jpeg nhưng chứa các bản ghi tài khoản Linux](evidence/PT-03-06-response.png)

### Đối chiếu bốn phản hồi trong Burp Suite

| Ảnh | Trường hợp | HTTP | Content-Type | Content-Length (byte) | Body phản hồi |
| :---: | --- | --- | --- | ---: | --- |
| [3](evidence/PT-03-03-product-image.png) | Ảnh sản phẩm | 200 OK | `image/jpeg` | 236.166 | Dữ liệu JPEG |
| [4](evidence/PT-03-04-absolute-path.png) | Đường dẫn tuyệt đối | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [5](evidence/PT-03-05-relative-path.png) | Đường dẫn tương đối | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [6](evidence/PT-03-06-response.png) | Đường dẫn tương đối có chuỗi lồng nhau | 200 OK | `image/jpeg` | 2.316 | Bản ghi tài khoản Linux |

## Nguyên nhân và tác động

Theo mô tả của PortSwigger, ứng dụng chỉ lọc tên tệp một lần. Việc lọc này chưa bảo đảm tệp được mở nằm trong thư mục ảnh. Ảnh 6 cho thấy giới hạn truy cập đã thất bại. Các ảnh chụp không cho biết mã nguồn xử lý đường dẫn cụ thể ra sao.

Dữ liệu bị lộ gồm tên tài khoản, mã định danh, thư mục cá nhân và shell đăng nhập. Ký tự `x` trong trường mật khẩu là ký hiệu giữ chỗ. Chưa có bằng chứng lộ mật khẩu dạng rõ, ghi tệp hoặc thực thi lệnh.

## Khắc phục và nghiệm thu

| Biện pháp đề xuất | Tiêu chí nghiệm thu |
| --- | --- |
| Dùng mã ảnh để tra cứu tệp trong danh mục do máy chủ quản lý. | Mã hợp lệ trả đúng ảnh sản phẩm. Mã ngoài danh mục không trả dữ liệu tệp. |
| Giới hạn thao tác mở tệp trong thư mục ảnh, kể cả khi có liên kết tượng trưng. | Dịch vụ từ chối tài nguyên ngoài phạm vi trước khi đọc. Log ứng dụng ghi nhận quyết định này. |
| Giới hạn quyền đọc của tài khoản dịch vụ và tách kho ảnh khỏi dữ liệu hệ thống. | Dịch vụ chỉ đọc được các tài nguyên cần thiết để hiển thị ảnh. |

## Phân tích SOC

Nếu chỉ dựa vào mã HTTP và kiểu nội dung, hai sự kiện ở ảnh 3 và 6 sẽ trông giống nhau. Chênh lệch kích thước giúp chọn sự kiện cần xem xét, nhưng ảnh hợp lệ cũng có thể rất nhỏ. **Không nên dùng riêng mốc 2.316 byte làm điều kiện cảnh báo.**

Để xác định phạm vi ảnh hưởng, SOC có thể đối chiếu access log và log ứng dụng theo `request_id`. Các tình huống sau là đề xuất giám sát, chưa được kiểm chứng bằng log máy chủ của lab.

| Dữ liệu đối chiếu | Hướng xử lý |
| --- | --- |
| HTTP 400 và thông báo lỗi chung | Kiểm tra lý do trong log ứng dụng trước khi kết luận truy cập đã bị chặn. |
| HTTP 200, ứng dụng ghi nhận tài nguyên thuộc danh mục ảnh | Đối chiếu với mã ảnh và kết quả trả dữ liệu để xác nhận hoạt động bình thường. |
| Dịch vụ đọc tệp ngoài phạm vi và trả dữ liệu cho bên yêu cầu | Chuyển cấp điều tra lộ dữ liệu. Xác định thời gian, tài nguyên liên quan và số phản hồi bị ảnh hưởng. |

Log ứng dụng nên ghi loại tài nguyên, quyết định cấp quyền, kết quả đọc tệp và số byte đã gửi. Cần loại bỏ cookie phiên và nội dung tệp khỏi log giám sát.

[Trở về danh mục Path Traversal](../README.md) · [Tóm tắt báo cáo](summary.vi.md)
