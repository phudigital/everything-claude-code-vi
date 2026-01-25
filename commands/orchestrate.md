# Lệnh Orchestrate (Điều Phối)

Quy trình làm việc agent tuần tự cho các nhiệm vụ phức tạp.

## Sử Dụng

`/orchestrate [workflow-type] [task-description]`

## Các Loại Quy Trình Làm Việc

### feature
Quy trình triển khai tính năng đầy đủ:
```
planner -> tdd-guide -> code-reviewer -> security-reviewer
```

### bugfix
Quy trình điều tra và sửa lỗi:
```
explorer -> tdd-guide -> code-reviewer
```

### refactor
Quy trình tái cấu trúc an toàn:
```
architect -> code-reviewer -> tdd-guide
```

### security
Đánh giá tập trung vào bảo mật:
```
security-reviewer -> code-reviewer -> architect
```

## Mẫu Thực Thi

Đối với mỗi agent trong quy trình làm việc:

1.  **Gọi agent** với ngữ cảnh từ agent trước đó
2.  **Thu thập đầu ra** dưới dạng tài liệu bàn giao (handoff document) có cấu trúc
3.  **Chuyển sang agent tiếp theo** trong chuỗi
4.  **Tổng hợp kết quả** vào báo cáo cuối cùng

## Định Dạng Tài Liệu Bàn Giao

Giữa các agent, tạo tài liệu bàn giao:

```markdown
## HANDOFF: [previous-agent] -> [next-agent]

### Context
[Tóm tắt những gì đã làm]

### Findings
[Những phát hiện hoặc quyết định chính]

### Files Modified
[Danh sách các tệp đã chạm vào]

### Open Questions
[Các mục chưa được giải quyết cho agent tiếp theo]

### Recommendations
[Các bước tiếp theo được đề xuất]
```

## Ví Dụ: Quy Trình Tính Năng

```
/orchestrate feature "Add user authentication"
```

Thực thi:

1.  **Planner Agent**
    -   Phân tích yêu cầu
    -   Tạo kế hoạch triển khai
    -   Xác định các sự phụ thuộc
    -   Đầu ra: `HANDOFF: planner -> tdd-guide`

2.  **TDD Guide Agent**
    -   Đọc bàn giao của planner
    -   Viết kiểm thử trước
    -   Triển khai để vượt qua kiểm thử
    -   Đầu ra: `HANDOFF: tdd-guide -> code-reviewer`

3.  **Code Reviewer Agent**
    -   Đánh giá triển khai
    -   Kiểm tra các vấn đề
    -   Đề xuất cải tiến
    -   Đầu ra: `HANDOFF: code-reviewer -> security-reviewer`

4.  **Security Reviewer Agent**
    -   Kiểm toán bảo mật
    -   Kiểm tra lỗ hổng
    -   Phê duyệt cuối cùng
    -   Đầu ra: Báo cáo cuối cùng

## Định Dạng Báo Cáo Cuối Cùng

```
ORCHESTRATION REPORT
====================
Workflow: feature
Task: Add user authentication
Agents: planner -> tdd-guide -> code-reviewer -> security-reviewer

SUMMARY
-------
[Tóm tắt một đoạn văn]

AGENT OUTPUTS
-------------
Planner: [tóm tắt]
TDD Guide: [tóm tắt]
Code Reviewer: [tóm tắt]
Security Reviewer: [tóm tắt]

FILES CHANGED
-------------
[Danh sách tất cả các tệp đã sửa đổi]

TEST RESULTS
------------
[Tóm tắt pass/fail kiểm thử]

SECURITY STATUS
---------------
[Các phát hiện bảo mật]

RECOMMENDATION
--------------
[SHIP / NEEDS WORK / BLOCKED]
```

## Thực Thi Song Song

Đối với các kiểm tra độc lập, chạy các agent song song:

```markdown
### Parallel Phase
Run simultaneously:
- code-reviewer (quality)
- security-reviewer (security)
- architect (design)

### Merge Results
Combine outputs into single report
```

## Tham Số

$ARGUMENTS:
- `feature <description>` - Quy trình tính năng đầy đủ
- `bugfix <description>` - Quy trình sửa lỗi
- `refactor <description>` - Quy trình tái cấu trúc
- `security <description>` - Quy trình đánh giá bảo mật
- `custom <agents> <description>` - Chuỗi agent tùy chỉnh

## Ví Dụ Quy Trình Tùy Chỉnh

```
/orchestrate custom "architect,tdd-guide,code-reviewer" "Redesign caching layer"
```

## Mẹo

1.  **Bắt đầu với planner** cho các tính năng phức tạp
2.  **Luôn bao gồm code-reviewer** trước khi merge
3.  **Sử dụng security-reviewer** cho auth/payment/PII
4.  **Giữ bàn giao ngắn gọn** - tập trung vào những gì agent tiếp theo cần
5.  **Chạy xác minh** giữa các agent nếu cần