# Update Codemaps (Cập Nhật Codemap)

Phân tích cấu trúc codebase và cập nhật tài liệu kiến trúc:

1. Quét tất cả các tệp nguồn để tìm imports, exports và dependencies
2. Tạo các codemap tinh gọn token ở các định dạng sau:
   - `codemaps/architecture.md` - Kiến trúc tổng thể
   - `codemaps/backend.md` - Cấu trúc Backend
   - `codemaps/frontend.md` - Cấu trúc Frontend
   - `codemaps/data.md` - Mô hình dữ liệu và lược đồ

3. Tính toán phần trăm khác biệt so với phiên bản trước
4. Nếu thay đổi > 30%, yêu cầu sự chấp thuận của người dùng trước khi cập nhật
5. Thêm dấu thời gian mới vào mỗi codemap
6. Lưu báo cáo vào `.reports/codemap-diff.txt`

Sử dụng TypeScript/Node.js để phân tích. Tập trung vào cấu trúc cấp cao, không phải chi tiết triển khai.