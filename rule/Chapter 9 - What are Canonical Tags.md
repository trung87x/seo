# Chương 9: Thẻ Canonical là gì? (What are Canonical Tags?)

Một **URL chuẩn (canonical URL)** là URL của trang mà các công cụ tìm kiếm coi là đại diện nhất trong một nhóm các trang trùng lặp trên trang web của bạn.

## Tại sao thẻ Canonical lại quan trọng?

Nếu Google tìm thấy nhiều URL có nội dung giống nhau, họ có thể coi đó là nội dung trùng lặp và hạ thấp thứ hạng của chúng. Điều này có thể xảy ra do:
- Một sản phẩm có thể truy cập qua nhiều đường dẫn (ví dụ: `/products/phone` và `/phone`).
- Các tham số theo dõi chiến dịch marketing (như UTM parameters).
- Nội dung được đăng tải trên nhiều tên miền khác nhau.

Thẻ Canonical giúp Google biết URL nào là "nguồn gốc của sự thật" (original source of truth) để tập trung sức mạnh xếp hạng vào đó, thay vì phân tán cho nhiều trang trùng lặp.

## Cách sử dụng thẻ Canonical

Giả sử bạn muốn `https://example.com/products/phone` là trang chính thức, bạn sẽ thêm thẻ sau vào phần đầu (`head`) của tất cả các phiên bản trùng lặp:

```html
<link rel="canonical" href="https://example.com/products/phone" />
```

## Triển khai trong Next.js

Bạn có thể dễ dàng thêm thẻ này bằng cách sử dụng thành phần `Head` từ `next/head`.

```tsx
import Head from 'next/head';

function IndexPage() {
  return (
    <div>
      <Head>
        <title>Ví dụ thẻ Canonical</title>
        <link rel="canonical" href="https://example.com/blog/original-post" key="canonical" />
      </Head>
      <p>Nội dung này có thể tồn tại ở nhiều URL, nhưng đây là trang chuẩn.</p>
    </div>
  );
}

export default IndexPage;
```
*Lưu ý: Sử dụng thuộc tính `key="canonical"` để tránh việc render nhiều thẻ canonical trên cùng một trang.*

---

**Tổng kết:** Thẻ Canonical là công cụ đắc lực để giải quyết vấn đề nội dung trùng lặp và thống nhất sức mạnh SEO cho trang web. Tiếp theo, chúng ta sẽ tìm hiểu về Kết xuất và Xếp hạng.
