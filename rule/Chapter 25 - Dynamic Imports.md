# Chương 25: Nhập động (Dynamic Imports)

Trong bài học này, chúng ta sẽ tìm hiểu cách giảm lượng JavaScript tải ban đầu từ các thư viện bên thứ ba bằng cách sử dụng **Dynamic Imports**.

## Khái niệm Dynamic Imports
Next.js hỗ trợ tính năng `import()` của ES2020. Với tính năng này, bạn có thể nhập các mô-đun JavaScript một cách linh động chỉ khi cần thiết. Chúng cũng hoạt động tốt với kết xuất phía máy chủ (SSR).

Hãy coi Dynamic Imports là một cách khác để chia nhỏ mã (code-splitting) thành các phần (chunks) dễ quản lý hơn, giúp trang web tải nhanh hơn.

## Ví dụ thực tế
Giả sử bạn sử dụng thư viện `fuse.js` để tìm kiếm và `lodash` để xử lý dữ liệu. Thay vì nhập chúng ở đầu tệp (khiến chúng luôn bị tải khi mở trang), bạn có thể nhập chúng ngay trong sự kiện người dùng thao tác.

```javascript
<input
  type="text"
  placeholder="Tìm kiếm quốc gia..."
  onChange={async (e) => {
    const { value } = e.currentTarget;

    // Tải thư viện động khi người dùng bắt đầu nhập
    const Fuse = (await import('fuse.js')).default;
    const { now } = await import('lodash-es');

    const fuse = new Fuse(countries, { keys: ['name'], threshold: 0.3 });
    const searchResult = fuse.search(value).map((result) => result.item);
    
    // Xử lý kết quả...
    console.info({ searchedAt: now() });
  }}
/>
```

## Lợi ích SEO
Bằng cách sử dụng Dynamic Imports, bạn giải quyết được vấn đề "Remove unused JavaScript" (Loại bỏ JavaScript không sử dụng) khi tải trang ban đầu. Điều này giúp cải thiện chỉ số **Time to Interactive (TTI)**, từ đó nâng cao điểm số **First Input Delay (FID)**.

---

**Tổng kết:** Đừng tải mọi thứ cùng một lúc. Hãy chỉ tải những gì cần thiết để trang web của bạn phản hồi nhanh hơn. Tiếp theo, chúng ta sẽ tìm hiểu về Dynamic Imports dành cho Component.
