# Code Review

Đánh giá toàn diện về bảo mật và chất lượng của các thay đổi chưa được commit:

1. Lấy các tệp đã thay đổi: `git diff --name-only HEAD`

2. Đối với mỗi tệp đã thay đổi, kiểm tra:

**Vấn Đề Bảo Mật (NGHIÊM TRỌNG):**
- Thông tin xác thực, khóa API, token được hardcode
- Lỗ hổng SQL injection
- Lỗ hổng XSS
- Thiếu xác thực đầu vào
- Các dependency không an toàn
- Rủi ro Path traversal

**Chất Lượng Mã (CAO):**
- Hàm > 50 dòng
- Tệp > 800 dòng
- Độ sâu lồng nhau > 4 cấp
- Thiếu xử lý lỗi
- Các câu lệnh console.log
- Bình luận TODO/FIXME
- Thiếu JSDoc cho các API công khai

**Các Phương Pháp Hay Nhất (TRUNG BÌNH):**
- Các mẫu đột biến (sử dụng bất biến thay thế)
- Sử dụng Emoji trong mã/bình luận
- Thiếu kiểm thử cho mã mới
- Các vấn đề về khả năng truy cập (a11y)

3. Tạo báo cáo với:
   - Mức độ nghiêm trọng: NGHIÊM TRỌNG, CAO, TRUNG BÌNH, THẤP
   - Vị trí tệp và số dòng
   - Mô tả vấn đề
   - Đề xuất sửa lỗi

4. Chặn commit nếu tìm thấy vấn đề NGHIÊM TRỌNG hoặc CAO

Không bao giờ phê duyệt mã có lỗ hổng bảo mật!