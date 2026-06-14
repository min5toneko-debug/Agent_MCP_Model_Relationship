# AI Agent, MCP, Model의 관계

## 한눈에 보는 구조

```mermaid
flowchart LR
    Model["Model<br/>(추론/판단)"] <-->|"추론 요청/응답"| Agent["AI Agent<br/>(실행 루프: 계획 → 도구 호출 → 관찰 → 결정)"]
    Agent <-->|"도구 호출"| MCP["MCP Client / Server<br/>(외부 시스템 연결 표준)"]
```

- **Model**: 추론(reasoning)을 담당하는 핵심 — 입력을 받아 다음에 무엇을 할지 "생각"하는 부분. Agent와는 분리된 별도 서비스(API 호출 대상)로 존재.
- **Agent**: Model을 호출하는 실행 루프(orchestration layer) — Model의 결정을 실제 행동(도구 호출, 파일 수정, API 요청 등)으로 옮기고, 그 결과를 다시 Model에 피드백.
- **MCP(Model Context Protocol)**: Agent가 외부 도구·데이터 소스와 통신하는 방식을 표준화한 프로토콜 — "어떤 도구가 있는지, 어떻게 호출하는지"를 Model/Agent에게 일관된 형식으로 노출.

### 관계 다이어그램

```mermaid
flowchart TB
    User[사용자 요청] --> Agent["AI Agent<br/>(실행 루프: 계획 → 도구 호출 → 관찰 → 결정)"]

    Agent -->|"추론 요청"| Model["Model<br/>(추론/판단)"]
    Model -->|"판단 결과<br/>(tool call / 응답)"| Agent

    Agent <--> MCPClient["MCP Client"]
    MCPClient <--> MCPServer1["MCP Server<br/>(예: GitHub)"]
    MCPClient <--> MCPServer2["MCP Server<br/>(예: 파일 시스템)"]
    MCPServer1 --> System1[(GitHub API)]
    MCPServer2 --> System2[(로컬 파일)]

    Agent --> Response[최종 응답]
    Response --> User
```

각 요소는 서로 다른 책임을 가지며, 계층적으로 조합되어 동작합니다.

---

## 1. Model — 추론 엔진

Model(LLM)은 시스템의 "두뇌"입니다. 텍스트(및 도구 결과)를 입력으로 받아 다음 토큰을 생성하는 역할만 수행하며, 그 자체로는:

- 상태(state)를 유지하지 않음 (각 호출은 독립적)
- 외부 세계에 직접 작용할 수 없음 (파일 시스템, 네트워크 접근 불가)
- 어떤 도구가 존재하는지 모름 — 프롬프트에 도구 목록(스키마)이 주어져야 비로소 "이 도구를 쓸 수 있다"고 인식

Model이 할 수 있는 것은 정확히 하나: **주어진 컨텍스트(시스템 프롬프트 + 대화 이력 + 도구 스키마)를 바탕으로 다음 응답을 생성**하는 것입니다. 이 응답은 일반 텍스트일 수도 있고, "이 도구를 이런 인자로 호출하라"는 **tool call** 형태일 수도 있습니다.

```
입력: [system prompt, 대화 이력, 사용 가능한 도구 스키마]
출력: 텍스트 응답 또는 tool_use 요청
```

---

## 2. Agent — 실행 루프

Agent는 Model을 반복적으로 호출하면서 실제 작업을 완수하는 오케스트레이션 계층입니다. 전형적인 Agent 루프:

1. 사용자 요청 + 현재까지의 컨텍스트를 Model에 전달
2. Model이 텍스트 응답 또는 tool call을 반환
3. tool call이면 Agent가 실제로 해당 도구(함수, API, 파일 I/O 등)를 실행
4. 실행 결과를 컨텍스트에 추가하고 다시 1번으로 돌아감
5. Model이 더 이상 도구 호출 없이 최종 응답을 내면 루프 종료

```python
while True:
    response = model.generate(context)
    if response.is_tool_call:
        result = execute_tool(response.tool_name, response.tool_args)
        context.append(result)
    else:
        return response.text
```

핵심은: **Model은 "무엇을 할지" 결정만 하고, Agent가 "실제로 그것을 수행"**한다는 분리입니다. Agent는 도구 실행, 에러 처리, 재시도, 권한 검사, 컨텍스트 관리(요약, 압축) 등 Model 외부의 모든 책임을 집니다.

---

## 3. MCP — 도구/데이터 연결 표준

Agent가 사용할 수 있는 "도구"는 보통 다음과 같은 것들입니다:

- 파일 읽기/쓰기
- 데이터베이스 조회
- 외부 API 호출 (Slack, GitHub, Jira 등)
- 내부 시스템 명령 실행

문제는, 이런 도구들을 Agent마다 직접 통합(custom integration)하면 N개의 Agent × M개의 도구 = N×M개의 통합 코드가 필요해진다는 점입니다.

**MCP(Model Context Protocol)**는 이 문제를 해결하기 위한 표준 프로토콜입니다:

- **MCP Server**: 특정 시스템(예: GitHub, 파일 시스템, DB)에 대한 접근을 표준화된 인터페이스로 노출. "이 서버는 `create_issue`, `list_repos` 같은 도구를 제공한다"고 선언.
- **MCP Client**: Agent 쪽에서 MCP Server에 접속해 사용 가능한 도구 목록(스키마)을 가져오고, 필요할 때 호출.

```mermaid
flowchart LR
    Agent["Agent<br/>(MCP Client)"] <-->|"MCP 프로토콜<br/>(도구 목록/호출)"| MCPServer["MCP Server<br/>(GitHub 등)"]
    MCPServer --> System["실제 시스템<br/>(GitHub, DB, FS...)"]
```

이를 통해 N×M 문제가 N+M으로 줄어듭니다: 도구 제공자는 MCP Server를 한 번만 구현하면 모든 MCP 호환 Agent에서 사용 가능해지고, Agent는 MCP Client만 구현하면 모든 MCP Server에 접근 가능해집니다.

---

## 4. 세 요소의 관계 정리

| 요소 | 역할 | 비유 |
|------|------|------|
| **Model** | 입력을 보고 다음 행동을 "판단" | 두뇌 |
| **Agent** | Model의 판단을 실행하고 결과를 다시 먹임 (루프) | 신경계 + 손발 |
| **MCP** | Agent가 외부 세계와 통신하는 표준 인터페이스 | 손발에 맞는 표준 규격 도구 (소켓/플러그) |

### 실행 흐름 예시

사용자가 "이 리포지토리의 열린 PR 목록을 보여줘"라고 요청한 경우:

1. **Agent**가 사용자 요청 + 시스템 프롬프트 + (MCP를 통해 알게 된) 사용 가능한 도구 목록을 **Model**에 전달
2. **Model**이 "`github.list_pull_requests` 도구를 호출해야겠다"고 판단하고 tool call 생성
3. **Agent**가 이 tool call을 받아 **MCP Client**를 통해 GitHub **MCP Server**에 실제 요청 전송
4. MCP Server가 GitHub API를 호출해 결과를 반환
5. **Agent**가 결과를 컨텍스트에 추가하여 다시 **Model**에 전달
6. **Model**이 결과를 바탕으로 사람이 읽을 수 있는 최종 응답 생성
7. **Agent**가 이 응답을 사용자에게 전달

```mermaid
sequenceDiagram
    actor User as 사용자
    participant Agent as AI Agent
    participant Model as Model
    participant MCPClient as MCP Client
    participant MCPServer as MCP Server (GitHub)
    participant GitHub as GitHub API

    User->>Agent: "이 리포지토리의 열린 PR 목록을 보여줘"
    Agent->>Model: 요청 + 시스템 프롬프트 + 도구 목록 전달
    Model-->>Agent: tool call (github.list_pull_requests)
    Agent->>MCPClient: tool call 전달
    MCPClient->>MCPServer: list_pull_requests 호출
    MCPServer->>GitHub: API 요청
    GitHub-->>MCPServer: PR 목록 응답
    MCPServer-->>MCPClient: 결과 반환
    MCPClient-->>Agent: 결과 전달
    Agent->>Model: 결과를 컨텍스트에 추가하여 재요청
    Model-->>Agent: 최종 응답 생성
    Agent-->>User: 최종 응답 전달
```

### 의존 관계

- MCP는 Model 없이도 존재할 수 있음 (단순 프로토콜이므로)
- Agent는 Model 없이는 동작 불가 (의사결정 주체가 없음)
- Agent는 MCP 없이도 동작 가능 (도구를 직접 하드코딩하면 됨) — 단, 확장성이 떨어짐
- 즉, **Model은 필수 코어**, **MCP는 선택적이지만 표준화된 확장 메커니즘**, **Agent는 이 둘을 엮는 컨테이너**

---

## 5. 자주 헷갈리는 점

- **"MCP가 Agent를 만들어주는 게 아니다"**: MCP는 도구 접근을 표준화할 뿐, 실행 루프나 의사결정 로직은 Agent가 직접 구현해야 함.
- **"Model이 도구를 직접 호출하는 게 아니다"**: Model은 "이 도구를 이 인자로 호출해라"라는 *요청*만 생성. 실제 호출(네트워크 요청, 프로세스 실행 등)은 항상 Agent(또는 MCP Client)가 수행.
- **"하나의 Agent가 여러 Model/MCP Server를 쓸 수 있다"**: Agent는 특정 작업에 적합한 Model을 선택하거나, 여러 MCP Server에 동시 접속해 다양한 도구를 조합할 수 있음. 1:1:1 관계가 아님.
