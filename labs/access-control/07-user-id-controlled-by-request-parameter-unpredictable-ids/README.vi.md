# AC-07 · User ID controlled by request parameter, with unpredictable user IDs

[English](README.md) | [Tiếng Việt](README.vi.md)

* **Nền tảng:** PortSwigger Web Security Academy
* **Phân loại:** Access Control / IDOR (Insecure Direct Object Reference)
* **Mức độ nghiêm trọng:** Cao (Leo thang đặc quyền ngang hàng / Lộ dữ liệu nhạy cảm)
* **Công cụ:** Burp Suite (Proxy, Repeater)
* **Bằng chứng:** `evidence/` · **SPL:** `spl/profile-access-review.spl`

## 1. Tóm tắt (Executive Summary)
Endpoint `/my-account` nhận UUID qua tham số `id` nhưng không kiểm tra quyền sở hữu theo phiên đăng nhập. Dù UUID khó đoán, UUID của `carlos` bị lộ qua liên kết tác giả (`/blogs?userId=`). Khi giữ cookie phiên của `wiener` và đổi `id` sang UUID của `carlos`, server trả về `200 OK` kèm API key (`5Bj9TXtJwqeFUzwbnkjQReAYWHn5bn9z`).

## 2. Trinh sát & Phát hiện
1. Bài viết *Procrastination* hiển thị tên tác giả `carlos`.  
   `evidence/AC-07-author-carlos.jpg`
2. Bấm vào `carlos` làm lộ UUID `43e888ac-72dc-443a-966d-379b509bf303` trên `/blogs?userId=`.  
   `evidence/AC-07-carlos-uuid-url.jpg`
3. Phiên của `wiener` truy cập `/my-account?id=541fcb4e-66d1-42b0-8f12-6169747b3339`.  
   `evidence/AC-07-wiener-account.jpg`

## 3. Khai thác & Bằng chứng
1. Trong Burp Repeater, giữ cookie `session` của `wiener` và gửi:
   ```http
   GET /my-account?id=43e888ac-72dc-443a-966d-379b509bf303 HTTP/2
   ```
2. Phản hồi `200 OK` trả về API key của `carlos` (`evidence/AC-07-carlos-api-key.jpg`).
3. Nộp API key (`evidence/AC-07-submit-solution.png`) và xác nhận hoàn tất lab (`evidence/AC-07-solved.png`).

## 4. Tác động & Khắc phục
* **Tác động:** Leo thang đặc quyền ngang hàng và lộ API key; UUID khó đoán không bảo vệ được khi bị rò rỉ công khai.
* **Khắc phục:** Lấy định danh từ session phía server, kiểm tra `session.user_id == resource.owner_id` (trả `403 Forbidden`), tách slug tác giả khỏi UUID nội bộ và xoay vòng API key.

## 5. SOC Analyst Capture & Truy vết sự cố

### 5.1 Log Capture & Timeline
Chuỗi log mô phỏng từ web server / reverse proxy / WAF cho thấy phiên của `wiener` thu thập UUID của `carlos` rồi truy vấn hồ sơ khác phiên với mã `200 OK`:

```text
[18:50:12] src_ip=203.0.113.45 user=wiener session=SESS_WIENER_01 method=GET uri="/post?postId=9" status=200
[18:50:18] src_ip=203.0.113.45 user=wiener session=SESS_WIENER_01 method=GET uri="/blogs?userId=43e888ac-72dc-443a-966d-379b509bf303" status=200
[18:50:31] src_ip=203.0.113.45 user=wiener session=SESS_WIENER_01 method=GET uri="/my-account?id=541fcb4e-66d1-42b0-8f12-6169747b3339" status=200
[18:50:49] src_ip=203.0.113.45 user=wiener session=SESS_WIENER_01 method=GET uri="/my-account?id=43e888ac-72dc-443a-966d-379b509bf303" status=200  <-- [ALERT: IDOR]
```

### 5.2 Correlation & Triage (Tương quan & Phân loại)
* **Khóa đối chiếu:** `session_id` kết hợp `src_ip` và `User-Agent` để tách biệt lỗi cấu hình ngẫu nhiên với hành vi truy cập chéo tài khoản.
* **Tín hiệu ưu tiên:** Phản hồi `200 OK` trên `/my-account?id=` khi giá trị `id` không khớp chủ sở hữu phiên, đặc biệt ngay sau request `/blogs?userId=`.

### 5.3 Detection Logic (SPL / KQL)
**Splunk (SPL)** (lưu tại `spl/profile-access-review.spl`):
```spl
index=web_logs uri_path="/my-account" status=200
| rex field=uri_query "id=(?<requested_uuid>[0-9a-fA-F-]{36})"
| stats dc(requested_uuid) as unique_uuids values(requested_uuid) as uuids by session_id, src_ip
| where unique_uuids > 1
| table src_ip, session_id, unique_uuids, uuids
```

**KQL (Microsoft Sentinel / Defender):**
```kql
WebAccessLogs
| where RequestUri has "/my-account?id=" and HttpStatusCode == 200
| extend RequestedUUID = extract(@"id=([0-9a-fA-F-]{36})", 1, RequestUri)
| summarize UniqueUUIDs = dcount(RequestedUUID), UUIDList = make_set(RequestedUUID) by SessionId, SrcIP, bin(TimeGenerated, 15m)
| where UniqueUUIDs > 1
```

### 5.4 Incident Response & Verification (Ứng cứu & Xác minh)
1. **Khoanh vùng:** Thu hồi phiên liên quan (`SESS_WIENER_01`) và rà soát toàn bộ bản ghi `200 OK` cùng nguồn để liệt kê tài khoản bị lộ.
2. **Ngăn chặn:** Tạm khóa tài khoản nếu xác định độc hại và bật rule WAF/rate-limit giám sát truy cập lệch UUID.
3. **Khắc phục & Xác minh:** Xoay vòng API key bị ảnh hưởng, áp dụng kiểm tra sở hữu phía server (trả `403 Forbidden`) và xác nhận không còn truy vấn chéo UUID sau bản vá.
