# 한글파일럿 (HWPilot) for Claude

한글 파일(.hwp · .hwpx)을 Claude 대화 안에서 열고, 대화와 자료로 문서를 작성하고 수정해 한글 파일로 돌려받는 플러그인입니다.

- 웹사이트: https://hwpilot.com
- 개인정보 처리방침: https://hwpilot.com/privacy
- 이용약관: https://hwpilot.com/terms
- 문의: contact@hwpilot.com

## 설치

Claude Code 에서:

```
/plugin marketplace add tyohnn/hwpilot-claude-plugin
/plugin install hwp-pilot@hwpilot
```

claude.ai 에서는 설정의 커넥터에서 `https://hwpilot.com/api/mcp` 를 추가해도 같은 도구를 씁니다. 처음 부를 때 한글파일럿 계정으로 로그인합니다.

## 이 레포에 있는 것

| 자리 | 무엇 |
|---|---|
| `.claude-plugin/plugin.json` | 플러그인 정보 |
| `.claude-plugin/marketplace.json` | 이 레포를 마켓플레이스로 쓰게 하는 목록 |
| `.mcp.json` | 원격 MCP 서버(`https://hwpilot.com/api/mcp`) |
| `skills/` | 도구를 부르는 순서를 적은 스킬 |
| `assets/` | 아이콘 |

한글 엔진과 편집기, 문서 디자인과 양식은 MCP 서버가 맡습니다. 이 레포에는 서버의 코드가 없습니다.

이 레포는 한글파일럿 저장소의 `plugin/` 에서 내보낸 것입니다. 고칠 것이 있으면 이슈로 알려 주세요.
