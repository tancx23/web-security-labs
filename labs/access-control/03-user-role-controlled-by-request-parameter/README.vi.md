# AC-03 · Vertical Privilege Escalation do ứng dụng tin cậy role trong cookie

[English](README.md) | **Tiếng Việt** · [Access control](../README.md) · [Tóm tắt](summary.vi.md)

PortSwigger Web Security Academy · User role controlled by request parameter · Apprentice · **Solved**

## Phát hiện

Server dựa vào role trong cookie do client gửi để cấp quyền quản trị. Vì vậy, tài khoản thông thường `wiener` có thể sử dụng chức năng quản lý người dùng. Lỗi **Broken Access Control** này dẫn đến **Vertical Privilege Escalation**. Trong lab, `wiener` có thể xem danh sách người dùng và xóa tài khoản `carlos`.

## Mục tiêu đánh giá

Đánh giá cơ chế **access control** của ứng dụng đối với hai chức năng quản trị, gồm xem danh sách người dùng và xóa tài khoản.

## Bằng chứng

### 1. Giao diện ban đầu của tài khoản wiener

Sau khi đăng nhập bằng tài khoản `wiener`, trang **My Account** hiển thị ba mục **Home**, **My account** và **Log out**. Trong HTTP request mà Burp Suite ghi lại, role và session ID nằm trong hai cookie riêng biệt.

![Ảnh 1. Trang tài khoản của wiener ở trạng thái ban đầu, chưa có liên kết quản trị.](evidence/AC-03-01-account.webp)

### 2. Liên kết Admin panel xuất hiện trong cùng session

Hai request trong Burp Suite có cùng username và session ID nhưng khác nhau ở thông tin role. Trong response thứ hai, thanh điều hướng có thêm liên kết **Admin panel**.

![Ảnh 2. Burp Suite hiển thị liên kết Admin panel trên trang tài khoản của wiener.](evidence/AC-03-02-navigation.webp)

Trên trình duyệt, **Admin panel** xuất hiện bên cạnh **My account**. Trang cá nhân vẫn hiển thị username `wiener` như ở ảnh 1.

![Ảnh 3. Trình duyệt hiển thị đồng thời username wiener và liên kết Admin panel.](evidence/AC-03-03-browser.webp)

### 3. Trang quản trị hiển thị danh sách người dùng

Trang **Users** liệt kê hai tài khoản `wiener` và `carlos`, mỗi tài khoản có một liên kết **Delete**. Như vậy, ứng dụng đã trả về dữ liệu quản lý người dùng cho tài khoản thông thường. Danh sách này cũng là cơ sở để xác định tài khoản nào bị ảnh hưởng sau thao tác xóa.

![Ảnh 4. Danh sách người dùng trước khi thay đổi gồm wiener và carlos.](evidence/AC-03-04-users.webp)

### 4. Kết quả xóa tài khoản carlos

Ứng dụng hiển thị thông báo **User deleted successfully!**. Đối chiếu với ảnh 4, danh sách **Users** chỉ còn `wiener`. Việc xóa thành công tài khoản `carlos` xác nhận người dùng thông thường đã thực hiện được thao tác dành cho admin.

![Ảnh 5. Thông báo xóa thành công và danh sách chỉ còn wiener.](evidence/AC-03-05-result.webp)

*Bản công khai đã che giá trị cookie, email và lab instance ID trong các ảnh minh chứng.*

## Nguyên nhân và tác động

**Authentication** xác định người dùng là ai. **Authorization** quyết định người dùng được phép thực hiện thao tác nào trên từng tài nguyên. Trong lab, ứng dụng vẫn nhận diện tài khoản là `wiener`. Lỗi nằm ở bước authorization vì server tin cậy role do client gửi để cấp quyền quản trị.

Ảnh 4 cho thấy cookie có hai thuộc tính `HttpOnly` và `Secure`. `HttpOnly` hạn chế JavaScript đọc cookie, còn `Secure` giới hạn việc gửi cookie qua HTTPS. Cả hai đều không xác nhận người dùng có quyền admin.

Trong lab, ứng dụng đã để lộ username và cho phép xóa một tài khoản. Trên hệ thống thực tế, người bị ảnh hưởng có thể mất quyền truy cập dịch vụ. Chưa có bằng chứng cho thấy role của `wiener` đã thay đổi vĩnh viễn hoặc toàn bộ hệ thống bị kiểm soát.

## Khắc phục và tiêu chí nghiệm thu

Sau bước authentication, server cần lấy quyền của tài khoản từ nguồn đáng tin cậy và thực hiện authorization cho từng request. Quyền xem danh sách và quyền xóa tài khoản cần được kiểm tra riêng theo phạm vi quản lý. Áp dụng nguyên tắc **deny by default** khi chưa xác định được quyền.

| Trường hợp | Kết quả mong đợi |
| --- | --- |
| Standard user | Không nhận dữ liệu quản trị. Các tài khoản khác giữ nguyên trạng thái. |
| Read-only user | Chỉ thấy các tài khoản trong phạm vi được cấp. Server từ chối request xóa tài khoản. |
| Admin | Chỉ có thể thay đổi tài khoản thuộc phạm vi quản lý. |
| Role do client gửi không khớp với role đã cấp | Server không cấp thêm quyền cho tài khoản. |

[OWASP · Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [OWASP · Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

## Phân tích SOC

**Ưu tiên điều tra** các thao tác xóa thành công khi lịch sử cấp quyền xác nhận người thực hiện không có quyền xóa tài khoản đích tại thời điểm đó. Nếu chỉ ghi nhận **role mismatch**, cần kiểm tra xem role có vừa thay đổi hay session còn lưu thông tin cũ hay không.

### Đối chiếu nguồn log

| Nguồn | Cách sử dụng |
| --- | --- |
| Web server hoặc WAF | Dựng timeline và xác định request ID. Response có HTTP status code 200 có thể chỉ chứa trang thông báo. WAF action `allow` chỉ phản ánh quyết định lọc lưu lượng. |
| Application audit log | Xác định người thực hiện, tài khoản đích, thao tác và kết quả cuối cùng. Với tác vụ bất đồng bộ, đối chiếu kết quả theo job ID. |
| Authorization service và lịch sử cấp quyền | Kiểm tra quyền theo tài khoản, thao tác, đối tượng và thời điểm. Tính cả quyền tạm thời hoặc được ủy quyền. |

Với trường hợp này, bắt đầu từ event xóa tài khoản đích `carlos`. Xác định người thực hiện qua field `actor_id` trong audit log. Username `wiener` trên giao diện chưa đủ để quy kết một event cụ thể. Ảnh chụp không có timestamp, HTTP status code hay request ID của thao tác xóa.

### Quy ước dữ liệu cho Splunk

Thay các index `web`, `app_audit`, `authz` và tên ứng dụng `app.example.com` theo môi trường. Để rà soát một sự kiện cũ, bỏ giới hạn `earliest` và `latest` trong truy vấn rồi chọn khoảng thời gian tương ứng. Các truy vấn dưới đây là mẫu, chưa chạy trên Splunk thực tế.

- `operation` nhận `user.list` hoặc `user.delete`. Field `outcome` phản ánh kết quả nghiệp vụ cuối cùng. `actor_id` là người thực hiện và `target_user` là tài khoản đích.
- `authz_decision` ghi kết quả authorization là `allow` hoặc `deny`. Field `permission_at_event` nhận `granted` hoặc `not_granted` từ nguồn cấp quyền độc lập. Thiếu dữ liệu thì để trống.
- `role_mismatch` là field đề xuất do server tạo khi so sánh role từ client với role đã cấp. Chỉ ghi `yes`, `no` hoặc để trống nếu không so sánh được. Không ghi toàn bộ `Cookie` header, session ID hoặc token vào log.

### SPL 01 · Timeline truy cập web

Sắp xếp các request theo timestamp. Dùng client IP do proxy tin cậy xác định và URI path đã tách query string. Nhiều người dùng có thể dùng chung một IP.

[`01-web-timeline.spl`](spl/01-web-timeline.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
index=web url_domain="app.example.com" earliest=-30m latest=now
(uri_path="/my-account" OR uri_path="/admin" OR uri_path="/admin/*")
| sort 0 _time
| table _time src url_domain http_method uri_path status action user request_id
```

</details>

### SPL 02 · Đối chiếu kết quả với quyền thực tế

SPL 02 chạy độc lập với SPL 01. Mỗi event cần có kết quả nghiệp vụ và quyết định authorization của cùng thao tác. Nếu hai nguồn log tách riêng, dùng SPL 03 để đối chiếu. Điều kiện đầu tiên khớp sẽ quyết định nhãn.

[`02-role-conflicts.spl`](spl/02-role-conflicts.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
index=app_audit app="app.example.com" earliest=-15m latest=now
(operation="user.list" OR operation="user.delete")
| eval op=lower(trim(operation)), result=lower(trim(coalesce(outcome,"unknown")))
| eval decision=lower(trim(coalesce(authz_decision,"unknown"))), entitlement=lower(trim(coalesce(permission_at_event,"unknown")))
| eval mismatch=lower(trim(coalesce(role_mismatch,"unknown"))), actor=trim(coalesce(actor_id,"-")), target=trim(coalesce(target_user,"-"))
| eval finding=case(
    result="success" AND decision="deny","DENY_WITH_SUCCESS",
    result="success" AND entitlement="not_granted","OUTSIDE_PERMISSION",
    result="success" AND mismatch="yes","MISMATCH_WITH_SUCCESS",
    result="success" AND (decision!="allow" OR entitlement!="granted" OR in(actor,"","-","unknown") OR (op="user.delete" AND in(target,"","-","unknown"))),"REVIEW_CONTEXT",
    result="denied" AND mismatch="yes","MISMATCH_DENIED",
    mismatch="yes","MISMATCH_OTHER",
    true(),"NO_MATCH")
| eval priority=case(in(finding,"NO_MATCH","REVIEW_CONTEXT","MISMATCH_OTHER"),"Review",finding="MISMATCH_DENIED","Low",finding="MISMATCH_WITH_SUCCESS","Medium",op="user.delete","High",true(),"Medium")
| where finding!="NO_MATCH"
| table _time app request_id src actor_id target_user op result decision entitlement mismatch finding priority
```

</details>

| Kết quả | Nhận định và xử lý |
| --- | --- |
| `DENY_WITH_SUCCESS` hoặc `OUTSIDE_PERMISSION` | Ưu tiên điều tra thao tác xóa. Xác minh kết quả cuối, phạm vi quyền, ủy quyền và thời gian trước khi chuyển xử lý. |
| `MISMATCH_WITH_SUCCESS` | Thao tác thành công dù có role mismatch. Kiểm tra quyền thực tế và các thay đổi gần thời điểm phát sinh. |
| `MISMATCH_DENIED` | Server đã từ chối thao tác. Kiểm tra xem có event thành công sau đó hay không. |
| `REVIEW_CONTEXT` hoặc `MISMATCH_OTHER` | Thiếu dữ liệu hoặc chưa rõ kết quả. Chưa đủ căn cứ xác nhận sự cố. |

Người dùng có thể vẫn có quyền hợp lệ dù client còn lưu role cũ. Tách các trường hợp thiếu dữ liệu khỏi cảnh báo sự cố. Khi các khoảng tìm kiếm chồng lấn, loại bỏ bản ghi trùng theo audit event ID.

### SPL 03 · Đối chiếu request giữa các nguồn log

Thay giá trị mẫu bằng request ID của thao tác gốc. Nếu một request ID gắn với nhiều event, đối chiếu thêm người thực hiện, thao tác và đối tượng. Khi tải lại trang, trình duyệt tạo request mới có thể mang ID khác.

[`03-request-trace.spl`](spl/03-request-trace.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
((index=web url_domain="app.example.com") OR (index=authz app="app.example.com") OR (index=app_audit app="app.example.com"))
request_id="REPLACE_WITH_REQUEST_ID" earliest=-30m latest=now
| sort 0 _time
| table _time index request_id src http_method uri_path status action actor_id target_user operation role_mismatch permission_at_event authz_decision outcome
```

</details>

### SPL 04 · Đánh giá mức độ đầy đủ của dữ liệu

Một event có thể thiếu nhiều field. Nếu tất cả event đều thiếu kết quả so sánh role, chưa thể đánh giá dấu hiệu role mismatch. Khi truy vấn không trả về dòng nào, cần kiểm tra tình trạng thu thập log.

[`04-coverage.spl`](spl/04-coverage.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
index=app_audit app="app.example.com" earliest=-24h latest=now
(operation="user.list" OR operation="user.delete")
| eval no_id=if(in(trim(coalesce(request_id,"-")),"","-","unknown"),1,0)
| eval no_compare=if(in(lower(trim(role_mismatch)),"yes","no"),0,1)
| eval no_permission=if(in(lower(trim(permission_at_event)),"granted","not_granted"),0,1)
| eval no_decision=if(in(lower(trim(authz_decision)),"allow","deny"),0,1)
| stats count AS events sum(no_id) AS missing_id sum(no_compare) AS missing_comparison sum(no_permission) AS missing_entitlement sum(no_decision) AS missing_decision BY app operation
```

</details>

### SPL 05 · Kiểm tra phân loại bằng event giả lập

Truy vấn chạy độc lập, không cần index. Kết quả kỳ vọng gồm 8 dòng PASS. Mẫu số 7 là thao tác xóa hợp lệ mà SPL 02 loại ra khỏi kết quả. Bộ mẫu chỉ kiểm tra logic phân loại, chưa đánh giá field extraction hay độ phủ log thực tế.

[`05-self-check.spl`](spl/05-self-check.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
| makeresults count=8
| streamstats count AS n
| eval operation=if(n=6 OR n=8,"user.list","user.delete"), actor_id="demo-actor", target_user=if(operation="user.delete","demo-target",null())
| eval outcome=case(n=5,"denied",n=6,"failure",true(),"success")
| eval authz_decision=if(n=1 OR n=5,"deny","allow"), permission_at_event=case(n=2 OR n=8,"not_granted",n=4,null(),true(),"granted")
| eval role_mismatch=if(in(n,2,3,5,6),"yes","no")
| eval expected=case(n=1,"DENY_WITH_SUCCESS",n=2 OR n=8,"OUTSIDE_PERMISSION",n=3,"MISMATCH_WITH_SUCCESS",n=4,"REVIEW_CONTEXT",n=5,"MISMATCH_DENIED",n=6,"MISMATCH_OTHER",n=7,"NO_MATCH")
| eval op=lower(trim(operation)), result=lower(trim(coalesce(outcome,"unknown")))
| eval decision=lower(trim(coalesce(authz_decision,"unknown"))), entitlement=lower(trim(coalesce(permission_at_event,"unknown")))
| eval mismatch=lower(trim(coalesce(role_mismatch,"unknown"))), actor=trim(coalesce(actor_id,"-")), target=trim(coalesce(target_user,"-"))
| eval finding=case(
    result="success" AND decision="deny","DENY_WITH_SUCCESS",
    result="success" AND entitlement="not_granted","OUTSIDE_PERMISSION",
    result="success" AND mismatch="yes","MISMATCH_WITH_SUCCESS",
    result="success" AND (decision!="allow" OR entitlement!="granted" OR in(actor,"","-","unknown") OR (op="user.delete" AND in(target,"","-","unknown"))),"REVIEW_CONTEXT",
    result="denied" AND mismatch="yes","MISMATCH_DENIED",
    mismatch="yes","MISMATCH_OTHER",
    true(),"NO_MATCH")
| eval priority=case(in(finding,"NO_MATCH","REVIEW_CONTEXT","MISMATCH_OTHER"),"Review",finding="MISMATCH_DENIED","Low",finding="MISMATCH_WITH_SUCCESS","Medium",op="user.delete","High",true(),"Medium")
| eval check_result=if(finding=expected,"PASS","FAIL")
| table n operation outcome expected finding priority check_result
```

</details>

### Tài liệu giám sát

- [OWASP · Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Splunk · CIM Web](https://help.splunk.com/en/splunk-cloud-platform/common-information-model/8.5/data-models/web)
- [Splunk · Comparison and conditional functions](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/evaluation-functions/comparison-and-conditional-functions)
- [Splunk · makeresults](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/search-commands/makeresults)
