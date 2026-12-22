# PT-04 · Lộ dữ liệu tài khoản Linux qua chức năng tải ảnh sản phẩm

[English](README.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Tóm tắt](summary.vi.md) · [Bằng chứng](#bằng-chứng) · [Phân tích SOC](#phân-tích-soc)

**Ứng dụng trả về nội dung tệp `/etc/passwd` trong một phản hồi được khai báo là ảnh JPEG.** Phản hồi này và phản hồi tải ảnh `5.jpg` đều có mã `200 OK`. Điểm phân biệt nằm ở body phản hồi. Một bên chứa dữ liệu ảnh, bên còn lại hiển thị các bản ghi tài khoản Linux.

| Phạm vi | Chi tiết |
| --- | --- |
| Bài thực hành phù hợp với bằng chứng | File path traversal, traversal sequences stripped with superfluous URL-decode |
| Chủ đề và cấp độ | [PortSwigger Web Security Academy](https://portswigger.net/web-security/all-labs) · Path Traversal · Practitioner |
| Chức năng | Tải ảnh sản phẩm qua `GET /image` |
| Phân loại theo lab | Path Traversal liên quan đến việc giải mã URL dư thừa |
| Đối chiếu MITRE | [CWE-22](https://cwe.mitre.org/data/definitions/22.html) về giới hạn đường dẫn. [CWE-174](https://cwe.mitre.org/data/definitions/174.html) mô tả rủi ro khi giải mã cùng dữ liệu hai lần. |
| Kết quả | Xác nhận lộ dữ liệu trong môi trường lab. Chưa có kết quả kiểm tra sau khắc phục. |

## Bằng chứng

### Ảnh 1 : Tệp ảnh của sản phẩm Cheshire Cat Grin

Trong HTML, thuộc tính `src` của thẻ `img` tham chiếu đến `5.jpg`. Mã `16` thuộc liên kết xem chi tiết sản phẩm, còn `rating3.png` là ảnh đánh giá. Vì vậy, `5.jpg` là tệp cần đối chiếu với phản hồi tải ảnh sản phẩm.

![Thẻ img tham chiếu 5.jpg trong khối sản phẩm Cheshire Cat Grin](evidence/PT-04-01-product-html.png)

### Ảnh 2 : Danh sách tài nguyên trong DevTools

Thẻ **Sources** hiển thị `5.jpg` cùng nhiều ảnh có tên dạng số. Danh sách này cho biết trình duyệt đã tải những tài nguyên nào. Cấu trúc thư mục thực tế trên máy chủ vẫn chưa xác định được từ giao diện này.

![Danh sách tài nguyên trình duyệt có mục ảnh 5.jpg](evidence/PT-04-02-browser-resources.png)

### Ảnh 3 : Phản hồi khi tải ảnh 5.jpg

Máy chủ trả về `200 OK` và khai báo `image/jpeg`. Dòng 6 bắt đầu bằng dữ liệu nhị phân có chuỗi `Exif`, phù hợp với ảnh JPEG. Đây là mẫu đối chiếu cho chức năng tải ảnh hoạt động bình thường.

![Phản hồi ảnh sản phẩm có Content-Length 184879 và chuỗi Exif](evidence/PT-04-03-product-image.png)

### Ảnh 4 : Đường dẫn tuyệt đối trả về lỗi “No such file”

Ứng dụng trả về `400 Bad Request` với chuỗi JSON `"No such file"`. Body phản hồi chỉ chứa thông báo lỗi. Thông báo này có thể xuất hiện khi ứng dụng không tìm được tệp hoặc khi ứng dụng từ chối truy cập và dùng chung thông báo lỗi.

![Phản hồi lỗi JSON của trường hợp đường dẫn tuyệt đối](evidence/PT-04-04-absolute-path.png)

### Ảnh 5 : Đường dẫn tương đối cho cùng kết quả

Phản hồi có cùng mã HTTP, kiểu nội dung và thông báo như ảnh 4. Cả hai trường hợp đều không trả dữ liệu tệp cho máy khách. Chưa có nhật ký máy chủ để xác định hai yêu cầu có bị từ chối ở cùng một bước hay không.

![Phản hồi 400 với thông báo No such file cho đường dẫn tương đối](evidence/PT-04-05-relative-path.png)

### Ảnh 6 : Đường dẫn tương đối có chuỗi lồng nhau

Body phản hồi vẫn chỉ có `"No such file"`. Ba phản hồi lỗi giống nhau cho thấy ứng dụng trả cùng thông báo cho nhiều dạng đầu vào. Muốn xác định nguyên nhân cụ thể, cần đối chiếu quyết định kiểm tra đường dẫn và kết quả mở tệp trong nhật ký ứng dụng.

![Phản hồi lỗi 400 với chuỗi JSON dài 14 byte](evidence/PT-04-06-nested-path.png)

### Ảnh 7 : Xác nhận lộ nội dung tệp /etc/passwd qua lỗi Path Traversal

Máy chủ tiếp tục khai báo `image/jpeg`. Từ dòng 6, body phản hồi hiển thị các bản ghi dạng văn bản, mỗi bản ghi gồm bảy trường phân cách bằng dấu hai chấm. Các trường tên tài khoản, UID, GID, thư mục cá nhân và shell đăng nhập phù hợp với cấu trúc tệp `/etc/passwd` trên Linux.

**Bằng chứng xác nhận dữ liệu tài khoản đã được gửi đến phía máy khách.** Ký tự `x` ở trường mật khẩu là giá trị giữ chỗ. Đoạn dữ liệu hiển thị không chứa mật khẩu dạng rõ.

![Tiêu đề image/jpeg và các bản ghi tài khoản hệ thống trong cùng phản hồi](evidence/PT-04-07-response.png)

### Đối chiếu năm phản hồi HTTP

| Ảnh | Trường hợp | HTTP | Kiểu nội dung khai báo | Số byte | Body phản hồi |
| --- | --- | --- | --- | ---: | --- |
| [3](evidence/PT-04-03-product-image.png) | Ảnh sản phẩm | 200 | `image/jpeg` | 184.879 | Dữ liệu nhị phân có Exif |
| [4](evidence/PT-04-04-absolute-path.png) | Đường dẫn tuyệt đối | 400 | `application/json` | 14 | `"No such file"` |
| [5](evidence/PT-04-05-relative-path.png) | Đường dẫn tương đối | 400 | `application/json` | 14 | `"No such file"` |
| [6](evidence/PT-04-06-nested-path.png) | Chuỗi lồng nhau | 400 | `application/json` | 14 | `"No such file"` |
| [7](evidence/PT-04-07-response.png) | Lộ dữ liệu | 200 | `image/jpeg` | 2.316 | Các bản ghi tài khoản Linux |

Số byte lấy từ `Content-Length`. Các ảnh trích từ Burp Suite chỉ giữ phần phản hồi. Mô tả dạng đường dẫn dựa trên ảnh gốc. Bản công khai đã lược bỏ cookie, tên máy lab và các dòng chứa tài khoản riêng của bài thực hành.

## Nguyên nhân và tác động

Theo chủ đề của lab, việc giải mã URL dư thừa có thể khiến đường dẫn được kiểm tra khác với đường dẫn dùng để mở tệp. **Yêu cầu bảo mật cốt lõi là tệp thực tế được mở phải nằm trong phạm vi ảnh được phép phục vụ.** Ảnh 7 cho thấy ứng dụng đã vi phạm giới hạn này. Để xác định thành phần nào đã giải mã dữ liệu và theo thứ tự nào, cần xem thêm mã nguồn hoặc nhật ký xử lý.

Dữ liệu bị lộ cho biết tên tài khoản, mã định danh và môi trường đăng nhập trên máy chủ. Phạm vi bằng chứng hiện có giới hạn ở việc đọc dữ liệu. Chưa có căn cứ kết luận có hành vi ghi tệp, thực thi lệnh hay chiếm quyền tài khoản.

## Khắc phục và nghiệm thu

| Biện pháp | Tiêu chí nghiệm thu |
| --- | --- |
| Dùng mã ảnh để tra cứu tệp trong danh mục do máy chủ quản lý. | Mã hợp lệ trả về đúng ảnh. Mã không tồn tại hoặc không được phép không trả dữ liệu tệp. |
| Thống nhất cách giải mã giữa proxy và ứng dụng theo [RFC 3986, mục 2.4](https://www.rfc-editor.org/rfc/rfc3986.html#section-2.4). | Sau khi kiểm tra quyền, không có bước xử lý nào làm thay đổi tài nguyên đã được duyệt. |
| Kiểm tra đích cuối cùng sau khi phân giải đường dẫn và liên kết tượng trưng. Giới hạn quyền đọc của dịch vụ. | Ứng dụng từ chối tài nguyên ngoài vùng ảnh trước khi đọc. Nhật ký ghi rõ quyết định và mã yêu cầu. |
| Kiểm tra dữ liệu ảnh trước khi gửi và rà soát bộ nhớ đệm. | Chỉ dữ liệu ảnh hợp lệ được trả về hoặc lưu đệm. Bản lưu đệm sai được loại bỏ. |

## Phân tích SOC

### Phát hiện lưu lượng bất thường

Xây dựng đường cơ sở riêng cho từng dịch vụ và chức năng phân phối tệp. Theo dõi số tài nguyên khác nhau được yêu cầu, tỷ lệ lỗi kiểm tra đầu vào và phân bố dung lượng phản hồi theo loại tài nguyên. Tách lưu lượng từ bộ nhớ đệm để tránh nhầm lẫn với hoạt động đọc tệp tại máy chủ.

- **Dấu hiệu thăm dò** gồm nhiều giá trị không hợp lệ từ cùng nguồn hoặc tài khoản trong thời gian ngắn. Đối chiếu với lịch triển khai, trình thu thập dữ liệu và các tác vụ hợp lệ trước khi nâng mức cảnh báo.
- **Dấu hiệu cần ưu tiên** gồm ứng dụng ghi nhận đích ngoài phạm vi cho phép, tài nguyên đã duyệt khác với tài nguyên được mở hoặc nội dung thực tế khác loại dữ liệu dự kiến. Một sự kiện có bằng chứng trực tiếp cũng cần được điều tra.
- **Dữ liệu cần ghi** gồm mã yêu cầu, dịch vụ, mã tài nguyên, kết quả phân quyền, kết quả đọc, nguồn phản hồi và trạng thái truyền. Tránh ghi cookie, toàn bộ body hoặc dữ liệu nhạy cảm vào log thường quy.

### Điều tra kết quả truy cập

Đối chiếu cùng một mã yêu cầu qua WAF, proxy, ứng dụng và nhật ký truy cập tệp. Khi các lớp dùng mã khác nhau, cần bảng ánh xạ hoặc mã truy vết chung. Phân biệt thao tác đọc trên máy chủ với việc chuyển dữ liệu ra ngoài.

| Bằng chứng cùng yêu cầu | Kết luận |
| --- | --- |
| WAF chặn ở bước cuối và không chuyển tiếp yêu cầu, hoặc ứng dụng từ chối trước khi đọc. Không có dữ liệu từ bộ nhớ đệm. | **Đã chặn** tại lớp xác định được. |
| Ứng dụng ghi nhận mở tệp thất bại và chỉ gửi thông báo lỗi. | **Đọc thất bại**. Ghi nhận nguyên nhân từ log ứng dụng. |
| Máy chủ đọc được tài nguyên ngoài phạm vi nhưng chưa xác định nội dung đã gửi. | **Đọc thành công, chưa xác nhận lộ dữ liệu**. Kiểm tra nguồn phản hồi và kết quả truyền. |
| Bằng chứng phía nhận hoặc nhật ký phân phối gắn nội dung ngoài phạm vi với dữ liệu đã gửi, kể cả từ bộ nhớ đệm. | **Xác nhận lộ dữ liệu**. Xác định phần đã truyền, người nhận, thời gian và các tài nguyên liên quan. |
| Chỉ có mã HTTP, kiểu nội dung hoặc dung lượng. | **Chưa đủ bằng chứng**. Bổ sung dữ liệu trước khi kết luận. |

Nếu kết nối bị ngắt, một phần dữ liệu vẫn có thể đã được gửi. Cần kiểm tra số byte thực tế và nguồn nội dung. Nếu xác nhận lộ dữ liệu, bảo toàn bằng chứng theo quy định, khoanh vùng các yêu cầu liên quan rồi phối hợp với đội ứng dụng để hạn chế truy cập và xử lý bản lưu đệm.

<details>
<summary>Splunk SPL · Phát hiện bất thường và tra cứu theo mã yêu cầu</summary>

Các truy vấn minh họa dùng tên index và trường đã chuẩn hóa. Cần ánh xạ theo nguồn log thực tế trước khi áp dụng. Các trường đánh giá phạm vi và kiểm tra đầu vào phải đến từ ứng dụng hoặc bước bổ sung dữ liệu đáng tin cậy.

**1. Tìm nhóm yêu cầu cần rà soát**

Ví dụ giả định mỗi sự kiện access log tương ứng với một yêu cầu. Truy vấn giữ lại cả trường hợp đơn lẻ ngoài phạm vi và nhóm có nhiều lần kiểm tra đầu vào thất bại. Cửa sổ 5 phút và ngưỡng 3 lần chỉ là ví dụ cấu hình, cần hiệu chỉnh theo từng dịch vụ.

```spl
index=web_access service_type="file_delivery"
| bin _time span=5m
| eval invalid=if(validation_result="invalid",1,0),
       outside=if(resource_scope="outside",1,0),
       failed=if(status>=400 AND status<500,1,0)
| stats count AS requests sum(invalid) AS invalid_requests
        sum(outside) AS outside_requests sum(failed) AS errors_4xx
        dc(resource_id) AS resources values(request_id) AS request_ids
        BY _time src service route
| where outside_requests>0 OR invalid_requests>=3
| sort 0 - outside_requests - invalid_requests
```

Nếu log không có `resource_scope` hoặc `validation_result`, truy vấn có thể bỏ sót sự kiện. Cần kiểm tra độ phủ của hai trường trước khi sử dụng. Danh sách `request_ids` chứa cả các yêu cầu hợp lệ trong cùng nhóm.

**2. Đối chiếu một yêu cầu qua các lớp log**

Chọn khoảng thời gian liên quan trên Splunk, thay `SERVICE_ID` và `REQUEST_ID` bằng giá trị cần điều tra. Truy vấn giả định các lớp dùng chung mã yêu cầu. Nếu mỗi lớp cấp mã riêng, cần bảng ánh xạ hoặc mã truy vết chung.

```spl
(index=waf OR index=web_access OR index=app_audit)
service="SERVICE_ID" request_id="REQUEST_ID"
| sort 0 _time
| table _time index service request_id src route waf_action rule_id
        status upstream_status cache_status resource_id resource_scope
        access_decision read_result approved_object opened_object
        response_source body_bytes_sent
        transfer_state
```

Đọc các sự kiện theo thời gian và áp dụng bảng tiêu chí kết luận. Trường trống thể hiện thiếu dữ liệu trong sự kiện đó. Kiểm tra các lớp log khác trước khi kết luận.

</details>

### Tài liệu phòng ngừa và giám sát

- [Microsoft Learn · Kiểm soát đường dẫn tệp từ dữ liệu đầu vào](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca3003#how-to-fix-violations)
- [AWS WAF · Ý nghĩa các trường log và hành động cuối cùng](https://docs.aws.amazon.com/waf/latest/developerguide/logging-fields.html)
- [Apache HTTP Server · Trạng thái kết nối và số byte truyền](https://httpd.apache.org/docs/2.4/mod/mod_log_config.html#formats)
- [Splunk · Tổng hợp sự kiện bằng stats](https://help.splunk.com/en/splunk-enterprise/search/spl-search-reference/9.4/search-commands/stats)

[Trở về danh mục Path Traversal](../README.md) · [Tóm tắt báo cáo](summary.vi.md)
