# Chương 24: Tối ưu hóa hình ảnh tự động (Automatic Image Optimization)

Sử dụng thẻ `<img>` HTML thông thường buộc bạn phải tự xử lý nhiều vấn đề như: tính phản hồi trên các kích thước màn hình, tối ưu hóa định dạng và tải chậm (lazy-loading). Thành phần **Image** của Next.js sẽ tự động hóa tất cả những việc này.

## Thành phần Image (`next/image`)
`next/image` là một phần mở rộng của thẻ `<img>` HTML, được phát triển để phù hợp với web hiện đại. Nó tự động thực hiện:
- **Thay đổi kích thước**: Phục vụ kích thước hình ảnh phù hợp cho từng loại thiết bị.
- **Tối ưu hóa định dạng**: Chuyển đổi sang các định dạng hiện đại như WebP hoặc AVIF nếu trình duyệt hỗ trợ.
- **Nâng cao hiệu suất**: Chỉ tải hình ảnh khi chúng sắp xuất hiện trong khung nhìn (lazy-loading).

## Ưu điểm vượt trội
1. **Tối ưu hóa theo yêu cầu (On-demand)**: Next.js tối ưu hóa hình ảnh khi người dùng yêu cầu, không phải tại thời điểm build. Điều này giúp thời gian build không bị tăng lên dù bạn có 10 hay 10 triệu hình ảnh.
2. **Tránh thay đổi bố cục (Avoids CLS)**: Hình ảnh luôn được dành sẵn không gian để tránh hiện tượng nhảy bố cục (Cumulative Layout Shift) khi đang tải.
3. **Tải chậm mặc định**: Hình ảnh bên ngoài khung nhìn sẽ không được tải, giúp tăng tốc độ tải trang ban đầu.

## Cách sử dụng

```tsx
import Image from 'next/image';

// Trước đây:
// <img src="large-image.jpg" alt="Mô tả ảnh" />

// Hiện tại với Next.js:
<Image
  src="/large-image.jpg"
  alt="Mô tả ảnh"
  width={800}
  height={600}
/>
```

*Lưu ý: Các thuộc tính `width` và `height` nên tương ứng với tỷ lệ khung hình của ảnh gốc để Next.js tính toán không gian hiển thị chính xác.*

---

**Tổng kết:** Sử dụng `next/image` là cách đơn giản nhất để cải thiện điểm số LCP và CLS của bạn. Tiếp theo, chúng ta sẽ tìm hiểu về Dynamic Imports.
