# Python ADK Learning Roadmap

This comprehensive roadmap guides you from beginner to expert in building AI agents with the Python Agent Development Kit (ADK). The curriculum follows a **foundation-first, event-driven thinking** approach designed to build deep understanding, not just surface-level API knowledge.

## Why This Approach?

### ADK is Layered Architecture

Each concept builds on the previous one. Skipping layers creates knowledge gaps that compound:

```
┌─────────────────────────────────────────┐
│         Production Deployment           │
├─────────────────────────────────────────┤
│      Streaming & Real-Time              │
├─────────────────────────────────────────┤
│      Multi-Agent Orchestration          │
├─────────────────────────────────────────┤
│      Callbacks & Interception           │
├─────────────────────────────────────────┤
│      State & Session Management         │
├─────────────────────────────────────────┤
│      Tools & Context                    │
├─────────────────────────────────────────┤
│      Single Agent Fundamentals          │
└─────────────────────────────────────────┘
```

### Key Mental Models

Before diving in, internalize these principles:

1. **ADK is Event-Driven, Not Request-Response** - Every `run_async()` yields a stream of events; the response is just one event type
2. **State is the Communication Mechanism** - Agents communicate through state, not return values
3. **Instructions + Tools = Behavior** - Code doesn't control agent decisions; instructions and available tools do
4. **Callbacks are Interceptors** - They intercept and optionally modify the execution flow
5. **Composition Over Complexity** - Build simple agents, compose them into complex systems

---

## Phase 1: Foundation

**Goal:** Build correct mental models and create your first working agent.

### Step 1.1: Installation & Setup

Get your environment ready:

```bash
pip install google-adk
```

Configure your API key and understand project structure:

- `agent.py` - Agent definition
- `__init__.py` - Package initialization
- `.env` - Environment variables

**Resources:**

- [Python Quickstart](../get-started/python.md)
- [Installation Guide](../get-started/installation.md)

### Step 1.2: Your First Agent

Create a basic `LlmAgent` and understand its core components:

```python
from google.adk.agents import Agent

root_agent = Agent(
    model='gemini-2.0-flash',
    name='my_agent',
    instruction='You are a helpful assistant.',
    tools=[some_function]
)
```

**Key concepts:**

- Agent identity (`name`, `description`)
- Model selection
- Instructions (agent behavior)
- Basic tool integration

**Milestone:** Run `adk web` and have a conversation with your agent.

### Step 1.3: Understanding Events

ADK is fundamentally event-driven:

```python
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.genai import types

session_service = InMemorySessionService()
runner = Runner(agent=root_agent, app_name="app", session_service=session_service)

content = types.Content(role='user', parts=[types.Part(text="Your query")])
async for event in runner.run_async(user_id="user1", session_id="session1", new_message=content):
    if event.is_final_response():
        print(event.content.parts[0].text)
```

**Milestone:** Print all events from a single query to understand the execution flow.

### Step 1.4: Function Tools

Learn how Python functions become agent tools:

```python
def get_weather(city: str) -> dict:
    """Get current weather for a city.

    Args:
        city: The city name to get weather for.

    Returns:
        Weather information including temperature and conditions.
    """
    return {"city": city, "temperature": 72, "conditions": "sunny"}
```

**Key principles:**

- Docstrings are critical - LLM reads them to understand tool purpose
- Clear parameter names (`city` not `x`)
- Return dictionaries with descriptive data
- Type hints enable automatic schema generation

**Resources:**

- [Function Tools Guide](../tools-custom/function-tools.md)

**Milestone:** Agent successfully uses 3+ custom tools you created.

---

## Phase 2: State Mastery

**Goal:** Build stateful, multi-turn agents that remember context.

### Step 2.1: Sessions

Understand the session lifecycle:

- **Session**: One conversation thread with unique ID
- **SessionService**: Manages sessions (create, retrieve, update, delete)

**Resources:**

- [Sessions Overview](../sessions/index.md)
- [Session Details](../sessions/session.md)

### Step 2.2: State Prefixes

Master the four state scopes:

| Prefix | Scope | Persistence |
|--------|-------|-------------|
| `state['key']` | Session-specific | Yes (with proper service) |
| `state['user:key']` | User-level, shared across sessions | Yes |
| `state['app:key']` | App-level, shared across all users | Yes |
| `state['temp:key']` | Invocation-only | No (discarded after each turn) |

```python
# In tools or callbacks
context.state['user_preference'] = 'dark_mode'
context.state['temp:intermediate_result'] = data
```

**Resources:**

- [State Management](../sessions/state.md)

### Step 2.3: Instruction Templates

Inject state into agent instructions automatically:

```python
agent = LlmAgent(
    name="PersonalizedAgent",
    instruction="User prefers: {user_preference}. Help them accordingly."
)
```

**Milestone:** Tool persists user preference that agent uses in responses.

### Step 2.4: Output Keys

Automatically save agent responses to state:

```python
agent = LlmAgent(
    name="step1",
    instruction="Generate something...",
    output_key="step1_result"  # Auto-saves response to state
)
```

**Milestone:** Build a two-step workflow where step 2 uses step 1's output.

---

## Phase 3: Execution Control

**Goal:** Intercept, modify, and guard agent behavior using callbacks.

### Step 3.1: Callback Types

Learn all six callback types and when they fire:

| Callback | When It Fires | Use Case |
|----------|---------------|----------|
| `before_agent_callback` | Before agent execution | Skip agent, return cached response |
| `after_agent_callback` | After agent execution | Modify output, logging |
| `before_model_callback` | Before LLM call | Guardrails, input validation |
| `after_model_callback` | After LLM response | Filter output, post-processing |
| `before_tool_callback` | Before tool execution | Authorization, caching |
| `after_tool_callback` | After tool execution | Sanitize outputs |

### Step 3.2: Implementing Guardrails

```python
from google.adk.agents.callback_context import CallbackContext
from google.adk.models import LlmRequest, LlmResponse
from typing import Optional

def safety_check(context: CallbackContext, request: LlmRequest) -> Optional[LlmResponse]:
    """Block harmful requests."""
    if "dangerous_keyword" in str(request).lower():
        return LlmResponse(text="I can't help with that request.")
    return None  # Proceed normally

agent = LlmAgent(
    name="SafeAgent",
    instruction="Be helpful.",
    before_model_callback=safety_check
)
```

### Step 3.3: Tool Caching

```python
def cache_tool(context: CallbackContext, tool_name: str, args: dict) -> Optional[dict]:
    """Return cached result if available."""
    cache_key = f"cache:{tool_name}:{hash(str(args))}"
    if cached := context.state.get(cache_key):
        return cached
    return None  # Execute tool normally

agent = LlmAgent(..., before_tool_callback=cache_tool)
```

**Resources:**

- [Types of Callbacks](../callbacks/types-of-callbacks.md)
- [Callback Patterns](../callbacks/design-patterns-and-best-practices.md)

**Milestone:** Implement safety guardrails and tool caching in your agent.

---

## Phase 4: Multi-Agent Orchestration

**Goal:** Build complex systems with multiple coordinated agents.

### Step 4.1: Agent Hierarchy

Agents can have sub-agents (parent-child relationships):

```python
weather_agent = LlmAgent(name="WeatherBot", description="Handles weather queries", ...)
booking_agent = LlmAgent(name="BookingBot", description="Handles reservations", ...)

coordinator = LlmAgent(
    name="Coordinator",
    instruction="Route weather questions to WeatherBot, booking requests to BookingBot.",
    sub_agents=[weather_agent, booking_agent]
)
```

**Resources:**

- [Multi-Agent Systems](../agents/multi-agents.md)

### Step 4.2: Workflow Agents

Use deterministic orchestration patterns:

=== "SequentialAgent"

    Run sub-agents one after another, sharing state:

    ```python
    from google.adk.agents import SequentialAgent

    fetch = LlmAgent(name="Fetcher", output_key="raw_data", ...)
    process = LlmAgent(
        name="Processor",
        instruction="Process this data: {raw_data}",
        output_key="processed_data"
    )

    pipeline = SequentialAgent(
        name="DataPipeline",
        sub_agents=[fetch, process]
    )
    ```

=== "ParallelAgent"

    Run sub-agents concurrently:

    ```python
    from google.adk.agents import ParallelAgent

    parallel = ParallelAgent(
        name="ParallelGatherer",
        sub_agents=[agent_a, agent_b, agent_c]
    )
    ```

=== "LoopAgent"

    Run sub-agents repeatedly until condition:

    ```python
    from google.adk.agents import LoopAgent

    loop = LoopAgent(
        name="RetryLoop",
        sub_agents=[check_agent, action_agent],
        max_iterations=5
    )
    ```

**Resources:**

- [Sequential Agents](../agents/workflow-agents/sequential-agents.md)
- [Parallel Agents](../agents/workflow-agents/parallel-agents.md)
- [Loop Agents](../agents/workflow-agents/loop-agents.md)

### Step 4.3: Custom Agents

For complex logic, inherit from `BaseAgent`:

```python
from google.adk.agents import BaseAgent
from google.adk.agents.invocation_context import InvocationContext
from google.adk.events import Event
from typing import AsyncGenerator

class ConditionalAgent(BaseAgent):
    async def _run_async_impl(self, ctx: InvocationContext) -> AsyncGenerator[Event, None]:
        if ctx.session.state.get("user_tier") == "premium":
            async for event in self.premium_agent.run_async(ctx):
                yield event
        else:
            async for event in self.free_agent.run_async(ctx):
                yield event
```

**Resources:**

- [Custom Agents](../agents/custom-agents.md)

**Milestone:** Build a 3-agent system with coordinator routing to specialists.

---

## Phase 5: Advanced Integrations

**Goal:** Extend your agents with external tools and multiple models.

### Step 5.1: MCP Tools

Use tools from external MCP servers:

```python
from google.adk.tools.mcp_tool import McpToolset
from google.adk.tools.mcp_tool.mcp_session_manager import StdioConnectionParams
from mcp import StdioServerParameters

agent = LlmAgent(
    name="FileHelper",
    tools=[
        McpToolset(
            connection_params=StdioConnectionParams(
                server_params=StdioServerParameters(
                    command='npx',
                    args=["-y", "@modelcontextprotocol/server-filesystem", "/path"]
                )
            )
        )
    ]
)
```

**Resources:**

- [MCP Tools](../tools-custom/mcp-tools.md)

### Step 5.2: Multi-Model Support

Use different LLMs in the same codebase:

```python
from google.adk.models.lite_llm import LiteLlm

agent_gpt = LlmAgent(
    name="GPT_Agent",
    model=LiteLlm(model="openai/gpt-4o")
)

agent_claude = LlmAgent(
    name="Claude_Agent",
    model=LiteLlm(model="anthropic/claude-sonnet-4-20250514")
)
```

**Resources:**

- [Models & Authentication](../agents/models.md)

### Step 5.3: OpenAPI Tools

Auto-generate tools from API specifications:

**Resources:**

- [OpenAPI Tools](../tools-custom/openapi-tools.md)

**Milestone:** Agent uses MCP filesystem tools and multiple model backends.

---

## Phase 6: Real-Time & Streaming

**Goal:** Build interactive, real-time voice and video agents.

### Step 6.1: Streaming Basics

Stream events to clients in real-time:

```python
async for event in runner.run_async(...):
    # Send each event to frontend immediately
    await websocket.send(event.to_json())
```

### Step 6.2: Bidirectional Streaming

Enable real-time voice conversations:

- `runner.run_live()` - Bidirectional streaming mode
- `LiveRequestQueue` - Queue messages to agent
- Live API (Gemini models only)

**Resources:**

- [Bidi-streaming Overview](../streaming/index.md)
- [Streaming Development Guide](../streaming/dev-guide/part1.md)

**Milestone:** Build a voice-enabled agent with interruption capability.

---

## Phase 7: Production Deployment

**Goal:** Deploy and operate agents at scale.

### Step 7.1: Session Persistence

Choose the right session service:

| Service | Use Case |
|---------|----------|
| `InMemorySessionService` | Development/testing only |
| `VertexAiSessionService` | Google Cloud production |
| `DatabaseSessionService` | Self-managed databases |

### Step 7.2: Deployment Options

=== "Cloud Run"

    ```bash
    adk deploy cloud_run --project=my-proj --region=us-central1 ./agent_dir
    ```

=== "Agent Engine"

    Fully managed on Vertex AI.

=== "GKE"

    Kubernetes deployment for maximum control.

**Resources:**

- [Cloud Run Deployment](../deploy/cloud-run.md)
- [Agent Engine](../deploy/agent-engine.md)
- [GKE Deployment](../deploy/gke.md)

### Step 7.3: Observability

Set up monitoring and debugging:

- Logging
- Tracing
- Performance metrics

**Resources:**

- [Logging](../observability/logging.md)
- [Cloud Trace](../observability/cloud-trace.md)

### Step 7.4: Evaluation

Measure and improve agent quality:

**Resources:**

- [Evaluation Overview](../evaluate/index.md)
- [User Simulation](../evaluate/user-sim.md)

**Milestone:** Agent deployed to Cloud Run with session persistence and monitoring.

---

## Milestone Projects

Build these projects to validate your understanding at each phase:

| Phase | Project | Skills Validated |
|-------|---------|------------------|
| 1-2 | **Personal Assistant** - Multi-turn agent with calendar/reminder tools | Tools, state, sessions |
| 3 | **Safe Assistant** - Add content moderation and logging | Callbacks |
| 4 | **Research Team** - Coordinator + Searcher + Summarizer agents | Multi-agent orchestration |
| 5-6 | **Voice Assistant** - Real-time voice interaction | Streaming, integrations |
| 7 | **Production Deploy** - Deploy research team to Cloud Run | Full production path |

---

## Knowledge Dependency Tree

```
Installation & First Agent (Foundation)
├── Understanding Tools
│   ├── Tool Definition (Docstrings, Types, Returns)
│   ├── Tool Execution (Async patterns)
│   └── Long-Running Tools
├── Session & State Management
│   ├── Session Concept
│   ├── State Prefixes (session:, user:, app:, temp:)
│   ├── State Persistence
│   └── Instruction Templating
├── Callbacks (Safety, Caching, Logging)
│   ├── Before/After Model Callbacks
│   ├── Before/After Tool Callbacks
│   └── Before/After Agent Callbacks
└── Multi-Agent Systems
    ├── Agent Hierarchy
    ├── Workflow Agents (Sequential, Parallel, Loop)
    ├── Custom Agents
    ├── LLM-Driven Delegation
    └── Advanced Patterns
        ├── Streaming & Live Interaction
        ├── Multi-Model Support
        ├── MCP Integration
        └── Production Deployment
```

---

## Next Steps

Ready to start? Begin with [Python Quickstart](../get-started/python.md) and work through each phase systematically. The [Agent Team Tutorial](../tutorials/agent-team.md) provides a comprehensive hands-on example that covers many of these concepts.
