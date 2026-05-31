# Family Pi Web UI Implementation Plan

## Goal

Build a simple ChatGPT-like web UI for family use, powered by Pi on the server.

Core requirements:

- Multiple sessions per user.
- Server-owned Pi runtimes.
- Mostly server-rendered UI.
- Datastar SSE for live updates and DOM patches.
- Plain HTML/CSS/JS, inspired by Tau, not a full SPA framework.
- Pi tools, skills, and curated non-interactive extensions available server-side.
- Extension slash commands exposed in the web UI through an allowlist.
- Tool use hidden or summarized for normal users.
- Pi JSONL sessions retained for debugging and possible TUI pickup.

Non-goals for the first version:

- Full Pi TUI mirroring.
- File browser.
- Browser terminal.
- Interactive extension UI.
- Model/tool/skill configuration in the family UI.
- Arbitrary working-directory selection from the browser.

---

## 1. Architecture

```text
Browser
  HTML/CSS/JS + Datastar
  server-rendered fragments
  HTTP POST actions + SSE updates

Web app server
  auth
  session ownership
  HTML rendering
  Datastar stream management

Runtime manager
  active Pi SDK runtimes
  per-session event subscription
  idle cleanup
  tool summary aggregation

Pi SDK
  tools
  skills
  non-interactive extensions
  session JSONL persistence

SQLite
  users
  chat sessions
  metadata
  tool summaries
  audit/debug info
```

Design principle:

> The browser sees a simple chat app. Pi remains a powerful server-side agent engine.

---

## 2. Reference projects and what to borrow

### Tau

Reference files:

- `.reference/tau/public/index.html`
- `.reference/tau/public/style.css`
- `.reference/tau/public/app.js`
- `.reference/tau/public/message-renderer.js`
- `.reference/tau/public/session-sidebar.js`

Borrow:

- ChatGPT-like layout.
- Sidebar/session-list design.
- Plain HTML/CSS/JS organization.
- Mobile-friendly chat layout.
- Simple message rendering style.

Do not borrow:

- Tau's runtime model from `.reference/tau/extensions/mirror-server.ts`.
- The in-process Pi TUI mirror approach.

Reason: this project should own per-user sessions independently of any running terminal Pi process.

---

### pi-webui

Reference files:

- `.reference/pi-webui/src/server/index.ts`
- `.reference/pi-webui/src/server/ext-ui.ts`
- `.reference/pi-webui/src/server/event-log.ts`
- `.reference/pi-webui/public/session-dispatch.mjs`
- `.reference/pi-webui/public/render-blocks.mjs`

Borrow:

- Pi SDK runtime creation.
- Session binding patterns.
- `session.subscribe(...)` event handling.
- Slash command discovery.
- Restricted extension UI ideas.
- Event-to-chat projection concepts.

Important code to study:

- `NativePiSessionController` in `.reference/pi-webui/src/server/index.ts`
- `createRuntime` in `.reference/pi-webui/src/server/index.ts`
- `collectSlashCommands()` in `.reference/pi-webui/src/server/index.ts`
- `createExtUiBridge()` in `.reference/pi-webui/src/server/ext-ui.ts`

Do not borrow:

- One runtime per WebSocket connection.

This project should have a central `RuntimeManager` so runtimes are owned by app sessions, not browser sockets.

---

### pi-web-2

Reference files:

- `.reference/pi-web-2/src/server/sessiond.ts`
- `.reference/pi-web-2/src/server/sessions/piSessionService.ts`
- `.reference/pi-web-2/src/server/projects/projectService.ts`
- `.reference/pi-web-2/src/server/workspaces/workspaceService.ts`
- `.reference/pi-web-2/src/client/src/controllers/sessionController.ts`

Borrow:

- Runtime manager structure.
- Active session registry.
- Project/workspace/session separation, later.
- Archive/restore ideas.
- Idle/lifecycle management.
- Service installation ideas, later.

Do not implement the full split-process session daemon at first. Design so it can be split later if needed.

---

### pi-web

Reference files:

- `.reference/pi-web/internal/app/app.go`
- `.reference/pi-web/internal/workers/manager.go`
- `.reference/pi-web/internal/sessions/session.go`
- `.reference/pi-web/internal/server/chat.go`

Borrow:

- Conservative remote-bind/security posture.
- Idle worker cleanup idea.
- JSONL session parsing/debug ideas.
- Token/unsafe-bind warning mindset.

---

### remote-agent

Reference files:

- `.reference/remote-agent/src/server/app.ts`
- `.reference/remote-agent/src/server/security.pure.ts`
- `.reference/remote-agent/src/server/projects/project-store.ts`
- `.reference/remote-agent/src/server/db/schema.ts`

Borrow:

- SQLite-backed app state.
- Auth/IP/API safety ideas.
- Project/session ownership boundaries.
- Remote access caution.

---

### Datastar TypeScript SDK

Reference files:

- `.reference/datastar-typescript/README.md`
- `.reference/datastar-typescript/src/web/serverSentEventGenerator.ts`
- `.reference/datastar-typescript/src/node/serverSentEventGenerator.ts`
- `.reference/datastar-typescript/examples/node/node.js`

Important APIs:

```ts
stream.patchElements(html, { selector, mode });
stream.patchSignals(JSON.stringify({ key: value }));
stream.executeScript(script);
ServerSentEventGenerator.readSignals(request);
ServerSentEventGenerator.stream(..., { keepalive: true });
```

For Hono or Web-standard response handlers, prefer:

```ts
import { ServerSentEventGenerator } from "@starfederation/datastar-sdk/web";
```

For raw Node HTTP responses, use:

```ts
import { ServerSentEventGenerator } from "@starfederation/datastar-sdk/node";
```

---

## 3. Recommended stack

Backend:

- TypeScript
- Node.js
- Hono
- SQLite
- Drizzle or Kysely
- Pi SDK
- Datastar TypeScript SDK

Frontend:

- Server-rendered HTML fragments.
- Static CSS.
- Small plain JavaScript file for local UX behavior only.
- Datastar for POST actions and SSE DOM patches.

Avoid a frontend SPA framework for the first version.

---

## 4. Proposed source layout

```text
src/
  server/
    main.ts
    app.ts

    auth/
      middleware.ts
      password.ts
      sessions.ts

    db/
      schema.ts
      sqlite.ts
      migrations/

    routes/
      pages.ts
      sessions.ts
      streams.ts
      admin.ts

    runtime/
      RuntimeManager.ts
      PiRuntimeHandle.ts
      createPiRuntime.ts
      extensionPolicy.ts
      slashCommands.ts
      eventProjection.ts
      toolSummary.ts

    render/
      layout.ts
      pages.ts
      chat.ts
      sidebar.ts
      composer.ts
      messages.ts
      status.ts
      toolSummary.ts
      markdown.ts
      escape.ts

    datastar/
      streamRegistry.ts
      patch.ts

    workspaces/
      workspacePolicy.ts
      userWorkspace.ts

public/
  app.css
  app.js
  vendor/
    datastar.js
```

`public/app.js` should handle only local browser behavior:

- Textarea auto-grow.
- Scroll-to-bottom button.
- Keyboard shortcuts.
- Focus management.
- Optional command-menu insertion behavior.

It should not own chat state.

---

## 5. Database design

Use the app DB as the family-facing source of truth. Pi JSONL is runtime/debug persistence, not the user-facing session index.

### `users`

```sql
create table users (
  id text primary key,
  display_name text not null,
  role text not null default 'user',
  password_hash text,
  created_at text not null
);
```

### `chat_sessions`

```sql
create table chat_sessions (
  id text primary key,
  user_id text not null references users(id),
  title text not null,
  cwd text not null,
  pi_session_file text,
  pi_session_id text,
  model_provider text,
  model_id text,
  thinking_level text,
  created_at text not null,
  updated_at text not null,
  archived_at text
);
```

### `turn_summaries`

```sql
create table turn_summaries (
  id text primary key,
  chat_session_id text not null references chat_sessions(id),
  turn_id text not null,
  files_read integer not null default 0,
  files_written integer not null default 0,
  commands_run integer not null default 0,
  commands_failed integer not null default 0,
  other_tools integer not null default 0,
  summary_json text not null,
  created_at text not null,
  updated_at text not null
);
```

### `audit_events`

```sql
create table audit_events (
  id text primary key,
  user_id text,
  chat_session_id text,
  type text not null,
  detail_json text not null,
  created_at text not null
);
```

Optional later:

```sql
attachments (...);
projects (...);
admin_settings (...);
```

---

## 6. Workspace model

Start with one server-managed workspace per user.

Example:

```text
~/.family-pi/workspaces/<user-id>/
```

or:

```text
/var/lib/family-pi/workspaces/<user-id>/
```

Implementation:

```ts
function workspaceForUser(user: User): string {
  return path.join(config.workspaceRoot, user.id);
}
```

Rules:

- Browser never sends arbitrary `cwd`.
- Server creates the user workspace on first login or first session.
- All sessions for that user initially run in that workspace.
- Later, add admin-created projects if needed.

This is a simplified version of `pi-web-2`'s project/workspace/session model.

---

## 7. HTTP routes

### Page routes

```text
GET /
GET /login
GET /sessions/:sessionId
GET /admin/debug/sessions/:sessionId
```

### Action routes

```text
POST /sessions
POST /sessions/:sessionId/prompt
POST /sessions/:sessionId/cancel
POST /sessions/:sessionId/rename
POST /sessions/:sessionId/archive
POST /sessions/:sessionId/delete
POST /sessions/:sessionId/command
```

### Datastar stream route

```text
GET /sessions/:sessionId/events
```

Prefer one stream per open session page.

---

## 8. Server-rendered session page

The session page should be fully renderable from the server without browser-side chat state.

Example shape:

```html
<!doctype html>
<html>
<head>
  <script type="module" src="/vendor/datastar.js"></script>
  <link rel="stylesheet" href="/app.css">
</head>
<body>
  <div id="app"
       data-signals="{ composer: '', selectedSessionId: 'SESSION_ID' }"
       data-init="@get('/sessions/SESSION_ID/events')">

    <aside id="sidebar">
      <!-- server-rendered session list -->
    </aside>

    <main id="chat-shell">
      <header id="chat-header">
        <!-- title and status -->
      </header>

      <section id="messages">
        <!-- server-rendered transcript projection -->
      </section>

      <footer id="composer-shell">
        <!-- server-rendered composer -->
      </footer>
    </main>
  </div>

  <script src="/app.js" type="module"></script>
</body>
</html>
```

Composer shape:

```html
<form id="composer"
      data-on-submit="@post('/sessions/SESSION_ID/prompt')">
  <textarea
    name="message"
    data-bind="composer"
    placeholder="Message Pi..."></textarea>

  <button type="submit">Send</button>

  <div id="slash-command-menu">
    <!-- patched by server -->
  </div>
</form>
```

Exact Datastar attributes may need minor adjustment to match the vendored Datastar version. Keep the pattern:

- Datastar submits actions.
- Server returns fragments.
- Browser JS does not own message state.

---

## 9. Datastar stream registry

Track open SSE streams per app session.

```ts
type SessionSubscriber = {
  id: string;
  userId: string;
  sessionId: string;
  stream: ServerSentEventGenerator;
  connectedAt: Date;
};

class StreamRegistry {
  private bySession = new Map<string, Set<SessionSubscriber>>();

  add(subscriber: SessionSubscriber): void;
  remove(subscriber: SessionSubscriber): void;

  patchSession(
    sessionId: string,
    patch: (stream: ServerSentEventGenerator) => void,
  ): void;
}
```

On `/sessions/:id/events`:

```ts
return ServerSentEventGenerator.stream(
  (stream) => {
    registry.add({ stream, userId, sessionId, id, connectedAt: new Date() });

    stream.patchElements(renderStatus(...));
    stream.patchElements(renderMessages(...), {
      selector: "#messages",
      mode: "inner",
    });

    runtimeManager.ensureRuntime(chatSession);
  },
  {
    keepalive: true,
    onAbort: () => registry.remove(subscriber),
  },
);
```

The Datastar SDK requires `keepalive: true` for long-lived streams and manual cleanup on abort.

---

## 10. Runtime manager

Create a central server-owned runtime manager.

```ts
class RuntimeManager {
  private active = new Map<string, PiRuntimeHandle>();

  async ensure(session: ChatSession): Promise<PiRuntimeHandle>;
  get(sessionId: string): PiRuntimeHandle | undefined;
  async dispose(sessionId: string): Promise<void>;
  async reapIdle(): Promise<void>;
}
```

`sessionId` here is the app's `chat_sessions.id`, not necessarily Pi's internal session ID.

### Runtime handle

```ts
class PiRuntimeHandle {
  appSession: ChatSession;
  runtime: PiSessionRuntime;
  unsubscribe: () => void;

  isStreaming: boolean;
  lastUsedAt: number;

  currentAssistantMessageId?: string;
  currentAssistantMarkdown = "";
  currentTurnSummary?: TurnToolSummary;

  async prompt(text: string): Promise<void>;
  async cancel(): Promise<void>;
  async dispose(): Promise<void>;
}
```

Model this after:

- `.reference/pi-web-2/src/server/sessions/piSessionService.ts`
- `.reference/pi-webui/src/server/index.ts`, especially `NativePiSessionController`

Do not model this after Tau's in-process extension server.

---

## 11. Creating a Pi runtime

Adapt from `pi-webui`.

Reference:

- `.reference/pi-webui/src/server/index.ts`
- `createRuntime`
- `NativePiSessionController.init()`

Conceptual implementation:

```ts
async function createPiRuntimeForSession(appSession: ChatSession) {
  const cwd = appSession.cwd;
  const agentDir = config.piAgentDir;

  const sessionManager = appSession.piSessionFile
    ? openExistingPiSessionManager(appSession.piSessionFile, cwd)
    : createNewPiSessionManager(cwd);

  const runtime = await createAgentSessionRuntime(createRuntime, {
    cwd,
    agentDir,
    sessionManager,
  });

  await runtime.session.bindExtensions({
    uiContext: createNonInteractiveUiContext(),
  });

  return runtime;
}
```

The exact APIs should be aligned with the installed Pi SDK version. Use the referenced implementations as the guide.

---

## 12. Pi session persistence

On new app session:

1. Insert a `chat_sessions` row with title `New chat`.
2. Create/open Pi runtime on first use.
3. Once runtime initializes, capture:
   - `runtime.session.sessionFile`
   - `runtime.session.sessionId`
   - model provider/model ID
   - thinking level
4. Update `chat_sessions`.

This keeps native Pi session files intact for debugging.

Admin/debug page should show:

```text
Pi session file:
/Users/.../.pi/agent/sessions/...jsonl
```

If compatible with Pi CLI, this enables manual debugging with a terminal session.

---

## 13. Prompt flow

### `POST /sessions/:id/prompt`

Steps:

1. Authenticate user.
2. Load chat session with `WHERE id = :id AND user_id = current_user.id`.
3. Read Datastar signals or form body.
4. Validate prompt text.
5. Ensure runtime.
6. Immediately append the user message fragment.
7. Clear composer signal.
8. Start `runtime.prompt(text)`.
9. Runtime events stream assistant updates to all connected subscribers for that session.

Immediate Datastar response example:

```ts
stream.patchElements(renderUserMessage(...), {
  selector: "#messages",
  mode: "append",
});

stream.patchSignals(JSON.stringify({ composer: "" }));

stream.patchElements(renderStatusRunning(), {
  selector: "#status-bar",
  mode: "outer",
});
```

For ongoing assistant output, use the long-lived `/sessions/:id/events` stream.

---

## 14. Event projection

Do not stream raw Pi events to the browser.

Convert Pi events into app-level UI projection events.

```ts
type UiProjectionEvent =
  | { type: "user.message.append"; html: string }
  | { type: "assistant.start"; messageId: string; html: string }
  | { type: "assistant.update"; messageId: string; html: string }
  | { type: "assistant.end"; messageId: string; html: string }
  | { type: "tool.summary.update"; turnId: string; html: string }
  | { type: "status.update"; html: string }
  | { type: "session.title.update"; html: string };
```

Reference ideas:

- `.reference/pi-webui/public/session-dispatch.mjs`
- `.reference/pi-webui/public/render-blocks.mjs`
- `.reference/tau/public/message-renderer.js`

But implement the projection server-side.

---

## 15. Streaming assistant text

Maintain assistant text server-side.

On assistant start, append a shell:

```html
<div id="msg-assistant-abc" class="message assistant">
  <div id="msg-assistant-abc-content" class="message-content"></div>
  <div id="msg-assistant-abc-tools"></div>
</div>
```

Patch:

```ts
stream.patchElements(renderAssistantShell(messageId), {
  selector: "#messages",
  mode: "append",
});
```

On deltas:

```ts
handle.currentAssistantMarkdown += delta;
```

Throttle rendering, e.g. every 50-100ms:

```ts
stream.patchElements(renderMarkdownContent(markdown), {
  selector: `#${messageId}-content`,
  mode: "inner",
});
```

Avoid appending unsafe partial markdown directly. Re-render sanitized HTML from accumulated markdown.

---

## 16. Markdown rendering

Render markdown server-side.

Recommended libraries:

- `marked`
- `sanitize-html` or DOMPurify with JSDOM
- optional `highlight.js`

Initial rules:

- Allow normal markdown.
- Allow fenced code blocks.
- Open links in new tabs.
- Disallow scripts.
- Be cautious with raw HTML.

Tau and `wgnr-pi` render markdown client-side, but this app should render server-side to keep browser state minimal and output policy centralized.

References:

- `.reference/tau/public/markdown.js`
- `.reference/wgnr-pi/public/index.html`
- `.reference/pi-web/web/package.json`

---

## 17. Tool summary aggregation

Keep raw tool details server-side. Show summaries to users.

```ts
type TurnToolSummary = {
  turnId: string;
  filesRead: number;
  filesWritten: number;
  commandsRun: number;
  commandsFailed: number;
  otherTools: number;
  tools: Array<{
    name: string;
    status: "running" | "ok" | "failed";
    displayName: string;
  }>;
};
```

Map common tools:

```ts
Read  -> filesRead++
Write -> filesWritten++
Edit  -> filesWritten++
bash  -> commandsRun++, commandsFailed if exit != 0
```

Render for normal users:

```html
<details id="tool-summary-TURN_ID" class="tool-summary">
  <summary>Worked with files and commands</summary>
  <div>
    Read 2 files · Wrote 3 files · Ran 5 commands · 2 failed
  </div>
</details>
```

For family users, default to collapsed and avoid raw paths.

For admin/debug mode, add raw details separately.

References:

- `.reference/pi-webui/public/tool-result.mjs`
- `.reference/tau/public/tool-card.js`
- `.reference/remote-agent/src/web/app/projects/$projectId/acp-tool-use-card.tsx`

Use the summary concept, not their raw detailed UI.

---

## 18. Slash command support

### Discovery

When runtime is created, discover commands:

```ts
const extensionCommands = session.extensionRunner.getRegisteredCommands();
```

Reference:

- `.reference/pi-webui/src/server/index.ts`, `collectSlashCommands()`
- `.reference/pi-web-2/src/server/sessions/sessionCommandService.ts`

Merge:

```ts
const commands = [
  ...allowedBuiltinCommands,
  ...allowedExtensionCommands,
  ...promptTemplates,
];
```

### Allowlist

Do not expose every command automatically.

```ts
const allowedSlashCommands = new Set([
  "compact",
  "family-safe-command",
  "some-curated-extension-command",
]);
```

Filter all discovered commands through the allowlist.

### Rendering command menu

Server-render command suggestions:

```html
<div id="slash-command-menu">
  <button type="button" data-command="/compact">
    /compact
    <span>Compact context</span>
  </button>
</div>
```

A small `public/app.js` handler can insert the selected command into the textarea.

### Executing commands

For most curated extension slash commands, pass through:

```ts
await session.prompt(`/${command} ${args}`);
```

Let Pi route to the extension command.

For built-ins like compaction, call SDK methods directly if cleaner:

```ts
await session.compact(instructions);
```

Start with pass-through for curated extension commands and direct SDK calls only where necessary.

---

## 19. Non-interactive extension policy

Interactive extension UI is disabled for now.

Still provide a strict UI context so accidental interactive calls fail fast.

Reference:

- `.reference/pi-webui/src/server/ext-ui.ts`

Implementation concept:

```ts
export function createNonInteractiveUiContext() {
  return {
    notify(message, type) {
      log.info({ message, type }, "extension notification");
    },

    select() {
      throw new Error("Interactive extension UI is disabled");
    },

    confirm() {
      throw new Error("Interactive extension UI is disabled");
    },

    input() {
      throw new Error("Interactive extension UI is disabled");
    },

    editor() {
      throw new Error("Interactive extension UI is disabled");
    },

    custom() {
      throw new Error("Interactive extension UI is disabled");
    },

    hasUI() {
      return false;
    },
  };
}
```

Adapt to actual Pi SDK types.

Behavior:

- Notifications are logged server-side.
- Prompts/selects/confirms fail fast.
- Nothing waits forever for browser input.
- User sees a safe message if an extension unexpectedly requests interaction:

```text
An extension requested interactive input, which is disabled in this web UI.
```

---

## 20. Skills and tools

Skills and tools remain server-configured.

Initial approach:

- Use Pi's normal `agentDir`.
- Use server-side Pi settings.
- Do not expose model/tool/skill settings in the family UI.
- Optionally expose read-only enabled capabilities in admin mode.

Family-facing wording should stay simple:

```text
Pi can help with writing, coding, files, and calculations.
```

Avoid exposing filesystem/tool internals to normal users.

---

## 21. Session list behavior

Render sidebar server-side.

```html
<aside id="sidebar">
  <form data-on-submit="@post('/sessions')">
    <button>New chat</button>
  </form>

  <nav id="session-list">
    <!-- sessions -->
  </nav>
</aside>
```

When a session is created, renamed, archived, or receives new activity, patch:

```ts
stream.patchElements(renderSessionList(userId), {
  selector: "#session-list",
  mode: "inner",
});
```

First version may patch only the current page. Later, add per-user stream groups so multiple open tabs update together.

---

## 22. Session titles

Initial title:

```text
New chat
```

After first user message, generate a simple local title:

```ts
function titleFromFirstMessage(text: string): string {
  return text.trim().replace(/\s+/g, " ").slice(0, 60) || "New chat";
}
```

Later, add server-side title generation with Pi if desired.

References:

- `.reference/pi-web-2/src/server/sessions/sessionNameGenerator.ts`
- `.reference/pi-web/internal/ui` title handling patterns

---

## 23. Auth plan

Start simple but real.

Minimum:

- Password login.
- Secure HTTP-only cookie session.
- SameSite strict or lax cookies.
- CSRF protection or Datastar action nonce.
- Every session route scoped by user ownership.

Every session access should do the equivalent of:

```ts
const session = await db.chatSessions.findFirst({
  where: {
    id: sessionId,
    userId: currentUser.id,
  },
});

if (!session) return notFound();
```

For remote access:

- Bind to localhost by default.
- Use Tailscale or a trusted reverse proxy.
- Require HTTPS outside localhost.

References:

- `.reference/pi-web/internal/app/app.go` for unsafe bind refusal.
- `.reference/remote-agent/src/server/security.pure.ts` for IP/API safety patterns.

---

## 24. Safety policy

Initial safety choices:

- No arbitrary cwd from browser.
- Per-user workspace only.
- No file browser initially.
- No raw tool output by default.
- No interactive extension UI.
- Slash command allowlist.
- Per-user session ownership checks on every route.
- Max concurrent active sessions per user.
- Runtime idle timeout.
- Prompt size limits.

Example config:

```ts
const config = {
  workspaceRoot: "~/.family-pi/workspaces",
  maxActiveSessionsPerUser: 3,
  runtimeIdleMs: 20 * 60 * 1000,
  allowedSlashCommands: ["compact"],
  allowAdminRawToolDetails: true,
};
```

---

## 25. Runtime idle disposal

Borrow the idea from:

- `.reference/pi-web/internal/workers/manager.go`
- `.reference/pi-web-2/src/server/sessions/piSessionService.ts`

Implementation:

```ts
setInterval(() => {
  void runtimeManager.reapIdle();
}, 60_000);
```

Rules:

```ts
if (runtime.isStreaming) keep;
else if (Date.now() - runtime.lastUsedAt < idleMs) keep;
else dispose;
```

On next prompt or view, reopen from `chat_sessions.pi_session_file`.

---

## 26. Datastar patch helpers

Create helpers so route/runtime code does not repeat patch options.

```ts
function patchMessages(stream, html) {
  stream.patchElements(html, {
    selector: "#messages",
    mode: "inner",
  });
}

function appendMessage(stream, html) {
  stream.patchElements(html, {
    selector: "#messages",
    mode: "append",
  });
}

function replaceStatus(stream, html) {
  stream.patchElements(html, {
    selector: "#status-bar",
    mode: "outer",
  });
}
```

Datastar patch modes are implemented in:

- `.reference/datastar-typescript/src/consts.ts`
- `.reference/datastar-typescript/src/abstractServerSentEventGenerator.ts`

Use stable IDs on all fragments.

---

## 27. Testing plan

### Unit tests

Test pure functions:

- HTML escaping.
- Markdown sanitization.
- Tool summary aggregation.
- Slash command allowlist.
- Session ownership checks.
- Title generation.
- Workspace path policy.

### Runtime tests

Create a fake Pi runtime that emits:

```text
agent_start
message_update
tool_execution_start
tool_execution_end
agent_end
```

Verify:

- Correct Datastar patches are sent.
- Assistant text updates are throttled and sanitized.
- Tool summaries update.
- Sessions are scoped to users.
- Interactive extension calls fail fast.

### Integration tests

- Create user.
- Login.
- Create session.
- Prompt fake runtime.
- Stream fake assistant response.
- Archive session.
- Reopen page.

### Manual tests

- Two users in two browsers.
- Same user in two tabs.
- Browser disconnect/reconnect SSE.
- Runtime idle disposal and reopen.
- Extension slash command.
- Extension accidentally attempts interactive UI.

---

## 28. Implementation phases

### Phase 0: Skeleton

Deliver:

- TypeScript server.
- SQLite setup.
- Static CSS/JS.
- Datastar loaded.
- Login placeholder or one hardcoded user.
- Home page renders.

No Pi runtime yet.

---

### Phase 1: Sessions and Datastar shell

Deliver:

- `users` table.
- `chat_sessions` table.
- Session sidebar.
- New session button.
- Session page.
- `/sessions/:id/events` SSE route.
- Datastar patch helpers.

Use a fake runtime event source first.

---

### Phase 2: Pi SDK runtime

Deliver:

- `RuntimeManager`.
- `PiRuntimeHandle`.
- `createPiRuntimeForSession`.
- Create/open Pi session.
- Send prompt.
- Stream assistant text.
- Persist `pi_session_file`.

Reference heavily:

- `.reference/pi-webui/src/server/index.ts`
- `.reference/pi-web-2/src/server/sessions/piSessionService.ts`

---

### Phase 3: Tool summaries

Deliver:

- Server-side Pi event projection.
- Tool summary aggregation.
- Collapsed summary UI.
- Raw/admin details stored in DB or server logs.

Normal users should not see raw tool details.

---

### Phase 4: Slash commands

Deliver:

- Discover commands from runtime.
- Filter through allowlist.
- Render command menu.
- Pass through curated extension slash commands.
- Reject unknown commands.

Reference:

- `.reference/pi-webui/src/server/index.ts`, `collectSlashCommands()`

---

### Phase 5: Extension policy

Deliver:

- Non-interactive UI context.
- Bind extensions with that context.
- Log extension notifications.
- Fail fast on interactive calls.
- User-safe error display.

Reference:

- `.reference/pi-webui/src/server/ext-ui.ts`

---

### Phase 6: Multi-user hardening

Deliver:

- Real login.
- Password/session cookies.
- Per-user workspaces.
- Ownership checks everywhere.
- Max active runtimes.
- Idle cleanup.

Reference:

- `.reference/remote-agent/src/server/security.pure.ts`
- `.reference/pi-web/internal/app/app.go`

---

### Phase 7: Debug/admin

Deliver:

- Admin session page.
- Raw Pi session file path.
- Raw transcript download.
- Runtime status.
- Recent tool events.
- Server logs pointer.

This gives TUI/debug compatibility without exposing raw internals to normal users.

---

## 29. First vertical slice checklist

The first useful end-to-end version should do only this:

- Login as one user.
- Click `New chat`.
- Type a prompt.
- See user message appear.
- See assistant response stream.
- Refresh page and see transcript again.
- See session in sidebar.
- Runtime disposes after idle and resumes later.

Then add:

- Tool summary.
- Slash command menu.
- Multiple users.
- Extension allowlist.

---

## 30. Decisions to lock early

1. Use Pi SDK, not `pi --mode rpc`, for the backend runtime.
2. Use Hono + Datastar Web SDK unless there is a strong reason to use Fastify.
3. SQLite app DB owns users and family-facing sessions.
4. Pi JSONL remains runtime/debug persistence, not the user-facing source of truth.
5. Use per-user workspaces only at first.
6. Disable interactive extension UI.
7. Expose only allowlisted slash commands.
8. Project Pi events into server-rendered family-friendly HTML fragments.
9. Hide raw tool details from normal users.
10. Keep frontend JavaScript small and non-authoritative.
