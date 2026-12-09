# Claude Code 스킬 모음

웹 프로젝트에 쓰는 Claude Code 스킬 7종(폴더 12개)을 한곳에 모은 저장소입니다.
`.claude/skills/` 아래에 있으므로, 이 저장소(또는 이 폴더를 복사한 저장소)로 Claude Code를 열면 스킬이 자동으로 로드됩니다.

## 스킬 목록

| 스킬 | 폴더 | 언제 쓰나 | 직접 호출 | 출처 | 라이선스 |
|---|---|---|---|---|---|
| **Hallmark** | `hallmark` | 새 웹사이트·페이지를 "생성된 티 안 나게" 디자인할 때 | `/hallmark <요청>`, `/hallmark redesign <경로>`, `/hallmark audit <경로>` | [nutlope/hallmark](https://github.com/nutlope/hallmark) | MIT |
| **Impeccable** | `impeccable` | 프론트엔드 디자인·리디자인·비평·감사·다듬기·애니메이션, 디자인 시스템(DESIGN.md) | `/impeccable [하위명령] [대상]` (예: `audit`, `critique`, `polish`, `animate`) | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Apache-2.0 |
| **Ponytail** | `ponytail` | 모든 코딩 작업. 과한 설계 없이 가장 작은 변경으로 해결 | `/ponytail [lite\|full\|ultra\|off]` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | MIT |
| ↳ Ponytail Review | `ponytail-review` | 변경사항·PR 코드 리뷰 | `/ponytail-review` | 〃 | MIT |
| ↳ Ponytail Audit | `ponytail-audit` | 저장소 전체 품질 감사(수정 없이 보고만) | `/ponytail-audit` | 〃 | MIT |
| ↳ Ponytail Debt | `ponytail-debt` | `shortcut:` 주석으로 남긴 기술 부채 목록 | `/ponytail-debt` | 〃 | MIT |
| ↳ Ponytail Help | `ponytail-help` | 레벨·명령어 요약 | `/ponytail-help` | 〃 | MIT |
| ↳ Ponytail Gain | `ponytail-gain` | 벤치마크 절감 효과 표시 | `/ponytail-gain` | 〃 | MIT |
| **Vercel React Best Practices** | `react-best-practices` | React/Next.js 코드 작성·리뷰·리팩터링 시 성능 규칙 70개 적용 | `/react-best-practices` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | MIT |
| **Web Design Guidelines** | `web-design-guidelines` | UI·접근성·UX 리뷰 | `/web-design-guidelines <파일>` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | MIT |
| **Playwright** | `playwright-cli` | 브라우저 자동화, 페이지 테스트, Playwright 테스트 작성 | `/playwright-cli` | [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) | Apache-2.0 |
| **Modern Web Guidance** | `modern-web-guidance` | HTML/CSS/클라이언트 JS 작업 전에 최신 웹 표준 가이드 검색 | `/modern-web-guidance` | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | Apache-2.0 |

## 스킬별 요약

### Hallmark
- AI가 만든 UI에 흔한 기본값(뻔한 그라데이션, 똑같은 카드 그리드 등)을 피하도록 최소 기준을 강제합니다.
- 매번 다른 디자인 방향(매크로 구조·테마)을 골라 결과물이 서로 비슷해지지 않게 합니다.
- 기존 디자인에는 사용자가 Hallmark를 명시했을 때만 씁니다.
- 렌더 검사(`sloplint --render`)는 Node 18+, `puppeteer-core`, Chrome/Chromium이 필요합니다. 없으면 정적 검사만 실행합니다.

### Impeccable
- "어워드급 디자인 디렉터" 관점으로 프론트엔드를 설계·개선합니다. 웹사이트, 랜딩, 대시보드, 앱 UI, 컴포넌트, iOS/Android 화면까지 다룹니다.
- 하위 명령: `shape`, `audit`, `critique`, `animate`, `bolder`, `colorize`, `delight`, `layout`, `overdrive`, `quieter`, `typeset`, `adapt`, `clarify`, `distill`, `harden`, `onboard`, `optimize`, `polish`, `init`, `document`, `extract`, `live`, `generate`.
- `scripts/impeccable` 실행기는 첫 실행 때 공식 GitHub 릴리스에서 엔진 바이너리를 받고, `engine-checksums.txt`의 SHA-256으로 검증합니다(네트워크 필요, Node 불필요).
- 편집 후 자동 검사 훅은 `/impeccable hooks on`을 직접 실행할 때만 설치됩니다.
- Hallmark와 역할이 겹칩니다. 새 페이지를 "생성된 티 안 나게" 만들 땐 Hallmark, 기존 UI 감사·다듬기·디자인 시스템 작업엔 Impeccable이 잘 맞습니다. 한 작업에는 하나만 지정해 쓰는 걸 권합니다.

### Ponytail
- "게으른 시니어 개발자" 모드: 작업을 완전히 해결하는 가장 작은 변경, 한 번 읽고 이해되는 답변.
- 레벨: `lite`, `full`(기본), `ultra`. `off`로 끕니다.
- 미뤄둔 단순화는 `shortcut:` 주석으로 한계와 개선 경로를 남기고, `/ponytail-debt`로 모아 봅니다.

### Vercel React Best Practices
- 영향도 순 8개 카테고리, 70개 규칙: 워터폴 제거, 번들 크기, 서버 성능, 클라이언트 데이터 패칭, 리렌더링, 렌더링 성능, JS 성능, 고급 패턴.
- 규칙 원문은 `react-best-practices/rules/`에 있습니다.

### Web Design Guidelines
- Vercel의 Web Interface Guidelines 기준으로 파일을 검사하고, `파일:줄` 형식으로 위반 사항을 보고합니다.
- 가이드라인 원문은 `web-design-guidelines/references/command.md`에 들어 있습니다.

### Playwright (playwright-cli)
- `playwright-cli`로 브라우저를 열고, 클릭·입력·스크린샷·네트워크 모킹·트레이싱·테스트 생성 등을 합니다.
- 필요: 전역 `playwright-cli` 또는 Playwright 1.59 이상(`npx playwright cli`). 없으면 `npm install -g @playwright/cli@latest`.

### Modern Web Guidance
- 구현 전에 `npx -y modern-web-guidance@latest search "<질의>"`로 가이드를 찾고, `retrieve "<id>"`로 원문을 읽습니다.
- 모달·팝오버, 다크 모드, 컨테이너 쿼리, 뷰 트랜지션, 폼 검증, 접근성, Core Web Vitals 등에 적용합니다. 백엔드·인프라 작업에는 쓰지 않습니다.
- 실행에 네트워크(npm 레지스트리) 접근이 필요합니다. 오프라인 가이드는 `modern-web-guidance/guides/`에 있습니다.

## 다른 프로젝트에서 쓰기

이 저장소의 `.claude/skills/` 폴더를 프로젝트 루트에 복사해 커밋하면 됩니다.

```bash
cp -r claude-skills/.claude/skills <내-프로젝트>/.claude/
```

개인 컴퓨터에서 모든 프로젝트에 쓰려면 `~/.claude/skills/`에 복사합니다.

```bash
cp -r claude-skills/.claude/skills/* ~/.claude/skills/
```

## 업데이트

원본 저장소의 `skills/` 폴더를 다시 받아 덮어쓰면 됩니다. 수집 시점의 원본 커밋:

| 출처 | 커밋 |
|---|---|
| nutlope/hallmark | `04977e1` |
| DietrichGebert/ponytail | `ebd8654` |
| pbakaus/impeccable | `f455038` (v4.13.1) |
| vercel-labs/agent-skills | `5a37a63` |
| microsoft/playwright-cli | `57a222a` |
| GoogleChrome/modern-web-guidance | `583b65a` |

## 참고

- 스킬 내용은 원본 그대로이며 수정하지 않았습니다. 원본 라이선스는 `licenses/`에 있습니다.
- Hallmark의 `scripts/install.mjs`, `scripts/install-hook.mjs`는 `settings.json`에 훅을 추가하는 설치 스크립트입니다. 이 저장소에서는 실행하지 않았습니다.
