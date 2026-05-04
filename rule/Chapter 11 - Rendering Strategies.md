# Chương 11: Các chiến lược kết xuất (Rendering Strategies)

Việc chọn đúng chiến lược kết xuất là yếu tố quan trọng nhất để tối ưu hóa SEO. Nguyên tắc cốt lõi là: **Dữ liệu và Metadata của trang phải có sẵn ngay khi tải trang mà không cần JavaScript.**

## 1. Static Site Generation (SSG) - Tạo trang tĩnh
HTML được tạo ra tại thời điểm xây dựng (build time) và được sử dụng lại cho mọi yêu cầu.
- **Ưu điểm SEO**: Đây là chiến lược tốt nhất cho SEO vì nội dung đã được kết xuất sẵn (pre-rendered) hoàn toàn, giúp bot dễ dàng thu thập và cải thiện hiệu suất tải trang.

## 2. Server-Side Rendering (SSR) - Kết xuất phía máy chủ
HTML được tạo ra tại thời điểm có yêu cầu (request time).
- **Ưu điểm SEO**: Giống như SSG, nội dung được kết xuất sẵn giúp bot hiểu trang web ngay lập tức. Phù hợp cho các trang có dữ liệu thay đổi liên tục.

## 3. Incremental Static Regeneration (ISR) - Tái tạo tĩnh gia tăng
Cho phép bạn tạo hoặc cập nhật các trang tĩnh sau khi đã build trang web mà không cần build lại toàn bộ site.
- **Ưu điểm SEO**: Giữ nguyên lợi ích của SSG nhưng có khả năng mở rộng cho hàng triệu trang mà vẫn đảm bảo nội dung luôn mới.

## 4. Client-Side Rendering (CSR) - Kết xuất phía máy khách
Toàn bộ quá trình kết xuất diễn ra trên trình duyệt bằng JavaScript. Ban đầu trang chỉ có một tệp HTML trống.
- **Lưu ý SEO**: Không được khuyến khích cho SEO vì bot có thể không chờ JavaScript chạy để lấy nội dung. Phù hợp cho các trang quản trị (dashboards) hoặc tài khoản người dùng không cần lập chỉ mục.

## Tổng kết chiến lược trong Next.js

Điểm mạnh của Next.js là cho phép bạn chọn chiến lược kết xuất **cho từng trang riêng biệt**:
- Bài viết blog: **SSG**.
- Bảng điều khiển người dùng: **CSR**.
- Bản tin thời sự cập nhật liên tục: **SSR/ISR**.

---

**Tổng kết:** Bạn đã hiểu rõ các chiến lược kết xuất và tầm ảnh hưởng của chúng đến SEO. Tiếp theo, chúng ta sẽ tìm hiểu về AMP.
