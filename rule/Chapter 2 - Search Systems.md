# Chương 2: Các hệ thống tìm kiếm (Search Systems)

Các hệ thống tìm kiếm là những gì chúng ta thường gọi là Công cụ tìm kiếm (Google, Bing, DuckDuckGo, v.v.). Đây là những hệ thống cực kỳ phức tạp, giải quyết một số thách thức lớn nhất trong lịch sử công nghệ.

Các hệ thống tìm kiếm có bốn trách nhiệm chính:

1. **Thu thập dữ liệu (Crawling)**: Quá trình đi qua mạng Web và phân tích nội dung trong tất cả các trang web. Đây là một nhiệm vụ khổng lồ vì có hơn 350 triệu tên miền đang hoạt động.
2. **Lập chỉ mục (Indexing)**: Tìm nơi lưu trữ tất cả dữ liệu thu thập được trong giai đoạn thu thập dữ liệu để có thể truy cập sau này.
3. **Kết xuất (Rendering)**: Thực thi bất kỳ tài nguyên nào trên trang như JavaScript để cải thiện các tính năng và làm phong phú nội dung trang web. Quá trình này không xảy ra cho tất cả các trang và đôi khi xảy ra sau khi nội dung đã được lập chỉ mục (nếu tại thời điểm thu thập dữ liệu không có đủ tài nguyên để thực thi JS).
4. **Xếp hạng (Ranking)**: Truy vấn dữ liệu để tạo ra các trang kết quả phù hợp dựa trên nội dung người dùng nhập vào. Đây là lúc các tiêu chí xếp hạng khác nhau được áp dụng để đưa ra câu trả lời tốt nhất cho người dùng.

Trong phần tiếp theo, chúng ta sẽ tìm hiểu cụ thể hơn về cách thức hoạt động của **Googlebot** - trình thu thập dữ liệu web của Google.

---

**Tổng kết:** Bạn đã nắm được bốn giai đoạn cốt lõi của một hệ thống tìm kiếm. Tiếp theo, chúng ta sẽ tìm hiểu sâu hơn về Trình thu thập dữ liệu web (Web Crawlers).
