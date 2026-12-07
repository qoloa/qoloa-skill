<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-dark.svg">
    <img src="../assets/logo.svg" width="220" alt="Qoloa">
  </picture>
</p>

<h1 align="center">Qoloa</h1>

<p align="center">
  <em>バイブコーディングで作った製品、文章がAIっぽく見えていませんか？ 画面を読む。機械っぽさを抜く。信頼される言葉で出す。</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-111111?style=flat-square" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/MIT%20checks-256%2B%20regexes-111111?style=flat-square" alt="256+ MIT checks">
  <img src="https://img.shields.io/badge/local%20MCP-6%20tools%20%240-111111?style=flat-square" alt="6 local MIT MCP tools">
  <img src="https://img.shields.io/badge/works%20with-18%20agents-111111?style=flat-square" alt="Works with 18 agents">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT license">
</p>

<p align="center">
  <img src="../assets/hero.svg" width="880" alt="Qoloa Skill 概要：@qoloa/core の 77 の MIT 英語・UI ルール（256+ の recheck 検証済み正規表現）と 6 つのローカル stdio MCP ツール。">
</p>

<p align="center">
  <strong>AI エージェント向けのオープンコア・プロダクトコピー＆ボイス Skill。</strong><br>
  <strong>77 の MIT 英語・UI ルール（256+ の検証済みパターン） &middot; ローカル $0 の 6 つの stdio MCP ツール &middot; ロスレスパッチ適用</strong><br>
  <strong>モデル呼び出し前に、圧縮された仕様書文体・枠超過・用語逸脱をオフラインで検出します。</strong><br>
  <sub><code>@qoloa/core</code> を <code>v2.0.0</code> 評価スイートに対してオフライン検証済み。<a href="#what-qoloa-catches">詳細</a>。</sub>
</p>

<p align="center">
  <sub><a href="../README.md">English</a> &middot; <a href="README.vi.md">Tiếng Việt</a> &middot; 日本語 &middot; <a href="README.ko.md">한국어</a> &middot; <a href="README.zh-CN.md">简体中文</a></sub><br>
  <sub>英語 README の翻訳です。内容に差異がある場合は<a href="../README.md">英語版</a>を正とします。</sub>
</p>

---

AI が書いたプロダクトの文面は、一目で分かります。名詞を 6 個並べた見出し。*"Card-charge retry exhaustion paused workspace billing."* というエラー文。チェックアウト画面では *active authors* で課金しているのに、ボタンには *"Operationalize Growth billing"* と書いてある。

Qoloa は、実装と `LANGUAGE.md` を先に確認するコピー編集者の規律を、MIT ライセンスのローカル Linter とロスレスパッチ適用ツールごと AI エージェントに組み込みます。

<a id="what-qoloa-catches"></a>
## Qoloa が検出するもの

最近のモデルが出す不自然さは、誇張表現よりも **過度な圧縮による仕様書文体** です。名詞の連続スタック、無生物主語と生物動詞の組み合わせ（`swallows`、`punishes`、`bites`）、名詞の無理な動詞化（`action`、`operationalize`、`calendar`、`backlog`）、主語と動詞を割る長いダッシュ挿入、スラッシュ連結（`record/index/search/export`）などが典型です。

`@qoloa/core` は **77 の MIT 英語・UI ルール（256+ の `recheck` 検証済み正規表現）**をローカル（`$0`・オフライン）で実行します。

- **圧縮された AI 仕様書文体**：3 語以上の名詞スタック、無生物主語と擬人動詞の組み合わせ、不自然な名詞の動詞化、主語と動詞の長い割り込み、過度なスラッシュ連結。
- **AI 調の定型文とローンチ表現**：チャットボット特有の定型前置き、プレースホルダ漏れ、`It's not just X — it's Y` 構文、根拠のない保証表現、空虚な副詞。
- **UI コピーと信頼の欠損**：曖昧な CTA（`Continue`、`Get Started`）、ユーザーを責めるエラー文や復旧手順の欠落、内部スキーマ名の露出、`LANGUAGE.md` からの用語逸脱。
- **トークン保全とファイル横断整合性**：`{{price}}`・`{count}`・`%s`・ICU 複数形・マークアップタグの保護、文字数枠チェック、画面間の価格・トライアル日数の食い違い検出。

評価用 `v2.0.0` スイート（6 画面・23 スロット）に対して、`checkSlots()` はモデル呼び出し前にローカルで **34 件のベースラインシグナル**（構造的な圧縮表現 12 件 + 枠超過および `LANGUAGE.md` 用語 22 件）を検出します。

**目的は「とにかく短くすること」ではありません。** コードの事実と一致させ、圧縮された仕様書文体を自然な言葉へほどき、同意表示・自動更新と解約条件・エラー復旧手順・プレースホルダ・製品の制約は絶対に削らないことです。

## ビフォー / アフター

<p align="center">
  <img src="../assets/beforeafter.svg" width="880" alt="SaaS ヒーローコピーの Qoloa 適用前後の比較。">
</p>

実例は [examples/](../examples/) に 5 件まとめています。

## レビューと全体監査

- **`/qoloa-review`**：`LANGUAGE.md`、差分、周辺画面、他ロケールファイル、裏側の実装を確認したうえで、**Must fix** / **Should fix** / **Nice to have** の 3 段階で指摘します。各項目は *What this is*・*Problem*・*Fix*・*If we skip it* の 4 点で構成し、コードは変更しません。
- **`/qoloa-audit`**：ランディング、料金、ペイウォール、オンボーディング、エラー文、さらにシステムプロンプトやエラーシリアライザといった **ランタイム生成元** まで含めてリポジトリ全体を点検し、優先順位付きで最大 20 件を報告します（`Fix 1 first`）。

## 仕組みと MIT / Cloud の境界

<p align="center">
  <img src="../assets/ladder.svg" width="880" alt="Qoloa の 6 段階コピーチェック手順。">
</p>

| レイヤー | ライセンス / 料金 | インターフェース | 対象機能 |
|----------|-------------------|------------------|----------|
| **Local MIT** | MIT（ローカル永久 `$0`・オフライン） | `npx -y @qoloa/cli@1 mcp`（6 ツール）+ `npx -y @qoloa/cli scan .` | 77 の英語・UI ルール（256+ の検証済みパターン）、`LANGUAGE.md` の生成・検証・出力・同期、プレースホルダ／ICU 検証、ファイル横断の価格整合チェック、文字オフセット単位のロスレスパッチ適用。 |
| **Qoloa Cloud MCP** | 有料 Pro / Team プラン（無料クラウドクレジットなし） | `https://api.qoloa.ai/mcp`（14 ツール） | 10 言語ネイティブチェック（`vi`, `ja`, `de`, `ko`, `fr`, `zh-Hans`, `es`, `pt-BR`, `ar`）、Apple / Google Play / Steam ストア規約チェック、厳選リファレンス検索、書き換え・ローカライズジョブ。 |

`qoloa_scan` が非英語ファイルやストア文言を検出した場合、ローカルで推測ルールを自作せず `/qoloa-cloud-mcp` へ明確に引き継ぎます。

## インストール

**Claude Code**（2 つのプロンプトに分けて送信してください）：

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

**ローカル MIT CLI・stdio MCP の設定（`$0`）：**

```bash
npx -y @qoloa/cli setup --client all
```

Copilot CLI、Gemini CLI、Antigravity CLI、Hermes Agent、OpenCode、Kimi Code、Qoder、Devin CLI、Grok Build、Goose、Cursor、Windsurf、Cline、Kiro、Zed 向けの手順は **[INSTALL.md](../INSTALL.md)** にあります。

## ライセンス

[MIT](../LICENSE)。ローカル利用は永久無料です。
