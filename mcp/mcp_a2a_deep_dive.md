# MCP & Agent-to-Agent Protocols — SDE-1 Interview Mastery Guide

> **Role**: Senior Backend Engineer & Technical Interview Coach  
> **Target**: SDE-1 / Mid-Level Backend Engineer (2 Years Experience)  
> **Stack**: Go / Python + JSON-RPC 2.0 + SSE / Stdio + OpenMCP  
> **Goal**: Production-grade Protocol & Inter-Agent Architecture proficiency for technical interviews

---

### MCP & A2A Protocols - Complete Interview Guide

#### 1. Overview
- **What is it and why is it important for SDE-1?** Model Context Protocol (MCP) is an open standard developed by Anthropic to securely connect AI models to external tools, databases, and context servers via standardized interfaces. Agent-to-Agent (A2A) protocols specify how autonomous AI agents discover, communicate, negotiate, and delegate tasks to each other. For an SDE-1 backend engineer, MCP and A2A represent the standardized "TCP/IP layer" of AI application development, replacing custom ad-hoc tool integrations with uniform microservice protocols.
- **Where does it fit in a modern backend system?** MCP servers sit alongside database, API, and file system resources, exposing tools, prompts, and resources over JSON-RPC 2.0 transport (Stdio or SSE/HTTP). MCP host clients (like IDEs, AI Gateways, or backend orchestrators) connect to these servers dynamically to grant models secure context and tool execution capabilities.

---

#### 2. Core Concepts (Must Know)

**Model Context Protocol (MCP) Architecture**
- **Definition:** An open client-server protocol enabling LLM applications (MCP Host Clients) to connect to modular data sources and tool providers (MCP Servers).
- **Why it matters for interviews:** Standardizes tool calling across models (Claude, OpenAI, Llama) so you don't rewrite integration code for every provider.
- **Simple Example:** An MCP server exposing a PostgreSQL database schema and query executor via JSON-RPC 2.0.

**MCP Primitives: Resources, Tools, and Prompts**
- **Definition:** The 3 core primitives exposed by an MCP Server:
  - **Resources:** File-like data read by the model (e.g., log files, DB schemas, API responses).
  - **Tools:** Callable functions executed by the model to perform side-effects (e.g., run SQL, send email).
  - **Prompts:** Pre-configured template prompts managed by the server.
- **Why it matters for interviews:** Represents the REST-like resource abstraction for AI integrations.
- **Simple Example:** `resources/read`, `tools/call`, `prompts/get` in JSON-RPC format.

**JSON-RPC 2.0 Transport Layer (Stdio & SSE)**
- **Definition:** MCP uses JSON-RPC 2.0 over two primary transports: Standard Input/Output (Stdio) for local process communication, and Server-Sent Events (SSE) / HTTP for remote network microservices.
- **Why it matters for interviews:** Understanding the transport mechanism is key to building high-throughput, low-latency MCP server microservices.
- **Simple Example:** `{"jsonrpc": "2.0", "method": "tools/call", "params": {"name": "query_db", "arguments": {"sql": "SELECT 1"}}, "id": 1}`.

**Agent-to-Agent (A2A) Protocol & Handshake**
- **Definition:** Communication standard allowing one autonomous agent to discover another agent's capabilities, negotiate task execution, pass state, and handle completion callbacks.
- **Why it matters for interviews:** Essential for distributed multi-agent systems scaling across multiple microservices or organizations.
- **Simple Example:** `Agent_A` sending a task contract payload to `Agent_B` endpoint with a callback URL for result delivery.

**Capability Negotiation & Dynamic Discovery**
- **Definition:** The handshake phase where MCP client and server exchange supported capabilities (e.g., logging, sampling, resource subscriptions) during connection startup.
- **Why it matters for interviews:** Enables forward/backward compatibility as clients and servers evolve independently.
- **Simple Example:** Client sends `initialize` request -> Server returns supported tools and notification features.

---

#### 3. Advanced Concepts (Should Know)

**Roots & Security Sandboxing in MCP**
- **Definition:** The concept of "Roots" defines the explicit file paths or database boundaries an MCP server is authorized to access on behalf of the host.
- **Why it matters:** Prevents an AI model from executing tool calls outside authorized file systems or tenant boundaries.
- **Simple Example:** Configuring an MCP filesystem server with root `file:///app/sandbox/tenant_1` to enforce strict isolation.

**Sampling Primitive (LLM Re-entry via MCP Client)**
- **Definition:** An advanced MCP feature where an MCP *server* requests the MCP *client* (host) to execute an internal LLM completion on its behalf.
- **Why it matters:** Allows tool servers to leverage intelligence (e.g., summarizing a complex file) without embedding API keys inside the tool server itself.
- **Simple Example:** MCP Server sends `sampling/createMessage` to Client -> Client calls LLM -> Client returns completed summary to Server.

**Distributed A2A Task Orchestration (Callback & Webhook Models)**
- **Definition:** Asynchronous inter-agent messaging models using webhooks or gRPC streams for long-running agent-to-agent task delegation.
- **Why it matters:** Long-running agent tasks (e.g., generating a full repository refactor) cannot hold synchronous HTTP connections open.
- **Simple Example:** `Agent_CustomerSupport` sends async task to `Agent_DataWarehouse` with a `task_id` and webhook endpoint.

---

#### 4. System Design Integration
- **How does this fit into a system design interview?** MCP and A2A appear in "Design an Enterprise AI Plugin System", "Modular Multi-Agent Microservice Platform", or "Extensible IDE Copilot Backend".
- **Key trade-offs to discuss:**
  - *Stdio vs SSE Transport*: Stdio is zero-network-overhead and secure for local sidecars, but cannot scale horizontally. SSE/HTTP enables remote cloud microservices but adds network latency and authentication complexity.
  - *Custom Tool APIs vs MCP Protocol*: Custom APIs are quick to build for a single app; MCP protocol requires JSON-RPC boilerplate but provides instant compatibility with all MCP-compliant AI hosts (Claude Desktop, Cursor, Custom Gateways).
- **Components to include in production:**
  - **MCP Gateway Proxy**: Manages authentication, OAuth tokens, and rate limits for remote SSE MCP servers.
  - **MCP Server Microservices**: Isolated Go/Python containers exposing specific domain tools (Postgres MCP, GitHub MCP, Internal API MCP).
  - **A2A Service Registry**: Service discovery registry (Consul / Redis) where agents publish their capabilities and API schemas.

---

#### 5. Common Interview Questions

**Q1: What problem does the Model Context Protocol (MCP) solve, and how does it differ from standard OpenAI Function Calling?**
**Answer**:
Standard OpenAI Function Calling is vendor-locked and application-bound: every application developer must write custom code to format tool schemas, handle execution, and pass results back for that specific provider's API format. If you switch from OpenAI to Anthropic or add a new internal database tool, you have to rewrite the glue code in your application layer.

MCP solves this by introducing a **standardized, decoupled client-server protocol** (similar to LSP - Language Server Protocol in IDEs). MCP separates the **LLM Host Client** (e.g., Claude, Cursor, backend orchestrator) from the **Tool Provider (MCP Server)**. 

An MCP Server exposes resources, tools, and prompts over a standard JSON-RPC 2.0 interface regardless of which LLM is running on the client. This means an engineer can build a single `Postgres MCP Server` or `Slack MCP Server`, and any MCP-compliant AI application can instantly discover, query, and execute tools on that server without writing custom integration code.

**Q2: How do you secure an MCP Server operating in a remote production environment over SSE/HTTP?**
**Answer**:
Securing a remote MCP Server operating over Server-Sent Events (SSE) and HTTP requires a multi-layered security architecture:

1. **Authentication & Authorization (OAuth2 / JWT)**: The MCP Gateway intercepts connection requests (`/sse`). Clients must present a valid JWT bearer token. The Gateway validates token claims and injects the user/tenant context into the JSON-RPC request headers passed to the MCP server.
2. **Resource & Tool RBAC**: Inside the MCP server, every tool execution (`tools/call`) validates whether the authenticated user context has permission to execute that tool or access that resource URI.
3. **Transport Security & TLS**: All SSE streams and POST HTTP fallback requests must be encrypted using TLS 1.3 to prevent eavesdropping or tampering with JSON-RPC payloads.
4. **Input Validation & Sandboxing**: All arguments passed inside `tools/call` parameters are strictly parsed against Pydantic schemas or Go structs to prevent SQL injection or path traversal attacks before executing backend logic.

**Q3: How does Agent-to-Agent (A2A) communication work in a distributed microservices architecture?**
**Answer**:
In a distributed microservices architecture, Agent-to-Agent (A2A) communication allows autonomous specialized agents to collaborate without centralized tight coupling:

1. **Agent Capability Discovery**: Agents register their available capabilities (e.g., `capability: "sql_data_analysis"`) in a central Service Registry (like Redis or Consul). When `Agent_A` (Planner) needs database analysis, it queries the registry to find `Agent_B` (Data Agent's endpoint).
2. **Contract & Handshake**: `Agent_A` sends an asynchronous A2A task contract payload to `Agent_B` over HTTP/gRPC. The contract includes the task goal, input parameters, priority, context constraints, and a unique `callback_url`.
3. **Asynchronous Execution & State Checkpointing**: `Agent_B` accepts the task (`202 Accepted`), persists the task state to its database, and executes its internal loops (using its own MCP tools). `Agent_A` is free to continue other work or suspend its workflow thread.
4. **Completion Callback & Result Verification**: When `Agent_B` finishes, it posts the final structured output to `Agent_A`'s `callback_url`. `Agent_A` verifies the payload schema, appends the result to its context graph, and proceeds to the next execution step.

---

#### 6. Production Best Practices

| Best Practice | Why | Implementation |
| :--- | :--- | :--- |
| **JSON-RPC Schema Validation** | Prevents malformed requests from breaking MCP server loops. | Validate all incoming JSON-RPC 2.0 messages against official MCP specification types. |
| **Context Cancellation Propagation** | If an HTTP client disconnects, running tool executions should terminate to save DB/CPU resources. | Propagate `context.Context` from SSE HTTP request down to internal tool execution functions. |
| **Strict Path Sandboxing** | Prevents file-based MCP servers from accessing arbitrary host files. | Enforce root path checking (`filepath.Rel(root, target)`) on all resource URI requests. |

---

#### 7. Common Pitfalls

| Pitfall | Cause | Solution |
| :--- | :--- | :--- |
| **Unbounded Tool Output Size** | A tool returns a 50MB DB log string, blowing up LLM token context limits. | Truncate tool output results to a safe max character limit (e.g., 4000 chars) inside the MCP server. |
| **Hanging SSE Connections** | Idle SSE network connections dropped by cloud load balancers. | Implement periodic JSON-RPC ping/pong heartbeats every 30 seconds over the SSE channel. |

---

#### 8. Hands-On Practice
- **Task 1**: Build a minimal MCP Server in Go/Python that exposes a custom calculator tool over Stdio using standard JSON-RPC 2.0 protocol format.
- **Task 2**: Create a remote SSE MCP Server that exposes a PostgreSQL query tool, complete with JWT bearer authentication middleware.
- **Task 3**: Build a simple A2A (Agent-to-Agent) workflow where a Supervisor agent sends a JSON task contract to a Worker agent via HTTP POST webhook callback.

---

#### 9. Checklist

### 🧠 Concepts — Can You Explain Without Notes?
- [ ] Model Context Protocol (MCP) core architecture
- [ ] MCP Primitives (Resources, Tools, Prompts)
- [ ] JSON-RPC 2.0 over Stdio vs SSE/HTTP
- [ ] Capability Negotiation and Handshaking
- [ ] Agent-to-Agent (A2A) async communication patterns
- [ ] MCP Sampling primitive mechanics

### 💻 Labs — Have You Actually Run These?
- [ ] Built an MCP Server exposing custom tools over Stdio
- [ ] Built an SSE MCP Server with authentication
- [ ] Implemented an async A2A webhook task contract flow

---

#### 10. Resources
- **Recommended reading:** 
  - *Model Context Protocol (MCP) Official Open-Source Specification*
  - *Anthropic MCP SDK Repositories (Python / TypeScript / Go community SDKs)*
  - *JSON-RPC 2.0 Specification Rules*
- **Practice project ideas:** 
  - An MCP Server for PostgreSQL in Go that exposes schema inspection and read-only query execution to any MCP-compliant host.
  - A multi-agent Slack bot where a Router agent delegates tasks to specialized worker agents via A2A protocol webhooks.
