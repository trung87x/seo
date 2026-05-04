# Chương 13: Cấu trúc URL (URL Structure)

Cấu trúc URL là một phần quan trọng trong chiến lược SEO. Một URL tốt không chỉ giúp công cụ tìm kiếm hiểu nội dung trang web mà còn cải thiện trải nghiệm người dùng.

## Các nguyên tắc thiết kế URL tốt

1. **Tính ngữ nghĩa (Semantic)**: Sử dụng các từ ngữ có nghĩa thay vì các ID hoặc con số ngẫu nhiên.
   - *Tốt*: `/learn/basics/create-nextjs-app`
   - *Không tốt*: `/learn/course-1/lesson-1`
2. **Khuôn mẫu logic và nhất quán**: URL nên tuân theo một khuôn mẫu nhất quán giữa các trang. Ví dụ: tất cả sản phẩm nên nằm trong thư mục `/products/`.
3. **Tập trung vào từ khóa**: Google vẫn dựa nhiều vào từ khóa trong URL để hiểu mục đích của trang.
4. **Hạn chế sử dụng tham số (Parameters)**: Tránh xây dựng URL dựa trên các tham số (ví dụ: `?id=123`) vì chúng không có tính ngữ nghĩa và dễ làm bot nhầm lẫn.

## Định nghĩa Route trong Next.js

Next.js sử dụng hệ thống **File-system routing**. Mỗi tệp tin được thêm vào thư mục `pages` sẽ tự động trở thành một route.

- **Trang chủ**: `pages/index.js` → `example.com`
- **Danh sách sản phẩm**: `pages/products/index.js` → `example.com/products`
- **Chi tiết sản phẩm**: `pages/products/[slug].js` → `example.com/products/nextjs-shirt`

## Ví dụ Dynamic Routing với SEO

Dưới đây là cách triển khai một trang blog sử dụng **SSG** (Static Site Generation) để tối ưu SEO:

```javascript
// pages/blog/[slug].js
import Head from 'next/head';

export async function getStaticPaths() {
  const res = await fetch('https://api.example.com/posts');
  const posts = await res.json();

  const paths = posts.map((post) => ({
    params: { slug: post.slug },
  }));

  // fallback: 'blocking' giúp các bài viết mới được SSR khi chưa được build tĩnh
  return { paths, fallback: 'blocking' };
}

export async function getStaticProps({ params }) {
  const res = await fetch(`https://api.example.com/blog/${params.slug}`);
  const data = await res.json();

  return {
    props: { blog: data },
  };
}

function BlogPost({ blog }) {
  return (
    <>
      <Head>
        <title>{blog.title} | My Site</title>
      </Head>
      <div>
        <h1>{blog.title}</h1>
        <p>{blog.text}</p>
      </div>
    </>
  );
}

export default BlogPost;
```

---

**Tổng kết:** Cấu trúc URL rõ ràng, có ngữ nghĩa và tập trung vào từ khóa là nền tảng vững chắc cho SEO. Tiếp theo, chúng ta sẽ tìm hiểu sâu hơn về Metadata.
