# Chương 23: Giới thiệu về Lighthouse (Introducing Lighthouse)

Trong bài học này, chúng ta sẽ tập trung vào cách đo lường các chỉ số **Core Web Vitals** thông qua một môi trường mô phỏng được gọi là **Lighthouse**.

## Lighthouse là gì?
Lighthouse hoạt động bằng cách thực hiện một loạt các kiểm tra (audits) trên một URL cụ thể. Dựa trên các kiểm tra này, nó tạo ra một báo cáo về hiệu suất của trang. Nếu có những khu vực cần cải thiện, báo cáo sẽ cung cấp thông tin chi tiết về cách khắc phục.

## Cách chạy Lighthouse (Chrome DevTools)
Để có kết quả chính xác nhất, bạn nên:
1. Mở trình duyệt **Chrome**.
2. Mở một cửa sổ **Ẩn danh (Incognito)** để tránh ảnh hưởng từ các plugin bên thứ ba.
3. Truy cập URL cần kiểm tra.
4. Mở **DevTools** (F12) và chọn tab **Lighthouse**.
5. Nhấp vào **Generate Report**.

## Kiểm tra với Bản dựng Sản xuất (Production Build)
Để nhận được báo cáo chính xác từ Lighthouse, ứng dụng của bạn phải luôn được kiểm tra bằng bản dựng sản xuất.

**Các bước thực hiện:**
1. Di chuyển vào thư mục dự án:
   ```bash
   cd nextjs-lighthouse
   ```
2. Xây dựng ứng dụng và khởi chạy máy chủ ở chế độ sản xuất:
   ```bash
   npm run build && npm run start
   ```

Sau khi chạy xong, hãy sử dụng Chrome DevTools để tạo báo cáo Lighthouse và bắt đầu tối ưu hóa các chỉ số dựa trên gợi ý của công cụ.

---

**Tổng kết:** Lighthouse là trợ thủ đắc lực giúp bạn nhìn thấu các vấn đề hiệu suất của trang web. Tiếp theo, chúng ta sẽ tìm hiểu về Tối ưu hóa Hình ảnh Tự động.
