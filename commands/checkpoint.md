# Lệnh Checkpoint

Tạo hoặc xác minh một checkpoint trong quy trình làm việc của bạn.

## Sử Dụng

`/checkpoint [create|verify|list] [name]`

## Tạo Checkpoint

Khi tạo một checkpoint:

1. Chạy `/verify quick` để đảm bảo trạng thái hiện tại sạch sẽ
2. Tạo một git stash hoặc commit với tên checkpoint
3. Ghi log checkpoint vào `.claude/checkpoints.log`:

```bash
echo "$(date +%Y-%m-%d-%H:%M) | $CHECKPOINT_NAME | $(git rev-parse --short HEAD)" >> .claude/checkpoints.log
```

4. Báo cáo checkpoint đã được tạo

## Xác Minh Checkpoint

Khi xác minh so với một checkpoint:

1. Đọc checkpoint từ log
2. So sánh trạng thái hiện tại với checkpoint:
   - Các tệp được thêm kể từ checkpoint
   - Các tệp được sửa đổi kể từ checkpoint
   - Tỷ lệ pass kiểm thử bây giờ so với lúc đó
   - Độ bao phủ bây giờ so với lúc đó

3. Báo cáo:
```
CHECKPOINT COMPARISON: $NAME
============================
Files changed: X
Tests: +Y passed / -Z failed
Coverage: +X% / -Y%
Build: [PASS/FAIL]
```

## Liệt Kê Checkpoints

Hiển thị tất cả checkpoints với:
- Tên
- Dấu thời gian
- Git SHA
- Trạng thái (hiện tại, phía sau, phía trước)

## Quy Trình Làm Việc

Luồng checkpoint điển hình:

```
[Start] --> /checkpoint create "feature-start"
   |
[Implement] --> /checkpoint create "core-done"
   |
[Test] --> /checkpoint verify "core-done"
   |
[Refactor] --> /checkpoint create "refactor-done"
   |
[PR] --> /checkpoint verify "feature-start"
```

## Tham Số

$ARGUMENTS:
- `create <name>` - Tạo checkpoint có tên
- `verify <name>` - Xác minh so với checkpoint có tên
- `list` - Hiển thị tất cả checkpoints
- `clear` - Xóa các checkpoint cũ (giữ lại 5 cái gần nhất)