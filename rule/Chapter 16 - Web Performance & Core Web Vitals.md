# Chương 16: Hiệu suất Web và Core Web Vitals (Web Performance)

**Web Vitals** là một sáng kiến của Google nhằm cung cấp các hướng dẫn và chỉ số thống nhất để đo lường trải nghiệm của người dùng cuối trên trang web.

## Core Web Vitals là gì?
**Core Web Vitals** là một tập hợp con của Web Vitals, hiện bao gồm ba chỉ số chính đo lường tốc độ tải, khả năng tương tác và độ ổn định về mặt hình ảnh:
- **Largest Contentful Paint (LCP)**: Đo lường tốc độ tải (thời gian hiển thị phần tử lớn nhất).
- **First Input Delay (FID)**: Đo lường khả năng tương tác (thời gian phản hồi lần đầu). *Lưu ý: Hiện nay Google đã thay thế FID bằng INP (Interaction to Next Paint) trong hầu hết các công cụ đo lường.*
- **Cumulative Layout Shift (CLS)**: Đo lường độ ổn định hình ảnh (mức độ dịch chuyển bố cục bất ngờ).

## Tại sao bạn cần quan tâm?
Việc đạt điểm số cao trong các chỉ số này không chỉ tạo ra trải nghiệm mượt mà hơn cho người dùng mà còn ảnh hưởng trực tiếp đến **thứ hạng tìm kiếm**. Google chính thức sử dụng Core Web Vitals như một yếu tố xếp hạng quan trọng. Các chỉ số kém có thể làm giảm lưu lượng truy cập và ảnh hưởng xấu đến công việc kinh doanh của bạn.

## Nội dung bài học này:
- Nền tảng về Core Web Vitals.
- Ý nghĩa của Core Web Vitals đối với SEO và UX.
- Cách đo lường và theo dõi các chỉ số này trong quá trình phát triển.
- Cách cải thiện Core Web Vitals bằng các tính năng của Next.js.

---

**Tổng kết:** Hiệu suất web giờ đây không chỉ là trải nghiệm người dùng mà còn là một phần không thể tách rời của SEO. Tiếp theo, chúng ta sẽ đi sâu vào chi tiết các chỉ số Web Vitals.
