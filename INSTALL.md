# claude-code-setup 설치 안내 (AI 에이전트용)

사용자의 컴퓨터에 이 레포의 Claude Code 설정을 설치 하기 위한 문서.

## 설치할 것

| 레포 경로 | 설치 위치 | 방식 |
| --- | --- | --- |
| `claude/skills/<스킬>/` | `~/.claude/skills/<스킬>` | 심볼릭 링크 |
| `claude/CLAUDE.md` | `~/.claude/CLAUDE.md` | 복사 또는 합치기 |
| `claude/settings.json` | `~/.claude/settings.json` | 복사 또는 합치기 |

## 순서

1. **clone**: `https://github.com/Randommagic/claude-code-setup.git`을 `~/claude-code-setup`에 clone한다. 이미 있으면 `git pull`만 한다.

2. **스킬 링크**: `claude/skills/` 아래 폴더마다 `~/.claude/skills/<스킬>`로 심볼릭 링크를 건다. 링크라서 이후 `git pull`만 하면 갱신된다.
   - macOS, Linux: `ln -s ~/claude-code-setup/claude/skills/<스킬> ~/.claude/skills/<스킬>`
   - Windows: PowerShell에서 `New-Item -ItemType SymbolicLink -Path "$HOME\.claude\skills\<스킬>" -Target "$HOME\claude-code-setup\claude\skills\<스킬>"`. 권한 오류가 나면 `-ItemType Junction`으로 바꾼다. Git Bash의 `ln -s`는 링크 대신 복사본을 만들 수 있으니 쓰지 않는다.
   - 같은 이름의 폴더나 링크가 이미 있으면 건드리지 말고 사용자에게 묻는다.

3. **CLAUDE.md, settings.json**: 대상 파일이 없으면 복사한다. 이미 있으면 덮어쓰지 않는다. 차이를 보여주고 어떻게 합칠지 사용자에게 묻는다.
   - 표현이나 위치가 달라도 기존과 겹치는 설정은 따로 짚고, 덧붙일지 둘지 묻는다. 추천안을 함께 준다.
   - 합치기 전에 기존 파일을 백업한다.

4. **확인**: 링크가 실제 링크인지(복사본이 아닌지) 확인하고, 설치한 것과 건너뛴 것을 사용자에게 짧게 보고한다. 스킬은 새 세션부터 보인다고 알린다.

## 스킬별 전제 조건

### orca-master

Orca 워커에게 작업을 맡기고 결과를 정리하는 master 운영 흐름.

- Orca가 설치돼 있어야 한다. `orca` CLI와 `orchestration` 스킬은 Orca가 깔아주므로 이 레포에 없다. `orca` 명령이 없으면 이 스킬 링크는 걸되, Orca가 없어서 아직 못 쓴다고 사용자에게 알린다.
- 프로젝트별 설정(에이전트, 기준 브랜치 등)은 넣지 않는다. 처음 쓸 때 스킬이 한 번 묻고 메모리에 남긴다.
