# Lệnh Eval

Quản lý quy trình phát triển dựa trên đánh giá (eval-driven development).

## Sử Dụng

`/eval [define|check|report|list] [feature-name]`

## Định Nghĩa Evals

`/eval define feature-name`

Tạo một định nghĩa eval mới:

1. Tạo `.claude/evals/feature-name.md` với mẫu:

```markdown
## EVAL: feature-name
Created: $(date)

### Capability Evals
- [ ] [Mô tả khả năng 1]
- [ ] [Mô tả khả năng 2]

### Regression Evals
- [ ] [Hành vi hiện tại 1 vẫn hoạt động]
- [ ] [Hành vi hiện tại 2 vẫn hoạt động]

### Success Criteria
- pass@3 > 90% cho capability evals
- pass^3 = 100% cho regression evals
```

2. Nhắc người dùng điền vào các tiêu chí cụ thể

## Kiểm Tra Evals

`/eval check feature-name`

Chạy evals cho một tính năng:

1. Đọc định nghĩa eval từ `.claude/evals/feature-name.md`
2. Đối với mỗi capability eval:
   - Cố gắng xác minh tiêu chí
   - Ghi lại PASS/FAIL
   - Ghi log nỗ lực vào `.claude/evals/feature-name.log`
3. Đối với mỗi regression eval:
   - Chạy các kiểm thử liên quan
   - So sánh với cơ sở (baseline)
   - Ghi lại PASS/FAIL
4. Báo cáo trạng thái hiện tại:

```
EVAL CHECK: feature-name
========================
Capability: X/Y passing
Regression: X/Y passing
Status: IN PROGRESS / READY
```

## Báo Cáo Evals

`/eval report feature-name`

Tạo báo cáo eval toàn diện:

```
EVAL REPORT: feature-name
=========================
Generated: $(date)

CAPABILITY EVALS
----------------
[eval-1]: PASS (pass@1)
[eval-2]: PASS (pass@2) - required retry
[eval-3]: FAIL - see notes

REGRESSION EVALS
----------------
[test-1]: PASS
[test-2]: PASS
[test-3]: PASS

METRICS
-------
Capability pass@1: 67%
Capability pass@3: 100%
Regression pass^3: 100%

NOTES
-----
[Bất kỳ vấn đề, trường hợp biên hoặc quan sát nào]

RECOMMENDATION
--------------
[SHIP / NEEDS WORK / BLOCKED]
```

## Liệt Kê Evals

`/eval list`

Hiển thị tất cả các định nghĩa eval:

```
EVAL DEFINITIONS
================
feature-auth      [3/5 passing] IN PROGRESS
feature-search    [5/5 passing] READY
feature-export    [0/4 passing] NOT STARTED
```

## Tham Số

$ARGUMENTS:
- `define <name>` - Tạo định nghĩa eval mới
- `check <name>` - Chạy và kiểm tra evals
- `report <name>` - Tạo báo cáo đầy đủ
- `list` - Hiển thị tất cả evals
- `clean` - Xóa các log eval cũ (giữ lại 10 lần chạy gần nhất)