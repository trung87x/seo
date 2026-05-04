# Chương 3: Trình thu thập dữ liệu web là gì? (What are Web Crawlers?)

Để trang web của bạn xuất hiện trong kết quả tìm kiếm, các công cụ tìm kiếm (Google, Bing, Yandex, v.v.) sử dụng các trình thu thập dữ liệu web (web crawlers) để khám phá các trang web và các trang con của chúng.

Trình thu thập dữ liệu web là một loại bot mô phỏng người dùng và điều hướng qua các liên kết tìm thấy trên trang web để lập chỉ mục các trang đó. Chúng tự nhận diện bằng các **User-Agents** tùy chỉnh. Google có nhiều trình thu thập dữ liệu, nhưng phổ biến nhất là **Googlebot Desktop** và **Googlebot Smartphone**.

## Googlebot hoạt động như thế nào?

Quá trình hoạt động của Googlebot có thể tóm tắt qua các bước sau:

1. **Tìm kiếm URL**: Google lấy URL từ nhiều nguồn như Google Search Console, các liên kết giữa các trang web hoặc sơ đồ trang web (Sitemaps).
2. **Thêm vào Hàng đợi thu thập dữ liệu (Crawl Queue)**: Các URL này được đưa vào hàng đợi để Googlebot xử lý. Thời gian chờ có thể từ vài giây đến vài ngày.
3. **Gửi yêu cầu HTTP**: Trình thu thập dữ liệu gửi yêu cầu HTTP và xử lý dựa trên mã trạng thái trả về:
   - **200**: Thu thập và phân tích cú pháp HTML.
   - **30X**: Đi theo các liên kết chuyển hướng (redirects).
   - **40X**: Ghi nhận lỗi và không tải HTML.
   - **50X**: Có thể quay lại sau để kiểm tra xem lỗi máy chủ đã được khắc phục chưa.
4. **Hàng đợi kết xuất (Render Queue)**: Nếu trang web có nội dung dựa trên JavaScript (phía máy khách), URL sẽ được đưa vào hàng đợi kết xuất. Quá trình này tiêu tốn nhiều tài nguyên hơn, vì vậy chỉ một tỷ lệ nhỏ các trang web được kết xuất đầy đủ. Đây là nơi Next.js hỗ trợ đắc lực với các chiến lược kết xuất linh hoạt.
5. **Sẵn sàng để lập chỉ mục**: Nếu đáp ứng đủ các tiêu chí, trang web sẽ đủ điều kiện để được lập chỉ mục và hiển thị trong kết quả tìm kiếm.

---

**Tổng kết:** Bạn đã hiểu cách thức hoạt động cơ bản của trình thu thập dữ liệu và các bước để một URL được xử lý. Tiếp theo, chúng ta sẽ đi sâu vào giai đoạn Thu thập dữ liệu và Lập chỉ mục.
