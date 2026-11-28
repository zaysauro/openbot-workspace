# Oquesera — technical adoption review for Sofia and OpenBot

**Review date:** 2026-11-28  
**Repository reviewed:** https://github.com/zaysauro/oquesera  
**Reviewed branch:** `main`  
**Repository snapshot:** tree SHA `6d81a6a1458212ee5ad0ab7730b7a3e4f106916d`  
**Scope:** architecture and selected source files for MCP, authorization, approvals, Company Brain/RAG, automations, Mastra agent service, tests and package configuration. This is a source review, not a full execution/security audit.

## Executive decision

**Do not merge or clone the Oquesera monolith into Sofia or OpenBot. Reuse its architecture patterns and, after compatibility tests, a small number of isolated components.**

The most valuable idea is not the 450+ tool catalogue. It is the separation of responsibilities:

1. A single MCP/tool surface owns the real operations.
2. Agents connect as MCP clients and receive only the tools their credential can access.
3. Identity, tenant, scopes and approval policy are enforced outside the model.
4. Workflows make multi-step reasoning observable and bounded.
5. Memory/search is a separate service from the model's conversation history.
6. Scheduled jobs use authenticated entry points and bounded background processing.

For our projects, the ownership boundary should be:

- **Sofia:** local model inference, local voice/vision and personal assistant experience.
- **OpenBot:** orchestration, MCP connections, tool execution, approvals, scheduled tasks and notifications.
- **Memory service:** personal/local document ingestion, retrieval, provenance and retention. It may be a module of OpenBot initially, not another product.
- **Cadena products:** remain separate systems; OpenBot accesses them through their existing authenticated MCP/API boundaries.

## 1. What is actually implemented in Oquesera

The README describes SimplerDevelopment as a self-hostable multi-tenant Next.js/Postgres platform. The repository has 5,440 tracked files in the inspected tree, a root Apache-2.0 license, Next.js 16 / React 19 / TypeScript, Drizzle/Postgres with pgvector, and a large domain-specific MCP registry.

### 1.1 MCP server and tools

Relevant files:

- `app/api/mcp/route.ts`
- `lib/mcp/server.ts`
- `lib/mcp/tools/index.ts`
- `lib/mcp/tools/<domain>.ts`
- `lib/mcp-auth.ts`
- `lib/mcp/client-scope.ts`

Observed design:

- Stateless Streamable HTTP MCP endpoint.
- API keys use the `sd_mcp_` prefix; OAuth access tokens use `sd_oauth_`.
- Raw credentials are SHA-256 hashed before database lookup.
- Each tool is registered by a domain registrar; scope checks filter unavailable tools out of `tools/list`.
- The server wraps registered handlers to record timing, outcomes, parameter hashes and usage telemetry.
- Rate limit defaults documented in code: 240 calls/minute per credential. High-risk burst detection defaults to 15/minute.
- Tool names are classified as read/write. Unknown names fail closed as writes.
- A multi-company credential has a consent-time client allowlist intersected with live membership on each request.
- When more than one company is reachable, omitting `clientId` is refused instead of silently using a default.
- The requested tenant is resolved before the server/tool registry is built because some registrars capture `ctx.client.id` at registration time.
- A batch that mixes different tenant IDs is rejected.

**Reuse:** the policy pattern and MCP-client integration.  
**Do not reuse:** the giant catalogue of portal tools. OpenBot already has its own MCP/tool inventory; duplicating another registry would create two sources of truth.

### 1.2 Authentication and authorization

Relevant files:

- `lib/mcp-auth.ts`
- `lib/mcp/client-scope.ts`
- `lib/oauth/server.ts`
- `lib/oauth/issue.ts`
- `lib/portal-auth.ts`
- `lib/mcp/server.ts`

Strong patterns worth retaining:

- Separate credential identity from the user identity.
- Store hashes, not raw bearer tokens.
- Apply least-privilege scopes to tools.
- Re-check current membership rather than trusting a stale session claim.
- Treat the consent-time tenant allowlist as a ceiling; current membership is the live permission source.
- Fail closed when a multi-tenant request does not identify its target.
- Bind OAuth access tokens to an intended resource/audience where possible.
- Use short-lived, single-tenant credentials for service-to-service agent calls.
- Never silently fall back to a shared/static key in multi-tenant mode.

**Important configuration caveat:** `roleDenial()` logs insufficient tenant roles but only blocks them when `AUTH_ROLE_ENFORCE=1`. The source documentation explicitly describes this as a staged rollout. The production value of this variable was not inspected. Do not assume that the role layer is actively enforcing denials without verifying the deployed environment.

The MCP rate limiter is also deliberately fail-open if the limiter service throws. That is a resilience choice, not a strict security boundary. OpenBot should decide explicitly whether its own limits fail open or closed for each tool class.

### 1.3 Approval and safety controls

Relevant files:

- `lib/mcp/pending-changes.ts`
- `lib/mcp/approvals.ts`
- `lib/mcp/approval-authority.ts`
- `lib/mcp/self-approval.ts`
- `lib/mcp/approval-mode.ts`
- `lib/mcp/high-risk-tools.ts`
- `lib/mcp/telemetry.ts`

The source implements a useful staged-change primitive for selected CMS writes:

1. Agent requests a mutation.
2. The change can be stored as a pending record with a summary and payload.
3. An authorized reviewer sees the pending item.
4. Approval replays the stored mutation.
5. The actor who staged the change cannot approve their own change.
6. High-risk operations receive additional telemetry/capture treatment.

Do not generalize this to “every write is automatically approved.” The `stageOrApply` helper is specifically used by selected tool families and is controlled by credential policy. Company Brain AI extraction also has its own review queue. Other actions must be audited individually.

**Reuse:** the separation between proposal, approval and execution; self-approval prevention; immutable audit identity; high-risk classification.  
**OpenBot adaptation:** classify tools into read-only, reversible write, external side effect, destructive/financial/security-sensitive. Require confirmation for external side effects and explicit approval for destructive/high-impact operations.

### 1.4 Company Brain and RAG

Relevant files:

- `lib/brain/search.ts`
- `lib/brain/embeddings.ts`
- `lib/brain/embedding-queue.ts`
- `lib/brain/agent-preferences.ts`
- `lib/ai/brain-tools/classifier.ts`
- `lib/ai/brain-tools/planner.ts`
- `lib/ai/brain-tools/grounder.ts`
- `app/api/portal/brain/agent/route.ts`
- `lib/brain/mcp-sdk-adapter.ts`

Observed design:

- Search combines lexical matching with pgvector cosine similarity and merges/reranks results.
- Results include entity type, ID, snippet and canonical URL.
- Embeddings are generated asynchronously through a database-triggered queue.
- Workers claim batches with `FOR UPDATE SKIP LOCKED`, process bounded batches and retry failed work up to three attempts.
- The current embedding implementation calls OpenAI `text-embedding-3-small` (1536 dimensions). Other provider names are declared but the source says they are not implemented.
- The current agent preference record stores lightweight usage preferences such as frequent intent areas. It is not a complete personal memory system.
- Brain records include notes, meetings, tasks, relationships, CRM entities, decisions, documents and organizational knowledge.

**Critical distinction:** Mastra's `Memory` stores agent conversation/thread memory. Company Brain's Postgres/pgvector pipeline stores searchable organization knowledge. They are different layers and should not be conflated.

**Reuse:** chunking, queueing, hybrid retrieval, source citations, retries and per-tenant data boundaries.  
**Adaptation for Sofia:** use a local embedding provider and local database/index first. Preserve source path, hash, timestamp, access scope and deletion state for every chunk. Keep lexical search even when embeddings are unavailable. Validate vector dimensions before selecting a local embedding model; the existing 1536-dimensional schema cannot accept an arbitrary model vector.

The `local_data_lake` repository can provide document extraction and lexical indexing, but it is not a complete vector RAG/memory implementation. Use it as an ingestion adapter, not as the memory architecture by itself.

### 1.5 Mastra agents and workflows

Relevant files:

- `simplerdevelopment-agents/src/mastra/index.ts`
- `simplerdevelopment-agents/src/mastra/mcp/sd-mcp.ts`
- `simplerdevelopment-agents/src/mastra/agents/brain-agent.ts`
- `simplerdevelopment-agents/src/mastra/agents/brain-stages.ts`
- `simplerdevelopment-agents/src/mastra/agents/portal-assistant.ts`
- `simplerdevelopment-agents/src/mastra/workflows/brain-workflow.ts`
- `simplerdevelopment-agents/src/mastra/scorers/brain-scorer.ts`

The Company Brain flow is:

```text
classify intent/complexity
  -> plan (complex requests)
  -> agent tool loop (tools loaded from MCP)
  -> groundedness evaluation
  -> answer + metadata
```

The Portal Assistant is a dynamic agent that selects model and narrows MCP tools by domain using request context. This is a useful design for reducing irrelevant tool schemas and model context.

Mastra is configured with:

- LibSQL local file storage (`mastra.db`) for default persistence.
- DuckDB storage for observability.
- Structured logs and observability exporters.
- A sensitive-data filter in the observability pipeline.
- Optional export to the hosted Mastra Platform when a platform token is configured.

**Important grounding weakness to fix before copying:** the Mastra workflow's `checkGroundedness` receives the query, answer and names of tools called. It does not receive the actual tool result payloads. The parent Next route's grounder receives a JSON summary of tool results. The Mastra version therefore has less evidence available to verify factual claims. OpenBot's evaluator must compare answer claims against actual tool outputs/citations, not merely verify that a tool was called.

**Important model limitation:** the sample agents default to Anthropic Claude models and require an Anthropic key. Mastra's existence does not make this stack local or offline. Sofia's Ollama/llama.cpp runtime needs a separately tested provider adapter. Do not make cloud model calls mandatory for core assistant operation.

**License note:** the repository root declares Apache-2.0, while `simplerdevelopment-agents/package.json` declares ISC. Resolve this package-level ambiguity before copying or redistributing files from that subpackage. This review does not provide a legal opinion.

## 2. What overlaps with Sofia and OpenBot

| Capability | Oquesera already has | Our existing direction | Decision |
|---|---|---|---|
| Local inference | No; sample agent defaults to Anthropic | Sofia uses local llama.cpp/Ollama with Qwen | Keep Sofia as inference runtime |
| MCP/tool execution | Mature scoped MCP server with hundreds of portal tools | OpenBot already has an MCP client/tooling layer | Keep one authoritative tool registry per connected system; connect via MCP |
| Agent planning | Classify → plan → tool loop | OpenBot/Sofia agent orchestration | Reuse bounded workflow pattern, not a second planner framework by default |
| Memory | Mastra thread memory + separate Company Brain RAG | Sofia memory and second-brain are being developed | Separate conversation history from durable personal knowledge |
| Retrieval | Hybrid lexical + pgvector; OpenAI embeddings | Local Data Lake and local model stack | Adapt retrieval pipeline for local-first storage and embeddings |
| Approvals | Pending changes, approval roles, separation of duties | OpenBot requires user approval for external/destructive actions | Port the policy model into the existing execution layer |
| Automation | Event bus, scheduled rules, cron workers | OpenBot proactive assistant and notifications | Reuse queue, idempotency, retry and bounded scheduling patterns |
| Observability | Per-tool audit, timing, usage, redaction, eval scorers | OpenBot execution logs and tests | Add correlation IDs, redacted traces and evidence-based evals |

## 3. Recommended target architecture

```text
                    SOFIA (local runtime)
             Qwen / llama.cpp / Ollama / voice
                            |
                     local model API
                            |
                            v
+----------------------------------------------------+
|                    OPENBOT                         |
|                                                    |
|  Planner / router -> Workflow runner -> Evaluator  |
|        |                 |               |         |
|        |                 v               |         |
|        |          Approval manager       |         |
|        |                 |               |         |
|        +-----------------+---------------+         |
|                          |                          |
|              MCP client / tool registry            |
|                          |                          |
|         Local tools + connected external MCPs       |
|                          |                          |
|        Scheduler / queue / notifications            |
|                          |                          |
|       Local memory + lexical/vector retrieval       |
+----------------------------------------------------+
             |                    |
             v                    v
      Local Data Lake       Existing Cadena MCPs
      document ingest       read/write by RBAC/RLS
```

The model proposes. The OpenBot policy layer decides whether a tool is visible and executable. The tool itself validates authorization. A confirmation UI is not a substitute for server-side authorization.

## 4. Concrete adoption plan

### P0 — Adopt patterns in the existing OpenBot codebase

1. **MCP registry as source of truth**
   - Keep the current MCP client/gateway.
   - Load tool metadata dynamically from connected MCP servers.
   - Cache schemas only with a short TTL and invalidate on reconnect.
   - Filter tools by connection, scope and current user before exposing them to a model.
   - Never copy Oquesera's 450+ portal tools into OpenBot.

2. **Tool policy layer**
   - Add explicit metadata per tool: `risk`, `readOnly`, `requiresConfirmation`, `requiresApproval`, `idempotent`, `timeout`, `dataSensitivity`.
   - Default unknown tools to write/high-risk, not read.
   - Separate authorization from model instructions.
   - Redact credentials and sensitive arguments from logs.

3. **Bounded workflow**
   - Classify intent and complexity.
   - Plan only when multi-step.
   - Set maximum model turns, tool calls, total duration and per-tool timeout.
   - Preserve an execution trace with each tool result and citation.
   - Evaluate answer groundedness against the actual result payloads.

4. **Approval queue**
   - Stage external side effects and destructive actions.
   - Store a human-readable diff/summary, exact action arguments, actor, target, expiration and idempotency key.
   - Approval must re-check the current user's authority and target permissions at execution time.
   - Prevent the staging actor from approving their own high-impact action where separation of duties is required.
   - Do not treat an approval link as a general-purpose login or bearer permission.

### P1 — Local memory and proactive automation

1. Ingest files through Local Data Lake; preserve provenance and source permissions.
2. Add chunking and local embeddings behind a provider interface.
3. Keep FTS/lexical retrieval as a fallback when embeddings are offline.
4. Add citations with source file, page/row, chunk and last-modified timestamp.
5. Implement a durable job queue with claim/lease, bounded batch, retry/backoff, dead-letter state and idempotency.
6. Run daily proactive summaries as read-only jobs first. Deliver notifications only after policy checks.
7. Keep personal memory separate from Cadena/company data and separate from transient conversation history.

### P2 — Evaluate Mastra as an optional workflow engine

Do not add Mastra to the critical path yet. Run a small proof of concept only if OpenBot needs durable workflow state, pause/resume, branching, human-in-the-loop steps or built-in evaluation dashboards.

Acceptance tests for a Mastra experiment:

- Qwen/Ollama model provider works without Anthropic/OpenAI keys.
- MCP bearer token is injected per request, never stored globally in a shared multi-user service.
- Missing tenant token fails closed; no static-key fallback.
- Two concurrent users with different permissions cannot see each other's tools or results.
- Workflow resumes without repeating a non-idempotent action.
- Groundedness receives the actual tool outputs.
- Observability exports contain no raw tokens, passwords, private prompts or unredacted PII.
- Local mode works with internet disconnected.

If any test fails, keep the current OpenBot orchestrator and port only the design pattern.

## 5. Risks and verification items

| Risk | Evidence / why it matters | Required action |
|---|---|---|
| Role gate may be log-only | `AUTH_ROLE_ENFORCE=1` is required to deny insufficient roles | Verify deployed setting before trusting role-based write restrictions |
| Rate limiting fails open on service errors | MCP wrapper catches limiter errors and allows the tool | Choose fail-open/closed policy by risk class |
| Mastra defaults to cloud models | Brain and portal agents default to Anthropic model IDs | Prove Ollama/llama.cpp compatibility before adopting |
| Grounder sees tool names, not results | Mastra workflow passes `toolsCalled` to its grounder | Pass actual tool outputs and source IDs |
| Memory layers can be confused | Mastra LibSQL memory differs from Company Brain pgvector | Define conversation, personal memory and company knowledge separately |
| Embedding provider is not local | Current implementation calls OpenAI embeddings | Build a local provider adapter and validate dimensions |
| Service token lifetime | Agent service uses short-lived tenant token for long runs | Keep TTL under max execution duration; rotate safely if runs grow |
| Observability egress | Optional Mastra Platform exporter can transmit traces | Disable by default in private/local deployments; inspect redaction |
| License ambiguity | Root Apache-2.0 vs agents package ISC | Resolve before copying/repackaging the subpackage |
| No end-to-end execution in this review | Files and tests inspected through GitHub; no local environment or runtime was executed | Run CI, integration and tenant-isolation tests before any code port |

## 6. Source files inspected

- `README.md`, `package.json`, `docs/mcp.md`, `docs/api/mcp/overview.md`
- `app/api/mcp/route.ts`
- `lib/mcp/server.ts`, `lib/mcp-auth.ts`, `lib/mcp/client-scope.ts`
- `lib/mcp/pending-changes.ts`, `lib/mcp/approvals.ts`, `lib/mcp/approval-authority.ts`, `lib/mcp/self-approval.ts`, `lib/mcp/approval-mode.ts`, `lib/mcp/telemetry.ts`, `lib/mcp/high-risk-tools.ts`
- `lib/brain/search.ts`, `lib/brain/embeddings.ts`, `lib/brain/embedding-queue.ts`, `lib/brain/agent-preferences.ts`
- `lib/ai/brain-tools/classifier.ts`, `planner.ts`, `grounder.ts`
- `app/api/portal/brain/agent/route.ts`
- `app/api/cron/brain-agent-per-tenant/route.ts`, `lib/ai/agents-client.ts`
- `simplerdevelopment-agents/src/mastra/index.ts`, `mcp/sd-mcp.ts`, `agents/brain-agent.ts`, `agents/brain-stages.ts`, `agents/portal-assistant.ts`, `workflows/brain-workflow.ts`, `scorers/brain-scorer.ts`
- `tests/unit/mcp-client-scope.test.ts`, `tests/unit/mcp-pending-changes.test.ts`, `tests/integration/api/mcp/user-scoped-clients.test.ts`, `tests/unit/api-cron-brain-agent-per-tenant-route.test.ts`, `simplerdevelopment-agents/src/mastra/mcp/sd-mcp.test.ts`

## Final recommendation

**Adopt the security and workflow patterns; do not adopt the SaaS application or its entire Mastra stack.**

The first implementation target should be OpenBot's existing execution layer: add explicit tool risk metadata, policy-based approval, bounded workflow traces and evidence-based evaluation. Keep Sofia as the local model runtime. Then connect local memory to Local Data Lake with local embeddings. This delivers the useful parts of Oquesera without adding a second MCP server, a second inference runtime, or a new cloud dependency.
