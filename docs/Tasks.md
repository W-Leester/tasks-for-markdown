# Tasks for Markdown — 개발 체크리스트

- 문서 버전: 1.0
- 작성일: 2026-09-21
- 근거: [requirements.md](requirements.md) v0.3 · [design.md](design.md) v0.2
- 이 파일은 표준 `- [ ]` 체크리스트로 작성되어 있어서, M1이 끝나면 **이 확장 자체로 인덱싱·토글할 수 있다**(dogfooding). 그 전까지는 손으로 `[x]`를 채운다.

## 사용법

| 표기 | 의미 |
|---|---|
| `- [ ]` / `- [x]` / `- [/]` / `- [-]` | 대기 / 완료 / 진행 중 / 취소(범위 제외) |
| `FR-1.3`, `NFR-4` | requirements.md의 요구사항 번호 |
| `D§5.2` | design.md의 절 번호 |
| `D-1` … `D-5` | design.md 15장의 열린 설계 이슈 |
| **DoD** | Definition of Done — 그 단계가 "끝났다"고 말할 수 있는 조건 |
| ⚠ | 다른 항목에 막혀 있거나 먼저 결정이 필요한 항목 |

작업 순서 원칙:
1. 마일스톤은 M0 → M8 순서로 진행한다. 다음 마일스톤을 시작하기 전에 현재 DoD를 모두 만족해야 한다.
2. 각 마일스톤 안에서는 `core/` → `index/`·`services/` → UI 순으로 진행한다 (아래 계층이 위 계층의 전제).
3. 항목을 완료할 때는 관련 테스트가 함께 있어야 한다. "테스트" 항목이 별도로 없으면 해당 항목 안에 포함된 것으로 본다.

## 진행 현황

| 단계 | 내용 | 상태 | 비고 |
|---|---|---|---|
| M0 | 기반: 스캐폴딩 + 코어 태스크 모델·파서·직렬화 | ✅ 완료 | 2026-09-21 · 175 tests |
| M1 | 최소 사용 가능: 인덱스 + 토글 + 사이드바 트리 + 상태바 | ✅ 완료 | 2026-09-21 · unit 228 / integration 12 |
| M2 | 에디터 보조 UI: Decoration·CodeLens·Hover·자동완성·진단·QuickPick | ✅ 완료 | 2026-09-21 · unit 320 / integration 20 |
| M3 | 반복·커스텀 상태·의존성·긴급도 | ✅ 완료 | 2026-09-21 · unit 369 / integration 24 |
| M4 | 쿼리 엔진 + 저장된 쿼리 + 빠른 검색 (쿼리 빌더 → M6.4) | ✅ 완료 | 2026-09-21 · unit 437 / integration 26 |
| M5 | 마크다운 미리보기 연동 (렌더 전용 — D-1) | ✅ 완료 | 2026-09-21 · unit 445 / integration 27 |
| M6 | 웹뷰: 편집 모달 + 칸반 + 쿼리 빌더 | ✅ 완료 | 2026-09-21 · unit 447 / integration 31 |
| M7 | 추가 기능: 알림·아카이브·통계·캘린더·업데이트 확인 | ✅ 완료 | 2026-09-21 · unit 462 / integration 34 |
| M8 | 마감: i18n·성능·접근성·문서·패키징·게시 | ✅ 완료(1.0.0 공개 2026-10-02) | Marketplace·Open VSX·npm 공개, 수동 점검 |
| M9 | 공개 API: 확장 API·명령·npm/CLI·MCP·URI | ✅ M9.1–9.5 완료(npm 1.0.0~ 공개) · M9.7은 M23(1.1.0) · M9.6 편집기 위임(선택)만 남음 | docs/api-plan.md v0.2, docs/api.md |
| M10 | 렌더 보기 고도화: 기본 편집기 대체, 정렬·보기 툴바 | ✅ 완료(1.4.0) | history-internal.md 2부 2.14 |
| M11 | 쿼리 결과 트리 표시 | ✅ 완료(1.6.0) | 이 문서 M11, design.md 7.10 |
| M12 | 대화상자 필드 순서·더보기, 렌더 보기 열 배치 | ✅ 완료(1.7.0) | 이 문서 M12, design.md 7.11 |
| M13 | 태스크 메모(하위 글머리표): 렌더 보기 추가·표시·대화상자 | ✅ 완료(1.8.0) | 이 문서 M13, design.md 7.12 |
| M14 | 렌더 보기 열 숨기기(툴바 `열 ▾`) | ✅ 완료(1.9.0) | 이 문서 M14, design.md 7.13 |
| M15 | 열 제목 줄(쿼리 결과·본문), 툴바와 같은 전역 열 숨기기 | ✅ 완료(1.11.0; 1.10.0은 블록별) | 이 문서 M15, design.md 7.14 |
| M16 | 렌더 보기 열 너비 조절(제목 줄 경계 끌기) | ✅ 완료(1.12.0) | 이 문서 M16, design.md 7.15 |
| M17 | 외부 연동 보강(독립 타입, 메모·기능 확인·상태 알림·isBlocking, CLI·MCP), 출처 표시 | ✅ 완료(1.13.0) | 이 문서 M17, release.md |
| M18 | 마켓플레이스 정식 공개 준비(1.0.0 재시작, 저장소 공개, 영어 README, npm) | ✅ 준비 완료(1.0.0) — 계정·공개·태그는 사용자(release.md "첫 공개 순서") | 이 문서 M18, release.md |
| M19 | 칸반 격자 배치(창 폭에 맞춰 2×2 등으로 균형 배치) | ✅ 완료(1.0.0에 포함) | 이 문서 M19 |
| M20 | 마켓 업로드 거절 대응: 원인은 검색어 — 통과한 검색어로 교체 | ✅ 해결(2026-10-02 재업로드 성공) | 이 문서 M20 |
| M21 | 확장 안에서 AI 연결 제공(VS Code·Cursor MCP 자동 등록, 터미널 명령, AI 연결 명령, 시작 안내) | ✅ 완료(1.1.0 공개 2026-10-08) · 원격·Windows 확인은 배포 후 | 이 문서 M21, design.md 7.16 |
| M22 | README 개편: 강점(AI·API) 강조, 움직이는 예시 GIF, 사이트 연결 | ✅ 1.0.1(2026-10-05) | 이 문서 M22 |
| M24 | 렌더 보기 열 제목 항상 표시, 끈 경계만 움직이는 너비 조절, 더블클릭 자동 맞춤 | ✅ 완료(1.1.1, 2026-10-12) | 이 문서 M24, design.md 7.14·7.15 |
| M40 | 라이브 미리보기 시험판(M28 2번, CodeMirror 6) — 블록을 고르지 않고 어디서나 쓰고 지우기 | 시험판 개발 중(브랜치 `m40-live-preview`) | 이 문서 M40 |
| M39 | 렌더 보기에서 블록(문단·제목·목록·표·코드)을 클릭해 바로 쓰기 — M28 1번 + 인용문 칸 키·되돌리기·찾기·목차 링크 | 개발 중(1.1.9) | 이 문서 M39 |
| M38 | 렌더 보기에서 인용문을 클릭해 바로 쓰기 + 저장된 쿼리 제외 버그 | 완료(1.1.8, 10-31 게시) | 이 문서 M38 |
| M37 | README 위쪽에 "단축키"(체크박스·완료·만들기·렌더 보기) 절과 GIF 네 개 — 문서만 바뀐 1.1.7 | ✅ 완료(1.1.7, 2026-10-29) | 이 문서 M37 |
| M36 | 줄 버튼 켜고 끄기를 TASKS 제목 줄에서, 기본은 꺼짐 | ✅ 완료(1.1.6, 2026-10-29) | 이 문서 M36 |
| M35 | 단축키 바꾸기: 체크박스 `Cmd/Ctrl+Shift+C`, 완료 `Option/Alt+C`, 만들기 `Option/Alt+Shift+C`, 렌더 보기 `Cmd/Ctrl+Shift+R` | ✅ 완료(1.1.6, 2026-10-29) | 이 문서 M35 |
| M34 | 렌더 보기가 다른 마크다운 확장(머메이드 등)의 미리보기 기능을 빌려 씀 | ✅ 완료(1.1.6, 2026-10-29) | 이 문서 M34 |
| M33 | 만든 날짜(➕)를 빠짐없이: 체크박스 만들기·렌더 보기 Enter, 에디터 안 AI(MCP)가 편집기 설정을 따름 | ✅ 완료(1.1.5 공개 2026-10-20) | 이 문서 M33 |
| M32 | 태스크 아래에 넣기(API·CLI·MCP): 메모·하위 항목을 건너뛰고 같은 깊이 또는 하위 태스크로 | ✅ 완료(1.1.5, 2026-10-19) | 이 문서 M32 |
| M31 | 태스크 버튼의 선택창을 그 줄에 드롭다운으로(자동완성 목록) | ✅ 완료(1.1.5, 2026-10-19) | 이 문서 M31 |
| M30 | 태스크 줄 버튼(완료·우선순위·마감·편집)을 줄 끝에(인레이 힌트), 위는 설정으로 | ✅ 완료(1.1.5, 2026-10-19) | 이 문서 M30 |
| M29 | 원래 기능을 가로채지 않게(빠른 검색 키 범위, 태스크 없는 폴더에선 조용히, 자동완성은 키워드 글자에서) | ✅ 완료(1.1.5, 2026-10-19) | 이 문서 M29 |
| M27 | 렌더 보기에서 새 태스크 줄 넣기(Enter, ＋) | ✅ 완료(1.1.5, 2026-10-19) | 이 문서 M27 |
| M28 | 렌더 보기 전체 편집 — 조사(10-31): 세 갈래 중 1번(블록 단위)을 골라 M39로, 2(라이브 미리보기)·3(완전 WYSIWYG)은 보류 | 조사 끝, 보류 | 이 문서 M28 |
| M26 | 체크박스 토글 `Ctrl+Shift+Space`, 편집 창 날짜 선택 아이콘 수정 | ✅ 완료(1.1.4, 2026-10-16) | 이 문서 M26 |
| M25 | `tasksmd` 설치 한 번에: 통합 터미널 PATH(환경 변수 컬렉션), Windows 사용자 Path 자동 | ✅ 완료(1.1.3, 2026-10-15; Windows 확인됨) | 이 문서 M25, design.md 7.16 |
| M23 | 태스크 링크(URI): `vscode://…/open`, `/query`, 링크 복사 명령 (M9.7) | ✅ 완료(1.1.0 공개 2026-10-08) | 이 문서 M23, design.md 7.17 |

---

## M0. 기반 — 스캐폴딩 + 코어 태스크 모델

**목표**: `vscode`에 의존하지 않는 `core/task`가 Obsidian Tasks 문법의 한 줄을 정확히 읽고 쓸 수 있다.
**참조**: FR-1.1 ~ FR-1.9, D§3.2, D§4, D§4.1, NFR-7, NFR-8

**DoD**
- `pnpm install && pnpm typecheck && pnpm lint && pnpm test && pnpm build` 가 모두 성공한다.
- F5로 Extension Development Host가 뜨고 "Tasks: Reindex all tasks" 명령이 팔레트에 보인다(동작은 M1).
- 이모지/Dataview 포맷의 픽스처 100줄 이상에 대해 파싱 → 직렬화 라운드트립 테스트가 통과한다.
- Obsidian Tasks 저장소의 파서 테스트 케이스를 이식한 테스트가 통과한다.

### M0.1 프로젝트 스캐폴딩
- [x] `package.json` — 이름/퍼블리셔(`hastycapybara.tasks-for-markdown`)/engines/activationEvents/scripts ✅ 2026-11-02
- [x] `tsconfig.json` (strict, noUncheckedIndexedAccess), `esbuild.config.mjs`, `vitest.config.ts`, `eslint.config.mjs`, `.prettierrc`
- [x] `.vscodeignore`, `.gitignore`, `.vscode/launch.json`, `.vscode/tasks.json`
- [x] `LICENSE`(MIT), `NOTICE.md`(Obsidian Tasks 고지), `CHANGELOG.md`, `README.md`
- [x] `package.nls.json` / `package.nls.ko.json` 스텁
- [x] `pnpm install` 실행 후 `pnpm-lock.yaml` 커밋
- [x] `src/extension.ts` 최소 구현 — `activate()`에서 `tasksmd.reindex` 명령 등록(로그만), `deactivate()`
- [x] `pnpm build` 로 `dist/extension.js` 생성 확인, F5로 확장 호스트 실행 확인
- [x] ESLint에 `no-restricted-imports` 규칙 추가 — `src/core/**` 에서 `vscode` import 금지 (D§3.1 의존성 규칙)
- [x] `l10n/bundle.l10n.json`, `l10n/bundle.l10n.ko.json` 빈 파일 생성 + `package.json`의 `l10n` 경로 확인
- [x] GitHub Actions `ci.yml` — push/PR마다 `pnpm typecheck && pnpm lint && pnpm test && pnpm build` (D§13)
- [x] `tests/fixtures/` 디렉토리 구조 정의 (`parser/*.md`, `workspace/**` )

### M0.2 코어 모델 (`src/core/task/`)
- [x] `StatusType` enum — `TODO | IN_PROGRESS | ON_HOLD | DONE | CANCELLED | NON_TASK`
- [x] `Status` — `symbol`, `name`, `nextSymbol`, `type`; `isCompleted()`(DONE 또는 CANCELLED) (FR-1.15)
- [x] `StatusRegistry` — 기본 4종(`[ ]`, `[x]`, `[/]`, `[-]`) 등록, `bySymbol()`, `next()`, 미등록 심볼은 TODO 타입 임시 상태로 반환
- [x] `Priority` enum + 이모지 매핑(🔺 ⏫ 🔼 없음 🔽 ⏬) + Dataview 이름 매핑(`highest…lowest`) + 정렬용 숫자
- [x] `DateField` — `{ raw: string; valid: boolean; date?: Dayjs }`; `YYYY-MM-DD` 엄격 파싱, `2026-13-40` 같은 값은 `valid:false`로 보존 (FR-3.17 진단 근거)
- [x] `TaskLocation` — `path`, `line`, `heading`, `frontmatterTags`, `depth`
- [x] `Task` 불변 클래스 — D§4 필드 전부, `with(...)`/`TaskBuilder`로 복제-수정, `isDone`, `happens()`(start/scheduled/due 중 가장 이른 값)
- [x] `Recurrence`, `OnCompletion`, `id`, `dependsOn`은 **문자열 그대로 보존**하는 자리만 만든다(해석은 M3)
- [x] 태그 추출 — `#tag`, 중첩 `#a/b`, 설명 안 어디든; URL 안의 `#`은 제외

### M0.3 파서 (`TaskParser`, `formats/emoji.ts`, `formats/dataview.ts`)
- [x] 태스크 줄 인식 정규식 — 마커 `-`, `*`, `+`, `1.`, `1)` + `[x]`(대괄호 안 정확히 1글자) (FR-1.1)
- [x] 들여쓰기·마커·심볼·본문 분리, `indentation`/`listMarker` 보존 (D§4.1)
- [x] 이모지 필드 정규식 — ➕ 🛫 ⏳(⌛ 허용) 📅 ✅ ❌ 🔁 🆔 ⛔ 🏁 + 우선순위 6종 (FR-1.2 표)
- [x] Dataview 필드 정규식 — `[key:: value]` 와 `(key:: value)` 둘 다, 키 11종 (FR-1.8)
- [x] **줄 끝에서부터** 필드를 반복해서 벗겨내는 루프 — 순서 무관, 한 줄에 두 포맷 혼합 허용 (FR-1.6, FR-1.8)
- [x] 블록 링크 `^abc123`을 가장 먼저 분리해 `blockLink`로 보존 (FR-1.7)
- [x] 남은 앞부분을 `description`으로, 마크다운(링크·굵게·인라인 코드) 그대로 보존 (FR-1.7)
- [x] 글로벌 필터 옵션 — 설정 시 해당 문자열이 없는 줄은 `null` 반환 (FR-1.4). 표시용 제거는 렌더링 층에서 처리(파일 라운드트립 보존)
- [x] `originalMarkdown` 보존 (stale 검사용, NFR-3)
- [x] 잘못된 날짜·알 수 없는 우선순위 등은 예외가 아니라 필드에 표시(`valid:false`)하고 파싱은 계속한다

### M0.4 직렬화 (`TaskSerializer`)
- [x] 이모지 포맷 — 고정 순서(Obsidian 동일): description → 🆔 → ⛔ → priority → 🔁 → 🏁 → ➕ → 🛫 → ⏳ → 📅 → ❌ → ✅ → blockLink (FR-1.6)
- [x] Dataview 포맷 — 같은 순서, 항상 `[]` 사용 (FR-1.9); 우선순위 `none`은 생략
- [x] 들여쓰기·마커·심볼 그대로 재현; 필드 사이 공백 1개; 원본에 없던 필드는 쓰지 않음
- [x] `format` 인자로 포맷 선택 (설정 `taskFormat`은 M1에서 연결)

### M0.5 테스트
- [x] 라운드트립: 이모지 픽스처 → parse → serialize → 원문과 동일 (정규화된 순서인 줄만)
- [x] 순서 무관: 필드 순서를 섞은 입력 → 같은 Task 객체
- [x] 혼합 포맷: `📅 2026-09-25 [priority:: high]` 한 줄
- [x] 비태스크 줄: `- [ ]` 없는 줄, `- [xx]`, `[ ]`만 있는 줄, 코드블록 안 줄(M1 FileParser에서 재검증)
- [x] 엣지: 설명이 비어 있는 태스크, 이모지 뒤 날짜 없음, 날짜 뒤 텍스트, 탭 들여쓰기, CRLF
- [x] Obsidian Tasks `tests/TaskSerializer/*.test.ts`, `tests/Task/*.test.ts` 케이스 이식 (NFR-7) — 이식한 파일 상단에 출처 주석
- [x] `tests/fixtures/parser/emoji.md`, `dataview.md`, `not-tasks.md` 작성 (mixed/edge 케이스는 `TaskParser.test.ts`·`obsidian-port.test.ts`에 인라인)

---

## M1. 최소 사용 가능 — 인덱스 + 토글 + 사이드바

**목표**: 워크스페이스의 모든 태스크가 사이드바에 보이고, 체크박스를 누르면 원본 파일이 바뀐다.
**참조**: FR-1.3 ~ FR-1.5, FR-1.18, FR-2.*, FR-5.1 ~ FR-5.4, FR-8.1, NFR-3, D§5.1, D§5.2, D§6.2, D§7.1

**DoD**
- 픽스처 워크스페이스(파일 50개, 태스크 500개)를 열면 3초 안에 사이드바 "미완료 전체"에 태스크가 나타난다.
- 사이드바 체크박스 → 원본 줄이 `[x]` + `✅ 오늘`로 바뀌고, `Cmd+Z` 하면 되돌아온다.
- 에디터에서 파일을 편집(저장 전)하면 사이드바가 300ms 안에 갱신된다.
- 외부에서 파일이 바뀐 뒤 stale 상태의 트리 항목을 토글하면 잘못된 줄을 덮어쓰지 않고 경고한다.
- 통합 테스트(`@vscode/test-electron`)가 CI에서 돈다.

### M1.1 설정 (`src/settings/Settings.ts`)
- [x] `package.json` `contributes.configuration` — `taskFormat`, `globalFilter`, `removeGlobalFilterFromDescription`, `include`, `exclude`, `respectGitignore`, `maxFileSizeKB`, `setCreatedDate`, `setDoneDate`, `setCancelledDate` (FR-9 표)
- [x] 타입 안전 접근 객체 `settings.get('taskFormat')` + `onDidChange(keys, cb)` (D§3.2)
- [x] 설명 문자열은 전부 `%key%` → `package.nls*.json`

### M1.2 파일 파서 (`src/core/file/FileParser.ts` — 순수 로직이라 core에 배치)
- [x] 파일 텍스트 → `Task[]`; 코드블록(```` ``` ````, `~~~`), 프론트매터, `<!-- -->` 안의 줄 제외 (FR-1.3)
- [x] 가장 가까운 상위 헤딩 추적 → `location.heading` (FR-1.5)
- [x] 프론트매터 `tags:` 파싱 → `location.frontmatterTags`
- [x] 들여쓰기 깊이로 부모-자식 관계 계산 → `depth`, 부모 줄 번호 (FR-1.2)
- [x] 글로벌 필터 적용 (FR-1.4)
- [x] 테스트: 코드블록 안 `- [ ]` 무시, 헤딩 중첩, 탭/스페이스 혼합 들여쓰기

### M1.3 인덱스 (`src/index/`)
- [x] `TaskIndex` (`src/core/index/`, 순수) — `Map<key, FileEntry>`, `all()`, `byPath()`, `byId()`, `version` 카운터 (D§5.1)
- [x] `WorkspaceScanner` — `workspace.findFiles(include, exclude)`, 멀티 루트, `.gitignore`/`files.exclude` 존중 (FR-2.1)
- [x] 50파일 청크 + `await` 양보, 진행률 콜백 (NFR-2, D§9)
- [x] `maxFileSizeKB` 초과 파일 건너뛰기 + 목록 보관 (FR-2.5)
- [x] `FileWatcher` — `FileSystemWatcher`(create/change/delete) + `onDidChangeTextDocument` 300ms 디바운스; 열린 문서는 `getText()` 우선 (FR-2.2)
- [x] 파일 단위 통째 교체 방식의 증분 갱신 (FR-2.3)
- [x] `IndexEvents` — `{ changed: string[], removed: string[] }` 이벤트 (FR-2.4)
- [x] 수명주기 상태 `Idle → Scanning → Ready → Updating` + 설정 변경(include/exclude/globalFilter) 시 재스캔 (D§6.2)
- [x] 테스트: 픽스처 워크스페이스 인덱싱 결과 수, 파일 생성/삭제, 열린 문서 편집 반영 (통합 테스트 4건)

### M1.4 편집 서비스 (`src/services/TaskEditService.ts`)
- [x] 유일한 쓰기 경로임을 주석/린트로 명시 (D§3.1)
- [x] `replaceLine(path, line, expectedOriginal, newText)` — 현재 줄이 `expectedOriginal`과 다르면 `StaleLineError` (NFR-3)
- [x] `insertLines(path, line, texts, position)` — 반복 태스크용 (M3에서 사용)
- [x] 여러 편집을 하나의 `WorkspaceEdit`로 원자적 적용, `applyEdit()` 결과 검사
- [x] `applyStatusChange(task, newStatus, today)` (core, `statusChange.ts`, 7 tests) — DONE 진입 ✅ 부여 / 이탈 시 제거, CANCELLED 동일(❌), 설정 `setDoneDate`/`setCancelledDate` 존중 (FR-1.18)
- [x] `toggle(task)` — `StatusRegistry.next()` → `applyStatusChange` → `replaceLine` (D§5.2)
- [x] stale 시 사용자 알림 + 해당 파일 재인덱스
- [x] 테스트: 통합 — 토글 후 파일 내용, 다중 선택, 닫힌 파일 저장, stale 감지 (5건; Undo는 수동 체크리스트)

### M1.5 명령어 (`src/commands/`)
- [x] `tasksmd.toggleDone` — 활성 에디터 커서 줄 또는 트리 항목 인자 (FR-8 표)
- [x] 컨텍스트 키 `tasksmd.onTaskLine` — 커서가 태스크 줄일 때 true (`setContext`), 키바인딩 `when` 조건
- [x] 키바인딩 `Cmd/Ctrl+Enter` — `editorTextFocus && editorLangId == markdown && tasksmd.onTaskLine` (Q-13) (→ 2026-10-01 `Ctrl+Shift+Enter`로 변경: Markdown All in One이 `Cmd/Ctrl+Enter`를 먼저 가져감)
- [x] `tasksmd.reindex`, `tasksmd.openSidebar`
- [x] 모든 명령 `category: "Tasks"` + 제목 nls 키 (FR-8.1)

### M1.6 사이드바 트리 (`src/views/TaskTreeProvider.ts`)
- [x] `contributes.viewsContainers.activitybar` — Tasks 아이콘(코디콘 `checklist` 또는 커스텀 SVG) + `views` 등록
- [x] 스마트 뷰 7종: 오늘 / 예정 7일 / 기한 초과 / 진행 중 / 차단됨(⛔ 기반, 이미 동작) / 미완료 전체 / 완료 30일 (FR-5.1) — `core/views/smartViews.ts`, M4 전까지 하드코딩 필터 (12 tests)
- [x] 각 스마트 뷰 카운트 뱃지(`description`)
- [x] 그룹 전환: 파일별 / 마감일별 / 우선순위별 / 태그별 / 헤딩별 / 상태별 — 뷰 타이틀 메뉴 (FR-5.2)
- [x] `TreeItemCheckboxState` 체크박스 → `toggleDone` (FR-5.3)
- [x] 항목 클릭 → 해당 파일·줄로 이동(`showTextDocument` + `revealRange`)
- [x] 컨텍스트 메뉴: 완료 / 취소 / 다시 열기 / 원본 열기 (`markDone`·`markCancelled`·`reopen` 명령; 우선순위·날짜·편집·삭제는 M2/M6에서 추가) (FR-5.3)
- [x] 필터 입력(뷰 타이틀 액션 → `InputBox`) 설명 텍스트 검색 (FR-5.4)
- [x] `IndexEvents` 구독 → 200ms 디바운스 refresh (D§5.1)
- [x] 그룹 노드 lazy `getChildren`, 5,000개 초과 시 "더 보기" 노드 (D§9)
- [x] 마지막 선택 스마트 뷰·그룹 기준을 `workspaceState`에 저장 (D§8)

### M1.7 상태바 (`src/views/StatusBar.ts`)
- [x] `$(checklist) 미완료 N · 오늘 M · 초과 K`, 클릭 → 사이드바 (FR-2.6)
- [x] 스캔 중 `$(sync~spin) Tasks: 1,234/5,000` 진행률 (D§6.2)
- [x] 건너뛴 대용량 파일 있으면 경고 아이콘 + 툴팁 목록 (FR-2.5)

### M1.8 테스트 인프라
- [x] `@vscode/test-electron` 설정, `tests/integration/` 러너, 픽스처 워크스페이스 `tests/fixtures/workspace/`
- [x] CI에 통합 테스트 잡 추가 (xvfb, Linux)
- [x] 이 문서(`docs/Tasks.md`)를 픽스처에 복사해 인덱싱 스모크 테스트에 사용

---

## M2. 에디터 보조 UI

**목표**: 문법을 외우지 않아도 에디터 안에서 태스크를 만들고 고칠 수 있다.
**참조**: FR-3.*, FR-8.2, D§7.2, D§7.7

**DoD**
- 태스크 줄에 커서를 두면 CodeLens(완료·우선순위·날짜·편집)가 뜨고 각 항목이 동작한다.
- `due` 타이핑 → 📅 + 날짜 후보가 자동완성으로 뜨고 선택하면 절대 날짜로 삽입된다.
- 기한 초과 줄은 배경색, 줄 끝에 "N일 지남"이 표시된다.
- `📅 2026-13-40` 은 Problems 패널에 경고로 뜬다.

### M2.1 날짜 코어 (`src/core/dates/`)
- [x] `Clock` 인터페이스(`now()`) — 모든 날짜 로직에 주입, 테스트에서 고정 (D§12)
- [x] `DateParser` — `today`, `tomorrow`, `yesterday`, `next monday`, `last friday`, `in 3 days`, `next week`, `6 oct`, `2026-09-25`; 라이브러리 결정: **자체 구현** (chrono-node 미사용 — 번들·결정성; 영어 + 한국어 기본형 지원)
- [x] `DateRange` — `this|last|next week|month|quarter|year`, `YYYY-Www`, `YYYY-MM`, `YYYY-Qn`, `YYYY`, `<date> <date>`; 주 시작 월요일 (Q-16)
- [x] `Relative` — `{ key: 'daysLeft' | 'daysOver' | 'today' | 'tomorrow' …, n }` 반환 (i18n은 렌더링 층) (D§11)
- [x] 테스트: 고정 `today`로 표 기반 케이스 50개 이상

### M2.2 Decoration (`src/editor/TaskDecorations.ts`)
- [x] 줄 끝 가상 텍스트 — 상대 날짜(`📅 3일 남음`), 기한 초과(`⚠ 2일 지남`), 반복 요약, 차단(M3) (FR-3.1)
- [x] 기한 초과 줄 배경/텍스트 색, 오늘 마감 별도 색 — `ThemeColor` 사용 (FR-3.2, D§7.7)
- [x] DONE/CANCELLED 취소선 또는 흐리게 (FR-3.3)
- [x] 거터 상태 아이콘 (FR-3.4)
- [x] 필드 부분(이모지+값) 옅은 색 — `display:none` 해킹 금지 (FR-3.5)
- [x] `visibleRanges` ±50줄만 계산, 100ms 디바운스, 활성 에디터 변경·인덱스 이벤트에 반응 (FR-3.6)
- [x] 설정 `decorations.relativeDates`, `decorations.overdueHighlight`, `decorations.strikeDone`, `decorations.gutterIcons`, `decorations.dimFields`
- [x] `contributes.colors` — `tasksmd.overdueBackground`, `tasksmd.dueTodayForeground` 등 커스텀 색 토큰

### M2.3 CodeLens (`src/editor/TaskCodeLensProvider.ts`)
- [x] 렌즈 항목: `✔ 완료` · `우선순위: 높음 ▾` · `📅 9/25 ▾` · `🔁 매주 ▾`(M3) · `✎ 편집` (FR-3.7)
- [x] 모드 설정 `codeLens.mode: off | cursorLine | all`, 기본 `cursorLine`; 커서 이동 시 `onDidChangeCodeLenses` (FR-3.8)
- [x] 각 렌즈 → 해당 명령(QuickPick 또는 편집 모달; M6 전까지 편집은 QuickPick 순차 입력으로 대체). 렌즈 항목: 완료/다시 열기 · 우선순위 · 📅 마감(+상대) · ⏳ 예정 · 🔁 · 미루기 · 편집

### M2.4 Hover (`src/editor/TaskHoverProvider.ts`)
- [x] 카드: 상태·우선순위·모든 날짜(절대+상대)·반복·의존성 링크·긴급도(M3) (FR-3.9)
- [x] `command:` 링크로 완료/편집/우선순위 변경 — `MarkdownString.isTrusted` (FR-3.10)
- [x] 의존성 링크 클릭 → 해당 태스크 위치로 이동

### M2.5 자동완성 (`src/editor/TaskCompletionProvider.ts`)
- [x] 태스크 줄에서만 활성 (FR-3.11)
- [x] 키워드 제안: due/scheduled/start/created/priority(5종)/every…/id/depends on/on completion (FR-3.12)
- [x] 날짜 이모지 뒤: today/tomorrow/next monday/in 3 days/next week 등 → 절대 날짜로 치환 (FR-3.13)
- [x] `autoSuggest.enabled`, `autoSuggest.minMatch`(0–3), `autoSuggest.maxItems`(3–20) (FR-3.14)
- [x] `taskFormat: dataview`면 `[due:: ]` 형태로 삽입 (FR-3.15)
- [x] 마크다운은 `quickSuggestions`가 기본 off → 스페이스를 트리거 문자로 등록(Obsidian과 유사), `Ctrl+Space`는 항상 동작. 키워드는 뒤쪽 1~3단어로 매칭("every w", "on completion d")

### M2.6 QuickPick (`src/editor/quickpicks/`)
- [x] `StatusPick` — 등록된 상태 목록, 현재 표시
- [x] `PriorityPick` — 6단계
- [x] `DatePick` — 입력란(자연어) + 후보(오늘/내일/이번 주 금요일/다음 주/날짜 없음), 해석 결과를 `detail`에 미리 표시
- [x] `PostponePick` — 내일/+2일/다음 주 월/다음 달 → 마감·예정일 이동 (FR-8 `tasksmd.postpone`)
- [x] 명령: `tasksmd.setStatus`, `setPriority`, `setDueDate`, `setScheduledDate`, `setStartDate`, `postpone`, `createOrEdit`(임시: QuickPick 순차) (FR-3.16)
- [x] 에디터 컨텍스트 메뉴 하위 메뉴 "Tasks" — `tasksmd.onTaskLine`일 때만 (FR-8.2)
- [x] 트리 컨텍스트 메뉴에 우선순위/날짜/미루기/상태/편집 항목 추가 (M1.6 보강)

### M2.7 진단 (`src/editor/TaskDiagnostics.ts`)
- [x] `DiagnosticCollection` — 잘못된 날짜, 없는 ID 참조, 날짜 없는 반복, 파싱 불가 반복, 순환 의존성 (FR-3.17)
- [x] Quick Fix(`CodeActionProvider`): 잘못된 날짜 → 오늘로 / 제거, 없는 의존성 제거, 반복에 오늘 마감 추가 / 반복 제거
- [x] 열린 문서만 대상, 인덱스 이벤트 시 갱신

---

## M3. 반복 · 커스텀 상태 · 의존성 · 긴급도

**목표**: Obsidian Tasks의 핵심 동작(반복 생성, 상태 순환, 차단 관계)이 동일하게 동작한다.
**참조**: FR-1.10 ~ FR-1.23, D§5.3, D§6.1, D-4

**DoD**
- `🔁 every week 📅 2026-09-25` 완료 → 위 줄에 `📅 2026-10-02` 새 태스크가 생기고 원본은 `[x] ✅ 오늘`.
- `when done`, `every month on the last`, `every weekday` 등 반복 케이스 표가 통과한다.
- ITS 프리셋을 불러오면 `[/]`, `[-]`, `[>]` 등이 설정에 들어가고 토글이 프리셋 규칙대로 순환한다.
- `⛔`로 막힌 태스크가 사이드바 "차단됨"에 나타나고, 선행 태스크를 완료하면 사라진다.

### M3.1 반복 엔진 (`src/core/recurrence/`)
- [x] `rrule` 도입 (D-4: 번들 측정은 M3.2 빌드 후 기록); Obsidian `Recurrence.ts`/`Occurrence.ts` 이식, UTC 자정 Date로 시간대 문제 회피, rrule이 무시하는 오타 단어 검출 추가
- [x] `every …` 문법 파서 — day/days/weekday/week on Mon,Fri/2 weeks/month on the 15th/month on the last/month on the last Friday/year/January on the 4th (FR-1.10)
- [x] `when done` 플래그 (FR-1.12)
- [x] `next(referenceDates, today)` — 기준일 due → scheduled → start, 나머지 날짜 상대 간격 유지 (FR-1.11)
- [x] 새 인스턴스 생성 규칙 — `[ ]`, ✅/❌ 제거, ➕ 갱신(설정), 🆔 `keep|new|remove`(기본 keep), ⛔ 복사(기본 true) (FR-1.13)
- [x] `🏁 delete` — 완료 시 원본 삭제 + 새 인스턴스만 삽입 (D§5.3)
- [x] 날짜 없는 반복 태스크 경고 (FR-1.14) — M2.7 진단에 이미 포함
- [x] 테스트: Obsidian Tasks `tests/Recurrence*.test.ts` 이식 + 표 기반 케이스

### M3.2 편집 서비스 확장
- [x] `toggle()`에서 DONE 진입 + 반복 → `insertLines(above|below)` (설정 `recurrence.insertPosition`) — `TaskEditService.toggle` → `replaceLine(…, insert)`
- [x] 설정 `recurrence.insertPosition`, `recurrence.idHandling`, `recurrence.copyDependsOn`, `recurrence.removeScheduledDate`(이름 확정) — `schema.ts` + package.json
- [x] 하나의 `WorkspaceEdit`로 치환+삽입 원자 적용 (`replaceLine`) — Undo 한 번 복구는 헤드리스에서 구동 불가, M8.7 수동 항목으로 이관

### M3.3 커스텀 상태
- [x] 설정 `statuses[]` 스키마 — `{ symbol, name, nextSymbol, type }` (FR-1.16)
- [x] `StatusRegistry`가 설정에서 로드, 변경 시 재로드
- [x] 프리셋 Core / Minimal / ITS / Things — 명령 `tasksmd.loadStatusPreset` (추가 또는 교체) (FR-1.17, Q-7)
- [x] `NON_TASK` 타입 심볼은 스마트 뷰·상태바에서 제외, 인덱스에는 유지(쿼리 `status.type is NON_TASK`로 조회 가능) (FR-1.19)
- [x] 명령 `tasksmd.changeStatusTo` — QuickPick (Obsidian 7.24 동등)
- [x] 타입 전이 기반 날짜 처리 재검증 — `[X]`, `[>]` 등 커스텀 심볼에서도 ✅ 동작 (D§6.1)

### M3.4 의존성
- [x] ID 생성기 — 영숫자 6자, 인덱스 내 중복 회피 (M2.5에서 구현)
- [x] `core/index/dependencies.ts`: `dependencies`/`dependants`/`isBlocked`/`isBlocking`/`findDependencyCycle` — 완료/취소된 선행 태스크는 제외 (FR-1.20, FR-1.21)
- [x] 순환 의존성 감지 (FR-1.22) → 진단
- [x] `DependencyPick` — 설명 텍스트 퍼지 검색, 다중 선택, 선택 시 상대에 🆔 없으면 발급
- [x] 명령 `tasksmd.setDependencies`
- [x] 사이드바 "차단됨" 스마트 뷰 실제 동작, 장식 `⛔ 대기 중(N)`, Hover 링크

### M3.5 긴급도
- [x] Obsidian Tasks `Urgency.ts` 공식 이식 (FR-1.23) — 마감/예정/시작/우선순위 가중치
- [x] Hover와 트리 정렬(기본)에 사용
- [x] 테스트: 원본 테스트 케이스 이식

### M3.6 진단·자동완성 보강
- [x] 진단: 반복 규칙 파싱 실패, 없는 ID 참조, 순환(Error), 날짜 없는 반복 + Quick Fix
- [x] 자동완성: `every` 프리셋, `id` 자동 발급 (M2.5); `depends on` 검색은 `setDependencies` 명령으로
- [x] CodeLens `🔁 매주 ▾` → `RecurrencePick`(프리셋 + 자유 입력 + 유효성)

---

## M4. 쿼리 엔진 + 저장된 쿼리 + 빠른 검색

**목표**: Obsidian Tasks 쿼리 문법이 그대로 동작하고, 사이드바에서 쿼리를 저장·편집·조립할 수 있다.
**참조**: FR-7.*, FR-5.5 ~ FR-5.7, FR-5.12, NFR-4, D§5.4, D§10

**DoD**
- Obsidian Tasks 문서의 필터/정렬/그룹 예시 쿼리들이 파싱 오류 없이 실행된다.
- 잘못된 명령 줄은 줄 번호와 이유가 표시된다.
- `.tasks/queries/이번주.md`를 만들면 사이드바 "저장된 쿼리"에 나타나고, 파일을 고치면 갱신된다.
- 50,000 태스크 벤치마크에서 대표 쿼리 5개가 100ms 이내.
- `filter by function`은 설정 off 또는 신뢰되지 않은 워크스페이스에서 실행되지 않는다.

### M4.1 토크나이저·파서 (`src/core/query/`)
- [x] `Tokenizer` — 줄 분리, `#` 주석, 줄 끝 `\` 연속, 빈 줄 무시 (FR-7.14)
- [x] 플레이스홀더 `{{query.file.path|folder|filename|root}}` 치환 (FR-7.9)
- [x] `Query` — 각 줄을 Instruction 매처 목록에 순서대로 시도, 실패 시 `QueryError { line, text, reason }` 누적 (FR-7.15)
- [x] `explain` 출력 생성 — 각 필터의 사람이 읽는 설명 + 기본 정렬 명시 (FR-7.13); `limit`/`hide|show`/`short mode` 파서 포함

### M4.2 필터 (`filters/`) — 명령어 하나 = 파일 하나
- [x] 상태: `done`, `not done`, `status.type is|is not …`, `status.name includes|does not include`, `status.symbol …` (FR-7.1)
- [x] 날짜 6종 + `happens`: `on|before|after|on or before|on or after <date>`, `in|before|after|in or before|in or after <range>`, `has|no <field> date`, `<field> date is invalid` (FR-7.2)
- [x] 우선순위: `priority is|is above|is below|is not …` (FR-7.3)
- [x] 반복: `is recurring`, `is not recurring`, `recurrence includes|does not include` (FR-7.4)
- [x] 의존성: `is blocked|is not blocked|is blocking|is not blocking|has id|no id|has depends on|no depends on|id includes` (FR-7.5)
- [x] 텍스트: `description|heading|path|folder|filename|root includes|does not include`, `… regex matches|does not match /…/flags` (FR-7.6)
- [x] 태그: `tags include|do not include`, `tag regex …`, `has tags`, `no tags`
- [x] 구조: `exclude sub-items` (FR-7.7)
- [x] 불리언: `AND OR NOT AND NOT OR NOT XOR` + 괄호(중첩), 피연산자는 완전한 필터 (FR-7.8) — 자체 재귀 하강 파서(우선순위 NOT > AND > XOR > OR)
- [x] regex 필터: 컴파일 1회, 길이 제한 + 중첩 수량자 패턴 거부 (Obsidian 8.3 동등)

### M4.3 정렬·그룹·제한·레이아웃
- [x] `sort by <field> [reverse]` 전 필드 + 기본 정렬 status.type → urgency → due → priority → path (FR-7.10)
- [x] `group by <field> [reverse]` 전 필드 + `backlink`, `root`; 다단계 → `GroupNode` 트리 (FR-7.11)
- [x] `limit N`, `limit groups N` (FR-7.12)
- [x] `hide|show <element>` 전 항목, `short mode`, `full mode`, `hide nested backlink` → `Layout` 객체 (FR-7.13) (M4.1에서 구현)
- [x] `QueryResult { root: GroupNode, totalCount, explain, errors }`

### M4.4 JS 함수 (`filter|sort|group by function`)
- [x] 설정 `query.allowFunctions`(기본 false) + `workspace.isTrusted` 둘 다 참일 때만 컴파일 (FR-7.7, NFR-4)
- [x] `new Function('task','query', …)`; `task`는 읽기 전용 프록시 (D§10)
- [x] 쿼리 실행당 누적 시간 상한(2s) 초과 시 함수 비활성 + 경고 (태스크당이 아닌 실행당 예산으로 변경)
- [x] 예외는 해당 태스크만 제외하고 오류 목록에 누적
- [x] `capabilities.untrustedWorkspaces: { supported: 'limited' }` 선언

### M4.5 QueryService · 저장된 쿼리
- [x] `QueryService.run(text, context)` — `(text, indexVersion)` 캐시, 인덱스 이벤트로 무효화 (FR-7.16, FR-7.17)
- [x] 열린 쿼리 결과 자동 재실행 200ms 디바운스
- [x] `SavedQueryStore` — (1) `tasksmd.savedQueries` 설정 (2) `.tasks/queries/*.md`(첫 ` ```tasks ` 블록) 병합, 파일 워처 (FR-5.5)
- [x] `SavedQueryTreeProvider` — 출처 아이콘 구분, 결과(중첩 그룹)를 하위 노드로 펼침, 체크박스·이동·컨텍스트 메뉴, 오류 노드
- [x] 쿼리 편집: 파일 기반은 `.md` 열기, 설정 기반은 settings.json; `explain`은 출력 채널; 오류는 트리에 줄 번호와 함께 (FR-5.7)
- [x] 쿼리 빌더(Webview → M6.4 완료) — 필터 종류 드롭다운 조립 → 텍스트 생성 (FR-5.6); M6 전까지는 텍스트 편집만
- [x] 스마트 뷰 7종을 쿼리 텍스트로 재정의 (`SMART_VIEW_QUERIES`; 하드코딩 필터 제거)

### M4.6 빠른 검색·명령
- [x] `tasksmd.quickSearch` — QuickPick 퍼지 검색, 미완료 전체, 선택 시 이동 / 버튼으로 완료·편집 (FR-5.12), 키 `Cmd/Ctrl+Shift+;`
- [x] `tasksmd.insertQueryBlock` — ` ```tasks ` 스니펫
- [x] `tasksmd.explainQuery` — 커서가 있는 ` ```tasks ` 블록 설명을 출력 채널/알림으로

### M4.7 테스트
- [x] 명령어별 단위 테스트 + `explain` 검증 (tokenizer 4 · skeleton 4 · filters 23 · sort/group 18 · functions 10)
- [x] Obsidian Tasks `tests/Query/**` 케이스 이식 (호환성 회귀 방지) — `tests/core/query/obsidian-compat.test.ts` 224 케이스(due/created/done/cancelled/happens 날짜, 우선순위, 상태, 반복, 설명·태그 정규식, path/folder/filename/heading, id/dependsOn, 불리언 구분자). 이식 중 발견해 고친 차이 3건: `in two weeks` 숫자 단어, `id includes` 대소문자 무시, 불리언 구분자 `[ ]`·`{ }`·`" "`
- [x] 벤치마크 스크립트 — `BENCH=1 pnpm vitest run tests/perf`: 50,000 태스크에서 not done 55ms · group by folder/due 61ms · function filter 98ms (정렬 키 사전 계산으로 780ms→55ms); CI는 완화된 상한만 검사

---

## M5. 마크다운 미리보기 연동

**목표**: VS Code 기본 미리보기가 Obsidian "읽기 모드" 역할을 한다 — 체크박스 클릭, 뱃지, ` ```tasks ` 렌더링.
**참조**: FR-4.*, D§5.5, D-1, D-2

**DoD**
- 미리보기에서 체크박스 클릭 → 원본 줄 토글 → 미리보기 자동 갱신.
- ` ```tasks ` 블록이 그룹 헤딩·카운트·체크박스가 있는 결과 목록으로 렌더링된다.
- 라이트/다크/하이 컨트라스트에서 색이 깨지지 않는다.
- Cursor에서도 동일하게 동작한다(또는 미지원 사항이 문서화되어 있다).

### M5.0 스파이크 (완료 — 결론은 design.md D-1/D-2)
- [x] D-1: 클래식 미리보기 → 확장 채널 실험(`acquireVsCodeApi`, `command:` 링크 클릭) → 둘 다 불가. VS Code 1.138 마크다운 확장 소스 분석: 미리보기는 `revealLine`/`didClick`/`openLink`만 처리, `enableCommandUris` 없음
- [x] D-2: Cursor 3.12.10 = 클래식 미리보기만(`codeBlockEditors`·내장 Markdown Editor 없음) → 렌더 시점 통합이 공통 기준선
- [x] 대안 확정: markdown-it 플러그인(확장 프로세스)에서 태스크 뱃지 + ` ```tasks ` 결과 HTML 생성, 인덱스 변경 시 `markdown.preview.refresh`; 체크박스 표시 전용; 링크 `file.md#L<n>`. 상호작용형은 VS Code 내장 Markdown Editor + `codeBlockEditors`(v1.x)

### M5.1 markdown-it 플러그인 (`src/preview/markdownItPlugin.ts`, 렌더러는 `src/core/render/html.ts`)
- [x] `contributes.markdown.markdownItPlugins: true` + API의 `extendMarkdownIt()` (`PreviewIntegration`)
- [x] 태스크 줄 → `<li class="tfm-task …" data-tfm-line>` + 표시 전용 체크박스 + 필드 뱃지(우선순위 색, 상대 날짜, 기한 초과, 반복, id, 의존성, 태그) (FR-4.2)
- [x] 원본 이모지 표시 옵션 `preview.renderBadges: false` (FR-4.2)
- [x] ~~✎ 편집 아이콘~~ → 결과 항목에 원본 링크 `file.md#L<n>` (FR-4.3, 0.5 변경)
- [x] ` ```tasks ` 블록 → 렌더 시점에 `QueryService` 실행 → 그룹 헤딩·카운트·뱃지·링크·`explain`·오류 HTML (FR-4.4, FR-4.5)
- [x] `hide|show`/`short mode`/`hide task count` 레이아웃 반영
- [x] 완료 태스크 스타일, 기한 초과 색 — `media/preview.css`, `--vscode-*` 변수만 사용 (FR-4.6)

### M5.2 갱신 · 설정
- [x] 인덱스 변경 시 `markdown.preview.refresh` (500ms 디바운스) — 확장→미리보기 push는 불가하므로 재렌더로 대체 (FR-7.17)
- [x] 설정 `preview.enabled`, `preview.renderBadges`
- [x] 서드파티 미리보기 확장 비호환 문서화 (FR-4.7) — requirements 0.5
- [x] 테스트: markdown-it 단위 8건(체크박스·뱃지·중첩·fence·오류·explain·레이아웃), 통합 1건(`extendMarkdownIt` 경유 렌더 + 상대 링크)
- [ ] (v1.x) VS Code 내장 Markdown Editor의 `markdown.codeBlockEditors`로 상호작용형 ` ```tasks ` 렌더러 (Cursor가 해당 버전을 따라잡은 뒤)


---

## M6. 웹뷰 — 편집 모달 + 칸반

**목표**: Obsidian의 편집 모달과 8.4 컬럼 뷰에 해당하는 UI가 있다.
**참조**: FR-6.*, FR-5.8 ~ FR-5.11, D§5.6, D§7.3, D§7.4, D§10, D-3

**DoD**
- `Cmd/Ctrl+Shift+T` → 모달에서 자연어 날짜·반복·의존성을 채우고 Enter → 정규화된 줄로 치환.
- 칸반에서 카드를 "진행 중" 컬럼으로 드래그하면 원본이 `[/]`로 바뀐다.
- 웹뷰가 CSP 위반 없이 로드되고(콘솔 오류 0), 키보드만으로 모달을 조작할 수 있다.

### M6.1 웹뷰 인프라 (`src/webviews/shared/`, `WebviewHost`)
- [x] esbuild 두 번째 엔트리 — Svelte 컴파일, `dist/webviews/<app>.js|css`, watch 모드 (D§13)
- [x] `WebviewHost`(`src/webviewHost/`) — HTML 생성(CSP nonce, `localResourceRoots: dist/webviews`), 메시지 라우팅(query/run, task/toggle·setField(s)·create·open·load, ui/state·notify·close), 인덱스 변경 → `index/changed`, 설정/저장 쿼리 변경 → `state/patch` (D§5.6, D§10)
- [x] `protocol.ts` — discriminated union 메시지 타입, 양쪽에서 import (D§5.6 표)
- [x] `tokens.css` — `--vscode-*` 기반 우선순위/기한 색, editor/와 동일 매핑 (D§7.7)
- [x] `state/init`에 l10n 번들 포함, Svelte `t(key)` (D§11)
- [x] 공통 컴포넌트: `TaskCard`, `DateInput`(자연어 해석 미리보기); 칩은 `tokens.css` 클래스
- [x] `retainContextWhenHidden: false`, UI 상태는 `ui/state`로 `workspaceState`에 저장 (NFR-4)

- [x] 웹뷰 왕복 검증은 편집 모달 통합 테스트로 (`ui/ready` → `state/init` → `task/load` → `task/setFields`)

### M6.2 편집 모달 (`webviews/edit-modal/`)
- [x] 필드 전부: 설명(멀티라인·글로벌 필터 자동), 우선순위, 반복(텍스트+프리셋+호스트 rrule 검증+when done), 시작/예정/마감(자연어+네이티브 피커), 접힌 생성/완료/취소일, 상태, 의존성(검색·다중 선택, id 없는 태스크는 적용 시 자동 발급; 역방향 '막고 있는 태스크'는 표시 전용), 완료 시 동작 (FR-6.1)
- [x] 열기 규칙: 커서가 태스크 줄이면 편집, 아니면 그 위치에 새 태스크; 미리보기·트리·칸반에서 호출 (FR-6.2)
- [x] 적용(Enter/버튼) → `task/setField`·`task/create` → 정규화 줄 치환; Esc 취소 (FR-6.3)
- [x] 액세스 키(Alt+글자), 설정 `editModal.accessKeys`, `editModal.hiddenFields` (FR-6.4)
- [x] 하단 실시간 마크다운 미리보기 줄 (FR-6.5)
- [x] 기존 `createOrEdit` QuickPick 임시 구현 교체, CodeLens ✎·Hover·트리·미리보기 연결
- [x] 키보드 탐색·ARIA·포커스 트랩 점검 (NFR-5) — 칸반 `Alt+←/→` 컬럼 이동 + `aria-live` 안내, `role=group/list`; 캘린더 `role=grid`, roving tabindex, 화살표/Enter; 결과 패널·편집 대화상자 오류 `role=alert`; 렌더 보기 `focus-within` 버튼·aria-label; `.sr-only` 유틸. 포커스 트랩은 패널이 독립 문서라 불필요(Escape로 닫힘)

### M6.3 칸반 / 컬럼 뷰 (`webviews/kanban/`)
- [x] D-3: **네이티브 HTML5 드래그앤드롭** 채택(의존성 없음, 웹뷰에서 안정적) — design.md D-3
- [x] 컬럼 기준: 상태 / 마감 버킷(지남·오늘·이번주·다음주·이후·없음) / 우선순위 / 파일 (FR-5.8)
- [x] 드래그 → `task/setField` 변환 규칙 (상태→status, 버킷→due, 우선순위→priority) (FR-5.9)
- [x] 카드 클릭 → 편집 모달, 더블클릭 → 원본 이동 (FR-5.10)
- [x] 데이터 소스: 저장된 쿼리 선택 (FR-5.11)
- [x] 두 호스트: 사이드바 `WebviewView`(컬럼을 탭으로) + 에디터 패널 `WebviewPanel`(전체 컬럼) — 같은 Svelte 컴포넌트 (Q-12)
- [x] 가상 스크롤(컬럼당 카드 500개 이상) (D§9) — 칸반 컬럼 150장 이상 윈도잉(`windowFor`, 64px 추정 + 6장 오버스캔, 스페이서), 결과 패널·렌더 보기 목록 `content-visibility: auto`. jsdom 테스트: 1,000장 → 60장 미만 렌더
- [x] 명령 `tasksmd.openKanban`, 마지막 컬럼 기준·쿼리를 `workspaceState`에 저장

### M6.4 쿼리 빌더 (`webviews/query-builder/`) — M4.5에서 미뤄둔 항목
- [x] 필터 행 추가/삭제, 종류별 입력 위젯(날짜·우선순위·텍스트·태그), 정렬/그룹/제한 섹션
- [x] 텍스트 ↔ 빌더 양방향 — 지원 문법은 행으로, 그 외(불리언·function 등)는 'raw' 행으로 유지 (`rows.ts`, 2 tests)
- [x] `explain`·일치 수 실시간 표시(호스트 `query/explain`), 저장 → 파일/설정(신규·업데이트), 노트에 ` ```tasks ` 삽입, 저장된 쿼리 트리 '쿼리 빌더에서 열기'

---

## M7. 추가 기능 — 알림 · 아카이브 · 통계 · 캘린더 · 업데이트 확인

**목표**: 요구사항 11-2장의 다섯 기능이 모두 동작한다.
**참조**: FR-10.*, D§7.5, D§7.6, D-5

**DoD**
- 확장 시작 시 "오늘 마감 N / 초과 M" 토스트 + OS 알림이 뜬다(설정 off 가능).
- `Tasks: Archive completed tasks` → 대상 미리보기 → `Archive.md`로 이동, Undo 한 번에 복구.
- 통계 패널에 최근 12주 막대/선 그래프가 그려진다.
- 캘린더 월간/주간에서 드래그로 날짜가 바뀐다.
- `updateCheckUrl`에 더 높은 버전의 `latest.json`을 두면 알림이 뜬다.

### M7.1 알림 (`services/NotificationService.ts`)
- [x] 시작 시 + 매일 `notifications.dailyTime`(기본 09:00) 요약 토스트, "오늘 보기" 버튼 → 사이드바 (FR-10.1, FR-10.2)
- [x] OS 알림 — macOS `osascript`, Windows PowerShell 토스트, Linux `notify-send`; `execFile` 인자 배열, 실패 시 조용히 토스트만 (FR-10.2, D§10, D-5)
- [x] 마감 임박(D-N) 일 1회 묶음 알림, 스누즈(내일/일주일; 묶음 단위) → `globalState` (FR-10.3)
- [x] 설정 `notifications.enabled|os|dailyTime|dueWithinDays` (FR-10.4)
- [x] Workspace Trust 없으면 OS 알림 비활성 (NFR-4)

### M7.2 아카이브 (`core/archive/ArchivePlanner.ts`, `services/ArchiveService.ts`)
- [x] `ArchivePlanner` (core) — 완료/취소 후 N일 지난 태스크 선별, 하위 항목 포함, 아카이브 텍스트 생성 (FR-10.5, FR-10.7)
- [x] 아카이브 파일 형식: `## YYYY-MM-DD` 헤딩 + 원본 링크(`[[파일#헤딩]]` 또는 상대 링크, 설정) + 원문 줄 (FR-10.6)
- [x] 명령 `tasksmd.archiveCompleted` — QuickPick 다중 선택(기본 전체 선택) → 하나의 `WorkspaceEdit`로 여러 파일 삭제 + 아카이브 추가 (FR-10.7, NFR-3)
- [x] 설정 `archive.file`, `archive.afterDays`, `archive.linkStyle`; 자동 실행 없음 (FR-10.8)
- [x] 테스트: planner 단위 5건, 통합 1건(QuickPick 스텁; Undo는 수동 체크리스트)

### M7.3 주간 통계 (`core/stats/WeeklyStats.ts`, `webviews/stats/`)
- [x] `WeeklyStats` (core) — 월요일 시작 12주 버킷: 완료(✅), 신규(➕), 기한 초과, 주말 시점 잔량; 날짜 없는 태스크 수 (FR-10.9, FR-10.10)
- [x] 태그·폴더 필터
- [x] Svelte 차트(외부 차트 라이브러리 없이 SVG 직접 렌더 — 번들 최소화), 요약 타일 4개 (D§7.6)
- [x] 명령 `tasksmd.openStats`

### M7.4 캘린더 (`webviews/calendar/`)
- [x] 월간/주간 전환, 표시 필드 토글(📅 ⏳ 🛫), 주 시작 월요일 (FR-10.11)
- [x] 항목 클릭 → 편집 모달, 더블클릭 → 원본, 드래그 → 해당 날짜 필드 `task/setField` (FR-10.12)
- [x] 빈 칸 더블클릭 → 마감일 채운 새 태스크, 대상 파일 `calendar.newTaskFile` (FR-10.13)
- [x] 데이터 소스 저장된 쿼리 (FR-10.14)
- [x] 명령 `tasksmd.openCalendar`, 마지막 위치 `workspaceState`

### M7.5 업데이트 확인 (`services/UpdateCheckService.ts`)
- [x] `updateCheckUrl`(파일 경로/HTTP) → `latest.json { version, vsix, notes }` 하루 1회 비교, 새 버전이면 토스트 + 경로 열기/복사 (FR-10.15)
- [x] Marketplace 설치본(`extension.packageJSON.__metadata` 또는 설치 소스)에서는 비활성 (FR-10.16)
- [x] 마지막 확인 시각 `globalState`; 신뢰되지 않은 워크스페이스에서는 무시 (NFR-4)

---

## M8. 마감 — i18n · 성능 · 접근성 · 문서 · 패키징 · 게시

**목표**: v1.0을 Marketplace/Open VSX에 게시하고 `.vsix`도 배포한다.
**참조**: NFR-1 ~ NFR-9, D§9, D§11, D§13

**DoD**
- 한국어 로케일에서 명령·설정·UI·상대 날짜가 모두 한국어로 보인다.
- 5,000 파일 / 50,000 태스크 합성 워크스페이스: 초기 스캔 < 5초, 파일 갱신 < 50ms, 쿼리 < 100ms.
- VS Code(mac/win/linux) + Cursor(mac/win)에서 수동 체크리스트 통과.
- `vsce publish`, `ovsx publish`가 CI 태그 푸시로 실행되고 Release에 `.vsix` + `latest.json`이 첨부된다.

### M8.1 국제화 (NFR-6)
- [x] 확장 측 모든 사용자 문자열 `vscode.l10n.t()`, `bundle.l10n.ko.json` 완성 — `tests/l10n-coverage.test.ts`가 소스의 226개 키 전부에 번역이 있는지·플레이스홀더가 맞는지 검사
- [x] `package.nls.ko.json` 완성(명령·설정·뷰 이름) — `tests/settings/schema.test.ts`가 `%key%` 누락 검사
- [x] 웹뷰 `t()` 키 전부 채움 (같은 검사에 포함)
- [x] 상대 날짜 표기 ko/en (`3일 남음` / `in 3 days`), 요일·월 이름
- [-] 설정 `language` — `vscode.l10n`은 VS Code 표시 언어를 따르며 확장별 재정의 API가 없어 제외 (요구사항 표에서 삭제)

### M8.2 성능 (NFR-2, D§9)
- [x] 합성 워크스페이스(5,000 파일/65,000 태스크) — `tests/perf/parse.bench.test.ts`
- [x] 파싱·재인덱스·쿼리 측정 → `docs/perf.md` (265 ms / 0.12 ms / 21~105 ms)
- [x] 병목 튜닝 — 정렬 키 사전 계산, 그룹명 캐시, urgency 할당 제거 (M4.7)
- [x] 메모리 확인 — 65k 태스크 ≈ 60 MB

### M8.3 접근성·안정성 (NFR-3, NFR-5)
- [x] 색상만으로 정보 전달하는 곳 없는지 점검 — 뱃지·칩·장식 모두 이모지/텍스트 병행, 기한 초과는 ⚠ 텍스트
- [ ] 하이 컨트라스트 테마 스크린샷 점검 (에디터 장식, 미리보기, 웹뷰) — 수동(색은 모두 `--vscode-*`/`ThemeColor`, `contributes.colors`에 hc 기본값 정의)
- [x] 웹뷰 키보드 탐색·ARIA — 카드/항목 `role=button tabindex=0` + Enter/Space, 모달 Esc/Enter·label·radiogroup, 칸반 탭 `role=tablist`; Svelte a11y 경고 0
- [ ] Remote SSH / WSL / Codespaces 동작 확인 (NFR-1) — 수동; 코드상 `workspace.fs`·`Uri` 기반이라 원격 호환
- [x] 오류 보고: 출력 채널 "Tasks for Markdown"(활성화 환경 정보 기록) + `tasksmd.showLogs` 명령

### M8.4 Dataview 쓰기 검증 (FR-1.9)
- [x] `taskFormat: dataview`에서 토글·편집·반복·아카이브 전 경로가 `[key:: value]`로 쓰는지 통합 테스트
- [x] 이모지 ↔ Dataview 변환 명령 `tasksmd.convertFormat`(파일 단위, 코드블록 제외)

### M8.5 문서
- [x] `README.md` — 기능 소개, 시작하기, 명령·단축키 표, 설정 표, 미리보기 제한, Obsidian 호환 (스크린샷/GIF는 사용자가 F5로 확인 후 추가)
- [x] `docs/user-guide.md` — 상세 사용법(한국어), FAQ
- [x] `CHANGELOG.md` 1.0.0 정리, `package.json` version 1.0.0
- [x] design.md 열린 이슈 D-1~D-5 결론 기록(각 마일스톤에서 완료), requirements.md 0.5

### M8.6 패키징·게시 (NFR-9, D§13)
- [x] `pnpm package` → `tasks-for-markdown-1.0.0.vsix` (minified, ~370KB, 23파일), `.vscodeignore` 검증
- [x] **(사용자 작업)** Marketplace 퍼블리셔 `HastyCapybara` 생성 — PAT(`VSCE_PAT`)는 Azure 구독이 필요해 쓰지 않고 웹 업로드 — `docs/release.md`
- [x] **(사용자 작업)** Open VSX 네임스페이스 생성/토큰 → Secrets `OVSX_PAT`(소유권 승인 2026-10-03)
- [x] GitHub Actions `release.yml` — 태그 `v*` → 빌드·테스트·패키징·Release 첨부·(시크릿 있으면) 게시
- [x] `latest.json` 생성 스크립트 + `docs/release.md`(사내 배포 절차)
- [ ] **(사용자 결정)** 저장소 public 전환 여부 (Marketplace 게시 시점)

### M8.7 수동 테스트 체크리스트 (릴리스 전)
- [ ] VS Code macOS / Windows / Linux — 설치, 인덱싱, 토글(+`Cmd+Z` undo 복구 — 자동 테스트 불가), CodeLens, 자동완성, 미리보기 클릭, 칸반 DnD, 캘린더 DnD, 알림, 아카이브, 업데이트 확인
- [ ] Cursor macOS / Windows — 위와 동일 (특히 미리보기, 키바인딩 충돌)
- [ ] 라이트/다크/하이 컨트라스트
- [ ] 멀티 루트 워크스페이스, 신뢰되지 않은 워크스페이스
- [ ] Obsidian 볼트 샘플 파일을 열어 파싱 결과가 Obsidian과 같은지 대조 (호환성 확인용, 병행 사용은 범위 밖)

---

## 횡단 관심사 (모든 마일스톤에서 계속)

- [x] 커밋마다 `pnpm typecheck && pnpm lint && pnpm test` 통과 (CI 강제) — `.github/workflows/ci.yml` (+ xvfb 통합 테스트)
- [x] `core/`에 `vscode` import가 없는지 린트로 강제 (M0.1) — `eslint.config.mjs` no-restricted-imports
- [x] (상시 규칙) 새 설정 키는 `package.json` + `schema.ts` + nls(en/ko) + README 설정 표를 같이 갱신 — `tests/settings/schema.test.ts`가 package.json↔schema 불일치를 잡음
- [x] (상시 규칙) 새 명령은 `package.json` + 등록 코드 + nls + README 명령 표를 같이 갱신
- [x] (상시 규칙) Obsidian Tasks에서 이식한 파일에는 출처·라이선스 주석, `NOTICE.md` 유지 (NFR-8)
- [x] (상시 규칙) 마일스톤 종료 시 이 문서의 "진행 현황" 표와 `CHANGELOG.md` 갱신 — 공개 이후는 `CHANGELOG.md`, 공개 전 내부 이력은 `docs/history-internal.md`
- [x] (상시 규칙) 설계 변경이 생기면 design.md와 SVG(`docs/imgs/`) 재생성 — design.md 0.5: 3.2 트리 현행화, 5.6 추가 메시지, 5.7 렌더 보기 시퀀스(`05-7-rendered-view.svg`), 7.8/7.9 목업(`07-8-rendered.svg`, `07-9-query-results.svg`), 7.4/7.5/9/14 보강

## M9. 공개 API (docs/api-plan.md v0.2)

### M9.1 (A1) API 코어 `src/api/`
- [x] `types.ts`: `TasksApi` v1 인터페이스, `TaskRef {path,line,expectedText?}`, `TaskDto` 재사용, `ApiError {code,message,details?}` (코드 7종)
- [x] `TasksApiImpl`: `query.run/explain/get/list/saved`, `edit.create/update/setStatus/toggle/postpone/remove/batch`, `events.onDidChangeTasks/onDidCompleteTask`, `ui.openEdit/openKanban/openCalendar/openQueryResults/reveal` — `createTasksApi(deps, caller)`
- [x] 쓰기 정책: 설정 `tasksmd.api.writePolicy` (`confirm` 기본 | `allow` | `deny`), `tasksmd.api.allowedWriters`(기억된 허용 목록), 첫 쓰기 시 확인 대화상자, 신뢰되지 않은 워크스페이스는 `UNTRUSTED`
- [x] `batch`: 순차 실행, 상한 `tasksmd.api.batchLimit`(200), 첫 실패에서 중단하고 `details.completed/results` 반환 — 단일 WorkspaceEdit 원자성은 줄 번호가 앞선 작업에 따라 바뀌어 v1에서 보류(문서에 명시)
- [x] 호출 로그 `api <caller> <method> <path>:<line>` 출력 채널
- [x] 통합 테스트 `tests/integration/api.test.ts`(getAPI(1)·버전 거부·읽기·생성·수정·상태(반복 다음 회차)·연기·batch·삭제·STALE_LINE·NOT_FOUND·이벤트·deny·명령 표면), 단위 `tests/api-commands.test.ts`(명령 선언 일치)

### M9.2 (A2) 노출과 타입
- [x] `activate()` 반환을 `{ getAPI(version), extendMarkdownIt, __internal }`로 교체(통합 테스트는 `__internal`)
- [x] `dist/api-types/api/types.d.ts` 생성(`tsconfig.api.json`, `pnpm build:api-types`, `package` 스크립트에 포함), `.vsix`에 포함
- [x] `docs/api.md`(한국어) + `docs/api.en.md`(영문): 시작 코드, 메서드 표, 명령 표, 쓰기 정책, 오류 코드, 라이브러리·CLI·MCP, 호환 정책. README 양쪽에 "API와 자동화" 절
- [x] CHANGELOG "API" 절 (1.1.0) — requirements FR-API 표는 D1 때 함께

### M9.3 (B1) 명령 표면
- [x] `tasksmd.api.<ns>.<method>` 명령 17개(`API_COMMANDS`), 인자 1개(JSON), 반환 JSON, 오류는 `{error:{code,message}}`
- [x] `commandPalette` 숨김(`when: false`, `enablement: false`), 선언 일치 단위 테스트(`tests/api-commands.test.ts`) — 생성 스크립트 대신 테스트로 강제
- [x] 통합 테스트: `executeCommand('tasksmd.api.query.run', {query, limit})`, `edit.create` 거부 시 `{error}`

### M9.4 (D1) npm 라이브러리 + CLI
- [x] pnpm workspace: `packages/core`(`src/core`를 `tsc`로 CJS 빌드, 엔트리 `src/core/main.ts`), `packages/cli`(esbuild 단일 파일 `dist/tasksmd.cjs`)
- [x] 폴더 스캐너(`.gitignore`·`tasksmd.exclude`·node_modules·.git), 파일 쓰기 `store.ts`(7-a: 줄 원문 검사 → `STALE_LINE`, 반복 삽입 위치, EOL 보존)
- [x] CLI: `query`, `explain`, `list`, `add`, `done`, `status`, `set`, `postpone`, `remove`, `--json|--md`, `--root`, `--today`, `--expect`, `.vscode/settings.json` 읽기 — `mcp`는 M9.5
- [ ] **(사용자 작업)** 발행: npm 스코프 `hastycapybara` 생성 후 `pnpm --filter … publish --access public` (docs/release.md); 불가 시 `.tgz` 릴리스 첨부
- [x] 테스트: `tests/cli.test.ts` 임시 폴더 픽스처 5건(스캔·출력 형식, 쿼리 오류, add/done(반복)/set/postpone/remove/STALE_LINE/NOT_FOUND, settings.json JSONC, help) + 빌드 산출물 스모크(examples/)

### M9.5 (C1) MCP 서버 (주 대상 Claude Code)
- [x] `tasksmd mcp --root <dir>` stdio 서버(`@modelcontextprotocol/sdk` 1.30, zod), 도구 10개(`tasks_query`, `tasks_explain_query`, `tasks_get`, `tasks_list_saved_queries`, `tasks_create`, `tasks_update`, `tasks_set_status`, `tasks_postpone`, `tasks_remove`, `tasks_syntax_reference`) + 리소스 `tasks://syntax`
- [x] 서버 안내문·도구 설명에 "저장 후 사용"과 `expectedText` 권고(필수는 아님: 에이전트가 방금 조회한 값을 넣도록 유도)
- [x] 등록 문서: docs/api.md 8절(Claude Code `claude mcp add`, Cursor `.cursor/mcp.json`, VS Code `.vscode/mcp.json`), packages/cli/README.md
- [x] 테스트: `tests/mcp.test.ts` 인메모리 전송으로 도구 목록·리소스·조회·저장 쿼리·생성→수정→상태(반복)→연기→삭제·STALE_LINE·NOT_FOUND; 빌드 산출물로 stdio 왕복 스모크(examples/) — Claude Code 실제 시나리오는 사용자 수동 확인(docs/manual-checklist.md 2-8)

### M9.6 (C2, 선택) 편집기 위임 (7-b)
- [ ] 확장이 로컬 소켓을 열고 토큰 파일로 인증, CLI/MCP는 편집기가 떠 있으면 위임

### M9.7 (F1) URI 핸들러
- [x] `vscode://hastycapybara.tasks-for-markdown/open?path=…&line=…`, `/query?text=…` → **M23에서 진행(완료)**

## M10. 렌더 보기 고도화 (1.4.0)

- [x] `tasksmd.renderedAsDefault`: `workbench.editorAssociations["*.md"]` 설정/해제 QuickPick, 첫 렌더 보기에서 1회 제안
- [x] 태스크 없는 노트는 텍스트 편집기로(`rendered.sourceWhenNoTasks`), 명시적 열기는 예외
- [x] 정렬(문서 순·마감일·생성일·우선순위·긴급도)·보기(전체·미완료만·오늘·이번 주·다음 주까지·기한 초과) 툴바 — 화면만, 파일별 기억
- [x] 플러그인 `data-tfm-*` 속성, `view.ts` 단위 테스트, 통합 테스트(기본 편집기 연결 시 태스크 노트는 렌더·없는 노트는 텍스트)
- [x] 문서: user-guide, README, design.md 7.8, history-internal.md 2부 2.14(결정 기록)

## M11. 쿼리 결과 트리 표시 (계획 확정 2026-09-28)

**목표.** 쿼리 결과에서 하위 태스크를 부모 태스크 밑에 들여써 보여 준다. 지금은 모든 결과가 평평한 목록이라 "여행 계획 세우기"의 하위인 "항공권 검색"이 따로 떨어져 나온다.

**규칙** (Obsidian Tasks의 `show tree`를 따름):
- 같은 그룹 안에서, 부모 태스크(같은 파일, 바로 위 목록 항목이 태스크인 경우)가 결과에 있으면 자식은 최상위가 아니라 부모 밑에 들어간다. 최상위 순서는 정렬 결과 그대로, 자식은 파일 순서.
- 결과에 든 태스크의 **자식은 필터와 무관하게 함께 보인다**(맥락 표시). 필터에 맞지 않는 자식은 흐리게 그린다. 개수(`N of M tasks`)와 `limit`은 필터에 맞은 태스크만 센다.
- 부모가 결과에 없고 자식만 맞으면 자식이 최상위에 나온다(백링크로 위치 확인).
- 부모가 태스크가 아닌 일반 글머리표이면 트리로 잇지 않는다(인덱스는 태스크 줄만 보관).
- 기본값: 설정 `tasksmd.query.showTree`(기본 켜짐). 쿼리마다 `show tree` / `hide tree`로 덮어쓴다. Obsidian은 기본 꺼짐이라 Obsidian에서 같은 블록을 보면 평평하게 나온다(결과 집합은 동일).
- 트리 안의 자식은 부모와 파일이 같으므로 백링크를 생략한다.

**적용 화면.** 렌더 보기의 쿼리 블록, VS Code 클래식 미리보기, 쿼리 결과 패널. 사이드바 트리 뷰·칸반·캘린더는 대상 아님(칸반·캘린더는 평평한 목록이 맞음, 사이드바는 후속 검토).

**구현.**
- [x] `src/core/query/tree.ts`: `buildTaskTree(tasks, index, { includeContext })` → `TreeNode { task, matched, children }[]`
- [x] `Query.run`: 트리가 켜졌으면 각 그룹 노드에 `tree` 부착. `QueryContext.showTree`(설정 기본값), `layout.tree`(`show/hide tree`의 명시값, 없으면 null)
- [x] HTML 렌더(`renderQueryResult`): 트리면 `ul.tfm-list > li > ul` 중첩, 맥락 자식은 `.tfm-context`로 흐리게, 자식 백링크 생략
- [x] DTO: `GroupDto.tree?: TreeDto[]`(`{ task, matched, children }`), `TaskDto.parentLine`, `TaskDto.depth` 추가(추가만이라 API v1 호환)
- [x] 쿼리 결과 패널(Svelte): `tree`가 있으면 들여쓴 카드로
- [x] 설정 `tasksmd.query.showTree`, CLI·MCP도 같은 기본값(`.vscode/settings.json` 읽기)
- [x] 테스트: 트리 구성(부모·자식·손자, 부모 없는 자식, 글머리표 부모, 맥락 자식, limit), HTML 중첩, 패널 컴포넌트, 통합 1건
- [x] 문서: user-guide 4장, README 설정 표, api.md(DTO 필드), CHANGELOG

## M12. 필드 우선순위에 맞춘 대화상자와 렌더 보기 열 배치 (계획 확정 2026-09-29)

**배경.** 필드 중요도를 1~12위로 매긴 결과(설명·마감·상태 > 우선순위·태그·반복 > 예정·시작·의존/ID > 생성·완료 시 동작·완료/취소일)에 맞춰, 자주 쓰는 것은 앞에 두고 드문 것은 접는다.

### 만들기/편집 대화상자
- 기본으로 보이는 순서: **상태 → 설명 → 우선순위 → 마감일 → 태그 → 반복**.
- **"더보기"**(접힘): 예정일 ⏳, 시작일 🛫, 의존 ⛔(ID는 자동), 생성일 ➕, 완료 시 동작 🏁. 편집하는 태스크에 이 중 값이 하나라도 있으면 처음부터 펼쳐서 보여 준다(값이 숨어 있지 않게).
- **완료일 ✅ / 취소일 ❌**: 기존 태스크를 **편집할 때만** "더보기" 안에 나온다. 새로 만들 때는 없음(완료·취소 시 자동 기록되므로).
- **태그 칸(신설)**: 설명 **끝에 붙은** 태그(`… #업무 #프로젝트A`)를 떼어 이 칸에 보여 주고, 적용할 때 설명 끝에 다시 붙인다. 문장 중간의 태그는 설명에 그대로 둔다(글을 바꾸지 않기 위해). 입력은 공백 구분, `#` 생략 가능.
- `tasksmd.editModal.hiddenFields`는 그대로 동작(새 값 `tags` 추가).

### 렌더 보기 열 배치 (`tasksmd.rendered.fieldsAlign: "columns"`, 새 기본값)
| 열 | 내용 | 폭 |
|---|---|---|
| 1 | 상태(체크박스) | 고정 |
| 2 | 설명 + 우선순위 아이콘 + 태그 (쿼리 결과 행은 그 뒤에 백링크) | 남는 폭 전부 |
| 3 | 마감일 📅 (지나면 붉게) | 고정 |
| 4 | 작성일 ➕ (흐리게) | 고정 |
| 5 | 나머지 필드 전부(🔁 ⏳ 🛫 ⛔ 🆔 🏁 ✅ ❌), 작게 | 고정, 넘치면 줄바꿈 |

(2026-09-29 수정 이력: 4열 태그·5열 반복 → 태그를 2열로, 작성일 열 신설 → 반복도 나머지 열로 합쳐 5열 구성. 모두 사용자 요청. "빈 칸이면 다음 열을 당기기"는 위아래 정렬이 깨져 채택하지 않음)
- 열 모드에서는 쿼리 결과 행도 원문식(날짜만, 상대 날짜는 툴팁)으로 표시해 칸 안에 들어가게 한다.
- 줄마다 같은 열 폭을 쓰는 CSS 그리드라서 위아래 줄의 날짜·태그·반복이 세로로 정렬된다. 설명 열만 늘고 줄어들어, 하위 태스크(들여쓰기)도 오른쪽 열은 같은 위치에 선다.
- 열 모드에서 태그는 설명 글 속에서 빼 설명·우선순위 뒤에 모아 보여 준다(**표시만**, 파일은 그대로).
- 빈 칸도 자리를 차지해 열이 흐트러지지 않는다. 각 칸에 툴팁(마감일/태그/반복).
- 창이 좁으면(약 640px 미만) 열을 접고 기존 "오른쪽 정렬" 배치로 돌아간다.
- 본문 태스크 줄과 쿼리 결과 행 모두 적용. 클래식 미리보기(`Cmd+K V`)는 대상 아님.
- 기존 값 `right`(오른쪽 정렬), `inline`(원문처럼)은 그대로 선택 가능.

### 할 일
- [x] 대화상자: 순서 변경, "더보기" 접기(값 있으면 자동 펼침), 완료·취소일은 편집 시에만, 태그 칸(끝 태그 추출·재부착), 컴포넌트 테스트
- [x] 코어 렌더: `renderColumns(task, o)` → 우선순위·마감·태그·반복·더보기 칸 HTML, 플러그인·쿼리 행이 열 모드일 때 사용, 설명 글에서 태그 제거(표시만)
- [x] 렌더 보기: `fieldsAlign: columns` 기본값, 그리드 CSS·좁은 창 대응, 행 버튼(✎ ⏩)을 설명 칸 안으로
- [x] 테스트: 열 HTML(빈 칸 유지, 태그 제거, 우선순위 위치), 대화상자(순서·더보기·편집 전용 필드·태그 왕복)
- [x] 문서: user-guide, README 설정 표, CHANGELOG

## M13. 태스크 메모 (계획 확정 2026-09-29)

**저장 형식.** 메모는 태스크 **바로 아래에 들여쓴 일반 글머리표**(체크박스 없음)다. Obsidian에서도 그대로 보이고 파일만 읽어도 이해된다. 새 이모지 필드는 만들지 않는다.
```markdown
- [x] 계약서 검토 #업무 🔺 📅 2026-09-26
  - 3조 위약금 조항 법무팀 확인 필요
  - 9/25 김대리 회신 대기
  - [x] 법무팀 메일 보내기        ← 하위 태스크(메모 아님)
```
- 메모 = 태스크의 **직계** 자식 중 체크박스가 없는 목록 항목. 그 아래 더 깊은 글머리표는 v1에서 메모로 치지 않는다(렌더 보기 본문에는 원래대로 보임).
- 인덱스: 파서가 태스크마다 메모 줄(줄 번호·글)을 모아 `TaskLocation.notes`에 둔다. DTO `TaskDto.notes: { line, text }[]` 추가(API v1 호환, 추가만).

**1. 렌더 보기에서 메모 남기기.** 태스크 줄 hover 버튼 `✎ ⏩` 옆에 `💬`. 누르면 그 줄 아래 입력칸 → Enter로 저장, Esc 취소. 저장 위치는 기존 메모의 마지막 줄 뒤(없으면 태스크 바로 다음 줄), 들여쓰기는 태스크보다 한 단계 깊게. `TaskEditService.addNote`가 태스크 줄 원문을 확인한 뒤 한 줄만 끼워 넣는다(파일 전체를 다시 쓰지 않음, 되돌리기 가능).

**2. 메모 표시.**
- 렌더 보기 본문: 메모 줄은 원래처럼 태스크 아래 보이되 `💬` 표시와 흐린 작은 글씨로 구분(`li.tfm-note`).
- 쿼리 결과(렌더 보기·클래식 미리보기): 메모가 있는 행에 `💬 2` 표시, 누르면 펼쳐서 메모 목록(`<details>`라 스크립트 없는 클래식 미리보기에서도 동작). 열 모드에서는 2열(설명·우선순위·태그 뒤).
- 쿼리 결과 패널·칸반 카드: `💬 2` 칩, 마우스를 올리면 메모 내용.

**3. 편집 대화상자 메모 칸.** "더보기" 안에 여러 줄 입력칸(한 줄 = 메모 하나). 기존 메모를 불러와 고치고, 적용하면 기존 메모 줄을 지우고 태스크 바로 아래에 새로 쓴다(하위 태스크는 건드리지 않음). 메모가 있으면 더보기가 자동으로 펼쳐지고 버튼에 개수 표시. 새 태스크도 메모와 함께 만들 수 있음.

**API.** `edit.update(ref, { notes: string[] })`로 메모 전체 교체. CLI·MCP는 후속(표시는 DTO로 이미 나감).

### 할 일
- [x] 파서: 직계 일반 글머리표를 `notes`로 수집, `TaskDto.notes`
- [x] 편집 서비스: `addNote(task, text)`, `setNotes(task, notes)`(원문 검사, 단일 WorkspaceEdit)
- [x] 렌더 보기: `💬` 버튼·입력칸·`doc/addNote`, 본문 메모 스타일
- [x] 코어 렌더: 쿼리 행 `💬 N` + `<details>` 메모 목록(열/비열 모두), 플러그인이 본문 메모 li에 `tfm-note`
- [x] 패널·카드 칩
- [x] 대화상자: 메모 칸(더보기), 자동 펼침·개수, 생성 시 메모
- [x] API `notes` 변경
- [x] 테스트(파서, 렌더, 편집 서비스 통합, 대화상자, API), 문서(user-guide, api.md, CHANGELOG)

## M14. 렌더 보기 열 숨기기 (계획 확정 2026-09-30)

**범위.** 렌더 보기(`tasksmd.rendered`)에서만. 기본 마크다운 미리보기는 스크립트가 돌지 않아 버튼을 둘 수 없고, Cursor Preview 토글은 확장이 손댈 수 없다. 쿼리 블록의 `hide …` 줄(파일에 저장, Obsidian 호환)은 지금처럼 그대로 쓴다.

**UI.** 위쪽 툴바 `정렬 · 보기` 옆에 `열 ▾` 메뉴. 체크박스 세 개:
- 마감일(3열), 작성일(4열), 나머지 필드(5열: 반복·예정·시작·의존·ID·완료 시 동작·완료/취소일).
- 1열(상태)과 2열(설명·우선순위·태그)은 숨길 수 없다.
- 숨긴 열이 있으면 메뉴 제목에 `열 · 1개 숨김`처럼 표시.
- 노트 본문의 태스크 줄과 ```tasks 결과 행에 똑같이 적용된다.

**동작.**
- 화면만 바꾼다. 파일은 그대로.
- 숨긴 열은 자리를 비우지 않고 남은 열이 당겨진다(grid 트랙을 다시 계산).
- 선택은 **모든 노트에 공통**으로 기억한다(열 구성은 노트보다 취향의 문제라서). 정렬·보기는 지금처럼 파일별.
- 열 배치(`tasksmd.rendered.fieldsAlign: columns`, 기본값)에서만 메뉴가 보인다. `right`/`inline` 배치에는 열이 없다.
- 좁은 창에서 열이 접히는 경우에도 숨긴 항목은 숨긴 채로 둔다.

### 할 일
- [x] 툴바 `열 ▾` 메뉴(체크박스), 숨김 개수 표시, columns 배치에서만 표시
- [x] 숨김 클래스 + grid 트랙 재계산(`--rv-cols`)
- [x] 상태 저장: `doc/columns` 메시지 → globalState, `doc/html`에 `hiddenColumns` 포함
- [x] 테스트(웹뷰: 토글 → 메시지·클래스·트랙, 호스트 왕복), 문서(user-guide, README, CHANGELOG)

## M15. 쿼리 결과 열 제목 줄 — 블록별 열 숨기기 (계획 확정 2026-09-30)

**범위.** 렌더 보기, 열 배치(`columns`)에서 ```tasks **쿼리 결과 상자에만**. 노트 본문의 태스크 목록에는 제목 줄을 두지 않는다(목록이 글 사이사이로 끊겨 지저분해짐) — 본문은 툴바 `열 ▾`(M14)로.

**UI.**
- 결과 상자 맨 위에 **얇은 열 제목 줄**(평소엔 가는 선 높이). 마우스를 올리거나 키보드 포커스가 들어가면 펼쳐져 열 제목이 보인다: `설명 | 마감일 ✕ | 생성일 ✕ | 나머지 필드 ✕`. 제목 칸은 아래 행과 같은 grid 트랙이라 열 위치가 맞는다.
- `✕` → 그 블록에서만 해당 열을 숨기고 남은 열이 당겨진다.
- 숨긴 열은 제목 줄 오른쪽 끝의 칩 `+ 생성일`로 되살린다(제목 줄이 펼쳐졌을 때 보임). 공간이 모자라면 툴바 `열 ▾`로도 정리할 수 있다.

**규칙.**
- 블록별 설정은 **쿼리 블록마다 따로** 기억한다. 블록을 알아보는 기준은 노트 + 쿼리 내용(해시). 줄 위치가 바뀌어도 유지되고, 쿼리 내용을 고치면 새 블록으로 본다(설정 초기화).
- 실제로 숨는 열 = 툴바 `열 ▾`에서 숨긴 열(모든 노트 공통) ∪ 이 블록에서 숨긴 열. 툴바에서 숨긴 열은 제목 줄에 나오지 않으며 툴바에서 되살린다. 칩은 이 블록에서 숨긴 열만.
- 파일은 바뀌지 않는다(화면 설정). 기본 미리보기·Obsidian에 남기려면 지금처럼 쿼리에 `hide …` 줄.
- 좁은 창(열이 접히는 폭)에서는 제목 줄을 숨긴다.

### 할 일
- [x] 플러그인: 쿼리 블록에 `data-tfm-query-key`(쿼리 내용 해시)
- [x] 웹뷰: 제목 줄 삽입·호버 펼침·✕·`+` 칩, 블록 단위 숨김 클래스와 `--rv-cols`
- [x] 호스트: `doc/blockColumns { key, hidden }` → workspaceState(노트별), `doc/html.blockColumns`
- [x] 테스트(웹뷰: 제목 줄·✕·칩·메시지·전역과 합집합, 호스트 왕복/해시), 스크린샷 확인, 문서(user-guide, CHANGELOG)

### M15 개정 (2026-09-30, 사용 후 결정)

써 보니 쿼리마다 따로보다 **한 번에 처리**하는 편이 낫다는 사용자 결정. 제목 줄 스타일(가는 선 → 호버 시 제목과 `✕`)은 유지.
- **블록별 설정 폐지.** 제목 줄의 `✕`와 `+ 열 이름` 칩은 툴바 `열 ▾`와 **같은 설정**(모든 노트 공통)을 바꾼다. 어디서 끄든 모든 표와 노트 본문에서 빠지고, 툴바 체크 표시도 함께 바뀐다. 칩에는 숨긴 열이 모두 나온다. 블록 식별(쿼리 해시)과 노트별 저장은 제거.
- **노트 본문의 태스크 목록에도 제목 줄.** 앞서 "지저분해진다"며 뺐으나, 가는 선이라 부담이 적고 본문에서도 같은 조작을 원한다는 결정. 태스크가 들어 있는 **맨 위 단계 목록**마다 첫 줄에 붙는다(하위 목록에는 없음). 정렬·보기로 행이 움직여도 제목 줄은 맨 위에 남는다.

- [x] `✕`/`+` → 전역 숨김(`doc/columns`), 툴바 체크 연동; 블록별 저장·`data-tfm-query-key` 제거
- [x] 본문 맨 위 단계 태스크 목록에 제목 줄(`li.rv-colhead`, 정렬 시에도 맨 위)
- [x] 테스트 갱신, 스크린샷, 문서(user-guide, CHANGELOG)


## M16. 렌더 보기 열 너비 조절 (계획 확정 2026-09-30)

**UI.** 열 제목 줄(M15)이 펼쳐졌을 때 마감일·생성일·나머지 필드 열의 **왼쪽 경계**에 끌기 손잡이(마우스를 올리면 `↔` 커서와 세로 막대).
- 끌면 그 경계가 마우스를 따라가고, 그 열이 넓어지거나 좁아진다. 설명 열(남는 폭 전부)이 그만큼 줄거나 늘고, 다른 경계는 움직이지 않는다.
- 끄는 동안 제목 줄은 펼친 채로 유지.
- 손잡이 **더블클릭** → 그 열 기본 너비로.
- 키보드: 손잡이에 포커스(Tab) 후 `←`/`→`로 0.5em씩, `Home`으로 기본값.
- 범위 3em ~ 40em. 설명 열은 최소 8em을 지킨다.

**규칙.**
- 열 숨기기와 같이 **모든 노트·모든 표에 공통**으로 기억(globalState), 열려 있는 다른 렌더 보기에도 반영. 파일은 그대로.
- 단위는 em이라 글자 크기(`tasksmd.rendered.fontSize`)를 바꿔도 비율이 유지된다.
- 기본값: 마감일 8.6em, 생성일 8.6em, 나머지 필드 18em(최대 폭; 창이 좁으면 줄어듦).
- 좁은 창(열 접힘)에서는 적용하지 않는다.

### 할 일
- [x] `columnTracks(hidden, widths)`, 손잡이(포인터 끌기·더블클릭·키보드), 끄는 동안 제목 줄 유지
- [x] 호스트: `doc/columnWidths { widths }` → globalState, `doc/html.columnWidths`, 다른 패널에 전파
- [x] 테스트(트랙 계산·범위, 끌기/키보드/더블클릭 → 메시지), 스크린샷, 문서(user-guide, CHANGELOG)

## M17. 외부 연동 보강 — API·CLI·MCP 공백 채우기, 출처 표시 (계획 확정 2026-09-30)

점검 결과(2026-09-30)와 사용자 결정. 모두 **추가만** 하므로 API 버전 1 유지.

**1. 독립 타입 파일.** `src/api/types.ts`가 내부 `core/dto`를 불러와서, 이 파일 하나만 복사하면 컴파일되지 않는다. 공개 타입(TaskDto·GroupDto·TreeDto·SavedQueryDto 포함)을 이 파일 안에 직접 정의해 **import 없는 한 파일**로 만든다. 내부 DTO와 모양이 어긋나면 컴파일 단계에서 잡히도록 양방향 대입 검사를 둔다. 다른 개발자에게는 GitHub의 이 파일(또는 VSIX 안 `dist/api-types/api/types.d.ts`)을 복사하라고 안내. npm 타입 패키지 `@hastycapybara/tasks-api`는 1.0.0 공개 때(release.md에 기록).

**2. 메모 쓰기를 세 곳 모두에.**
- 확장 API: `edit.addNote(ref, text)`(한 줄 추가, 렌더 보기 💬와 같은 동작), `batch`의 `{ op: 'addNote' }`, 명령 `tasksmd.api.edit.addNote`.
- CLI: `tasksmd note <path:line> <text>`(한 줄 추가), `tasksmd add … --note <text>`, `tasksmd set <path:line> --notes "a\nb"`(전체 교체, 빈 값이면 삭제).
- MCP: `tasks_add_note` 도구, `tasks_create`·`tasks_update`에 `notes`.
- 공통 로직: 파일 줄 배열에서 메모를 넣고 바꾸는 순수 함수를 core에 두고(CLI·MCP), 확장은 같은 규칙(`noteBlock`)으로 WorkspaceEdit.

**3. AI용 문법 설명서(`tasks://syntax`, `tasks_syntax_reference`).** 메모 형식(태스크 아래 들여쓴 체크박스 없는 글머리표)과 마감일 필수 규칙(`requireDueDate`, 기본 켜짐)을 추가.

**4. 마감일 필수.** api.md(한·영)에 "기본 설정에서는 `edit.create`에 `due` 필수, 없으면 `INVALID_ARGUMENT`"를 명시. 설정 값은 6의 `info()`로 알려 준다. API가 이 설정을 무시하게 하지는 않는다(사용자 규칙).

**5.** = 2의 `addNote`.

**6. 기능 확인.** `api.extensionVersion`(예 `1.13.0`), `api.features`(지원 기능 이름 목록), `api.info()` → `{ extensionVersion, apiVersion: 1, features, settings: { requireDueDate, taskFormat, globalFilter } }`. 기능 이름과 추가된 버전을 api.md 표로 관리: `tree`(1.6.0), `notes`(1.8.0), `notes.add`·`info`·`events.status`·`isBlocking`(1.13.0).

**7. 상태 변경 알림.** `events.onDidChangeStatus({ before, after, next?, deleted })` — 완료뿐 아니라 진행 중·취소·다시 열기 등 모든 상태 변경(에디터·사이드바·API 어디서든).

**8. `TaskDto.isBlocking`.** 다른 미완료 태스크가 이 태스크를 ⛔로 기다리는지. 확장·CLI·MCP 결과에 모두 들어간다(공통 DTO).

**9. MCP 필드 보강.** `tasks_create`·`tasks_update`에 `created`·`done`·`cancelled` 날짜, `tasks_create`에 `tags`(설명 끝에 붙임), 위 `notes`.

**10.** 렌더 보기 열기 API는 만들지 않는다(사용자 결정: 렌더 보기는 사람이 에디터에서 직접 보는 화면).

**출처 표시(Obsidian Tasks에 대한 존중).** README(한·영) 첫머리에 "Obsidian Tasks 플러그인에서 출발했다"는 문장, 감사의 말 보강(원작자·기여자에게 감사, 원본 문서·저장소 링크, Obsidian 사용자에게 원본 권유, 후원 페이지가 있으면 링크), 마켓플레이스 소개 문구. 로고·이름을 우리 것처럼 쓰지 않고 "관련 없음" 문구 유지.

**문서.** 버전 관리와 배포 때 빠뜨리면 안 되는 항목을 [release.md](release.md) "빠뜨리지 말 것" 체크리스트로 정리(세 곳 동시 반영, 기능 목록·버전 표, 타입 파일, 1.0.0 공개 시 버전 번호 문제 등).

### 할 일
- [x] release.md 체크리스트 (먼저)
- [x] 독립 타입 파일 + 내부 DTO와 양방향 검사 + import 없음 검사
- [x] core: 메모 삽입/교체 순수 함수, `TaskDto.isBlocking`
- [x] 확장 API: `addNote`, batch·명령, `extensionVersion`·`features`·`info()`, `onDidChangeStatus`
- [x] CLI: `note`, `add --note`, `set --notes`
- [x] MCP: `tasks_add_note`, create/update의 notes·created·done·cancelled·tags, 문법 설명서
- [x] 테스트(단위·CLI·MCP·통합), 문서(api.md·api.en.md, README 한·영, CHANGELOG, NOTICE 점검)

## M18. 마켓플레이스 정식 공개 준비 (계획 확정 2026-09-30)

**사용자 결정(2026-09-30).**
1. 버전은 **1.0.0으로 다시 시작**한다(내부 개발 버전은 1.13.0까지). 확장·`packages/core`·`packages/cli`·새 타입 패키지 모두 1.0.0.
2. GitHub 저장소를 **공개**한다.
3. 마켓 페이지(README.md)는 **영어 기본**, 한국어 README(README.ko.md)로 연결.
4. CLI·MCP(`@hastycapybara/tasks-cli`), 라이브러리(`@hastycapybara/tasks-core`), 타입(`@hastycapybara/tasks-api`)을 npm에 **함께 배포**.
5. 아이콘: 사용자가 준 `media/icon_v1.png`에서 배경을 빼고 타일만 잘라 `media/icon.png`(256×256, 투명 모서리).

**할 일 (제가)**
- 패키지 정보: `icon`, `version 1.0.0`, 영어 우선 소개문, 분류·검색어 보강, `galleryBanner`. `.vscodeignore`에 `examples/**`, `media/icon_v1.png`(설치 파일에서 제외; 확장이 쓰지 않음).
- README: 영어를 `README.md`로, 한국어를 `README.ko.md`로. 서로 연결. 문서 안 링크 정리(공개 저장소 기준 상대 경로). **README 이미지는 PNG/GIF만**(마켓이 SVG를 거부) — 렌더 보기·쿼리 결과 스크린샷을 PNG로.
- 버전 기준 정리: 공개 사용자에게는 1.0.0이 처음이므로 API 문서·타입 주석의 "1.6.0/1.8.0/1.13.0에 추가" 표기를 **1.0.0 기준**으로 바꾼다(기능 목록 표는 전부 1.0.0).
- CHANGELOG: `1.0.0 — 첫 공개` 항목(영어·한국어 요약)만 남기고, 내부 개발 이력(0.x~1.13.0)과 docs/post-release-changes.md는 `docs/history-internal.md`로 옮긴다.
- npm: `packages/api`(타입 패키지) 신설, 세 패키지 메타데이터 점검, Release 워크플로에 npm 게시 단계(`NPM_TOKEN` 있을 때만).
- 전체 테스트, `vsce ls`로 설치 파일 확인, 수동 테스트 목록 정리.

**할 일 (사용자)**
- 계정·토큰: VS Code Marketplace 퍼블리셔 `hastycapybara` + PAT, Open VSX 네임스페이스 + 토큰(Cursor는 Open VSX 사용), npm 조직 `hastycapybara` + 토큰 → GitHub Secrets `VSCE_PAT`·`OVSX_PAT`·`NPM_TOKEN`.
- 저장소 공개 전환(Settings › Danger Zone 또는 `gh repo edit --visibility public --accept-visibility-change-consequences`). 공개되면 커밋 작성자 이메일(lwy502@gmail.com)이 보인다(이력을 다시 쓰지 않는 한 되돌릴 수 없음).
- 설치 파일로 수동 테스트 한 바퀴(Cursor), 가능하면 칸반·캘린더 실제 화면 스크린샷.
- 태그 `v1.0.0` 푸시 → 자동 게시.

**알려 둘 영향.** 사내에서 `.vsix`로 1.13.0을 쓰던 사용자는 1.0.0이 더 낮은 번호라 업데이트 알림을 받지 못한다 → 마켓(자동 업데이트)으로 옮기거나 1.0.0을 직접 설치하도록 안내.

### 할 일
- [x] 아이콘 `media/icon.png` (완료: 2026-09-30)
- [x] 패키지 정보·제외 목록
- [x] README 영어 기본 + README.ko.md, 링크 정리, PNG 스크린샷
- [x] 버전 표기 1.0.0 기준 정리(API 문서·타입 주석), 버전 번호 1.0.0
- [x] CHANGELOG 1.0.0 + docs/history-internal.md
- [x] npm 타입 패키지 `packages/api`, 워크플로 npm 게시
- [x] 전체 검증, 설치 파일 확인, release.md 절차 갱신
- [x] 명령 이름: 영어 화면에는 영어만, 한국어 화면에는 한국어만(package.nls.json에서 한국어 제거, 테스트로 고정) — 사용자 결정 2026-09-30
- [x] 수동 점검 문서: Cursor는 `Cmd+K`가 AI 인라인 편집이라 `Cmd+K` 두 단계 단축키 대신 명령 팔레트 안내
- [x] `Cmd/Ctrl+Enter`가 Markdown All in One과 충돌(수동 점검에서 발견, 2026-10-01). 넘겨주기 방식(`tasksmd.enterKey`)도 Cursor에서 Markdown All in One에 밀려 실패 → 되돌리고 **완료 토글 기본 키를 `Ctrl+Shift+Enter`(macOS에서도 Ctrl, `Ctrl+Shift+C`·`R`과 같은 계열)로 변경**(사용자 결정 2026-10-01; 잠시 `Cmd+Alt+X`였음). macOS에서는 Cursor 기본 단축키·Markdown All in One·설치된 확장 어디에도 없음. Windows/Linux에서는 편집기 "위에 줄 삽입"과 겹치나 태스크 줄 위에서만 우선
- [x] 원격(Remote SSH, localhost) 수동 점검: 인덱싱·렌더 보기·칸반 정상. 바깥 수정 반영은 저장 안 된 편집기 때문에 재확인 필요

## M19. 칸반 격자 배치 (계획 확정 2026-10-01)

**문제(사용자, VS Code 점검 중).** 칸반은 240px 고정 폭 열을 가로 한 줄로 늘어놓아 열이 좁다. 4열이면 2행 2열로 보고 싶다.

**결정.** 창 폭에 맞춰 열을 **격자로 배치하고 행을 균형 있게** 나눈다.
- 한 행에 들어갈 수 있는 최대 열 수 = 창 폭 ÷ (최소 폭 280px + 간격). 행 수 = ⌈열 개수 ÷ 최대⌉, 한 행의 열 수 = ⌈열 개수 ÷ 행 수⌉.
- 예: 4열·보통 폭 → 2×2, 5열 → 3+2, 6열 → 3+3, 아주 넓은 창 → 한 줄. 열은 남는 폭을 나눠 가진다.
- 행은 보드 높이를 나눠 쓰고, 열 안에서 카드가 스크롤된다(보이는 카드만 그리는 최적화는 행 높이 기준으로).
- 폭 520px 미만(사이드바)의 탭 방식은 그대로.

### 할 일
- [x] 균형 격자 계산(순수 함수) + 칸반 보드 CSS grid, 행 높이 기준 윈도잉
- [x] 테스트(계산, 웹뷰), 스크린샷, 문서(user-guide)

## M20. 마켓 업로드 거절 대응 (2026-10-01)

**상황.** VS Code Marketplace 웹 업로드가 "Your extension has suspicious content. Please fix your extension metadata"로 거절됨. 어느 항목인지는 알려 주지 않는다.

**1차 가설(틀림).** 외부 프로그램 실행(OS 알림의 `osascript`/PowerShell)과 `.vsix` 업데이트 확인 코드를 의심해 제거(41814e7) → 같은 오류 → **되돌림**(e345098). 기능은 그대로 남아 있다.

**시험 업로드로 원인 좁히기**(시험용 이름으로 각각 업로드):

| 시험 | 내용 | 결과 |
|---|---|---|
| ① 전체 코드 + 최소 정보 | 짧은 소개·검색어 3개·짧은 README | 통과 → 코드 문제 아님 |
| ② 최소 확장(hello) | — | 통과 → 계정 문제 아님 |
| ③ 실제 문서(README·README.ko·CHANGELOG·NOTICE) | | 통과 |
| ④ 실제 소개문 + 검색어 13개 + 배너 | | 실패 |
| ⑤ 실제 소개문(Obsidian·VS Code·Cursor 포함) | | 통과 |
| ⑦ 소개문에서 Obsidian 뺀 것 | | 통과 |
| ⑥ 검색어 13개 + 배너 / ⑧ obsidian 2개 뺀 검색어 + 배너 | | 둘 다 실패 |
| ⑨ 배너만 | | 통과 |
| ⑫ 검색어 + `productivity`·`recurring`·`dataview`·`mcp` | | 통과 |
| ⑩ 검색어 8개 / ⑪ + `checklist`·`kanban`·`calendar`·`gtd` | | 둘 다 실패 |
| ⑬~⑯ 위 4단어를 하나씩 | | 넷 다 실패 |

**결론.** 원인은 **검색어(keywords)**. `checklist`·`kanban`·`calendar`·`gtd`(그리고 `obsidian`·`obsidian-tasks`는 미확인)가 들어가면 거절된다. 다른 확장 이름과 같은 단어를 검색어로 넣는 것을 끼워 넣기로 보는 규칙이거나, 짧은 시간에 비슷한 시험 확장을 많이 올려 생긴 판정일 수 있다.

**조치.** 검색어를 통과가 확인된 `markdown, tasks, todo, productivity, recurring, dataview, mcp`로 교체. 소개문·문서·배너는 그대로.

### 할 일
- [x] 원인 좁히기(시험 업로드 16개)
- [x] 검색어 교체, 재패키징
- [x] 실제 업로드 결과 확인(2026-10-02 통과)
- [ ] 시험 확장 모두 삭제(Remove) — 사용자

## M22. README 개편 — 강점 강조, 움직이는 예시, 사이트 연결 (계획 확정 2026-10-03)

**사용자 결정.** 1~4를 먼저 하고, 사용자가 확인한 뒤 1.0.1 게시 여부를 정한다.

1. **영어 README의 한국어 정리**: `(한국어: README.ko.md)` → 영어 표기로, `3일 후` 예시 → "English and Korean natural-language dates". README.md에 한글이 있으면 실패하는 테스트.
2. **강점 강조**: 맨 위 "Why" 세 칸 — Obsidian Tasks 문법 / **AI 에이전트(MCP)** / **공개 API로 확장 가능**. "Use it with AI" 섹션(Claude Code·Claude Desktop·Cursor·VS Code 설정, 예시 요청과 결과). "Extend it" 섹션(다른 확장이 만들 수 있는 것 예시, 코드, 이벤트·기능 확인·명령 표면, 타입 패키지, CLI·라이브러리). 배지(Marketplace·Open VSX·npm). 아직 안 되는 것(확장만 설치하면 AI 자동 연결 — M21)은 쓰지 않는다.
3. **움직이는 이미지(GIF)** ①~⑤ — 실제 VS Code를 `code serve-web`으로 브라우저에 띄우고 자동 조작해 프레임을 찍어 만든다(Cursor GUI는 띄우지 않음): ① 입력·자동완성·자연어 날짜 ② 완료 토글·반복 다음 회차 ③ **AI 에이전트(Claude Code를 실제 실행, MCP 연결)로 말로 시키기** ④ 렌더 보기 ⑤ 칸반·캘린더. `docs/images/`에 두고 README에서 링크(설치 파일에는 미포함).
4. **사이트 연결**: README 맨 위 Website(처음 계획은 언어별 주소 두 개, 10-03 사이트 변경으로 `https://hastycapybara.com/apps/tasksmd/` 하나 — 아래 7번), README.ko.md에 사이트 한국어 링크, `package.json` homepage → 영어 사이트. 사이트의 README 동기화는 사용자가 별도 모듈로 관리.

### 할 일
- [x] 1 한국어 정리 + 테스트 — `tests/readme.test.ts`(README.md 한글 금지, 로컬 이미지 존재, 사이트 링크)
- [x] 2 README 구성 개편(영·한) — Why 표, 움직이는 예시, Use it with AI(Claude Code·Cursor·VS Code·Claude Desktop 설정, 예시 요청), Extend it(만들 수 있는 것, 코드, 제공 방식 표), 배지. 기존 "API and automation" 절은 두 절로 흡수
- [x] 3 GIF ①~⑤ — `docs/images/demo-{editing,recurring,ai,rendered,kanban-calendar}.gif`(각 0.2~0.4MB, 960px). ③은 실제 `claude -p` 실행(MCP `--strict-mcp-config`), 파일 변경 확인
- [x] 4 사이트 링크(영·한), `package.json` homepage → 영어 사이트
- [x] 덤: api.md·api.en.md의 VS Code `mcp.json` 예시 키 수정(`servers`) — [incidents #22](postmortems/incidents.md)
- [x] 사용자 확인 → **1.0.1 게시(2026-10-05)**: Marketplace 웹 Update(약 1시간 걸려 08:03 반영) → 태그 `v1.0.1` → Release 성공: Open VSX 1.0.1(verified, 경고 없음), npm 3개 1.0.1(OIDC Trusted Publishing, provenance 붙음)

### 추가 요청 (2026-10-03, 사용자 확인 후)
5. **README.ko.md 제목**: "움직이는 예시" → "예시".
6. **링크 줄 단순화**: README.md `Website · Korean README`, README.ko.md `웹사이트 · English README`(언어별 사이트 링크 두 개 → 하나).
7. **사이트 주소 변경**: 언어 구분 없는 `https://hastycapybara.com/apps/tasksmd/` 하나로(README 영·한, `package.json` homepage, 테스트).
8. **한국어 GIF**: 같은 장면을 한국어 화면(VS Code 한국어 언어 팩 + 확장의 한국어 번역)과 한국어 예시 노트로 다시 찍어 README.ko.md에서 사용. AI 장면은 한국어 요청으로 Claude Code를 실제 실행. 파일 이름 `*-ko.gif`.
9. **대화상자 GIF 추가(영·한)**: `Ctrl+Shift+C`로 대화상자를 열어 새 태스크 만들기 → 기존 태스크에서 다시 열어 수정. README의 예시 절에 추가.

- [x] 5·6·7 README·homepage·테스트
- [x] 9 대화상자 GIF(영어) — `docs/images/demo-dialog.gif`: 빈 줄에서 새 태스크(우선순위·`next mon`·태그) → 기존 태스크 수정(최고·`in 2 weeks`·`every 2 weeks`)
- [x] 덤: 대화상자 태그 칸 안내 문구가 영어 화면에서도 한국어(`#업무 #프로젝트A`) → 번역 키로(영어 `#work #project-a`). 촬영 준비 중 발견, incidents #25
- [x] 8 한국어 GIF 6개(①~⑤ + 대화상자) — `docs/images/demo-*-ko.gif`, README.ko.md에서 사용. AI 장면은 한국어 요청으로 Claude Code 실제 실행(답도 한국어, 메모 `법무팀이 3조 승인` 추가 확인)
- [x] 덤: 웹뷰 첫 화면 일부가 한국어 설정에서도 영어(칸반 툴바 `Columns`·`Tasks`·`Filter…`, 아래 안내 줄 등) — 번역 묶음이 `state/init` 메시지로 늦게 오고 `t()`는 다시 그려지지 않아서. 한국어 GIF 준비 중 발견, incidents #26. **고칠 방법:** 웹뷰 HTML에 번역 묶음을 JSON 블록(`<script type="application/json" id="tfm-l10n">`, 실행 안 됨)으로 넣어 첫 렌더 전에 읽게 하고, `<html lang>`도 확장의 언어(`tasksmd.language`)를 따르게. 테스트: 웹뷰 `t()`가 문서의 JSON 블록에서 번역을 읽는지, 호스트 HTML에 묶음이 들어가는지(`</script>` 이스케이프 포함).

### 추가 요청 2 (2026-10-04)
10. **README 순서**: 시작하기·명령·설정·마크다운 미리보기 4개 절을 "왜 Tasks for Markdown인가"와 "예시" 사이로 옮김(자주 쓰는 단축키를 위에서 안내). 영·한 같은 순서.
11. **명령 표 열 이름**: "기본 키"/"Default key" → "단축키"/"Shortcut".
12. **README.ko.md의 영어 링크 표기**: "English README" → "README"(README는 보통 영어로 인식). README.md의 "Korean README"는 유지. 테스트로 링크 표기 확인.

- [x] 10·11·12

### 추가 요청 3 (2026-10-04)
13. **README "쿼리 문법" 절(영·한)**: "시작하기" 바로 아래에 자주 쓰는 쿼리 줄 표(필터·날짜·불리언·정렬·그룹·limit·숨기기·트리·explain), 전체 문법은 Obsidian Tasks 쿼리 문서로, 이 확장만의 차이(트리 기본, `is blocking` 등)는 사용자 가이드 4장으로 연결, 쿼리 빌더·`? 설명` 안내. 표의 모든 줄은 CLI `tasksmd explain`으로 확인한 뒤 싣는다.
14. **설정 표 누락 2줄**: `language`, `removeGlobalFilterFromDescription`. 설정이 표에서 빠지면 실패하는 테스트.

- [x] 13·14 (표 확인 테스트가 `api.allowedWriters`·`api.batchLimit`도 빠진 것을 찾아 함께 추가)
- [x] 덤: 쿼리 설명(`explain`)의 날짜가 `Sunday 4o October 2026`처럼 나옴(dayjs `advancedFormat` 플러그인 누락, `Do`가 서수로 안 바뀜) → 플러그인 추가 + 테스트. 쿼리 표 확인 중 발견, incidents #27

### 추가 요청 4 (2026-10-04) — README 전체 순서
15. 세 덩어리로 재배치(영·한 동일): **소개**(Why, 주요 기능 — 한 줄씩으로 줄임) → **시작**(시작하기, 예시 GIF, AI, 확장하기) → **참고**(쿼리 문법, 명령, 설정, 문서·개발·감사·라이선스). "마크다운 미리보기에 관해" 절은 없애고 "시작하기" 3번 끝 한 구절로. "시작하기" 3번에 쿼리 문법 절 링크.

- [x] 15

### 추가 요청 5 (2026-10-04) — #23·#24
16. **#24 고치기**: 렌더 보기 열 제목 줄에서 숨긴 열을 되살리는 `+` 칩이 마지막 열 제목과 겹침 → 칩 폭만큼 제목 줄 오른쪽 여백을 두어 겹치지 않게. 테스트: 칩이 있을 때 제목 줄에 오른쪽 여백 규칙이 붙는지.
17. **#23 확인**: 데스크톱 VS Code(통합 테스트)에서 칸반 카드 옮기기·캘린더 날짜 옮기기와 같은 메시지를 보내고, 파일 내용뿐 아니라 **오류 메시지가 나가지 않았는지**도 확인하는 단언 추가. 통과하면 브라우저 VS Code(serve-web) 전용으로 기록하고 코드는 그대로, 실패하면 원인을 찾아 고친다.

- [x] 16 — 칩을 설명 칸 오른쪽 끝으로(incidents #24)
- [x] 17 — 데스크톱 통합 테스트에 오류 없음 단언 추가, 통과 → 브라우저 VS Code 전용, 코드 그대로(incidents #23)

**GIF 만드는 법(다시 찍을 때).** `code serve-web --connection-token-file … --server-data-dir …`로 실제 VS Code를 브라우저에 띄우고, 설치 파일을 `server/extensions/`에 풀어 둔 뒤 puppeteer-core(헤드리스 Chrome, `--lang=en-US`)로 조작. 화면은 CDP `Page.startScreencast` 프레임을 PIL로 GIF로 묶음. 요령: 명령은 팔레트로(웹뷰에 초점이 있으면 단축키·팔레트가 안 먹을 수 있음 → 패널은 닫기 버튼 클릭), 웹뷰 안 클릭은 `frame.evaluate(el => el.click())`, 드래그는 같은 `DataTransfer`로 `dragstart/dragover/drop`을 웹뷰 안에서 보냄, 매 회 시작 전에 예시 노트·열 상태를 초기화.

**한국어 GIF.** 확장 화면은 `tasksmd.language: ko`로 모두 한국어, 예시 노트도 한국어(`work.ko.template.md`, 날짜를 하루 늦춰 영어판과 같은 상대 날짜). **VS Code 자체 메뉴는 영어로 둠:** 최신 한국어 언어 팩이 1.131용이라 브라우저 VS Code(1.140)에서 상태 표시줄 등 문자열이 엉뚱하게 나오고, 1.131로 고정한 서버(`--commit-id`)에서도 같은 현상. 영어 VS Code + 한국어 확장 화면은 실제로 많이 쓰는 조합이라 그대로 씀. 촬영 요령 추가: 팔레트 명령이 비슷한 다른 명령(예: 편집기 탭 숨기기)에 걸릴 수 있어 매 회 `View: Show Multiple Editor Tabs`로 탭을 되살림, 웹뷰 탭 제목은 언어에 따라 달라짐(`Tasks: 캘린더`).

**발견한 문제(처리 완료, 10-04).** [#23](postmortems/incidents.md) 브라우저 VS Code 전용으로 확인, [#24](postmortems/incidents.md) 수정.

## M23. 태스크 링크(URI) — M9.7 (1.1.0, 2026-10-07)

**목표.** 다른 앱(메신저, 메모, AI 답변, 대시보드)에서 링크 하나로 태스크를 열거나 쿼리 결과를 보게 한다.

- `<scheme>://hastycapybara.tasks-for-markdown/open?path=<워크스페이스 상대 경로>&line=<1부터>` → 텍스트 편집기에서 그 줄로 이동. `<scheme>`은 `vscode`(VS Code), `cursor`(Cursor) 등 — `vscode.env.uriScheme`.
- `<scheme>://hastycapybara.tasks-for-markdown/query?text=<쿼리>` → 쿼리 결과 패널.
- **안전:** 경로는 열린 워크스페이스 폴더 안의 상대 경로만(절대 경로·`..` 거부). URI 쿼리에서 `… by function` 줄은 거부(링크로 JavaScript 실행 금지). 링크는 읽기·열기만 하고 파일을 바꾸지 않는다.
- **링크 만들기:** `Tasks: Copy link to task`(커서 줄의 태스크, CodeLens·우클릭 메뉴는 넣지 않고 명령 팔레트), 쿼리 블록은 `Tasks: Copy link to query under cursor`. 확장 API `ui.link(ref)`(기능 이름 `links`)로 다른 확장도 링크를 만든다.
- 상세: design.md 7.17.

### 할 일
- [x] URI 파서(순수 함수, 단위 테스트: 정상·잘못된 경로·`..`·function 쿼리)
- [x] `registerUriHandler`, 열기·쿼리 처리, 오류는 알림으로
- [x] 링크 복사 명령 2개, API `ui.link` + `features: 'links'`, 명령 표면 `tasksmd.api.ui.link`
- [x] 통합 테스트(핸들러 직접 호출 → 편집기 위치 확인)
- [x] 문서: README 명령 표, api.md, user-guide, CHANGELOG


## M24. 렌더 보기 열 제목·너비 다듬기 — 1.1.1 (계획 2026-10-10, 사용자 결정)

**문제(10-10 사용).** (1) 열 경계를 끌면 **그 앞의 모든 경계가 같이 움직인다.** 손잡이(열의 왼쪽 경계)가 그 열 너비만 바꾸고 남는 폭은 설명 열이 흡수하는데, 표는 오른쪽 끝에 붙어 있어 사이에 낀 열들이 통째로 밀린다. M16 계획의 "다른 경계는 움직이지 않는다"와 다르게 구현됨(incidents #34). (2) 열 이름이 마우스를 올려야 보여, 날짜 두 열을 구분할 수 없고 너비 조절이 있다는 것도 알기 어렵다.

**바꿈.**
1. **끈 경계만 움직임.** 손잡이 왼쪽 이웃이 설명 열이면 지금처럼(그 열 ↔ 설명). 왼쪽 이웃이 다른 열이면 **두 열이 너비를 주고받는다**(합 유지, 설명·다른 열 그대로). 두 열 모두 3~40em, 한쪽이 한계면 거기서 멈춤. 키보드 `←`/`→`도 같은 규칙(경계를 0.5em씩 이동). `Home`은 그 열만 기본값.
2. **더블클릭 = 자동 맞춤(엑셀처럼).** 지금 화면에 보이는 행에서 그 열의 가장 넓은 내용(줄바꿈 없이)과 열 이름+✕ 중 큰 값에 여유를 더해 3~40em으로. 이웃과 주고받지 않고 그 열만(설명 열이 흡수). 저장은 지금처럼 모든 노트 공통. 툴팁 "끌어서 너비 조절, 더블클릭하면 내용에 맞춤".
3. **열 이름 항상 표시.** 제목 줄은 늘 한 줄 높이로, 이름은 작고 흐린 글씨로 항상. ✕·숨긴 열 `+` 칩·손잡이 막대는 마우스를 올리거나 포커스가 있을 때만 진하게.

### 할 일
- [x] 순수 함수: 경계 이동(`moveBoundary`), 자동 맞춤 너비(`fitWidth`) + 단위 테스트
- [x] 렌더 보기: 끌기·키보드를 경계 이동으로, 더블클릭 자동 맞춤, 제목 줄 CSS(항상 표시)
- [x] 웹뷰 테스트(끌기 시 이웃 열 합 유지·한계에서 멈춤, 설명 이웃, 키보드, 더블클릭 맞춤), 실제 화면 확인(10-12 사용자 확인: 제목·끌기·더블클릭·완료일 열)
- [x] 문서: design.md 7.14·7.15, user-guide, CHANGELOG 1.1.1, incidents #34
- [x] **한도에서 멈추지 않게(10-11 사용자 점검):** 마감일 열이 최대 40em에 닿아 있으면 그 손잡이를 왼쪽으로 더 끌 수 없음(캡처: 날짜 하나에 약 590px). → 경계 **오른쪽** 열들이 차례로 받아 줌(그 열 → 오른쪽 열들, 각 40em까지), **왼쪽**도 차례로(왼쪽 열들 3em까지 → 설명 열은 최소 8em 위 여유만). 오른쪽으로 끌 때 왼쪽 이웃이 40em이면 설명 열이 받음. 멈추는 건 줄일 열이 모두 최소일 때뿐. 실제 Chrome(넓은 창·좁은 창)에서 확인
- [x] **완료일 열(10-11 사용자 요청):** 열 순서 `설명 | 마감일 | 생성일 | 완료일 | 나머지 필드`. 완료일(✅)을 "나머지 필드"에서 빼 자기 열로(취소일 ❌은 나머지에 남음). 숨기기·너비·자동 맞춤·툴바 `열 ▾`·제목 줄 모두 다른 열과 같게(`HIDEABLE_COLUMNS`에 `done`, 기본 8.6em). 저장된 숨김 설정에는 없으므로 기존 사용자에게도 처음엔 보임. 테스트(트랙 문자열, 셀 내용), 실제 Chrome 확인. 함께 고침: 호스트가 저장된 폭을 따로 40em으로 자름 → 열 목록·한도를 `columns.ts` 하나로
- [x] (함께 발견) `releases/`가 vsix에 들어감 → `.vscodeignore`, 허용 목록 테스트, incidents #35. 개발 버전 1.1.1


## M25. `tasksmd` 설치를 한 번에 — PATH 자동 (1.1.3, 계획 2026-10-15, 사용자 요청)

**문제(10-15 Windows 사용).** 설치 뒤 "사용자 Path에 폴더를 추가하고 에디터를 다시 켜라"는 안내가 나온다. 터미널 명령을 쓰려는 사용자에게 환경 변수 편집을 시키는 건 과하다 — 설치 알림에서 한 번에 되게.

**바꿈.**
1. **에디터 안 터미널(모든 플랫폼):** 설치하면 `context.environmentVariableCollection.prepend('PATH', <bin 폴더>)`. 새로 여는 통합 터미널에 바로 적용(재시작 없음, VS Code가 기억). 제거하면 지운다. 켜질 때 런처가 있는데 컬렉션이 비어 있으면(1.1.2 이전 설치) 채운다.
2. **Windows 바깥 터미널:** 설치 때 **사용자 Path에 폴더를 직접 추가**(PowerShell: `HKCU\Environment\Path`를 REG_EXPAND_SZ 그대로 읽어 없으면 덧붙이고, `WM_SETTINGCHANGE` 방송 → 시작 메뉴에서 새로 여는 터미널에 반영). 중복 추가 안 함. `setx`는 안 씀(1024자 절단). 제거하면 그 항목만 뺀다. 실패하면 지금의 수동 안내로.
3. **macOS·Linux 바깥 터미널:** 셸 설정 파일은 계속 건드리지 않는다(이미 PATH에 있는 `~/.local/bin`·`~/bin`을 고르므로 대개 필요 없음). 안내 문구만 "이 에디터의 새 터미널에서는 바로 됩니다. 다른 터미널에서도 쓰려면 이 줄을…"로.
4. 알림: Windows 성공 → "설치했습니다. 이 에디터의 새 터미널에서 바로 쓸 수 있고, 다른 터미널은 새로 열면 됩니다." / 실패 → 기존 수동 안내.

### 할 일
- [x] 순수 함수: Windows 사용자 Path 추가·제거 PowerShell 스크립트(`userPathScript`) + 단위 테스트(폴더 포함, ExpandString, 방송, setx 없음)
- [x] `installCli`/`uninstallCli`/켜질 때: 환경 변수 컬렉션, Windows 사용자 Path, 문구(한국어)
- [~] 실제 VS Code(serve-web, 격리 HOME)에서 설치 직후 통합 터미널 `tasksmd --help` ✅(10-15, `which` → `~/.local/bin/tasksmd`, PATH에 없는 폴더인데 동작); Windows 사용자 Path ✅(10-15 사용자 PC, 새 cmd에서 1.1.3)
- [x] 문서: design.md 7.16, user-guide(Windows 절·FAQ), CHANGELOG 1.1.3


## M26. 체크박스 토글 키 + 편집 창 날짜 선택 아이콘 (1.1.4, 계획 2026-10-15, 사용자 요청)

**1. 체크박스 토글 `Ctrl+Shift+Q`(세 OS 공통; 처음 고른 `Ctrl+Shift+Space`는 macOS가 앱에 넘기지 않아 바꿈(incidents #39), 다음 `Ctrl+Shift+/`는 두 손이 필요해 왼손 한 손으로 되는 Q로).** 간단히 `- [ ]`만 만들고 싶을 때 대화상자 없이. 기존 `Ctrl+Shift+C`(만들기/편집 창)는 그대로.
- 키 선택 근거: 실제 VS Code(macOS 1.142) 단축키 편집기 검색 + Windows/Linux 기본 목록. `Ctrl+Shift+X`는 Windows 확장 탭, `Cmd+Shift+C`는 Mac 터미널, `Alt+Shift+A`는 Windows 블록 주석이라 제외. `Ctrl+Shift+Space`는 Mac 비어 있음, Windows/Linux는 매개변수 힌트(마크다운엔 없음). 마크다운 편집기(`editorTextFocus && editorLangId == markdown`)에서만.
- 동작(현재 줄 또는 선택한 모든 줄, 순수 함수 `toggleCheckboxLine`): `텍스트` → `- [ ] 텍스트`(들여쓰기 유지) · `- 텍스트`/`* 텍스트`/`1. 텍스트` → `- [ ] 텍스트`(글머리 기호 유지) · `- [ ] 텍스트`/`- [x] 텍스트` → `- 텍스트`(체크박스 제거) · 빈 줄 → `- [ ] ` 뒤에 커서. 여러 줄은 첫 줄 기준으로 모두 같은 방향.
- 명령 `tasksmd.toggleCheckbox`("Tasks: Toggle checkbox" / "체크박스 토글"), 편집기 우클릭 메뉴, 키바인딩. 통합 테스트(키바인딩·명령 결과), 단위 테스트.
- 문서: user-guide 단축키 표·FAQ, README(한·영) 시작하기 2번·단축키 표, 시작 안내 1단계, design.md 키 목록, CHANGELOG 1.1.4.

**2. 편집 창 날짜 선택 아이콘이 잘려 보임(사용자 캡처, 다크 테마).** `DateInput`의 달력 선택이 `<input type="date">`를 1.6em 폭으로 줄여 놓은 것이라 Chromium이 "mm/dd/yyyy" 텍스트와 아이콘을 그 폭에 욱여넣어 아이콘 조각만 보이고, 다크 테마에서는 아이콘이 어둡게 그려짐.
- 고침: 보이는 것은 `📅` 버튼(포커스·aria-label), 실제 `<input type="date">`는 숨겨 두고 버튼이 `showPicker()`를 부른다(없으면 포커스). 테마에 맞춰 `color-scheme`(body.vscode-dark → dark)로 팝업도 어둡게. 마감·예정·시작·생성·완료·취소 모든 날짜 칸에 적용(같은 컴포넌트). 실제 Chrome에서 다크·라이트 확인. incidents #38.

**키 다시 정함(10-16 사용자 결정): 자주 쓰는 쪽이 한 손 키.** 체크박스 토글 → **`Ctrl+Shift+C`**(마크다운 편집기에서만), 만들기/편집 대화상자 → **`Ctrl+Shift+/`**(지금 `Ctrl+Shift+C`의 범위 그대로: 터미널 밖, 편집기·사이드바). 이유: 체크박스는 자주·빠르게 쓰므로 왼손 한 손으로, 대화상자는 덜 자주. **기존 사용자에게는 바뀌는 키**이므로 CHANGELOG 맨 위에 적고, README GIF 설명·문서의 `Ctrl+Shift+C`(대화상자)를 모두 `Ctrl+Shift+/`로. 마크다운 밖(사이드바 등)에서 `Ctrl+Shift+C`는 이제 아무 것도 안 함 → Windows/Linux 기본 "외부 터미널 열기"로 돌아감.
- [x] 키 맞바꾸기(package.json), 통합 테스트(두 키 모두), 문서·README·시작 안내·요구사항·설계·점검표, CHANGELOG
- [x] **명령 이름 바꾸기(10-16 사용자 결정, 1.1.5):** "Toggle checkbox / 체크박스 토글"은 완료 전환(`Ctrl+Shift+Enter`, Toggle task done)과 헷갈림 → **"Add or remove checkbox" / "체크박스 만들기/지우기"**. 명령 제목(nls), README(한·영) 명령 표, 사용자 가이드, CHANGELOG 1.1.5. 명령 ID·키·동작은 그대로

### 할 일
- [x] `toggleCheckboxLine` 순수 함수 + 단위 테스트
- [x] 명령·키바인딩·메뉴·l10n, 통합 테스트
- [x] `DateInput` 버튼+showPicker, color-scheme, 웹뷰 테스트, 실제 Chrome 확인
- [x] 문서(user-guide, README 한·영, 시작 안내, design.md, CHANGELOG), incidents #38


## M27. 렌더 보기에서 새 태스크 줄 넣기 (A안, 1.1.5, 계획 2026-10-18, 사용자 요청)

**요구.** 렌더 보기에서 일반 에디터처럼 Enter로 새 줄을 만들고 싶다. 전체 WYSIWYG(B안, M28)에 앞서 "태스크를 보면서 연달아 적기"를 렌더 보기 안에서.

**동작.**
- 노트 본문의 태스크 줄을 클릭하면 그 줄이 **선택**(테두리 강조, 키보드 포커스). 선택된 줄에서 **`Enter`** → 그 줄(메모·하위 태스크 포함 블록) 바로 아래 같은 깊이에 입력칸. 마우스를 올리면 나오는 `✎ ⏩ 💬` 옆에 `＋`(아래에 태스크 추가)도.
- 입력칸에서 `Enter` → 파일의 그 자리에 `- [ ] 내용`(같은 들여쓰기·같은 글머리 기호, 번호 목록이면 다음 번호)을 넣고, 새 줄 아래에 입력칸이 다시 열림(연달아). 빈 칸에서 `Enter`나 `Esc` → 닫기. **한글 조합 중 Enter는 무시**(`isComposing`).
- 맨 위 단계 태스크 목록 끝에 흐린 `＋ 태스크 추가` 줄(마지막 항목 아래에 넣음).
- 파일은 그 한 줄만 삽입(WorkspaceEdit) → `Cmd/Ctrl+Z`로 되돌림. 입력한 글이 이미 `- [ ] …`로 시작하면 그대로.
- 범위: 노트 본문 목록만(쿼리 결과 안은 어느 파일·어디에 넣을지 모호해 제외). 저장 안 된 변경이 있어도 문서 버퍼에 넣으므로 안전.

### 할 일
- [x] 순수 함수: 블록 끝·들여쓰기·글머리 계산(`insertAfterTask`) + 단위 테스트(하위 태스크·메모·번호 목록·탭)
- [x] 호스트 `doc/insertTask { line, text }`(본문만), 편집 서비스로 삽입, 삽입된 줄 번호 돌려주기
- [x] 웹뷰: 줄 선택·Enter·`＋`·목록 끝 줄·연달아 입력·IME, 웹뷰 테스트
- [~] **실제 Chrome(시험 페이지 + 브라우저 VS Code)에서 클릭→Enter→입력→Enter 연속 확인** ✅(10-18, 두 번째에서 끊기던 문제 2건 고침, incidents #40), 사용자 실제 키보드·한글 입력 확인 대기
- [x] 사용자 확인(10-18): 창 다시 불러오기 후 동작 ✅
- [x] **대화상자 키 다시 정함(10-18 사용자 결정):** 만들기/편집 = **Mac `Cmd+Shift+C`, Windows/Linux `Alt+Shift+C`**(체크박스 `Ctrl+Shift+C`는 그대로). Mac `Cmd+Shift+C`는 VS Code 기본 "새 외부 터미널"이라 범위를 **마크다운 편집기·렌더 보기·Tasks 사이드바**로 좁힘(다른 곳에서는 원래 동작 유지).
- [x] **렌더 보기에서 대화상자 키가 고른 줄을 열지 않음:** 렌더 보기는 텍스트 편집기가 아니라 "어느 태스크?" 목록이 뜸 → 웹뷰가 선택한 줄을 호스트에 알리고(`doc/select`), 대화상자 명령은 렌더 보기가 앞에 있으면 그 줄을 연다(선택이 없으면 지금처럼 목록).
- [x] **단축키 바꾸기 안내:** 명령 `Tasks: 단축키 설정 열기`(키보드 단축키 편집기를 이 확장 명령만 보이게 엶), 사용자 가이드·README에 방법.
- [x] **렌더 보기에서 고른 줄의 `Ctrl+Shift+Enter`가 새 줄을 엶(10-18 사용자):** 웹뷰가 수정 키를 보지 않고 Enter만 확인, 완료 토글 키는 텍스트 편집기에서만 → 고른 줄에서 `Ctrl+Shift+Enter` = 완료 토글(`doc/toggle`), 수정 키 없는 `Enter`만 새 줄, 다른 수정 키 조합은 무시. 웹뷰 테스트
- [x] **완료 토글하면 줄 선택이 풀림(10-18 사용자):** 파일이 바뀌어 다시 그릴 때 선택을 버림 → 고른 줄 번호를 기억해 다시 그린 뒤 같은 줄을 다시 고름(포커스 포함, 그 줄이 없어졌으면 해제). 웹뷰 테스트
- [x] **소스 편집기에서 체크박스 줄 Enter 뒤 Tab 들여쓰기가 안 됨(10-18 사용자):** Markdown All in One이 새 줄에 `- [ ] `를 넣으면 끝의 공백이 우리 자동완성을 띄우고(최소 글자 0), 제안 창이 떠 있으면 Markdown All in One이 Tab·Enter를 양보(`!suggestWidgetVisible`) → 체크박스 뒤가 비어 있으면 자동으로 띄우지 않음(`Ctrl+Space`로 부르면 뜸). 단위 테스트, 브라우저 VS Code에 Markdown All in One을 넣고 Enter→Tab 확인. incidents #41

- [x] 문서(user-guide, README 한·영, CHANGELOG 1.1.5, design.md)

## M28. 렌더 보기 전체 편집(WYSIWYG) 시험판 (B안, 계획 2026-10-18, A 뒤에)

**목표.** 렌더 보기에서 제목·문단·목록·태스크를 어디서든 직접 타이핑. **별도 브랜치·기간을 정한 시험판**으로 해 보고 계속할지 정한다.
- 후보: ProseMirror 계열(Tiptap/Milkdown, MIT) + 마크다운 직렬화. **핵심 기준은 원문 보존**: 건드리지 않은 줄은 바이트 그대로(태스크 필드 순서·이모지·공백·front matter·```tasks 블록). 바뀐 블록만 다시 쓰기.
- 판단 기준(시험판 끝에): ① 샘플 노트 열고 닫기만 해도 diff 0 ② 문단·목록·태스크 입력과 되돌리기가 자연스러움 ③ 우리 기능(완료일, 반복, 열, 쿼리 결과)과 공존 ④ 번들 크기·성능. 하나라도 안 되면 접고 기록.
- 시작은 A 배포 뒤, 계획을 이 절에 구체화한 다음.

**조사(10-31, 사용자: "렌더 보기에서 키보드 입력이 되게 할 수 있나").** 된다. 세 갈래:
1. **블록 단위 바로 쓰기(M38을 모든 블록으로).** 문단·제목·목록 항목·표·코드 블록을 클릭하면 그 블록의 원문(마크다운)이 입력칸으로 바뀌고, 저장하면 그 줄 범위만 바꿈. markdown-it이 블록마다 원본 줄 범위를 줌(10-31 확인: `heading 0-1`, `paragraph 2-4`, `list_item 5-6`, `table 9-12`, `fence 13-16`). 인용문 입력칸·원문 대조·되돌리기·다시 그릴 때 지키기를 그대로 씀. 손대지 않은 줄은 바이트 그대로라 원문 보존 걱정이 없음. Typora처럼 "쓰는 블록만 원문". 태스크 줄은 클릭이 지금 줄 고르기(M27)라 더블클릭이나 ✎로. 더 다듬으면: 칸 끝에서 `↑`/`↓`로 이웃 블록으로, 빈 줄 두 번 `Enter`로 새 블록. 규모: 작음~중간(며칠).
2. **Obsidian식 라이브 미리보기(CodeMirror 6, MIT).** 웹뷰 안에 편집기를 두고 커서가 없는 줄의 기호를 숨겨 서식처럼 보이게. 글 자체가 원문이라 보존 문제 없음. 대신 체크박스·열 표·쿼리 결과·줄 버튼을 편집기 위젯으로 다시 만들어야 함. 규모: 큼.
3. **완전 WYSIWYG(Tiptap/Milkdown, 위 원래 안).** 문서를 트리로 바꿨다 다시 쓰므로 원문 보존이 가장 어렵고(필드 순서·이모지·공백), 한글 조합 입력 문제가 잦음. Cursor의 Preview 토글이 이 방식(이미지가 `image.png` 글자로 붙던 경험). 규모: 큼, 위험 큼.
- 추천: **1부터**(위험 작고 M38 위에 바로 얹힘), 써 보고 부족하면 2를 시험판으로.
- **결정(사용자, 10-31): 1번** → M39로 개발(1.1.9). 2·3은 보류: 1번을 써 보고 "블록 사이를 오가며 길게 쓰기"가 불편하면 2를 시험판으로 검토.
- **결정(사용자, 11-01): 2번 시험판(M40).** 1번을 써 보니 블록을 먼저 골라야 하고 블록 안에서만 지우고 쓸 수 있어 불편. 세 갈래 장단점 비교는 M40에.


## M29. 원래 기능을 가로채지 않게 — 점검 결과 고치기 (1.1.5, 계획 2026-10-18, 사용자 요청)

전체 점검(단축키는 실제 VS Code macOS 단축키 편집기·설치된 확장 전부와 대조). Markdown All in One과 키 충돌 없음, 기본 미리보기 체크박스 중복 처리됨, 편집은 한 번에 되돌림.

1. **빠른 검색 키가 어디서나 동작:** `tasksmd.quickSearch` `Cmd+Shift+;`(Mac) / `Ctrl+Shift+;`(Win/Linux)에 조건(`when`)이 없어 VS Code 기본 **"브레드크럼에 포커스"**(Mac `⇧⌘;` 실측, Win/Linux `Ctrl+Shift+;`)를 코드 파일에서도 빼앗음 → 마크다운 편집기·렌더 보기·Tasks 사이드바에서만. 명령 팔레트로는 어디서나. 통합 테스트.
2. **자동완성이 태스크 줄에서 스페이스마다 뜸**(`autoSuggest.minMatch` 기본 0): 설명을 쓰다 `공백 → Enter`면 줄바꿈 대신 제안이 들어가고, 그동안 Markdown All in One의 Enter·Tab이 막힘(#41과 같은 원리) → 기본값 **2**, 그리고 영문 글자도 제안 트리거로(지금은 공백만이라 글자를 쳐도 다시 묻지 않음). 공백만으로는 안 뜨고 `du`·`pri`·`ev`처럼 키워드를 두 글자 치면 뜸. 날짜(📅 뒤)·`Ctrl+Space`는 그대로. 기존 사용자가 직접 0으로 둔 경우는 존중. 통합 테스트(공백 뒤 없음, `du` 뒤 있음, Invoke 있음).
3. **태스크 없는 폴더에서도 다 켜짐:** `workspaceContains:**/*.md`(README만 있어도)로 켜져 상태 표시줄, Cursor·VS Code 에이전트 MCP 등록(모든 AI 대화에 도구 12개), 설치·연결 알림이 코딩 프로젝트마다 뜸 → **태스크가 하나라도 있을 때만** MCP 등록·(A)(C) 알림·상태 표시줄. 인덱스가 끝난 뒤 판단, 세션 중 첫 태스크가 생기면 그때 켬. 시작 안내(B)는 그대로. 판단은 순수 함수, 단위 테스트.

### 할 일
- [x] 1 테스트(먼저 실패) → 고침
- [x] 2 테스트(먼저 실패) → 고침
- [x] 3 테스트(먼저 실패) → 고침
- [x] 실제 VS Code 확인(브라우저 VS Code: 1 ✅, 3 상태 표시줄 ✅, 3 MCP는 `serve-web`이 항상 "신뢰 안 됨"이라 신뢰 검사만 임시로 끈 빌드로 ✅ — 없음 → 첫 태스크 저장 뒤 등록). 2는 하네스에서 트리거 문자 자동 제안이 원래 안 열려(최소 0으로 둔 대조군도 안 열림, `Ctrl+Space`는 열림) 데스크톱 확인 필요
- [x] 문서(user-guide·requirements·CHANGELOG·design·점검표), 사용자 검증 방법
- [x] 사용자 데스크톱 검증(10-18): 1·3 ✅. **2 ❌** — `du`를 쳐도 목록이 안 뜸(영문 글자 트리거가 데스크톱에서도 동작 안 함, incidents #42). 사용자: "원래처럼 바로 뜨는 게 더 좋다"
- [x] 2 되돌리기: `minMatch` 기본 0, 트리거는 공백만(빈 `- [ ] ` 줄 제외(#41)는 유지). 테스트를 원래 기대로, 문서 되돌림
- **2 다시(10-19, 사용자 결정 "글자 치면 뜨기"):** 되돌린 뒤 사용자 보고 — 스페이스마다 뜨는 목록이 **한글 입력을 끊음**(`autoSuggest.enabled` 끄니 해결). 진짜 원인 확인(#42 갱신): VS Code는 글자를 쳤을 때 트리거 문자를 보지 않고 **빠른 제안(quick suggestions)** 으로만 묻는데, 마크다운은 빠른 제안이 기본 꺼짐. 그래서 글자 트리거·`isIncomplete` 모두 효과 없음(데스크톱 VS Code 테스트 호스트에서 provider 호출 로그로 확인).
  - `configurationDefaults` `[markdown]`: `editor.quickSuggestions` other on(주석·문자열 off), `editor.wordBasedSuggestions` off(문서 단어 제안이 산문마다 뜨지 않게). 사용자가 직접 정한 값이 우선.
  - `autoSuggest.minMatch` 기본 **1**: 스페이스(트리거 문자)만으로는 안 뜸. 글자는 빠른 제안이 부름(`Invoke`라 최소 글자와 무관) → 키워드에 맞는 글자면 바로 뜸, 한글은 맞는 키워드가 없어 안 뜸.
  - 실제 타이핑 통합 테스트(`type` 명령 → `acceptSelectedSuggestion`으로 목록이 떴는지 판단): 스페이스만 안 뜸, `du` 뜸, 한글 안 뜸. 고치기 전 실패 확인.
  - 남는 점: 영어로 설명을 쓸 때 `start`·`due` 같은 단어에서도 뜸 → 그 끝에서 Enter는 제안 선택(Esc 후 Enter). 문서에 적음.
- [x] 2 다시: 테스트(먼저 실패 — 스페이스만·한글·설정 3개 실패 확인) → 구현 → 문서
- [x] 2 다시: 사용자 확인(Cursor) → **❌ 자동완성이 아예 안 뜸**(10-19). Cursor 내장 `markdown-language-features`가 같은 자리에 `[markdown] editor.quickSuggestions` 전부 off를 기본값으로 넣음 — 확장끼리의 기본값 충돌이라 어느 쪽이 이기는지는 편집기마다 다름(VS Code 테스트에서는 우리가 이김). incidents #42에 추가.
- **2 세 번째(10-19):** 편집기 기본값에 기대지 않음 — 영문 글자 한 개가 입력되고 그 단어(앞 단어 포함 최대 3개)가 키워드 단어의 앞부분과 맞으면(`due`의 `d`, `every w`) 확장이 직접 `editor.action.triggerSuggest`. 기준 길이는 `max(1, minMatch)`, 그 길이가 되는 순간 한 번만. 한글·숫자·기호는 안 염(맞는 키워드가 없음 → "No suggestions" 창도 안 뜸). `configurationDefaults`의 quickSuggestions·wordBasedSuggestions는 뺌.
- [x] 2 세 번째: 테스트(먼저 실패 — `du` 실패 확인) → 구현 → 문서
- [x] 2 세 번째: 사용자 확인(Cursor, 10-19) ✅

## M40. 라이브 미리보기 시험판 (M28 2번, 계획 2026-11-01, 사용자 결정)

**요구(사용자, 11-01).** M39(블록 단위)는 "블록을 먼저 골라야 하고, 그 블록 안에서만 지우거나 쓸 수 있다"는 점이 별로. 렌더 보기에서 일반 편집기처럼 어디서든 바로 쓰고 지우고 싶다. **1.1.9는 게시하지 않고** 2번(Obsidian식 라이브 미리보기)을 시험판으로 만들어 본다.

**세 갈래 장단점(11-01 정리, 사용자 요청).**
| | 1. 블록 단위(M39) | 2. 라이브 미리보기(CodeMirror 6) | 3. 완전 WYSIWYG(Tiptap 등) |
|---|---|---|---|
| 어디서든 바로 쓰기·지우기 | ✗ 블록 선택 | ✓ | ✓ |
| 여러 블록 걸친 선택·삭제·합치기 | ✗ | ✓ | ✓ |
| 원문 보존 | ✓ 고친 줄만 | ✓ 글이 곧 원문 | ✗ 트리 → 다시 쓰기(목록 기호·빈 줄·표·이모지 필드가 바뀔 위험) |
| 지금 기능(열 표·줄 버튼·쿼리 결과) | ✓ 그대로 | △ 편집기 위젯으로 다시 만듦 | △ 노드로 다시 만듦 |
| 한글 조합 입력 | ✓ 기본 입력칸 | ✓ 대체로 좋음(Obsidian이 씀) | △ 문제 잦음 |
| 쓰는 동안 기호 | 칸 안에서 보임 | 커서 줄만 보임 | 안 보임 |
| 규모 | 작음(완료) | 큼(몇 주) | 가장 큼 |
- 1의 장점: 다른 기능과 안 부딪침, 소스와 함께 열어도 원문 대조로 안전, 가벼움. 단점: 블록 경계를 못 넘음(여러 문단 지우기·합치기·`Enter`로 다음 블록), ↑↓ 이동 없음, 태스크 줄은 ✎로.
- 2의 장점: 일반 편집기와 같은 쓰기, 원문 보존, Obsidian과 같은 경험, 편집기 기능(여러 줄 선택·되돌리기·찾기·목록 이어 쓰기)이 따라옴. 단점: 렌더 보기를 거의 다시 만듦(체크박스·열 표·지난 마감 색·✎⏩💬·＋ 태스크·쿼리 결과·표·이미지·머메이드), 큰 블록(표·쿼리)은 커서가 들어갈 때 원문/나올 때 그림 전환을 하나씩 만들어야 함, 다른 확장의 미리보기 기능(M34) 그대로 못 씀, 번들 몇백 KB, 화면이 편집기에 가까움, 데스크톱 웹뷰 키 처리(48·49번)를 편집기 전체로.
- 3의 장점: 기호가 전혀 안 보이는 문서 편집기, 표 편집 쉬움. 단점: 원문 보존 위험이 가장 큼(이 확장은 Obsidian과 같은 파일을 씀 — 치명적), 태스크 필드를 깨뜨릴 위험, 한글 조합 문제, Cursor Preview 토글(`image.png` 사례)과 같은 계열.

**방식.**
- **브랜치 `m40-live-preview`에서.** main(M39까지, 1.1.9 미게시)은 그대로. 시험판이 판단 기준을 넘으면 합치고, 못 넘으면 기록하고 접음.
- **렌더 보기와 나란히 새 편집기 "라이브 보기"**(`tasksmd.live`, 명령 `Tasks: 라이브 보기로 열기`). 렌더 보기를 바꾸지 않아 둘을 비교할 수 있고 접기도 쉬움. 합칠 때 렌더 보기를 대신할지 정함.
- **구조:** 사용자 정의 텍스트 편집기(CustomTextEditor) + 웹뷰 안 CodeMirror 6(MIT: `@codemirror/state`·`view`·`commands`·`language`·`lang-markdown`·`search`). 편집기의 글이 곧 파일 원문. 웹뷰의 변경(from·to·insert)을 호스트가 `WorkspaceEdit`로 그대로 적용, 다른 곳(소스 편집기·AI·우리 명령)에서 바뀌면 호스트가 전체 글을 보내고 웹뷰가 앞뒤 공통 부분을 뺀 최소 변경으로 반영(커서 유지). 어긋남(길이 불일치)을 알아채면 전체 글로 다시 맞춤.
- **꾸미기(라이브 미리보기):** 마크다운 구문 트리로 커서가 없는 줄의 기호를 숨기고 서식만. 커서가 있는 줄(선택 범위)만 기호가 드러남.

**1단계(시험판 범위).**
- 제목(`#` 숨김, 크기), 굵게·기울임·취소선·인라인 코드(기호 숨김), 링크(주소 숨기고 글만, `Cmd/Ctrl+클릭`으로 열기 — 기존 `doc/link`), 목록 글머리(`•`), 인용문(왼쪽 줄), 가로줄, 코드 블록(고정폭 배경).
- 태스크: `- [ ]` → 체크박스 위젯, 클릭하면 기존 완료 전환(완료일·반복 그대로, 호스트 `toggle`). 필드는 글자 그대로(색은 2단계).
- 키: 복사·붙여넣기·잘라내기는 VS Code로(48번), 되돌리기·다시 하기·모두 선택·찾기(`Cmd+F`)는 편집기 안에서, `Cmd+S` 저장은 VS Code로. 한글 조합·받아쓰기·이모지 창.
- 렌더 보기 토글 줄에 `라이브` 추가는 2단계(1단계는 명령으로 열기).

**2단계(1단계 판단 뒤).** ```` ```tasks ```` 쿼리 결과 위젯(커서가 들어가면 원문), 표 위젯, 이미지, 태스크 필드 색(지난 마감 붉게)·열 맞춤, 줄 버튼(✎⏩💬), front matter 접기, 다른 확장 미리보기(머메이드).

**판단 기준(1단계 끝).** ① 열고 닫기만 해서는 파일이 안 바뀜, 쓴 곳만 바뀜 ② 한글 조합·받아쓰기·이모지 창이 소스 편집기처럼 ③ 같은 노트를 소스 편집기와 동시에 열고 양쪽에서 써도 글이 깨지지 않음 ④ 태스크 체크(완료일·반복)가 지금처럼 ⑤ 1,000줄 노트에서 타이핑이 밀리지 않음 ⑥ 번들 크기 증가 확인. 하나라도 안 되면 원인을 적고 판단.

### 할 일
- [x] 의존성(devDependencies, 번들에 들어감): `@codemirror/state`·`view`·`commands`·`language`·`lang-markdown`·`search`, `@lezer/highlight`·`@lezer/common`(모두 MIT). 브랜치 `m40-live-preview`
- [x] 순수 함수 `minimalChange`·`applyChanges`(`webviews/live/sync.ts`, 이모지 반쪽 안 자름) + 단위 테스트
- [x] 호스트 `LiveView.ts`: `LiveSync`(변경을 순서대로 적용, 다른 곳의 변경은 전체 글로, 길이가 어긋나면 다시 맞춤), 체크박스 → `toggle`, 링크 열기, 노트의 줄 끝(CRLF)을 편집기에 알림 + 통합 테스트 4개
- [x] 웹뷰 `live/main.ts`·`decorations.ts`·`keys.ts`: 꾸미기는 순수 함수 `liveDecos`(테스트 5개), 키 규칙 `keepKey`(테스트)
- [x] 브라우저 VS Code 확인(11-01): 타이핑·저장·체크박스(✅ 완료일)·되돌리기·커서 줄 원문 표시. 여기서 찾아 고친 문제 3개(incidents 50): ① 편집기가 Cmd 없는 키를 다 막아 **F1·Ctrl+Tab이 VS Code에 안 감** ② 빠른 타이핑 뒤 되돌리기가 **자기 반향으로 되돌려짐**(호스트가 '내가 만든 글'을 하나만 기억) ③ 편집기 키맵이 먼저 처리한 `Cmd+Z`가 VS Code에도 가서 **노트를 한 번 더 되돌림**(키 거르기를 최우선 순위로)
- [x] 판단 기준 중간 점검: ① 쓴 곳만 바뀜(시험에서 확인) ④ 체크 ✅ ⑥ 번들 `live.js` 525KB(압축, 렌더 보기 웹뷰 전체보다 큼 — `lang-markdown`이 HTML 언어 지원까지 끌고 옴). ②한글·③동시 편집·⑤1,000줄은 Cursor에서
- [x] 사용자 확인 1차(11-01, Cursor): 편집 메뉴 단축키(`Cmd+Z`·`Cmd+F` 등) 됨. **우리 단축키(`Cmd+Shift+C`·`Option+C`·`Option+Shift+C`)가 하나도 안 됨, 쿼리 결과가 안 보임, 이모지 창이 안 뜸**
  - 원인: 우리 단축키의 조건이 `editorTextFocus`(텍스트 편집기)·`activeCustomEditorId == tasksmd.rendered`라 라이브 보기에서는 안 걸림. 게다가 Option 조합은 편집기가 막음(Option+C는 macOS에서 `ç` 입력 키).
  - 고침: 라이브 보기가 직접 처리 — `Option/Alt+C` 커서 줄 완료 전환(호스트 `toggle`), `Cmd/Ctrl+Shift+C` 선택한 줄 체크박스(core `toggleCheckboxLine`, 편집기 안 변경이라 되돌리기 됨), `Option/Alt+Shift+C` 커서 줄로 만들기/편집 대화상자(`tasksmd.live.editLine`). 빠른 검색·렌더 보기 키의 조건에 `tasksmd.live` 추가.
  - 쿼리: 2단계에서 당겨옴 — ```` ```tasks ```` 블록을 결과 상자로(호스트가 블록별 HTML, 문서·인덱스가 바뀌면 다시), 커서가 블록에 들어가면 원문. 결과의 체크박스·링크 동작, 그 밖을 누르면 쿼리 원문으로. 블록 찾기는 순수 함수 `findQueryBlocks`(테스트).
  - 이모지 창(`Ctrl+Cmd+Space`): 키는 막지 않고 앱으로 가는데 안 뜬다는 보고 — 원인 미확인(브라우저 시험으로는 macOS 이모지 창을 띄울 수 없음). 사용자에게 다시 확인과 `편집 › 이모지 및 기호` 메뉴로 시험을 부탁
- [x] 브라우저 VS Code 확인(11-01): 쿼리 상자 23줄, `Option+C` → `✅ 2026-11-01`, `Cmd+Shift+C` → `- [ ] 그냥 줄`, `Option+Shift+C` → 만들기/편집 탭
- [x] 사용자 확인 2차(11-01): 단축키·쿼리 됨(보고 없음). **이모지 창은 소스 보기에서만 되고 렌더 보기·라이브 보기 모두 안 됨**(10-31 인용문 칸에서는 됐음). 요청: 라이브 보기 쿼리도 렌더 보기처럼 열(설명·마감일·생성일…)로
  - 쿼리 열: 호스트가 렌더 보기와 같은 열 렌더(`columns: true`)에 제목 줄을 붙이고, 렌더 보기의 열 숨기기·너비 설정을 따름. CSS는 렌더 보기 규칙을 결과 상자 범위로 복사(시험판이라 복사 — 합칠 때 공용 스타일로 뺄 것). 열 숨기기·너비 조절 UI는 렌더 보기에서만
  - 이모지 창(실험): 됐던 빌드(01ab0ef)와 지금의 차이 중 키와 상관있어 보이는 것은 웹뷰 옵션 `enableFindWidget`(01ab0ef에 켜졌다가 e9eb23c에서 우리 찾기 칸으로 바꾸며 끔)뿐 → 렌더 보기·라이브 보기 모두 다시 켬(`Cmd+F`는 우리가 먼저 받으므로 VS Code 찾기 창은 안 뜸). 원인이 맞는지는 사용자 확인으로 판단
- [x] 사용자 확인 3차(11-01): 쿼리 열 됨. **이모지 창은 렌더 보기·라이브 보기 모두 여전히 안 됨** → `enableFindWidget`은 원인이 아님, 다시 끔. 소스 보기(일반 텍스트 편집기)에서만 됨 — 웹뷰 안에서는 macOS 이모지 창(편집 메뉴의 시스템 항목)이 글 입력칸에 닿지 않는 것으로 보임(웹뷰는 별도 프로세스의 iframe). 10-31 "인용문 칸에서 됨" 보고와 어긋나는 점은 미해결. 대안 검토: 라이브 보기에 `:이름` 이모지 자동완성(우리 것)
- **사용자 요청(11-01): 라이브 보기에서 렌더 보기 기능을 다 되게.** 차이 목록(2단계 계획):
  - A. 쿼리 열 머리 조작: ✕ 열 숨기기·＋ 다시 보이기, 열 너비 끌기·더블클릭 맞춤·←/→ 키(렌더 보기와 같은 설정 공유)
  - B. 위 도구 줄: 정렬(문서 순·마감일·생성일·우선순위·긴급도)·보기(전체·오늘까지·이번 주…)·열 메뉴, `렌더 | 라이브 | 소스` 전환 버튼
  - C. 노트 본문의 태스크 줄을 열로(마감·생성·완료·기타, 지난 마감 붉게, 상대 날짜 툴팁, 태그를 설명 뒤로) — 커서가 없는 줄만, 커서 줄은 원문. 노트 목록 위 열 머리
  - D. 태스크 줄 버튼 ✎ 편집·⏩ 미루기·💬 메모(본문과 쿼리 결과), 태스크 더블클릭 → 편집 대화상자, 쿼리 결과의 메모 펼치기(💬 N)
  - E. ＋ 태스크 추가 줄(목록 끝)·태스크 줄에서 Enter로 다음 태스크(편집기라 대부분 이미 됨 — `- [ ] ` 이어 쓰기 확인)
  - F. 이미지 표시, 표를 표로(커서가 들어가면 원문), front matter 흐린 상자, 다른 확장 미리보기(머메이드 등, M34)
  - G. 설정 반영: `rendered.fieldStyle`·`fieldsAlign`, 기본 편집기로 쓰기(`workbench.editorAssociations`)
  - 이미 됨: 체크박스, 쿼리 결과(열), 링크·`#제목` 이동(Cmd+클릭), 찾기(Cmd+F), 단축키, 글자 크기·줄 간격·최대 폭
- **결정(사용자, 11-01): 라이브 보기가 렌더 보기 기능을 모두 갖게, 순서 A → B → D → C → F → E·G.** 이모지 자동완성은 하지 않음.
  - **왜 다 맞추나:** 라이브 보기가 렌더 보기를 대신할 수 있어야 시험판을 합칠 수 있음(한 노트를 보는 방식이 둘이면 사용자가 매번 골라야 하고, 기능이 다르면 "여기선 되고 저기선 안 되는" 혼란). 렌더 보기 사용자가 잃는 것이 없어야 함.
  - **왜 이 순서인가:** ① A·B(쿼리 열 머리·도구 줄)는 렌더 보기 코드와 순수 함수(`columns.ts`·`view.ts`)를 거의 그대로 쓰고, 쿼리 결과는 편집기의 글과 따로 그려지는 상자라 위험이 작음 — 빨리 차이를 줄임. ② D(✎⏩💬 버튼)는 이미 있는 호스트 명령(편집·미루기·메모)에 붙이기만 하면 되고 매일 쓰는 기능. ③ C(본문 태스크 줄을 열로)는 편집기 안의 글 줄 모양을 바꿔야 해서 가장 크고 위험(커서·선택·한글 입력과 부딪칠 수 있음) — 앞의 것을 끝내고 집중. ④ F(이미지·표·front matter·머메이드)는 보기 좋게 하는 것이라 그다음. ⑤ E·G는 대부분 이미 되거나 설정 연결이라 마지막.
  - **진행(11-01):** A 완료(쿼리 열 머리: ✕·＋·끌기·더블클릭 맞춤·←/→·Home, 렌더 보기와 같은 설정 — 브라우저 확인). B 완료(도구 줄: 정렬·보기는 **쿼리 결과 상자에** 적용 — 본문은 편집 중인 글이라 순서를 바꾸지 않음, 본문 태스크 줄 숨기기는 C에서; 열 메뉴; `렌더 | 라이브 | 소스` 전환, 렌더 보기에도 `라이브` 버튼). B를 하다 렌더 보기 버그 발견·수정: 날짜 범위 `보기`가 쿼리 결과 줄을 모두 숨김(incidents 51)
  - **진행(11-01):** D 완료 — 노트 본문 태스크 줄 끝(마우스를 올리면)과 쿼리 결과 줄에 ✎ 편집·⏩ 미루기(마감·예정일이 있을 때)·💬 메모, 본문에는 ＋ 아래에 태스크. 본문의 💬·＋는 편집기 안에서 바로 줄을 넣고 커서를 둠(그 태스크의 메모·하위 줄 다음, 되돌리기 됨) — 렌더 보기처럼 입력칸을 따로 띄우지 않음. 쿼리 결과의 💬는 줄 아래 입력칸(Enter 저장). 쿼리 결과 줄 더블클릭 → 편집. 본문 태스크 더블클릭은 편집기의 낱말 선택이라 그대로(✎ 사용). 브라우저 확인
  - **사용자 확인(11-01): A 됨.** 고침 두 가지: ① 마지막 열(기타 필드) 값이 상자 밖으로 넘침 → 열 안의 배지를 칸 폭에서 `…`로 자름(렌더 보기에도 같은 규칙). ② 쿼리 결과 줄을 한 번 누르면 쿼리 원문이 열려 불편 — 렌더 보기처럼 **한 번 클릭은 아무 일 없음, 줄 더블클릭은 편집 대화상자, 열 제목 줄(또는 결과 줄이 없는 상자) 더블클릭은 쿼리 원문**(사용자 제안, 제목 줄에 안내 툴팁). 또 D에서 결과 줄 더블클릭 처리를 체크박스 위젯에 잘못 붙였던 것을 바로잡음. 브라우저 확인
  - **사용자 보고(11-01): 쿼리 결과의 💬 입력칸이 다른 곳을 눌러도 남음** → 다른 곳을 누르면(입력칸을 벗어나면) 쓴 메모를 저장하고 칸을 닫음, 빈 칸은 그냥 닫음, `Esc`는 버림(인용문 칸과 같은 규칙). 라이브 보기는 결과 상자 안의 다른 곳을 눌러도 포커스가 옮겨지지 않아(상자가 마우스 누름을 막음) 직접 벗어나게 함. 렌더 보기의 💬 입력칸도 같은 규칙으로(전에는 글이 있으면 남았음). 웹뷰 테스트·브라우저 확인
  - **사용자 요청(11-01): 쿼리 결과의 메모를 기본으로 펼쳐 보이게**(💬로 메모를 넣으면 `💬 1`만 남고 내용이 접혀 사라진 것처럼 보였음) → `renderNotes`가 `<details open>`, `💬 N`을 누르면 접힘, 접은 줄은 결과를 다시 그려도 접힌 채(파일·줄로 기억, 렌더 보기·라이브 보기). 기본 미리보기도 펼쳐 보임. 테스트·브라우저 확인
  - **사용자 요청(11-01): 쿼리 결과의 메모 모양과 고치기·지우기.** "메모가 💬 아이콘 아랫줄에 따로 나오는 게 별로, 쓴 메모를 고치거나 지울 수도 있어야 함." 계획:
    - 모양: `💬 N`은 설명 바로 옆에 작게(펼쳐도 그 자리), 메모는 설명 아래에 한 줄씩 `💬 메모`로 — 노트 본문의 메모 줄과 같은 모양. `<details>`를 버리고 숫자 칩 + 목록으로, 접기는 웹뷰가 줄에 클래스를 붙여서(기본 미리보기는 늘 펼친 채, 칩은 표시만).
    - 고치기·지우기: 메모 줄에 마우스를 올리면 `✎`·`✕`. `✎`는 그 자리 입력칸(Enter·바깥 클릭 저장, Esc 취소), `✕`는 그 메모 줄을 지움. 호스트는 그 태스크의 메모 목록을 바꿔 `update(task, {}, notes)`(파일에서는 메모 줄만 바뀜). 렌더 보기·라이브 보기의 쿼리 결과, 렌더 보기 본문의 메모 줄에도. 라이브 보기 본문의 메모는 편집기 글이라 그대로 고침
  - 위 메모 계획 완료(11-01): `renderNotes`가 `<details>` 대신 `💬 N` 칩 + `💬` 줄 목록(`data-tfm-note`·`data-tfm-note-text`), 본문 메모(`markNotes`)도 같은 속성. 웹뷰 공용 `webviews/shared/notes.ts`(접기 기억, ✎ 그 자리 입력, ✕), 호스트 `TaskEditService.editNote`(그 태스크의 메모 목록을 바꿔 `update`). 단위·웹뷰·통합 테스트, 브라우저 확인
  - **사용자 확인(11-01): 메모 접기·펴기·고치기·지우기 됨.** 고침: ① 메모가 있는 줄에서 ✎⏩💬 버튼이 메모 목록 아래로 내려감(설명 칸 끝에 붙였기 때문) → 메모 목록 앞, 태스크 줄에(렌더 보기도). ② "살짝 늦다" → 보기에서 한 변경(체크·메모 고치기·지우기·더하기) 뒤에는 기다림 없이 바로 다시 그림(전에는 타이핑·인덱스용 대기 0.3~0.4초 + 그리기), 고친 메모는 다시 그려지기 전에도 새 글로 흐리게 보임. 브라우저에서 Enter → 새 메모가 그려지기까지 45ms
  - 마크다운 표를 표로 보기(사용자 질문 11-01): 계획 F에 이미 있음(커서가 표에 들어가면 원문)
  - **C 설계(11-01, 개발 전).** 렌더 보기 본문처럼 노트의 태스크 줄을 열로:
    - 호스트가 노트의 태스크 줄마다 렌더 보기와 같은 열 HTML(설명·우선순위·태그 | 마감 | 생성 | 완료 | 기타, 지난 마감 붉게, 상대 날짜 툴팁)과 정렬·보기용 데이터를 만들어 보냄(`live/rows`, 줄 글로 찾음 — 글이 바뀐 줄은 새 HTML이 올 때까지 지금 모양).
    - 커서가 없는 태스크 줄: 체크박스 뒤를 그 열 칸들로 바꿔 보임(✎⏩💬＋는 설명 칸 안). 커서가 들어간 줄은 원문. 칸을 누르면 그 줄로 커서가 가서 원문이 됨.
    - 노트의 맨 바깥 태스크 목록 위에 열 머리(쿼리와 같은 ✕·＋·너비 조절, 같은 설정).
    - 도구 줄 `보기`가 본문 태스크 줄에도: 범위 밖 줄은 숨김(커서가 있는 줄은 숨기지 않음), 숨긴 수에 더함. `정렬`은 본문 순서를 바꾸지 않음(글이므로) — 쿼리 결과에만.
  - **C 완료(11-01):** 호스트 `live/rows`(태스크 줄 글마다 렌더 보기와 같은 열 HTML + 보기 필터 데이터, 문서·인덱스가 바뀌면 다시), 웹뷰 `RowWidget`(커서가 없는 줄의 체크박스 뒤를 열 칸으로, ✎⏩💬＋는 설명 칸 안, 칸을 누르면 그 줄로 커서 → 원문), 맨 바깥 태스크 목록 위 열 머리(쿼리 머리와 같은 조작·설정), 보기 필터가 본문 태스크 줄도 숨김(하위가 맞으면 남김, 메모는 태스크를 따라감, 커서 줄은 안 숨김, 숨긴 수 합산). 덤: 태스크 바로 아래 메모 줄은 `💬`·흐린 글씨(렌더 보기와 같게), 지난 마감은 붉게. 체크박스를 머리의 첫 열 폭 상자에 넣어 칸이 머리와 맞음. 테스트 + 브라우저 확인(열 3줄·머리 1개, 기한 초과 → 1줄 보임·3개 숨김)
  - **필드 없는 체크리스트는 열로 안 보이기(11-02, 사용자 요청):** 태스크를 쓰지 않는 문서(`- [ ] 답변:` 같은 결정 요청 목록)도 렌더·라이브 보기에서 열 머리가 붙던 문제. 세 안(① 필드 있는 목록만 열 ② 전역 필터 ③ 문서별 끄기) 중 ①을 고름 — 설정 없이 자동이고 두 보기에 같은 규칙. 판단 단위는 **맨 바깥 목록 하나**: 그 안(하위 포함) 태스크 하나라도 날짜·우선순위·반복·ID·의존·완료 시 동작을 가지면 목록 전체가 열, 아니면 `tfm-plain`(체크박스만, 줄 구분선 없음, 정렬·보기 필터 제외). 태그는 안 침(`#123` 같은 글이 우연히 태그가 되는 체크리스트가 있어서). 렌더: markdown-it 토큰에서 목록 단위로 두 번 훑음. 라이브: `listGroups`(줄 단위 근사 — 빈 줄은 뒤에 목록이 이어질 때만 같은 목록, 들여쓰지 않은 글·제목이 끊음, 코드 블록 제외)와 호스트 행의 `fields`로 같은 판단. 단점: 날짜를 아직 안 붙인 새 태스크 목록도 체크리스트로 보임(날짜 하나 붙이면 열). 필요하면 나중에 `자동/항상/안 함` 설정. 테스트(`hasTaskFields`·`listGroups`·플러그인) + 브라우저 확인(라이브: 열 3줄·머리 1개·체크박스 5개, 렌더: Q20·Q21 머리 없음)
  - **렌더 보기 새 태스크 입력칸(11-02, 사용자 보고):** 글을 쓴 채 다른 곳을 누르면 칸이 그대로 남음 → 쓴 내용을 Enter처럼 넣고 칸을 닫음(다음 입력칸은 열지 않음), 빈 칸은 그냥 닫음. 체크리스트 아래 `＋ 태스크 추가` 줄은 그대로 둠(사용자). 브라우저 확인
  - **F 설계(11-02, 개발 전).** 커서가 없는 블록을 렌더 보기처럼 그림 — 커서(선택)가 블록 줄에 들어가면 원문:
    - **호스트가 그려 주는 블록(`live/blocks`)**: 호스트가 렌더 보기와 같은 markdown-it(다른 확장의 플러그인 포함, M34)으로 노트를 훑어 블록을 찾고 HTML을 만들어 보냄 — 쿼리 결과(`live/queries`)와 같은 방식, 블록 원문 글로 찾음(글이 바뀐 블록은 새 HTML이 올 때까지 원문). 같은 렌더러를 써야 렌더 보기와 모양이 같고, 링크·인라인 서식·확장 미리보기가 그대로 됨.
      - **표**: 맨 바깥 GFM 표 → 표 상자. 칸을 누르면 그 줄로 커서 → 표 전체가 원문(Obsidian처럼 칸마다 고치는 것은 하지 않음 — 크고 위험, 원문에서 고침).
      - **front matter**: 맨 위 `---` 블록 → 렌더 보기의 흐린 키·값 상자(`rv-frontmatter`). 누르면 원문.
      - **다른 확장 미리보기**(머메이드 등): 코드 블록 중 렌더러가 보통의 `<pre><code>`가 아닌 것을 낸 블록만 그 HTML로 보이고, 렌더 보기처럼 그 확장의 스크립트·CSS를 웹뷰에 싣고 그린 뒤 `vscode.markdown.updateContent`를 보냄. 보통 코드 블록은 지금처럼 편집기 글(고쳐 쓰기 쉬움). 블록을 누르면 원문.
    - **이미지**: `![대체글](경로)` — 커서가 없는 줄에서는 이미지로(그 줄의 원문은 숨김), 상대 경로는 노트 폴더 기준으로 웹뷰 주소로 바꿈(호스트가 노트 폴더의 웹뷰 주소를 알려 줌, 웹뷰가 읽을 수 있는 폴더에 작업 공간·노트 폴더 추가). 웹 주소·data 주소는 그대로. 누르면 그 줄로 커서 → 원문.
    - 왜 웹뷰에서 직접 그리지 않나: 표·확장 미리보기는 markdown-it과 다른 확장의 플러그인이 호스트에 있어서. 이미지는 경로 바꾸기만이라 웹뷰에서.
    - 순서: 블록 틀(`live/blocks`) + 표 + front matter → 이미지 → 확장 미리보기. 각 단계 테스트 + 브라우저 확인.
  - **F 완료(11-02):** 호스트 `liveBlocks`(renderDocument.ts — front matter, 맨 바깥 표, 다른 확장이 그리는 코드 블록: 렌더러 결과가 `<pre><code`가 아닌 것)와 `live/blocks`(원문 글 + HTML, 문서·인덱스가 바뀌면 다시). 웹뷰 `findBlocks`(원문과 같은 줄 묶음을 찾음)·`blockField`(커서가 블록에 있으면 원문)·`BlockWidget`(표는 누른 줄로 커서 — 머리 줄은 첫 줄, 본문 줄은 `|---|` 다음부터; Cmd/Ctrl+클릭은 링크 열기; 확장 미리보기는 그린 뒤 `vscode.markdown.updateContent`). 이미지: `liveDecos`의 `image`(커서 없는 줄) → `ImageWidget`, 상대 경로는 호스트가 준 노트 폴더 웹뷰 주소 기준. 웹뷰가 읽는 폴더에 노트 폴더·작업 공간·다른 확장 폴더 추가, 다른 확장의 스크립트·CSS를 렌더 보기처럼 실음(`borrowed`를 렌더 보기와 공유). 열 때 커서를 front matter 아래에 둠(맨 위면 front matter가 원문으로 보여서). 테스트(`liveBlocks`·`findBlocks`·이미지) + 브라우저 확인(front matter 상자·표·이미지, 표 줄 클릭 → 원문). 머메이드는 브라우저 시험 환경에 확장이 없어 단위 테스트(대신 그리는 플러그인)로만 확인 — Cursor에서 사용자 확인 필요. 남은 점: 원문으로 연 표의 다른 줄은 굵게·링크 표시가 숨겨진 채(커서 줄만 원문) — 필요하면 표 전체를 원문으로
  - **사용자 확인(11-02): 표 됨.** Mermaid가 처음엔 어긋나 보이고 원문을 봤다 닫아야 제대로 나옴 → 상자가 화면에 붙은 뒤 한 번 알리고, 높이가 바뀌면 다시 재게 함(incidents 52). Mermaid는 **우리가 그리지 않고** 설치된 Mermaid 확장의 플러그인·스크립트를 빌려 씀(M34, 렌더 보기와 같음). 샘플 노트(`examples/샘플-태스크.md`, 커밋 안 함)에 front matter·그림·Mermaid 예시를 넣음 — 그 파일 맨 위 front matter가 `## tags: [샘플]` 제목으로 바뀌어 있었음(원인 모름: `tags: [샘플]` + `---`는 마크다운에서 제목이 되는 모양이라, 어디선가 첫 `---` 줄이 지워진 것으로 보임 — 다시 생기면 조사)
  - **사용자 확인(11-03): Reload 뒤 Mermaid 바로 그려짐.**
  - **E·G 설계(11-03, 개발 전).**
    - **E. ＋ 태스크 추가 줄:** 노트의 맨 바깥 목록 중 태스크가 있는 목록(체크리스트 포함 — 렌더 보기와 같음) 끝에 흐린 `＋ 태스크 추가` 줄. 누르면 그 목록 마지막 줄 다음에 `- [ ] `(목록의 글머리 기호, 번호 목록이면 다음 번호)을 넣고 커서를 둠 — 편집기 안이라 입력칸을 따로 띄우지 않고 바로 씀(D의 ＋와 같은 방식, 되돌리기 됨). 태스크 줄 끝에서 `Enter`는 CodeMirror 마크다운 키(`insertNewlineContinueMarkup`)가 `- [ ] `를 이어 줌 — 확인만.
    - **G. 설정 반영:**
      - `tasksmd.rendered.fieldsAlign`: `columns`(기본)일 때만 열·열 머리·`열` 메뉴. 아니면 본문 태스크 줄은 원문(체크박스만 그림), 쿼리 결과는 렌더 보기처럼 열 없이. 설정을 바꾸면 열린 라이브 보기에 바로 반영.
      - `tasksmd.rendered.fieldStyle`: 본문 열·쿼리 결과에 렌더 보기와 같은 규칙으로(이미 본문 열에는 반영) — 바꾸면 바로 반영.
      - 글자 크기·줄 간격·최대 폭(`rendered.fontSize`·`lineHeight`·`maxWidth`): 바꾸면 열린 라이브 보기에 바로 반영(지금은 다시 열어야 함).
      - 기본 편집기: `Tasks: 렌더 보기를 기본 편집기로` 선택지에 `라이브 보기(시험판)`를 더함(`workbench.editorAssociations`의 `*.md`). 렌더 보기의 "태스크 없는 노트는 소스로" 규칙은 라이브 보기에 두지 않음(라이브 보기는 그 자체로 편집기).
  - **E·G 완료(11-03):** E — 태스크가 있는 맨 바깥 목록 끝에 `＋ 태스크 추가`(`AddRowWidget`, 목록의 글머리 기호·다음 번호로 `- [ ] ` 줄을 넣고 커서). 태스크 줄 끝 `Enter`는 원래 `- [ ] `를 이어 줌(확인). G — `fieldsAlign`이 `columns`가 아니면 본문 열·열 머리·`열` 메뉴 없음, 쿼리 결과는 열 없이(`live/queries`의 `layout`, 웹뷰 `fields-plain`); `fieldStyle`은 렌더 보기와 같은 규칙; 두 설정과 글자 크기·줄 간격·최대 폭은 바꾸면 열린 라이브 보기에 바로(`live/style` + CodeMirror `Compartment`). `Tasks: 렌더 보기를 기본 편집기로`에 `라이브 보기(시험판)` 선택지. 브라우저 확인(＋ 3곳, ＋ → 쓰기 → Enter → 두 줄이 파일에; 설정 `right`·18px → 열 0·머리 0·18px, 되돌리면 열 3·머리 2·14.5px). **이로써 렌더 보기 기능 맞추기(A~G) 끝** — 남은 것: 합칠 때 공용 모듈 정리, 사용자 확인
  - **합칠 때 할 일:** 시험판이라 렌더 보기의 CSS·열 머리 코드를 라이브 보기에 복사해 씀 → 합칠 때 공용 모듈로 빼기.
- **이모지 창 조사(11-01, 사용자: "Claude Code 채팅창에서도 안 된다").** Claude Code 채팅창도 VS Code 웹뷰 → **우리 확장 문제가 아니라 Cursor·VS Code 웹뷰 공통 한계**로 판단. 근거: 같은 앱의 일반 편집기·Copilot 채팅창(웹뷰가 아닌 VS Code 자체 화면)에서는 되고, 웹뷰 안 입력칸에서만 안 됨(Claude Code VS Code 확장에 같은 요청이 올라와 있음 — 'Allow emoji input in VS Code extension chat input field', Copilot 창에서는 된다는 내용). 짐작되는 원리: `Ctrl+Cmd+Space`는 macOS가 앱의 편집 메뉴에 넣는 '이모지 및 기호' 항목이고, 그 창은 앱의 기본 글 입력 대상(메인 창)에 글을 넣으려 함 — 웹뷰는 별도 프로세스의 iframe이라 그 입력 대상이 되지 못함. 확장 코드로 고칠 길은 찾지 못함. 우회: 메뉴 막대의 입력 메뉴 → '이모지 및 기호 보기'에서 이모지를 웹뷰로 끌어다 놓기(다른 앱에서 알려진 우회, 확인 필요), 또는 소스 보기에서 입력.
- 참고: 11-01 통합 테스트 중 타이핑 테스트 9개가 main에서도 똑같이 실패(테스트 창이 키보드 포커스를 잃음 — incidents 46과 같은 환경 문제). 다시 돌려 확인할 것


### 렌더 보기와 항목별 대조 (11-04, 사용자: "라이브 보기가 이상한 게 왜 이렇게 많냐")

제보를 하나씩 기다리지 않고, 문법을 모은 노트(`audit.md`)를 두 보기로 열어 화면을 대조했다. 찾은 것과 고칠 것:

- [x] **빈 태스크 줄 하나로 라이브 보기의 서식이 멈춤(가장 심각):** `- [x] `처럼 내용 없는 줄의 열 위젯 범위가 비어 CodeMirror가 `Invalid range for replacement decoration`을 던지고 플러그인이 꺼짐 → 그 뒤로 스크롤한 곳은 `###`, `- [ ]`가 그대로. 빈 줄은 위젯을 끼워 넣고, 장식 하나가 실패해도 나머지는 그리게.
- [x] **`[/]` `[-]` `[>]` 등 상태:** 편집기의 Markdown 파서는 `[ ]`·`[x]`만 태스크로 봄 → 열에서 빠지고 `[/]`가 링크로 그려짐. 줄의 글로 판단(메모 판단도).
- [x] **체크 표시를 렌더 보기와 같게:** 호스트가 계산(`[X]`는 미완료, `[-]`는 체크·취소선).
- [x] **표시가 다른 목록은 다른 목록:** `-` → `*` → `+`, `1.` → `1)`에서 렌더 보기처럼 머리줄·추가 줄을 따로(`listGroups`).
- [x] **중첩:** 자식 줄이 줄바꿈되어 칸이 깨짐 → 들여쓰기를 여백으로 바꿔 렌더 보기처럼 칸을 맞춤. 번호 메모도 💬.
- [x] **글 안의 표시:** `<url>`의 꺾쇠, 줄 끝 `\\`, setext 제목의 `---` 숨김. 정의 없는 `[글자]`·`[^1]`은 링크가 아닌 글로. `[글][ref]`는 정의를 찾아 열림.
- [x] **코드:** 언어 있는 울타리의 상자 모양, 울타리 없는 코드의 `~~~` 줄 숨김(커서가 블록에 있으면 원문).
- [x] **태스크 설명 안의 서식:** 줄 칸이 `**굵게**`·`[링크](…)`를 글자 그대로 보여 줌 → 호스트가 Markdown으로 그림. 내용 없는 줄의 "(빈 태스크)"도 렌더 보기처럼 뺌.
- [x] **표·코드 위의 큰 여백:** 편집기의 `white-space: break-spaces`가 위젯 안 HTML의 줄바꿈까지 빈 줄로 그림 → 위젯은 `white-space: normal`. Mermaid 확장이 블록마다 넣는 빈 설정 요소도 숨김. VS Code가 `<pre>`와 `<code>` 사이에 공백을 넣어 "그냥 코드" 판별이 빗나가던 것도 고침.

**확인(브라우저 VS Code):** 대조 노트·샘플 노트 전체 스크롤에 오류 0건, 빈 태스크를 만들고 다른 곳을 눌러도 서식 유지, `[/]` 체크 동작, 표·그림·Mermaid 정상. 단위 879·웹뷰 74 통과.

**남은 차이(아직 안 고침):**
- [ ] 수식 `$x^2$`: 렌더 보기만 그림(라이브는 글자 그대로).
- [ ] 인용문 속 태스크(`> - [ ] …`): 라이브에서 체크박스는 보이지만 눌러도 안 바뀌고 열로도 안 나옴 — `parseTaskLine`이 이 줄을 태스크로 안 봄. 렌더 보기에서 누를 때의 동작은 아직 확인 안 함.
- [ ] 인용문 배경·중첩 인용 들여쓰기가 렌더 보기와 다름.
- [ ] 코드 블록 안 들여쓰기(`    코드`)의 앞 공백이 그대로 보임, 제목·표 앞뒤 빈 줄이 렌더 보기보다 넓음(빈 줄도 편집 가능한 줄이라서).
- [ ] `[ref]: url` 정의 줄은 라이브에서 보임(렌더 보기는 숨김) — 지우고 고칠 수 있어야 해서 그대로 둘 후보.
- [x] **아직 대조하지 않은 것:** 긴 노트 성능, 어두운 테마, 좁은 창, 정렬·보기 필터와 새 목록 구분의 조합, Cursor 데스크톱에서의 실제 동작.
- [x] **사용자 확인(Cursor, 12-05): "다 잘 돼."** 긴 노트 스크롤, 한글 입력·`Enter` 이어 쓰기, 체크·되돌리기, 세 단축키, ＋ 태스크 추가, 저장, 정렬·보기 필터, 좁은 창, 쿼리 상자·머메이드, 그리고 M39 블록 바로 쓰기까지.

### 합치기와 1.1.9 (12-05)

- **main에 합침, 라이브 보기는 "시험판" 표시 그대로 1.1.9에.** 렌더 보기는 그대로 두고 라이브 보기를 나란히 둠(대신하지 않음) — 위 남은 차이(인용문 속 태스크, 수식 등)가 있어서.
- **공용 모듈 정리(위 "합칠 때 할 일")는 1.1.9 뒤로 미룸.** 순수 계산(열 목록·너비·경계 이동)은 이미 `webviews/rendered/columns.ts` 하나를 같이 씀. 복사본은 열 머리 HTML·끌기·키·더블클릭 맞춤(`live/columns.ts` ↔ `rendered/main.ts`)과 HTML 안의 CSS(`LiveView.ts` ↔ `RenderedView.ts`, 선택자 범위가 달라 그대로 옮길 수 없음). 사용자가 확인을 마친 직후라 화면을 다시 흔들지 않고, 다음 버전에서 브라우저 대조와 함께 함.
- [x] 문서: CHANGELOG(1.1.9 한·영), README 한·영 기능 목록, user-guide 3장
- [x] main 합치기 → 시험 → vsix → (사용자) 업로드 → 태그 — 1.1.9 게시(12-05, docs/release.md)
- [ ] 1.1.10 후보: 공용 모듈 정리, 인용문 속 태스크, 수식

## M39. 렌더 보기에서 블록에 바로 쓰기 (1.1.9, 계획 2026-10-31, 사용자 결정: M28 조사의 1번)

**요구(사용자, 10-31).** 렌더 보기에서 키보드로 글을 쓰고 싶다 → 세 갈래 중 1번(블록 단위) 결정. 나중에 이미지 붙여넣기를 이 위에 얹음("다음 할 일").

**왜 1번인가(세 갈래 비교는 M28 "조사").** ① **원문 보존** — 고친 블록의 줄만 바꾸고 나머지는 바이트 그대로라, 태스크 필드 순서·이모지·공백·front matter·```` ```tasks ```` 블록이 망가질 일이 없음(3번 WYSIWYG의 가장 큰 위험). ② **이미 검증된 길 위** — M38 인용문 칸(원문 대조, 다시 그릴 때 지키기, 키·되돌리기)을 그대로 넓힘. ③ **우리 기능과 공존** — 체크박스·열 표·쿼리 결과·줄 버튼을 다시 만들 필요 없음(2번 라이브 미리보기는 모두 편집기 위젯으로 다시 만들어야 함). ④ **규모·위험이 작음**(며칠) — 3번은 한글 조합 입력 문제도 잦음. 아쉬운 점: 칸이 블록 하나씩이라 여러 블록을 이어 쓰기엔 소스가 낫고, 서식이 칸 안에서는 원문 기호로 보임(Typora와 같은 방식).

**동작(안).**
- 노트 본문의 문단·제목·목록 항목·표·코드 블록을 클릭하면 그 블록의 원문이 입력칸이 됨 — M38 인용문과 같은 칸·키(`Cmd/Ctrl+Enter`·바깥 클릭 저장, `Esc` 취소, `Cmd/Ctrl+Z`)·원문 대조·다시 그릴 때 지키기. 저장은 그 줄 범위만 바꿈(들여쓰기 그대로).
- 범위: markdown-it 블록 토큰의 `map`(10-31 확인). 목록은 **항목 단위**(하위 항목 포함), 표·코드 블록은 통째로, 인용문은 지금처럼.
- **태스크 줄은 이번엔 제외**(기본안): 클릭은 지금처럼 줄 고르기(M27), 고치기는 ✎ 대화상자. 태스크가 들어 있는 목록 항목도 제외. 써 보고 필요하면 더블클릭으로.
- 쿼리 결과·front matter·HTML 블록 제외. 링크·체크박스·버튼 클릭은 원래 동작.
- 빈 노트·블록 사이에 새로 쓰기: 처음엔 노트 끝 "+ 글 쓰기"(빈 줄을 하나 더하고 그 칸을 엶) 정도. `↑`/`↓`로 이웃 블록 이동은 다음 단계.
- 그 전에: 사용자 보고(10-31) — Cursor에서 인용문 칸에 붙여넣은 글이 바깥을 누르면 사라짐(아래 할 일). 같은 칸을 쓰므로 먼저 고침.

**설계(11-01, 개발 시작 전).**
- **표시(호스트 렌더):** markdown-it 코어 규칙이 블록 토큰에 `data-tfm-block="시작-끝"`(끝은 제외, 끝의 빈 줄 뺌)과 `data-tfm-block-text`(원문)를 붙임. 대상: 제목, 문단(목록·인용문 밖), 목록 항목(모든 깊이 — 클릭한 가장 안쪽 항목, 하위 항목 포함), 표, 코드 블록(```` ```tasks ```` 제외). 인용문 안은 M38 그대로. HTML 블록·가로줄·front matter 제외.
- **원문 ↔ 칸 글(순수 함수 `blockText`/`blockLines`):** 첫 줄의 앞 공백을 들여쓰기로 떼어 내고 각 줄에서 그만큼 뺌, 저장할 때 다시 붙임(빈 줄은 빈 줄). 목록 항목은 글머리(`- `, `1. `)까지 칸에 보임 — 원문 그대로 고침.
- **태스크 제외:** 태스크 줄(`li.tfm-task`)과 태스크를 품은 목록 항목은 칸이 되지 않음(웹뷰가 표시를 지움). 그 안의 태스크 아닌 하위 항목은 됨.
- **웹뷰:** 인용문 칸을 일반화. 블록은 원래 요소를 숨기고 바로 뒤에 칸(목록 항목이면 `li`, 그 밖은 `div`)을 넣음 — 표·목록 구조를 깨지 않게. 키·되돌리기 기록·찾기·다시 그릴 때 지키기는 인용문과 같음. 글을 드래그해 고른 뒤의 클릭은 칸을 열지 않음(복사할 수 있게). 마우스를 올리면 옅은 배경, 글자 커서.
- **호스트:** `doc/editBlock`(시작·끝·원문·새 글·`save`) → `TaskEditService.replaceBlock`(원문 대조, 바뀌었으면 알림 후 다시 그림). 인용문은 `doc/editQuote` 그대로(검증된 길을 건드리지 않음).
- **노트 끝 "+ 글 쓰기":** 빈 칸을 열고, 저장하면 노트 끝에 빈 줄 하나 띄우고 덧붙임(`doc/append`).

### 할 일
- [x] 인용문 칸 `Cmd+V`가 Cursor에서 안 됨 → 원인: 칸이 모든 키 전파를 막아, 데스크톱 웹뷰가 VS Code에 넘기는 복사·붙여넣기 키가 못 감. `Cmd/Ctrl+C·V·X`만 통과(11-01, incidents 48)
- [x] 사용자 확인(11-01): `Cmd+C`·`Cmd+V` 됨. 그러나 `Cmd+Z`·`Cmd+Shift+Z`는 안 됨(같은 이유: 데스크톱 웹뷰는 이 키를 브라우저에 맡기지 않음) → 칸 안에서 `execCommand('undo'/'redo')`로 직접 처리, `Cmd/Ctrl+A`도. VS Code로 넘기면 칸이 아니라 노트 전체를 되돌릴 수 있어 넘기지 않음
- [x] 사용자 확인(11-01): 되돌리기·목차 이동 됨
- [x] 편집 메뉴 나머지 점검(11-01, 사용자 질문): 칸이 Cmd 없는 키와 칸 전용 키(되돌리기·다시 하기·모두 선택·저장·`Cmd+Enter`·`Cmd+Shift+V`)만 멈추고 **나머지 Cmd 조합은 VS Code로**(그전엔 `Cmd+P`·`Cmd+Shift+P`·`Cmd+W`도 칸 안에서 죽어 있었음). `Cmd+S`는 인용문 저장 + 노트 디스크 저장(`doc/editQuote`의 `save`, `doc/save`). macOS의 `Ctrl+A/E/K`는 글자 이동 키라 그대로
- [x] 사용자 확인(11-01): `Cmd+S`·`Cmd+P` 됨. 그러나 **타이핑 뒤 `Cmd+Z`는 무반응**(붙여넣기 뒤는 됨) → Chromium의 `execCommand('undo')`가 Cursor 웹뷰에서 타이핑(특히 한글 조합)을 되돌리지 못함. 칸이 **자기 되돌리기 기록**을 갖게 함(`boxHistory`: 낱말·붙여넣기·지우기 단위, 한글은 글자 조합이 끝난 뒤 한 단계, 조합 중 `Cmd+Z`(keyCode 229)는 물리 키로 알아보고 조합이 끝나면 실행). 브라우저 VS Code에서 실제 타이핑으로 확인
- [x] 렌더 보기 `Cmd+F` 찾기(11-01 사용자 요청): 처음엔 웹뷰 `enableFindWidget` → Cursor에서 찾기 창은 뜨나 **찾지 못함**(브라우저판은 됨; 데스크톱은 Electron `findInFrame` 경로) → 렌더 보기가 **자기 찾기 칸**을 가짐(`webviews/rendered/find.ts`: CSS Custom Highlight로 칠하기, 개수, Enter/Shift+Enter, Esc, 다시 그려도 유지, 보기 필터로 숨은 줄 제외). VS Code 찾기 창은 끔. 브라우저 VS Code에서 확인
- [x] 사용자 확인(11-01): 타이핑 뒤 되돌리기·다시 하기, 이모지 창 입력 됨
- [x] 사용자 확인(11-01): 새 찾기 칸, 받아쓰기 됨. (`Cmd+Shift+V`로 넣은 글이 사라지던 보고는 재현 못 함 — 다시 나오면 조사)
- [x] 순수 함수 `blockText`/`blockLines`(`core/file/textBlock.ts`) + 단위 테스트
- [x] 렌더: `tfm_blocks` 규칙 + 단위 테스트(인용문 안·```` ```tasks ```` 제외)
- [x] 호스트 `doc/editBlock` → `replaceBlock`, `doc/append` → `appendText` + 통합 테스트 4개. 인용문은 `doc/editQuote` 그대로 둠
- [x] 웹뷰: `openBox`로 일반화(인용문·블록·끝에 쓰기) + 웹뷰 테스트 7개. fence는 `<pre>`로 표시 이동, 표·코드는 고정폭 칸
- [x] 브라우저 VS Code 실제 확인(11-01): 문단·하위 항목·표·＋ 글 쓰기 → 파일이 맞게 바뀜. 여기서 찾은 문제: **열린 칸을 두고 다른 블록을 누르면 부모 항목이 열림**(mousedown에서 칸이 닫혀 배치가 바뀌고 click이 공통 부모에 떨어짐) → mousedown 때의 요소로 판단
- [x] 문서(user-guide, README 한·영, CHANGELOG, design 1.23)
- [ ] 사용자 확인(Cursor)

## M38. 렌더 보기에서 인용문에 바로 쓰기 (1.1.8, 계획 2026-10-31, 사용자 요청)

**요구(사용자, 10-30).** AI가 만든 질문지 노트(`> 답변:` 아래에 빈 `>` 줄 두 개)를 렌더 보기에서 보며, 소스로 넘어가지 않고 **답변 자리에 바로 글을 쓰고 싶다.** 전체 편집(M28)이 아니라 "특정한 문구 영역"만.

**되는 이유(10-30 코드 확인).** 렌더 보기는 우리 웹뷰라 파일을 고치는 길이 이미 있다(💬 메모 `doc/addNote`, M27 `doc/insertTask`). markdown-it 토큰에 원본 줄 범위(`map`)가 있어 태스크 줄처럼(`markdownItPlugin.ts`의 `data-tfm-line`) 인용문·문단에도 줄 번호를 붙일 수 있다. VS Code 기본 미리보기(`Cmd+Shift+V`)는 확장으로 메시지를 보낼 길이 없어(D-1) 안 됨 — 렌더 보기 전용.

**결정(사용자, 10-31): A — 단, 표시 글자 없이 노트 본문의 모든 인용문.** "굳이 '답변'을 넣을 필요는 없고, 인용문이면 입력칸으로." 검토했던 다른 후보: B 콜아웃 `> [!answer]`(Obsidian 호환, 질문지 형식을 바꿔야 함), C 아무 블록이나 더블클릭(M28의 작은 버전) — C는 써 보고 필요하면.

**동작.**
- 인용문은 평소처럼 서식 있게 보이고, 마우스를 올리면 입력할 수 있다는 표시(글자 커서, 옅은 배경). **클릭하면 그 자리가 여러 줄 입력칸**으로 바뀌고 커서는 마지막 글자 뒤. 칸 높이는 글에 맞춰 늘어남.
- 칸에는 줄마다 `> `(한 단계)를 뺀 원문. 안쪽 인용(`> > …`)은 `> …`로 보임. `Enter`는 줄바꿈, **`Cmd/Ctrl+Enter`나 칸 밖으로 나가면 저장**, `Esc`는 취소. 한글 조합 중 키는 무시(`isComposing`).
- 인용문 안의 링크·체크박스·태스크 줄·버튼 클릭은 원래 동작(입력칸 안 열림).
- 저장: 호스트가 그 인용문 줄 범위만 바꿈 — 줄마다 `들여쓰기 + "> " + 글`(빈 줄은 `>`), 다 지우면 `>` 한 줄. 글이 그대로면 아무것도 안 함. 바꾸기 전에 그 범위의 원문이 웹뷰가 받은 것과 같은지 확인(달라졌으면 덮지 않고 알림 + 다시 그림). 문서 버퍼 편집이라 `Cmd/Ctrl+Z`로 되돌림.
- 입력 중에 노트가 다시 그려져도(다른 곳 수정·인덱스 갱신) 칸과 입력한 글을 지킴.
- 범위: 노트 본문, 맨 바깥 인용문(줄 앞이 공백뿐인 것 — 목록 글머리와 같은 줄에서 시작하는 `- > …`는 제외). 쿼리 결과·front matter 제외. VS Code 기본 미리보기는 해당 없음.

**함께 고치는 버그: 저장된 쿼리가 `tasksmd.exclude`를 보지 않음(10-24 발견).** `SavedQueryStore.reload`가 `.tasks/queries/*.md`를 `node_modules`만 빼고 찾아, 제외한 폴더(이 저장소의 `tests/fixtures/…/this-week.md` → 사이드바 "This week")의 쿼리도 나옴. 인덱스와 같은 제외(`tasksmd.exclude`·`files.exclude`·`.gitignore`)를 쓰고, 그 설정이 바뀌면 다시 읽음.

### 할 일
- [x] 사용자: 방식 결정(10-31, 모든 인용문·표시 글자 없음)
- [x] 버전 1.1.8로 올림(package.json, packages 3개)
- [x] 순수 함수: 인용문 줄 ↔ 입력칸 글(들여쓰기·안쪽 인용·느슨한 이어짐 줄·빈 줄·CRLF) + 단위 테스트
- [x] 렌더: 맨 바깥 인용문에 줄 범위·원문(`data-tfm-quote`) + 단위 테스트
- [x] 호스트 `doc/editQuote { start, end, expected, text }` → 편집 서비스, 원문 다르면 거부 + 통합 테스트
- [x] 웹뷰: 클릭→입력칸, 저장·Esc·IME·다시 그릴 때 지키기 + 웹뷰 테스트
- [x] 버그: 저장된 쿼리 제외 — 통합 테스트(먼저 실패 확인: 제외 뒤에도 남음) → 고침
- [x] 실제 브라우저 VS Code(1.1.8 vsix)에서 클릭→입력칸(커서 `답변:` 뒤)→한글 입력→`Cmd+Enter` 저장(파일에 `> ` 줄), `Cmd+Z` 되돌림 ✅(10-31). 입력칸에서 `Enter`로만 나눈 줄은 렌더에서 한 문단으로 이어져 보임(마크다운 규칙) — 사용자에게 물음 → 줄바꿈으로 보이게(아래 추가 항목)
- [x] 사용자 확인(Cursor, 10-31: "다 잘 된다")
- [x] **추가(사용자, 10-31): 빈 인용문에 연한 "입력".** `>`만 있고 글이 없는 인용문은 렌더 보기에서 높이가 거의 없어 누르기 어려움 → 그 자리에 연한 글자 "입력"(영어 "Type here")을 가상으로 보여 줌(파일에는 안 씀). 웹뷰에서 원문(`data-tfm-quote-text`)이 공백뿐인 인용문에 표시 + CSS `::before`, 입력칸이 열리면 숨김. 입력칸이 비어 있을 때도 같은 글자를 `placeholder`로. 웹뷰·렌더 테스트 + 브라우저 VS Code 확인 ✅(10-31: 빈 `>`에 "입력", 클릭 → 칸에도 "입력", 쓰고 저장 → `> 네, 동의합니다`)
- [x] 사용자 확인: 빈 인용문 "입력"(10-31, "Type here 잘 나온다")
- [x] **추가(사용자, 10-31): 인용문 안 줄바꿈을 렌더 보기에서 그대로.** 입력칸에서 `Enter`로만 나눈 줄이 마크다운 규칙(soft break)상 한 문단으로 이어져 보임 → 렌더 보기의 **인용문 안에서만** soft break를 `<br>`로(Obsidian처럼). 파일은 그대로, 인용문 밖 문단과 VS Code 기본 미리보기는 그대로. `tfm_quotes` core 규칙에서 인용문 안 inline 토큰의 `softbreak` → `hardbreak`. 렌더 테스트 + 브라우저 VS Code 확인 ✅(10-31: `답변: 동의합니다`⏎`둘째 줄` → 두 줄로 보임, 인용문 밖 두 줄은 그대로 이어짐)
- [x] 문서(design, user-guide, README 한·영, CHANGELOG), Tasks.md "미뤄 둔 작은 일"의 버그 항목 체크. requirements는 렌더 보기 상호작용을 FR로 나누어 적지 않아(M27도) 넣지 않음

## M37. README 위쪽에 "단축키"(처음 이름 "키 세 개") (1.1.7, 계획 2026-10-29, 사용자 요청)

사용자: "단축키로 체크박스, 태스크 완료, 태스크 생성을 쉽게 할 수 있다는 걸 README 위쪽에 보여 주고, 각각 GIF도 있으면 좋겠다." 마켓의 Details는 게시한 vsix 안의 README라 글이 바뀌려면 새 버전이 필요 → **코드 변경 없는 1.1.7로 게시**(사용자 결정). 그림은 README에 `raw/HEAD` 링크로만 들어가므로(파일은 GitHub에서 읽음) 이미 있는 GIF를 지우면 1.1.6 마켓 화면이 깨진다 → 예전 GIF 파일은 남긴다.

- 위치: 예시 태스크 코드 블록 바로 아래, "Highlights" 위. 새 절 **Three keys**(한국어 **키 세 개**): 키마다 굵은 한 줄 + GIF 한 개를 세로로. 표 안에 나란히 두면 300px로 줄어 글자가 안 보여서 세로.
- GIF 세 개(영·한 각각, `docs/images/key-{checkbox,done,dialog}[-ko].gif`): 편집기 몇 줄만 잘라 작게(폭 720px 안팎), 3~6초, 구석에 누른 키 자막(`⌘⇧C` 등).
  1. `key-checkbox` — 그냥 줄 → `Cmd+Shift+C` → `- [ ] …`, 한 번 더 → 상자 지워짐
  2. `key-done` — `Option+C` → ✅ 날짜, 반복 태스크는 다음 회차 줄이 생김
  3. `key-dialog` — 빈 줄에서 `Option+Shift+C` → 대화상자 입력 → 태스크 생김
- "Getting started" 2번: 키를 늘어놓은 긴 문장을 줄이고 새 절로 연결.
- "See it in action": 새 절과 겹치는 대화상자·반복 완료 GIF(화면 속 키도 예전 키)는 README에서 뺌. 파일은 그대로 둠(위 이유).
- 촬영은 전처럼 `code serve-web` + puppeteer(브라우저 VS Code, Cursor는 띄우지 않음). 맥 키로 찍음.

**다시 찍을 때.** 스크립트는 scratchpad `pp/keys/`(`lib.mjs`, `scenes.mjs checkbox|done|dialog`, `DEMO_LANG=ko`, `makegif.py <프레임> <출력> <폭> <x0,y0,x1,y1>`). 브라우저 VS Code는 폴더를 늘 신뢰하지 않음으로 열어 한글·이모지에 상자를 그림 → 녹화용 크롬 프로필의 **사용자 설정**에 `security.workspace.trust.enabled: false`, `editor.unicodeHighlight.nonBasicASCII/ambiguousCharacters: false`(폴더 설정은 무시됨). 2배로 찍으려면 화면 녹화 말고 `page.screenshot` 반복. 키 자막은 페이지에 넣은 `div`. 자를 영역(CSS px): 체크박스 `54,68,820,322`, 완료 `54,68,820,334`, 대화상자 `54,68,1195,585`.

### 할 일
- [x] 버전 1.1.7(package.json, packages/*)
- [x] GIF 여섯 개 — `docs/images/key-{checkbox,done,dialog}[-ko].gif`(720·800·960px, 각 9~14초, 36~160KB). 처음 찍은 것은 한글·이모지에 주황 상자, 흐림, 회색 버튼 → 다시 찍음([incidents #47](postmortems/incidents.md))
- [x] README.md·README.ko.md 고치기(새 절 끝에 단축키 바꾸는 명령과 명령 표 링크), `tests/readme.test.ts` 통과
- [x] **추가(사용자, 10-29):** 절 이름을 사용자가 **Four Shortcuts / 단축키**로 바꿈 → 네 번째로 **렌더 보기** `Cmd/Ctrl+Shift+R` 추가. GIF `key-rendered[-ko].gif`: 소스에서 `Cmd+Shift+R` → 렌더 보기에서 체크박스 하나 누름 → 다시 `Cmd+Shift+R`로 소스(그 줄이 `[x]`). "Getting started" 링크도 새 이름으로 — 렌더 보기는 표가 넓어 자를 영역 `54,68,1195,420`(960px). 사용자 요청(10-29)으로 넘어가는 사이의 빈 화면 프레임을 빼고(`DROP_BLANK=1 makegif.py`: 앞뒤보다 글자가 훨씬 적은 프레임), 렌더 보기에서 체크까지 2.4초 → 1.1초
- [x] CHANGELOG 1.1.7(문서만), release.md 1.1.7 절 → 패키지 → 사용자 웹 업로드 → 태그 푸시 → `releases/` 보관 (10-29 게시: Marketplace·Open VSX·npm)
- [x] 사용자 확인(마켓 Details에 새 절과 GIF, `\` 줄바꿈) ✅(10-30)

## M36. 줄 버튼 켜고 끄기 — TASKS 제목 줄 (1.1.6, 계획 2026-10-28, 사용자 요청)

사용자: "체크박스 뒤에 자동으로 뜨는 Done·Priority 등만 끄는 토글을 만들고 싶다. 스위치처럼." 진짜 슬라이더 스위치는 사이드바에 그릴 수 없음(확장이 쓸 수 있는 건 제목 줄 아이콘·제목 옆 글자, 목록 줄·체크박스) → 사용자 선택 **A: 제목 줄**. "기본은 꺼져 있게, 필요한 사람만 켜도록."

- 줄 버튼은 `tasksmd.codeLens.mode` 그대로 — **기본값 `cursorLine` → `off`**. 쿼리 블록 위 `▶ 결과 보기 · ? 설명`은 이 설정과 상관없이 그대로.
- TASKS 제목 줄 아이콘: 꺼져 있으면 `$(eye-closed)` "줄 버튼 보이기", 켜져 있으면 `$(eye)` "줄 버튼 숨기기"(명령 두 개, `when: config.tasksmd.codeLens.mode`로 하나만). 누르면 그 프로젝트(작업 영역 설정)에 `cursorLine` / `off`; 폴더 없이 연 창이면 사용자 설정.
- "TASKS" 옆 글자(`TreeView.description`): `줄 버튼 켬` / `줄 버튼 끔`, 설정이 바뀌면 갱신.
- 명령 팔레트: `Tasks: 줄 버튼 보이기` / `Tasks: 줄 버튼 숨기기`.

### 할 일
- [x] 테스트(먼저 실패 3개 확인): 기본은 줄 버튼 없음; 보이기 → 그 프로젝트 설정 `cursorLine`·버튼 나타남; 숨기기 → `off`; 제목 줄 메뉴 두 항목과 조건. 기존 줄 버튼 테스트는 시작할 때 켬
- [x] 구현 → 실제 확인(브라우저 VS Code: 제목 줄 맨 왼쪽 감은 눈 + "줄 버튼 끔" → 누르면 뜬 눈 + "줄 버튼 켬", 폴더 설정에 `cursorLine`) → 문서
- [x] 사용자 확인(Cursor, 배포 후 10-29) ✅

## M35. 단축키 바꾸기 (1.1.6, 계획 2026-10-28, 사용자 요청)

| 기능 | macOS | Windows·Linux | 전 (1.1.5) |
|---|---|---|---|
| 체크박스 만들기/지우기 `tasksmd.toggleCheckbox` | `Cmd+Shift+C` | `Ctrl+Shift+C` | 둘 다 `Ctrl+Shift+C` |
| 완료 표시 `tasksmd.toggleDone` (렌더 보기에서 고른 줄도) | `Option+C` | `Alt+C` | 둘 다 `Ctrl+Shift+Enter` |
| 태스크 만들기/편집 `tasksmd.createOrEdit` | `Option+Shift+C` | `Alt+Shift+C` | 맥 `Cmd+Shift+C` |

- 맥 `Cmd+Shift+C`를 체크박스와 만들기가 같이 쓰게 되는 걸 피해 만들기는 `Option+Shift+C`(사용자 결정). 맥 Cmd ↔ 윈도우 Ctrl, Alt는 같은 자리.
- 겹침 확인: 맥 `Cmd+Shift+C`는 VS Code 기본 "새 외부 터미널" — 마크다운 편집기에서만 받으므로 다른 곳에서는 그대로. `Option+C`·`Option+Shift+C`는 원래 `ç`·`Ç` 입력 — 마크다운 편집기에서 그 글자를 못 침(사용자 확인). 윈도우 `Alt+C`는 찾기 창의 대소문자 구분(찾기 창에 포커스일 때만) — 겹치지 않음. 윈도우 `Alt+Shift+C`는 1.1.5와 같음.
- 렌더 보기: 고른 줄에서 `Option/Alt+C`로 완료(`KeyC` 코드로 판단 — 맥에서 Option+C의 글자는 `ç`).
- 문서는 현재 설명만 고침(과거 기록·사고 기록은 그대로).

### 할 일
- [x] 키 테스트·렌더 보기 키 테스트를 새 키로(먼저 실패 3개 확인) → package.json·렌더 보기
- [x] 문서(README 한·영, user-guide, 시작 안내 `firstTask.md`, requirements, 점검표, 의존 안내, CHANGELOG, design), 코드 주석. README의 데모 GIF(대화상자·반복 완료) 화면 속 키 표시는 예전 키 그대로 — 다시 찍을 때 바꿈
- [x] 하는 중: 통합 테스트가 4번 중 3번 실패(매번 다른 타이핑 테스트, 묶음의 첫 테스트에서 친 글자가 안 들어감) → 타이핑 테스트가 편집기 포커스를 기다리게(`showFocused`) → 4번 모두 통과(incidents #46)
- [x] 사용자 확인(Cursor: 세 키, 렌더 보기 Option+C, 10-28) ✅
- **추가(사용자 요청 10-28): 렌더 보기 키 macOS `Cmd+Shift+R`**("맥 사용자는 Ctrl을 생각보다 안 쓴다"), Windows·Linux는 `Ctrl+Shift+R` 그대로. 겹침 확인: VS Code 기본 키 목록(`vscode://defaultsettings/keybindings.json`, macOS)에서 `shift+cmd+r`은 검색 편집기 안·문제 보고 창·내장 브라우저 창에서만 — 마크다운 편집기·렌더 보기와 안 겹침. 화면 문구(소스 버튼 설명, 기본 편집기 안내, 시작 안내)의 키도 OS에 맞게.
- [x] 렌더 보기 키: 테스트(먼저 실패) → package.json·문구(소스 버튼 설명·기본 편집기 안내 `{0}`·시작 안내) → 문서(README 한·영, user-guide, 점검표, requirements, CHANGELOG, design)
- [x] 사용자 확인(Cursor: `Cmd+Shift+R`, 배포 후 10-29) ✅

## M34. 렌더 보기에서 다른 마크다운 확장의 기능 쓰기 (1.1.6, 계획 2026-10-24, 사용자 요청)

사용자: "`Cmd+Shift+V`(기본 미리보기)에서는 머메이드가 그림으로 나오는데 `Ctrl+Shift+R`(렌더 보기)에서는 코드 그대로." 원인: 머메이드는 Cursor에 설치된 `bierner.markdown-mermaid`가 기본 미리보기에 붙인 기능이고, 렌더 보기는 자체 변환이라 적용되지 않음. 사용자 방향: "기능을 우리 확장에 다 넣지 말고 모듈화" → 머메이드를 넣지 않고, **기본 미리보기의 확장 규칙을 렌더 보기도 따른다.**

기본 미리보기의 공개 규칙(다른 확장이 쓰는 통로):
- `contributes.markdown.markdownItPlugins: true` + `activate()`가 돌려주는 `extendMarkdownIt(md)` — 변환 단계
- `contributes.markdown.previewScripts` / `previewStyles` — 화면에 넣는 스크립트·스타일
- 내용이 바뀔 때 화면에 `vscode.markdown.updateContent` 이벤트

머메이드 확장 확인(설치본 1.32.1): 변환은 `md.options.highlight`로 ```` ```mermaid ````를 `<pre class="mermaid">`로 바꾸고, 설정을 `<span id="markdown-mermaid" data-config>`로 앞에 붙임. 화면 스크립트(17MB)는 `.mermaid`를 그리고 `vscode.markdown.updateContent`에서 다시 그림 — 모두 위 규칙만 씀.

설계:
- 설치된 확장 중(우리 제외) 위 통로를 쓰는 것을 찾는 **순수 함수**(package.json만 봄) + 렌더 보기를 열 때 그 확장을 활성화해 `extendMarkdownIt`를 모음. 확장이 설치·제거되면 다시 모음.
- `renderDocumentHtml`에 빌린 플러그인을 우리 플러그인 다음에 적용. 하나가 오류를 내도 문서는 그려지고 로그만(그 플러그인만 빼고 다시).
- 화면: 빌린 스타일·스크립트를 우리 스크립트 **다음에** nonce로 넣음(우리가 먼저 `acquireVsCodeApi`를 가져가 다른 스크립트는 확장과의 통신 통로를 못 얻음). 그 확장 폴더를 `localResourceRoots`에. 다시 그릴 때마다 `vscode.markdown.updateContent`.
- 설정 `tasksmd.rendered.markdownExtensions`(기본 켬): 끄면 지금처럼 우리 변환만.
- 한계(문서): 기본 미리보기에만 있는 것(스크롤 동기화용 줄 번호, 미리보기 설정 요소 등)에 기대는 확장은 일부만 될 수 있음. `[[위키 링크]]`는 그대로 미지원.

### 할 일
- [x] 찾기 순수 함수·플러그인 적용(오류 격리) 단위 테스트(먼저 실패) → 구현. 하는 중 발견: 스크립트 항목이 `{ path, type: 'module' }`일 수 있음(VS Code 내장 머메이드), 기본 미리보기 자체(`vscode.markdown-language-features`)도 같은 통로로 자기 런타임을 넣음 → 제외
- [x] 렌더 보기 연결(활성화·스크립트·이벤트·설정) → 통합 테스트: VS Code 내장 `vscode.markdown-math`를 실제로 빌려 `$x^2$`가 KaTeX로 그려짐, 기본 미리보기 런타임은 빠짐, 설정 끄면 없음(구현 뒤 작성)
- [x] 실제 확인(브라우저 VS Code): 렌더 보기에서 머메이드 다이어그램·수식이 그려짐 — 그린 것은 **VS Code 내장** `vscode.mermaid-markdown-features`·`markdown-math`(로그 "using vscode.github, vscode.markdown-math, vscode.mermaid-markdown-features"). 함께 설치한 `bierner.markdown-mermaid`는 그 환경에서 목록에 안 잡힘(원인 미확인). **Cursor는 내장 머메이드가 없어 bierner가 그려야 함 → 사용자 확인 필요**
- [x] 문서(user-guide·README 설정 표·CHANGELOG(1.1.6 미배포)·design). 버전 1.1.6으로 올림(package.json·packages 3개)
- [x] 사용자 확인(Cursor + bierner.markdown-mermaid, 배포 후 10-29) ✅ — Cursor에서도 머메이드가 그려짐

## M33. 만든 날짜(➕)를 빠짐없이 — 편집기 설정을 AI도 따르게 (1.1.5, 계획 2026-10-19, 사용자 요청)

사용자: "Created date는 왜 자동으로 입력이 안 되는 거야?" `tasksmd.setCreatedDate`(기본 꺼짐)를 켜도 ➕가 붙는 경로(대화상자·API·반복 다음 회차)와 안 붙는 경로가 섞여 있었다.

1. **체크박스 만들기(`Ctrl+Shift+C`)·렌더 보기 Enter로 넣기**도 태스크를 새로 만드는 것 → 설정이 켜져 있으면 줄 끝에 ` ➕ 오늘`(dataview 형식이면 ` [created:: 오늘]`). 이미 ➕가 있으면 그대로. 체크박스 만들기에서 빈 줄이면 커서는 그대로 `[ ] ` 뒤(쓰는 글이 ➕ 앞에 들어감). 지우기(`remove`)에는 손대지 않음. 순수 함수(`appendCreated`) + 통합 테스트.
2. **에디터 안 AI(MCP 서버)가 편집기 설정을 따름:** 지금 CLI·MCP는 `<폴더>/.vscode/settings.json`만 읽어서, 사용자 설정에만 켠 `setCreatedDate`·`requireDueDate`·`taskFormat` 등을 모름. 확장이 MCP 서버를 등록할 때(VS Code·Cursor 자동 등록) 그 폴더에 실제로 적용 중인 `tasksmd.*` 값(사용자+작업 영역)을 환경 변수 `TASKSMD_SETTINGS`(JSON)로 넘기고, CLI는 그 값을 바탕으로 `.vscode/settings.json`을 위에 덮어 읽음. 설정이 바뀌면 서버 정의를 다시 알림. 넘기는 키 목록은 한 곳(`src/core`)에 두고 CLI가 읽는 키와 같은지 테스트.
   - 터미널의 `tasksmd`와 Claude Code·Desktop 연결은 지금처럼 `.vscode/settings.json` — 문서에 명시.
3. (그대로) 편집기에 `- [ ] …`를 직접 칠 때는 붙이지 않음 — 새 줄인지 알 수 없고 의도치 않은 편집이 될 수 있음. 자동완성 `cr` → `➕ created today`.

### 할 일
- [x] `appendCreated` 단위 테스트(먼저 실패) → 구현
- [x] 체크박스 만들기·렌더 보기 넣기 통합 테스트(먼저 실패) → 구현. 테스트가 잡은 것: 빈 줄에 날짜가 붙으면 커서가 날짜 뒤로 감 → `[ ] ` 뒤로
- [x] CLI `loadConfig`가 `TASKSMD_SETTINGS`를 바탕으로 읽음 — 단위 테스트(먼저 실패) → 구현. `serverSpec`에 설정 포함, 키 목록 일치 테스트
- [x] 등록된 서버가 사용자 설정만의 `requireDueDate: false`를 따르는지 — 실제 서버를 띄워 `tasks_info`로 확인하는 통합 테스트 → 구현. 설정이 바뀌면 다시 알림
- [x] 하는 중 발견: 통합 테스트가 가끔 실패(4번 중 2번) → #45의 창 포커스 감지가 원인(빼니 4번 모두 통과) → 무입력 15초로 바꿈, 테스트(먼저 실패 확인)
- [x] 문서(user-guide·api.md·api.en.md·CHANGELOG·design·incidents #45)
- [x] 전체 검증(단위 850, 웹뷰 36, 통합 85 두 번 연속), 번들 CLI 확인, 1.1.5 최종 파일
- **되돌림(10-19, 사용자 "너무 과하다"):** 1번(체크박스 만들기·렌더 보기 넣기에 ➕)은 뺌 — `appendCreated`와 그 테스트 삭제, 문서에서 제거. 2번(에디터 안 AI가 편집기 설정을 따름)은 유지.
- **마감일 없음 표시를 옅은 점으로(사용자 요청 10-19):** `requireDueDate`의 진단을 경고(노란 물결 밑줄, Problems 패널)에서 **힌트**(첫 글자 밑 옅은 점, Problems에 안 나옴)로. 마우스를 올리면 설명, 빠른 수정(마감일 넣기)은 그대로. 다른 진단(잘못된 날짜·없는 ID·순환·반복 규칙)은 그대로 경고·오류. 브라우저 VS Code로 두 모양을 찍어 사용자가 비교 후 결정.
- [x] 되돌림(코드·테스트가 M33 이전과 같음 확인)·힌트: 진단 테스트에 힌트·경고·빠른 수정 확인(먼저 실패) → 구현 → 문서(user-guide·nls·CHANGELOG·design)
- [x] 전체 검증(단위 846, 웹뷰 36, 통합 84 두 번 연속), 1.1.5 최종 파일
- **표시를 따로 켜고 끄기(사용자 요청 10-20):** "tasksmd 설정에서도 끌 수 있나? 기본은 끈 상태로." → 새 설정 `tasksmd.decorations.missingDueDate`(기본 **꺼짐**): 마감일 없는 미완료 태스크의 옅은 점(힌트)은 이 설정만 따른다. `requireDueDate`는 "📅 없는 새 태스크 거부"(대화상자·API·CLI·MCP)만 맡음. 전구의 `마감일 설정…`·`오늘 날짜 추가`는 점이 있을 때만(점이 꺼져 있으면 우클릭 메뉴 › Tasks › 마감일).
- [x] 진단 테스트(먼저 실패: 기본은 점 없음, 켜면 힌트) → 구현 → 설정·nls·l10n·문서(README 표는 `decorations.*`로 포함). 단위 846, 통합 84 두 번 연속

## M32. 태스크 아래에 넣기 — API·CLI·MCP (1.1.5, 계획 2026-10-19, 사용자 요청)

**문제(실제 실행으로 확인):** `tasks_create`의 `afterLine`·CLI `add --line`·확장 API `create(…, { line })`은 "그 줄 바로 다음"에 넣는다. 태스크에 딸린 메모·하위 항목(더 들여쓴 줄)을 건너뛰지 않아서, 메모가 있는 태스크 다음에 넣으면 **그 메모와 하위 태스크가 새 태스크 밑으로 넘어간다**(오류 없이 파일 의미가 바뀜).
```
- [ ] 보고서 작성          → afterLine=보고서 작성 →   - [ ] 보고서 작성
  - 메모: 3장까지                                    - [ ] 후속: 검토 요청
  - [ ] 자료 조사                                      - 메모: 3장까지      ← 후속의 메모가 됨
                                                       - [ ] 자료 조사      ← 후속의 하위가 됨
```
AI가 "이 태스크 다음에 추가"를 하면 줄 번호를 넘길 수밖에 없어 그대로 생긴다.

**개선:** 렌더 보기 Enter(M27)의 `insertAfterTask`를 세 곳이 함께 쓴다(CLI도 `src/core/file`을 가져다 씀).
- 새 옵션 **아래에(below)**: 그 태스크 블록(메모·하위 항목)이 끝난 뒤, 같은 깊이·같은 글머리 기호(번호 목록이면 다음 번호).
- **하위 태스크로(asSubtask)**: 그 태스크의 블록 맨 뒤에 한 단계 들여써서(기존 자식이 있으면 그 들여쓰기·기호를 따름).
- **expectedText**: 그 줄이 바뀌었으면 `STALE`(다른 편집 도구와 같은 안전장치). 태스크 줄이 아니면 `INVALID_ARGUMENT`. `afterLine`과 함께 주면 `INVALID_ARGUMENT`.
- 상태 기호·마감일 필수·메모·태그는 지금과 같이.

| 곳 | 형태 |
|---|---|
| MCP `tasks_create` | `below`(0부터, `file`의 태스크 줄), `asSubtask?`, `expectedText?` |
| CLI | `tasksmd add "…" --file a.md --below 3`(1부터) `[--subtask] [--expect "…"]` |
| 확장 API | `create(input, { path, below, asSubtask?, expectedText? })` |

- 기존 `afterLine`·`line`은 **바꾸지 않음**(쓰던 스크립트가 달라지지 않게). 도구 설명에 "태스크 다음에는 below"를 적음.
- 기능 목록 `insert.below`(API `features`, CLI·MCP `info`), `src/api/types.ts`, api.md·api.en.md, AI용 문법 설명서(`syntax.ts`), CLI 도움말, npm README, CHANGELOG "API" 항목.

### 할 일
- [x] 순수 함수: 하위 태스크 위치(`insertUnderTask`), 직렬화된 줄에 위치의 들여쓰기·기호 입히기 — 단위 테스트 먼저(실패 확인)
- [x] CLI·MCP: 위 A·B 상황 테스트(먼저 실패) → 구현. CLI 종료 코드: 잘못된 인자 2, 줄이 바뀜 1(기존 규칙)
- [x] 확장 API: 통합 테스트(먼저 실패 — 타입부터 없음) → 구현(`TaskEditService.insertTaskUnder`)
- [x] 문서·기능 목록·타입(api.md·api.en.md·syntax.ts·CLI 도움말·CHANGELOG API·design)
- [x] 전체 검증(단위 843, 웹뷰 36, 통합 80), 번들 CLI 확인, 1.1.5 배포 준비 다시
- **배포 전 사용자 보고(10-19):** 태스크 줄에서 쓴 글이 안 들어가고 Enter 줄바꿈이 안 됨 → M31 드롭다운이 Esc·이동 뒤에도 "고르는 중"으로 남아 있던 결함(incidents #45). Esc 전용 키(`tasksmd.inlinePicking`)·이동·포커스·결과 없음에서 끝냄. 통합 테스트 2개(먼저 실패 확인)

## M31. 태스크 버튼의 선택창을 그 줄에 (1.1.5, 계획 2026-10-19, 사용자 요청)

사용자: "Cmd+클릭하면 선택창이 VS Code 상단에 뜨는데, 클릭한 위치에 드롭다운이 나타나게 할 수 있나?" QuickPick은 위치를 정할 수 없다(항상 위쪽 가운데). 커서 아래에 뜨는 것은 **자동완성 목록**뿐 → 버튼을 누르면 그 태스크 줄 끝으로 커서를 옮기고 자동완성 목록으로 고르게 한다.

- 대상 버튼: 우선순위 ▾, 📅 마감 ▾, ⏳ 예정 ▾, 🔁 반복 ▾, ⏱ 미루기. (완료·다시 열기는 바로 실행, ✎ 편집은 대화상자 그대로.) 줄 끝(인레이 힌트)·줄 위(CodeLens) 둘 다.
- 흐름: 버튼 → 내부 명령 `tasksmd.inlinePick {kind, task}` → 커서를 그 줄 끝으로, "고르는 중" 상태 기억 → `editor.action.triggerSuggest` → completion provider가 그 상태면 선택 항목을 냄(키워드 자동완성보다 먼저). 항목은 아무것도 넣지 않고(`insertText ''`, 친 글자 범위는 지움) 명령 `tasksmd.inlinePick.apply`로 값을 적용 — 커서 줄을 문서에서 다시 읽은 태스크에(`tasksAtCursors`), 한 번의 편집.
- 항목은 위쪽 선택창과 같음: 우선순위 6개(현재 값 ✓), 날짜 프리셋(오늘·내일·금요일·다음 월요일·1주·2주·다음 달, 있으면 지우기) + **친 글자를 자연어 날짜로**(`next fri`, `3일 후`), 반복 프리셋 + 친 규칙 검사, 미루기 프리셋. 날짜·반복은 목록을 "미완성"(isIncomplete)으로 내서 칠 때마다 다시 계산.
- 끝: 고르면 상태를 지움. `Esc`로 닫으면 친 글자는 줄에 남음(일반 타이핑과 같음). 스페이스 트리거로 다시 물으면 상태를 지우고 평소 자동완성으로.
- 우클릭 메뉴·명령 팔레트·단축키에서 부르면 지금처럼 위쪽 선택창.
- 한계(사용자에게 알림): 정확히 버튼 밑이 아니라 줄 끝 커서 밑. 달력 없음.

### 할 일
- [x] 통합 테스트(먼저 실패 확인): 버튼 명령 → 실제 목록 → 수락 → 우선순위; 마감 `tomorrow`·`next fri`·`3일 후`; 반복·미루기
- [x] 구현, 실제 VS Code 확인(브라우저: Cmd+클릭 → 버튼 바로 아래 목록, 현재 값 ✓), 문서
- **구현 중 발견:** ① `next f`처럼 반쯤 친 값에서 0개 → 편집기가 목록을 닫고 더 묻지 않음 → 걸러 내기를 우리가 하고 "⚠ 인식할 수 없는 날짜" 항목으로 유지 ② **기존 버그(#44):** 📅 앞에 🔁를 넣으면 이모지가 깨짐 — 편집기에 보이는 문서에서 `workspace.applyEdit`가 줄 바꾸기를 UTF-16 단위로 줄임(실험: 보이지 않는 문서는 정상, `editor.edit`는 정상, 지우기+넣기로 나눠도 깨짐) → 보이는 문서는 `editor.edit`로
- [x] 사용자 확인(Cursor, 10-19): 1~4 ✅
- **이어서(사용자 요청 10-19):** "이미 설정된 항목의 버튼은 없어지는 게 맞다 — 모든 항목이 연하게 뜨니 지저분하다. 미루기는 빼도 된다." → 버튼은 ✓ 완료(또는 ↺ 다시 열기)·✎ 편집은 항상, 우선순위·📅 마감은 **값이 없을 때만**, 🔁 반복은 반복이 없고 날짜가 있을 때만(지금과 같음). ⏳ 예정(값이 있을 때만 뜨던 버튼)·⏱ 미루기는 뺌(메뉴·명령 팔레트에는 그대로). 줄 끝·줄 위 둘 다. 이미 있는 값은 ✎ 편집·호버 카드로 바꿈. 드롭다운의 미루기 종류도 뺌(버튼에서만 쓰였음).
- [x] 테스트(먼저 실패 3개 확인) → 구현 → 문서
- [x] 사용자 확인(10-19) ✅

## M30. 태스크 줄 버튼을 줄 끝에 (1.1.5, 계획 2026-10-18, 사용자 요청)

사용자: "Done/Priority/Due/Edit가 각 태스크의 오른쪽 끝에 뜨는 게 더 좋겠다. 위에 뜨니까 손이 잘 안 간다." CodeLens는 VS Code가 언제나 줄 **위**에만 그린다(위치 옵션 없음). 줄 끝에 클릭 가능한 것을 붙이는 공식 방법은 **인레이 힌트**(`InlayHintsProvider`, 라벨 조각마다 `command`) — 장식(decoration)은 클릭이 안 됨.

- 새 설정 `tasksmd.codeLens.position`: `lineEnd`(기본) | `above`(예전 CodeLens). `codeLens.mode`(off·cursorLine·all)는 둘 다에 그대로 적용.
- `lineEnd`면 같은 버튼(✓ 완료 · 우선순위 ▾ · 📅 마감 ▾ · ⏳ · 🔁 · 미루기 · ✎ 편집)을 줄 끝에 인레이 힌트로, 그 줄의 CodeLens는 안 냄. 인레이 힌트는 아이콘 코드(`$(check)`)를 못 그리므로 글자 기호로. 쿼리 블록의 `▷ 결과 보기 · 설명`은 CodeLens 그대로(펜스 위).
- 버튼 목록은 한 곳(순수 함수)에서 만들어 둘이 같이 씀.
- 사용자가 `editor.inlayHints.enabled`를 꺼 두면 안 보임 → 설정 설명에 적음.

### 할 일
- [x] 테스트(먼저 실패): 커서 줄 끝에 인레이 힌트(명령 `tasksmd.markDone` 등), 그 줄 CodeLens 없음; `above`면 반대
- [x] 구현, 설정·nls, 실제 VS Code 확인, 문서(user-guide·README·CHANGELOG·design·requirements·점검표)
- **구현 중 발견(브라우저 VS Code):** ① 힌트 하나에 다 넣으니 "반복…"에서 잘림 → 버튼마다 힌트 하나 ② 그래도 `✎ …` — 길이 제한(43자)이 **한 줄 합계** → `configurationDefaults` `[markdown]` `editor.inlayHints.maximumLength: 0`(테스트: 합계가 한도 안) ③ 그냥 클릭은 실행 안 됨, **Cmd+클릭**만(VS Code 동작, 바꿀 수 없음). 사용자에게 물어 줄 끝(Cmd+클릭)을 기본으로 결정(10-18). 툴팁에 "(Cmd+클릭)"
- [x] 사용자 데스크톱 확인(10-19, Cmd+클릭) ✅

## M21. 확장 안에서 AI 연결 제공 — 1.1.0 (계획 2026-10-02, 착수 2026-10-07)

**배경.** 지금 AI 에이전트 연결(MCP)은 npm 패키지 `@hastycapybara/tasks-cli`를 `npx`로 실행하는 방식이라, 사용자가 설정 파일을 직접 고치고 Node.js가 있어야 한다. 사용자 질문: "마켓에서 확장을 설치할 때 함께 되게 할 수 없나?" → npm 패키지를 같이 설치하게 할 수는 없지만, **확장 안에서 같은 효과**를 낼 수 있다. 1.0.0 공개(세 마켓 동일 버전)를 먼저 끝낸 뒤 1.1.0으로 진행하기로 결정(사용자, 2026-10-02).

**하려는 것.**
1. **VS Code: 확장이 MCP 서버를 직접 등록.** VS Code의 MCP 서버 제공 API(`vscode.lm.registerMcpServerDefinitionProvider` + `contributes.mcpServerDefinitionProviders`)로 확장을 설치하기만 하면 VS Code의 AI 에이전트(Copilot 에이전트 모드 등)가 우리 태스크 도구를 쓰게 한다. 서버는 확장에 함께 넣은 `tasksmd.cjs`를 **VS Code 자체의 Node 런타임**(`process.execPath` + `ELECTRON_RUN_AS_NODE=1`)으로 실행 → npm·Node.js 설치 불필요. 워크스페이스 폴더를 `--root`로.
2. **Cursor: 명령 하나로 등록.** `Tasks: Connect AI agents (MCP)` 같은 명령이 Cursor의 MCP 설정(`.cursor/mcp.json`, 프로젝트 또는 사용자 범위 선택)에 항목을 추가/제거. 기존 설정은 보존하고, 바꾸기 전에 무엇을 쓸지 보여 주고 확인받는다.
3. (선택) **`tasksmd` 터미널 명령 설치.** VS Code의 "Install 'code' command in PATH"처럼 명령 팔레트에서 등록/해제.

**확인한 것(2026-10-05).**
- **npm 설치 없이 된다.** `packages/cli/dist/tasksmd.cjs`(한 파일, 약 880KB)를 `node_modules` 없는 빈 폴더에 복사해도 `query`와 MCP 연결(initialize → `tasks_query`)이 동작. **VS Code·Cursor 앱 내장 Node**(`ELECTRON_RUN_AS_NODE=1 <앱 실행 파일> tasksmd.cjs …`)로도 동작 → 사용자 PC에 Node.js·npm이 없어도 됨. 이 파일을 vsix에 넣으면 된다.
- **설치할 때 자동으로 깔리게는 못 한다.** 확장에는 설치 시 실행 단계(npm postinstall 같은 것)가 없고, 몰래 PATH·셸 설정을 바꾸면 안 된다 → 사용자가 명령으로 한 번 동의하는 방식.
- **설치 폴더 경로에 버전이 들어간다**(`~/.vscode/extensions/hastycapybara.tasks-for-markdown-1.0.1/`) → 밖의 설정에 직접 적으면 업데이트마다 끊김. **바뀌지 않는 런처**(예: `~/.local/bin/tasksmd`, Windows는 `.cmd`)를 두고, 확장이 켜질 때마다 런처가 가리키는 위치를 현재 버전으로 갱신.

**추가로 할 것(2026-10-05 결정).**
4. **`Tasks: Install 'tasksmd' terminal command`** — 런처 설치/해제(VS Code의 `code` 명령 설치와 같은 방식). 터미널·스크립트·Claude Code에서 `tasksmd` 사용.
5. **`Tasks: Connect AI agents (MCP)`** — 대상(VS Code, Cursor, Claude Code, Claude Desktop)을 골라 런처 경로로 설정을 써 줌. 쓰기 전에 바꿀 내용을 보여 주고 확인, 기존 설정 보존. (1번 VS Code 자동 등록과 함께)
6. **알리는 방법** — 시작 안내 페이지(`contributes.walkthroughs`: "AI 에이전트 연결하기", "터미널 명령 설치하기" 단계와 실행 버튼), 명령 팔레트, Tasks 사이드바의 빈 화면 안내 버튼. 처음 켤 때 알림은 띄우지 않음.
- **한계:** 에디터가 설치된 같은 PC에서만. 에디터 없는 CI 서버는 지금처럼 npm 패키지. npm 패키지 세 개는 그대로 유지.
- **최소 VS Code 버전·Cursor 등록 API**는 아래 "확인할 것" 그대로. VS Code는 `.vscode/mcp.json` 키가 `servers`, Cursor는 `mcpServers`(incidents #22).

**확인할 것(개발 전).**
- MCP 제공 API가 필요한 최소 VS Code 버전 → `engines.vscode`를 올려야 하는지, 아니면 API가 있을 때만 쓰도록 할지.
- Cursor가 VS Code의 MCP 제공 API를 지원하는지(지원하면 2번이 필요 없을 수 있음). Cursor GUI는 자동으로 띄우지 않고 번들 코드 확인 → 사용자 확인 순서.
- 설치 파일에 CLI 번들을 넣으면 크기·마켓 검사(외부 프로그램 실행으로 오해받지 않는지) — 업로드 전에 시험 이름으로 확인할지 결정. 12시간 생성 한도 주의.
- 신뢰되지 않은 워크스페이스, 쓰기 정책(`tasksmd.api.writePolicy`)과의 관계(AI가 파일을 쓰는 경로이므로).

**조사 결과(2026-10-07, 설치된 앱의 코드에서 확인, 앱은 실행하지 않음).**
- **VS Code:** `vscode.lm.registerMcpServerDefinitionProvider` + `contributes.mcpServerDefinitionProviders`, `McpStdioServerDefinition(label, command, args, env, version)`. 우리 `@types/vscode`(1.138)에 있음. `engines.vscode`는 `^1.90.0` 유지하고 **API가 있을 때만** 쓴다(없는 버전은 조용히 건너뜀).
- **Cursor:** 자체 확장 API `vscode.cursor.mcp.registerServer({ name, server: { command, args, env } })` / `unregisterServer(name)`이 있다(Cursor 3.23 확장 호스트 코드에서 확인). → **Cursor도 자동 등록**, `.cursor/mcp.json`을 고칠 필요 없음. Cursor에도 VS Code API 이름이 들어 있어, 둘 다 있으면 Cursor API만 쓴다(이중 등록 방지).
- **실행:** 번들 CLI(`tasksmd.cjs`)를 에디터 내장 Node로(`process.execPath` + `ELECTRON_RUN_AS_NODE=1`). npm·Node.js 불필요(10-05 확인).
- 상세 설계: design.md 7.16.

### 할 일
- [x] **번들:** 확장 빌드(esbuild)가 `packages/cli/src/main.ts`를 `dist/tasksmd.cjs`로 직접 묶음(npm 패키지와 같은 옵션). vsix 607KB → 832KB(34개 파일)
- [x] **자동 등록:** VS Code(provider) / Cursor(registerServer). 워크스페이스 폴더마다 하나, 폴더가 바뀌면 갱신. 설정 `tasksmd.mcp.autoRegister`(기본 켬). 신뢰되지 않은 워크스페이스에서는 등록 안 함
- [x] **안정 경로 + 런처:** 켜질 때 `~/.tasksmd/tasksmd.cjs`로 복사(버전 바뀔 때만), 런처는 이 파일과 에디터 실행 파일을 가리킴 → 업데이트로 확장 폴더가 바뀌어도 밖의 설정이 안 끊김
- [x] **`Tasks: Install 'tasksmd' terminal command` / `Uninstall …`:** macOS·Linux는 PATH에 있는 사용자 폴더(`~/.local/bin`, `~/bin`) 중 첫 번째, 없으면 `~/.local/bin` + PATH 추가 안내(복사 버튼). Windows는 `%LOCALAPPDATA%\tasksmd\bin\tasksmd.cmd` + 안내. 우리 런처(표시 주석)만 덮어쓰기/삭제
- [x] **`Tasks: Connect AI agents (MCP)`:** 대상 선택 — VS Code·Cursor(자동 등록 상태 표시), Claude Code(`claude mcp add --scope local` 실행, 없으면 명령 복사), Claude Desktop(설정 파일에 병합, 바꿀 내용 미리 보기 → 확인, 백업). 기존 항목 보존
- [x] **시작 안내 페이지(walkthrough):** 첫 태스크, 렌더 보기, AI 연결, 터미널 명령. 사이드바 빈 화면 안내에 "AI 연결" 버튼
- [x] **시작 안내 여는 명령 `Tasks: Open Get Started guide`**(10-07 수동 점검에서 발견): Cursor에는 VS Code의 `Welcome: Open Walkthrough…`가 없어 안내 페이지를 열 길이 없음 → `workbench.action.openWalkthrough`에 `<확장 id>#tasksmd.start`를 넘기는 명령(Claude Code 확장과 같은 방식, Cursor에 이 내부 명령이 있음을 확인). 사이드바 빈 화면 안내에도 링크
- [x] **시작 안내 버튼이 "마크다운 파일을 여세요"로 실패**(10-07 수동 점검): `쿼리 블록 삽입`·`렌더 보기 열기`는 *앞에 있는 편집기*를 대상으로 하는데, 버튼을 누를 때 앞에 있는 것은 시작 안내 탭 → 마크다운이 열려 있어도 실패. **고침:** 대상 = 앞의 마크다운 편집기 → 보이는 마크다운 편집기 → 가장 최근에 쓴 마크다운 문서(공용 도우미). 쿼리 블록 삽입은 마크다운이 하나도 없으면 예시 태스크·쿼리가 든 새 노트를 연다. 명령 팔레트에서 실행할 때도 같은 규칙. incidents #28
- [x] **AI 연결 선택 창의 에디터 항목**(10-07 수동 점검): "Cursor — 자동으로 연결됨"에 체크박스가 있어 고를 게 있는 것처럼 보임 → 체크박스 없는 상태 줄(구분선 제목)로. 자동 연결이 꺼져 있을 때만 "자동 연결 켜기" 항목을 고를 수 있게
  - **고침 2(10-07 수동 점검):** 맨 위 구분 제목 줄은 바로 아래 항목이 없으면 그려지지 않아 "Cursor: 자동으로 연결됨"이 안 보임 → 상태는 입력란 안내 문구(placeholder)에, 꺼져 있을 때만 "Cursor" 제목 + "자동 연결 다시 켜기" 항목. incidents #31
  - **미리 체크(10-08 사용자 요청, 반영함):** 설치가 확인된 도구(`claude`가 PATH에 있음 / Claude Desktop 설정 폴더가 있음)는 처음부터 체크 → OK 한 번으로 모두 연결. 없는 도구는 체크하지 않고 "설치되지 않음" 표시. Claude Desktop의 확인 창은 유지. 확장 설치만으로 다른 앱 설정까지 바꾸는 완전 자동은 하지 않음
  - **(C) AI 연결 알림(10-08 사용자 결정, 반영함):** Claude Code(`claude`가 PATH에 있음)·Claude Desktop(설정 폴더 있음)이 설치돼 있는데 **아직 연결되지 않았으면** 하루 한 번 "연결 / 나중에 / 다시 묻지 않기". "연결"은 아직 안 된 것만 연결(버튼이 동의이므로 Claude Desktop 확인 창 생략, 백업은 유지). 연결 여부는 읽기만: Claude Code `~/.claude.json`의 `projects[폴더].mcpServers`(+ 사용자 범위 `mcpServers`), Claude Desktop 설정의 `mcpServers`. 판단 함수는 단위 테스트. 완전 자동 연결은 하지 않음(다른 앱 설정을 몰래 바꿈, 삭제 후 남음, 모든 대화에 도구가 실림)
  - **다시 바꿈(10-08 사용자 결정, 반영함): (A)·(C)는 켜질 때마다.** 하루 한 번 → 확장이 켜질 때마다(다시 불러오기·에디터 재시작·새 창 포함) 띄움. 설치·연결되거나 "다시 묻지 않기"를 누르면 멈춤. (B) 시작 안내는 그대로(둘째·셋째 날)
- [x] **Claude Desktop이 켜져 있으면 설정이 덮어써짐(10-08 수동 점검, incidents #32):** 07:09에 `tasks` 추가 → 07:14 실행 중이던 Claude Desktop이 옛 설정으로 다시 써서 `mcpServers`가 사라짐. **고침:** 쓰기 전에 Claude Desktop 실행 여부 확인(macOS `pgrep -f Claude.app/Contents/MacOS/Claude`, Windows `tasklist`) → 실행 중이면 "먼저 완전히 종료(Cmd+Q) → 다시 시도" 안내, 종료가 확인될 때만 쓴다(명령·알림 모두)
- [x] **MCP 조회 응답 줄이기(10-08 수동 점검):** `tasks_query`가 같은 태스크를 `tasks`·`groups`·`tree`에 세 번 담아 AI 토큰을 낭비 → MCP만: 태스크는 `tasks`에 한 번, `groups`는 이름·개수·태스크 번호(인덱스)만, `tree`는 빼고(`parentLine`·`depth`로 복원), 값이 없는 필드(null·빈 목록·false)와 `key`(=`path`)는 생략. `tasks_get`도 같은 모양. CLI `--json`과 확장 API는 그대로(호환). 문법 안내(syntax.ts)에 응답 모양 설명, 테스트. **결과:** 같은 조회 8,555자 → 942자(11%, 들여쓰기 없는 JSON 포함)
- [x] **선택 창에서 이미 연결된 도구(10-08 수동 점검):** 연결된 Claude Code·Desktop도 미리 체크돼 OK를 누르면 Claude Code가 "이미 있음" 오류 → "연결됨"으로 표시하고 체크하지 않음, 골라도 Claude Code는 안 된 폴더만 연결(모두 됐으면 안내만)
- [x] **MCP 도구 표시(annotations)와 허용 안내(10-08 수동 점검):** Claude Desktop이 도구를 쓸 때마다 허용을 물음. 연결할 때 "항상 허용"까지 넣지는 않음(권한은 Claude Desktop이 따로 관리하는 보안 확인이고 설정 파일에 칸이 없음, 앱 내부 파일은 건드리지 않음 — incidents #32) → (1) 12개 도구에 MCP 표준 표시: 조회 6개(`tasks_query`·`tasks_get`·`tasks_explain_query`·`tasks_list_saved_queries`·`tasks_info`·`tasks_syntax_reference`) `readOnlyHint: true`, 쓰기 5개 `readOnlyHint: false, destructiveHint: false`, `tasks_remove`만 `destructiveHint: true`, 모두 `openWorldHint: false`(로컬 파일만). 앱이 이 표시로 자동 허용한다는 보장은 없음(앱이 결정). 테스트로 표시 확인. (2) 사용자 가이드·API 문서에 "커넥터 관리 → tasks에서 읽기 도구만 항상 허용, 쓰기는 승인 필요" 안내
  - **시작 안내 3단계 보강(반영함):** "왜 MCP인가"(파일을 그냥 주는 것과의 차이: 정확한 조회·날짜 계산, 노트가 많아도 필요한 줄만, 에디터와 똑같이 고침(완료일·반복), 덮어쓰기 방지, 설정 준수, 여러 AI에서 같은 도구)
- [x] **처음 몇 번 실행할 때 안내(10-07 사용자 결정, 설계 7.16의 "처음 켤 때 알림은 띄우지 않음"을 바꿈)**
  - **바꿈(10-07 수동 점검):** 창을 열거나 다시 불러올 때마다 셌더니 점검 중 14번이 돼 알림을 한 번밖에 못 봄(실사용자도 창을 여러 개 쓰면 하루에 끝남) → **서로 다른 날 3번**: 같은 날에는 한 번만(그날 처음 켜질 때) 세고 보여 줌. 첫째 날 시작 안내 자동 열기
  - **알림 버튼(10-07 사용자 결정 B, 반영함):** `tasksmd`가 없으면 "설치 / 시작 안내 열기(둘째·셋째 날) / 다시 보지 않기" — "무엇을 할 수 있나요?"는 시작 안내에 합침(4단계에 설명·예시). 있으면 "시작 안내 열기 / 다시 보지 않기"(둘째·셋째 날). 첫째 날은 안내가 이미 열리므로 "시작 안내 열기" 없음
  - **다시 바꿈(10-07 사용자 결정, 반영함): 알림 두 개로 나눔.** (A) `tasksmd` 설치 알림 — `tasksmd`가 없으면 **설치하거나 "다시 묻지 않기"를 누를 때까지 하루 한 번**(그날 처음 켤 때, 3일 제한 없음), 버튼 "설치 / 나중에 / 다시 묻지 않기". (B) 시작 안내 — 첫째 날 자동으로 열고, 둘째·셋째 날 "시작 안내 열기 / 다시 보지 않기". 같은 날이면 둘 다 뜰 수 있음. 판단은 순수 함수로 단위 테스트
  - 설치 후 **첫 실행**: 시작 안내 페이지를 자동으로 연다(한 번만).
  - **서로 다른 3일 동안(하루 한 번, 10-07 변경 — 아래)**: 오른쪽 아래 알림 하나 — "`tasksmd` 터미널 명령 설치" / "시작 안내 열기" / "다시 보지 않기". 누르면(설치·다시 보지 않기) 더는 안 뜸. 이미 `tasksmd`가 PATH에 있거나 우리 런처가 설치돼 있으면 설치 버튼은 빼고, 둘 다 해당 없으면 알림 자체를 안 띄움. 실행 횟수는 전역 상태(globalState)에 기록. 테스트 모드에서는 안 함.
- [x] **README에서 시작 안내 열기**: 링크 동작 `guide` 추가(`<scheme>://hastycapybara.tasks-for-markdown/guide` → 시작 안내). README에는 VS Code용으로 `https://vscode.dev/redirect?url=vscode://hastycapybara.tasks-for-markdown/guide`(GitHub·마켓이 `vscode://` 링크를 지우므로 https 우회 주소, 302 확인). Cursor는 이 우회 주소가 `cursor://`를 거부(400)하므로 명령 이름(`Tasks: Open Get Started guide`)으로 안내 — 웹사이트에 넘겨주기 페이지를 두면 링크도 가능(사용자 사이트 작업)
- [x] **`tasksmd`를 설치하면 무엇이 좋은지 자세히(10-07 사용자 요청)**: 시작 안내 4단계 설명(영·한)과 오른쪽 페이지(예시 포함), 설치 권유 알림에 "무엇을 할 수 있나요?" 버튼(시작 안내의 그 단계로 이동), README "Use it from the terminal" 절(영·한), 사용자 가이드 5-1. 장점: 에디터 없이 확인·완료·미루기·메모, 스크립트·자동화(매일 아침 요약, git hook, Raycast·Alfred·단축어), 터미널 AI(Claude Code, Codex 등)가 명령으로 사용, JSON 출력, 확장과 같은 규칙(Obsidian 호환·완료일·반복·`--expect`), npm 불필요·확장과 함께 업데이트. 예시 명령은 모두 실제로 실행해 확인
- [x] **1.1.0 문서 점검(10-07)**: ① NOTICE에 번들 라이브러리(MCP SDK·zod·zod-to-json-schema·ajv·ajv-formats·fast-deep-equal·fast-uri·json-schema-traverse) — npm tasks-cli에도 같은 NOTICE가 복사됨 ② design 10장 보안 ③ incidents #29(Cursor에 Walkthrough 명령 없음) ④ 확장 삭제 후 남는 것·지우는 법 ⑤ release.md B 체크리스트 ⑥⑦ publishing-guide: VS Code·Cursor 차이, README 링크·URI 인코딩 ⑧ npm README 2개 ⑨ FAQ ⑩ 원격(SSH) ⑪ Windows 미확인 ⑫ 수동 점검표 ⑬ design 변경 이력
- [x] **영어 명령 이름에 "terminal"(10-07 수동 점검):** `Install 'tasksmd' command in PATH` → `Install 'tasksmd' terminal command`, `Uninstall 'tasksmd' terminal command`(한국어 이름처럼 "terminal"로 검색되게)
- [x] **테스트:** 런처 스크립트·설정 병합·명령 문자열(단위), 등록·실제 실행(handshake) (통합)
- [x] **문서:** README(영·한, "AI와 함께 쓰기"가 자동 연결 중심으로), api.md·api.en.md 8절, user-guide, CHANGELOG, 마켓 검사 주의(외부 프로세스 실행 — 1.0.0 때 원인 아니었음)
- [ ] 수동 점검(manual-checklist.md 5절: Cursor 자동 등록 등) → 1.1.0 게시(Marketplace Update + 태그)

### 1.1.0 배포 후 확인(10-08 결정)
- [x] **Open VSX를 토큰 없는 게시(Trusted Publishing)로 전환(10-09 계획, 10-12 완료 — 1.1.1 확인 후 토큰 삭제, 대비책 제거).** 지금 `OVSX_PAT`은 만료 없는 토큰. Open VSX 설정에 *Trusted Publishers* 메뉴가 생김(위키 `eclipse-openvsx/openvsx` Trusted-Publishing). 조건(네임스페이스 소유·동의서·게시된 확장) 충족. ① ✅(10-09 등록) (사용자) Open VSX *Trusted Publishers → Add*: GitHub Actions, `W-Leester` / `tasks-for-markdown` / `release.yml`, Environment 비움(npm과 같게) ② ✅(78429a3) 워크플로: `ovsx` 0.10 → **1.2.0**(첫 `--trusted-publishing` 지원, Node 22 필요 — 워크플로는 22), `OVSX_PAT`을 job `env`에서 빼고(있으면 PAT이 우선) 게시 단계는 `ovsx publish --trusted-publishing` 먼저, 실패하면 Secret이 있을 때만 PAT으로 한 번 더(npm 때와 같은 대비책) ③ 다음 배포 로그에서 OIDC 게시 확인 → Secret `OVSX_PAT` 삭제·Open VSX 토큰 삭제 ④ ✅ 문서(배포 가이드 6.3·토큰 표, release.md)
- [ ] **원격(SSH)에서 MCP 자동 연결:** Cursor·VS Code가 확장이 등록한 서버를 원격에서 실행하는지(localhost로는 구분 불가 → 진짜 원격 환경이나 사용자 보고로). 안 되면 원격용 등록 방식 검토
- [~] **Windows:** `tasksmd.cmd` 설치·PATH 안내, `tasksmd --help`, Claude Code 연결 — 10-14~15 확인·1.1.2로 고침(incidents #36). 남은 것: Claude Desktop(`%APPDATA%\Claude` 경로 확인·실행 중 감지), 링크
  - **10-14 Windows 점검(사용자)에서 실패 2건 → 1.1.2로 고침:**
  - [x] **Claude Code 연결 실패:** 알림의 연결 → 실패, `claude mcp list`는 "No MCP servers configured". 원인: Windows에서 `execFile(..., { shell: true })`로 실행해 인자가 이스케이프 없이 cmd.exe 명령줄로 합쳐짐 → `add-json`의 JSON(공백 든 `Code.exe` 경로, 따옴표)이 깨짐. 고침: 명령을 PATH·PATHEXT로 찾아 `.exe`면 셸 없이 바로, `.cmd`/`.bat`(npm 설치본 `claude.cmd`)이면 `cmd.exe /d /s /c "…"`에 인자마다 cmd 이스케이프(cross-spawn과 같은 규칙, `.cmd`는 메타 문자 두 번)·`windowsVerbatimArguments`. `tasklist` 인자도 셸 없이 맞게. 이스케이프는 순수 함수로 단위 테스트. **구현은 바꿈:** cmd.exe 이스케이프는 Windows 없이 검증할 수 없어 쓰지 않고, `.cmd` 심(shim)이 가리키는 스크립트를 에디터 Node로 직접 실행(`winCommand.ts`, 가짜 파일 시스템 테스트). 복사용 명령은 JSON 없는 `claude mcp add`. incidents #36
  - [x] **연결됐다는데 `claude mcp list`가 비어 있음(10-14 재점검):** Claude Code는 local 설정을 `~/.claude.json`의 `projects["C:/Users/…/폴더"]`(슬래시, 터미널 대소문자)에 저장하는데, 우리는 VS Code의 `fsPath`(`c:\Users\…`, **소문자 드라이브 문자**)를 작업 폴더로 넘겨 `c:/…` 키에 저장됨 → 터미널(`C:\…`)에서는 다른 폴더. 사용자 파일에 대소문자만 다른 키가 실제로 있음(PowerShell `ConvertFrom-Json`이 중복 키로 거부). 또 "이미 연결됨" 확인이 백슬래시 경로로 찾아 Windows에서는 늘 "연결 안 됨". → Windows에서 드라이브 문자를 대문자로 맞춰 넘기고(작업 폴더·`--root`), 확인은 슬래시만 맞추고 대소문자는 Claude Code처럼 구분(처음엔 무시했다가 옛 `c:/…` 항목을 연결됨으로 봄). 순수 함수 테스트
  - [x] **PATH 안내가 macOS 문구:** "셸 설정 파일(~/.zshrc)에 넣으세요 + `setx PATH "%PATH%;…"`". `setx`는 1024자에서 자르고 시스템 PATH를 사용자 PATH에 섞음 → Windows 전용 안내: "시작 → 계정의 환경 변수 편집 → Path → 새로 만들기"와 사용자 PATH에만 덧붙이는 PowerShell 한 줄(`[Environment]::SetEnvironmentVariable('Path', … 'User')`) 복사, "에디터를 완전히 다시 켜야 새 터미널에 반영"


## 향후 후보 (미착수)

### 한글 쿼리 문법 (2026-09-27 보류)
영어 쿼리와 기능이 같은 한글 줄을 파싱 전에 영어로 치환하는 번역 층. 사용자 결정: "나중에 해볼 만한 일". 초안:

| 한글 | 영어 |
|---|---|
| `미완료` / `완료` | `not done` / `done` |
| `마감일이 오늘 이전` · `마감일이 내일 이후` · `마감일이 2026-10-01` · `마감일이 이번 주` · `마감일 없음` | `due before today` · `due after tomorrow` · `due on 2026-10-01` · `due this week` · `no due date` |
| `예정일이 …` · `시작일이 …` · `생성일이 …` · `완료일이 …` · `일정이 …` | `scheduled` · `start` · `created` · `done` · `happens` |
| `우선순위가 높음` · `우선순위가 보통 이상` | `priority is high` · `priority is above none` |
| `설명에 X 포함` · `설명에 X 미포함` · `설명이 /re/ 일치` | `description includes/does not include/regex matches` |
| `태그에 #X 포함` · `태그 없음` · `경로에 X 포함` · `폴더에 X 포함` · `파일명에 X 포함` · `제목에 X 포함` | `tags include` · `no tags` · `path/folder/filename/heading includes` |
| `반복 태스크` · `차단됨` · `하위 항목 제외` | `is recurring` · `is blocked` · `exclude sub-items` |
| `(A) 그리고 (B)` · `또는` · `아닌` | `AND` · `OR` · `NOT` |
| `마감일 순 정렬` · `마감일 역순 정렬` · `폴더별 그룹` · `20개까지` · `백링크 숨김` · `짧게` | `sort by due` · `sort by due reverse` · `group by folder` · `limit 20` · `hide backlink` · `short mode` |

- [ ] 번역 층 + 사전, 한국어 `explain`, 자동완성 한글 항목, 쿼리 빌더 한글 출력, 영어 224건과 대조하는 한글 호환 테스트
- [ ] `Tasks: 쿼리를 영어로 변환` 명령(Obsidian 호환용) — 한글 쿼리는 Obsidian에서 동작하지 않음을 문서에 명시

### 다음 할 일: 렌더 보기에 클립보드 이미지 붙여넣기 (사용자, 10-31)
- 요구: 렌더 보기에서 `Cmd/Ctrl+V`로 클립보드 이미지를 넣기. 소스 보기는 Cursor·VS Code 내장 마크다운 기능(`markdown.editor.filePaste.enabled`, 기본 `smart`)으로 이미 됨 — 노트 옆 `image.png` + `![alt text](image.png)`, 저장 폴더 `markdown.copyFiles.destination`.
- 방식(안): 웹뷰 `paste` 이벤트에서 이미지 데이터 → 호스트로 → 파일 저장 → 노트에 `![](파일)` 줄. 렌더 보기는 상대 경로 이미지를 이미 그림으로 보여 줌. 끌어다 놓기는 편집기가 파일을 열어 버려 어려움.
- **정할 것(사용자):** ① 넣을 자리(고른 줄 아래 / 열린 입력칸의 커서 / 아무것도 없으면 맨 끝 — 셋 다 추천) ② 저장 위치(소스 보기 설정을 따름 추천 / 정해진 폴더).
- 예전(10-01) "태스크 아래 표·그림·파일" 시도는 되살리지 않고 처음부터.

### 미뤄 둔 작은 일 (2026-10-31 정리 — 대화에서 나왔지만 적지 않았던 것)
- [x] **저장된 쿼리가 `tasksmd.exclude`를 보지 않음(버그, 10-24 발견) → M38에서 고침:** `SavedQueryStore.reload`가 `.tasks/queries/*.md`를 `node_modules`만 빼고 찾음 → 제외한 폴더(예: `examples/`)의 쿼리도 사이드바 SAVED QUERIES에 나옴. 인덱스와 같은 제외 규칙(`exclude`·`.gitignore`)을 쓰게. 1.1.6 때 물었으나 답이 없어 미룸.
- [x] **렌더 보기 링크의 `#제목` 앵커(10-20) → 1.1.9에서 고침(11-01, 사용자 재요청):** 제목에 GitHub식 앵커(`data-tfm-anchor`, 반복은 `-1`), 같은 노트는 렌더 보기 안에서 스크롤, 다른 노트는 그 제목 줄을 엶. `core/file/headingAnchor.ts`.
- [ ] **렌더 보기 `[[위키 링크]]`(10-20):** 링크로 처리 안 됨. Obsidian 호환을 생각하면 후보.
- [ ] **호버 카드에서 메모 속 링크 열기(10-20):** 메일 노트 연동(메모에 `📧 [제목](경로)`)을 쓰게 되면.
- [ ] **줄 끝 버튼 안내의 클릭 키(10-28):** 안내가 늘 `Cmd/Ctrl+클릭`인데, 편집기는 `editor.multiCursorModifier`가 `ctrlCmd`면 `Option/Alt+클릭`으로 실행 → 그 설정을 읽어 안내 글을 맞춤(`TaskCodeLensProvider.provideInlayHints`).
- [ ] **M9.6 편집기 위임(선택):** 그대로 남음.
- [ ] **저장 방식을 편집기처럼 한 가지로(11-04, 사용자: "나중에 생각해 볼 안으로 기록만"):** 태스크 편집(체크·미루기·메모 등)은 "보이는 소스 편집기가 없고 저장 안 한 변경도 없으면" 바로 저장(`TaskEditService.ts` `nobodyEditing`, `!visible && !doc.isDirty`). `visibleTextEditors`에는 렌더·라이브 보기(사용자 지정 편집기)가 들어가지 않아, 노트를 그 보기로만 열면 체크 한 번에 저장되고 소스 편집기에서는 ●만 남음 — 보기마다 다름. 안: 어느 보기로든 열려 있으면(탭 기준) 저장하지 않고, 어디에도 안 열린 파일(사이드바·질의 결과에서 고침)만 지금처럼 저장. 렌더 보기 인용문·블록 칸은 이미 `Cmd+S`일 때만 저장. 참고: "파일 내용이 더 최신" 저장 오류(11-04 문의)는 보기끼리가 아니라 바깥(Claude Code·`tasks` MCP·git)이 디스크에 쓴 탓이고, 이 안으로는 줄지 않음 — 대책은 `files.autoSave`.
- [ ] **Cursor 소스 편집기에서 키 입력이 전부 멈춤(사용자 보고, 10-31 밤, 원인 모름):** 줄 앞에 초록 막대(git 새 줄 표시)가 생기며 타이핑·`Cmd+Shift+P`까지 안 먹음. `Esc`·한/영 무관, Cursor `Preview`→`Markdown` 왔다 갔다 하면 한두 번 쳐지다 다시 멈춤. `Reload Window With Extensions Disabled` 뒤와 창을 새로 연 뒤에는 사라짐. 확인한 것: 브라우저 VS Code(1.1.8)에서 같은 파일 끝에 타이핑 재현 안 됨, 우리 확장은 `type` 명령을 잡지 않고 타이핑 중 문서를 고치지 않음, 그 창 로그(`Cursor/logs/20261029T202207/window7`)에 우리 확장 오류 없음. 같은 창에 ChatGPT·Claude Code 등 다른 확장도 있음. 다시 생기면: 메뉴 View › Command Palette(마우스) → `Developer: Toggle Keyboard Shortcuts Troubleshooting` 후 키를 눌러 출력의 `Log (Window)`에 키가 들어오는지, `Help › Toggle Developer Tools` 콘솔에서 `document.activeElement`로 포커스 위치 확인.

## 열린 설계 이슈 추적

- [x] D-1 기본 미리보기 양방향 메시지 채널 — M5.0 스파이크: 채널 없음(`openLink`만) → 렌더 전용 + 1.0.4 렌더 보기(커스텀 에디터)로 상호작용 제공. design.md 변경 이력 0.4
- [x] D-2 Cursor `markdown.previewScripts` 지원 — M5.0: 계약 동일, 단 Cursor Preview 토글은 자체 WYSIWYG(Tiptap)라 확장 불가 → 렌더 보기로 대체
- [x] D-3 칸반/캘린더 DnD 라이브러리 — M6.3: 네이티브 HTML5 DnD, 라이브러리 없음
- [x] D-4 `rrule` 번들 크기 vs 반복 파서 이식 범위 — M3.1: `rrule` 번들(≈60KB) + Obsidian의 반복 텍스트 파서 이식
- [x] D-5 OS 알림 Linux 지원 범위 — M7.1: `notify-send` 있으면 사용, 없으면 토스트

## 변경 이력

| 날짜 | 버전 | 내용 |
|---|---|---|
| 2026-09-21 | 1.0 | M0~M8 구현 완료 기록 (unit 466 / integration 36 / CI green), 사용자 작업 항목 표시 |
| 2026-09-21 | 0.1 | 초안 — M0~M8 체크리스트, DoD, 횡단 관심사, 열린 이슈 |
