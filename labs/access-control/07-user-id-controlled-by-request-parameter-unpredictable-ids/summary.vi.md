# Tóm tắt AC-07: User ID controlled by request parameter, with unpredictable user IDs

- **Lỗ hổng:** IDOR / Broken Access Control tại endpoint `/my-account?id=<uuid>`, kết hợp rò rỉ UUID qua liên kết tác giả `/blogs?userId=<uuid>`.
- **Bằng chứng chính:**
  - `evidence/AC-07-author-carlos.jpg`: Tên tác giả `carlos` trên bài viết công khai.
  - `evidence/AC-07-carlos-uuid-url.jpg`: UUID `43e888ac-72dc-443a-966d-379b509bf303` lộ qua URL `/blogs?userId=`.
  - `evidence/AC-07-wiener-account.jpg`: Request/response hợp lệ của `wiener` (`541fcb4e-66d1-42b0-8f12-6169747b3339`).
  - `evidence/AC-07-carlos-api-key.jpg`: Dùng cookie phiên của `wiener` truy xuất API key của `carlos` (`5Bj9TXtJwqeFUzwbnkjQReAYWHn5bn9z`).
  - `evidence/AC-07-submit-solution.png`: Nộp API key của `carlos`.
  - `evidence/AC-07-solved.png`: Xác nhận hoàn tất lab.
- **Truy vết SOC:** Xem `spl/profile-access-review.spl` và mục 5 (SOC Analyst Capture & Incident Tracing) trong `README.vi.md`.
