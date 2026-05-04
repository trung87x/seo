# Chương 28: Tối ưu hóa Tập lệnh bên thứ ba (Optimizing Third-Party Scripts)

Nhiều ứng dụng dựa vào JavaScript của bên thứ ba để bao gồm các chức năng như phân tích (analytics), quảng cáo (ads) và các tiện ích hỗ trợ khách hàng. Tuy nhiên, việc nhúng mã bên thứ ba quá sớm có thể làm chậm quá trình hiển thị nội dung trang và ảnh hưởng đến hiệu suất.

## Thành phần Script (`next/script`)
Next.js cung cấp thành phần `Script` tích hợp sẵn để tối ưu hóa việc tải bất kỳ tập lệnh bên thứ ba nào, đồng thời cho phép nhà phát triển quyết định thời điểm tải và thực thi tập lệnh đó.

### Ưu điểm so với cách truyền thống
Trước đây, bạn phải thêm thủ công vào `next/head`. Với `next/script`, bạn có thể đặt nó ở bất kỳ đâu trong component:

```tsx
import Script from 'next/script';

function IndexPage() {
  return (
    <div>
      <Script
        src="https://www.googletagmanager.com/gtag/js?id=123"
        strategy="afterInteractive"
      />
    </div>
  );
}
```

## Các chiến lược tải (`strategy`)
Thành phần Script giới thiệu thuộc tính `strategy` giúp bạn quyết định thời điểm tối ưu để tải tập lệnh:

1. **`afterInteractive` (Mặc định)**: Tải ngay sau khi trang có thể tương tác. Thường dùng cho các thẻ phân tích (Tag Manager, Analytics).
2. **`lazyOnload`**: Tải muộn hơn, trong thời gian trình duyệt rảnh rỗi. Thường dùng cho các widget chat hoặc các tính năng không khẩn cấp.
3. **`beforeInteractive`**: Tải trước khi trang có thể tương tác. Chỉ dùng cho các tập lệnh cực kỳ quan trọng cần thiết để render trang (như bot detection).

## Tại sao điều này quan trọng cho SEO?
Để không ảnh hưởng tiêu cực đến chỉ số **Largest Contentful Paint (LCP)**, hầu hết các tập lệnh bên thứ ba nên được trì hoãn tải cho đến khi nội dung chính của trang đã hoàn tất. Việc sử dụng đúng `strategy` giúp giải phóng tài nguyên trình duyệt để ưu tiên hiển thị nội dung cho người dùng trước.

---

**Tổng kết:** Đừng để các tập lệnh bên thứ ba làm chậm trang web của bạn. Hãy sử dụng `next/script` với chiến lược tải thông minh. Tiếp theo, chúng ta sẽ tìm hiểu về cách Giám sát các chỉ số Core Web Vitals.
