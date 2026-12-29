# XSS-02 · DOM XSS khi hiển thị từ khóa bằng `innerHTML`

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md) · [Danh mục XSS](../README.vi.md) · [Trang chính](../../../README.vi.md)

## 1. Thông tin bài lab

**PortSwigger Web Security Academy** · Apprentice · Cross-site scripting · Firefox DevTools

**Tên gốc** — DOM XSS in `innerHTML` sink using source `location.search`

| Thành phần | Chi tiết |
| --- | --- |
| Chức năng | Hiển thị từ khóa trong tiêu đề kết quả tìm kiếm |
| Request | `GET /` với tham số `search` |
| Source | `window.location.search` |
| Hàm xử lý | `doSearchQuery(query)` |
| Sink | Thuộc tính `innerHTML` của `span#searchMessage` |

## 2. Tóm tắt phát hiện

Chức năng tìm kiếm có lỗ hổng **DOM XSS**. Hình 1 cho thấy trình duyệt tạo phần tử HTML từ từ khóa tìm kiếm. Hình 2 xác nhận JavaScript từ dữ liệu đầu vào đã chạy trong trang lab.

## 3. Phân tích kỹ thuật và bằng chứng

### 3.1. Xác nhận HTML Injection

Ở lần tìm kiếm đầu tiên, chúng ta nhập `<h1>travel</h1>` vào ô **Search**. Trang báo có 0 kết quả. Trong ô tìm kiếm, chuỗi vừa nhập vẫn hiển thị nguyên văn. Trong phần tiêu đề kết quả, chữ `travel` xuất hiện trên một dòng riêng với cỡ chữ lớn.

Trong **Trình kiểm tra** của Firefox, chúng ta thấy phần tử `h1` chứa chữ `travel` nằm bên trong `span#searchMessage`.

Đoạn JavaScript được khoanh đỏ cho thấy `URLSearchParams` đọc giá trị `search` từ `window.location.search`. Hàm `doSearchQuery()` gán giá trị này cho `innerHTML` của vùng hiển thị từ khóa.

Việc trình duyệt tạo phần tử `h1` từ từ khóa xác nhận **HTML Injection**. 

![Hình 1 · Từ khóa trong ô tìm kiếm, tiêu đề kết quả và cây DOM](evidence/XSS-02-01-search-heading.webp)

*Hình 1. Ô tìm kiếm giữ nguyên ký tự của thẻ, còn vùng kết quả hiển thị một tiêu đề mới.*

### 3.2. Xác nhận DOM XSS

Ở lần tìm kiếm tiếp theo, Trình kiểm tra hiển thị một phần tử `img` có trình xử lý sự kiện bên trong chính `span#searchMessage`. Cùng lúc đó, trình duyệt hiển thị hộp thoại mang tên miền của lab với giá trị `1`. Giá trị này khớp với nội dung lệnh gọi được ghi nhận trong DOM.

Đối chiếu hộp thoại với phần tử trong DOM, chúng ta xác nhận JavaScript từ từ khóa tìm kiếm đã chạy trong trang lab. Kết quả này xác nhận lỗ hổng **DOM XSS**.
![Hình 2 · Phần tử ảnh trong vùng kết quả và hộp thoại của trình duyệt](evidence/XSS-02-02-browser-dialog.webp)

*Hình 2. Vùng được chọn bên phải và hộp thoại bên trái ghi nhận cùng một lần hiển thị kết quả.*

## 4. Nguyên nhân gốc rễ

Ứng dụng chỉ cần hiển thị từ khóa dưới dạng văn bản. Khi nhận một chuỗi qua `innerHTML`, trình duyệt phân tích chuỗi đó theo cú pháp HTML và tạo các phần tử con tương ứng. Trong trường hợp này, dữ liệu từ URL đã quyết định cấu trúc của vùng kết quả.

Ở [XSS-01](../01-dom-xss-in-document-write-sink-using-source-location-search/README.vi.md), lỗi nằm trong phần tạo ảnh tracking. Với XSS-02, vị trí cần sửa là hàm hiển thị từ khóa trong tiêu đề.

## 5. Tác động

JavaScript chạy trong ngữ cảnh trang có thể thay đổi nội dung người dùng nhìn thấy hoặc đọc thông tin mà script trên trang có quyền truy cập. Bằng chứng hiện có xác nhận thực thi trong trình duyệt của phiên lab. Chưa có bằng chứng từ khóa được lưu dưới dạng bài viết, ảnh hưởng đến người dùng khác hoặc làm lộ dữ liệu.

## 6. Khắc phục và tiêu chí nghiệm thu

Thay phép gán `innerHTML` trong `doSearchQuery()` bằng `textContent`. Chỉ cập nhật `span#searchMessage` để giữ nguyên số kết quả và dấu nháy bao quanh từ khóa.

```javascript
function doSearchQuery(query) {
  const message = document.getElementById("searchMessage");
  if (message) message.textContent = query ?? "";
}
```

| Dữ liệu kiểm tra | Kết quả mong đợi |
| --- | --- |
| `travel` | Từ khóa xuất hiện cùng dòng với số kết quả. |
| `<h1>travel</h1>` | Hiển thị nguyên văn cả hai thẻ. Vùng từ khóa không có phần tử con. |
| `Hà Nội & "Huế" + 50%` | Khi hàm nhận chuỗi đã giải mã, nội dung hiển thị giữ nguyên dấu tiếng Việt và ký tự đặc biệt. |
| Chuỗi rỗng hoặc `null` | Khi được gọi, hàm xóa từ khóa cũ và giữ nguyên phần còn lại của tiêu đề. |

## Phân tích SOC

[Splunk SPL](spl/search-review.spl) · [Microsoft Sentinel KQL](kql/search-review.kql)

Hai truy vấn mẫu rà soát tham số `search` trong 24 giờ gần nhất. Truy vấn tách giá trị trước khi giải mã URL một lần, sau đó tổng hợp theo website, IP nguồn và nhóm dấu hiệu.

| Nhóm dấu hiệu | Cách đánh giá |
| --- | --- |
| `markup_only` | Có cú pháp giống thẻ HTML. Có thể là tìm kiếm tài liệu lập trình. Đối chiếu với Hình 1 để phân biệt dữ liệu trong request và kết quả hiển thị. |
| `markup_with_handler` | Có thêm dấu hiệu thuộc tính xử lý sự kiện. Ưu tiên đối chiếu thời gian, WAF action và bằng chứng trên trình duyệt như Hình 2. |

**Điều kiện sử dụng.** SPL giả định `index=web` có query string gốc trong `url`, `uri` hoặc `request_uri`. KQL dùng `CommonSecurityLog` và URL đầy đủ trong `RequestURL`. Cần điều chỉnh nếu nguồn log đã giải mã URL. Hai truy vấn chưa chạy trên SIEM thực tế.

**Giới hạn kết luận.** HTTP 200 hoặc WAF Allow không xác nhận JavaScript đã chạy. Khi chỉ có log web, nên ghi nhận request nghi vấn và nêu rõ còn thiếu bằng chứng thực thi trên trình duyệt.

## Tài liệu tham khảo

[MDN · innerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) · [MDN · textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) · [OWASP · DOM based XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
