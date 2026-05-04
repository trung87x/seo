# Chương 7: Sơ đồ trang web XML (XML Sitemaps)

Sơ đồ trang web (Sitemaps) là cách dễ nhất để giao tiếp với Google. Chúng chỉ định các URL thuộc về trang web của bạn và thời điểm chúng cập nhật để Google có thể dễ dàng phát hiện nội dung mới và thu thập dữ liệu trang web của bạn hiệu quả hơn.

## Tại sao bạn cần một Sitemap?
Theo Google, bạn có thể cần sitemap nếu:
- **Trang web của bạn rất lớn**: Crawler có thể bỏ sót các trang mới hoặc vừa cập nhật.
- **Có kho lưu trữ nội dung khổng lồ nhưng các trang bị cô lập**: Các trang không được liên kết tốt với nhau sẽ khó được tìm thấy nếu không có sitemap.
- **Trang web mới và có ít liên kết bên ngoài**: Googlebot khám phá web bằng cách đi theo các liên kết; nếu không ai liên kết đến bạn, sitemap là cứu cánh duy nhất.
- **Có nhiều nội dung đa phương tiện (video, hình ảnh)** hoặc xuất hiện trên Google News.

## Cách thêm Sitemap vào dự án Next.js

Có hai lựa chọn chính:

### 1. Thủ công (Manual)
Dành cho các trang web đơn giản và tĩnh. Bạn tạo tệp `sitemap.xml` trong thư mục `public`:

```xml
<!-- public/sitemap.xml -->
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://www.example.com/foo</loc>
    <lastmod>2021-06-01</lastmod>
  </url>
</urlset>
```

### 2. Năng động (Dynamic)
Dành cho các trang web có nội dung thay đổi thường xuyên. Bạn có thể tận dụng `getServerSideProps` để tạo sitemap theo yêu cầu (on-demand).

Tạo một tệp ví dụ: `pages/sitemap.xml.js`. Tệp này sẽ gọi API để lấy danh sách URL và trả về định dạng XML.

```javascript
// pages/sitemap.xml.js
const EXTERNAL_DATA_URL = 'https://jsonplaceholder.typicode.com/posts';

function generateSiteMap(posts) {
  return `<?xml version="1.0" encoding="UTF-8"?>
   <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
     <url><loc>https://mysite.com</loc></url>
     ${posts.map(({ id }) => {
       return `<url><loc>${`${EXTERNAL_DATA_URL}/${id}`}</loc></url>`;
     }).join('')}
   </urlset>`;
}

export async function getServerSideProps({ res }) {
  const request = await fetch(EXTERNAL_DATA_URL);
  const posts = await request.json();
  const sitemap = generateSiteMap(posts);

  res.setHeader('Content-Type', 'text/xml');
  res.write(sitemap);
  res.end();

  return { props: {} };
}

export default function SiteMap() {}
```

---

**Tổng kết:** Bạn đã học cách tạo và quản lý Sitemaps để giúp Google hiểu rõ cấu trúc trang web của bạn. Tiếp theo, chúng ta sẽ tìm hiểu về các Thẻ Meta đặc biệt cho công cụ tìm kiếm.
