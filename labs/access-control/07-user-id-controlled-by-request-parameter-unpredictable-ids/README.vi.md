# AC-07 · User ID controlled by request parameter, with unpredictable user IDs

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md)

* **Nền tảng** · PortSwigger Web Security Academy
* **Phân loại** · Access Control / IDOR (Insecure Direct Object Reference)
* **Mức độ nghiêm trọng** · Cao (Leo thang đặc quyền ngang hàng / Lộ dữ liệu nhạy cảm)
* **Công cụ** · Burp Suite (Proxy, Repeater)
* [Bằng chứng](evidence/) · [SPL](spl/profile-access-review.spl) · [KQL](kql/profile-access-review.kql)

## 1. Tóm tắt (Executive Summary)

Trong cùng phiên đăng nhập của `wiener`, máy chủ trả về hai hồ sơ khác nhau. Một response chứa tên tài khoản `carlos` cùng toàn bộ API key của tài khoản này. Đây là lỗi phân quyền theo đối tượng (IDOR), cho phép đọc dữ liệu riêng của người dùng khác.

<a name="phân-tích-kỹ-thuật-và-bằng-chứng"></a>

## 2. Phân tích kỹ thuật và bằng chứng

Blog và trang **My Account** đều hiển thị tên người dùng. Trên blog, tên này xác định tác giả bài viết. Trên trang tài khoản, tên này xác định chủ hồ sơ có dữ liệu riêng được trả về. Việc đối chiếu chủ hồ sơ với tài khoản đang đăng nhập giúp xác định phạm vi truy cập.

### Thông tin tác giả trên blog

Bài viết *Procrastination* hiển thị tên tác giả `carlos` bên cạnh ngày đăng 02/12/2026. Đây là thông tin công khai mà người đọc có thể xem cùng nội dung bài viết. Tên tác giả ở vị trí này chưa cho biết tài khoản nào đang đăng nhập.

![Tên tác giả và ngày đăng bài Procrastination](evidence/AC-07-author-carlos.png)

### Mã định danh trên trang tác giả

Trang tác giả liệt kê bài *Procrastination* và sử dụng UUID trong URL để xác định tác giả. Người đọc có thể biết UUID qua chức năng công khai này.

UUID giúp phân biệt các tài khoản. Dù mã này khó đoán, máy chủ vẫn cần kiểm tra quyền của người xem trước khi trả về dữ liệu riêng của tài khoản tương ứng.

![Bài Procrastination trong danh sách bài viết của tác giả](evidence/AC-07-carlos-uuid-url.png)

### Hồ sơ của tài khoản đang đăng nhập

Trong Burp Suite, mục **Render** hiển thị trang **My Account** với username `wiener`. Response chứa địa chỉ email và API key gắn với hồ sơ này.

Hồ sơ của `wiener` là mốc đối chiếu cho phiên đăng nhập. Cookie trong request giúp xác định các giao dịch thuộc cùng phiên. Username và API key trong response cho biết dữ liệu mà máy chủ đã trả về cho phiên đó.

![Response hiển thị hồ sơ wiener](evidence/AC-07-wiener-account.png)

## 3. Đối chiếu dữ liệu trong cùng phiên

### Chủ hồ sơ trong hai response

Hai request ghi nhận trong Burp Suite có cùng giá trị cookie phiên. Máy chủ trả về hồ sơ `wiener` trong một response và hồ sơ `carlos` trong response còn lại. Giá trị API key cũng khác nhau giữa hai hồ sơ.

| Dữ liệu đối chiếu | Hồ sơ `wiener` | Hồ sơ `carlos` |
| --- | --- | --- |
| Tài khoản đang đăng nhập | `wiener` | `wiener` |
| Username trên trang **My Account** | `wiener` | `carlos` |
| API key trong response | Khóa của `wiener` | Khóa của `carlos` |
| Quan hệ với chủ hồ sơ | Chủ tài khoản | Người dùng khác |

Tên `carlos` vốn đã xuất hiện công khai trên blog. Dữ liệu xác nhận lỗi phân quyền ở đây là **API key của `carlos` được trả về trong phiên của `wiener`**. Người dùng thông thường đã đọc được thông tin riêng của một tài khoản khác cùng cấp quyền.

![Response hiển thị hồ sơ carlos](evidence/AC-07-carlos-api-key.png)

### Dữ liệu hiển thị trên trang My Account

Trình duyệt hiển thị username `carlos` và toàn bộ giá trị của trường **Your API Key**. Giá trị này trùng với khóa trong response của hồ sơ `carlos` mà Burp Suite ghi nhận.

Điều này xác nhận người xem có thể đọc trực tiếp khóa trên trang tài khoản. Khi máy chủ đã gửi khóa trong response, việc che giá trị trên giao diện vẫn để lộ dữ liệu cho trình duyệt.

![Trình duyệt hiển thị tên tài khoản carlos](evidence/AC-07-submit-solution.png)

### Biểu mẫu cập nhật email

Trang **My Account** của `carlos` hiển thị ô **Email** và nút **Update email** bên dưới thông tin tài khoản.

Dữ liệu ghi nhận cho thấy người xem có thể đọc hồ sơ. Chưa có response nào xác nhận máy chủ cho phép người xem thay đổi địa chỉ email của `carlos`.

![Biểu mẫu cập nhật email trên trang tài khoản](evidence/AC-07-solved.png)

### Phạm vi lỗi phân quyền

Trong chức năng **My Account**, authentication xác định tài khoản đang sử dụng phiên. Authorization quyết định tài khoản đó được đọc hồ sơ nào và những trường dữ liệu nào. Ứng dụng đã trả về dữ liệu riêng của `carlos` dù phiên đăng nhập thuộc về `wiener`.

Để xác định nguyên nhân cụ thể, cần đối chiếu danh tính đã xác thực, chủ sở hữu bản ghi và quyết định phân quyền trong log ứng dụng. Dữ liệu hiện có chưa cho biết máy chủ bỏ qua bước kiểm tra hay áp dụng sai điều kiện.

## 4. Tác động & Khắc phục

API key có thể gắn với quyền gọi dịch vụ cụ thể. Phạm vi ảnh hưởng tiếp theo phụ thuộc vào quyền của khóa, thời hạn hiệu lực và các điều kiện xác thực bổ sung. Chưa có bằng chứng về việc sử dụng khóa hoặc chiếm quyền tài khoản.

- Với **My Account**, xác định chủ hồ sơ từ phiên đã xác thực. Nếu có chức năng xem hộ, kiểm tra quyền được ủy quyền cho đúng hồ sơ và thao tác trước khi trả dữ liệu.
- Tách các trường công khai của tác giả khỏi dữ liệu riêng. Chỉ hiển thị phần nhận diện của API key trong hồ sơ thông thường. Nếu khóa thật bị lộ, thu hồi, cấp lại và rà soát lịch sử sử dụng.
- Bổ sung kiểm thử hồi quy cho ba trường hợp gồm chủ hồ sơ, người dùng khác và người được ủy quyền. Kiểm tra cả nội dung response để bảo đảm dữ liệu riêng không xuất hiện khi bị từ chối.

<a name="phân-tích-soc"></a>

## 5. SOC Analyst Capture & Truy vết sự cố

### 5.1 Log Capture & Timeline

Ví dụ log ứng dụng mô phỏng, đã thay định danh và lược bỏ bí mật.

```text
18:50:31  request_id=R1  actor_id=A  owner_id=A  action=profile_read  result=success
18:50:49  request_id=R2  actor_id=A  owner_id=B  action=profile_read  result=success
```

Ở sự kiện `R1`, người đăng nhập và chủ hồ sơ đều là `A`. Ở `R2`, người đăng nhập vẫn là `A` nhưng bản ghi trả về thuộc `B`. SOC cần rà soát `R2` trước và kiểm tra xem `A` có quyền xem hộ tại thời điểm đó hay không. Hai dòng log mô phỏng chưa có trường cho biết API key có xuất hiện trong response.

### 5.2 Correlation & Triage (Tương quan & Phân loại)

Dùng `request_id` để đối chiếu log ứng dụng với log xác thực và quyết định phân quyền tại cùng thời điểm. Với sự kiện đọc hồ sơ riêng thành công, so sánh `actor_id` lấy từ phiên phía máy chủ với `owner_id` của bản ghi thực sự trả về. Hai trường phải dùng cùng hệ định danh. Giá trị do trình duyệt gửi lên chỉ phản ánh đối tượng được yêu cầu.

Ưu tiên rà soát các sự kiện khác chủ hồ sơ có `api_key_in_response=true`. Đối chiếu `authz_decision`, phạm vi ủy quyền và IP nguồn trước khi kết luận. Để xác minh việc sử dụng khóa sau thời điểm lộ, tra cứu log API theo mã quản lý khóa. Chỉ ghi nhận cờ có hoặc không có khóa trong response. Tránh ghi khóa, cookie hoặc toàn bộ response vào log.

### 5.3 Detection Logic (SPL / KQL)

Hai truy vấn dưới đây tìm các phiên có request liên quan đến nhiều UUID. Kết quả là danh sách cần rà soát. Mã HTTP và số lượng UUID chưa đủ để kết luận dữ liệu đã bị lộ. Các truy vấn mẫu chưa chạy trên log thực tế.

[Splunk SPL](spl/profile-access-review.spl)

```spl
index=web_logs uri_path="/my-account" status=200
| rex field=uri_query "id=(?<requested_uuid>[0-9a-fA-F-]{36})"
| stats dc(requested_uuid) as unique_uuids values(requested_uuid) as uuids by session_id, src_ip
| where unique_uuids > 1
| table src_ip, session_id, unique_uuids, uuids
```

[KQL](kql/profile-access-review.kql)

```kql
WebAccessLogs
| where RequestUri has "/my-account?id=" and HttpStatusCode == 200
| extend RequestedUUID = extract(@"id=([0-9a-fA-F-]{36})", 1, RequestUri)
| summarize UniqueUUIDs = dcount(RequestedUUID), UUIDList = make_set(RequestedUUID) by SessionId, SrcIP, bin(TimeGenerated, 15m)
| where UniqueUUIDs > 1
```

### 5.4 Incident Response & Verification (Ứng cứu & Xác minh)

Xác minh quyền được ủy quyền tại thời điểm truy cập và phạm vi dữ liệu thực tế đã trả về. Nếu khóa đang dùng bị lộ, thu hồi khóa, cấp lại và rà soát log sử dụng. Sau khi sửa, xác nhận người dùng chỉ đọc được hồ sơ thuộc phạm vi được cấp quyền.
