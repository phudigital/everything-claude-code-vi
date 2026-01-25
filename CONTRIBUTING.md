# Đóng góp cho Everything Claude Code

Cảm ơn bạn đã muốn đóng góp. Repo này nhằm mục đích trở thành một nguồn tài nguyên cộng đồng cho người dùng Claude Code.

## Những Gì Chúng Tôi Đang Tìm Kiếm

### Agents

Các agent mới xử lý tốt các nhiệm vụ cụ thể:
- Người đánh giá cụ thể theo ngôn ngữ (Python, Go, Rust)
- Chuyên gia Framework (Django, Rails, Laravel, Spring)
- Chuyên gia DevOps (Kubernetes, Terraform, CI/CD)
- Chuyên gia miền (ML pipelines, kỹ thuật dữ liệu, mobile)

### Skills

Định nghĩa quy trình làm việc và kiến thức miền:
- Các phương pháp hay nhất về ngôn ngữ
- Các mẫu Framework
- Chiến lược kiểm thử
- Hướng dẫn kiến trúc
- Kiến thức miền cụ thể

### Commands

Các lệnh Slash kích hoạt các quy trình làm việc hữu ích:
- Các lệnh triển khai
- Các lệnh kiểm thử
- Các lệnh tài liệu
- Các lệnh tạo mã

### Hooks

Các tự động hóa hữu ích:
- Hooks linting/formatting
- Kiểm tra bảo mật
- Hooks xác thực
- Hooks thông báo

### Rules

Các hướng dẫn luôn phải tuân theo:
- Quy tắc bảo mật
- Quy tắc kiểu mã
- Yêu cầu kiểm thử
- Quy ước đặt tên

### Cấu hình MCP

Cấu hình máy chủ MCP mới hoặc được cải thiện:
- Tích hợp cơ sở dữ liệu
- MCP nhà cung cấp đám mây
- Công cụ giám sát
- Công cụ giao tiếp

---

## Cách Đóng Góp

### 1. Fork repo

```bash
git clone https://github.com/YOUR_USERNAME/everything-claude-code.git
cd everything-claude-code
```

### 2. Tạo một nhánh (branch)

```bash
git checkout -b add-python-reviewer
```

### 3. Thêm đóng góp của bạn

Đặt các tệp vào thư mục thích hợp:
- `agents/` cho các agent mới
- `skills/` cho các kỹ năng (có thể là một tệp .md hoặc thư mục)
- `commands/` cho các lệnh slash
- `rules/` cho các tệp quy tắc
- `hooks/` cho các cấu hình hook
- `mcp-configs/` cho các cấu hình máy chủ MCP

### 4. Tuân theo định dạng

**Agents** nên có frontmatter:

```markdown
---
name: agent-name
description: Những gì nó làm
tools: Read, Grep, Glob, Bash
model: sonnet
---

Hướng dẫn ở đây...
```

**Skills** nên rõ ràng và có thể thực hiện được:

```markdown
# Tên Kỹ Năng

## Khi Nào Sử Dụng

...

## Cách Hoạt Động

...

## Ví Dụ

...
```

**Commands** nên giải thích những gì chúng làm:

```markdown
---
description: Mô tả ngắn gọn về lệnh
---

# Tên Lệnh

Hướng dẫn chi tiết...
```

**Hooks** nên bao gồm các mô tả:

```json
{
  "matcher": "...",
  "hooks": [...],
  "description": "Hook này làm gì"
}
```

### 5. Kiểm tra đóng góp của bạn

Đảm bảo cấu hình của bạn hoạt động với Claude Code trước khi gửi.

### 6. Gửi PR

```bash
git add .
git commit -m "Add Python code reviewer agent"
git push origin add-python-reviewer
```

Sau đó mở một PR với:
- Những gì bạn đã thêm
- Tại sao nó hữu ích
- Cách bạn đã kiểm tra nó

---

## Hướng Dẫn

### Nên

- Giữ các cấu hình tập trung và theo mô-đun
- Bao gồm các mô tả rõ ràng
- Kiểm tra trước khi gửi
- Tuân theo các mẫu hiện có
- Tài liệu hóa bất kỳ sự phụ thuộc nào

### Không Nên

- Bao gồm dữ liệu nhạy cảm (API keys, token, đường dẫn)
- Thêm các cấu hình quá phức tạp hoặc quá hẹp
- Gửi các cấu hình chưa được kiểm tra
- Tạo chức năng trùng lặp
- Thêm các cấu hình yêu cầu các dịch vụ trả phí cụ thể mà không có lựa chọn thay thế

---

## Đặt Tên Tệp

- Sử dụng chữ thường với dấu gạch ngang: `python-reviewer.md`
- Phải mô tả được nội dung: `tdd-workflow.md` không phải `workflow.md`
- Khớp tên agent/skill với tên tệp

---

## Câu hỏi?

Mở một vấn đề (issue) hoặc liên hệ trên X: [@affaanmustafa](https://x.com/affaanmustafa)

---

Cảm ơn bạn đã đóng góp. Hãy cùng nhau xây dựng một nguồn tài nguyên tuyệt vời.