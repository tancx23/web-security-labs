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

**Mục tiêu điều tra** là xác định yêu cầu có bất thường hay không, dịch vụ có đọc tài nguyên ngoài phạm vi được phép hay không và dữ liệu có được trả cho bên yêu cầu hay không. Mỗi kết luận cần bằng chứng riêng.

### Phát hiện lưu lượng bất thường

Thiết lập mức hoạt động bình thường cho từng dịch vụ, chức năng tải tệp và nhóm người dùng. So sánh với các khung giờ tương đương để tránh nhầm lưu lượng tăng theo lịch với hành vi bất thường.

| Dấu hiệu | Cách đánh giá |
| --- | --- |
| Tham số tệp không phù hợp với định dạng mà ứng dụng cho phép | Đối chiếu cảnh báo WAF với kết quả kiểm tra đầu vào và phạm vi tài nguyên do ứng dụng ghi nhận. Ưu tiên sự kiện liên quan đến tài nguyên ngoài phạm vi, kể cả khi chỉ xảy ra một lần. |
| Một nguồn hoặc tài khoản yêu cầu nhiều tài nguyên khác nhau trong thời gian ngắn | So sánh số yêu cầu, số tài nguyên khác nhau và tỷ lệ lỗi với mức bình thường của cùng chức năng. Kiểm tra tác vụ đồng bộ, trình tải hàng loạt và địa chỉ IP dùng chung. |
| Nhiều yêu cầu bị từ chối, sau đó xuất hiện phản hồi thành công | Dựng lại trình tự theo thời gian, tài khoản và dịch vụ. Kiểm tra tài nguyên ở lần sau có liên quan đến các lần trước hay chỉ là một yêu cầu hợp lệ khác. |
| Phản hồi khác thường về dung lượng, loại tài nguyên hoặc trạng thái truyền | So sánh với các phản hồi hợp lệ cùng nhóm. Kiểm tra bộ nhớ đệm, nén và tải từng phần trước khi đánh giá mức độ nghi vấn. |

### Điều tra từng yêu cầu

1. **Khoanh vùng sự kiện:** Xác định thời gian, múi giờ, dịch vụ, phương thức, chức năng và nguồn truy cập. Dùng mã yêu cầu do hệ thống tin cậy tạo để nối các lớp log. Nếu thiếu mã chung, đối chiếu thêm thời gian, nguồn, đường dẫn và tài khoản, đồng thời ghi rõ độ tin cậy thấp hơn.
2. **Kiểm tra WAF và proxy:** Xem hành động cuối cùng, quy tắc khớp, trạng thái trả về cho client, trạng thái từ máy chủ phía sau và kết quả cache. `ALLOW` chỉ thể hiện quyết định của WAF. Khi cache trả dữ liệu, ứng dụng có thể không ghi nhận yêu cầu mới.
3. **Xác minh tại ứng dụng:** Đối chiếu quyền của tài khoản với tài nguyên thực tế sau khi xử lý đường dẫn. Kiểm tra quyết định cấp quyền và kết quả đọc tệp. Khi cần, dùng log kiểm toán hệ điều hành để xác nhận tiến trình và tệp liên quan. Sự kiện mở tệp riêng lẻ chưa chứng minh dữ liệu đã được truyền.
4. **Xác minh dữ liệu trả ra:** Đối chiếu nguồn tạo body phản hồi với tài nguyên đã đọc, số byte body thực gửi và trạng thái kết nối. Một trang lỗi cũng có thể có body. Nếu kết nối bị ngắt, cần đánh giá khả năng lộ một phần dữ liệu.
5. **Xác định phạm vi:** Rà soát các yêu cầu liên quan theo nguồn, tài khoản, dịch vụ và tài nguyên. Ghi nhận thời điểm đầu và cuối, số yêu cầu riêng biệt, tài nguyên bị ảnh hưởng và phần bằng chứng còn thiếu.

### Tiêu chí kết luận

| Bằng chứng | Kết luận và xử lý |
| --- | --- |
| WAF xác nhận chặn và không chuyển tiếp, hoặc ứng dụng từ chối trước khi đọc và không trả dữ liệu ngoài phạm vi | **Đã ngăn chặn** yêu cầu đang xét. Kiểm tra riêng các yêu cầu liên quan. |
| Dịch vụ ghi nhận không tìm thấy tệp hoặc đọc thất bại và không trả dữ liệu ngoài phạm vi từ nguồn khác | **Không truy xuất được dữ liệu** trong yêu cầu đó. Chưa đủ cơ sở để kết luận cơ chế bảo vệ đã chặn. |
| Chỉ có mã HTTP, quyết định cho phép của WAF, số byte hoặc thiếu log ở lớp liên quan | **Chưa đủ bằng chứng.** Bổ sung log ứng dụng, proxy hoặc cache. |
| Log xác nhận đã đọc tài nguyên ngoài quyền nhưng chưa xác định được dữ liệu trả ra | **Đã đọc trái phép, chưa xác nhận lộ dữ liệu ra ngoài.** Chuyển cấp điều tra và kiểm tra luồng phản hồi. |
| Bằng chứng phản hồi hoặc log liên kết xác nhận nội dung ngoài quyền đã được gửi tới client | **Xác nhận lộ dữ liệu.** Xác định phạm vi truyền toàn bộ hoặc một phần, bảo toàn bằng chứng và kích hoạt quy trình ứng cứu. |

Lưu mã yêu cầu, định danh tài nguyên đã giảm thiểu thông tin nhạy cảm và kết quả xử lý. Không ghi cookie phiên, token hoặc toàn bộ nội dung tệp vào log giám sát thông thường.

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
        access_decision read_result response_source body_bytes_sent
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
