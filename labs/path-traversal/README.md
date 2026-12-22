# Path Traversal

[Portfolio](../../README.md) · [Trang chính](../../README.vi.md)

## PT-01 · File path traversal, simple case

| Language | Report | Summary | Evidence |
| --- | --- | --- | --- |
| English | [Full report](01-simple-case/README.md) | [Executive summary](01-simple-case/README.en.md) | [Capture 4](01-simple-case/evidence/PT-01-04-response.png) |
| Tiếng Việt | [Báo cáo kỹ thuật](01-simple-case/README.vi.md) | [Bản tóm tắt](01-simple-case/summary.vi.md) | [Ảnh 4](01-simple-case/evidence/PT-01-04-response.png) |

Two responses had the same HTTP status and media type. The response bodies showed that one contained a product image and the other disclosed Linux account data.

Hai phản hồi có cùng mã HTTP và kiểu nội dung. Khi đối chiếu phần thân phản hồi, tôi xác định một phản hồi chứa ảnh sản phẩm, phản hồi còn lại làm lộ thông tin tài khoản Linux.

## PT-02 · File path traversal, traversal sequences blocked with absolute path bypass

| Language | Report | Summary | Evidence |
| --- | --- | --- | --- |
| English | [Full report](02-absolute-path-bypass/README.md) | [Executive summary](02-absolute-path-bypass/README.en.md) | [Capture 3](02-absolute-path-bypass/evidence/PT-02-03-response.png) |
| Tiếng Việt | [Báo cáo kỹ thuật](02-absolute-path-bypass/README.vi.md) | [Bản tóm tắt](02-absolute-path-bypass/summary.vi.md) | [Ảnh 3](02-absolute-path-bypass/evidence/PT-02-03-response.png) |

One response reported a file error. Another disclosed Linux account records. This case examines what a SOC analyst needs to distinguish a missing file from a policy denial.

Một phản hồi báo lỗi tệp, một phản hồi khác làm lộ dữ liệu tài khoản Linux. Báo cáo phân tích căn cứ để SOC phân biệt lỗi thiếu tệp với trường hợp ứng dụng từ chối truy cập.
