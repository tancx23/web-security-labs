# Path Traversal

[Portfolio](../../README.md) · [Trang chính](../../README.vi.md)

## PT-01 · File path traversal, simple case

| Language | Report | Summary | Evidence |
| --- | --- | --- | --- |
| English | [Full report](01-simple-case/README.md) | [Executive summary](01-simple-case/README.en.md) | [Capture 4](01-simple-case/evidence/PT-01-04-response.png) |
| Tiếng Việt | [Báo cáo kỹ thuật](01-simple-case/README.vi.md) | [Bản tóm tắt](01-simple-case/summary.vi.md) | [Ảnh 4](01-simple-case/evidence/PT-01-04-response.png) |

Two responses had the same HTTP status and media type. The response bodies showed that one contained a product image and the other disclosed Linux account data.

Hai phản hồi có cùng mã HTTP và kiểu nội dung. Body của một phản hồi chứa ảnh sản phẩm, còn body của phản hồi kia chứa dữ liệu tài khoản Linux.

## PT-02 · File path traversal, traversal sequences blocked with absolute path bypass

| Language | Report | Summary | Evidence |
| --- | --- | --- | --- |
| English | [Full report](02-absolute-path-bypass/README.md) | [Executive summary](02-absolute-path-bypass/README.en.md) | [Capture 3](02-absolute-path-bypass/evidence/PT-02-03-response.png) |
| Tiếng Việt | [Báo cáo kỹ thuật](02-absolute-path-bypass/README.vi.md) | [Bản tóm tắt](02-absolute-path-bypass/summary.vi.md) | [Ảnh 3](02-absolute-path-bypass/evidence/PT-02-03-response.png) |

In this PortSwigger Path Traversal lab, the product image service returned Linux account records in a response labeled `image/jpeg`.

Trong bài lab Path Traversal của PortSwigger, chức năng tải ảnh sản phẩm trả về các bản ghi tài khoản Linux trong phản hồi có kiểu nội dung `image/jpeg`.

## PT-03 · File path traversal, traversal sequences stripped non-recursively

| Language | Report | Summary | Evidence |
| --- | --- | --- | --- |
| English | [Full report](03-non-recursive-filter/README.md) | [Executive summary](03-non-recursive-filter/README.en.md) | [Capture 6](03-non-recursive-filter/evidence/PT-03-06-response.png) |
| Tiếng Việt | [Báo cáo kỹ thuật](03-non-recursive-filter/README.vi.md) | [Bản tóm tắt](03-non-recursive-filter/summary.vi.md) | [Ảnh 6](03-non-recursive-filter/evidence/PT-03-06-response.png) |

The report links the browser’s product image reference to four HTTP responses and documents a Linux account data disclosure despite non-recursive filtering.

Báo cáo đối chiếu ảnh sản phẩm trong trình duyệt với bốn phản hồi HTTP, qua đó xác nhận lộ thông tin tài khoản Linux dù ứng dụng đã lọc tên tệp.

## PT-04 · File path traversal, traversal sequences stripped with superfluous URL-decode

| Language | Report | Summary | Evidence |
| --- | --- | --- | --- |
| English | [Full report](04-superfluous-url-decode/README.md) | [Executive summary](04-superfluous-url-decode/README.en.md) | [Capture 7](04-superfluous-url-decode/evidence/PT-04-07-response.png) |
| Tiếng Việt | [Báo cáo kỹ thuật](04-superfluous-url-decode/README.vi.md) | [Bản tóm tắt](04-superfluous-url-decode/summary.vi.md) | [Ảnh 7](04-superfluous-url-decode/evidence/PT-04-07-response.png) |

Two responses shared the same status and media type. Their bodies revealed a product image in one case and Linux account records in the other. The report examines how to verify what reached the client.

Hai phản hồi có cùng mã HTTP và kiểu nội dung. Một phản hồi chứa ảnh sản phẩm, phản hồi còn lại chứa dữ liệu tài khoản Linux. Báo cáo phân tích cách xác minh dữ liệu đã đến phía người dùng.

## PT-05 · File path traversal, validation of start of path

| Language | Report | Summary | Evidence |
| --- | --- | --- | --- |
| English | [Full report](05-validation-of-start-of-path/README.md) | [Executive summary](05-validation-of-start-of-path/README.en.md) | [Capture 2](05-validation-of-start-of-path/evidence/PT-05-02-response.png) |
| Tiếng Việt | [Báo cáo kỹ thuật](05-validation-of-start-of-path/README.vi.md) | [Bản tóm tắt](05-validation-of-start-of-path/summary.vi.md) | [Ảnh 2](05-validation-of-start-of-path/evidence/PT-05-02-response.png) |

The service checked the path prefix and still exposed Linux account data. The report compares two responses and explains how to verify which file the service opened.

Ứng dụng kiểm tra phần đầu đường dẫn nhưng vẫn trả về dữ liệu tài khoản Linux. Báo cáo đối chiếu hai phản hồi và nêu cách xác minh tệp thực tế được mở.

## PT-06 · File path traversal, validation of file extension with null byte bypass

| Language | Report | Summary | Evidence |
| --- | --- | --- | --- |
| English | [Full report](06-file-extension-null-byte-bypass/README.md) | [Executive summary](06-file-extension-null-byte-bypass/README.en.md) | [Capture 3](06-file-extension-null-byte-bypass/evidence/PT-06-03-response.png) |
| Tiếng Việt | [Báo cáo kỹ thuật](06-file-extension-null-byte-bypass/README.vi.md) | [Bản tóm tắt](06-file-extension-null-byte-bypass/summary.vi.md) | [Ảnh 3](06-file-extension-null-byte-bypass/evidence/PT-06-03-response.png) |

Three responses show the limits of extension checks. The report compares a JPEG, an error message and a response containing Linux account records.

Báo cáo đối chiếu ảnh JPEG, thông báo lỗi và dữ liệu tài khoản Linux để đánh giá hiệu quả của việc kiểm tra đuôi tệp.
