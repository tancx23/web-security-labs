# Web Security Labs

[English](README.md) | Tiếng Việt

*tancx23 · PortSwigger Web Security Academy · Burp Suite · SOC*

Các báo cáo này phân tích bằng chứng HTTP từ các bài lab thực hành trên PortSwigger, đánh giá tác động và đề xuất khắc phục, đồng thời xác định dữ liệu SOC analyst cần để kiểm chứng sự cố tương tự.

## Báo cáo Access Control

**AC-07 · User ID controlled by request parameter, with unpredictable user IDs**
Liên kết tác giả công khai làm lộ UUID của người dùng khác, cho phép cùng phiên xác thực truy xuất hồ sơ và API key qua `/my-account?id=`. Kèm phân tích SOC chi tiết (timeline, tương quan phiên, truy vấn SPL/KQL).
[Báo cáo kỹ thuật](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/README.vi.md) · [Tóm tắt](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/summary.vi.md) · [SPL](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/spl/profile-access-review.spl) · [Bằng chứng](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/evidence/AC-07-carlos-api-key.jpg)

**AC-06 · IDOR làm lộ API key của người dùng khác**
Hai phản hồi trong cùng phiên xác thực làm lộ hồ sơ của hai người dùng khác nhau.
[Báo cáo kỹ thuật](labs/access-control/06-user-id-controlled-by-request-parameter/README.vi.md) · [Tóm tắt](labs/access-control/06-user-id-controlled-by-request-parameter/summary.vi.md) · [SPL](labs/access-control/06-user-id-controlled-by-request-parameter/spl/profile-access-review.spl)

**AC-05 · Broken access control làm lộ danh sách người dùng và cho phép xóa tài khoản**
**AC-04 · Có thể sửa đổi vai trò người dùng trong hồ sơ**
**AC-03 · Vai trò người dùng bị kiểm soát bởi tham số request**
**AC-02 · Chức năng quản trị không được bảo vệ với URL khó đoán**
**AC-01 · Chức năng quản trị không được bảo vệ**

## Báo cáo Path Traversal

**PT-06 · File path traversal, validation of file extension with null byte bypass**
**PT-05 · File path traversal, validation of start of path**
**PT-04 · File path traversal, traversal sequences stripped with superfluous URL-decode**
**PT-03 · File path traversal, traversal sequences stripped non-recursively**
**PT-02 · File path traversal, traversal sequences blocked with absolute path bypass**
**PT-01 · File path traversal, simple case**

## Mục lục chủ đề (Topic index)

Lộ trình học gồm 32 chủ đề. 13 báo cáo hiện được nhóm vào Access Control (7) và Path Traversal (6).
