# AUTH-02 · Vượt qua xác thực hai yếu tố (2FA simple bypass)

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Authentication](../README.md)

## Phát hiện

Sau khi kiểm tra mật khẩu của tài khoản `carlos:montoya` tại `POST /login`, ứng dụng chuyển hướng sang `/login2` để yêu cầu mã bảo mật 4 chữ số, nhưng không kiểm tra trạng thái hoàn tất 2FA ở endpoint `/my-account`.

## Tác động

Chỉ cần đổi trực tiếp URL từ `/login2` sang `/my-account`, kẻ tấn công bỏ qua hoàn toàn bước xác thực hai yếu tố và truy cập được trang tài khoản của `carlos` (`carlos@carlos-montoya.net`).

## Ưu tiên khắc phục

Quản lý trạng thái xác thực hoàn toàn phía máy chủ và từ chối truy cập mọi trang được bảo vệ (như `/my-account`) cho đến khi cả mật khẩu lẫn 2FA đều được xác minh. Chỉ cấp cookie phiên đã xác thực đầy đủ sau khi bước 2FA thành công.

[Phân tích kỹ thuật](README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
