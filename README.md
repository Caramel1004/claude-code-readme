# **「🤖 터미널 기반 Claude Code AI 에이전트 활용 가이드」**

![Claude Code](https://img.shields.io/badge/Claude_Code-치트시트-D97757?style=for-the-badge)
Claude Code 공식 문서를 기준으로 **일상적으로 가장 많이 쓰는** 슬래시 명령어, CLI 명령/플래그, 단축키를 한국어로 정리했습니다.

> 📅 기준일: 2026-12-11 (Claude Code v2.1.3xx 대 문서)
> 📚 출처: [Commands](https://code.claude.com/docs/en/commands) · [CLI reference](https://code.claude.com/docs/en/cli-reference) · [Interactive mode](https://code.claude.com/docs/en/interactive-mode)
>
> ⚠️ 공식 문서에는 "사용 빈도" 통계가 없습니다. 설명은 공식 문서를 번역·요약한 것입니다. Claude Code는 업데이트가 잦으니 최신 목록은 세션에서 `/`를 입력하거나 `/help`로 확인하세요.

## 목차

- [1. 빠른 시작](#1-빠른-시작)
- [2. 슬래시 명령어](#2-슬래시-명령어)
- [3. CLI 명령어](#3-cli-명령어)
- [4. CLI 플래그](#4-cli-플래그)
- [5. 키보드 단축키](#5-키보드-단축키)
- [6. 입력 접두어](#6-입력-접두어)
- [7. 상황별 레시피](#7-상황별-레시피)
- [8. 클라우드 세션을 터미널로 가져오기 (teleport)](#8-클라우드-세션을-터미널로-가져오기-teleport)

---

## 1. 빠른 시작

```bash
claude                      # 대화형 세션 시작
claude "이 프로젝트 설명해줘"   # 첫 프롬프트와 함께 시작
claude -c                   # 현재 디렉터리의 마지막 대화 이어가기
claude -p "이 함수 설명해줘"   # 한 번 묻고 바로 종료 (스크립트용)
```

세션 안에서는 `/init`으로 `CLAUDE.md`를 만들고, `/help`로 명령어를 확인하세요.

---

## 2. 슬래시 명령어

세션 안에서 `/`를 입력하면 쓸 수 있는 명령어 목록이 뜨고, 글자를 더 치면 걸러집니다. 명령어는 **메시지 맨 앞에서만** 인식되며, 뒤에 붙은 텍스트는 인자가 됩니다.

### 2-1. 대화·컨텍스트 관리

| 명령어 | 설명 |
| :- | :- |
| `/clear [name]` | 컨텍스트를 비우고 새 대화를 시작. 이전 대화는 `/resume`으로 다시 열 수 있음. 별칭: `/reset`, `/new` |
| `/compact [instructions]` | 지금까지의 대화를 요약해 컨텍스트 확보. 요약 시 집중할 내용을 지시할 수 있음 |
| `/context [all]` | 현재 컨텍스트 사용량을 색깔 격자로 시각화하고 최적화 제안 표시 |
| `/resume [session]` | ID나 이름으로 이전 대화 재개. 인자 없으면 세션 선택기 열기 |
| `/teleport` | claude.ai/code의 클라우드 세션을 이 터미널로 가져오기 ([8장](#8-클라우드-세션을-터미널로-가져오기-teleport) 참고) |
| `/rewind` | 대화 및/또는 코드를 이전 시점으로 되돌리기(체크포인트). 별칭: `/checkpoint`, `/undo` |
| `/rename [name]` | 현재 세션 이름 변경. 이름 없으면 대화 내용으로 자동 생성 |
| `/branch [name]` | 현재 시점에서 대화를 분기해 다른 방향을 시도. 원본은 `/resume`으로 복귀 가능 |
| `/btw [question]` | 대화 기록에 남기지 않고 현재 세션에 대해 곁가지 질문 |
| `/export [filename]` | 현재 대화를 일반 텍스트로 내보내기 (파일 또는 클립보드) |
| `/copy [N]` | 마지막(또는 N번째 이전) 응답을 클립보드에 복사 |

### 2-2. 모델·모드 설정

| 명령어 | 설명 |
| :- | :- |
| `/model [model]` | 모델 변경 후 새 세션 기본값으로 저장. 선택기에서 `s`를 누르면 현재 세션에만 적용 |
| `/effort [level]` | 추론 노력 수준 설정: `low` ~ `xhigh`, `max`, `auto` |
| `/fast [on\|off]` | 빠른 모드(fast mode) 켜기/끄기 |
| `/plan [description]` | 바로 플랜 모드로 진입. 예: `/plan 인증 버그 고쳐줘` |
| `/config [key=value]` | 설정 화면 열기. 예: `/config theme=dark` |
| `/permissions` | 도구 권한의 allow / ask / deny 규칙 관리 |
| `/output-style [style]` | 출력 스타일 목록 보기 또는 변경 |
| `/theme` | 색상 테마 변경 |

### 2-3. 프로젝트·메모리

| 명령어 | 설명 |
| :- | :- |
| `/init` | 프로젝트용 `CLAUDE.md` 가이드 파일 생성 |
| `/memory` | `CLAUDE.md` 편집, 자동 메모리 켜기/끄기 및 항목 보기 |
| `/add-dir <path>` | 파일 접근용 작업 디렉터리 추가 |
| `/diff` | Claude가 만든 수정 사항을 포함해 작업 트리 변경 내용 검토 |

### 2-4. 코드 리뷰·검증

| 명령어 | 설명 |
| :- | :- |
| `/code-review [level] [--fix] [--comment] [대상]` | 현재 diff 또는 PR·브랜치·경로를 리뷰. 별칭: `/review` |
| `/security-review` | 현재 브랜치 변경 사항의 보안 취약점 분석 (`origin` 리모트 필요) |
| `/simplify [target]` | 변경된 코드의 정리·단순화 포인트를 찾아 수정 적용 |
| `/run` | 프로젝트 앱을 실제로 실행해 변경이 동작하는지 확인 |
| `/verify` | 빌드·실행·관찰로 코드 변경이 의도대로 동작하는지 확인 |

### 2-5. 확장 기능 (MCP·플러그인·스킬·에이전트)

| 명령어 | 설명 |
| :- | :- |
| `/mcp` | MCP 서버 연결과 OAuth 인증 관리. 예: `/mcp reconnect all` |
| `/plugin [subcommand]` | 플러그인 관리 (`list`, `install`, `enable`, `disable` 등) |
| `/skills` | 사용 가능한 스킬 목록 보기 |
| `/agents` | 서브에이전트 만들기·관리 안내 (`.claude/agents/` 편집) |
| `/hooks` | 훅(hook) 설정 보기 |
| `/tasks` | 백그라운드 작업(서브에이전트 등) 보기·관리. 별칭: `/bashes` |

### 2-6. 계정·상태·도움말

| 명령어 | 설명 |
| :- | :- |
| `/help` | 도움말과 사용 가능한 명령어 표시 |
| `/status` | 버전, 모델, 계정, 연결 상태 표시 |
| `/usage` | 세션 비용, 플랜 사용 한도, 활동 통계. 별칭: `/cost`, `/stats` |
| `/doctor` | 설치·설정·확장·`CLAUDE.md` 문제를 진단하고 수정 제안 |
| `/login`, `/logout` | Anthropic 계정 로그인 / 로그아웃 |
| `/terminal-setup` | 줄바꿈용 `Shift+Enter` 키 바인딩 설치 (VS Code, Cursor 등) |
| `/release-notes` | 버전별 변경 내역 보기 |
| `/exit` | 종료. 별칭: `/quit` |

> 💡 **나만의 명령어 만들기**: `.claude/skills/<이름>/SKILL.md`(프로젝트) 또는 `~/.claude/skills/<이름>/SKILL.md`(개인)에 스킬을 만들면 `/<이름>`으로 호출할 수 있습니다. 자세한 내용은 [Skills 문서](https://code.claude.com/docs/en/skills)를 참고하세요. *(이 문단은 문서 구조를 바탕으로 한 요약이며, 위 표만큼 원문 대조를 하지 않았습니다.)*

---

## 3. CLI 명령어

| 명령어 | 설명 | 예시 |
| :- | :- | :- |
| `claude` | 대화형 세션 시작 | `claude` |
| `claude "query"` | 첫 프롬프트와 함께 대화형 세션 시작 | `claude "explain this project"` |
| `claude -p "query"` | 한 번 질의하고 종료 (SDK/비대화형) | `claude -p "explain this function"` |
| `cat file \| claude -p "query"` | 파이프로 받은 내용 처리 | `cat logs.txt \| claude -p "explain"` |
| `claude -c` | 현재 디렉터리의 가장 최근 대화 이어가기 | `claude -c` |
| `claude -r "<session>" "query"` | ID 또는 이름으로 세션 재개 | `claude -r "auth-refactor" "Finish this PR"` |
| `claude update` | 최신 버전으로 업데이트 | `claude update` |
| `claude doctor` | 세션을 열지 않고 설치·설정 진단 출력 | `claude doctor` |
| `claude auth login` / `logout` / `status` | 로그인 / 로그아웃 / 인증 상태 확인 | `claude auth status --text` |
| `claude mcp` | MCP 서버 설정 | `claude mcp` |
| `claude plugin` | 플러그인 관리. 별칭: `claude plugins` | `claude plugin` |
| `claude agents` | 병렬 백그라운드 세션을 보는 에이전트 뷰 열기 | `claude agents` |

---

## 4. CLI 플래그

| 플래그 | 설명 | 예시 |
| :- | :- | :- |
| `-p`, `--print` | 대화형 모드 없이 응답만 출력 | `claude -p "query"` |
| `-c`, `--continue` | 현재 디렉터리의 가장 최근 대화 불러오기 | `claude -c` |
| `-r`, `--resume` | ID/이름으로 세션 재개, 없으면 선택기 표시 | `claude -r abc123` |
| `-n`, `--name` | 세션 표시 이름 지정 (`--resume <name>`으로 재개 가능) | `claude -n auth-refactor` |
| `--model` | 현재 세션 모델 지정 (`sonnet`, `opus`, `haiku`, `fable` 또는 전체 이름) | `claude --model opus` |
| `--effort` | 추론 노력 수준 (`low`, `medium`, `high`, `xhigh`, `max`, `ultracode`) | `claude --effort high` |
| `--permission-mode` | 시작 권한 모드 (`default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) | `claude --permission-mode plan` |
| `--allowedTools` | 권한 확인 없이 실행할 도구 | `claude --allowedTools "Bash(git log:*)" "Read"` |
| `--disallowedTools` | 거부 규칙. 도구를 컨텍스트에서 제거 | `claude --disallowedTools "Edit"` |
| `--add-dir` | 추가 작업 디렉터리 지정 | `claude --add-dir ../apps ../lib` |
| `--teleport` | 클라우드 세션을 터미널로 가져오기. ID 없으면 선택기 표시 | `claude --teleport cse_xxxx` |
| `--cloud` | 터미널에서 새 클라우드 세션 시작 (claude.ai에 생성) | `claude --cloud "로그인 버그 고쳐줘"` |
| `-w`, `--worktree` | 격리된 git worktree에서 시작 | `claude -w feature-x` |
| `--output-format` | 출력 형식 (`text`, `json`, `stream-json`, print 모드 전용) | `claude -p "query" --output-format json` |
| `--max-turns` | 에이전트 턴 수 제한 (print 모드 전용) | `claude -p --max-turns 3 "query"` |
| `--append-system-prompt` | 기본 시스템 프롬프트 뒤에 텍스트 추가 | `claude --append-system-prompt "Always use TypeScript"` |
| `--system-prompt` | 시스템 프롬프트 전체 교체 | `claude --system-prompt "You are a Python expert"` |
| `--mcp-config` | JSON 파일/문자열에서 MCP 서버 로드 | `claude --mcp-config ./mcp.json` |
| `--verbose` | 상세 로그, 턴별 전체 출력 | `claude --verbose` |
| `--debug` | 디버그 모드 (카테고리 필터 가능) | `claude --debug='mcp,startup'` |
| `-v`, `--version` | 버전 출력 | `claude -v` |
| `--dangerously-skip-permissions` | ⚠️ 모든 권한 확인 생략 (`bypassPermissions`와 동일). 격리된 환경에서만 사용 권장 | `claude --dangerously-skip-permissions` |

> 💡 `--allowedTools`, `--add-dir`, `--mcp-config` 예시 중 일부 인자 값은 작성자가 만든 예시입니다. 플래그 이름과 의미는 공식 문서 기준입니다.

---

## 5. 키보드 단축키

> macOS에서 `Option`/`Alt` 단축키(`Alt+B`, `Alt+F`, `Alt+P` 등)를 쓰려면 터미널에서 **Option을 Meta로** 설정해야 합니다.

### 5-1. 기본 조작

| 단축키 | 동작 |
| :- | :- |
| `Esc` | Claude 응답/도구 실행 중단 (지금까지 한 작업은 유지), 대화상자 닫기 |
| `Esc` `Esc` | 입력이 있으면 지우기(기록에 저장), 입력이 비어 있으면 되감기(rewind) 메뉴 열기 |
| `Ctrl+C` | 실행 중단, 아무것도 안 돌면 입력 지우기, 한 번 더 누르면 종료 |
| `Ctrl+D` | 세션 종료 (두 번 눌러 확인) |
| `Shift+Tab` | 권한 모드 순환: `default` → `acceptEdits` → `plan` (→ `bypassPermissions`, `auto`) |
| `Option+P` / `Alt+P` | 프롬프트를 지우지 않고 모델 전환 |
| `Option+T` / `Alt+T` | 확장 사고(extended thinking) 켜기/끄기 |
| `Option+O` / `Alt+O` | 빠른 모드 켜기/끄기 |
| `Ctrl+O` | 트랜스크립트 뷰어(도구 사용 상세) 토글 |
| `Ctrl+R` | 명령 기록 역방향 검색 |
| `Ctrl+B` | 실행 중인 Bash 명령·에이전트를 백그라운드로 (tmux는 두 번) |
| `Ctrl+T` | Claude의 할 일 체크리스트 표시/숨김 |
| `Ctrl+G` | 기본 텍스트 편집기에서 프롬프트 편집 |
| `Ctrl+V` (iTerm2는 `Cmd+V`, Windows/WSL은 `Alt+V`) | 클립보드 이미지 붙여넣기 |
| `Ctrl+S` | 입력 중인 프롬프트 임시 저장 / 복원 |
| `Ctrl+L` | 화면 다시 그리기 (입력·대화 유지) |
| `Ctrl+Z` | Claude Code 일시 중단 (Unix, `fg`로 복귀) |
| `Up` / `Down` | 명령 기록 탐색 |
| `Tab` | 자동완성 제안 수락 |
| `?` (빈 입력에서) | 단축키 도움말 패널 토글 |

### 5-2. 여러 줄 입력

| 방법 | 단축키 | 비고 |
| :- | :- | :- |
| 빠른 이스케이프 | `\` + `Enter` | 모든 터미널 |
| 제어 문자 | `Ctrl+J` | 설정 없이 모든 터미널 |
| Shift+Enter | `Shift+Enter` | iTerm2, WezTerm, Ghostty, Kitty, Warp, Windows Terminal 1.25+ 기본 지원. 그 외는 `/terminal-setup` |
| Option 키 | `Option+Enter` | macOS에서 Option as Meta 설정 후 |
| 붙여넣기 | 그대로 붙여넣기 | 코드 블록, 로그 등 |

### 5-3. 텍스트 편집

| 단축키 | 동작 |
| :- | :- |
| `Ctrl+A` / `Ctrl+E` | 줄 처음 / 끝으로 이동 |
| `Ctrl+K` | 커서부터 줄 끝까지 삭제 |
| `Ctrl+U` | 커서부터 줄 처음까지 삭제 |
| `Ctrl+W` | 이전 공백까지 삭제 |
| `Ctrl+Y` | 삭제한 텍스트 붙여넣기 |
| `Alt+B` / `Alt+F` | 한 단어 뒤로 / 앞으로 |
| `Ctrl+_` | 마지막 입력 편집 되돌리기 |

> Vim 키 바인딩이 필요하면 `/config` → Editor mode에서 Vim으로 바꾸세요. (`/vim` 명령은 v2.1.92에서 제거됨)

---

## 6. 입력 접두어

| 접두어 | 동작 |
| :- | :- |
| `/` (맨 앞) | 슬래시 명령어 또는 스킬 실행 |
| `!` (맨 앞) | 셸 모드: 명령을 직접 실행하고 출력을 세션에 추가, Claude가 이에 응답 |
| `@` | 파일 경로 자동완성 (파일을 대화에 참조) |

---

## 7. 상황별 레시피

```bash
# 어제 하던 작업 이어서 하기
claude -c

# 이름 붙인 세션으로 작업하고 나중에 재개
claude -n auth-refactor
claude -r auth-refactor

# 수정 없이 계획만 먼저 세우기
claude --permission-mode plan

# CI/스크립트에서 JSON 결과 받기
claude -p "타입 에러 찾아줘" --output-format json --max-turns 5

# 로그 파일 분석
cat error.log | claude -p "에러 원인 요약해줘"

# 브랜치를 건드리지 않고 별도 worktree에서 작업
claude -w experiment
```

세션 안에서 자주 쓰는 흐름:

1. 새 프로젝트: `/init` → `CLAUDE.md` 다듬기 → `/memory`로 관리
2. 컨텍스트가 길어지면: `/context`로 확인 → `/compact` 또는 `/clear`
3. 잘못된 방향으로 갔으면: `Esc`로 멈추기 → `Esc` `Esc` 또는 `/rewind`로 되돌리기
4. 커밋 전: `/diff` → `/code-review` → `/security-review`

---

## 8. 클라우드 세션을 터미널로 가져오기 (teleport)

claude.ai/code(웹)에서 GitHub 저장소에 연결해 돌린 **클라우드 세션**을 로컬 터미널로 가져와 이어서 작업하는 방법입니다.

### 8-1. 세션 ID

- `cse_`로 시작하는 문자열이 클라우드 세션의 고유 ID입니다. 예: `cse_01EzKem5CAng9PjZcAxKBbsU`
- ID를 붙이면 그 세션을 바로 가져오고, 빼면 세션 목록에서 고를 수 있습니다.

### 8-2. 명령어

```bash
claude --teleport              # 클라우드 세션 목록에서 골라 가져오기
claude --teleport cse_xxxx     # ID로 바로 가져오기
claude --cloud "할 일"          # 반대로, 터미널에서 새 클라우드 세션 시작
```

세션 안에서는 `/teleport`로 가져오고, `/tasks`로 진행 상황을 봅니다.

> 터미널에서 클라우드로는 **새 세션만** 시작할 수 있습니다. 이미 진행 중인 터미널 세션을 클라우드로 보낼 수는 없습니다.

### 8-3. 실행 전 확인할 것

- **저장소 루트에서 실행:** 세션과 연결된 GitHub 저장소를 클론한 폴더의 루트에서 실행해야 합니다.
  - 루트 확인: `git rev-parse --show-toplevel`
  - 원격 확인: `git remote -v` (세션의 저장소 이름과 정확히 같아야 함)
- **브랜치 push:** 웹 세션에서 만든 브랜치가 원격에 push돼 있어야 teleport가 가져와 체크아웃합니다.
- **같은 계정:** 터미널 Claude Code가 웹과 같은 claude.ai 계정으로 로그인돼 있어야 합니다.
- **커밋 안 한 변경:** 브랜치 전환이 막히면 `git status`로 확인 후 `git stash`.

### 8-4. 자주 나는 오류

| 메시지 / 상황 | 원인과 해결 |
| :- | :- |
| `Couldn't resume the session` … `Run claude --teleport <ID> from a checkout of <저장소>` | 다른 폴더에서 실행함 → 해당 저장소 루트로 `cd` 후 다시 실행 |
| `--remote-control`로 연결한 세션이 목록에 없음 | Remote Control은 로컬 세션을 웹·앱에서 조작하는 기능이라 teleport 대상이 아님 → `claude --resume` 또는 `claude -c` |

### 8-5. 저장소 밖 폴더(상위 폴더 에셋 등)도 같이 쓰기

```bash
claude --teleport cse_xxxx --add-dir ..   # 가져오면서 상위 폴더 추가
```

이미 실행 중이면 `/add-dir ../`로 추가합니다.

> ⚠️ 저장소 밖 파일은 git 커밋 대상이 아닙니다. 게임에서 실제로 쓰는 에셋이라면 저장소 안으로 복사해야 다른 환경에서도 보입니다.

---

## 참고 링크

- [Commands (슬래시 명령어 전체 목록)](https://code.claude.com/docs/en/commands)
- [CLI reference](https://code.claude.com/docs/en/cli-reference)
- [Interactive mode (단축키)](https://code.claude.com/docs/en/interactive-mode)
- [Permission modes](https://code.claude.com/docs/en/permission-modes)
- [Skills](https://code.claude.com/docs/en/skills)
- [Claude Code on the web (`--cloud`, `--teleport`)](https://code.claude.com/docs/en/claude-code-on-the-web)
- [Remote Control](https://code.claude.com/docs/en/remote-control)
