[English](./README.md) | Tiếng Việt | [简体中文](./README.zh-CN.md)

# prompt-super

Skill cho agent (`SKILL.md`) chuyên dùng để viết mới, biên tập bảo toàn, rà soát độ mơ hồ và chuyển đổi prompt giữa các runtime—từ coding agent, pipeline tự động hóa đến tác vụ nghiên cứu và tạo media.

Phần lớn lỗi prompt trong hệ thống agent là lỗi giao diện (contract failure): trả về prompt mẫu thay vì thực hiện công việc đã được cấp quyền, làm rơi ràng buộc phủ định khi rút gọn, tự bịa cờ CLI hoặc MCP server không tồn tại, hoặc nhét cơ chế bảo vệ cấp runtime (sandbox, schema đầu ra) vào văn bản tự nhiên. `prompt-super` xử lý prompt như một đặc tả kỹ thuật chặt chẽ.

## Cài đặt

Cài trực tiếp vào project hiện tại hoặc cài global cho các agent trên máy:

```bash
# Cài theo project
npx skills add onicli/prompt-super

# Cài global
npx skills add onicli/prompt-super -g
```

Hoặc clone thủ công vào thư mục skill của agent đang dùng:

| Runtime | Đường dẫn project | Đường dẫn global | Lệnh gọi |
| --- | --- | --- | --- |
| Antigravity / Antigravity CLI | `.agents/skills/prompt-super/` | `~/.gemini/config/skills/prompt-super/` | `/prompt-super` |
| Claude Code | `.claude/skills/prompt-super/` | `~/.claude/skills/prompt-super/` | `/prompt-super` |
| Codex CLI | `.agents/skills/prompt-super/` | `~/.agents/skills/prompt-super/` | `$prompt-super` |

## Nguyên tắc thiết kế (Contracts)

[`SKILL.md`](./SKILL.md) áp đặt 4 quy tắc bắt buộc:

1. **Phân định rõ đầu ra (Deliverable Disambiguation)**  
   Không bao giờ trả về một prompt thay cho công việc người dùng đã yêu cầu thực thi trực tiếp; ngược lại, đoạn hướng dẫn đặt trong dấu trích dẫn để chỉnh sửa chỉ được xem là văn bản đầu vào, không được tự ý chạy.

2. **Chỉnh sửa và nén bảo toàn (Lossless Revision)**  
   Giữ nguyên định danh, giới hạn số, thứ tự bước, định dạng, ngoại lệ và phạm vi sửa đổi. Khi rút gọn, cắt lặp từ trước khi cắt chi tiết; không gộp làm sai lệch ngữ nghĩa (ví dụ: `"hỏi trước khi publish"` khác hoàn toàn `"không bao giờ publish"`). Khi người dùng yêu cầu review/critique, trích dẫn nguyên văn đoạn mơ hồ thay vì tự ý viết lại.

3. **Tận dụng ngữ cảnh sẵn có**  
   Đọc thông tin từ repository hoặc input đã cung cấp trước. Chỉ hỏi lại khi thiếu ràng buộc ảnh hưởng trực tiếp đến kết quả, gom gọn trong một lượt.

4. **Tách bạch nội dung prompt và cấu hình runtime**  
   Chỉ đặt hướng dẫn hành vi trong prompt; đưa các cam kết thực thi (read-only sandbox, permission mode, JSON schema) ra cờ dòng lệnh/cấu hình của từng công cụ. Không bịa tên hàm, tích hợp hay MCP server; chỉ tham chiếu credential theo tên biến/kết nối; kiểm tra cờ CLI qua `--help` hoặc tài liệu chính thức trước khi xuất.

## Kiến trúc: Nạp ngữ cảnh theo tầng (Progressive Disclosure)

Để giữ chi phí context nền thấp (~4 KB), `SKILL.md` chỉ chứa quy tắc lõi và bảng điều hướng. Các adapter theo miền nghiệp vụ và từng CLI nằm trong `references/` và chỉ được đọc khi cần:

```text
prompt-super/
├── SKILL.md                         # Quy tắc lõi và bộ định tuyến references
├── LICENSE                          # Giấy phép MIT
└── references/
    ├── antigravity-cli.md           # Cờ CLI, sandbox và JSON schema cho Antigravity CLI
    ├── claude-code.md               # Permission mode và cờ chạy non-interactive cho Claude Code
    ├── codex-cli.md                 # Profile, sandbox mode và output schema cho Codex CLI
    ├── coding-and-workflows.md      # Coding agent, sinh UI, browser & Zapier/Make/n8n
    ├── text-and-research.md         # Ràng buộc văn bản, trích nguồn research & structured schema
    └── media.md                     # Ảnh tĩnh (ComfyUI), video, speech/SSML & model 3D
```

### Ví dụ: Chuyển đổi contract giữa các CLI

Khi chuyển một prompt tự động hóa từ **Codex CLI** sang **Antigravity CLI**, `prompt-super` tách rạch ròi phần lời nhắc và cấu hình môi trường:

- **Mục tiêu**: Rà soát file `src/billing/refund.ts` ở chế độ chỉ đọc và trả về JSON đúng schema.
- **Phần văn bản prompt**: Chỉ yêu cầu kiểm tra race condition hoặc lỗi hoàn tiền kép trong `src/billing/refund.ts`, kèm trích dẫn dòng—không gợi ý sửa code ngoài phạm vi.
- **Cấu hình runtime (tách riêng)**: Ép chế độ chỉ đọc bằng cờ `--sandbox` (hoặc `--mode plan`) và chuẩn hóa đầu ra bằng `-p` / `--output-format` / `--json-schema`—không dùng câu `"vui lòng không sửa file"` trong prompt để thay cho ranh giới bảo mật của sandbox.

Tương tự khi chuyển đổi qua lại giữa `claude -p --permission-mode plan`, `codex exec --sandbox read-only --output-schema` và Antigravity CLI, skill chỉ sinh ra các cờ đã được xác minh trong adapter tương ứng.

## Nguồn gốc & Giấy phép

- **Giấy phép**: [MIT](./LICENSE)
- **Upstream**: Kế thừa từ `nidhinjs/prompt-master` (`49b3a72469b1e7287d66387004ccfcca90e5968a`, ghi nhận trong [`SKILL.md`](./SKILL.md)).
