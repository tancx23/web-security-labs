# XSS-01 · DOM XSS trong chức năng theo dõi từ khóa tìm kiếm

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md) · [Danh mục XSS](../README.vi.md) · [Trang chính](../../../README.vi.md)

## 1. Thông tin bài lab

**PortSwigger Web Security Academy** · Apprentice · Cross-site scripting · Chrome DevTools

**Tên gốc** — DOM XSS in `document.write` sink using source `location.search`

| Thành phần | Chi tiết |
| --- | --- |
| Chức năng | Tìm kiếm bài viết và ghi nhận từ khóa |
| Request | `GET /` với tham số `search` |
| Source | `window.location.search` |
| Hàm xử lý | `trackSearch(query)` |
| Sink | `document.write()` |

## 2. Tóm tắt phát hiện

Chức năng theo dõi tìm kiếm ghép từ khóa vào chuỗi HTML để tạo ảnh tracking. Ở lần tìm kiếm đầu tiên, từ khóa `travel` xuất hiện trong URL của ảnh. Ở lần thứ hai, trình duyệt tạo thêm một phần tử trong DOM và hiển thị hộp thoại có giá trị `1`. Hai ảnh cho thấy JavaScript đã chạy trong ngữ cảnh của trang lab.

## 3. Phân tích kỹ thuật và bằng chứng

### 3.1. Từ khóa xuất hiện ở hai vị trí

Với URL `/?search=travel`, trang hiển thị `0 search results for 'travel'`. Dù không có bài viết nào khớp, chức năng theo dõi vẫn tạo một ảnh. Trong tab **Elements**, thuộc tính `src` của ảnh có giá trị `/resources/images/tracker.gif?searchTerms=travel`.

Đoạn JavaScript trong ảnh cho thấy `URLSearchParams` đọc tham số `search` từ `window.location.search`. Hàm `trackSearch()` dùng giá trị này để tạo URL của ảnh với tên tham số mới là `searchTerms`. Đây là lý do cùng một từ khóa xuất hiện ở cả tiêu đề kết quả và ảnh tracking.

![Hình 1 · Từ khóa travel trong tiêu đề và URL của ảnh tracking](evidence/XSS-01-01-search-tracking.webp)

*Hình 1. Khung đỏ trong tab Elements cho thấy hàm xử lý và phần tử ảnh mà hàm này tạo ra.*

### 3.2. Trình duyệt thực thi JavaScript

Ở ảnh thứ hai, tiêu đề kết quả vẫn hiển thị chuỗi tìm kiếm dưới dạng văn bản. Trong DOM, giá trị `searchTerms` của ảnh lại rỗng và một phần tử `svg` xuất hiện ngay sau `img`. Trình duyệt đồng thời hiển thị hộp thoại `1`.

Chi tiết quyết định là sự thay đổi trong cấu trúc DOM đi kèm hộp thoại. Chỉ nhìn thấy từ khóa trên tiêu đề thì chưa đủ để kết luận JavaScript đã thực thi. Hai ảnh ghi lại DOM sau khi trình duyệt xử lý trang.

![Hình 2 · DOM sau khi xử lý từ khóa và hộp thoại của trình duyệt](evidence/XSS-01-02-browser-result.webp)

*Hình 2. Tab Elements hiển thị hai phần tử riêng biệt. Hộp thoại ở phía trên ghi nhận kết quả thực thi.*

## 4. Nguyên nhân gốc rễ

`trackSearch()` ghép trực tiếp dữ liệu từ URL vào chuỗi HTML rồi chuyển cả chuỗi cho `document.write()`. Trình duyệt phân tích chuỗi này như mã HTML nên dữ liệu tìm kiếm có thể làm thay đổi cấu trúc trang. Điểm phát sinh lỗi nằm ở cách JavaScript tạo ảnh tracking trong trình duyệt. Việc chỉ sửa cách hiển thị tiêu đề sẽ bỏ sót vị trí này.

## 5. Tác động

JavaScript chạy trong ngữ cảnh của trang có thể thay đổi nội dung hiển thị hoặc đọc dữ liệu mà trang cho phép script truy cập. Bằng chứng trong lab xác nhận việc thực thi JavaScript qua hộp thoại.

## 6. Khắc phục và tiêu chí nghiệm thu

Thay `document.write()` bằng API tạo phần tử DOM. Cố định origin và đường dẫn của ảnh, sau đó dùng `URLSearchParams.set()` để đặt giá trị tham số. Ví dụ dưới đây dùng cho thời điểm `document.body` đã tồn tại.

```javascript
function trackSearch(query) {
  if (!query) return;

  const url = new URL("/resources/images/tracker.gif", window.location.origin);
  url.searchParams.set("searchTerms", query);

  const tracker = document.createElement("img");
  tracker.alt = "";
  tracker.src = url.href;
  document.body.appendChild(tracker);
}
```

| Trường hợp | Kết quả mong đợi |
| --- | --- |
| Tìm `travel` | Có đúng một ảnh tracking và giá trị `searchTerms` là `travel`. |
| Tìm `Hà Nội & "Huế" + 50%` | Đọc lại `searchTerms` từ URL của ảnh thu được nguyên văn từ khóa. Origin và đường dẫn giữ nguyên. |
| Từ khóa rỗng | Hàm không thêm ảnh tracking. |
| Kiểm tra hồi quy trên dữ liệu đã ghi nhận | Hàm chỉ tạo ảnh dự kiến. Không có phần tử ngoài ý muốn hoặc hộp thoại. |

## Phân tích SOC

[Splunk SPL](spl/search-review.spl) · [Microsoft Sentinel KQL](kql/search-review.kql)

Hai truy vấn mẫu rà soát 24 giờ gần nhất, tách giá trị `search` trước khi giải mã URL một lần và lọc các giá trị đồng thời có dấu hiệu thẻ HTML và thuộc tính xử lý sự kiện. Kết quả được nhóm theo IP nguồn và website đích. Nội dung tìm kiếm tài liệu lập trình cũng có thể khớp điều kiện này.

- **Nguồn log.** SPL giả định `index=web` có trường `url`, `uri` hoặc `request_uri` chứa query string gốc. KQL dùng `CommonSecurityLog` với URL đầy đủ trong `RequestURL`. Cần đối chiếu tên trường và cách chuẩn hóa URL trước khi dùng.
- **Đánh giá.** Kiểm tra thời gian, IP nguồn, website, action của WAF và HTTP status. Log chỉ có đường dẫn hoặc đã loại bỏ query string sẽ không đủ dữ liệu cho hai truy vấn này.
- **Kết luận.** HTTP 200 hoặc WAF Allow chỉ phản ánh việc xử lý request. Để xác nhận thực thi, cần đối chiếu thêm bằng chứng trên trình duyệt như Hình 2. Hai truy vấn là mẫu phục vụ rà soát, chưa chạy trên SIEM thực tế.

## Tài liệu tham khảo

[OWASP · DOM based XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) · [MDN · document.write()](https://developer.mozilla.org/en-US/docs/Web/API/Document/write) · [MDN · URLSearchParams.set()](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/set)
