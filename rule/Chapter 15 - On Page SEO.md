# Chương 15: SEO trên trang (On-page SEO)

SEO trên trang (On-page SEO) tập trung vào cấu trúc tiêu đề (headings) và liên kết (links) để tạo nên khung sườn cho trang web. Tiêu đề chỉ định mức độ quan trọng của nội dung, trong khi liên kết kết nối mạng lưới web lại với nhau.

## 1. Tiêu đề và thẻ H1 (Headings & H1)
Thẻ tiêu đề giúp người dùng hiểu cấu trúc trang và các công cụ tìm kiếm biết phần nào là quan trọng nhất.
- Thẻ tiêu đề có mức độ từ 1 đến 6.
- **Thẻ H1** là quan trọng nhất và mỗi trang chỉ nên có **duy nhất một thẻ H1**.
- Nội dung thẻ H1 nên phản ánh chủ đề chính của trang và tương đồng với thẻ tiêu đề (title tag) trong metadata.

```javascript
function Page() {
  return <h1>Tiêu đề chính của trang</h1>;
}
```

## 2. Liên kết nội bộ (Internal Links)
Liên kết là huyết mạch của internet. Các trang web nhận được nhiều liên kết thường được coi là đáng tin cậy hơn.
- Google sử dụng thuật toán **PageRank** để chấm điểm các tên miền dựa trên số lượng và chất lượng của các liên kết mà chúng nhận được.
- Bạn nên bao gồm cả liên kết nội bộ (giữa các trang trong web của bạn) và liên kết bên ngoài (đến các trang web uy tín khác).
- Luôn sử dụng thuộc tính `href` để bot có thể tính toán PageRank.

## 3. Sử dụng next/link trong Next.js
Next.js cung cấp thành phần `Link` để tối ưu hóa việc chuyển hướng giữa các trang.

```tsx
import Link from 'next/link';

function NavLink({ href, name }) {
  return (
    <Link href={href}>
      <a>{name}</a>
    </Link>
  );
}
```

- **SEO Tip**: Thuộc tính `href` là bắt buộc. Khi Google quét trang, nó sẽ đi theo liên kết này mà không cần dựa vào JavaScript.
- **Lưu ý với passHref**: Nếu con của `Link` là một component tùy chỉnh (ví dụ khi dùng `styled-components`), bạn **phải** thêm thuộc tính `passHref` vào `Link`. Nếu không, thẻ `<a>` sẽ không có thuộc tính `href`, gây ảnh hưởng xấu đến SEO.

```tsx
import Link from 'next/link';
import styled from 'styled-components';

const RedLink = styled.a`color: red;`;

function NavLink({ href, name }) {
  return (
    <Link href={href} passHref>
      <RedLink>{name}</RedLink>
    </Link>
  );
}
```

---

**Tổng kết:** Cấu trúc tiêu đề rõ ràng và sử dụng liên kết đúng cách là chìa khóa để bot tìm kiếm hiểu và đánh giá cao trang web của bạn. Tiếp theo, chúng ta sẽ tìm hiểu về Hiệu suất Web và Core Web Vitals.
