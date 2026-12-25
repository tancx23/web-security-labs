# PT-06 · Lộ dữ liệu tài khoản Linux dù ứng dụng kiểm tra đuôi tệp ảnh

[English](README.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Tóm tắt](summary.vi.md) · [Bằng chứng](#bằng-chứng) · [Phân tích SOC](#phân-tích-soc)

**Chức năng tải ảnh sản phẩm đã trả về dữ liệu từ tệp `/etc/passwd` của máy chủ Linux.** Ở ảnh 1 và ảnh 3, máy chủ cùng trả về `200 OK` và khai báo `image/jpeg`. Khác biệt nằm ở dòng 6 của phản hồi. Ảnh 1 hiển thị dữ liệu nhị phân của ảnh sản phẩm, còn ảnh 3 hiển thị các bản ghi tài khoản.

| Phạm vi | Chi tiết |
| --- | --- |
| Bài thực hành | File path traversal, validation of file extension with null byte bypass |
| Nền tảng | PortSwigger Web Security Academy · Practitioner |
| Phân loại theo lab | Path Traversal · Kiểm tra phần mở rộng của tên tệp khi có ký tự NUL |
| Chức năng | Tải ảnh sản phẩm qua `GET /image` |
| Đối chiếu MITRE | [CWE-22](https://cwe.mitre.org/data/definitions/22.html) về giới hạn đường dẫn và [CWE-158](https://cwe.mitre.org/data/definitions/158.html) về xử lý ký tự NUL |

## Bằng chứng

### Ảnh 1 : Phản hồi khi tải ảnh sản phẩm 5.jpg

Yêu cầu gốc tham chiếu đến tệp `5.jpg`. Máy chủ khai báo `Content-Length` là 184.879 byte. Phần đầu body phản hồi chứa dữ liệu nhị phân và chuỗi `Exif`, phù hợp với kiểu ảnh JPEG. Đây là mẫu đối chiếu cho một lượt tải ảnh bình thường.

![Phản hồi tải ảnh 5.jpg có chuỗi Exif ở dòng 6](evidence/PT-06-01-product-image.png)

### Ảnh 2 : Ứng dụng trả về lỗi “No such file”

Máy chủ trả về `400 Bad Request` với body phản hồi là chuỗi JSON `"No such file"` dài 14 byte. Phía máy khách chỉ nhận được thông báo lỗi. Để biết yêu cầu dừng ở bước kiểm tra tên tệp hay gặp lỗi khi mở tệp, cần đối chiếu quyết định kiểm tra đầu vào và kết quả truy cập tệp trong nhật ký máy chủ.

![Phản hồi HTTP 400 với thông báo JSON No such file](evidence/PT-06-02-file-error.png)

### Ảnh 3 : Xác nhận lộ nội dung tệp /etc/passwd qua lỗi Path Traversal

Mặc dù máy chủ khai báo `image/jpeg`, body phản hồi chứa các dòng văn bản có bảy trường phân cách bằng dấu hai chấm. Tên tài khoản, UID, GID, thư mục cá nhân và shell đăng nhập khớp với [cấu trúc bản ghi tài khoản Linux](https://man7.org/linux/man-pages/man5/passwd.5.html).

Dữ liệu nhận được xác nhận **lộ thông tin tài khoản cục bộ** trong môi trường lab. Ký tự `x` ở trường mật khẩu là giá trị giữ chỗ. Các bản ghi hiển thị không chứa mật khẩu dạng rõ hay giá trị băm mật khẩu.

![Phản hồi khai báo image/jpeg và hiển thị bốn bản ghi tài khoản hệ thống](evidence/PT-06-03-response.png)

### Đối chiếu ba phản hồi

| Ảnh | Mã HTTP | Kiểu nội dung khai báo | Content-Length (byte) | Body phản hồi |
| --- | --- | --- | ---: | --- |
| [1](evidence/PT-06-01-product-image.png) | 200 OK | `image/jpeg` | 184.879 | Dữ liệu ảnh có chuỗi Exif |
| [2](evidence/PT-06-02-file-error.png) | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [3](evidence/PT-06-03-response.png) | 200 OK | `image/jpeg` | 2.316 | Bản ghi tài khoản Linux |

Các ảnh công khai trích phần đầu của từng phản hồi Burp Suite. Khung yêu cầu, cookie phiên, tên máy lab và các tài khoản riêng của bài thực hành đã được lược bỏ. Đề bài ghi `Not solved`. Các ảnh xác nhận việc lộ dữ liệu nhưng chưa thể hiện trạng thái hoàn thành trên PortSwigger.

## Nguyên nhân và tác động

Theo mô tả lab, ứng dụng kiểm tra phần mở rộng của tên tệp. Kiểm tra này chỉ xác nhận một thuộc tính của chuỗi đầu vào. Ứng dụng còn phải xác minh tệp thực tế thuộc kho ảnh được phép và nội dung đúng định dạng ảnh.

Rủi ro liên quan đến ký tự NUL xuất hiện khi các thành phần xử lý tên tệp diễn giải cùng một giá trị theo những cách khác nhau. Khi đó, tệp được mở có thể khác với tệp đã qua kiểm tra. Trong bài này, phản hồi cho thấy dữ liệu nằm ngoài phạm vi ảnh sản phẩm đã đến phía máy khách. Việc xác định chính xác thành phần xử lý sai cần thêm mã nguồn hoặc nhật ký ứng dụng.

Tên tài khoản, thư mục cá nhân và shell đăng nhập có thể tiết lộ cách máy chủ tổ chức tài khoản dịch vụ. Chưa có bằng chứng về việc sửa tệp, thực thi lệnh hoặc chiếm quyền tài khoản.

### Có thể xác định mã JavaScript kiểm tra đuôi tệp từ các ảnh này không?

[DevTools Sources](https://developer.chrome.com/docs/devtools/sources) hiển thị tài nguyên trang đã tải, bao gồm JavaScript phía trình duyệt. Nếu logic kiểm tra chạy riêng trên [máy chủ](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/First_steps/Introduction), phản hồi HTTP thông thường chỉ cung cấp kết quả xử lý. Ba ảnh Burp Suite không xác định được ngôn ngữ lập trình, hàm kiểm tra hoặc vị trí thực thi của hàm đó.

## Khắc phục và nghiệm thu

| Biện pháp | Tiêu chí nghiệm thu |
| --- | --- |
| Dùng mã ảnh ánh xạ tới danh mục tệp do máy chủ quản lý. | Mã hợp lệ trả về đúng ảnh. Mã ngoài danh mục không làm phát sinh lượt đọc tệp. |
| Thống nhất cách diễn giải tên tệp, từ chối ký tự NUL và đầu vào không hợp lệ trước khi mở tệp. | Dịch vụ ghi nhận lý do từ chối và dừng xử lý trước khi truy cập hệ thống tệp. |
| Giới hạn thao tác mở tệp trong kho ảnh sau khi phân giải đường dẫn và liên kết tượng trưng. | Tệp thực tế được mở trùng với tài nguyên đã được cấp quyền và nằm trong phạm vi cho phép. |
| Xác minh định dạng ảnh khi tiếp nhận vào kho và kiểm soát dữ liệu trả về. | Dịch vụ chỉ phân phối ảnh hợp lệ. Dữ liệu sai định dạng không được gửi hoặc lưu đệm. |

## Phân tích SOC

### Phát hiện lưu lượng bất thường

Với dịch vụ phân phối tệp, cần phân biệt **đầu vào bất thường**, **truy cập ngoài phạm vi** và **dữ liệu đã được gửi đi**. Mỗi dấu hiệu cần nguồn log khác nhau để xác minh.

- **Tại WAF và proxy**, theo dõi số lần kiểm tra đầu vào thất bại, số tài nguyên khác nhau được yêu cầu và tỷ lệ lỗi theo từng nguồn, tài khoản và chức năng. Đối chiếu với lưu lượng bình thường của dịch vụ, lịch triển khai và các tác vụ tải hàng loạt.
- **Tại ứng dụng**, ưu tiên trường hợp tài nguyên thực tế nằm ngoài phạm vi cho phép hoặc khác với tài nguyên đã được cấp quyền. Một lần đọc bất thường cũng đáng điều tra.
- **Tại lớp phân phối**, kiểm tra loại nội dung thực tế nếu có dữ liệu phân loại, dung lượng so với nhóm tài nguyên tương ứng, nguồn phản hồi và trạng thái kết nối. Dung lượng bất thường giúp chọn sự kiện cần rà soát.

Khi nhật ký ứng dụng có sẵn thông tin phân loại, hãy đối chiếu loại tài nguyên đã duyệt với loại dữ liệu thực tế do dịch vụ xác định. Hai trường phải được lấy độc lập. Nếu cả hai đều được suy ra từ đuôi tệp do người dùng cung cấp, phép so sánh sẽ bỏ sót trường hợp dữ liệu trả về sai định dạng.

### Điều tra kết quả truy cập

Dùng mã yêu cầu hoặc mã truy vết để ghép sự kiện theo thời gian qua WAF, proxy, ứng dụng và nhật ký truy cập tệp. Kiểm tra cả bộ nhớ đệm vì máy khách có thể nhận nội dung mà máy chủ gốc không phát sinh lượt đọc mới.

| Bằng chứng cùng yêu cầu | Kết luận và hướng xử lý |
| --- | --- |
| WAF chặn và không chuyển tiếp, hoặc ứng dụng từ chối trước khi đọc. Không có nội dung từ bộ nhớ đệm. | **Đã chặn.** Ghi nhận lớp thực thi và quy tắc liên quan. |
| Ứng dụng ghi nhận mở hoặc đọc tệp thất bại, chỉ gửi thông báo lỗi. | **Đọc thất bại.** Xác minh lý do từ log ứng dụng. |
| Dịch vụ đọc được tệp ngoài phạm vi nhưng chưa xác định nguồn dữ liệu gửi ra. | **Đọc thành công, chưa xác nhận lộ dữ liệu.** Đối chiếu mã tài nguyên với phản hồi thực tế. |
| Bằng chứng phía nhận hoặc nhật ký phân phối liên kết nội dung ngoài phạm vi với dữ liệu đã truyền. | **Xác nhận lộ dữ liệu.** Xác định người nhận, khoảng thời gian, tài nguyên và phạm vi dữ liệu đã gửi. |
| Chỉ có mã HTTP, kiểu nội dung khai báo hoặc kích thước. | **Chưa đủ bằng chứng.** Bổ sung nhật ký truy cập và truyền dữ liệu. |

Nếu kết nối bị ngắt, cần xác minh phần dữ liệu đã truyền trước thời điểm ngắt. Khi xác nhận lộ dữ liệu, bảo toàn bằng chứng, kiểm tra các yêu cầu liên quan và phối hợp cô lập tài nguyên hoặc loại bỏ bản lưu đệm sai.

<details>
<summary>Splunk SPL · Phát hiện bất thường và tra cứu theo mã yêu cầu</summary>

Các truy vấn minh họa dùng tên index và trường đã chuẩn hóa. Cần ánh xạ theo nguồn log thực tế trước khi áp dụng. Các trường đánh giá phạm vi và kiểm tra đầu vào phải đến từ ứng dụng hoặc bước bổ sung dữ liệu đáng tin cậy.

**1. Tìm nhóm yêu cầu cần rà soát**

Ví dụ giả định mỗi sự kiện access log tương ứng với một yêu cầu. Truy vấn giữ lại cả trường hợp đơn lẻ ngoài phạm vi và nhóm có nhiều lần kiểm tra đầu vào thất bại. Cửa sổ 5 phút và ngưỡng 3 lần chỉ là ví dụ cấu hình, cần hiệu chỉnh theo từng dịch vụ.

Chỉ so sánh `approved_object` và `opened_object` khi hai trường dùng chung loại mã định danh, cùng một yêu cầu và đã được bổ sung vào cùng sự kiện. Nếu thiếu một trường, truy vấn bỏ qua phép so sánh đó. Kiểm tra các ánh xạ hợp lệ trước khi kết luận có sự cố.

```spl
index=web_access service_type="file_delivery"
| eval mismatch=if(isnotnull(approved_object) AND isnotnull(opened_object)
                   AND approved_object!=opened_object,1,0)
| bin _time span=5m
| eval invalid=if(validation_result="invalid",1,0),
       outside=if(resource_scope="outside",1,0),
       failed=if(status>=400 AND status<500,1,0)
| stats count AS requests sum(invalid) AS invalid_requests
        sum(mismatch) AS mismatches sum(outside) AS outside_requests sum(failed) AS errors_4xx
        dc(resource_id) AS resources values(request_id) AS request_ids
        BY _time src service route
| where mismatches>0 OR outside_requests>0 OR invalid_requests>=3
| sort 0 - mismatches - outside_requests - invalid_requests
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
        expected_class observed_class response_source body_bytes_sent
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
