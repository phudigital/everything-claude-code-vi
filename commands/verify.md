# Lệnh Verification (Xác Minh)

Chạy xác minh toàn diện trên trạng thái codebase hiện tại.

## Hướng Dẫn

Thực thi xác minh theo đúng thứ tự sau:

1.  **Kiểm Tra Build**
    -   Chạy lệnh build cho dự án này
    -   Nếu thất bại, báo cáo lỗi và DỪNG LẠI

2.  **Kiểm Tra Kiểu (Type Check)**
    -   Chạy TypeScript/type checker
    -   Báo cáo tất cả các lỗi với file:line

3.  **Kiểm Tra Lint**
    -   Chạy linter
    -   Báo cáo cảnh báo và lỗi

4.  **Bộ Kiểm Thử**
    -   Chạy tất cả các kiểm thử
    -   Báo cáo số lượng pass/fail
    -   Báo cáo tỷ lệ bao phủ

5.  **Kiểm Toán Console.log**
    -   Tìm kiếm console.log trong các tệp nguồn
    -   Báo cáo vị trí

6.  **Trạng Thái Git**
    -   Hiển thị các thay đổi chưa commit
    -   Hiển thị các tệp đã sửa đổi kể từ commit cuối cùng

## Đầu Ra

Tạo một báo cáo xác minh ngắn gọn:

```
VERIFICATION: [PASS/FAIL]

Build:    [OK/FAIL]
Types:    [OK/X errors]
Lint:     [OK/X issues]
Tests:    [X/Y passed, Z% coverage]
Secrets:  [OK/X found]
Logs:     [OK/X console.logs]

Ready for PR: [YES/NO]
```

Nếu có bất kỳ vấn đề nghiêm trọng nào, hãy liệt kê chúng với các đề xuất sửa lỗi.

## Tham Số

$ARGUMENTS có thể là:
- `quick` - Chỉ build + types
- `full` - Tất cả các kiểm tra (mặc định)
- `pre-commit` - Các kiểm tra liên quan đến commit
- `pre-pr` - Kiểm tra đầy đủ cộng với quét bảo mật