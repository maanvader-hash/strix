# Strix Architecture and Execution Flow

This document combines a **black-box** overview (how users experience Strix) and a **white-box** walkthrough (how core modules collaborate under the hood). It is intended as a deep guide for contributors and operators who want to reason about Strix scans end to end.

## Black-box mental model

At a high level, Strix behaves like an automated penetration tester that accepts one or more targets, spins up an isolated sandbox, and reports validated findings. Users interact with a CLI or TUI, configure an LLM provider, and supply the targets to scan. The tool orchestrates Docker to create a sandbox where agent teams execute reconnaissance, exploitation attempts, and proof-of-concept validation.

```mermaid
flowchart LR
    U[User] --> CLI[CLI/TUI (strix)]
    CLI -->|env vars, args| CFG[Config Validation]
    CFG -->|docker image| DKR[Docker Sandbox]
    CFG -->|LLM creds| LLM[LLM Provider]
    DKR -->|tool server & APIs| AGT[Agent Orchestrator]
    AGT -->|findings| REP[Vulnerability Reports]
    REP --> U
```

**Key external dependencies:**

- **Docker**: required to launch the sandbox image (`ghcr.io/usestrix/strix-sandbox`) where tools run.【F:strix/interface/main.py†L20-L23】【F:strix/runtime/docker_runtime.py†L14-L18】
- **LLM provider credentials**: pulled from environment variables (`STRIX_LLM`, `LLM_API_KEY`, optional base URLs) and validated before scans start.【F:strix/interface/main.py†L18-L20】【F:strix/interface/main.py†L31-L74】

## White-box walkthrough

### Entry point and configuration

1. **Command dispatch**: The `pyproject.toml` exposes the `strix` console script, which invokes `strix.interface.main:main` to parse CLI/TUI arguments and orchestrate the run.【F:pyproject.toml†L38-L42】
2. **Environment validation**: `validate_environment()` checks required environment variables, renders helpful Rich panels, and aborts on missing credentials.【F:strix/interface/main.py†L31-L119】
3. **Runtime readiness**: `check_docker_installed()` ensures the Docker CLI is available, while `warm_up_llm()` does a lightweight round-trip call to the configured LLM via LiteLLM to verify connectivity before any work begins.【F:strix/interface/main.py†L119-L173】【F:strix/interface/main.py†L173-L230】
4. **Target preparation**: Utility functions infer target types (repo, local code, URL, IP), optionally clone repositories, and copy local sources into per-run workspace subdirectories so the sandbox can see them.【F:strix/interface/utils.py†L22-L39】【F:strix/interface/utils.py†L306-L383】

```mermaid
sequenceDiagram
    participant User
    participant Main as interface/main.py
    participant Utils as interface/utils.py
    User->>Main: Run `strix ...`
    Main->>Main: validate_environment()
    Main->>Main: check_docker_installed()
    Main->>Main: warm_up_llm()
    Main->>Utils: infer_target_type()/clone_repository()
    Utils-->>Main: targets_info + workspace paths
    Main->>Main: choose CLI or TUI runner
```

### Sandbox lifecycle (Docker runtime)

The `DockerRuntime` implements `AbstractRuntime` to provision and tear down the sandbox that hosts tools and agent actions.【F:strix/runtime/runtime.py†L1-L23】【F:strix/runtime/docker_runtime.py†L13-L27】

- **Port and token selection**: `_find_available_port()` binds ephemeral ports for the Caido proxy and the tool server; `_generate_sandbox_token()` issues a random token shared with the sandbox for authenticated tool calls.【F:strix/runtime/docker_runtime.py†L29-L51】
- **Container creation with retries**: `_create_container_with_retry()` verifies the sandbox image, removes stale containers, sets up port mappings and environment variables, and initializes the container before agents connect.【F:strix/runtime/docker_runtime.py†L53-L130】
- **Rehydration and cleanup**: `_get_or_create_scan_container()` reuses existing labeled containers when possible, while `destroy_sandbox()` stops and removes containers when scans end or fail.【F:strix/runtime/docker_runtime.py†L132-L201】【F:strix/runtime/docker_runtime.py†L261-L292】

```mermaid
flowchart TD
    A[get sandbox request] --> B[find/allocate ports]
    B --> C[verify/pull image]
    C --> D[start container with labels]
    D --> E[configure tool server token]
    E --> F[initialize tool server + Caido]
    F --> G[sandbox ready for agents]
```

### Agent orchestration

The agent layer translates scan objectives into iterative tool calls while maintaining state, telemetry, and cooperative workflows.

- **Agent factory and prompts**: Each agent subclass auto-loads Jinja prompt templates from its directory via the `AgentMeta` metaclass, keeping prompts colocated with code.【F:strix/agents/base_agent.py†L17-L43】
- **Initialization and telemetry**: `BaseAgent.__init__` wires up the LLM client, initializes `AgentState`, logs the agent graph, and signals scan/sub-agent creation events to the global tracer for live reporting.【F:strix/agents/base_agent.py†L45-L110】
- **Main loop**: `agent_loop()` drives execution by reading/writing messages, enforcing iteration limits, pausing for user input in interactive mode, and dispatching tool invocations via `process_tool_invocations()`; termination conditions trigger final result handling.【F:strix/agents/base_agent.py†L112-L208】
- **Root task shaping**: `StrixAgent.execute_scan()` transforms the CLI/TUI scan configuration into a structured task description (repositories, local code, URLs, IPs, and user instructions) before entering the base loop.【F:strix/agents/StrixAgent/strix_agent.py†L10-L63】

```mermaid
stateDiagram-v2
    [*] --> Initialize
    Initialize --> AcquireSandbox
    AcquireSandbox --> Plan
    Plan --> Act
    Act --> Observe
    Observe --> Plan: new findings/messages
    Plan --> Finish: finish tool call
    Finish --> [*]
    note right of Act: process_tool_invocations()
    note left of Plan: LLM reasoning via prompt templates
```

### Telemetry and reporting

Strix captures structured run data for dashboards and CLI/TUI live panels.

- **Tracer registry**: `Tracer` instances are stored globally for access across modules, track agents, tool executions, chat transcripts, vulnerability reports, and final scan status, and persist run artifacts under `strix_runs/<run-name>`.【F:strix/telemetry/tracer.py†L10-L76】
- **Live output hooks**: The CLI wires `Tracer.vulnerability_found_callback` to a Rich panel renderer so new vulnerability reports are surfaced immediately during scans.【F:strix/interface/cli.py†L37-L78】【F:strix/interface/cli.py†L109-L147】
- **Completion flow**: When agents call finish tools, the tracer marks completion and saves final stats that the CLI summarizes for the user.【F:strix/interface/cli.py†L149-L193】【F:strix/telemetry/tracer.py†L76-L115】

## Putting it together

Strix’s runtime ties these layers into a cohesive experience: the interface validates configuration and prepares workspaces, the Docker runtime supplies an isolated tool-rich sandbox, agents reason over targets via LLM prompts, and telemetry surfaces real-time findings and final reports. The diagrams above can serve as onboarding maps for contributors building new tools, agent behaviors, or integrations.

## Tooling stack and sandbox wiring

### What lives inside the sandbox image

- **Image name**: Defaults to `ghcr.io/usestrix/strix-sandbox:0.1.10` (override with `STRIX_IMAGE`).【F:strix/runtime/docker_runtime.py†L14-L17】
- **Network-aware proxy**: `docker-entrypoint.sh` boots a Caido proxy inside the container, exports proxy environment variables, and fetches an API token that the host injects back into the tool server.【F:containers/docker-entrypoint.sh†L4-L95】【F:strix/runtime/docker_runtime.py†L219-L248】
- **Tool server runtime**: A FastAPI/uvicorn app started as the unprivileged `pentester` user with `STRIX_SANDBOX_MODE=true` so tools execute *inside* the sandbox rather than the host.【F:containers/docker-entrypoint.sh†L39-L64】【F:strix/runtime/tool_server.py†L1-L77】
- **Privilege/ports**: The container is created with `NET_ADMIN` and `NET_RAW` capabilities and binds two ephemeral ports—one for Caido, one for the Strix tool server—to host ports on the Docker bridge.【F:strix/runtime/docker_runtime.py†L56-L97】

### Sandbox lifecycle, token hand-off, and tool server

1. **Port + token allocation**: The runtime binds two random free ports and generates a 32-byte URL-safe token; both are injected into container env as `CAIDO_PORT`, `TOOL_SERVER_PORT`, and `TOOL_SERVER_TOKEN`.【F:strix/runtime/docker_runtime.py†L32-L71】
2. **Container bootstrap**: After the container is up, `_initialize_container()` executes the entrypoint to start Caido, extracts the CAIDO API token, and launches the tool server with the same bearer token so every agent call is authenticated.【F:strix/runtime/docker_runtime.py†L219-L248】
3. **Agent registration**: When `create_sandbox()` is called, the runtime registers each agent ID with the tool server via `/register_agent`, which spins up a dedicated worker process and per-agent request/response queues to isolate tool execution state.【F:strix/runtime/docker_runtime.py†L250-L310】【F:strix/runtime/tool_server.py†L41-L115】
4. **Secure execution path**: Tool invocations from agents are serialized into `POST /execute` requests that include the agent ID and args; the tool server validates the bearer token, routes the call to the agent’s worker, and returns either `result` or `error` JSON payloads.【F:strix/tools/executor.py†L19-L78】【F:strix/runtime/tool_server.py†L79-L120】

```mermaid
sequenceDiagram
    participant Agent
    participant Executor as tools/executor.py
    participant Runtime as runtime/docker_runtime.py
    participant ToolServer as runtime/tool_server.py
    participant SandboxTool as strix.tools.*
    Agent->>Executor: tool_invocations from LLM
    Executor->>Runtime: get_sandbox_url(agent_state)
    Executor->>ToolServer: POST /execute (Bearer TOOL_SERVER_TOKEN)
    ToolServer->>ToolServer: verify_token()
    ToolServer->>SandboxTool: run tool in worker process
    SandboxTool-->>ToolServer: result/error
    ToolServer-->>Executor: JSON result
    Executor-->>Agent: observation XML + optional images
```

### Tool framework (LLM prompts → registered Python functions)

- **Registration & schema**: Every tool is decorated with `@register_tool`, which stores metadata in an in-memory registry, loads an XML schema sibling file (e.g., `*_schema.xml`), and groups tools by module for inclusion in system prompts via `get_tools_prompt()`. Schemas can embed dynamic prompt module descriptions when `{{DYNAMIC_MODULES_DESCRIPTION}}` is present.【F:strix/tools/registry.py†L21-L119】【F:strix/tools/registry.py†L135-L189】
- **Local vs. sandbox execution**: Tools declare `sandbox_execution` (default `True`). When the host runs in non-sandbox mode, the executor forwards the call into the container; when `STRIX_SANDBOX_MODE=true` (inside the container) the executor dispatches locally without HTTP hops.【F:strix/tools/executor.py†L15-L75】【F:strix/tools/registry.py†L121-L133】
- **Argument safety**: `convert_arguments()` coerces user-supplied tool kwargs into proper Python types and surfaces friendly errors for bad inputs before the tool function runs.【F:strix/tools/argument_parser.py†L1-L170】
- **LLM wiring**: During agent initialization, the `LLM` class renders the agent-specific `system_prompt.jinja` template, injecting the full tool catalog XML so the model sees available actions. It also loads prompt modules and exposes them as Jinja globals for the prompt templates.【F:strix/llm/llm.py†L52-L120】【F:strix/llm/llm.py†L93-L118】

### Tool call lifecycle (call stack and timing)

When the model decides to call a tool, the following code path is taken; the bullets below correspond to the main stack frames you will see in logs or debuggers:

1. **LLM emits a tool call** inside `BaseAgent.agent_loop()` while processing a chat turn.【F:strix/agents/base_agent.py†L112-L174】
2. **`process_tool_invocations()`** iterates the LLM-produced `tool_invocations` list and forwards each invocation to `execute_tool()` while recording the intent in telemetry.【F:strix/agents/base_agent.py†L174-L208】【F:strix/tools/executor.py†L15-L53】
3. **`execute_tool()` → sandbox routing**:
   - If the host is outside the sandbox (`STRIX_SANDBOX_MODE` unset), it asks `DockerRuntime.get_sandbox_url()` for the per-agent tool server URL/token and issues an HTTP request to the sandbox (`POST /execute`).【F:strix/tools/executor.py†L19-L78】【F:strix/runtime/docker_runtime.py†L250-L288】
   - If running *inside* the sandbox, it dispatches directly to the in-process function registered in `ToolRegistry` without an HTTP hop.【F:strix/tools/executor.py†L52-L75】【F:strix/tools/registry.py†L121-L133】
4. **HTTP execution path**:
   - `tool_server.execute_tool()` (FastAPI handler) authenticates the bearer token, selects the worker process/queue for the agent ID, and hands off the tool name/kwargs to that worker.【F:strix/runtime/tool_server.py†L79-L120】
   - The worker process looks up the Python function via `ToolRegistry.get_tool()` and executes it, returning either a `result` or an `error` payload.【F:strix/runtime/tool_server.py†L29-L115】【F:strix/tools/registry.py†L69-L119】
5. **Result hydration**: The HTTP response is deserialized by `execute_tool()`, which wraps the result in the XML observation envelope expected by the prompt templates and stores any images/artifacts via the tracer.【F:strix/tools/executor.py†L75-L104】【F:strix/telemetry/tracer.py†L76-L115】
6. **Agent resumes reasoning** with the tool observation appended to the conversation history before the next LLM turn runs.【F:strix/agents/base_agent.py†L174-L208】

```mermaid
sequenceDiagram
    participant LLM
    participant Agent as BaseAgent
    participant Exec as execute_tool
    participant Runtime as DockerRuntime
    participant Server as tool_server
    participant Tool as Python tool fn
    LLM-->>Agent: tool_invocations JSON
    Agent->>Exec: process_tool_invocations()
    Exec->>Runtime: get_sandbox_url(agent_id)
    Runtime-->>Exec: http://localhost:port + token
    Exec->>Server: POST /execute {tool, kwargs}
    Server->>Tool: call registry function
    Tool-->>Server: result / error
    Server-->>Exec: JSON
    Exec-->>Agent: XML observation
    Agent-->>LLM: next prompt with observation
```

**Timing:** The only network hop is the host→sandbox HTTP call in step 4 when outside the sandbox. All other steps are in-process and typically microseconds to low milliseconds; the dominant latency is the tool function itself (e.g., running Nmap) plus LLM inference time between steps 1 and 2.

### Configuration knobs for reproducing the sandboxed stack

- **Image + daemon**: `STRIX_IMAGE` to pin a custom sandbox image; Docker must be reachable from the host process (`docker.from_env()` must succeed).【F:strix/runtime/docker_runtime.py†L10-L21】
- **LLM provider**: `STRIX_LLM`, `LLM_API_KEY`, `LLM_API_BASE`/`OPENAI_API_BASE`/`LITELLM_BASE_URL`/`OLLAMA_API_BASE` drive LiteLLM configuration and validation before any scan runs.【F:strix/interface/main.py†L18-L173】【F:strix/llm/llm.py†L11-L44】
- **Proxy + CAI/CAIDO**: `CAIDO_PORT` and `CAIDO_API_TOKEN` are set internally by the entrypoint, but you can preseed them externally to reuse an existing proxy. The entrypoint exports `http_proxy`/`https_proxy`/`ALL_PROXY` for any tool that honors standard proxy env vars.【F:containers/docker-entrypoint.sh†L4-L95】
- **Workspace sync**: `create_sandbox()` copies host directories (repos, local code) into `/workspace/<target>` inside the container on first use so tools can operate on the same filesystem paths the LLM reasons about.【F:strix/runtime/docker_runtime.py†L250-L288】

### Building your own agent runtime on the same components

To re-use Strix’s sandbox/tooling layer with a different agent framework (e.g., a custom CAI-style loop), wire your orchestrator to:

1. **Instantiate DockerRuntime** and call `create_sandbox(agent_id, local_sources=[...])` to get the tool server URL/token and ensure your codebase is copied in.【F:strix/runtime/docker_runtime.py†L250-L288】
2. **Register tools** by importing `strix.tools.<module>` so decorators populate the registry; then call `get_tools_prompt()` to build your system prompt and teach the model what actions exist.【F:strix/tools/registry.py†L94-L189】
3. **Dispatch tools** by posting `{"agent_id", "tool_name", "kwargs"}` to `POST /execute` with the bearer token; or mimic `execute_tool()` to automatically choose sandbox vs. in-container execution based on `STRIX_SANDBOX_MODE`.【F:strix/tools/executor.py†L15-L104】【F:strix/runtime/tool_server.py†L79-L120】
4. **Handle telemetry** optionally by adopting `Tracer` (logs tool start/finish, chat, and artifacts under `strix_runs/`) or stub it out if your framework tracks state elsewhere.【F:strix/telemetry/tracer.py†L10-L115】

With these hooks, you can drop in your own LLM-driven planner/worker loop while preserving Strix’s hardened sandbox, proxying, and tool-execution pipeline.
