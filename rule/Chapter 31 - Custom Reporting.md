# Chương 31: Báo cáo tùy chỉnh (Custom Reporting)

Bên cạnh việc sử dụng Next.js Speed Insights, bạn hoàn toàn có thể sử dụng bộ chuyển tiếp (relayer) có sẵn của Next.js để gửi dữ liệu hiệu suất đến dịch vụ riêng của mình hoặc các công cụ như Google Analytics.

## Hàm `reportWebVitals`
Next.js cung cấp một hàm đặc biệt tên là `reportWebVitals` giúp bạn nắm bắt các chỉ số Web Vitals trong thời gian thực.

### Cách triển khai
Mở tệp `pages/_app.js` và xuất hàm sau:

```javascript
export function reportWebVitals(metric) {
  console.log(metric);
  
  // Bạn có thể gửi dữ liệu đến dịch vụ của mình tại đây
  // Ví dụ: sendToAnalytics(metric);
}
```

### Kiểm tra kết quả
1. Xây dựng và khởi chạy ứng dụng:
   ```bash
   npm run build && npm run start
   ```
2. Mở trình duyệt Chrome và kiểm tra tab **Console** trong **DevTools**.
3. Bạn sẽ thấy các đối tượng chỉ số (metric objects) xuất hiện. 
   - *Lưu ý*: Chỉ số **FID** sẽ chỉ xuất hiện sau khi bạn có tương tác đầu tiên với trang web.

---

**Tổng kết:** Tự tạo báo cáo giúp bạn chủ động hơn trong việc lưu trữ và phân tích dữ liệu hiệu suất theo nhu cầu riêng của dự án. Tiếp theo, chúng ta sẽ tìm hiểu về các công cụ hỗ trợ khác.
