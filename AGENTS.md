# AGENTS.md — slackMCP (Codex Dev Guide)

## 0) Repo Goal

slackMCP는 Slack Bot ↔ LLM Clients를 MCP로 연동한다.

- Slack에서 사용자가 메시지로 명령을 보낸다.
- LLM client(agents)가 일을 수행한다.
- 완료 시 Slack으로 결과/완료 알림을 보낸다.
- 궁극적으로 Slack에 들어가지 않아도(클라이언트를 통해) 업무 수행이 가능해야 한다.

## 1) Prime Directive (가장 중요한 규칙)

- 기존 코드의 **스타일/패턴/구조를 유지**한다.
- 변경은 **최소 단위(국소 수정)** 로 한다.
- 불필요한 리팩터링, 대규모 파일 이동, 광범위한 rename은 금지한다.
- 동작/프로토콜 경계(특히 MCP Streamable HTTP)는 계약으로 간주하고 함부로 변경하지 않는다.

## 2) Tech Stack & Runtime

- Language: Python 3.x (레포 설정에 맞춤)
- Web: FastAPI
- Transport: MCP over Streamable HTTP
- Server run: uvicorn
- Env loading: python-dotenv (`load_dotenv()`)

## 3) Naming & Style Conventions

- **Naming: CamelCase** 를 기본으로 한다.
  - 클래스: CamelCase
  - (프로젝트 합의에 따라) 함수/변수도 CamelCase를 우선한다.
- 상수는 대문자 SNAKE_CASE 사용을 유지한다. (예: `DEFAULT_HTTP_PATH`, `OAUTH_TOKEN_TTL`)
- 타입 힌트 적극 사용:
  - `Optional`, `Mapping`, `Dict[str, Any]`, `AsyncIterator[bytes]` 등 표준 typing 유지
- “작은 유틸 함수”를 선호한다:
  - 예: `_parse_allowed_origins`, `_extract_bearer`, `_prune_expired`
- 내부 헬퍼는 `_` prefix로 시작한다. (예: `_auth_ok`, `_json_error`)

## 4) Error Handling & Responses

- HTTP status는 `http.HTTPStatus`를 우선 사용한다.
- JSON 오류는 공통 헬퍼로 생성한다:
  - JSON-RPC 오류는 `mcp_core.json_rpc_error(code, message, id)` 형태를 유지한다.
- 입력 파싱 실패는 아래 원칙을 따른다:
  - JSON decode 실패 → Parse error (-32700)
  - JSON-RPC payload validation 실패 → Invalid Request (-32600)
- 인증 실패는 `WWW-Authenticate` 헤더 포함한 401 응답을 준다.

## 5) Security / Auth / OAuth Patterns

- Bearer token extraction:
  - `Authorization: Bearer <token>`
- 토큰/코드 저장소는 in-memory dict 패턴을 사용한다:
  - `AUTH_CODES`, `ACCESS_TOKENS`, `REFRESH_TOKENS`, `CLIENTS`
- TTL 기반 만료 처리:
  - `expires_at` 필드
  - `_prune_expired(store)` 호출로 청소
- 민감정보 로깅 금지:
  - 토큰은 prefix 일부만(예: 앞 6글자) 디버그로 제한한다.
- Allowed Origin 정책:
  - `MCP_ALLOWED_ORIGINS`가 있으면 allowlist strict
  - 없으면 `localhost/127.0.0.1`만 허용하는 보수적 기본값 유지
- Redirect URI는 로컬만 허용:
  - scheme=http, hostname in {localhost, 127.0.0.1}
- PKCE S256 사용:
  - SHA256 → base64url → padding 제거

## 6) HTTP & Streaming Rules (MCP Streamable HTTP)

- MCP endpoint:
  - `POST {DEFAULT_HTTP_PATH}` : JSON-RPC payload 수신 후 응답 반환
  - `GET  {DEFAULT_HTTP_PATH}` : SSE keep-alive 스트림 (text/event-stream)
- Accept 처리 규칙:
  - 빈 Accept는 허용
  - `*/*` 허용
  - `application/json` 허용
  - (옵션) `text/event-stream` 허용 시 allow_event_stream=True
- Body size 제한:
  - `MAX_BODY_BYTES` 초과 시 413 + JSON-RPC error
- POST에서 `Accept: text/event-stream`이면:
  - 응답을 SSE frame으로 변환하여 `StreamingResponse`로 반환한다.
  - SSE 포맷: `data: {json}\n\n`
- GET keepalive:
  - 최초 `: connected\n\n`
  - 주기적으로 `: keep-alive\n\n`
  - disconnect 감지 시 루프 종료
  - headers:
    - `Cache-Control: no-cache`
    - `X-Accel-Buffering: no`

## 7) FastAPI App Settings

- 문서 노출 금지:
  - `FastAPI(openapi_url=None, docs_url=None, redoc_url=None)`
- Response는 `JSONResponse`, `RedirectResponse`, `StreamingResponse`를 명시적으로 사용한다.

## 8) Env & Config Rules

- Env 기본값 패턴을 유지한다:
  - `os.getenv("NAME", default)`
  - int env는 `_int_env()` 헬퍼를 통해 파싱 실패 시 default로 폴백
- 주요 env:
  - `MCP_PATH`, `MCP_HOST`, `MCP_PORT`
  - `MCP_MAX_BODY_BYTES`
  - `MCP_ALLOWED_ORIGINS`
  - `MCP_OAUTH_CODE_TTL`, `MCP_OAUTH_TOKEN_TTL`, `MCP_OAUTH_REFRESH_TOKEN_TTL`

## 9) Logging Rules

- logger name은 기능 단위로 명확히:
  - 예: `logging.getLogger("mcp-oauth")`
- 기본 로깅 레벨 INFO
- 인증/토큰 관련은 debug에 최소 정보만 남긴다.

## 10) Testing (pytest)

- 테스트 프레임워크는 **pytest**를 사용한다.
- 신규 기능/버그 수정 시:
  - 최소 1개 이상의 테스트로 계약을 고정한다.
- 스트리밍/인증/Accept/origin/body-limit 같은 경계 로직은 우선순위 높게 테스트한다.

권장 테스트 범위(최소):

- `_accept_ok` 규칙 (빈 값, _/_, json, event-stream)
- origin allow 정책 (env allowlist 유/무)
- body size limit (MAX_BODY_BYTES)
- OAuth authorize/token 플로우 (PKCE 포함)
- SSE 응답 프레이밍 (`data: ...\n\n`) 및 keepalive 포맷

## 11) Non-Goals (Codex가 하면 안 되는 것)

- 의존성 추가/교체는 금지 (필요 시 변경 이유와 범위를 PR에 명확히 기록)
- 프로토콜/엔드포인트 경로/응답 프레이밍 변경 금지 (테스트/문서 동반 없이는 불가)
- 보안 정책 완화(Origin/redirect/토큰 처리) 금지
- 로그에 시크릿/토큰 원문 출력 금지

## 12) Implementation Checklist (작업 종료 전)

- 기존 패턴 유지했는가?
- 변경 범위가 최소인가?
- pytest 통과하는가?
- 스트리밍/SSE 프
