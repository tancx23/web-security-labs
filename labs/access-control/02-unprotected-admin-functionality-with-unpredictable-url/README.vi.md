# AC-02 · Thiếu kiểm soát quyền tại trang quản trị có URL khó đoán

[English](README.md) | **Tiếng Việt** · [Access control](../README.md) · [Tóm tắt](summary.vi.md)

PortSwigger Web Security Academy · Unprotected admin functionality with unpredictable URL · Apprentice · **Solved**

## Phát hiện

Trang chủ ẩn liên kết **Admin panel** khi `isAdmin` có giá trị `false`. Dù vậy, trang quản trị vẫn hiển thị danh sách người dùng và ứng dụng xác nhận đã xóa tài khoản `carlos`. Việc ẩn liên kết và sử dụng URL khó đoán chưa bảo vệ được chức năng quản trị.

## Mục tiêu đánh giá

Khi giao diện ẩn liên kết quản trị, máy chủ có từ chối cả việc xem danh sách người dùng lẫn thao tác xóa tài khoản không? Đây là hai quyền riêng biệt trong cơ chế kiểm soát truy cập theo chiều dọc.

## Bằng chứng

### 1. Phân tích điều kiện hiển thị liên kết quản trị

Thanh điều hướng trên trang chủ chỉ có **Home** và **My account**. Trong đoạn JavaScript tương ứng, biến `isAdmin` nhận giá trị `false`, nên nhánh tạo liên kết **Admin panel** không chạy. Phần định nghĩa liên kết vẫn nằm trong mã mà trình duyệt nhận được.

Quan sát này giải thích vì sao người dùng không thấy liên kết quản trị. Giá trị của biến JavaScript chưa cho biết máy chủ sẽ xử lý yêu cầu sử dụng chức năng quản trị như thế nào.

![Thanh điều hướng trên trang chủ và đoạn JavaScript quy định điều kiện hiển thị Admin panel.](evidence/AC-02-01-navigation.webp)

### 2. Đánh giá quyền xem danh sách người dùng

Mặc dù menu trên trang chủ không có liên kết quản trị, mục **Users** vẫn hiển thị hai tài khoản `wiener` và `carlos`. Như vậy, việc ẩn liên kết không ngăn được việc xem tên người dùng.

Bên cạnh mỗi tài khoản đều có liên kết **Delete**. Máy chủ vẫn có thể từ chối thao tác này ngay cả khi giao diện hiển thị liên kết.

![Danh sách ban đầu có hai tài khoản. Bên cạnh mỗi tên có một liên kết Delete.](evidence/AC-02-02-user-list.webp)

### 3. Đánh giá tác động của thao tác xóa

Sau thao tác xóa, ứng dụng hiển thị **User deleted successfully!**. Mục **Users** chỉ còn `wiener`, trong khi `carlos` không còn xuất hiện. Trạng thái **Solved** xác nhận mục tiêu của lab đã hoàn thành.

Thông báo không nêu tên tài khoản bị xóa. Việc so sánh hai danh sách giúp xác định chính xác tài khoản chịu tác động.

![Thông báo xóa thành công và danh sách sau thay đổi chỉ còn wiener.](evidence/AC-02-03-solved.webp)

## Nguyên nhân và tác động

Điều kiện `isAdmin` kiểm soát việc hiển thị liên kết trên trình duyệt. Máy chủ vẫn phải kiểm tra quyền đối với từng thao tác, kể cả khi URL khó đoán. Từ bằng chứng hiện có, chưa thể xác định máy chủ đã bỏ qua bước kiểm tra hay áp dụng sai chính sách.

Phạm vi ảnh hưởng đã xác nhận trong lab gồm lộ tên người dùng và xóa một tài khoản. Chưa có cơ sở mở rộng kết luận sang các chức năng quản trị khác.

## Khắc phục và tiêu chí nghiệm thu

Tách quyền xem danh sách khỏi quyền xóa tài khoản. Trước khi trả về dữ liệu hoặc ghi thay đổi, máy chủ phải xác định người thực hiện có quyền đối với thao tác và đối tượng cụ thể hay không. Mặc định từ chối nếu chưa xác định được quyền.

| Trường hợp nghiệm thu | Kết quả mong đợi |
| --- | --- |
| Người dùng không có quyền quản trị | Ứng dụng không trả danh sách và giữ nguyên dữ liệu tài khoản. |
| Người dùng chỉ có quyền xem | Ứng dụng chỉ hiển thị tài khoản trong phạm vi được cấp và từ chối thao tác xóa. |
| Quản trị viên có quyền xóa | Ứng dụng chỉ cho phép xóa tài khoản thuộc phạm vi quản lý. |

[OWASP · Kiểm soát quyền truy cập](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

## Phân tích SOC

**Ưu tiên phát hiện thao tác quản trị trái quyền, kể cả khi URL thay đổi.** Access log thông thường không cho biết người dùng có mở công cụ phát triển hay đọc JavaScript trong trình duyệt hay không. Cờ `isAdmin` trong ảnh cũng chưa xác định được danh tính mà máy chủ ghi nhận.

Bắt đầu từ sự kiện `user.delete` đã hoàn tất. Đối chiếu người thực hiện, tài khoản đích và quyền tại thời điểm xảy ra sự kiện. Dùng request ID của chính thao tác xóa để liên kết các nguồn. Nếu ứng dụng xử lý bất đồng bộ, cần thêm kết quả cuối cùng theo mã tác vụ. Sự kiện `user.list` giúp xác định phạm vi truy cập trước đó.

Các truy vấn dưới đây là mẫu tham khảo, chưa chạy trên Splunk với dữ liệu thực tế.

| Nguồn | Dữ liệu cần có | Câu hỏi cần trả lời |
| --- | --- | --- |
| Web server, reverse proxy hoặc WAF | Thời gian, website, IP nguồn, route, phương thức, HTTP status, request ID | Giao dịch nào được ghi nhận? WAF có ghi cả yêu cầu được phép không? |
| Audit log ứng dụng | Người thực hiện, thao tác, tài khoản đích, kết quả cuối cùng | Máy chủ đã trả dữ liệu hoặc hoàn tất thay đổi chưa? |
| Dịch vụ phân quyền và lịch sử cấp quyền | Quyết định, quyền theo đối tượng tại thời điểm sự kiện | Quyết định của ứng dụng có phù hợp với quyền được cấp không? |

### Chuẩn bị dữ liệu

- Trong **Splunk → Search & Reporting**, thay `web`, `app_audit`, `authz`, `app.example.com` và các trường mẫu theo hệ thống. Khi rà soát dữ liệu cũ, bỏ `earliest` và `latest` trong SPL rồi chọn khoảng thời gian tuyệt đối. Ba ảnh không cung cấp thời gian chính xác.
- `route_id` là tên route ổn định do ứng dụng hoặc gateway cung cấp. Hai giá trị mẫu cần ánh xạ theo cấu hình. Đường dẫn trong SPL 01 chỉ áp dụng cho phiên lab trong ảnh. Với `uri_path`, dùng đường dẫn đã tách query string.
- SPL 02 giả định mỗi bản ghi chứa thao tác `user.list` hoặc `user.delete`, kết quả cuối `success`, trạng thái `authenticated` hoặc `anonymous` và quyết định `allow` hoặc `deny`. Nếu log tách riêng, đối chiếu bằng SPL 03. Không dùng hành động cho phép của WAF thay cho quyết định của ứng dụng.
- `permission_at_event` là trường bổ sung từ nguồn lịch sử cấp quyền độc lập, cùng người, thao tác, đối tượng và thời điểm. Chỉ dùng `not_granted` khi nguồn này xác nhận không có quyền. Thiếu dữ liệu thì để trống. Không suy ra quyền từ `isAdmin` trong trình duyệt.

### SPL 01 · Dòng thời gian truy cập web

Rà soát giao dịch đã ghi nhận cho ứng dụng. Xác minh cách proxy tin cậy ghi IP người dùng. Ưu tiên route ID nếu có. Một IP dùng chung chưa đủ để xác định người thao tác.

[`01-web-timeline.spl`](spl/01-web-timeline.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
index=web url_domain="app.example.com" earliest=-30m latest=now
(route_id="admin.users" OR route_id="admin.users.delete" OR uri_path="/admin-digif4" OR uri_path="/admin-digif4/*")
| sort 0 _time
| table _time src url_domain route_id http_method uri_path status action request_id
```

</details>

### SPL 02 · Thao tác thành công có dấu hiệu sai quyền

Chạy độc lập với truy vấn web. Điều kiện đầu tiên khớp sẽ quyết định nhãn. Xem các cột còn lại để phát hiện thêm mâu thuẫn. Tách nhóm Review khỏi luồng cảnh báo sự cố.

[`02-audit-conflicts.spl`](spl/02-audit-conflicts.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
index=app_audit app="app.example.com" earliest=-15m latest=now
(operation="user.list" OR operation="user.delete") outcome="success"
| eval op=lower(trim(operation)), authn=lower(trim(coalesce(authn_state,"unknown"))), decision=lower(trim(coalesce(authz_decision,"unknown")))
| eval entitlement=lower(trim(coalesce(permission_at_event,"unknown"))), principal=trim(coalesce(actor_id,"-")), target=trim(coalesce(target_user,"-"))
| eval finding=case(
    decision="deny","DENY_WITH_SUCCESS",
    authn="anonymous","ANONYMOUS_SUCCESS",
    entitlement="not_granted","OUTSIDE_PERMISSION",
    decision!="allow" OR authn!="authenticated" OR in(principal,"","-","unknown") OR (op="user.delete" AND in(target,"","-","unknown")),"INCOMPLETE_AUDIT",
    entitlement!="granted","UNVERIFIED_PERMISSION",
    true(),"NO_CONFLICT")
| eval priority=case(in(finding,"INCOMPLETE_AUDIT","UNVERIFIED_PERMISSION"),"Review",finding="NO_CONFLICT","None",op="user.delete","High",true(),"Medium")
| where finding!="NO_CONFLICT"
| table _time app request_id src actor_id target_user op outcome authn decision entitlement finding priority
```

</details>

| Kết quả | Cách xử lý |
| --- | --- |
| `DENY_WITH_SUCCESS` | Kiểm tra quyết định từ chối và thao tác hoàn tất có cùng đối tượng và phạm vi hay không. |
| `ANONYMOUS_SUCCESS` | Xác minh ứng dụng thực sự ghi nhận người dùng ẩn danh. |
| `OUTSIDE_PERMISSION` | Đối chiếu kết quả với quyền được cấp tại thời điểm phát sinh, kể cả quyền được ủy quyền hoặc quyền khẩn cấp. |
| `INCOMPLETE_AUDIT` hoặc `UNVERIFIED_PERMISSION` | Kiểm tra dữ liệu bị thiếu. Chưa đủ căn cứ kết luận thao tác trái phép. |

**Gợi ý vận hành.** Có thể chạy SPL 02 mỗi 5 phút, tra cứu 15 phút gần nhất và điều chỉnh theo độ trễ log. Chống trùng bằng ID sự kiện audit duy nhất nếu có. Ưu tiên mâu thuẫn liên quan đến xóa tài khoản. Kiểm tra trạng thái tài khoản và lưu bằng chứng trước khi chuyển xử lý. Không ghi token hay cookie phiên vào log.

### SPL 03 · Đối chiếu giao dịch giữa các nguồn

Thay giá trị mẫu bằng request ID do hệ thống tin cậy tạo. Kiểm tra thêm thao tác, người thực hiện và tài khoản đích nếu một request có nhiều thao tác. Trùng thời gian chưa đủ để ghép sự kiện.

[`03-request-trace.spl`](spl/03-request-trace.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
((index=web url_domain="app.example.com") OR (index=authz app="app.example.com") OR (index=app_audit app="app.example.com"))
request_id="REPLACE_WITH_REQUEST_ID" earliest=-30m latest=now
| sort 0 _time
| table _time index request_id src route_id http_method uri_path status action actor_id target_user operation authn_state authz_decision outcome
```

</details>

### SPL 04 · Kiểm tra độ đầy đủ của log

Đếm số sự kiện thành công thiếu ID, quyết định hoặc dữ liệu quyền độc lập. Một sự kiện có thể thiếu nhiều trường. Nếu không có kết quả, cần đối chiếu tổng sự kiện tại ứng dụng và tình trạng thu thập log.

[`04-audit-coverage.spl`](spl/04-audit-coverage.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
index=app_audit app="app.example.com" earliest=-24h latest=now
(operation="user.list" OR operation="user.delete") outcome="success"
| eval has_id=if(in(trim(coalesce(request_id,"-")),"","-","unknown"),0,1)
| eval has_decision=if(in(lower(trim(authz_decision)),"allow","deny"),1,0)
| eval has_permission=if(in(lower(trim(permission_at_event)),"granted","not_granted"),1,0)
| stats count AS events sum(has_id) AS linked sum(has_decision) AS decisions sum(has_permission) AS entitlements BY app operation
| eval missing_id=events-linked, missing_decision=events-decisions, missing_permission=events-entitlements
| table app operation events missing_id missing_decision missing_permission
```

</details>

### SPL 05 · Kiểm tra phân loại bằng dữ liệu giả lập

Chạy riêng truy vấn này trong Splunk. Kỳ vọng 8 dòng PASS. Mẫu kiểm tra cách phân loại và loại trừ thao tác thất bại. Mẫu không kiểm tra được ánh xạ trường hay độ phủ của log thật.

[`05-self-check.spl`](spl/05-self-check.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
| makeresults count=8
| streamstats count AS n
| eval operation=if(n=2 OR n=7,"user.list","user.delete"), outcome=if(n=8,"failure","success")
| eval actor_id=if(n=2,null(),"sample-actor"), target_user=if(n=4 OR operation="user.list",null(),"sample-target")
| eval authn_state=if(n=2,"anonymous","authenticated"), authz_decision=case(n=1 OR n=8,"deny",n=7,null(),true(),"allow")
| eval permission_at_event=case(n=3,"not_granted",n=5,null(),true(),"granted")
| eval expected=case(n=1,"DENY_WITH_SUCCESS",n=2,"ANONYMOUS_SUCCESS",n=3,"OUTSIDE_PERMISSION",n=4 OR n=7,"INCOMPLETE_AUDIT",n=5,"UNVERIFIED_PERMISSION",n=6,"NO_CONFLICT",n=8,"EXCLUDED")
| eval op=lower(trim(operation)), authn=lower(trim(coalesce(authn_state,"unknown"))), decision=lower(trim(coalesce(authz_decision,"unknown")))
| eval entitlement=lower(trim(coalesce(permission_at_event,"unknown"))), principal=trim(coalesce(actor_id,"-")), target=trim(coalesce(target_user,"-"))
| eval finding=case(
    decision="deny","DENY_WITH_SUCCESS",
    authn="anonymous","ANONYMOUS_SUCCESS",
    entitlement="not_granted","OUTSIDE_PERMISSION",
    decision!="allow" OR authn!="authenticated" OR in(principal,"","-","unknown") OR (op="user.delete" AND in(target,"","-","unknown")),"INCOMPLETE_AUDIT",
    entitlement!="granted","UNVERIFIED_PERMISSION",
    true(),"NO_CONFLICT")
| eval priority=case(in(finding,"INCOMPLETE_AUDIT","UNVERIFIED_PERMISSION"),"Review",finding="NO_CONFLICT","None",op="user.delete","High",true(),"Medium")
| eval actual=if(outcome="success",finding,"EXCLUDED")
| eval result=if(actual=expected,"PASS","FAIL")
| table n operation outcome expected actual result
```

</details>

### Tài liệu giám sát

- [OWASP · Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Splunk · CIM Web](https://help.splunk.com/en/splunk-cloud-platform/common-information-model/8.5/data-models/web)
- [Splunk · Comparison and conditional functions](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/evaluation-functions/comparison-and-conditional-functions)
- [Splunk · makeresults](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/search-commands/makeresults)
