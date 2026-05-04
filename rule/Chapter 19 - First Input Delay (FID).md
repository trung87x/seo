# Chương 19: Độ trễ tương tác đầu tiên (First Input Delay - FID)

Chỉ số **First Input Delay (FID)** đo lường cảm nhận của người dùng về khả năng tương tác và phản hồi của một trang web.

## FID đo lường cái gì?
Hãy tưởng tượng bạn nhấp vào một ô nhập liệu (input box) nhưng không có gì xảy ra ngay lập tức - sự khó chịu này chính là kết quả của việc độ trễ tương tác đầu tiên quá lớn. FID đo lường thời gian từ khi người dùng tương tác lần đầu (ví dụ: nhấp vào liên kết, nhấn nút) đến khi trình duyệt thực sự có thể bắt đầu xử lý các trình xử lý sự kiện để phản hồi tương tác đó.

## Đặc điểm của FID
- **Dữ liệu thực tế (Field data)**: FID yêu cầu dữ liệu từ người dùng thực tế và không thể đo lường trong môi trường phòng thí nghiệm (như Google Lighthouse).
- **Chỉ số thay thế**: Tuy nhiên, chỉ số **Total Blocking Time (TBT)** có thể đo lường được trong phòng thí nghiệm và giúp nắm bắt các vấn đề ảnh hưởng đến khả năng tương tác tương tự như FID.

*Lưu ý: Google hiện đã bắt đầu chuyển dịch sang sử dụng chỉ số **INP (Interaction to Next Paint)** để thay thế FID nhằm đo lường khả năng phản hồi toàn diện hơn trong suốt vòng đời của trang.*

---

**Tổng kết:** FID là thước đo sự hài lòng của người dùng khi họ bắt đầu thao tác trên trang web. Tiếp theo, chúng ta sẽ tìm hiểu về chỉ số đo lường độ ổn định hình ảnh: Cumulative Layout Shift (CLS).
