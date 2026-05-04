# Chương 26: Nhập động cho Component (Dynamic Imports for Components)

Tiếp theo, chúng ta sẽ tập trung vào các React Component không cần thiết cho lần tải trang đầu tiên (ví dụ: các cửa sổ Modal, Popup).

## Sử dụng `next/dynamic`
Để nhập động các React Component, Next.js cung cấp hàm `next/dynamic`. Điều này giúp đảm bảo component hoạt động mượt mà như một React Component bình thường nhưng chỉ được tải khi cần.

### Ví dụ thực tế: Trì hoãn tải Modal
Giả sử bạn có một `CodeSampleModal` chứa nhiều mã nguồn nặng. Bạn có thể thay thế việc nhập tĩnh bằng nhập động:

```tsx
import dynamic from 'next/dynamic';

// Trước đây: import CodeSampleModal from '../components/CodeSampleModal';

// Hiện tại:
const CodeSampleModal = dynamic(() => import('../components/CodeSampleModal'), {
  ssr: false, // Tắt kết xuất phía máy chủ nếu component chỉ chạy ở trình duyệt
});
```

## Trì hoãn cho đến khi người dùng yêu cầu
Bằng cách kết hợp với render có điều kiện, component sẽ chỉ được tải về máy khách khi điều kiện đó thỏa mãn (ví dụ: khi người dùng nhấn nút mở Modal).

```tsx
{isModalOpen && (
  <CodeSampleModal
    isOpen={isModalOpen}
    closeModal={() => setIsModalOpen(false)}
  />
)}
```

Khi `isModalOpen` chuyển thành `true` lần đầu tiên, trình duyệt mới bắt đầu gửi yêu cầu tải JavaScript của component đó.

## Lợi ích
- **Giảm kích thước bundle ban đầu**: Loại bỏ mã nguồn của các component phụ trợ khỏi gói tải chính.
- **Cải thiện điểm số Lighthouse**: Giúp các chỉ số như TTI và FID trở nên "khỏe mạnh" hơn.

---

**Tổng kết:** Hãy sử dụng `next/dynamic` cho bất kỳ component nào không hiển thị ngay lập tức khi người dùng vừa vào trang. Tiếp theo, chúng ta sẽ tìm hiểu về Tối ưu hóa Font.
