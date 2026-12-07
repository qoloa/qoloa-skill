<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-dark.svg">
    <img src="../assets/logo.svg" width="220" alt="Qoloa">
  </picture>
</p>

<h1 align="center">Qoloa</h1>

<p align="center">
  <em>Sản phẩm vibe-code của bạn đọc giống hệt AI slop. Đọc đúng màn hình. Bỏ giọng máy. Viết câu chữ người dùng tin được.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-111111?style=flat-square" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/MIT%20checks-256%2B%20regexes-111111?style=flat-square" alt="256+ MIT checks">
  <img src="https://img.shields.io/badge/local%20MCP-6%20tools%20%240-111111?style=flat-square" alt="6 local MIT MCP tools">
  <img src="https://img.shields.io/badge/works%20with-18%20agents-111111?style=flat-square" alt="Works with 18 agents">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT license">
</p>

<p align="center">
  <img src="../assets/hero.svg" width="880" alt="Tổng quan Qoloa Skill: 77 nhóm rule tiếng Anh và UI mã nguồn mở MIT với hơn 256 biểu thức đã kiểm chứng trong @qoloa/core, cùng 6 tool stdio MCP chạy local miễn phí.">
</p>

<p align="center">
  <strong>Skill viết và kiểm tra copy sản phẩm mã nguồn mở MIT cho AI agent.</strong><br>
  <strong>77 nhóm rule MIT tiếng Anh &amp; UI (256+ mẫu kiểm tra) &middot; 6 tool stdio MCP local $0 &middot; patch giữ nguyên format file</strong><br>
  <strong>Bắt lỗi văn nén kiểu AI, tràn độ dài ô chữ và lệch thuật ngữ ngay offline trước khi gọi model.</strong><br>
  <sub>Kiểm chứng offline bằng <code>@qoloa/core</code> trên bộ màn hình <code>v2.0.0</code>. <a href="#what-qoloa-catches">Chi tiết</a>.</sub>
</p>

<p align="center">
  <sub><a href="../README.md">English</a> &middot; Tiếng Việt &middot; <a href="README.ja.md">日本語</a> &middot; <a href="README.ko.md">한국어</a> &middot; <a href="README.zh-CN.md">简体中文</a></sub><br>
  <sub>Bản dịch từ README tiếng Anh. Nếu có khác biệt, <a href="../README.md">bản tiếng Anh</a> là bản chuẩn.</sub>
</p>

---

Bạn nhận ra ngay một sản phẩm viết bằng AI. Tiêu đề nhồi 5–6 danh từ liền nhau. Thông báo lỗi ghi *"Card-charge retry exhaustion paused workspace billing."* Nút bấm ghi *"Operationalize Growth billing"* trong khi trang thanh toán lại tính phí theo *active authors*.

Qoloa đưa một biên tập viên copy sản phẩm chặt chẽ vào ngay trong AI agent của bạn, đi kèm linter MIT chạy local, `LANGUAGE.md` và cơ chế patch chính xác từng vị trí ký tự.

<a id="what-qoloa-catches"></a>
## Qoloa bắt những lỗi nào

Các model mới ít còn viết kiểu quảng cáo sáo rỗng nữa. Lỗi phổ biến hiện nay là **văn nén kiểu đặc tả kỹ thuật**: chuỗi danh từ chồng lên nhau, dùng động từ có chủ ý cho vật vô tri (`swallows`, `punishes`, `bites`), biến danh từ thành động từ kiểu văn phòng (`action`, `operationalize`, `calendar`, `backlog`), chêm gạch ngang dài cắt đôi chủ ngữ với động từ, và chuỗi dấu gạch chéo (`record/index/search/export`).

`@qoloa/core` chạy **77 nhóm rule MIT kiểm tra tiếng Anh và UI (`256+` biểu thức đã kiểm chứng bằng `recheck`)** ngay trên máy (`$0`, không cần mạng), gồm:

- **Cấu trúc văn nén kiểu AI:** chuỗi 3+ danh từ chồng nhau, vật vô tri đi với động từ có chủ ý, biến danh từ thành động từ gượng, chêm mệnh đề quá dài giữa chủ ngữ và động từ, chuỗi gạch chéo dày đặc.
- **Dấu vết văn AI và bài ra mắt rập khuôn:** câu mở đầu kiểu chatbot, placeholder bỏ quên, cặp đối lập giả (`It's not just X — it's Y`), trạng từ sáo rỗng, đuôi `-ing` tự khen, lời khẳng định thiếu bằng chứng.
- **Lỗi UI copy làm mất niềm tin:** CTA mơ hồ (`Continue`, `Get Started`), thông báo lỗi đổ lỗi cho người dùng hoặc cụt đường xử lý, rò rỉ tên schema/backend, và lệch thuật ngữ so với `LANGUAGE.md`.
- **Toàn vẹn biến và nhất quán giữa nhiều file:** bảo toàn placeholder/ICU/markup (`{{price}}`, `{count}`, `%s`, `<color=...>`), giới hạn độ dài ô chữ, và phát hiện lệch giá hoặc số ngày dùng thử giữa các file.

Trên bộ kiểm thử độc lập `v2.0.0` (`6` màn hình, `23` ô chữ), `checkSlots()` bắt được **34 tín hiệu lỗi nền** chạy local hoàn toàn (`12` tín hiệu cấu trúc nén câu + `22` tín hiệu tràn độ dài và sai thuật ngữ `LANGUAGE.md`).

**Nguyên tắc chưa bao giờ là "cắt ngắn nhất có thể".** Nguyên tắc là: viết đúng hành vi của code, gỡ cấu trúc nén thành câu tự nhiên, và không bao giờ cắt bỏ điều khoản gia hạn tự động, cách hủy gói, bước khôi phục lỗi, placeholder hay giới hạn thật của sản phẩm.

## Trước / sau

<p align="center">
  <img src="../assets/beforeafter.svg" width="880" alt="So sánh hero màn hình SaaS trước và sau khi dùng Qoloa.">
</p>

Xem thêm 5 ví dụ thực tế trong [examples/](../examples/).

## Review diff và audit cả repo

- **`/qoloa-review`**: đọc `LANGUAGE.md`, diff, các màn hình liên quan, file ngôn ngữ cùng cấp và luồng code phía sau, rồi báo cáo theo 3 mức **Must fix**, **Should fix**, **Nice to have** (mỗi mục nêu rõ *What this is*, *Problem*, *Fix*, *If we skip it*) kèm kết luận **Verdict**. Không tự sửa code.
- **`/qoloa-audit`**: rà toàn bộ repo (màn hình bán hàng, giá, paywall, onboarding, lỗi thanh toán, file ngôn ngữ và cả **runtime copy producers** như system prompt hoặc error serializer), xếp tối đa 20 vấn đề theo mức ảnh hưởng đến người mua (`Fix 1 first`).

## Cách hoạt động và ranh giới MIT / Cloud

<p align="center">
  <img src="../assets/ladder.svg" width="880" alt="Thang 6 bước kiểm tra copy của Qoloa.">
</p>

| Lớp | Giấy phép / Chi phí | Công cụ / Endpoint | Phạm vi xử lý |
|-----|----------------------|--------------------|---------------|
| **Local MIT** | MIT (`$0` vĩnh viễn, offline) | `npx -y @qoloa/cli@1 mcp` (`6` tool stdio) + `npx -y @qoloa/cli scan .` | 77 nhóm rule tiếng Anh &amp; UI (256+ mẫu kiểm tra), khởi tạo/kiểm tra/export/sync `LANGUAGE.md`, kiểm tra placeholder/ICU/markup, kiểm tra lệch giá giữa nhiều file, patch lossless theo offset ký tự. |
| **Qoloa Cloud MCP** | Gói Pro / Team trả phí (`0` credit cloud miễn phí) | `https://api.qoloa.ai/mcp` (`14` tool) | Bộ rule bản địa 10 ngôn ngữ (`vi`, `ja`, `de`, `ko`, `fr`, `zh-Hans`, `es`, `pt-BR`, `ar`), kiểm tra chính sách Apple/Google Play/Steam, kho mẫu copy tham khảo, và job viết lại/bản địa hóa. |

Khi `qoloa_scan` phát hiện file không phải tiếng Anh hoặc metadata store, skill chuyển sạch sang `/qoloa-cloud-mcp` thay vì tự bịa rule ngoại ngữ ở local.

## Cài đặt

**Claude Code** (gửi thành 2 prompt riêng):

```
/plugin marketplace add qoloa/qoloa-skill
```
```
/plugin install qoloa@qoloa
```

**Codex:**

```bash
codex plugin marketplace add qoloa/qoloa-skill
codex plugin add qoloa@qoloa
```

**Skills CLI:**

```bash
npx skills add qoloa/qoloa-skill
```

**Cài local MIT CLI &amp; stdio MCP (`$0`):**

```bash
npx -y @qoloa/cli setup --client all
```

Hướng dẫn đầy đủ cho Copilot CLI, Gemini CLI, Antigravity CLI, Hermes Agent, OpenCode, Kimi Code, Qoder, Devin CLI, Grok Build, Goose, Cursor, Windsurf, Cline, Kiro và Zed nằm trong **[INSTALL.md](../INSTALL.md)**.

## Giấy phép

[MIT](../LICENSE). Miễn phí vĩnh viễn khi chạy local.
