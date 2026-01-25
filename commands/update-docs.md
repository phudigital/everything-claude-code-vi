# Update Documentation (Cập Nhật Tài Liệu)

Đồng bộ tài liệu từ nguồn sự thật (source-of-truth):

1. Đọc phần scripts trong `package.json`
   - Tạo bảng tham chiếu scripts
   - Bao gồm mô tả từ các bình luận

2. Đọc `.env.example`
   - Trích xuất tất cả các biến môi trường
   - Tài liệu hóa mục đích và định dạng

3. Tạo `docs/CONTRIB.md` với:
   - Quy trình phát triển
   - Các script có sẵn
   - Thiết lập môi trường
   - Quy trình kiểm thử

4. Tạo `docs/RUNBOOK.md` với:
   - Quy trình triển khai
   - Giám sát và cảnh báo
   - Các vấn đề phổ biến và cách khắc phục
   - Quy trình rollback

5. Xác định tài liệu lỗi thời:
   - Tìm các tài liệu không được sửa đổi trong 90+ ngày
   - Liệt kê để đánh giá thủ công

6. Hiển thị tóm tắt khác biệt

Nguồn sự thật duy nhất: `package.json` và `.env.example`