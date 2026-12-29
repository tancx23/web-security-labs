# XSS-05 · Reflected XSS trong thuộc tính HTML khi ứng dụng đã mã hóa dấu `<` và `>`

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md) · [Danh mục XSS](../README.vi.md) · [Trang chính](../../../README.vi.md)

## 1. Thông tin bài lab

**PortSwigger Web Security Academy** · Apprentice · Cross-site scripting · Firefox DevTools

**Tên gốc** — Reflected XSS into attribute with angle brackets HTML-encoded

| Thành phần | Chi tiết |
| --- | --- |
| Chức năng | Tìm kiếm bài viết trên blog |
| Request | Form dùng `GET`, đường dẫn `/`, tham số `search` |
| Vị trí hiển thị | Nội dung của `h1` và thuộc tính `value` của ô tìm kiếm |
| Vị trí phát sinh lỗi | Thuộc tính HTML của phần tử `input` |
| Kết quả | Firefox hiển thị hộp thoại `1`. PortSwigger ghi nhận **Solved**. |

## 2. Tóm tắt phát hiện

Trang blog hiển thị lại từ khóa để người dùng có thể chỉnh sửa và tìm kiếm tiếp. Trong lần kiểm tra thứ hai, trình duyệt nhận diện một phần dữ liệu tìm kiếm là thuộc tính xử lý sự kiện trên ô nhập liệu. Khi con trỏ đi vào ô, Firefox thực thi JavaScript và hiển thị hộp thoại.

## 3. Phân tích kỹ thuật và bằng chứng

### 3.1. Đối chiếu từ khóa ở hai vị trí

Với từ khóa `a`, trang trả về năm kết quả. Trong **Inspector**, tiêu đề `h1` hiển thị dòng `5 search results for 'a'`. Bên dưới, form tìm kiếm chứa phần tử `input` có `name="search"` và `value="a"`.

Cùng một ký tự xuất hiện dưới dạng văn bản trong tiêu đề và giá trị thuộc tính trong ô tìm kiếm. Ở thời điểm này, ảnh chỉ xác nhận vị trí ứng dụng hiển thị lại từ khóa.

![Hình 1 · Firefox hiển thị năm kết quả và giá trị của ô tìm kiếm](evidence/XSS-05-01-search-field.webp)

*Hình 1. Từ khóa trong ô tìm kiếm trùng với giá trị thuộc tính được chọn trong Inspector.*

### 3.2. Xác nhận thực thi JavaScript

Trong ảnh thứ hai, ô tìm kiếm hiển thị lại dòng gợi ý **Search the blog...**. Inspector cho thấy `value` rỗng và `onmouseover` xuất hiện như một thuộc tính riêng trên cùng phần tử. Theo mô tả của bài, sự kiện phát sinh khi con trỏ đi vào ô. Hộp thoại `1` và trạng thái **Solved** xác nhận kết quả.

![Hình 2 · Hộp thoại JavaScript và phần tử input trong Firefox](evidence/XSS-05-02-browser-dialog.webp)

*Hình 2. Firefox hiển thị hộp thoại và đánh dấu sự kiện trên ô tìm kiếm.*

| Dấu hiệu | Hình 1 | Hình 2 |
| --- | --- | --- |
| Giá trị của ô tìm kiếm | `a` | Rỗng |
| Thuộc tính `onmouseover` trên ô | Không có | Có |
| Hộp thoại JavaScript | Không xuất hiện | Hiển thị `1` |

Hai ảnh ghi lại DOM sau khi Firefox phân tích HTML.

## 4. Nguyên nhân gốc rễ

Ứng dụng đã mã hóa `<` và `>`, nhưng giá trị của thuộc tính `value` còn được giới hạn bằng dấu nháy kép. Nếu quá trình render không xử lý đúng dấu nháy, trình duyệt có thể hiểu một phần từ khóa là cú pháp HTML. Điều này giải thích vì sao danh sách thuộc tính của chính ô tìm kiếm thay đổi dù trang vẫn dùng cùng một phần tử `input`.

## 5. Tác động

Bài lab xác nhận JavaScript đã chạy trong trang sau tương tác của người dùng. Trên ứng dụng thực tế, mã chạy trong trang có thể thay đổi nội dung hiển thị hoặc đọc dữ liệu mà trang cho phép JavaScript truy cập. 

## 6. Khắc phục và tiêu chí nghiệm thu

Khi tạo HTML trên server, dùng cơ chế tự động mã hóa của template cho từng vị trí. Đặt giá trị thuộc tính trong dấu nháy và dùng bộ mã hóa dành cho thuộc tính HTML. Với tiêu đề, dùng bộ mã hóa văn bản HTML. Kiểm tra bản HTML ban đầu trước khi JavaScript phía client cập nhật giao diện.

Khi cập nhật các phần tử đã có trong DOM, gán từ khóa trực tiếp vào `value` và dùng `textContent` cho tiêu đề. Ví dụ dưới đây nhận từ khóa gốc và hai phần tử có sẵn.

```javascript
function showSearchResults(field, heading, term, count) {
  field.value = term;
  heading.textContent = `${count} search results for '${term}'`;
}
```

| Trường hợp | Kết quả mong đợi |
| --- | --- |
| Từ khóa `a` với bộ dữ liệu trong Hình 1 | Hiển thị năm kết quả và giữ nguyên từ khóa trong ô. |
| Từ khóa `Áo "xanh" & trắng` | Cả hai vị trí hiển thị đầy đủ dấu nháy và ký tự `&`. |
| Từ khóa `2 < 3 > 1` | Giữ nguyên văn bản, danh sách thuộc tính của ô không đổi. |
| Con trỏ đi vào ô sau khi trang tải | Không có hộp thoại hoặc event handler ngoài dự kiến. |

## Phân tích SOC

[Splunk SPL](spl/search-attribute-review.spl) · [Microsoft Sentinel KQL](kql/search-attribute-review.kql)

**Nguồn dữ liệu** — Nếu access log hoặc WAF ghi nhận query string, có thể đối chiếu request tìm kiếm theo thời gian, website và mã request. HTTP 200 chưa đủ để kết luận JavaScript đã chạy. Trong bài này, Hình 2 cung cấp bằng chứng phía trình duyệt.

**Truy vấn mẫu** — Hai truy vấn rà soát 24 giờ gần nhất trên index `browser_events` hoặc bảng tùy chỉnh `BrowserEvents_CL`. Ứng dụng cần so sánh tên thuộc tính của ô tìm kiếm với danh sách đã phê duyệt khi render và sau mỗi lần cập nhật. Với mỗi thuộc tính xử lý sự kiện ngoài dự kiến, ứng dụng ghi một sự kiện theo mẫu bên dưới. Chỉ cần tên thuộc tính, không cần lưu từ khóa, nội dung handler hay cookie.

| Trường mẫu | Giá trị hoặc ý nghĩa |
| --- | --- |
| `site`, `view_id` | Website và mã ngẫu nhiên riêng cho từng lượt mở trang |
| `event_name` | `unexpected_attribute` |
| `element_name` | `search`, lấy từ thuộc tính `name` của ô tìm kiếm |
| `attribute_name` | Tên thuộc tính phát hiện ngoài danh sách đã phê duyệt |
| `_time` / `TimeGenerated` | Thời điểm trình duyệt ghi nhận sự kiện |

**Đánh giá** — Mỗi dòng kết quả nhóm các lần ghi nhận theo website, lượt mở trang và tên thuộc tính. Đối chiếu bản triển khai và thay đổi giao diện hợp lệ trước khi phân loại. Cột `observations` đếm số lần trình duyệt ghi nhận thuộc tính, kể cả khi cùng một thuộc tính xuất hiện trong nhiều lần kiểm tra. Muốn xác nhận thực thi cần thêm bằng chứng phía trình duyệt. Các truy vấn dùng schema minh họa và chưa chạy trên log thực tế.

## Tài liệu tham khảo

[OWASP · HTML attribute encoding](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html#output-encoding-for-html-attribute-contexts) · [MDN · HTMLInputElement.value](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/value) · [MDN · textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) · [MDN · getAttributeNames()](https://developer.mozilla.org/en-US/docs/Web/API/Element/getAttributeNames)
