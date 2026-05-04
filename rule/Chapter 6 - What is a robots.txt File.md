# Chương 6: Tệp robots.txt là gì? (What is a robots.txt File?)

Tệp `robots.txt` cho trình thu thập dữ liệu (crawler) của các công cụ tìm kiếm biết những trang hoặc tệp nào trình thu thập dữ liệu có thể hoặc không thể yêu cầu từ trang web của bạn. Đây là một tiêu chuẩn web mà hầu hết các "bot tốt" đều tham khảo trước khi yêu cầu bất cứ điều gì từ một tên miền.

## Tại sao cần dùng robots.txt?
Bạn có thể muốn bảo vệ một số khu vực nhất định trên trang web của mình khỏi bị thu thập dữ liệu (và do đó không được lập chỉ mục), ví dụ như:
- Trang quản trị (CMS/admin).
- Tài khoản người dùng trong thương mại điện tử.
- Một số tuyến API (API routes).

Tệp này phải được phục vụ tại thư mục gốc (root) của máy chủ.

## Cách thêm tệp robots.txt vào dự án Next.js
Nhờ tính năng phục vụ tệp tĩnh (static file serving) trong Next.js, chúng ta có thể dễ dàng thêm tệp `robots.txt` bằng cách tạo một tệp mới tên là `robots.txt` trong thư mục `public` ở thư mục gốc của dự án.

Ví dụ nội dung tệp `robots.txt`:
```text
# Chặn tất cả các trình thu thập dữ liệu truy cập vào /accounts
User-agent: *
Disallow: /accounts

# Cho phép tất cả các trình thu thập dữ liệu truy cập phần còn lại
User-agent: *
Allow: /
```

Khi bạn chạy ứng dụng với `npm run dev` (hoặc `yarn dev`), tệp sẽ có sẵn tại địa chỉ `http://localhost:3000/robots.txt`. 

**Lưu ý:** Thư mục `public` là nơi duy nhất được sử dụng để phục vụ các tài nguyên tĩnh và tên của nó không thể thay đổi.

---

**Tổng kết:** Bạn đã học cách sử dụng `robots.txt` để điều phối quyền truy cập của bot vào trang web. Tiếp theo, chúng ta sẽ tìm hiểu về Sơ đồ trang web XML (XML Sitemaps).
