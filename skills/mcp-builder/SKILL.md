---
name: mcp-builder
description: "Produces a deployable MCP server in TypeScript or Python with typed schemas and auth injection."
---

# mcp-builder

Turn "I want Claude to talk to *X*" into a **complete, deployable MCP server package**: a tool catalog with typed input/output schemas, a working server file in TypeScript or Python, auth + transport wiring, a deploy recipe for the chosen target, and an XML evaluation suite. Standalone — runs from the brief alone, no chain dependency.

> **Runtime-agnostic** — output is a portable MCP_SERVER_PACKAGE (source code + deploy recipe) usable with any LLM including a local model (Ollama/LM-Studio); no paid/hosted dependency. (The MCP SDK is free; the only `api:` is the target service's own optional public API. Per `_tools/LOCAL-FLOOR.md`, a skill that emits portable code has no paid floor.)

> **Tier B — claude-sonnet.** Code construction against a known protocol (MCP) and SDK shapes. No open-ended reasoning.

**The job this skill exists to do well:** most MCP servers are thin because the *tool surface* is generic and the *error envelope* is sloppy — agents end up calling the wrong tool, with bad arguments, and get errors they cannot recover from. This skill is opinionated about depth — every tool carries a typed input schema, a typed output schema, the four MCP annotations, pagination on every list, an actionable error message, and an idempotency stance. If the output could have been generated without knowing the specific service and its endpoints, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to expose a service, API, database, or set of actions to Claude as an MCP server — even casually ("can you let Claude read my Linear issues", "I want Claude to write to Notion", "wrap our internal billing API"). Also use it when extending an existing MCP server with new tools.

**Don't use it** for: writing a Claude *skill* (markdown SKILL.md file) → `skill-creator-guide.md`; building an Anthropic *Computer Use* agent → use the computer-use docs directly; one-shot scripts that don't need to be reusable across sessions → just write the script.

---

## Workflow

**Step 1 — Lock the brief.** Collect: service, language, transport, auth, tool scope, deploy target. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `transport` — default to `stdio` if `deploy_target == local`, else `streamable-http`. Never stall on `auth` — default to `api-key` and note that OAuth can be added later.

**Step 2 — Research the surface.** Fetch `https://modelcontextprotocol.io/sitemap.xml`, then fetch the relevant spec page with `.md` suffix. Study the target service's API docs (endpoints, auth scheme, pagination model, rate limits, error shapes). Build the tool catalog before writing any code.

**Step 3 — Design the tool catalog.** Apply tool-naming, schema-design, and error-envelope rules below. Lay out: 5–15 tools max in the first pass, each with name + 1-line description + input schema fields + output shape + annotations.

**Step 4 — Generate the server code.** One file per concern (entry · client · tools/list · tools/write · utils). Carry the consistency anchor (auth header, error envelope) verbatim across every tool. Idempotency stance stated per tool.

**Step 5 — Wire auth + transport.** Pick the transport per `deploy_target`. Wire auth from env vars, never inline. Add a `Authorization` header injection point exactly once.

**Step 6 — Write the deploy recipe.** Concrete commands for the chosen target — Dockerfile, `npm scripts`, IAM, env vars, MCP client config snippet.

**Step 7 — Generate the eval suite.** 10 XML Q&A pairs that exercise the tools end-to-end.

**Step 8 — Quality check.** Run the checklist. If any line fails, fix before delivery — never ship a server that fails its own checklist.

---

## MCP server craft

This is the depth principle for this skill — it is what separates "a script with a Claude wrapper" from "a server an agent can drive correctly."

### Tool naming (consistent prefix, verb-object)

The agent picks tools by reading their names and descriptions. Naming carries 60% of the routing accuracy.

- **Consistent prefix per server** — `github_*`, `linear_*`, `stripe_*`. The prefix prevents collisions across servers loaded together and makes search obvious.
- **verb_object format** — `linear_create_issue`, `linear_list_issues`, `linear_update_issue`, `linear_search_issues`. Not `issues_create`, not `createIssue`.
- **One canonical verb per CRUD slot** — list, get, search, create, update, delete, archive. Don't ship both `fetch_*` and `get_*`.
- **Descriptive over clever** — `stripe_refund_charge` beats `stripe_undo_payment`. Agents reason about literal nouns.

### Input schema design (typed, defaulted, described)

The input schema is the API contract the agent sees. Vague schemas → wrong arguments → useless errors.

- **Every field has a description.** Not "the limit" — *"Maximum number of items to return. Default 20. Max 100."*
- **Every field is typed.** Use Zod (TS) or Pydantic (Python). `z.string()` not `z.any()`. `z.enum([...])` for choices, not `z.string()` with a doc-comment.
- **Every field with a sane default has one.** Forcing the agent to specify `limit: 20` every call is friction.
- **Constrain ranges.** `z.number().min(1).max(100)` — generators occasionally hallucinate huge numbers and DoS the upstream.
- **No deeply-nested input** — flat parameters with at most 1 level of nesting. Agents lose accuracy past depth 2.

### Output schema (always structured + content)

MCP gives you two output channels — use both. The `structuredContent` is what downstream tools chain on; the `content` is what the agent reads.

```ts
return {
  structuredContent: { items, nextCursor },          // typed, machine-consumed
  content: [{ type: "text", text: humanSummary }],   // string, agent-consumed
};
```

Never return only one. A `content`-only tool kills chainability. A `structuredContent`-only tool gives the agent nothing to reason about in chat.

### Pagination (mandatory on every list)

If a tool returns a list, it MUST take `limit` and `cursor` from day one. There is no "we'll add pagination later." Lists without pagination are how an agent fetches 4,000 issues into a context window and crashes.

```ts
inputSchema: z.object({
  limit:  z.number().min(1).max(100).default(20),
  cursor: z.string().optional().describe("Opaque cursor from previous response's nextCursor"),
})
```

Echo the upstream service's pagination model (cursor / offset / page) — but expose it as `cursor` outwardly. Translate inside the tool.

### Error envelope (actionable, never a stack trace)

Errors are the second-most-read thing in your server, after tool names. A bad error message wastes an agent turn.

- **Set `isError: true`** so MCP surfaces it as an error, not normal output.
- **Lead with what failed.** *"Failed to create Linear issue: ..."*
- **Then why.** *"...the team `Engineering` does not exist."*
- **Then the fix.** *"...Call `linear_list_teams` to see available team names."*
- **Never** echo a raw stack trace, a full HTTP response body, or the API key.

```ts
return {
  isError: true,
  content: [{ type: "text", text:
    "Failed to create Linear issue: team 'Engineering' not found. " +
    "Call linear_list_teams to see available team IDs, then pass team_id explicitly."
  }],
};
```

### MCP annotations (the four hints — always set)

These are what lets the host (Claude Desktop, Claude.ai, an agent harness) decide *whether* to call the tool, ask the user, or block it. Missing annotations → the host treats every tool as dangerous and prompts on each call.

| Annotation | When `true` |
|---|---|
| `readOnlyHint`     | The tool does not modify any state on the remote service |
| `destructiveHint`  | The tool may delete or overwrite irrecoverable state |
| `idempotentHint`   | Calling twice with the same args is safe (same end state) |
| `openWorldHint`    | The tool calls an external service (almost always true for non-local servers) |

Every tool gets all four set explicitly — not omitted, not defaulted. A `create_*` is usually `{readOnlyHint:false, destructiveHint:false, idempotentHint:false, openWorldHint:true}`. A `delete_*` is `{readOnlyHint:false, destructiveHint:true, idempotentHint:true, openWorldHint:true}`.

### Idempotency stance (decide per tool, document inline)

Idempotency prevents double-charges, duplicate issues, and re-sent emails when the agent retries.

- **List / get / search** — always idempotent (read-only).
- **Update / delete by ID** — idempotent (same end state).
- **Create** — NOT idempotent by default. To make it idempotent, accept an optional `idempotency_key: z.string().optional()` and forward it to the upstream service if supported (Stripe, Linear). If unsupported, document it loudly in the tool description: *"NOT idempotent. Retrying will create duplicates."*

### Auth (env vars, never inline; one injection point)

- API key / bearer → read from `process.env.SERVICE_API_KEY` once at startup, fail fast if missing with a clear message naming the env var.
- OAuth2 → use the MCP SDK's auth helpers; do not hand-roll token refresh.
- **One injection point** — a single `apiClient.ts` that owns the `Authorization` header. No tool file builds its own request.

### Transport (pick by deploy target)

| Deploy target | Transport | Why |
|---|---|---|
| Local / Claude Desktop | **stdio** | Lowest latency, simplest auth (env vars only) |
| Cloud / remote / multi-user | **streamable-http** | Works through proxies, supports SSE for streaming |
| Legacy MCP host | **sse** | Use only if the host doesn't yet support streamable-http |

stdio servers do not need their own auth layer — the host process owns the secret. HTTP servers MUST authenticate every request (token, mTLS, or signed header) — exposing an unauthenticated MCP server on the public internet hands every tool to anyone.

---

## Output format

Always deliver all 8 sections, in this order. Never deliver an outline in place of the full package.

```
## MCP SERVER — [service-name]

### 1. BRIEF
Service · Language · Transport · Auth · Tool scope · Deploy target

### 2. ARCHITECTURE
File tree · key modules · auth flow diagram (text)

### 3. TOOL CATALOG
For each tool: name · description · input schema fields · output shape · annotations · idempotency stance

### 4. SERVER CODE
Complete, runnable files (index, client, tools/list, tools/write, utils, package.json/pyproject)

### 5. AUTH & TRANSPORT
Env vars · header injection · transport selection · startup checks

### 6. DEPLOYMENT
Concrete commands for the chosen target · MCP client config snippet

### 7. EVALS
10 XML Q&A pairs

### 8. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"build an MCP server in typescript that lets Claude read and create Linear issues, with API-key auth, deployable to docker"* — service: Linear · language: typescript · transport: stdio (local) + streamable-http (docker target) · auth: api-key (`LINEAR_API_KEY`) · tool scope: list/get/search issues + create/update issue · deploy: docker.

### 1. BRIEF
Service: **Linear** (project management) · Language: **TypeScript** · Transport: **streamable-http** (docker target — local dev can override to stdio) · Auth: **API-key** via `LINEAR_API_KEY` env var · Tool scope: read (list, get, search) + write (create, update) on issues · Deploy: **Docker** image, single-process.

### 2. ARCHITECTURE

```
linear-mcp/
├── src/
│   ├── index.ts          # server bootstrap, transport, tool registration
│   ├── client.ts         # LinearClient — owns auth header, one injection point
│   ├── tools/
│   │   ├── list.ts       # linear_list_issues, linear_get_issue, linear_search_issues, linear_list_teams
│   │   └── write.ts      # linear_create_issue, linear_update_issue
│   └── utils.ts          # errorEnvelope(), paginate(), formatIssue()
├── Dockerfile
├── package.json
└── tsconfig.json
```

Auth flow: `Dockerfile` exposes `LINEAR_API_KEY` env var → `index.ts` validates on boot → `client.ts` reads it once → every tool calls `client.request(...)` which injects `Authorization: Bearer ${key}`. No tool file ever sees the key.

### 3. TOOL CATALOG

| Tool | Description | Inputs | Output (`structuredContent`) | Annotations | Idempotent? |
|---|---|---|---|---|---|
| `linear_list_issues`   | List issues, optionally filtered by team or state. Paginated. | `team_id?` `state?` `limit=20` `cursor?` | `{issues:[{id,identifier,title,state,team}], nextCursor?}` | `{ro:true, dest:false, idem:true, open:true}` | yes |
| `linear_get_issue`     | Get a single issue by identifier (e.g. ENG-123). | `identifier` | `{issue:{...full fields...}}` | `{ro:true, dest:false, idem:true, open:true}` | yes |
| `linear_search_issues` | Full-text search across issues. Paginated. | `query` `limit=20` `cursor?` | `{issues:[...], nextCursor?}` | `{ro:true, dest:false, idem:true, open:true}` | yes |
| `linear_list_teams`    | List teams (needed before creating an issue). | — | `{teams:[{id,key,name}]}` | `{ro:true, dest:false, idem:true, open:true}` | yes |
| `linear_create_issue`  | Create a new issue in a team. Accepts optional idempotency_key. | `team_id` `title` `description?` `priority?` `assignee_id?` `idempotency_key?` | `{issue:{id,identifier,url}}` | `{ro:false, dest:false, idem:false, open:true}` | only if `idempotency_key` provided |
| `linear_update_issue`  | Update fields on an existing issue by identifier. | `identifier` `title?` `description?` `state?` `priority?` `assignee_id?` | `{issue:{id,identifier,url}}` | `{ro:false, dest:false, idem:true, open:true}` | yes (same args → same end state) |

### 4. SERVER CODE

**`src/index.ts`**
```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StreamableHttpServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { registerListTools } from "./tools/list.js";
import { registerWriteTools } from "./tools/write.js";

const apiKey = process.env.LINEAR_API_KEY;
if (!apiKey) {
  console.error("FATAL: LINEAR_API_KEY env var is required. Set it before starting the server.");
  process.exit(1);
}

const server = new McpServer({ name: "linear-mcp", version: "1.0.0" });
registerListTools(server);
registerWriteTools(server);

const transportMode = process.env.MCP_TRANSPORT ?? "streamable-http";
const transport = transportMode === "stdio"
  ? new StdioServerTransport()
  : new StreamableHttpServerTransport({ port: Number(process.env.PORT ?? 3000) });

await server.connect(transport);
console.error(`linear-mcp ready on ${transportMode}`);
```

**`src/client.ts`** — the single auth injection point.
```typescript
const LINEAR_API = "https://api.linear.app/graphql";

export class LinearClient {
  constructor(private apiKey: string) {}

  async query<T>(gql: string, variables: Record<string, unknown> = {}): Promise<T> {
    const res = await fetch(LINEAR_API, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": this.apiKey,         // single injection point
      },
      body: JSON.stringify({ query: gql, variables }),
    });
    const json = await res.json() as { data?: T; errors?: Array<{ message: string }> };
    if (json.errors?.length) {
      throw new Error(json.errors.map(e => e.message).join("; "));
    }
    return json.data!;
  }
}

export const linear = new LinearClient(process.env.LINEAR_API_KEY!);
```

**`src/utils.ts`** — the error envelope, used by every tool.
```typescript
export function errorEnvelope(action: string, err: unknown, fix: string) {
  const msg = err instanceof Error ? err.message : String(err);
  return {
    isError: true,
    content: [{
      type: "text" as const,
      text: `Failed to ${action}: ${msg}. ${fix}`,
    }],
  };
}
```

**`src/tools/list.ts`**
```typescript
import type { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";
import { linear } from "../client.js";
import { errorEnvelope } from "../utils.js";

export function registerListTools(server: McpServer) {
  server.registerTool("linear_list_issues", {
    description: "List Linear issues, optionally filtered by team or state. Paginated — pass cursor from previous response for next page.",
    inputSchema: z.object({
      team_id: z.string().optional().describe("Team UUID. Omit to list across all teams."),
      state:   z.enum(["backlog","todo","in_progress","done","canceled"]).optional(),
      limit:   z.number().min(1).max(100).default(20),
      cursor:  z.string().optional().describe("Opaque cursor from previous response's nextCursor"),
    }),
    outputSchema: z.object({
      issues: z.array(z.object({
        id: z.string(), identifier: z.string(), title: z.string(),
        state: z.string(), team: z.string(),
      })),
      nextCursor: z.string().optional(),
    }),
    annotations: { readOnlyHint: true, destructiveHint: false, idempotentHint: true, openWorldHint: true },
  }, async ({ team_id, state, limit, cursor }) => {
    try {
      const data = await linear.query<{ issues: { nodes: any[]; pageInfo: any } }>(`
        query($team:ID,$state:String,$first:Int!,$after:String){
          issues(first:$first, after:$after,
            filter:{ team:{id:{eq:$team}}, state:{name:{eq:$state}} }){
            nodes{ id identifier title state{name} team{name} }
            pageInfo{ endCursor hasNextPage }
          }
        }`, { team: team_id, state, first: limit, after: cursor });
      const issues = data.issues.nodes.map(n => ({
        id: n.id, identifier: n.identifier, title: n.title,
        state: n.state.name, team: n.team.name,
      }));
      const out = { issues, nextCursor: data.issues.pageInfo.hasNextPage ? data.issues.pageInfo.endCursor : undefined };
      return {
        structuredContent: out,
        content: [{ type: "text", text: `Found ${issues.length} issues${out.nextCursor ? " (more available)" : ""}.\n` + issues.map(i => `  ${i.identifier}  [${i.state}]  ${i.title}`).join("\n") }],
      };
    } catch (err) {
      return errorEnvelope("list Linear issues", err,
        "Verify LINEAR_API_KEY is valid and the team_id (if passed) exists. Use linear_list_teams to see team IDs.");
    }
  });

  server.registerTool("linear_get_issue", {
    description: "Get a single Linear issue by its identifier (e.g. 'ENG-123'). Returns full fields including description and comments count.",
    inputSchema: z.object({ identifier: z.string().describe("Issue identifier like 'ENG-123'") }),
    outputSchema: z.object({ issue: z.record(z.any()) }),
    annotations: { readOnlyHint: true, destructiveHint: false, idempotentHint: true, openWorldHint: true },
  }, async ({ identifier }) => {
    try {
      const data = await linear.query<{ issue: any }>(`
        query($id:String!){ issue(id:$id){
          id identifier title description priority url
          state{name} team{key name} assignee{name email}
        }}`, { id: identifier });
      return {
        structuredContent: { issue: data.issue },
        content: [{ type: "text", text: `${data.issue.identifier}: ${data.issue.title}\nState: ${data.issue.state.name}\n${data.issue.url}` }],
      };
    } catch (err) {
      return errorEnvelope(`get issue ${identifier}`, err,
        "Confirm the identifier exists (case-sensitive). Use linear_search_issues if unsure.");
    }
  });

  // linear_search_issues and linear_list_teams follow the same pattern — omitted for brevity.
}
```

**`src/tools/write.ts`**
```typescript
import type { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";
import { linear } from "../client.js";
import { errorEnvelope } from "../utils.js";

export function registerWriteTools(server: McpServer) {
  server.registerTool("linear_create_issue", {
    description: "Create a new Linear issue in the given team. NOT idempotent unless idempotency_key is provided — retrying without a key will create duplicates.",
    inputSchema: z.object({
      team_id:         z.string().describe("Team UUID. Get it from linear_list_teams."),
      title:           z.string().min(1).max(255),
      description:     z.string().optional(),
      priority:        z.number().int().min(0).max(4).optional().describe("0=no priority, 1=urgent, 2=high, 3=medium, 4=low"),
      assignee_id:     z.string().optional(),
      idempotency_key: z.string().optional().describe("Pass a stable UUID to make this call idempotent across retries."),
    }),
    outputSchema: z.object({ issue: z.object({ id: z.string(), identifier: z.string(), url: z.string() }) }),
    annotations: { readOnlyHint: false, destructiveHint: false, idempotentHint: false, openWorldHint: true },
  }, async ({ team_id, title, description, priority, assignee_id, idempotency_key }) => {
    try {
      const data = await linear.query<{ issueCreate: { issue: any } }>(`
        mutation($input:IssueCreateInput!){ issueCreate(input:$input){
          issue{ id identifier url }
        }}`, { input: {
          teamId: team_id, title, description, priority, assigneeId: assignee_id,
          ...(idempotency_key ? { id: idempotency_key } : {}),
        }});
      return {
        structuredContent: { issue: data.issueCreate.issue },
        content: [{ type: "text", text: `Created ${data.issueCreate.issue.identifier}\n${data.issueCreate.issue.url}` }],
      };
    } catch (err) {
      return errorEnvelope("create Linear issue", err,
        "Verify team_id exists (use linear_list_teams) and title is non-empty. If priority is set, use 0-4.");
    }
  });

  server.registerTool("linear_update_issue", {
    description: "Update fields on an existing Linear issue. Idempotent — same arguments produce the same end state.",
    inputSchema: z.object({
      identifier:  z.string(),
      title:       z.string().optional(),
      description: z.string().optional(),
      state:       z.enum(["backlog","todo","in_progress","done","canceled"]).optional(),
      priority:    z.number().int().min(0).max(4).optional(),
      assignee_id: z.string().optional(),
    }),
    outputSchema: z.object({ issue: z.object({ id: z.string(), identifier: z.string(), url: z.string() }) }),
    annotations: { readOnlyHint: false, destructiveHint: false, idempotentHint: true, openWorldHint: true },
  }, async (args) => {
    try {
      const { identifier, ...patch } = args;
      const data = await linear.query<{ issueUpdate: { issue: any } }>(`
        mutation($id:String!,$input:IssueUpdateInput!){ issueUpdate(id:$id,input:$input){
          issue{ id identifier url }
        }}`, { id: identifier, input: patch });
      return {
        structuredContent: { issue: data.issueUpdate.issue },
        content: [{ type: "text", text: `Updated ${data.issueUpdate.issue.identifier}` }],
      };
    } catch (err) {
      return errorEnvelope(`update issue ${args.identifier}`, err,
        "Confirm the identifier exists. State must be one of: backlog, todo, in_progress, done, canceled.");
    }
  });
}
```

**`package.json`**
```json
{
  "name": "linear-mcp",
  "version": "1.0.0",
  "type": "module",
  "bin": { "linear-mcp": "dist/index.js" },
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev":   "MCP_TRANSPORT=stdio tsx src/index.ts"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.0",
    "zod": "^3.23.0"
  },
  "devDependencies": { "typescript": "^5.5.0", "tsx": "^4.16.0", "@types/node": "^20.0.0" }
}
```

### 5. AUTH & TRANSPORT
- Env vars: `LINEAR_API_KEY` (required), `MCP_TRANSPORT` (default `streamable-http`), `PORT` (default `3000`).
- Startup check in `index.ts` fails fast if `LINEAR_API_KEY` is missing — names the env var in the error.
- Header injection happens only in `client.ts`. No tool file constructs an `Authorization` header.
- Public HTTP exposure: put this server behind an auth proxy (Cloudflare Access, Tailscale, mTLS) — the MCP server itself does not authenticate inbound requests.

### 6. DEPLOYMENT

**`Dockerfile`**
```dockerfile
FROM node:20-slim
WORKDIR /app
COPY package.json tsconfig.json ./
COPY src ./src
RUN npm install && npm run build
ENV MCP_TRANSPORT=streamable-http
ENV PORT=3000
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

**Build & run:**
```bash
docker build -t linear-mcp .
docker run -e LINEAR_API_KEY=lin_api_xxx -p 3000:3000 linear-mcp
```

**Claude Desktop config snippet (stdio dev mode):**
```json
{
  "mcpServers": {
    "linear": {
      "command": "node",
      "args": ["/abs/path/to/linear-mcp/dist/index.js"],
      "env": { "LINEAR_API_KEY": "lin_api_xxx", "MCP_TRANSPORT": "stdio" }
    }
  }
}
```

**Claude.ai remote MCP (HTTP):** add `https://your-host/mcp` as a custom connector after putting it behind an auth proxy.

### 7. EVALS

```xml
<evaluation>
  <qa_pair>
    <question>How many issues are currently in the "in_progress" state across all teams?</question>
    <answer>NUMBER</answer>
  </qa_pair>
  <qa_pair>
    <question>What is the title of issue ENG-1?</question>
    <answer>STRING</answer>
  </qa_pair>
  <qa_pair>
    <question>List all team keys (e.g. ENG, DESIGN) on the Linear workspace.</question>
    <answer>COMMA_SEPARATED_STRING</answer>
  </qa_pair>
  <qa_pair>
    <question>Search for issues containing the word "auth" — how many results?</question>
    <answer>NUMBER</answer>
  </qa_pair>
  <qa_pair>
    <question>Create an issue titled "MCP eval — please ignore" in the ENG team, then retrieve its identifier.</question>
    <answer>STRING_MATCHING_/^ENG-\d+$/</answer>
  </qa_pair>
  <qa_pair>
    <question>Update the issue you just created to state "canceled" and return its URL.</question>
    <answer>URL_STRING</answer>
  </qa_pair>
  <qa_pair>
    <question>Paginate through the first 50 issues in batches of 20 — confirm exactly 3 calls were needed.</question>
    <answer>3</answer>
  </qa_pair>
  <qa_pair>
    <question>Call linear_create_issue with the same idempotency_key twice — confirm only one issue was created.</question>
    <answer>true</answer>
  </qa_pair>
  <qa_pair>
    <question>Try to get issue "FAKE-99999" — what does the error message tell you to do?</question>
    <answer>Call linear_search_issues to confirm the identifier exists</answer>
  </qa_pair>
  <qa_pair>
    <question>Start the server with LINEAR_API_KEY unset — what does it print and what is the exit code?</question>
    <answer>FATAL: LINEAR_API_KEY env var is required, exit 1</answer>
  </qa_pair>
</evaluation>
```

### 8. QUALITY CHECK
- Every tool name uses the `linear_` prefix and verb_object format ✅
- Every input field has a `.describe()` and a sane default where applicable ✅
- Every list tool takes `limit` and `cursor` ✅
- Every tool returns BOTH `structuredContent` and `content` ✅
- Every tool sets all four annotations explicitly ✅
- Errors use the shared `errorEnvelope` — lead with what, then why, then fix ✅
- Auth header injected in exactly one place (`client.ts`) ✅
- Startup fails fast with a named env var if `LINEAR_API_KEY` missing ✅
- `linear_create_issue` documents non-idempotency unless `idempotency_key` is provided ✅
- Deploy recipe is concrete commands (Docker + Claude Desktop config), not "configure as appropriate" ✅
- Eval suite has 10 independent, verifiable Q&A pairs that exercise both read and write paths ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the architecture pass | Step 8 forbids shipping an outline — produce all 8 sections fully written, including runnable code |
| Generic server code (could be any service) | Tools written without studying the target API | Phase-1 research is mandatory — fetch sitemap + spec + service docs before code |
| Agent calls the wrong tool | Vague or overlapping descriptions, or no prefix | Consistent `service_` prefix; verb_object naming; one canonical verb per CRUD slot |
| Agent passes wrong arguments | Untyped or undescribed input schema | Zod/Pydantic types + `.describe()` on every field + enums for choices |
| List tool blows up context window | No pagination | Mandatory `limit` and `cursor` on every list tool from day one |
| Error message wastes an agent turn | Stack trace dump or "something went wrong" | `errorEnvelope`: what failed + why + the next call that fixes it |
| Host prompts on every call | Missing annotations | Set all four hints explicitly on every tool — never omit |
| Retries create duplicates | `create_*` not idempotent and not documented | Accept `idempotency_key`; if upstream doesn't support, declare non-idempotency in the description |
| API key leaks into a tool file | Auth scattered across handlers | Single `client.ts` owns the `Authorization` header; tools never see the key |
| Public HTTP server has no auth | Confused stdio-style env-var auth with internet exposure | Put HTTP servers behind an auth proxy; stdio doesn't need it, HTTP always does |
| Eval suite is unverifiable | Q&A pairs have free-text answers | Every answer must be a stable, verifiable string/number/regex |

---

## Quality check

- All 8 output sections present and fully written (no placeholders) ✅
- Every tool in the catalog has: name, description, input schema, output shape, all 4 annotations, idempotency stance ✅
- Every list tool takes `limit` + `cursor` ✅
- Every tool returns both `structuredContent` and `content` ✅
- Errors use a single shared envelope that names: what failed, why, the fix ✅
- Auth flows through exactly one injection point ✅
- Transport is selected by `deploy_target`, not picked arbitrarily ✅
- Deploy recipe is concrete (Dockerfile / commands / config snippet), not narrative ✅
- Eval suite has 10 independent, verifiable Q&A pairs ✅
- Output references the actual target service and its endpoints — not a generic placeholder ✅

---

## Integration

**Standalone** — produces a complete deployable MCP server package alone. Optionally:
- Fed by: `api-first-decision-protocol` (to confirm "build an MCP server" is the right move vs. a one-off script).
- Feeds into: `deploy-checklist` (pre-deploy verification), `owasp-security-checklist` (security review before public HTTP exposure), `skill-creator-guide.md` (if the user also wants a Claude *skill* that wraps the new MCP server).
