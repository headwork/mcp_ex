# mcp_ex — AINX 확장 모음

AINX 릴레이에 붙는 프로젝트별 확장. 폴더 하나가 확장 하나이고, AINX 트리 `.env` 의 `AINX_EX_PATH` 에 폴더 경로를 적어 연결한다(여러 개면 `;`).

| 폴더 | 프로젝트 | 내용 |
|---|---|---|
| `mcp_wesys` | wesys | WESYS 개발 보조 도구 14개 (구 wesys-dev-helper) — [README](mcp_wesys/README.md) |

확장 규약(진입점 `relay_tools.py` · `register_tools(registry)` · `ctx: AinxContext` · 충돌 시 BLOCKED)은 AINX 문서 `docs/guides/relay/mcp-config.md §5` 가 정본이다.
