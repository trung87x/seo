# Chương 20: Chỉ số thay đổi bố cục tích lũy (Cumulative Layout Shift - CLS)

Chỉ số **Cumulative Layout Shift (CLS)** đo lường độ ổn định tổng thể của bố cục trang web. Một trang web có bố cục thay đổi bất ngờ khi đang tải có thể dẫn đến sai sót ngoài ý muốn của người dùng và gây mất tập trung.

## CLS đo lường cái gì?
CLS xảy ra khi các phần tử bị dịch chuyển sau khi đã được DOM hiển thị ban đầu. 
- **Ví dụ**: Một khối văn bản đang hiển thị, đột nhiên một banner quảng cáo hoặc hình ảnh tải xong và chèn vào phía trên, đẩy khối văn bản xuống dưới đúng lúc người dùng đang định nhấp vào một liên kết.
- **Cách tính**: Điểm CLS được tính dựa trên sự kết hợp giữa **tác động (impact)** và **khoảng cách (distance)** của sự dịch chuyển.

## Chuyển động bất ngờ vs Chuyển động dự kiến
Điểm dịch chuyển bố cục chỉ được tính vào CLS nếu đó là **sự dịch chuyển bất ngờ**. 
- Nếu một phần tử mới được thêm vào DOM hoặc một phần tử hiện có thay đổi kích thước nhưng **không làm thay đổi vị trí** của các phần tử đã tải trước đó, nó sẽ không bị tính điểm trừ CLS.
- Các chuyển động xảy ra trong vòng 500ms sau khi người dùng tương tác (ví dụ: nhấp vào nút "Xem thêm" để mở rộng nội dung) cũng không bị tính vào CLS vì đó là chuyển động được dự báo trước.

---

**Tổng kết:** CLS đảm bảo trải nghiệm người dùng không bị gián đoạn bởi những dịch chuyển khó chịu. Tiếp theo, chúng ta sẽ tìm hiểu về Tác động SEO.
