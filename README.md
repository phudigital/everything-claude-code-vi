# Everything Claude Code

**Bộ sưu tập đầy đủ các cấu hình Claude Code từ người chiến thắng cuộc thi hackathon của Anthropic.**

Các agent, kỹ năng (skills), hooks, lệnh (commands), quy tắc (rules) và cấu hình MCP sẵn sàng cho sản xuất được phát triển qua hơn 10 tháng sử dụng hàng ngày để xây dựng các sản phẩm thực tế.

---

## Các Hướng Dẫn

Kho lưu trữ này chỉ chứa mã nguồn thô. Các hướng dẫn sẽ giải thích mọi thứ.

### Bắt đầu từ đây: Hướng Dẫn Nhanh

<img width="592" height="445" alt="image" src="https://github.com/user-attachments/assets/1a471488-59cc-425b-8345-5245c7efbcef" />

**[Hướng Dẫn Nhanh về Everything Claude Code](https://x.com/affaanmustafa/status/2012378465664745795)**

Nền tảng - chức năng của từng loại cấu hình, cách cấu trúc thiết lập của bạn, quản lý cửa sổ ngữ cảnh (context window), và triết lý đằng sau những cấu hình này. **Hãy đọc cái này trước.**

---

### Sau đó: Hướng Dẫn Chi Tiết

<img width="609" height="428" alt="image" src="https://github.com/user-attachments/assets/c9ca43bc-b149-427f-b551-af6840c368f0" />

**[Hướng Dẫn Chi Tiết về Everything Claude Code](https://x.com/affaanmustafa/status/2014040193557471352)**

Các kỹ thuật nâng cao - tối ưu hóa token, duy trì bộ nhớ qua các phiên làm việc, vòng lặp xác minh & đánh giá (evals), chiến lược song song hóa, điều phối subagent, và học tập liên tục. Mọi thứ trong hướng dẫn này đều có mã hoạt động trong kho lưu trữ này.

| Chủ đề | Bạn Sẽ Học Được Gì |
|-------|-------------------|
| Tối ưu hóa Token | Lựa chọn mô hình, tinh gọn system prompt, các quy trình nền |
| Duy trì Bộ nhớ | Hooks tự động lưu/tải ngữ cảnh qua các phiên |
| Học tập Liên tục | Tự động trích xuất các mẫu (pattern) từ phiên làm việc thành các kỹ năng tái sử dụng |
| Vòng lặp Xác minh | Checkpoint vs đánh giá liên tục, các loại chấm điểm, chỉ số pass@k |
| Song song hóa | Git worktrees, phương pháp cascade, khi nào cần mở rộng instance |
| Điều phối Subagent | Vấn đề ngữ cảnh, mô hình truy xuất lặp lại |


---

## Bên Trong Có Gì

Kho lưu trữ này là một **plugin Claude Code** - cài đặt trực tiếp hoặc sao chép các thành phần thủ công.

```
everything-claude-code/
|-- .claude-plugin/   # Plugin và manifest marketplace
|   |-- plugin.json         # Metadata của plugin và đường dẫn thành phần
|   |-- marketplace.json    # Danh mục Marketplace cho /plugin marketplace add
|
|-- agents/           # Các subagent chuyên biệt để ủy quyền
|   |-- planner.md           # Lập kế hoạch triển khai tính năng
|   |-- architect.md         # Các quyết định thiết kế hệ thống
|   |-- tdd-guide.md         # Phát triển hướng kiểm thử (TDD)
|   |-- code-reviewer.md     # Đánh giá chất lượng và bảo mật
|   |-- security-reviewer.md # Phân tích lỗ hổng bảo mật
|   |-- build-error-resolver.md
|   |-- e2e-runner.md        # Kiểm thử E2E với Playwright
|   |-- refactor-cleaner.md  # Dọn dẹp mã chết
|   |-- doc-updater.md       # Đồng bộ tài liệu
|
|-- skills/           # Định nghĩa quy trình làm việc và kiến thức miền
|   |-- coding-standards/           # Các phương pháp hay nhất về ngôn ngữ
|   |-- backend-patterns/           # Các mẫu API, cơ sở dữ liệu, caching
|   |-- frontend-patterns/          # Các mẫu React, Next.js
|   |-- continuous-learning/        # Tự động trích xuất mẫu từ phiên làm việc (Hướng Dẫn Chi Tiết)
|   |-- strategic-compact/          # Gợi ý nén thủ công (Hướng Dẫn Chi Tiết)
|   |-- tdd-workflow/               # Phương pháp luận TDD
|   |-- security-review/            # Danh sách kiểm tra bảo mật
|   |-- eval-harness/               # Đánh giá vòng lặp xác minh (Hướng Dẫn Chi Tiết)
|   |-- verification-loop/          # Xác minh liên tục (Hướng Dẫn Chi Tiết)
|
|-- commands/         # Các lệnh slash để thực thi nhanh
|   |-- tdd.md              # /tdd - Phát triển hướng kiểm thử
|   |-- plan.md             # /plan - Lập kế hoạch triển khai
|   |-- e2e.md              # /e2e - Tạo kiểm thử E2E
|   |-- code-review.md      # /code-review - Đánh giá chất lượng
|   |-- build-fix.md        # /build-fix - Sửa lỗi build
|   |-- refactor-clean.md   # /refactor-clean - Xóa mã chết
|   |-- learn.md            # /learn - Trích xuất mẫu giữa phiên (Hướng Dẫn Chi Tiết)
|   |-- checkpoint.md       # /checkpoint - Lưu trạng thái xác minh (Hướng Dẫn Chi Tiết)
|   |-- verify.md           # /verify - Chạy vòng lặp xác minh (Hướng Dẫn Chi Tiết)
|
|-- rules/            # Các hướng dẫn luôn phải tuân theo (sao chép vào ~/.claude/rules/)
|   |-- security.md         # Kiểm tra bảo mật bắt buộc
|   |-- coding-style.md     # Tính bất biến, tổ chức tệp
|   |-- testing.md          # TDD, yêu cầu 80% coverage
|   |-- git-workflow.md     # Định dạng commit, quy trình PR
|   |-- agents.md           # Khi nào nên ủy quyền cho subagent
|   |-- performance.md      # Lựa chọn mô hình, quản lý ngữ cảnh
|
|-- hooks/            # Tự động hóa dựa trên trình kích hoạt (trigger)
|   |-- hooks.json                # Tất cả cấu hình hooks (PreToolUse, PostToolUse, Stop, v.v.)
|   |-- memory-persistence/       # Hooks vòng đời phiên làm việc (Hướng Dẫn Chi Tiết)
|   |-- strategic-compact/        # Gợi ý nén (Hướng Dẫn Chi Tiết)
|
|-- contexts/         # Ngữ cảnh tiêm system prompt động (Hướng Dẫn Chi Tiết)
|   |-- dev.md              # Ngữ cảnh chế độ phát triển
|   |-- review.md           # Ngữ cảnh chế độ đánh giá mã
|   |-- research.md         # Ngữ cảnh chế độ nghiên cứu/khám phá
|
|-- examples/         # Cấu hình ví dụ và các phiên làm việc
|   |-- CLAUDE.md           # Cấu hình cấp dự án ví dụ
|   |-- user-CLAUDE.md      # Cấu hình cấp người dùng ví dụ
|
|-- mcp-configs/      # Cấu hình máy chủ MCP
|   |-- mcp-servers.json    # GitHub, Supabase, Vercel, Railway, v.v.
|
|-- marketplace.json  # Cấu hình marketplace tự host (cho /plugin marketplace add)
```

---

## Cài đặt

### Tùy chọn 1: Cài đặt dưới dạng Plugin (Khuyên dùng)

Cách dễ nhất để sử dụng kho lưu trữ này - cài đặt như một plugin Claude Code:

```bash
# Thêm repo này làm marketplace
/plugin marketplace add affaan-m/everything-claude-code

# Cài đặt plugin
/plugin install everything-claude-code@everything-claude-code
```

Hoặc thêm trực tiếp vào `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "everything-claude-code": {
      "source": {
        "source": "github",
        "repo": "affaan-m/everything-claude-code"
      }
    }
  },
  "enabledPlugins": {
    "everything-claude-code@everything-claude-code": true
  }
}
```

Điều này cho phép bạn truy cập tức thì vào tất cả các lệnh, agent, kỹ năng và hooks.

---

### Tùy chọn 2: Cài đặt Thủ công

Nếu bạn thích kiểm soát thủ công những gì được cài đặt:

```bash
# Clone repo
git clone https://github.com/affaan-m/everything-claude-code.git

# Sao chép agents vào cấu hình Claude của bạn
cp everything-claude-code/agents/*.md ~/.claude/agents/

# Sao chép rules
cp everything-claude-code/rules/*.md ~/.claude/rules/

# Sao chép commands
cp everything-claude-code/commands/*.md ~/.claude/commands/

# Sao chép skills
cp -r everything-claude-code/skills/* ~/.claude/skills/
```

#### Thêm hooks vào settings.json

Sao chép các hooks từ `hooks/hooks.json` vào `~/.claude/settings.json` của bạn.

#### Cấu hình MCP

Sao chép các máy chủ MCP mong muốn từ `mcp-configs/mcp-servers.json` vào `~/.claude.json` của bạn.

**Quan trọng:** Thay thế các placeholder `YOUR_*_HERE` bằng các khóa API thực tế của bạn.

---

### Đọc Hướng Dẫn

Thực sự, hãy đọc các hướng dẫn. Những cấu hình này sẽ dễ hiểu hơn gấp 10 lần khi có ngữ cảnh.

1. **[Hướng Dẫn Nhanh](https://x.com/affaanmustafa/status/2012378465664745795)** - Thiết lập và nền tảng
2. **[Hướng Dẫn Chi Tiết](https://x.com/affaanmustafa/status/2014040193557471352)** - Các kỹ thuật nâng cao (tối ưu hóa token, duy trì bộ nhớ, evals, song song hóa)

---

## Các Khái Niệm Chính

### Agents

Các subagent xử lý các nhiệm vụ được ủy quyền với phạm vi giới hạn. Ví dụ:

```markdown
---
name: code-reviewer
description: Đánh giá mã về chất lượng, bảo mật và khả năng bảo trì
tools: Read, Grep, Glob, Bash
model: opus
---

Bạn là một người đánh giá mã cấp cao...
```

### Skills

Kỹ năng là các định nghĩa quy trình làm việc được gọi bởi các lệnh hoặc agent:

```markdown
# Quy trình TDD

1. Định nghĩa giao diện trước
2. Viết các bài kiểm thử thất bại (RED)
3. Triển khai mã tối thiểu (GREEN)
4. Tái cấu trúc (IMPROVE)
5. Xác minh độ bao phủ 80%+
```

### Hooks

Hooks kích hoạt dựa trên các sự kiện công cụ. Ví dụ - cảnh báo về console.log:

```json
{
  "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\\\.(ts|tsx|js|jsx)$\"",
  "hooks": [{
    "type": "command",
    "command": "#!/bin/bash\ngrep -n 'console\\.log' \"$file_path\" && echo \'[Hook] Remove console.log\' >&2"
  }]
}
```

### Rules

Các quy tắc là những hướng dẫn luôn phải tuân theo. Hãy giữ chúng theo mô-đun:

```
~/.claude/rules/
  security.md      # Không có bí mật (secrets) được hardcode
  coding-style.md  # Tính bất biến, giới hạn tệp
  testing.md       # TDD, yêu cầu độ bao phủ
```

---

## Đóng góp

**Các đóng góp đều được hoan nghênh và khuyến khích.**

Kho lưu trữ này nhằm mục đích là một tài nguyên cộng đồng. Nếu bạn có:
- Các agent hoặc skill hữu ích
- Các hook thông minh
- Cấu hình MCP tốt hơn
- Các quy tắc được cải thiện

Hãy đóng góp! Xem [CONTRIBUTING.md](CONTRIBUTING.md) để biết hướng dẫn.

### Ý tưởng cho Đóng góp

- Kỹ năng đặc thù ngôn ngữ (Python, Go, Rust patterns)
- Cấu hình đặc thù Framework (Django, Rails, Laravel)
- Agent DevOps (Kubernetes, Terraform, AWS)
- Chiến lược kiểm thử (các framework khác nhau)
- Kiến thức miền cụ thể (ML, kỹ thuật dữ liệu, mobile)

---

## Bối cảnh

Tôi đã sử dụng Claude Code từ khi triển khai thử nghiệm. Đã chiến thắng hackathon Anthropic x Forum Ventures vào tháng 9 năm 2025 khi xây dựng [zenith.chat](https://zenith.chat) cùng với [@DRodriguezFX](https://x.com/DRodriguezFX) - hoàn toàn sử dụng Claude Code.

Các cấu hình này đã được kiểm chứng qua nhiều ứng dụng sản xuất.

---

## Lưu ý Quan trọng

### Quản lý Cửa sổ Ngữ cảnh (Context Window)

**Quan trọng:** Đừng kích hoạt tất cả các MCP cùng một lúc. Cửa sổ ngữ cảnh 200k của bạn có thể giảm xuống còn 70k với quá nhiều công cụ được kích hoạt.

Quy tắc ngón tay cái:
- Có 20-30 MCP được cấu hình
- Giữ dưới 10 MCP được kích hoạt cho mỗi dự án
- Dưới 80 công cụ hoạt động

Sử dụng `disabledMcpServers` trong cấu hình dự án để vô hiệu hóa những cái không sử dụng.

### Tùy chỉnh

Các cấu hình này hoạt động cho quy trình làm việc của tôi. Bạn nên:
1. Bắt đầu với những gì phù hợp
2. Sửa đổi cho stack của bạn
3. Loại bỏ những gì bạn không sử dụng
4. Thêm các mẫu (pattern) của riêng bạn

---

## Liên kết

- **Hướng Dẫn Nhanh (Bắt đầu từ đây):** [Hướng Dẫn Nhanh về Everything Claude Code](https://x.com/affaanmustafa/status/2012378465664745795)
- **Hướng Dẫn Chi Tiết (Nâng cao):** [Hướng Dẫn Chi Tiết về Everything Claude Code](https://x.com/affaanmustafa/status/2014040193557471352)
- **Theo dõi:** [@affaanmustafa](https://x.com/affaanmustafa)
- **zenith.chat:** [zenith.chat](https://zenith.chat)

---

## Giấy phép

MIT - Sử dụng tự do, sửa đổi khi cần thiết, đóng góp lại nếu bạn có thể.

---

**Gắn sao (Star) cho repo này nếu nó giúp ích. Đọc cả hai hướng dẫn. Xây dựng một cái gì đó tuyệt vời.**