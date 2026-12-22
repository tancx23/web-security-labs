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
