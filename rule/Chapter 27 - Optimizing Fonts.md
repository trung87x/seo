# Chương 27: Tối ưu hóa Phông chữ (Optimizing Fonts)

Phông chữ tùy chỉnh đóng vai trò quan trọng trong việc xây dựng thương hiệu và thiết kế. Tuy nhiên, việc sử dụng web font không nên làm ảnh hưởng đến hiệu suất trang web.

## Tối ưu hóa Webfont tự động trong Next.js
Next.js có tính năng **Tối ưu hóa Webfont tự động** được tích hợp sẵn. Tính năng này hoạt động bằng cách nhúng trực tiếp (inline) mã CSS của phông chữ vào HTML tại thời điểm xây dựng (build time).

### Cách thức hoạt động
Việc nhúng mã CSS trực tiếp giúp loại bỏ một vòng lặp yêu cầu mạng bổ sung để lấy các khai báo phông chữ. Kết quả là cải thiện đáng kể các chỉ số **First Contentful Paint (FCP)** và **Largest Contentful Paint (LCP)**.

**Trước khi tối ưu hóa:** Cần một yêu cầu mạng bổ sung.
```html
<link href="https://fonts.googleapis.com/css2?family=Inter" rel="stylesheet" />
```

**Sau khi tối ưu hóa:** Next.js nhúng mã CSS trực tiếp cho bạn:
```html
<style data-href="https://fonts.googleapis.com/css2?family=Inter">
  @font-face{font-family:'Inter';font-style:normal; ... }
</style>
```

Kể từ Next.js 13+, bạn nên sử dụng thư viện `next/font` để tối ưu hóa phông chữ mạnh mẽ hơn nữa, bao gồm việc tự động tải về và lưu trữ phông chữ cục bộ (self-hosting), loại bỏ hoàn toàn các yêu cầu bên thứ ba đến Google Fonts.

---

**Tổng kết:** Tối ưu hóa phông chữ giúp trang web của bạn hiển thị nội dung văn bản nhanh hơn và chuyên nghiệp hơn. Tiếp theo, chúng ta sẽ tìm hiểu về Tối ưu hóa tập lệnh bên thứ ba.
