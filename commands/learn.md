# /learn - Trích Xuất Các Mẫu Tái Sử Dụng

Phân tích phiên làm việc hiện tại và trích xuất bất kỳ mẫu (pattern) nào đáng lưu lại dưới dạng kỹ năng (skill).

## Kích Hoạt

Chạy `/learn` bất kỳ lúc nào trong phiên làm việc khi bạn đã giải quyết được một vấn đề không tầm thường.

## Những Gì Cần Trích Xuất

Tìm kiếm:

1.  **Các Mẫu Giải Quyết Lỗi**
    -   Lỗi gì đã xảy ra?
    -   Nguyên nhân gốc rễ là gì?
    -   Cái gì đã sửa nó?
    -   Điều này có thể tái sử dụng cho các lỗi tương tự không?

2.  **Kỹ Thuật Gỡ Lỗi**
    -   Các bước gỡ lỗi không rõ ràng
    -   Sự kết hợp công cụ đã hoạt động
    -   Các mẫu chẩn đoán

3.  **Cách Giải Quyết Tạm Thời (Workarounds)**
    -   Các đặc điểm kỳ quặc của thư viện
    -   Hạn chế của API
    -   Các bản sửa lỗi cụ thể cho phiên bản

4.  **Các Mẫu Đặc Thù Dự Án**
    -   Các quy ước codebase đã khám phá
    -   Các quyết định kiến trúc đã thực hiện
    -   Các mẫu tích hợp

## Định Dạng Đầu Ra

Tạo một tệp kỹ năng tại `~/.claude/skills/learned/[pattern-name].md`:

```markdown
# [Tên Mẫu Mô Tả]

**Extracted:** [Date]
**Context:** [Mô tả ngắn gọn khi nào điều này áp dụng]

## Problem
[Vấn đề này giải quyết là gì - hãy cụ thể]

## Solution
[Mẫu/kỹ thuật/giải pháp tạm thời]

## Example
[Ví dụ mã nếu có]

## When to Use
[Điều kiện kích hoạt - khi nào nên kích hoạt kỹ năng này]
```

## Quy Trình

1.  Xem lại phiên làm việc để tìm các mẫu có thể trích xuất
2.  Xác định thông tin chi tiết có giá trị/tái sử dụng nhất
3.  Soạn thảo tệp kỹ năng
4.  Yêu cầu người dùng xác nhận trước khi lưu
5.  Lưu vào `~/.claude/skills/learned/`

## Ghi Chú

-   Đừng trích xuất các sửa lỗi tầm thường (lỗi chính tả, lỗi cú pháp đơn giản)
-   Đừng trích xuất các vấn đề một lần (sự cố API cụ thể, v.v.)
-   Tập trung vào các mẫu sẽ tiết kiệm thời gian trong các phiên tương lai
-   Giữ các kỹ năng tập trung - một mẫu cho mỗi kỹ năng