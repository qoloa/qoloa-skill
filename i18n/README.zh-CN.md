<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-dark.svg">
    <img src="../assets/logo.svg" width="220" alt="Qoloa">
  </picture>
</p>

<h1 align="center">Qoloa</h1>

<p align="center">
  <em>用 AI 写出来的产品，文案一眼就像模板货。先读界面与代码，去掉机器腔，写出让人放心的产品文案。</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-111111?style=flat-square" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/MIT%20checks-256%2B%20regexes-111111?style=flat-square" alt="256+ MIT checks">
  <img src="https://img.shields.io/badge/local%20MCP-6%20tools%20%240-111111?style=flat-square" alt="6 local MIT MCP tools">
  <img src="https://img.shields.io/badge/works%20with-18%20agents-111111?style=flat-square" alt="Works with 18 agents">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT license">
</p>

<p align="center">
  <img src="../assets/hero.svg" width="880" alt="Qoloa Skill 概览：@qoloa/core 中的 77 条 MIT 英文与 UI 规则（256+ 条经 recheck 验证的正则）与 6 个本地免费 stdio MCP 工具。">
</p>

<p align="center">
  <strong>面向 AI Agent 的 MIT 开源产品文案与语调 Skill。</strong><br>
  <strong>77 条 MIT 英文与 UI 规则（256+ 条验证模式） &middot; 6 个本地 $0 stdio MCP 工具 &middot; 无损字符偏移补丁</strong><br>
  <strong>在调用模型之前即可离线抓出过度压缩的规格书腔、槽位超长和术语漂移。</strong><br>
  <sub>基于 <code>@qoloa/core</code> 在 <code>v2.0.0</code> 评估集离线实测验证。<a href="#what-qoloa-catches">查看详情</a>。</sub>
</p>

<p align="center">
  <sub><a href="../README.md">English</a> &middot; <a href="README.vi.md">Tiếng Việt</a> &middot; <a href="README.ja.md">日本語</a> &middot; <a href="README.ko.md">한국어</a> &middot; 简体中文</sub><br>
  <sub>本文译自英文 README。如有出入，以<a href="../README.md">英文原版</a>为准。</sub>
</p>

---

AI 写出来的产品文案一眼就能看穿。六个名词硬叠在一起的标题；写着 *"Card-charge retry exhaustion paused workspace billing."* 的报错条；结账页明明按 *active authors* 计费，按钮却写着 *"Operationalize Growth billing"*。

Qoloa 把严谨的产品文案编辑规范、MIT 本地校验器和无损补丁能力直接装进你的 AI Agent。

<a id="what-qoloa-catches"></a>
## Qoloa 能抓出什么问题

新一代模型的文案毛病不再只是浮夸的广告词，而是 **过度压缩的规格书腔**：一串名词堆叠、无生命主语搭配拟人动词（`swallows`、`punishes`、`bites`）、名词硬当动词用（`action`、`operationalize`、`calendar`、`backlog`）、长破折号把主语和动词劈成两半，以及斜杠连串（`record/index/search/export`）。

`@qoloa/core` 在本地离线免费运行 **77 条 MIT 英文与 UI 检查规则（256+ 条经 `recheck` 验证的正则）**：

- **压缩规格书句式：** 三个及以上名词堆叠、无生命主语配拟人动词、生造名词动词化、主谓之间插入过长从句、密集斜杠连串。
- **AI 散文与发布套话：** 聊天助手套话残留、未替换占位符、`It's not just X — it's Y` 伪对比、空洞副词、缺乏依据的承诺句。
- **损害信任的 UI 文案：** 含糊按钮（`Continue`、`Get Started`）、指责用户或没有下一步的报错、暴露内部字段或后端报错、偏离 `LANGUAGE.md` 术语表。
- **变量安全与跨文件一致：** 保护 `{{price}}`、`{count}`、`%s`、ICU 复数与富文本标记，检查界面字数预算，抓出不同文件间的价格或试用天数矛盾。

在 `v2.0.0` 评估集（6 个界面、23 个槽位）上，`checkSlots()` 无需调用任何模型就能在本地捕获 **34 条基线信号**（12 条句式压缩信号 + 22 条槽位预算与 `LANGUAGE.md` 术语信号）。

**原则从来不是"字越少越好"。** 原则是：说清代码真实发生的行为，把压缩成规格书的句子还原为人话，同时绝不删掉用户同意声明、自动续费与取消规则、报错恢复路径、占位符或产品真实限制。

## 修改前后对比

<p align="center">
  <img src="../assets/beforeafter.svg" width="880" alt="SaaS 首屏文案在 Qoloa 修改前后的对比。">
</p>

更多真实前后对照见 [examples/](../examples/)。

## Diff 审查与全仓审计

- **`/qoloa-review`**：先读 `LANGUAGE.md`、diff、相邻界面、同级语言文件和背后代码，再按 **Must fix** / **Should fix** / **Nice to have** 输出编号清单，每条包含 *What this is*、*Problem*、*Fix*、*If we skip it* 和最终 **Verdict**，不改代码。
- **`/qoloa-audit`**：通盘梳理官网首屏、定价、付费墙、引导流程、报错与取消弹窗，以及系统提示词和错误序列化器等**运行时文案来源**，按对购买与信任的影响排序输出最多 20 项（`Fix 1 first`）。

## 工作流与 MIT / Cloud 边界

<p align="center">
  <img src="../assets/ladder.svg" width="880" alt="Qoloa 六步文案检查阶梯。">
</p>

| 层级 | 协议 / 费用 | 工具 / 入口 | 覆盖范围 |
|------|-------------|-------------|----------|
| **Local MIT** | MIT（本地永久 `$0`，离线） | `npx -y @qoloa/cli@1 mcp`（6 个 stdio 工具）+ `npx -y @qoloa/cli scan .` | 77 条英文与 UI 规则（256+ 条验证模式）、`LANGUAGE.md` 初始化/校验/导出/同步、占位符与 ICU 校验、跨文件价格一致性检查、按字符偏移无损打补丁。 |
| **Qoloa Cloud MCP** | 付费 Pro / Team 方案（无免费云额度） | `https://api.qoloa.ai/mcp`（14 个工具） | 10 语言本地化规则（`vi`, `ja`, `de`, `ko`, `fr`, `zh-Hans`, `es`, `pt-BR`, `ar`）、Apple / Google Play / Steam 商店规范检查、精选参考库检索、异步改写与本地化任务。 |

当 `qoloa_scan` 检测到非英文文件或应用商店文案时，skill 会明确切换到 `/qoloa-cloud-mcp`，不会在本地硬编外语规则。

## 安装

**Claude Code**（分两条消息发送）：

```
/plugin marketplace add qoloa/qoloa-skill
```
```
/plugin install qoloa@qoloa
```

**Codex：**

```bash
codex plugin marketplace add qoloa/qoloa-skill
codex plugin add qoloa@qoloa
```

**Skills CLI：**

```bash
npx skills add qoloa/qoloa-skill
```

**配置本地 MIT CLI 与 stdio MCP（`$0`）：**

```bash
npx -y @qoloa/cli setup --client all
```

Copilot CLI、Gemini CLI、Antigravity CLI、Hermes Agent、OpenCode、Kimi Code、Qoder、Devin CLI、Grok Build、Goose、Cursor、Windsurf、Cline、Kiro、Zed 的完整安装步骤见 **[INSTALL.md](../INSTALL.md)**。

## 许可证

[MIT](../LICENSE)。本地运行永久免费。
