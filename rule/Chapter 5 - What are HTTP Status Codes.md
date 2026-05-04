# Chương 5: Mã trạng thái HTTP là gì? (What are HTTP Status Codes?)

Mã trạng thái phản hồi HTTP cho biết một yêu cầu HTTP cụ thể đã được hoàn thành thành công hay chưa. Trong ngữ cảnh SEO, có một số mã trạng thái quan trọng mà bạn cần lưu ý.

## 200 OK
Đây là mã trạng thái thành công mặc định khi Next.js hiển thị trang thành công. Một trang **bắt buộc** phải trả về mã 200 để được Google lập chỉ mục.

## 301 / 308 (Chuyển hướng vĩnh viễn)
- **301 Moved Permanently**: Tài nguyên đã được chuyển vĩnh viễn sang URL mới.
- **308 Permanent Redirect**: Phiên bản mới hơn và được Next.js ưu tiên sử dụng. Khác với 301, 308 không cho phép thay đổi phương thức yêu cầu từ POST sang GET.
- **Cách dùng trong Next.js**: Thiết lập trong `next.config.js` hoặc trả về từ `getStaticProps`.

## 302 Found (Chuyển hướng tạm thời)
Sử dụng khi tài nguyên chỉ tạm thời chuyển sang URL khác (ví dụ: trang khuyến mãi hoặc chuyển hướng theo vị trí). Trong hầu hết các trường hợp khác, bạn nên dùng 301.

## 404 Not Found
Trình khởi tạo lỗi khi máy chủ không tìm thấy tài nguyên yêu cầu.
- Lỗi 404 không hẳn là xấu nếu URL thực sự không tồn tại, nhưng quá nhiều lỗi 404 trên trang web có thể ảnh hưởng tiêu cực đến xếp hạng tìm kiếm.
- **Next.js**: Tự động trả về 404 cho các URL không tồn tại. Bạn có thể tạo trang `pages/404.js` để tùy chỉnh giao diện.

## 410 Gone
Cho biết tài nguyên đã bị xóa vĩnh viễn và sẽ không bao giờ quay lại. Mã này thông báo cho bot rằng chúng không cần quay lại để thu thập dữ liệu nội dung này nữa. Thích hợp cho các sản phẩm đã ngừng kinh doanh hoặc các bài viết blog bị xóa bỏ.

## 500 Internal Server Error
Lỗi không mong muốn từ phía máy chủ. Next.js tự động trả về mã này khi ứng dụng gặp lỗi nghiêm trọng. Bạn có thể tùy chỉnh trang này qua `pages/500.js`.

## 503 Service Unavailable
Máy chủ hiện không sẵn sàng xử lý yêu cầu (thường do bảo trì hoặc quá tải). Nên sử dụng mã này khi trang web tạm dừng hoạt động trong thời gian dài để tránh bị mất thứ hạng SEO.

---

**Tổng kết:** Hiểu rõ các mã trạng thái HTTP giúp bạn điều hướng bot và người dùng một cách chính xác, bảo vệ thứ hạng tìm kiếm của trang web. Tiếp theo, chúng ta sẽ tìm hiểu về tệp `robots.txt`.
