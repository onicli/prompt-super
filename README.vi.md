[English](README.md) | **Tiếng Việt** | [简体中文](README.zh-CN.md)

# prompt-super

Agent Skill chuyên dùng để viết mới, chỉnh sửa, rút gọn, phản biện, tách bước và chuyển đổi prompt giữa các công cụ và quy trình AI.

`prompt-super` giúp biến yêu cầu thô thành một prompt sạch, sẵn sàng dán vào phiên làm việc mới—giữ nguyên ràng buộc, số liệu, ngoại lệ, thứ tự và ngữ nghĩa của công cụ đích mà không thêm nội dung thừa hay tự bịa hạ tầng không được yêu cầu.

> Nguồn gốc: Kế thừa từ [`nidhinjs/prompt-master`](https://github.com/nidhinjs/prompt-master) (`49b3a72469b1e7287d66387004ccfcca90e5968a`).

## Tính năng chính

- **Phân biệt đúng đầu ra (Deliverable)**: Tách bạch giữa yêu cầu *thực thi công việc* và yêu cầu *viết prompt* cho công cụ khác; không đánh tráo việc làm thật bằng một prompt.
- **Chỉnh sửa & rút gọn trung thực**: Giữ nguyên tên riêng, con số, ngoại lệ, thứ tự bắt buộc, định dạng đầu ra và giới hạn phạm vi sửa đổi; ưu tiên loại bỏ phần lặp trước khi cắt chi tiết.
- **Phản biện chính xác**: Trích dẫn nguyên văn đoạn dễ gây hiểu nhầm và chỉ ra các cách hiểu khác nhau, không tự ý viết lại nếu không được yêu cầu.
- **Hỏi đúng trọng tâm**: Tận dụng tối đa ngữ cảnh đã có; chỉ đặt câu hỏi (gom theo nhóm) khi câu trả lời làm thay đổi đáng kể kết quả.
- **Chuyển đổi đa công cụ**: Chuyển prompt mượt mà giữa **Claude Code**, **Codex CLI**, **Antigravity CLI**, các coding agent, công cụ tự động hóa, nghiên cứu/viết lách và tạo ảnh/âm thanh/video/3D—tách riêng thiết lập CLI/sandbox khỏi nội dung prompt.
- **Hỗ trợ đa ngôn ngữ**: Tự động viết prompt theo ngôn ngữ được yêu cầu (tiếng Anh, tiếng Việt, tiếng Trung, v.v.), mặc định theo ngôn ngữ của người dùng nếu không chỉ định.

## Hướng dẫn cài đặt

### Cách 1: Cài qua `npx skills` (Khuyên dùng)

Yêu cầu **Node.js 22.20+**; hỗ trợ cài đặt cho Antigravity, Claude Code, Codex, Cursor, OpenCode, Gemini CLI và nhiều agent khác.

```bash
# Xem danh sách skill trong repo trước khi cài
npx skills add onicli/prompt-super --list

# Cài cho project hiện tại (CLI sẽ hỏi chọn agent)
npx skills add onicli/prompt-super

# Cài dùng chung (global) cho mọi project
npx skills add onicli/prompt-super -g
```

Cài đặt nhanh không cần xác nhận theo từng agent:

```bash
# Antigravity / Antigravity CLI
npx skills add onicli/prompt-super -g -a antigravity -y
npx skills add onicli/prompt-super -g -a antigravity-cli -y

# Claude Code
npx skills add onicli/prompt-super -g -a claude-code -y

# Codex CLI & Cursor
npx skills add onicli/prompt-super -g -a codex -a cursor -y
```

Dùng thử một lần mà không cần cài vào máy:

```bash
npx skills use onicli/prompt-super@prompt-super
```

### Cách 2: Cài đặt thủ công (Git Clone)

Clone trực tiếp repository này vào thư mục skill của agent bạn đang dùng:

| Agent | Đường dẫn theo Project | Đường dẫn Global |
| --- | --- | --- |
| **Antigravity / Antigravity CLI** | `.agents/skills/prompt-super/` | `~/.gemini/config/skills/prompt-super/` |
| **Claude Code** | `.claude/skills/prompt-super/` | `~/.claude/skills/prompt-super/` |
| **Codex CLI / Universal** | `.agents/skills/prompt-super/` | `~/.agents/skills/prompt-super/` |

Ví dụ (cài global cho Antigravity):

```bash
git clone https://github.com/onicli/prompt-super.git ~/.gemini/config/skills/prompt-super
```

Ví dụ (cài global cho Claude Code):

```bash
git clone https://github.com/onicli/prompt-super.git ~/.claude/skills/prompt-super
```

> **Lưu ý cho Windows PowerShell 5.1**: Nếu chạy nhiều lệnh nối tiếp, hãy dùng dấu `;` thay cho `&&` hoặc nâng cấp lên PowerShell 7.

### Quản lý & Cập nhật Skill

```bash
# Xem các skill đã cài
npx skills list

# Kiểm tra bản cập nhật mới
npx skills check

# Cập nhật prompt-super
npx skills update prompt-super

# Gỡ bỏ prompt-super
npx skills remove prompt-super
```

## Cách sử dụng

Gọi trực tiếp skill trong các công cụ hỗ trợ hoặc yêu cầu bằng ngôn ngữ tự nhiên:

- **Antigravity / Claude Code**: `/prompt-super`
- **Codex CLI**: `$prompt-super`

### Ví dụ sử dụng

```text
/prompt-super Viết prompt cho Claude Code để rà soát các thay đổi tài liệu đang staged, chỉ báo liên kết tương đối bị hỏng. Không được sửa file nào.
```

```text
/prompt-super Rút gọn prompt này nhưng giữ nguyên toàn bộ ngoại lệ và định dạng JSON đầu ra: [dán prompt]
```

```text
/prompt-super Chuyển prompt review chế độ read-only từ Codex CLI sang Antigravity CLI và tách riêng lưu ý về sandbox.
```

```text
/prompt-super Phản biện prompt này và chỉ ra những chỗ hai người đọc có thể hiểu khác nhau: [dán prompt]
```

## Cấu trúc Repository

```text
prompt-super/
├── SKILL.md                             # Hướng dẫn lõi và quy trình xử lý của skill
├── LICENSE                              # Giấy phép MIT
├── README.md                            # Tài liệu tiếng Anh
├── README.vi.md                         # Tài liệu tiếng Việt
├── README.zh-CN.md                      # Tài liệu tiếng Trung giản thể (简体中文)
└── references/
    ├── antigravity-cli.md               # Hướng dẫn cài đặt & cờ lệnh Antigravity CLI
    ├── claude-code.md                   # Hướng dẫn cài đặt & chuyển đổi Claude Code
    ├── codex-cli.md                     # Hướng dẫn cài đặt & cờ lệnh Codex CLI
    ├── coding-and-workflows.md          # Quy tắc cho coding agent, UI & tự động hóa
    ├── media.md                         # Quy tắc prompt hình ảnh, video, âm thanh & 3D
    └── text-and-research.md             # Quy tắc viết nội dung, nghiên cứu & đầu ra có cấu trúc
```

## Giấy phép

[MIT](LICENSE)
