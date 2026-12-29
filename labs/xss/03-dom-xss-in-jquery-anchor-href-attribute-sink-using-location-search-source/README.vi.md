# XSS-03 · DOM XSS trong thuộc tính `href` của liên kết Back

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md) · [Danh mục XSS](../README.vi.md) · [Trang chính](../../../README.vi.md)

## 1. Thông tin bài lab

**PortSwigger Web Security Academy** · Apprentice · Cross-site scripting · Chrome DevTools

**Tên gốc** — DOM XSS in jQuery anchor `href` attribute sink using `location.search` source

| Thành phần | Chi tiết |
| --- | --- |
| Chức năng | Liên kết **Back** trên trang **Submit feedback** |
| Trang | `/feedback` |
| Source | `window.location.search`, tham số `returnPath` |
| Phần tử | `a#backLink` |
| Sink | Thuộc tính `href` được cập nhật qua jQuery `.attr()` |

## 2. Tóm tắt phát hiện

Trang **Submit feedback** lấy trực tiếp giá trị `returnPath` từ URL để đặt đích cho liên kết **Back**. Nội dung hiển thị của liên kết vẫn là **Back**, nhưng hành vi khi nhấp vào phụ thuộc vào giá trị trong URL. Ứng dụng chấp nhận cả địa chỉ ngoài website và URL có thể thực thi JavaScript.

## 3. Phân tích kỹ thuật và bằng chứng

### 3.1. Đối chiếu đích của liên kết Back

Ở lần kiểm tra đầu tiên, tham số `returnPath` có giá trị `https://google.com`. Khi di chuột lên **Back**, chúng ta thấy trình duyệt hiển thị cùng địa chỉ ở góc dưới bên trái.

Trong tab **Elements** của Chrome DevTools, thuộc tính `href` của `a#backLink` cũng có giá trị `https://google.com`. Đoạn JavaScript bên dưới cho thấy `URLSearchParams` đọc `returnPath` từ `window.location.search`, sau đó jQuery gán giá trị này cho `href`. Như vậy, tham số trên URL quyết định đích của liên kết.

![Hình 1 · Địa chỉ đích của liên kết Back](evidence/XSS-03-01-back-link.webp)

*Hình 1. Giá trị trên thanh địa chỉ, thuộc tính `href` và địa chỉ xem trước khi di chuột trùng khớp.*

### 3.2. Xác nhận DOM XSS

Ở lần kiểm tra tiếp theo, thuộc tính `href` của cùng liên kết chứa một URL thực thi JavaScript. Biểu thức trong ảnh tham chiếu đến `document.origin`. Trang **Submit feedback** vẫn hiển thị biểu mẫu bình thường và PortSwigger ghi nhận trạng thái **Solved**.

Hai lần kiểm tra cho thấy ứng dụng cho phép dữ liệu từ URL thay đổi cả đích đến lẫn cách trình duyệt xử lý liên kết **Back**. Lỗi DOM XSS phát sinh ở liên kết này, độc lập với thao tác gửi biểu mẫu.

![Hình 2 · Thuộc tính href và kết quả bài lab](evidence/XSS-03-02-lab-result.webp)

*Hình 2. Chrome DevTools hiển thị giá trị `href` của liên kết Back. PortSwigger xác nhận hoàn thành bài lab.*

## 4. Nguyên nhân gốc rễ

Ứng dụng dùng `returnPath` như một đường dẫn nội bộ nhưng lại chấp nhận toàn bộ giá trị dưới dạng URL. Hàm `.attr()` chỉ đặt thuộc tính theo giá trị nhận được. Mã xử lý của ứng dụng thiếu bước kiểm tra giao thức và đích đến trước khi cập nhật liên kết.

## 5. Tác động

Người dùng có thể rời website hoặc kích hoạt JavaScript trong ngữ cảnh trang khi nhấp vào **Back**. Mã chạy trên trang có thể thay đổi nội dung biểu mẫu hoặc đọc dữ liệu người dùng đã nhập vào các trường phản hồi.

## 6. Khắc phục và tiêu chí nghiệm thu

Nếu **Back** luôn quay về trang chủ, đặt đích cố định trong HTML và xóa đoạn JavaScript ghi đè `href` từ `returnPath`.

```html
<a id="backLink" href="/">Back</a>
```

Nếu có nhiều đích hợp lệ, dùng mã định danh để tra cứu đường dẫn nội bộ trong danh sách cho phép. Khi mã thiếu hoặc không hợp lệ, trả về trang chủ.

| Trường hợp | Kết quả mong đợi |
| --- | --- |
| Không có tham số hoặc giá trị rỗng | **Back** dẫn về trang chủ. |
| Giá trị là địa chỉ bên ngoài hoặc dùng giao thức ngoài danh sách cho phép | Liên kết giữ đích nội bộ mặc định. |
| Trang đã tải xong và jQuery đã khởi tạo | `href` vẫn trỏ đến đích đã phê duyệt. |
| Người dùng nhấp vào **Back** | Trình duyệt chuyển đến đúng trang nội bộ, không gửi biểu mẫu. |

## Phân tích SOC

[Splunk SPL](spl/return-path-review.spl) · [Microsoft Sentinel KQL](kql/return-path-review.kql)

Hai truy vấn rà soát request đến `/feedback` trong 24 giờ, tách `returnPath` rồi giải mã URL một lần. Kết quả nhóm theo website, IP nguồn và loại đích, không hiển thị toàn bộ query string.

| Dấu hiệu | Hướng rà soát |
| --- | --- |
| `web_url` | Đối chiếu hostname đích với danh sách được phép. URL đầy đủ có thể vẫn thuộc cùng website. |
| `other_scheme` | Ưu tiên kiểm tra giao thức, thời điểm, WAF action và hành vi trình duyệt. |
| `network_path` | Kiểm tra hostname của đích có dạng `//host` vì trình duyệt có thể điều hướng sang website khác. |

Request đến `/feedback` ghi nhận lần tải trang. Để xác minh người dùng đã nhấp **Back**, đối chiếu với sự kiện nhấp liên kết hoặc dữ liệu điều hướng của trình duyệt. HTTP status của trang phản hồi không cho biết người dùng đã chọn liên kết nào.

SPL dùng `index=web` và trường `url`, `uri` hoặc `request_uri`. KQL dùng URL đầy đủ trong `CommonSecurityLog.RequestURL`. Cả hai mẫu giả định query string gốc chưa được giải mã.

## Tài liệu tham khảo

[jQuery · .attr()](https://api.jquery.com/attr/) · [MDN · URLSearchParams.get()](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/get) · [OWASP · XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
