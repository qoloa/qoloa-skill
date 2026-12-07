<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-dark.svg">
    <img src="../assets/logo.svg" width="220" alt="Qoloa">
  </picture>
</p>

<h1 align="center">Qoloa</h1>

<p align="center">
  <em>바이브 코딩으로 만든 제품에서 AI가 쓴 티가 바로 납니다. 화면을 먼저 읽고, 기계 말투를 걷어내고, 믿고 누를 수 있는 문장을 남깁니다.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-111111?style=flat-square" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/MIT%20checks-256%2B%20regexes-111111?style=flat-square" alt="256+ MIT checks">
  <img src="https://img.shields.io/badge/local%20MCP-6%20tools%20%240-111111?style=flat-square" alt="6 local MIT MCP tools">
  <img src="https://img.shields.io/badge/works%20with-18%20agents-111111?style=flat-square" alt="Works with 18 agents">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT license">
</p>

<p align="center">
  <img src="../assets/hero.svg" width="880" alt="Qoloa Skill 개요: @qoloa/core의 77개 MIT 영어·UI 규칙(256+ 검증 정규식)과 6개 로컬 stdio MCP 도구.">
</p>

<p align="center">
  <strong>AI 에이전트를 위한 MIT 오픈코어 프로덕트 카피·보이스 스킬.</strong><br>
  <strong>77개 MIT 영어·UI 규칙(256+ 검증 패턴) &middot; 로컬 $0 stdio MCP 도구 6개 &middot; 무손실 패치</strong><br>
  <strong>모델을 부르기 전에 압축된 명세서 문체, 글자 수 초과, 용어 이탈을 오프라인으로 잡아냅니다.</strong><br>
  <sub><code>@qoloa/core</code>로 <code>v2.0.0</code> 평가 세트를 오프라인 검증했습니다. <a href="#what-qoloa-catches">자세히</a>.</sub>
</p>

<p align="center">
  <sub><a href="../README.md">English</a> &middot; <a href="README.vi.md">Tiếng Việt</a> &middot; <a href="README.ja.md">日本語</a> &middot; 한국어 &middot; <a href="README.zh-CN.md">简体中文</a></sub><br>
  <sub>영어 README 번역본입니다. 내용이 다를 경우 <a href="../README.md">영어 원문</a>을 기준으로 합니다.</sub>
</p>

---

AI가 만든 제품의 문장은 바로 티가 납니다. 명사 대여섯 개가 뭉친 헤드라인. *"Card-charge retry exhaustion paused workspace billing."* 같은 오류 배너. 결제 화면은 *active authors* 기준으로 과금하는데 버튼에는 *"Operationalize Growth billing"*이라고 적혀 있습니다.

Qoloa는 코드와 `LANGUAGE.md`를 먼저 확인하는 카피 에디터의 기준을 MIT 로컬 린터, 무손실 패치 도구와 함께 AI 에이전트 안에 넣습니다.

<a id="what-qoloa-catches"></a>
## Qoloa가 잡아내는 문제

최신 모델이 만드는 어색함은 낡은 과장보다 **과도하게 압축된 명세서 문체**에서 나옵니다. 명사 연속 누적, 무생물 주어에 의인화 동사 결합(`swallows`, `punishes`, `bites`), 명사의 무리한 동사화(`action`, `operationalize`, `calendar`, `backlog`), 주어와 동사를 가르는 긴 대시 삽입, 슬래시 연쇄(`record/index/search/export`)가 대표적입니다.

`@qoloa/core`는 **77개 MIT 영어·UI 규칙(256+ `recheck` 검증 정규식)**을 로컬(`$0`, 오프라인)에서 실행합니다.

- **압축된 AI 명세서 문체:** 3개 이상 명사 누적, 무생물 주어와 의인화 동사, 어색한 명사 동사화, 주어-동사 사이 긴 삽입절, 과도한 슬래시 연쇄.
- **AI 산문·런치 클리셰:** 챗봇 말머리 잔여물, 미완성 플레이스홀더, `It's not just X — it's Y` 구문, 근거 없는 보증 문구, 공허한 부사.
- **UI 신뢰 저하 패턴:** 모호한 CTA(`Continue`, `Get Started`), 사용자를 탓하거나 복구 경로가 없는 오류 메시지, 내부 스키마·백엔드 용어 노출, `LANGUAGE.md` 용어 이탈.
- **토큰 보존 및 파일 간 일관성:** `{{price}}`, `{count}`, `%s`, ICU 복수형, 마크업 태그 유지, 슬롯 글자 수 예산, 파일 간 가격·체험 기간 불일치 검출.

`v2.0.0` 평가 세트(6개 화면, 23개 슬롯)에서 `checkSlots()`는 모델 호출 전에 로컬에서만 **34건의 기준선 시그널**(압축 구조 12건 + 슬롯 예산·`LANGUAGE.md` 용어 22건)을 잡아냅니다.

**목표는 "무조건 짧은 문장"이 아닙니다.** 코드가 실제로 하는 일을 정확히 말하고, 압축된 명세서 문체를 자연스러운 문장으로 풀되, 동의 고지·자동 갱신과 해지 조건·오류 복구 절차·플레이스홀더·제품 한계는 절대 지우지 않습니다.

## 전 / 후 비교

<p align="center">
  <img src="../assets/beforeafter.svg" width="880" alt="SaaS 랜딩 히어로 카피의 Qoloa 적용 전후 비교.">
</p>

실제 전후 사례 5건은 [examples/](../examples/)에서 볼 수 있습니다.

## 리뷰와 전체 감사

- **`/qoloa-review`**: `LANGUAGE.md`, diff, 연결된 화면, 형제 로케일 파일, 백엔드 동작을 함께 읽고 **Must fix** / **Should fix** / **Nice to have**로 나누어 보고합니다. 항목마다 *What this is*, *Problem*, *Fix*, *If we skip it*을 적고 코드는 수정하지 않습니다.
- **`/qoloa-audit`**: 랜딩, 요금제, 페이월, 온보딩, 결제 오류뿐 아니라 시스템 프롬프트·오류 직렬화기 같은 **런타임 카피 생성 지점**까지 훑어 구매·신뢰 영향 순으로 최대 20건을 정렬합니다(`Fix 1 first`).

## 동작 방식과 MIT / Cloud 경계

<p align="center">
  <img src="../assets/ladder.svg" width="880" alt="Qoloa 6단계 카피 점검 사다리.">
</p>

| 계층 | 라이선스 / 비용 | 인터페이스 | 포함 범위 |
|------|------------------|------------|-----------|
| **Local MIT** | MIT (로컬 영구 `$0`, 오프라인) | `npx -y @qoloa/cli@1 mcp` (6개 stdio 도구) + `npx -y @qoloa/cli scan .` | 77개 영어·UI 규칙(256+ 검증 패턴), `LANGUAGE.md` 생성·검증·내보내기·동기화, 플레이스홀더/ICU 검증, 파일 간 가격 일치 검사, 문자 오프셋 기반 무손실 패치. |
| **Qoloa Cloud MCP** | 유료 Pro / Team 플랜 (무료 클라우드 크레딧 없음) | `https://api.qoloa.ai/mcp` (14개 도구) | 10개 언어 네이티브 검사(`vi`, `ja`, `de`, `ko`, `fr`, `zh-Hans`, `es`, `pt-BR`, `ar`), Apple/Google Play/Steam 스토어 정책 검사, 큐레이션 레퍼런스 검색, 비동기 리라이트·현지화 작업. |

`qoloa_scan`이 비영어 파일이나 스토어 문구를 감지하면 로컬에서 규칙을 임의로 만들지 않고 `/qoloa-cloud-mcp`로 깔끔하게 넘깁니다.

## 설치

**Claude Code** (두 프롬프트로 나누어 입력):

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

**로컬 MIT CLI 및 stdio MCP 연결 (`$0`):**

```bash
npx -y @qoloa/cli setup --client all
```

Copilot CLI, Gemini CLI, Antigravity CLI, Hermes Agent, OpenCode, Kimi Code, Qoder, Devin CLI, Grok Build, Goose, Cursor, Windsurf, Cline, Kiro, Zed 설치 방법은 **[INSTALL.md](../INSTALL.md)**에서 확인할 수 있습니다.

## 라이선스

[MIT](../LICENSE). 로컬 실행은 영구 무료입니다.
