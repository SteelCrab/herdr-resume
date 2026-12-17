# herdr-resume

Herdr App에서 컴퓨터를 다시 켜도 코딩 에이전트 대화가 다시 열리게 합니다.

Herdr Core는 잃어버린 터미널을 다시 열 때, 프로그램이 OSC 7577(Program Resume Protocol)로 알려 준 명령을 실행합니다. 이 명령을 스스로 알리지 않는 에이전트를 위해 `herdr-resume`이 대신 알립니다.

| 에이전트 | 다시 켠 뒤 실행되는 명령 | 방법 |
|---|---|---|
| Claude Code | `claude [옵션] --resume <ID>` | Claude 훅 |
| opencode | `opencode -s <세션ID>` | 래퍼 + `opencode.db` 감시 |
| agy (Antigravity CLI) | `agy -c` (이 폴더의 마지막 대화) | 래퍼 |
| codex | `codex resume <ID>` | codex 자체 기능. 설정 필요 없음 |

## 설치

```sh
mkdir -p ~/.local/bin
cp herdr-resume ~/.local/bin/ && chmod +x ~/.local/bin/herdr-resume
```

`~/.claude/settings.json`의 `hooks`에 세 이벤트를 추가합니다. 기존 훅이 있으면 목록에 덧붙입니다.

```json
"hooks": {
  "SessionStart":     [{ "hooks": [{ "type": "command", "command": "\"$HOME/.local/bin/herdr-resume\" hook", "timeout": 5 }] }],
  "UserPromptSubmit": [{ "hooks": [{ "type": "command", "command": "\"$HOME/.local/bin/herdr-resume\" hook", "timeout": 5 }] }],
  "SessionEnd":       [{ "hooks": [{ "type": "command", "command": "\"$HOME/.local/bin/herdr-resume\" hook", "timeout": 5 }] }]
}
```

`~/.zshrc` 끝에 추가합니다. Herdr 터미널에서만 동작합니다.

```zsh
if [[ -n $OSC7577_TOKEN && -x $HOME/.local/bin/herdr-resume ]]; then
  opencode() { "$HOME/.local/bin/herdr-resume" wrap opencode "$@"; }
  agy() { "$HOME/.local/bin/herdr-resume" wrap agy "$@"; }
fi
```

마지막 화면도 보려면 `~/.config/herdr-core/config.toml`에 `restore_screen = true`를 넣습니다.

원격 머신(`hc machine add`)에서 쓰려면 그 머신에도 똑같이 설치합니다.

## 동작

- `/exit` 같은 정상 종료에서는 기록이 지워집니다. 컴퓨터 종료나 종료 신호에서는 기록이 남습니다.
- 처음 프롬프트(`-p`, `-i`)와 세션 선택 옵션은 다시 붙이지 않습니다. 모델, 권한 모드 같은 옵션만 다시 붙입니다.
- 출력 모드(`claude -p`, `agy -p`)와 하위 명령(`opencode run`)은 건드리지 않습니다.
- 문제를 찾을 때는 `HERDR_RESUME_DEBUG=1`을 붙여 실행합니다. 훅 이벤트가 `$TMPDIR/herdr-resume/debug.log`에 남습니다.

## 한계

- 실험 단계입니다. 각 단계는 시험했지만, 실제 재부팅으로는 아직 확인하지 않았습니다.
- Claude 세션 안에서 `/model`로 바꾼 모델은 저장되지 않습니다.
- opencode를 같은 폴더에서 두 개 띄우면 세션 ID가 섞일 수 있습니다.
- opencode 지원은 opencode 내부 데이터베이스 구조(`session_v2`)에 의존합니다.

## 요구 사항

- Herdr App (Herdr Core, OSC 7577 지원)
- Python 3.9 이상 (`/usr/bin/python3`), 표준 라이브러리만 사용
- macOS 또는 Linux

시험한 버전: macOS, Claude Code 2.1.345, opencode 2.5.1, codex 0.177.3, agy 1.5.32
