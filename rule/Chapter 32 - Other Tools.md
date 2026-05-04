# Chương 32: Các công cụ khác (Other Tools)

Ngoài các tính năng tích hợp sẵn của Next.js, Google cung cấp một hệ sinh thái các công cụ mạnh mẽ để đo lường và giám sát hiệu suất trang web.

## Các công cụ thu thập dữ liệu thực tế (Field Data)
Dữ liệu thực tế phản ánh trải nghiệm của người dùng thực sự trên trang web của bạn:
- **PageSpeed Insights**: Công cụ đo lường tốc độ trang web phổ biến nhất của Google, cung cấp cả dữ liệu thực tế và dữ liệu phòng thí nghiệm.
- **Chrome User Experience Report (CrUX)**: Tập dữ liệu mã nguồn mở về trải nghiệm của người dùng thực tế trên trình duyệt Chrome.
- **Search Console**: Cung cấp báo cáo Core Web Vitals chi tiết về các trang trên website của bạn đã được lập chỉ mục.

## Các công cụ đo lường trong phòng thí nghiệm (Lab Data)
Dữ liệu phòng thí nghiệm giúp bạn kiểm tra hiệu suất trong quá trình phát triển (trước khi triển khai):
- **Lighthouse**: Công cụ tự động mã nguồn mở giúp cải thiện chất lượng trang web (hiệu suất, khả năng truy cập, SEO...).
- **Chrome DevTools**: Bộ công cụ dành cho nhà phát triển được tích hợp trực tiếp vào trình duyệt Google Chrome.

*Lưu ý: Trong môi trường phòng thí nghiệm, bạn nên sử dụng chỉ số **Total Blocking Time (TBT)** để thay thế cho **First Input Delay (FID)**, vì FID chỉ có thể đo lường được từ tương tác của người dùng thực tế.*

---

**Tổng kết:** Việc kết hợp cả công cụ dữ liệu thực tế và dữ liệu phòng thí nghiệm sẽ mang lại cho bạn cái nhìn toàn diện nhất về hiệu suất. Tiếp theo, chúng ta sẽ tìm hiểu về cách sử dụng Data Studio với báo cáo CrUX.
