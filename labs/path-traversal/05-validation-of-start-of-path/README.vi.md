# PT-05 · Lộ dữ liệu tài khoản Linux khi ứng dụng chỉ kiểm tra phần đầu đường dẫn

[English](README.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Tóm tắt](summary.vi.md) · [Bằng chứng](#bằng-chứng) · [Phân tích SOC](#phân-tích-soc)

**Chức năng tải ảnh sản phẩm trả về nội dung tệp `/etc/passwd` của máy chủ Linux.** Cả hai phản hồi đều có mã `200 OK` và khai báo `image/jpeg`. Điểm khác biệt xuất hiện ngay ở dòng đầu tiên của body phản hồi. Ảnh 1 chứa dữ liệu nhị phân của ảnh sản phẩm, còn ảnh 2 hiển thị các bản ghi tài khoản hệ thống.

| Phạm vi | Chi tiết |
| --- | --- |
| Bài thực hành | File path traversal, validation of start of path |
| Nền tảng | PortSwigger Web Security Academy · Practitioner |
| Phân loại theo lab | Path Traversal · Kiểm tra phần đầu đường dẫn |
| Chức năng | Tải ảnh sản phẩm qua `GET /image` |
| Đối chiếu MITRE | [CWE-22 · Kiểm soát không đầy đủ phạm vi đường dẫn](https://cwe.mitre.org/data/definitions/22.html) |

## Bằng chứng

### Ảnh 1 : Phản hồi khi tải ảnh sản phẩm 18.jpg

Theo yêu cầu gốc, ứng dụng nhận đường dẫn đầy đủ đến tệp `18.jpg`. Trong phản hồi, `Content-Length` có giá trị 133.418 byte. Từ dòng 6, Burp Suite hiển thị dữ liệu nhị phân kèm chuỗi `Exif`, phù hợp với kiểu ảnh JPEG mà máy chủ khai báo.

![Phản hồi tải ảnh 18.jpg có dữ liệu nhị phân và chuỗi Exif ở dòng 6](evidence/PT-05-01-product-image.png)

### Ảnh 2 : Xác nhận lộ nội dung tệp /etc/passwd qua lỗi Path Traversal

Dòng 6 bắt đầu bằng một bản ghi tài khoản hệ thống. Các dòng tiếp theo có cùng cấu trúc gồm bảy trường phân cách bằng dấu hai chấm. Có thể nhận diện tên tài khoản, UID, GID, thư mục cá nhân và shell đăng nhập. Cấu trúc này khớp với [định dạng tệp passwd trên Linux](https://man7.org/linux/man-pages/man5/passwd.5.html).

Ký tự `x` ở trường mật khẩu là giá trị giữ chỗ. Bằng chứng xác nhận **lộ thông tin tài khoản cục bộ**. Các bản ghi hiển thị không chứa mật khẩu dạng rõ hay giá trị băm mật khẩu.

![Cùng một khung phản hồi hiển thị image/jpeg và bốn dòng dữ liệu tài khoản Linux](evidence/PT-05-02-response.png)

### Đối chiếu hai phản hồi

| Ảnh | HTTP | Content-Type | Content-Length (byte) | Body phản hồi |
| --- | --- | --- | ---: | --- |
| [1](evidence/PT-05-01-product-image.png) | 200 OK | `image/jpeg` | 133.418 | Dữ liệu ảnh có chuỗi Exif |
| [2](evidence/PT-05-02-response.png) | 200 OK | `image/jpeg` | 2.316 | Bản ghi tài khoản Linux |

Số byte trong bảng lấy từ header `Content-Length`. Căn cứ xác nhận lộ dữ liệu là nội dung thực tế trong body phản hồi. Hai ảnh công khai chỉ trích phần đầu của phản hồi, đã loại bỏ khung yêu cầu, cookie phiên, tên máy lab và các dòng tài khoản riêng của bài thực hành.

## Nguyên nhân và tác động

Theo mô tả lab, ứng dụng kiểm tra đường dẫn do người dùng cung cấp có bắt đầu bằng tên thư mục ảnh dự kiến hay không. Phép kiểm tra này chỉ đối chiếu một đoạn văn bản. Hệ điều hành xác định tệp cần mở sau khi phân giải toàn bộ đường dẫn. Vì vậy, việc chuỗi đầu vào có phần đầu hợp lệ chưa bảo đảm tệp đích nằm trong thư mục ảnh.

**Điểm cần kiểm soát là tệp mà dịch vụ thực sự mở.** Ảnh 2 xác nhận dữ liệu ngoài phạm vi ảnh sản phẩm đã được gửi đến phía máy khách. Tên tài khoản và thông tin môi trường đăng nhập bị lộ có thể tiết lộ cách máy chủ tổ chức các tài khoản dịch vụ. Chưa có bằng chứng về việc sửa tệp, thực thi lệnh hoặc chiếm quyền tài khoản.

Phần mô tả bài thực hành hiển thị `Not solved`. Hai ảnh Burp Suite xác nhận kết quả đọc dữ liệu trong lab. Trạng thái hoàn thành trên nền tảng chưa được xác nhận thêm.

## Khắc phục và nghiệm thu

| Biện pháp | Tiêu chí nghiệm thu |
| --- | --- |
| Dùng mã ảnh để tra cứu tệp trong danh mục do máy chủ quản lý. | Mỗi mã hợp lệ trả đúng ảnh. Mã không có trong danh mục không trả dữ liệu tệp. |
| Nếu phải xử lý đường dẫn, giới hạn thao tác mở tệp trong thư mục ảnh và kiểm tra đích sau khi phân giải, kể cả liên kết tượng trưng. | Dịch vụ từ chối mọi đích ngoài vùng ảnh trước khi đọc. Tệp được mở chính là tệp đã được cấp quyền. |
| Thu hẹp quyền đọc của dịch vụ và tách kho ảnh khỏi dữ liệu hệ thống. | Tài khoản dịch vụ chỉ truy cập được các tài nguyên cần thiết cho chức năng tải ảnh. |
| Ghi nhận quyết định truy cập và kết quả truyền theo mã yêu cầu. | Có thể truy vết từng sự kiện mà không lưu cookie hoặc nội dung tệp vào log thường quy. |

## Phân tích SOC

### Phát hiện lưu lượng bất thường

Với dịch vụ phân phối tệp, cần phân biệt **đầu vào bất thường**, **truy cập ngoài phạm vi** và **dữ liệu đã được gửi đi**. Mỗi dấu hiệu cần nguồn log khác nhau để xác minh.

- **Tại WAF và proxy**, theo dõi số lần kiểm tra đầu vào thất bại, số tài nguyên khác nhau được yêu cầu và tỷ lệ lỗi theo từng nguồn, tài khoản và chức năng. Đối chiếu với lưu lượng bình thường của dịch vụ, lịch triển khai và các tác vụ tải hàng loạt.
- **Tại ứng dụng**, ưu tiên trường hợp tài nguyên thực tế nằm ngoài phạm vi cho phép hoặc khác với tài nguyên đã được cấp quyền. Một lần đọc bất thường cũng đáng điều tra.
- **Tại lớp phân phối**, kiểm tra loại nội dung thực tế nếu có dữ liệu phân loại, dung lượng so với nhóm tài nguyên tương ứng, nguồn phản hồi và trạng thái kết nối. Dung lượng bất thường giúp chọn sự kiện cần rà soát.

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
