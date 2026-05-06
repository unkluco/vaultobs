# CLAUDE.md — Thông tin Vault Obsidian

Tệp này mô tả cấu hình và các plugin và các skills đang được cài đặt trong vault Obsidian này, phục vụ cho việc hỗ trợ bởi Claude AI.

---

## 📦 Community Plugins đang cài đặt

### 1. Charts
- **Mô tả:** Tạo biểu đồ trực quan (bar, line, pie, radar…) trực tiếp trong Obsidian từ dữ liệu dạng bảng hoặc YAML.
- **Dùng để:** Trực quan hóa dữ liệu, thống kê, theo dõi thói quen.

### 2. Dataview
- **Mô tả:** Truy vấn và hiển thị dữ liệu từ các note theo dạng bảng, danh sách, lịch, hoặc task list thông qua ngôn ngữ query tương tự SQL.
- **Dùng để:** Tạo dashboard, tổng hợp ghi chú, quản lý dự án, lọc và sắp xếp thông tin.

### 3. Excalidraw
- **Mô tả:** Tích hợp công cụ vẽ sơ đồ và sketch Excalidraw vào trong Obsidian.
- **Dùng để:** Vẽ sơ đồ tư duy, flowchart, wireframe, minh họa ý tưởng trực tiếp trong vault.

### 4. HTML Reader
- **Mô tả:** Cho phép đọc và hiển thị file `.html` trong Obsidian như một trang web.
- **Dùng để:** Xem tài liệu HTML, lưu trữ trang web tĩnh trong vault.

### 5. Local REST API
- **Mô tả:** Cung cấp REST API chạy locally để tương tác với vault Obsidian từ các ứng dụng bên ngoài (như Claude, script, automation tool).
- **Dùng để:** Kết nối Obsidian với Claude AI (MCP), tự động hóa ghi chú, tích hợp với các workflow bên ngoài.

### 6. Templater
- **Mô tả:** Plugin tạo template nâng cao với khả năng chạy JavaScript, chèn ngày giờ, tên file, và các biến động.
- **Dùng để:** Tạo note theo mẫu nhanh chóng, tự động hóa cấu trúc ghi chú, daily note, meeting note.

### 7. TikZJax
- **Mô tả:** Render công thức và sơ đồ TikZ (LaTeX) trực tiếp trong Obsidian.
- **Dùng để:** Vẽ sơ đồ toán học, đồ thị khoa học, biểu đồ kỹ thuật bằng cú pháp LaTeX/TikZ.

---

## 🗒️ Ghi chú cho Claude
- Vault này có **Local REST API** — đây là cầu nối để Claude tương tác với Obsidian qua MCP.
- Khi tạo hoặc chỉnh sửa note, ưu tiên sử dụng **Templater** nếu có template phù hợp.
- Dữ liệu có cấu trúc nên dùng **Dataview** để truy vấn và tổng hợp.
- Hình ảnh/sơ đồ có thể được tạo bằng **Excalidraw** hoặc **TikZJax** tùy ngữ cảnh.

---

## 🛠️ Claude Skills có sẵn trong Vault

> Các skill này nằm trong `claude/skills/` — là bộ hướng dẫn giúp Claude thực hiện tác vụ chuyên biệt với Obsidian chính xác và hiệu quả hơn.

| Skill | Mô tả ngắn | MCP (claude.ai) | Claude Code |
|---|---|:---:|:---:|
| **obsidian-markdown** | Tạo/chỉnh sửa `.md` với wikilinks, callouts, embeds, properties, tags | ✅ | ✅ |
| **obsidian-bases** | Tạo/chỉnh sửa `.base` — database view của notes với filter, formula, table/cards/list | ✅ | ✅ |
| **json-canvas** | Tạo/chỉnh sửa `.canvas` — sơ đồ trực quan với nodes (text/file/link/group) và edges | ✅ | ✅ |
| **obsidian-cli** | Dùng lệnh `obsidian` CLI để read, create, search, tasks, reload plugin, dev/debug | ❌ | ✅ |
| **defuddle** | Trích xuất nội dung sạch từ URL bằng Defuddle CLI → lưu vào vault, tiết kiệm token | ❌ | ✅ |

### Giải thích

- **✅ MCP:** Skill áp dụng được qua MCP Obsidian — Claude đọc/ghi file vault thông qua Local REST API, không cần terminal.
- **✅ Claude Code:** Skill chạy được trong môi trường Claude Code (CLI), có thể gọi shell command, chạy script Python/Node.
- **❌ MCP:** Skill yêu cầu chạy lệnh shell hoặc CLI bên ngoài — không thực hiện được qua MCP chat thông thường.

### Khi nào dùng skill nào?

- Viết/sửa note Markdown → `obsidian-markdown` ✅ MCP
- Tạo database view từ notes → `obsidian-bases` ✅ MCP
- Vẽ sơ đồ Canvas → `json-canvas` ✅ MCP
- Quản lý vault, tasks, reload plugin, debug theme → `obsidian-cli` (Claude Code)
- Đọc bài viết web rồi lưu vào vault → `defuddle` (Claude Code)

---

*Cập nhật lần cuối: 2026-04-10*
