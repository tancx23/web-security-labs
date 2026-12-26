# AC-01 · Thiếu kiểm soát quyền tại trang quản trị

[English](README.md) | **Tiếng Việt** · [Access control](../README.md) · [Tóm tắt](summary.vi.md)

PortSwigger Web Security Academy · Unprotected admin functionality · Apprentice · **Solved**

## Phát hiện

Trang quản trị để lộ danh sách người dùng và cho phép xóa tài khoản `carlos` trong phạm vi lab. Tệp `robots.txt` có chứa đường dẫn quản trị. Tác động đáng chú ý nhất là ứng dụng đã chấp nhận thay đổi dữ liệu người dùng.

## Mục tiêu đánh giá

Việc lộ đường dẫn quản trị ảnh hưởng đến dữ liệu người dùng ở mức nào? Đánh giá tập trung vào hai quyền riêng biệt trong cơ chế kiểm soát truy cập theo chiều dọc, gồm quyền xem danh sách và quyền xóa tài khoản.

## Bằng chứng

### 1. Phân biệt việc lộ đường dẫn với lỗi phân quyền

Phản hồi của `robots.txt` có mã `HTTP/2 200 OK`. Chỉ thị `Disallow` đề cập đến khu vực quản trị. Theo [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html#section-3), chỉ thị này hướng dẫn trình thu thập dữ liệu web. Mã 200 ở đây chỉ xác nhận máy chủ đã trả về tệp văn bản.

Đường dẫn xuất hiện trong nội dung công khai. Riêng chi tiết này chưa chứng minh người dùng có thể đọc dữ liệu quản trị.

![Phản hồi văn bản của robots.txt với chỉ thị Disallow được đánh dấu. Giá trị cookie phiên đã được che.](evidence/AC-01-00-robots.webp)

### 2. Xác nhận phạm vi dữ liệu được hiển thị

Trong phần **Render** của Burp Suite, mục **Users** liệt kê hai tài khoản `wiener` và `carlos`. Phần yêu cầu hiển thị trong ảnh không có trường `Cookie` hoặc `Authorization`. Ứng dụng đã trả về tên tài khoản trong nội dung trang.

Mỗi tài khoản có một liên kết **Delete**. Việc hiển thị liên kết cho thấy giao diện có chức năng xóa, nhưng máy chủ vẫn có thể từ chối khi xử lý thao tác này.

![Burp Suite hiển thị danh sách gồm wiener và carlos khi lab còn ở trạng thái Not solved.](evidence/AC-01-01-user-list.webp)

### 3. Xác nhận tác động lên tài khoản

Ứng dụng trả về thông báo **User deleted successfully!**. So với danh sách ban đầu, `carlos` đã biến mất và `wiener` vẫn còn. Đồng thời, trạng thái lab chuyển từ **Not solved** sang **Solved**.

Sự thay đổi cụ thể trên danh sách, cùng với thông báo của ứng dụng, xác nhận thao tác xóa đã có hiệu lực trong lab.

![Trang kết quả xác nhận xóa thành công. Danh sách chỉ còn wiener và trạng thái lab là Solved.](evidence/AC-01-02-lab-solved.webp)

## Nguyên nhân và tác động

Lỗi nằm ở việc ứng dụng chưa giới hạn hiệu quả quyền xem và xóa tài khoản ở phía máy chủ. Việc bỏ đường dẫn khỏi `robots.txt` chỉ thay đổi thông tin công khai về trang quản trị.

Hai tác động đã ghi nhận là lộ tên tài khoản và thay đổi trái phép dữ liệu người dùng. Trên hệ thống thực tế, tài khoản bị xóa có thể mất quyền truy cập dịch vụ.

## Khắc phục và tiêu chí nghiệm thu

Tách quyền xem danh sách khỏi quyền xóa tài khoản. Trước khi trả về dữ liệu hoặc ghi thay đổi, máy chủ phải xác định người thực hiện có quyền đối với thao tác và đối tượng cụ thể hay không. Mặc định từ chối nếu chưa xác định được quyền.

| Trường hợp nghiệm thu | Kết quả mong đợi |
| --- | --- |
| Người dùng không có quyền quản trị | Ứng dụng không trả danh sách và giữ nguyên dữ liệu tài khoản. |
| Người dùng chỉ có quyền xem | Ứng dụng chỉ hiển thị tài khoản trong phạm vi được cấp và từ chối thao tác xóa. |
| Quản trị viên có quyền xóa | Ứng dụng chỉ cho phép xóa tài khoản thuộc phạm vi quản lý. |

[OWASP · Kiểm soát quyền truy cập](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

## Phân tích SOC

**Ưu tiên xác minh sự kiện xóa tài khoản.** Mã 200 trong ảnh đầu thuộc về `robots.txt`. IP truy cập tệp này có thể là crawler hợp lệ hoặc IP dùng chung. Ngay cả khi cùng IP xuất hiện trên trang quản trị, vẫn cần xác minh ai đã thực hiện thao tác xóa và người đó có quyền gì tại thời điểm xảy ra sự kiện.

Trong audit log, xác định thao tác `user.delete` đã hoàn tất với tài khoản đích tương ứng. Dùng request ID của thao tác xóa để đối chiếu quyết định phân quyền. Lần tải lại danh sách có thể có ID khác. Nếu các nguồn thiếu ID chung, chỉ dùng IP, thời gian và user-agent để khoanh vùng.

Các truy vấn dưới đây là mẫu tham khảo, chưa chạy trên Splunk với dữ liệu thực tế.

| Nguồn | Bằng chứng có thể thu thập | Giới hạn |
| --- | --- | --- |
| Web server, reverse proxy hoặc WAF | IP nguồn, website, đường dẫn, thời gian, phương thức, mã HTTP, hành động WAF | WAF chỉ ghi sự kiện bị chặn có thể bỏ sót toàn bộ yêu cầu được phép. HTTP 200 có thể trả về trang đăng nhập. |
| Audit log của ứng dụng | Thao tác, người thực hiện, tài khoản đích, kết quả sau khi ghi dữ liệu | Với thao tác bất đồng bộ, cần kết quả hoàn tất thay vì trạng thái tiếp nhận. |
| Dịch vụ xác thực và phân quyền | Trạng thái xác thực, quyết định cho phép hoặc từ chối đối với đúng thao tác và đối tượng | Quyền hiện tại có thể khác quyền khi sự kiện xảy ra. |

### Chuẩn bị dữ liệu

1. Trong **Splunk → Search & Reporting**, thay `web`, `app_audit`, `authz` và `app.example.com` bằng index và định danh ứng dụng thực tế. Khi điều tra dữ liệu cũ, bỏ `earliest` và `latest` trong SPL rồi chọn khoảng thời gian tuyệt đối trên giao diện. Ảnh không có thời gian đủ để xác định khoảng tìm kiếm.
2. Ánh xạ `src` từ địa chỉ client đáng tin cậy tại proxy, `url_domain` từ website đích, `uri_path` từ đường dẫn đã tách query string. Trường `host` trong Splunk có thể là tên thiết bị gửi log. Kiểm tra các field đã được trích xuất trên một sự kiện mẫu.
3. Quy ước audit bên dưới dùng `operation=user.list|user.delete`, `outcome=success|failure`, `authn_state=authenticated|anonymous`, `authz_decision=allow|deny`. Dùng `actor_id` cho người thao tác và `target_user` cho tài khoản bị tác động. Các tên và giá trị này là ví dụ. Không lấy `action=allow` của WAF làm quyết định phân quyền ứng dụng.

### SPL 01 · Dựng dòng thời gian web

Tìm giao dịch trong phạm vi lab. Đọc từng dòng theo thời gian, kiểm tra IP, user-agent và mã phản hồi. Có thể lọc thêm theo IP đã xác minh. Đường dẫn trong mẫu lấy từ ảnh, cần thay bằng tuyến quản trị của ứng dụng được giám sát.

[`01-web-timeline.spl`](spl/01-web-timeline.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
index=web url_domain="app.example.com" earliest=-30m latest=now
(uri_path="/robots.txt" OR uri_path="/administrator-panel" OR uri_path="/administrator-panel/*")
| sort 0 _time
| table _time src url_domain http_method uri_path status action user http_user_agent request_id
```

</details>

### SPL 02 · Rà soát chuỗi truy cập trong 5 phút

Tìm giao dịch khu vực quản trị có lần tải thành công tệp chỉ dẫn trước đó trên cùng website, cùng IP, cách nhau trên 0 đến 300 giây. Kết quả vẫn giữ 401, 403 và chuyển hướng để phân loại. Đây là tín hiệu phục vụ điều tra, mức ưu tiên thấp. IP dùng chung qua NAT, crawler và công cụ giám sát có thể tạo kết quả trùng. Nếu không thấy chuỗi này, vẫn chạy SPL 03 độc lập.

[`02-web-sequence.spl`](spl/02-web-sequence.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
index=web url_domain="app.example.com" earliest=-15m latest=now
(uri_path="/robots.txt" OR uri_path="/administrator-panel" OR uri_path="/administrator-panel/*")
| where isnotnull(src) AND src!="" AND src!="-"
| eval path=mvindex(split(uri_path,"?"),0)
| eval robots_ts=if(path="/robots.txt" AND tostring(status)="200",_time,null())
| sort 0 _time
| streamstats current=f max(robots_ts) AS prior_robots BY src url_domain
| eval gap_sec=_time-prior_robots
| where match(path,"^/administrator-panel(/|$)") AND gap_sec>0 AND gap_sec<=300
| eval robots_time=strftime(prior_robots,"%Y-%m-%d %H:%M:%S %z")
| table _time robots_time gap_sec src url_domain http_method path status action http_user_agent request_id
```

</details>

### SPL 03 · Phát hiện thao tác thành công có dấu hiệu sai quyền

Mẫu yêu cầu mỗi bản ghi audit chứa kết quả cuối cùng và ngữ cảnh phân quyền của cùng thao tác. Nếu quyết định nằm ở nguồn riêng, dùng SPL 04 để đối chiếu trước khi phân loại. Với lab này, cả xem và xóa đều yêu cầu xác thực. Điều chỉnh quy tắc theo chính sách ứng dụng.

[`03-audit-review.spl`](spl/03-audit-review.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
index=app_audit app="app.example.com" earliest=-15m latest=now
(operation="user.list" OR operation="user.delete") outcome="success"
| eval op=lower(trim(operation)), decision=lower(trim(coalesce(authz_decision,"unknown"))), identity=lower(trim(coalesce(authn_state,"unknown")))
| eval principal=trim(coalesce(actor_id,"unknown")), target=trim(coalesce(target_user,"unknown"))
| eval reason=case(
    decision="deny" OR decision="denied", "DENY_WITH_SUCCESS",
    identity="anonymous" OR identity="unauthenticated", "ANONYMOUS_SUCCESS",
    decision!="allow" OR identity!="authenticated" OR in(principal,"","-","unknown") OR (op="user.delete" AND in(target,"","-","unknown")), "INCOMPLETE_AUDIT",
    true(), "NO_CONFLICT")
| where reason!="NO_CONFLICT"
| eval priority=case(reason="INCOMPLETE_AUDIT","Review",op="user.delete","High",true(),"Medium")
| table _time app request_id src actor_id target_user operation outcome identity decision reason priority
```

</details>

### SPL 04 · Đối chiếu một giao dịch giữa các nguồn

Thay `REPLACE_WITH_REQUEST_ID` bằng ID giao dịch do hệ thống tin cậy sinh ra. Đối chiếu cùng ứng dụng, thao tác, người thực hiện và tài khoản đích. Nếu một request có nhiều thao tác, đối chiếu thêm mã thao tác. Nếu thiếu ID chung, dùng thời gian, IP và tài khoản để khoanh vùng rồi ghi rõ mức độ chưa chắc chắn.

[`04-request-trace.spl`](spl/04-request-trace.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
((index=web url_domain="app.example.com") OR (index=app_audit app="app.example.com") OR (index=authz app="app.example.com"))
request_id="REPLACE_WITH_REQUEST_ID" earliest=-30m latest=now
| sort 0 _time
| table _time index request_id src http_method uri_path status action actor_id target_user operation authn_state authz_decision outcome
```

</details>

### Xử lý kết quả

| Kết quả SPL 03 | Cách xử lý đề xuất |
| --- | --- |
| `DENY_WITH_SUCCESS` | Ưu tiên cao với thao tác xóa. Xác minh quyết định từ chối áp dụng cho đúng thao tác đã hoàn tất, kiểm tra trạng thái tài khoản và chuyển điều tra nếu có mâu thuẫn thực sự. |
| `ANONYMOUS_SUCCESS` | Kiểm tra ứng dụng có ghi nhận rõ danh tính ẩn danh hay không. Phân biệt với trường hợp thiếu dữ liệu hoặc tài khoản dịch vụ. |
| `INCOMPLETE_AUDIT` | Yêu cầu bổ sung dữ liệu còn thiếu. Chưa đủ căn cứ kết luận xóa trái phép. |
| Không có kết quả | Kiểm tra nguồn log, độ trễ, trường và giá trị ánh xạ. Nếu chính sách cấp quyền sai nhưng vẫn ghi `allow`, cần kiểm tra độc lập quyền theo vai trò và phạm vi tài nguyên tại thời điểm xảy ra sự kiện. |

**Gợi ý vận hành.** Trước khi bật cảnh báo, kiểm tra lưu lượng thông thường. Có thể chạy SPL 02 và 03 mỗi 5 phút với cửa sổ 15 phút, điều chỉnh theo độ trễ thực tế. Chống trùng theo ứng dụng, request ID, thao tác và đối tượng nếu đủ trường. Tách cảnh báo thiếu dữ liệu khỏi cảnh báo sai quyền. Chỉ dùng `sort 0` sau khi giới hạn website, đường dẫn và thời gian.

### SPL 05 · Kiểm tra phân loại bằng dữ liệu giả lập

Truy vấn này chạy độc lập bằng `makeresults`. Kỳ vọng 6 dòng gồm `sample-1` mâu thuẫn quyền, `sample-2` và `sample-5` thao tác ẩn danh, `sample-3`, `sample-6` và `sample-7` thiếu dữ liệu. Hai mẫu còn lại là thao tác thất bại và thao tác hợp lệ. Dữ liệu giả lập chỉ kiểm tra logic phân loại.

[`05-audit-self-check.spl`](spl/05-audit-self-check.spl)

<details>
<summary>Xem truy vấn SPL</summary>

```spl
| makeresults count=8
| streamstats count AS n
| eval app="app.example.com", request_id="sample-" . tostring(n), actor_id=if(n=2 OR n=3,null(),"sample-operator"), target_user=if(n=6,null(),"sample-account")
| eval operation=if(n=5,"user.list","user.delete"), outcome=if(n=4,"failure","success")
| eval authz_decision=case(n=1 OR n=4,"deny",n=3 OR n=7,null(),true(),"allow"), authn_state=case(n=2 OR n=5,"anonymous",n=3,null(),true(),"authenticated")
| search (operation="user.list" OR operation="user.delete") outcome="success"
| eval op=lower(trim(operation)), decision=lower(trim(coalesce(authz_decision,"unknown"))), identity=lower(trim(coalesce(authn_state,"unknown")))
| eval principal=trim(coalesce(actor_id,"unknown")), target=trim(coalesce(target_user,"unknown"))
| eval reason=case(
    decision="deny" OR decision="denied", "DENY_WITH_SUCCESS",
    identity="anonymous" OR identity="unauthenticated", "ANONYMOUS_SUCCESS",
    decision!="allow" OR identity!="authenticated" OR in(principal,"","-","unknown") OR (op="user.delete" AND in(target,"","-","unknown")), "INCOMPLETE_AUDIT",
    true(), "NO_CONFLICT")
| where reason!="NO_CONFLICT"
| eval priority=case(reason="INCOMPLETE_AUDIT","Review",op="user.delete","High",true(),"Medium")
| table _time app request_id src actor_id target_user operation outcome identity decision reason priority
```

</details>

### Tài liệu giám sát

- [OWASP · Ghi nhật ký ứng dụng](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Splunk · CIM Web](https://help.splunk.com/en/splunk-cloud-platform/common-information-model/8.5/data-models/web)
- [Splunk · streamstats](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/search-commands/streamstats)
- [Splunk · sort](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.3/search-commands/sort)
