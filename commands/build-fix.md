# Build and Fix

Sửa lỗi TypeScript và build một cách tăng dần:

1. Chạy build: `npm run build` hoặc `pnpm build`

2. Phân tích đầu ra lỗi:
   - Nhóm theo tệp
   - Sắp xếp theo mức độ nghiêm trọng

3. Đối với mỗi lỗi:
   - Hiển thị ngữ cảnh lỗi (5 dòng trước/sau)
   - Giải thích vấn đề
   - Đề xuất sửa lỗi
   - Áp dụng sửa lỗi
   - Chạy lại build
   - Xác minh lỗi đã được giải quyết

4. Dừng lại nếu:
   - Sửa lỗi tạo ra lỗi mới
   - Cùng một lỗi tồn tại sau 3 lần thử
   - Người dùng yêu cầu tạm dừng

5. Hiển thị tóm tắt:
   - Lỗi đã sửa
   - Lỗi còn lại
   - Lỗi mới được giới thiệu

Sửa từng lỗi một để đảm bảo an toàn!