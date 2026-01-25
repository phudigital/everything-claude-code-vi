# Test Coverage (Độ Bao Phủ Kiểm Thử)

Phân tích độ bao phủ kiểm thử và tạo các kiểm thử còn thiếu:

1. Chạy kiểm thử với coverage: `npm test --coverage` hoặc `pnpm test --coverage`

2. Phân tích báo cáo coverage (`coverage/coverage-summary.json`)

3. Xác định các tệp dưới ngưỡng coverage 80%

4. Đối với mỗi tệp chưa được bao phủ đủ:
   - Phân tích các đường dẫn mã chưa được kiểm thử
   - Tạo unit tests cho các hàm
   - Tạo integration tests cho các API
   - Tạo E2E tests cho các luồng quan trọng

5. Xác minh các kiểm thử mới pass

6. Hiển thị các chỉ số coverage trước/sau

7. Đảm bảo dự án đạt coverage tổng thể 80%+

Tập trung vào:
- Kịch bản happy path
- Xử lý lỗi
- Các trường hợp biên (null, undefined, empty)
- Các điều kiện biên