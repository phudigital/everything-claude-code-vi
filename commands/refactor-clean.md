# Refactor Clean (Tái Cấu Trúc & Dọn Dẹp)

Xác định và loại bỏ mã chết một cách an toàn với xác minh kiểm thử:

1. Chạy các công cụ phân tích mã chết:
   - `knip`: Tìm các export và tệp không sử dụng
   - `depcheck`: Tìm các dependency không sử dụng
   - `ts-prune`: Tìm các TypeScript export không sử dụng

2. Tạo báo cáo toàn diện trong `.reports/dead-code-analysis.md`

3. Phân loại các phát hiện theo mức độ nghiêm trọng:
   - AN TOÀN (SAFE): Các tệp kiểm thử, tiện ích không sử dụng
   - THẬN TRỌNG (CAUTION): Các API route, component
   - NGUY HIỂM (DANGER): Các tệp cấu hình, điểm vào chính (main entry points)

4. Chỉ đề xuất các lần xóa an toàn

5. Trước mỗi lần xóa:
   - Chạy bộ kiểm thử đầy đủ
   - Xác minh các kiểm thử pass
   - Áp dụng thay đổi
   - Chạy lại các kiểm thử
   - Rollback nếu kiểm thử thất bại

6. Hiển thị tóm tắt các mục đã dọn dẹp

Không bao giờ xóa mã mà không chạy kiểm thử trước!