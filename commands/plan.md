---
description: Nêu lại yêu cầu, đánh giá rủi ro và tạo kế hoạch triển khai từng bước. ĐỢI người dùng XÁC NHẬN trước khi chạm vào bất kỳ mã nào.
---

# Lệnh Plan (Lập Kế Hoạch)

Lệnh này gọi agent **planner** để tạo kế hoạch triển khai toàn diện trước khi viết bất kỳ mã nào.

## Lệnh Này Làm Gì

1.  **Nêu Lại Yêu Cầu** - Làm rõ những gì cần xây dựng
2.  **Xác Định Rủi Ro** - Đưa ra các vấn đề tiềm ẩn và các yếu tố chặn
3.  **Tạo Kế Hoạch Các Bước** - Chia nhỏ việc triển khai thành các giai đoạn
4.  **Đợi Xác Nhận** - PHẢI nhận được sự chấp thuận của người dùng trước khi tiếp tục

## Khi Nào Sử Dụng

Sử dụng `/plan` khi:
-   Bắt đầu một tính năng mới
-   Thực hiện các thay đổi kiến trúc quan trọng
-   Làm việc trên tái cấu trúc phức tạp
-   Nhiều tệp/thành phần sẽ bị ảnh hưởng
-   Yêu cầu không rõ ràng hoặc mơ hồ

## Cách Nó Hoạt Động

Agent planner sẽ:

1.  **Phân tích yêu cầu** và nêu lại các yêu cầu bằng các thuật ngữ rõ ràng
2.  **Chia nhỏ thành các giai đoạn** với các bước cụ thể, có thể hành động
3.  **Xác định các sự phụ thuộc** giữa các thành phần
4.  **Đánh giá rủi ro** và các yếu tố chặn tiềm ẩn
5.  **Ước tính độ phức tạp** (Cao/Trung bình/Thấp)
6.  **Trình bày kế hoạch** và ĐỢI sự xác nhận rõ ràng của bạn

## Ví Dụ Sử Dụng

```
User: /plan I need to add real-time notifications when markets resolve

Agent (planner):
# Implementation Plan: Real-Time Market Resolution Notifications

## Requirements Restatement
- Send notifications to users when markets they're watching resolve
- Support multiple notification channels (in-app, email, webhook)
- Ensure notifications are delivered reliably
- Include market outcome and user's position result

## Implementation Phases

### Phase 1: Database Schema
- Add notifications table with columns: id, user_id, market_id, type, status, created_at
- Add user_notification_preferences table for channel preferences
- Create indexes on user_id and market_id for performance

### Phase 2: Notification Service
- Create notification service in lib/notifications.ts
- Implement notification queue using BullMQ/Redis
- Add retry logic for failed deliveries
- Create notification templates

### Phase 3: Integration Points
- Hook into market resolution logic (when status changes to "resolved")
- Query all users with positions in market
- Enqueue notifications for each user

### Phase 4: Frontend Components
- Create NotificationBell component in header
- Add NotificationList modal
- Implement real-time updates via Supabase subscriptions
- Add notification preferences page

## Dependencies
- Redis (for queue)
- Email service (SendGrid/Resend)
- Supabase real-time subscriptions

## Risks
- HIGH: Email deliverability (SPF/DKIM required)
- MEDIUM: Performance with 1000+ users per market
- MEDIUM: Notification spam if markets resolve frequently
- LOW: Real-time subscription overhead

## Estimated Complexity: MEDIUM
- Backend: 4-6 hours
- Frontend: 3-4 hours
- Testing: 2-3 hours
- Total: 9-13 hours

**WAITING FOR CONFIRMATION**: Proceed with this plan? (yes/no/modify)
```

## Lưu Ý Quan Trọng

**NGHIÊM TRỌNG**: Agent planner sẽ **KHÔNG** viết bất kỳ mã nào cho đến khi bạn xác nhận rõ ràng kế hoạch bằng "yes" hoặc "proceed" hoặc phản hồi khẳng định tương tự.

Nếu bạn muốn thay đổi, hãy phản hồi với:
- "modify: [thay đổi của bạn]"
- "different approach: [thay thế]"
- "skip phase 2 and do phase 3 first"

## Tích Hợp Với Các Lệnh Khác

Sau khi lập kế hoạch:
-   Sử dụng `/tdd` để triển khai với phát triển hướng kiểm thử
-   Sử dụng `/build-and-fix` nếu xảy ra lỗi build
-   Sử dụng `/code-review` để đánh giá triển khai đã hoàn thành

## Các Agent Liên Quan

Lệnh này gọi agent `planner` nằm tại:
`~/.claude/agents/planner.md`