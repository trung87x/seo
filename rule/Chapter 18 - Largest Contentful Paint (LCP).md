# Chương 18: Thời gian hiển thị thành phần lớn nhất (Largest Contentful Paint - LCP)

Chỉ số **Largest Contentful Paint (LCP)** tập trung vào hiệu suất tải của trang web. LCP đo lường thời gian cần thiết để phần tử lớn nhất trên trang xuất hiện trong khung nhìn (viewport).

## LCP đo lường cái gì?
Phần tử này có thể là:
- Một khối văn bản lớn.
- Một video hoặc hình ảnh chiếm diện tích chính trên trang.

**Lưu ý**: LCP khác với **First Contentful Paint (FCP)**. FCP đo lường thời gian từ khi trang bắt đầu tải đến khi phần tử *đầu tiên* (bất kể kích thước) được hiển thị trên màn hình.

## Đặc điểm của LCP
Khi DOM được kết xuất, phần tử lớn nhất trên trang có thể thay đổi. Chỉ số LCP sẽ không ngừng đếm cho đến khi hình ảnh hoặc phần tử lớn nhất thực sự được hiển thị hoàn toàn trên màn hình.

---

**Tổng kết:** LCP là chỉ số then chốt để đánh giá người dùng cảm thấy trang web tải nhanh như thế nào. Tiếp theo, chúng ta sẽ tìm hiểu về chỉ số đo lường khả năng tương tác: First Input Delay (FID).
