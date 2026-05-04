# Chương 14: Siêu dữ liệu (Metadata)

Metadata là bản tóm tắt nội dung của trang web, được sử dụng để gắn tiêu đề (title), mô tả (description) và hình ảnh (image) cho trang.

## 1. Tiêu đề (Title)
Thẻ tiêu đề là một trong những yếu tố SEO quan trọng nhất:
- Là thứ người dùng nhìn thấy đầu tiên trên kết quả tìm kiếm.
- Giúp Google hiểu nội dung trang web. Bạn nên chèn các từ khóa quan trọng vào đây.

## 2. Mô tả (Description)
Thẻ mô tả bổ trợ cho tiêu đề. Mặc dù không trực tiếp ảnh hưởng đến xếp hạng, nhưng nó tác động lớn đến tỷ lệ nhấp (Click-through-rate - CTR). Nếu mô tả chứa từ khóa người dùng tìm kiếm, các từ đó sẽ được **in đậm**.

## Cách triển khai trong Next.js

Sử dụng thành phần `Head` để thiết lập:

```tsx
import Head from 'next/head';

function IndexPage() {
  return (
    <div>
      <Head>
        <title>iPhone 12 Pro Max Giá Tốt - Giảm Giá Khủng | Apple Store</title>
        <meta name="description" content="Mua ngay iPhone 12 Pro Max với giá ưu đãi cực hấp dẫn tại cửa hàng gần nhất." key="desc" />
      </Head>
      <h1>Danh sách iPhone</h1>
    </div>
  );
}
```

## Open Graph (OG) và Thẻ Mạng xã hội
Giao thức Open Graph (ban đầu của Facebook) tiêu chuẩn hóa cách metadata được sử dụng để hiển thị các "thẻ phong phú" (rich cards) khi chia sẻ link trên Facebook, LinkedIn, Zalo, v.v. Twitter cũng có hệ thống thẻ riêng (Twitter Cards).

```tsx
<Head>
  <meta property="og:title" content="Tiêu đề hiển thị trên MXH" />
  <meta property="og:description" content="Mô tả hiển thị trên MXH" />
  <meta property="og:image" content="https://example.com/image.jpg" />
</Head>
```

## Dữ liệu cấu trúc (Structured Data)
Dữ liệu cấu trúc giúp công cụ tìm kiếm hiểu sâu hơn về nội dung trang (ví dụ: đây là một sản phẩm, một công thức nấu ăn, hay một bài đánh giá). Định dạng phổ biến nhất hiện nay là **JSON-LD** sử dụng từ vựng của **schema.org**.

Ví dụ thêm dữ liệu cấu trúc cho sản phẩm:

```tsx
function ProductPage() {
  const jsonLd = {
    "@context": "https://schema.org/",
    "@type": "Product",
    "name": "Điện thoại iPhone 12",
    "description": "Sản phẩm chính hãng Apple.",
    "brand": { "@type": "Brand", "name": "Apple" },
    "offers": {
      "@type": "Offer",
      "priceCurrency": "VND",
      "price": "20000000"
    }
  };

  return (
    <Head>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
        key="product-jsonld"
      />
    </Head>
  );
}
```

---

**Tổng kết:** Metadata giúp trang web của bạn trông chuyên nghiệp và hấp dẫn hơn trên cả công cụ tìm kiếm lẫn mạng xã hội. Tiếp theo, chúng ta sẽ tìm hiểu về On-page SEO.
