# XSS-04 · DOM XSS trong jQuery selector khi xử lý sự kiện `hashchange`

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md) · [Danh mục XSS](../README.vi.md) · [Trang chính](../../../README.vi.md)

## 1. Thông tin bài lab

**PortSwigger Web Security Academy** · Apprentice · Cross-site scripting · Firefox DevTools

**Tên gốc** — DOM XSS in jQuery selector sink using a hashchange event

| Thành phần | Chi tiết |
| --- | --- |
| Chức năng | Tự động cuộn đến bài viết trên trang chủ |
| Source | `window.location.hash` |
| Sự kiện | `hashchange` |
| Sink | Hàm jQuery `$()` nhận selector được ghép từ dữ liệu trong URL |
| Kết quả | Firefox mở cửa sổ xem trước khi in. PortSwigger ghi nhận **Solved**. |

## 2. Tóm tắt phát hiện

Trang chủ dùng phần sau dấu `#` trong URL để tìm tiêu đề bài viết. Thay vì so sánh hai chuỗi văn bản, ứng dụng ghép tiêu đề vào selector của jQuery. Trong lần kiểm tra DOM XSS, trình duyệt gọi `print()` và mở cửa sổ xem trước khi in.

## 3. Phân tích kỹ thuật và bằng chứng

### 3.1. Chức năng tự cuộn đến bài viết

Khi URL có fragment `#The Art Of Communication`, trang cuộn đến bài viết **The Art Of Communication**. Trong tab **Inspector** của Firefox, chúng ta thấy trang đăng ký hàm xử lý sự kiện `hashchange`. Hàm này tìm tiêu đề trong danh sách bài viết rồi gọi `scrollIntoView()` trên kết quả đầu tiên.

![Hình 1 · Tiêu đề bài viết và hàm xử lý sự kiện](evidence/XSS-04-01-post-navigation.webp)

*Hình 1. Trang chủ hiển thị bài The Art Of Communication.*

### 3.2. Đối chiếu fragment với tiêu đề

Trong **Console**, giá trị ban đầu của `window.location.hash` là chuỗi rỗng. Sau khi chuyển đến bài viết, chúng ta đối chiếu ba giá trị sau.

| Dữ liệu | Giá trị ghi nhận |
| --- | --- |
| Fragment trong `location.hash` | `#The%20Art%20Of%20Communication` |
| Sau khi bỏ dấu `#` | `The%20Art%20Of%20Communication` |
| Sau khi giải mã URL | `The Art Of Communication` |

Chuỗi cuối cùng trùng với tiêu đề trên trang. Ứng dụng đưa chuỗi này vào biểu thức `:contains()` để tìm bài viết.

![Hình 2 · Các giá trị fragment trong Firefox Console](evidence/XSS-04-02-fragment-text.webp)

*Hình 2. Khoảng trắng trong tiêu đề được biểu diễn bằng `%20` trong fragment.*

### 3.3. Xác nhận DOM XSS

Trong lần kiểm tra tiếp theo, Firefox mở cửa sổ **In** và hiển thị bản xem trước của trang blog. Đây là kết quả của lời gọi `print()` trong bài lab. Chức năng vốn chỉ dùng để cuộn trang đã dẫn đến thực thi JavaScript trong trình duyệt.

![Hình 3 · Cửa sổ xem trước khi in của Firefox](evidence/XSS-04-03-print-preview.webp)

*Hình 3. Firefox hiển thị trang đầu tiên trong bản xem trước gồm năm trang.*

### 3.4. Kết quả trên Web Security Academy

Hình 4 ghi nhận phần **Body** của response thử nghiệm trên máy chủ do PortSwigger cung cấp. Hình 5 ghi nhận thông báo hoàn thành và trạng thái **Solved**.

![Hình 4 · Response thử nghiệm trong môi trường lab](evidence/XSS-04-04-lab-response.webp)

*Hình 4. Nội dung mã thử nghiệm đã được che trong bản công khai.*

![Hình 5 · Trạng thái hoàn thành bài lab](evidence/XSS-04-05-solved.webp)

*Hình 5. PortSwigger xác nhận hoàn thành XSS-04.*

## 4. Nguyên nhân gốc rễ

Ứng dụng để dữ liệu từ fragment trở thành một phần cú pháp mà jQuery diễn giải. Phiên bản jQuery trong môi trường lab có thể xử lý chuỗi đầu vào như HTML. Việc giải mã URL chỉ khôi phục ký tự ban đầu. Điểm cần sửa là cách tìm tiêu đề trước khi cuộn trang.

## 5. Tác động

Bài lab dùng hộp thoại in để minh họa khả năng thực thi JavaScript. Trên ứng dụng thực tế, mã chạy trong ngữ cảnh trang có thể thay đổi nội dung hoặc đọc dữ liệu mà trang cho phép JavaScript truy cập.

## 6. Khắc phục và tiêu chí nghiệm thu

Thay hàm xử lý cũ bằng đoạn mã dưới đây. Selector cố định chỉ chọn các tiêu đề có sẵn. Hàm `includes()` so sánh văn bản, giữ cách tìm theo một phần tiêu đề và phân biệt chữ hoa, chữ thường.

```javascript
function scrollToPost() {
  const raw = window.location.hash.slice(1);
  if (!raw) return;

  let title;
  try {
    title = decodeURIComponent(raw);
  } catch {
    return;
  }

  const headings = document.querySelectorAll("section.blog-list h2");
  for (const heading of headings) {
    if (heading.textContent.includes(title)) {
      heading.scrollIntoView();
      return;
    }
  }
}

window.addEventListener("hashchange", scrollToPost);
```

| Trường hợp | Kết quả mong đợi |
| --- | --- |
| Tiêu đề có khoảng trắng được mã hóa | Cuộn tới bài viết tương ứng. |
| Nhiều tiêu đề cùng chứa một cụm từ | Chỉ cuộn tới kết quả đầu tiên theo thứ tự DOM. |
| Tiêu đề chứa dấu ngoặc hoặc ký tự đặc biệt | So sánh nguyên văn, không thay đổi selector. |
| Fragment rỗng, sai định dạng mã hóa hoặc không khớp | Giữ nguyên vị trí, không phát sinh lỗi JavaScript. |

## Phân tích SOC

[Splunk SPL](spl/fragment-print-review.spl) · [Microsoft Sentinel KQL](kql/fragment-print-review.kql)

**Nguồn dữ liệu.** Trình duyệt xử lý fragment tại máy người dùng và không gửi phần sau dấu `#` trong HTTP request. Vì vậy, access log hoặc WAF có thể ghi nhận lượt tải trang chủ nhưng không chứa giá trị fragment cần đối chiếu.

**Truy vấn mẫu.** Nếu ứng dụng thu thập sự kiện trình duyệt, hai truy vấn tìm `beforeprint` xảy ra trong vòng 5 giây sau `hashchange` trên cùng website và cùng lượt mở trang. Mốc 5 giây là giá trị khởi đầu để tinh chỉnh. Sử dụng thời điểm phát sinh sự kiện với độ chính xác mili giây.

| Trường mẫu | Ý nghĩa |
| --- | --- |
| `site` | Website phát sinh sự kiện |
| `view_id` | Mã ngẫu nhiên riêng cho mỗi lượt mở trang, không dùng session cookie |
| `event_name` | `hashchange` hoặc `beforeprint` |
| `_time` / `TimeGenerated` | Thời điểm phát sinh sự kiện trong Splunk / Sentinel |

SPL dùng index mẫu `browser_events`. KQL dùng bảng tùy chỉnh `BrowserEvents_CL`. Không cần thu thập nguyên văn fragment.

**Đánh giá.** Người đọc có thể tự mở hộp thoại in ngay sau khi chuyển bài. Đối chiếu với thao tác của người dùng và phiên bản mã nguồn đang triển khai trước khi phân loại. Chuỗi sự kiện này chỉ phục vụ rà soát tình huống của bài lab.

## Tài liệu tham khảo

[MDN · URI fragment](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment) · [MDN · hashchange](https://developer.mozilla.org/en-US/docs/Web/API/Window/hashchange_event) · [jQuery · :contains()](https://api.jquery.com/contains-selector/) · [MDN · textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) · [MDN · beforeprint](https://developer.mozilla.org/en-US/docs/Web/API/Window/beforeprint_event)
