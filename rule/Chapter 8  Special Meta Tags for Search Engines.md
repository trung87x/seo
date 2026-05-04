# Chương 8: Các thẻ Meta đặc biệt dành cho công cụ tìm kiếm (Special Meta Tags)

Các thẻ Meta robots là những **chỉ thị (directives)** mà các công cụ tìm kiếm luôn tuân thủ. Việc thêm các thẻ này giúp quá trình lập chỉ mục trang web của bạn trở nên dễ dàng và chính xác hơn.

## Chỉ thị vs Gợi ý

- **Chỉ thị (Directives)**: Như thẻ Meta robots hoặc tệp `robots.txt`, các công cụ tìm kiếm **bắt buộc** phải tuân theo.
- **Gợi ý (Suggestions)**: Như thẻ **Canonical**, đây là những đề xuất mà Google có thể quyết định tuân theo hoặc không.

## Thẻ Meta Robots

Đây là thẻ phổ biến nhất để điều khiển hành vi của bot ở cấp độ từng trang.

```html
<meta name="robots" content="noindex,nofollow" />
```

- **noindex**: Yêu cầu không hiển thị trang này trong kết quả tìm kiếm. Thường dùng cho trang cài đặt, trang tìm kiếm nội bộ, hoặc các trang chính sách.
- **nofollow**: Yêu cầu bot không đi theo (crawl) các liên kết có trên trang này.

Nếu bạn muốn cho phép tất cả (mặc định), giá trị sẽ là `index,follow` hoặc `all`.

## Thẻ Googlebot

Thẻ này dành riêng cho Google. Bạn có thể sử dụng nó nếu muốn có quy tắc riêng cho Googlebot và một quy tắc chung cho các bot khác.

```html
<meta name="googlebot" content="noindex,nofollow" />
```

## Các thẻ Meta khác của Google

- **nositelinkssearchbox**: Khi người dùng tìm kiếm trang web của bạn, Google đôi khi hiển thị một hộp tìm kiếm dành riêng cho trang của bạn. Thẻ này yêu cầu Google **không** hiển thị hộp tìm kiếm đó.
  ```html
  <meta name="google" content="nositelinkssearchbox" />
  ```
- **notranslate**: Yêu cầu Google không cung cấp tính năng dịch tự động cho trang này trong kết quả tìm kiếm.
  ```html
  <meta name="google" content="notranslate" />
  ```

## Cách triển khai trong Next.js

Sử dụng thành phần `Head` từ `next/head` để thêm các thẻ này vào phần `<head>` của trang.

```tsx
import Head from 'next/head';

function IndexPage() {
  return (
    <div>
      <Head>
        <title>Ví dụ thẻ Meta</title>
        <meta name="google" content="nositelinkssearchbox" key="sitelinks" />
        <meta name="google" content="notranslate" key="notranslate" />
      </Head>
      <p>Trang này đang sử dụng các thẻ meta đặc biệt!</p>
    </div>
  );
}

export default IndexPage;
```
*Lưu ý: Sử dụng thuộc tính `key` để đảm bảo thẻ không bị trùng lặp khi render.*

---

**Tổng kết:** Bạn đã nắm được cách sử dụng các chỉ thị quan trọng để kiểm soát cách bot tìm kiếm tương tác với từng trang web. Tiếp theo, chúng ta sẽ tìm hiểu về Thẻ Canonical.
