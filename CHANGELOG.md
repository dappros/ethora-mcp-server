# Changelog

All notable changes to this package are documented here. For cross-SDK release notes, see [ethora/RELEASE-NOTES.md](https://github.com/dappros/ethora/blob/main/RELEASE-NOTES.md).

## Unreleased

### Added
- Broadcast sender over MCP: `ethora-broadcast-send` takes `senderName` and `senderPhotoUrl`, sent as the broadcast route's `sender` object (a flat `senderName` in that body is a 422 on the API, and the API ignores a sender without a name, so a photo alone is refused with a hint). `ethora-app-update` takes `broadcastSenderName` and `broadcastSenderPhotoUrl`, the app's default identity for broadcasts and `ethora-message-send` posts when a call passes no name; omitted fields keep their value, an empty string clears one, and the app name and logo show then. The API has accepted both since April; the tools did not expose them.
- Private rooms: `ethora-chat-create { membersOnly: true }` makes a members-only room that nobody joins automatically; the result's `next` points at `ethora-chat-members-add`. Needs a backend with `membersOnly` on `/apps/create-app-chat` (an older one answers 422). `pinned` is now described as what it is (pinned in users' lists); joining automatically is the room's auto-join, which a members-only room never has.
- `ethora-chat-members-add` and `ethora-chat-members-remove` (group `rooms`) add people to and remove them from a room of an app through `/v2/apps/:appId/chats/users-access`. Members are user ids (as `ethora-user-batch-create` returns them) or xmppUsernames; the result carries per-member `details`. Removal takes the room out of the user's list and bans them from it, open room or not; adding them again lifts that.
- Server restarts and updates: when the Ethora API answers 503 `SERVER_RESTARTING` / `SERVER_UNAVAILABLE` (or a bare 502 / 503 / 504, or a refused / reset connection), reads (GET / HEAD) wait what `Retry-After` asks (3 s by default, 10 s at most) and retry for up to 45 seconds. Writes are not retried; the tool result says "The Ethora server is restarting or updating (SERVER_RESTARTING). Wait about a minute and call the tool again.", carries that code and `retryable: true`, and lands in the recent-failure context `ethora-feedback-submit` attaches. In `src/restartRetry.ts`, installed on the API client.

### Fixed
- Usage events: a session counted as authenticated (`entry: key`) whenever an Authorization header was present, valid or not, so scanners sending a junk bearer appeared as authenticated sessions. It now counts only once the bearer has validated.

## 26.11.1 - 2026-11-08

### Added
- MCP Server Card (extension SEP-2127) at `GET /mcp/server-card`, also answered at the pre-SEP path `/.well-known/mcp/server-card.json` that directory validators still probe, plus the AI Catalog entry point `/.well-known/ai-catalog.json` that points at it. Both carry the extension's media types, open CORS, a one-hour cache and an ETag with 304 on `If-None-Match`. The discovery document gains a `serverCard` field. Built from `src/serverCard.ts` from the same values as `server.json`'s remotes, and the protocol versions come from the SDK.

### Fixed
- The monthly release workflow committed the version bump without the two plugin manifests that `npm run sync-version` also stamps (`claude-plugin/.claude-plugin/plugin.json`, `openai-plugin/plugin.json`), so the publish step's manifest check failed and 26.10.2 and 26.11.0 never reached npm (latest there stayed 26.10.1). The bump commit now carries every synced file.

## 26.11.0 - 2026-11-08

### Added
- `tags` on `ethora-source-doc-upload`: every document of the call is tagged in the same request, instead of one `ethora-source-doc-tags-update` per document afterwards.
- API keys on the OAuth connection (Claude.ai, ChatGPT): `ethora-api-key-create`, `-list` and `-revoke` are offered there, so a script or another client can be authorised from a chat. Creating a key needs the admin permission and `confirm: true`; the API gives such a key 30 days by default and 90 at most. `ethora-status` / `ethora-doctor` and `ethora-help` point at the dashboard page (Account > AI Assistants) as the way to create a key without its value passing through a conversation; before, they recommended a tool that did not exist on that connection.
- `ethora-app-credentials-reveal` is offered on the OAuth connection again (it was removed with the rest of the `keys` group in 26.10.2, although it works for an OAuth user); only the B2B-only app-token tools stay hidden there.
- `ETHORA_MCP_DOTENV_OVERRIDE=true` inside `.env` makes the file win over inherited environment variables (hosted installs under PM2, where the process keeps the variables captured at the first start). Default unchanged: the environment wins, as a stdio client's config expects.
- Usage events: the hosted server posts one event per session open and per tool call (tool, outcome code, HTTP status, duration, client, entry, auth mode, user, app) to the API's `POST /internal/mcp/events` when `ETHORA_MCP_INTERNAL_SECRET` is set (the deploy passes the API's `INTERNAL_REQUESTS_SECRET`). Batched, fire-and-forget, never on the tool call's path. `/healthz` reports the queue. The weekly activity report's MCP section reads from these.
- Starter prompts: the connector landing page lists three paste-ready first prompts, and the server instructions tell the model to offer them when a request is too vague to act on.

### Changed
- Tags now do what the descriptions said: the platform restricts an agent with `ragTags` to the sources carrying at least one of them (before, tags and `ragTags` were stored and never read at retrieval). The `ragTags` and tags-update descriptions state the rule, including that tags matching no source leave the agent without knowledge.
- Scopes: creating an API key or an app token requires `admin`, matching the API, which now enforces OAuth scopes on its own routes (403 `INSUFFICIENT_SCOPE`) and withholds app credentials from a grant without `admin`. A `[redacted ...]` marker is never remembered as an app token.
- `ethora-app-credentials-reveal` returns the App Secret as well when called with `secret: true` (owner only, `confirm: true` still required), so a script can provision an app and configure the backend SDK (`ETHORA_CHAT_APP_SECRET`) end to end without the dashboard. Without the flag it returns the appToken as before. Redacted `appSecret` values now name the call that reveals them.

## 26.10.2 - 2026-10-16

### Changed
- OAuth connections (`/mcp/oauth`: ChatGPT, Claude.ai) list every offered tool up front and no longer carry `ethora-tools-enable`; the server-integration groups (keys, session, b2b, legacy-bot) are not offered there at all. Directory scanners require each model-callable operation to be its own listed tool. The open and personal-URL entries keep the compact core plus `ethora-tools-enable`.
- `openWorldHint` is true for every tool that calls the Ethora API (an independently operated system from the client's point of view) or fetches a website, and false only for the tools that run inside the server (status, help, app-select, search, fetch, session configuration, text generators).
- `destructiveHint` is true for the crawl, re-index, refresh and knowledge-rebuild tools: they replace stored pages or index entries (the crawl tools only with `force`); and for `ethora-source-site-crawl-cancel`, which discards the unfinished part of a crawl.
- `ethora-broadcast-job-start` and `ethora-user-batch-job-start` are renamed `ethora-broadcast-job-get` and `ethora-user-batch-job-get`: they fetch a job's state by id and never started anything. The old names stay as aliases.

## 26.10.1 - 2026-10-16

### Added
- Every tool carries all four MCP annotation hints (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) as explicit booleans from one reviewed table (`src/toolAnnotations.ts`), each with a reason; `docs/TOOL_ANNOTATIONS.md` is generated from it (`scripts/tool-annotations-doc.mjs`). Before, `idempotentHint` was unset on 22 tools and a heuristic marked every API call open-world.
- `ethora-source-site-watch-list` / `-watch-update` / `ethora-source-site-refresh`: crawled websites are re-crawled on a schedule (weekly by default) so agents answer from current pages; list the sites with their last refresh, set a site's schedule (weekly, daily, off), or refresh a whole site or specific pages (e.g. just published) now.
- `ethora-widget-appearance-get` / `-set` (new `widget` group): the website widget's look is saved on the app and every embed loads it, so it can be changed without a new snippet. `-set` merges into the saved set by default (`replace: true` for the whole set, `""` removes one attribute).
- `ethora-agent-try`: one test turn against an agent's prompt, Memory and knowledge without a chat room, with the sources used; works on public agents too.
- `ethora-agent-knowledge-get` / `-rebuild`: what an agent can actually search (and what is stored but missing from the index), and re-indexing the missing items.
- `ethora-source-site-crawl-cancel`: stop a running crawl.
- `agentId` on `ethora-source-site-crawl(-wait)` and `ethora-source-doc-upload` (file the content under that agent; without it, the app's default agent), and on `ethora-source-site-list` / `ethora-source-doc-list` (only that agent's items); `force` on the crawl tools re-crawls an already-indexed URL instead of getting 409.
- `includeKnowledge` on `ethora-agent-clone` copies the source's crawled pages, documents and embeddings; `visibility` (`mine` | `public`), `category`, `limit` and `offset` on `ethora-agent-list`.

### Changed
- Hint corrections: `ethora-broadcast-job-start` / `ethora-user-batch-job-start` are reads (they fetch a job by id); `ethora-agent-try` is not read-only (a model run per call); `openWorldHint` is true only for tools that fetch external websites or deliver messages to other people, and false for tools that only touch the account's own data.
- The agent-flows reference (`doc:agent-flows`) and the ChatGPT plugin skills use a demo-request example instead of an appointment one, name the `ask` types, and say that flows are for contact and business details only, never health, government-id, payment-card or biometric data. The plugin description carries the same data statement.
- Agent `categories` is a fixed list (`customer-support`, `persona`, `entertainment`, `worker`), matching the API, instead of free text the API now rejects.
- Agents belong to the account and only their owner can change them: `ethora-agent-update` says a public agent (e.g. the platform's Support Agent) answers 403 and is cloned instead; `ethora-agent-clone` works in user auth and on public agents.
- `ethora-agent-soul-set` / `-append` describe the agent's Memory (the admin panel's new name for SOUL.MD); titles were "Agent Prompt", which was wrong.
- `ethora-widget-snippet-get` notes that the saved appearance applies by itself and that cosmetic attributes on the tag override it.

### Fixed
- `ethora-agent-list` in user auth lists your own and public agents again when an app is selected: the API's app-scoped route now lists only agents homed in that app, so the tool uses it only when `appId` is passed (or with a B2B token).
- `ethora-agent-create` suggested `ethora-source-site-crawl-wait { agentId }`, but the crawl tool had no `agentId`, so the argument was dropped and pages went to the app's default agent.
- `ethora-source-site-crawl-wait` said re-running a URL re-indexes it; the API answers 409 for an indexed URL unless `force` is set.
- Directory review findings: `ethora-app-update`, `ethora-agent-update`, `ethora-bot-update` and `ethora-agent-soul-set` are marked `destructiveHint: true` and say what they overwrite; `ethora-app-select` and `ethora-tools-enable` are read-only (session-only, no account data); `ethora-source-site-crawl-wait` says it adds to the knowledge base without deleting anything.
- The `admin` OAuth scope is now required by irreversible operations (delete, revoke, rotate, credential reveal) by name, not by the destructive hint, so a read+write grant can still edit agents and apps.

### Added
- ChatGPT plugin package (`openai-plugin/`, `npm run plugin:openai`) and review materials; `ethora-status` returns the user's stable id.
- Account memory on the hosted server: the selected app and agent, the remembered appToken and the enabled tool groups are kept per signed-in account (24 hours, in process) and restored into every new session that authenticates as that account. ChatGPT opens a new MCP session for every tool call, so the app selected in one call was gone by the next and app-scoped tools fell back to the token's own app. Restoration happens only after the bearer is validated against the API.
- `ethora-app-create` makes the new app the current app, and an account that owns exactly one app has it selected automatically on the first app-scoped call.
- First-run friction found in the first external agent session: a base-app account that owns no app gets `NO_APP_YET` from app-scoped tools (pointing at `ethora-app-create`) instead of silently hitting the shared base app; `ethora-agent-activate` before `ethora-agent-invite` returns `AGENT_NOT_INVITED` with the next step instead of retrying over the app-token route and surfacing a 403; new `ethora-agent-model-list` (agents-admin group) returns the model ids the deployment serves, and `llmModel` descriptions say that an unsupported id is now rejected at creation (`LLM_MODEL_UNSUPPORTED`, with the list) rather than failing on every reply.
- HOL Plugin Scanner workflow (`.github/workflows/plugin-scan.yml`, read-only, SHA-pinned), the same scan the Awesome AI Plugins catalog runs; the repo scores 100/100 on it. The Claude plugin bundle gained `LICENSE`, `SECURITY.md` and `name` frontmatter on its skills; the plugin ZIP build no longer passes paths through a shell.

## 26.9.5 - 2026-09-24

Same code as 27.1.0, republished under the calendar version scheme this package uses: `YY.M.patch` (`26.9.5` = fifth September 2026 release). `27.0.0` and `27.1.0` were published against that scheme by mistake and are deprecated on npm and in the MCP Registry, because under semver they would sort above every future `26.10.x` release. Nothing else changed; the notes for 27.1.0 and 27.0.0 below describe what this version contains: canonical tool names with every earlier name kept as an unlisted alias, the core tool profile, and the newcomer journeys. `npm run sync-version` now refuses any version that is not the current month's `YY.M.patch`.

## 27.1.0 - 2026-09-24

### Added
- Help goals for the headline jobs: `new-app`, `in-app-chat`, `multi-agent-room` (alongside `widget` and `chat-test`), each with the calls in order and arguments filled in; the same three recipes are in the docs corpus (`doc:recipes#build-a-new-chat-based-app`, `#add-in-app-chat-to-an-existing-app`, `#seed-a-room-with-several-ai-agents`).
- `created` and `next` on `ethora-app-create`, `ethora-chat-create` and `ethora-agent-create` (uniform: kind, id, name, jid or address, and the next calls to make); `dashboardUrl` on app create.
- `senderName` and `senderKind` (`human` | `agent` | `app`) on `ethora-message-send` replies and `ethora-chat-history` rows; agents are named, not shown as bot-instance ids.
- Search intent layer: newcomer phrasings ("add chat to my existing app", "agents talking to each other", "webhook", "push", "branding") lead with the document that answers them. New guide `doc:not-available` says what is not exposed over MCP (webhooks, push setup, moderation, billing, media) and where it lives.
- Whole documents are fetchable by their bare id (`doc:recipes`, `doc:auth-map`, the two quickstarts, and the guides).

### Fixed
- Envelope `meta.apiUrl` and `ethora-help` reported the server's loopback API address on the hosted server; they now report the public one.
- A leftover `ethora-auth-use-*` reference in the session-configure description.

## 27.0.0 - 2026-09-24

### Changed
- **Tool names follow one rule: `ethora-<resource>-<verb>[-<qualifier>]`.** Singular resource, verb last, qualifiers (`-wait`, `-batch`, `-legacy`, `-b2b`) after the verb, no `-v2` suffixes. Examples: `ethora-agents-create-v2` is now `ethora-agent-create`, `ethora-chats-message-v2` is `ethora-message-send`, `ethora-wait-broadcast-job-v2` is `ethora-broadcast-job-wait`, `ethora-sources-site-crawl-v2-wait` is `ethora-source-site-crawl-wait`, `ethora-generate-env-examples` is `ethora-env-examples-generate`.
- Three switches became one tool: `ethora-auth-use-user` / `-app` / `-b2b` are `ethora-auth-mode-set { mode }`. `ethora-app-get-default-rooms` and `-with-app-id` are one `ethora-app-rooms-list { appId? }`. The hosted catalogue is 86 tools (24 listed by default).
- **Every earlier name keeps working.** Old names are aliases: unlisted, but a call is rewritten to the canonical tool, with the preset argument for the merged ones; results and `X-Ethora-Tool` attribution report the canonical name. The mapping is `src/toolNames.ts` (also in the README) and the tests check it against the registry.
- Descriptions, `Requires:` lines, recipes, `ethora-help`, the docs corpus, the README and the Claude Code plugin skills all use the new names.

### Migration
- Nothing is required for existing clients. To adopt the new names, replace each old name with the one in the README table; the API request log (`source: mcp:<tool>`) shows canonical names from this version on.

## 26.9.4 - 2026-09-24

### Changed
- A session now lists the `core` tool group only (24 tools: sign in, apps, rooms, messages, agents, knowledge base, widget, one variant per operation) instead of all ~90. The rest stay registered in groups (`keys`, `session`, `apps-admin`, `rooms`, `agents-admin`, `sources`, `users-files`, `legacy-bot`, `b2b`) and are enabled per session with the new `ethora-tools-enable { group }` tool (or `all`), which triggers `tools/list_changed`; calling a hidden tool by name enables its group and runs it. `?tools=all` on the endpoint URL (hosted) or `ETHORA_MCP_TOOLS=all` (stdio) lists everything up front. `tools/list` drops from ~120 KB to ~40 KB. Hidden tools remain documented through `search` / `fetch`, each doc naming its group, and `doc:tool-groups` is the catalogue.
- Legacy and async variants (`ethora-sources-docs-upload`, the per-app bot tools, `ethora-sources-site-crawl-v2` vs `-wait`, the dotted `ethora.b2b.*` names) carry a first line naming the preferred sibling.
- Annotations corrected where they contradicted the description: `ethora-bot-instance-status` is not read-only, `ethora-app-tokens-rotate-v2` is not idempotent; `ethora-agent-set-visibility` says which of `agentId` / `agentIdOrAddress` to pass.

### Added
- A browser opening `/` or `/mcp` gets a human landing page (what this is, how a person connects, per-client steps, agent and developer entry points), light and dark; curl, MCP clients and `/.well-known/mcp` are unchanged.
- Outbound API calls carry `X-Ethora-Agent` (the assistant behind the session) so the API can record which client last used a key or grant.

## 26.9.3 - 2026-09-17

### Added
- The protected-resource metadata and the discovery document advertise the `openid` and `email` identity scopes alongside `read`, `write` and `admin`, matching what the Ethora authorization server offers, so directory validators that compare the two see the same list.
- Discovery carries `privacyPolicy`, and the server answers `GET /robots.txt`.
- A Claude Code plugin for the hosted server (`claude-plugin/`, with quickstart and agent-flows skills) and a marketplace manifest so it installs in Cowork.

### Changed
- CI secret scan runs the open-source gitleaks CLI instead of the licensed action.

## 26.9.2 - 2026-09-17

### Added
- `ethora-feedback-submit`: send feedback (bug / unexpected / feature / docs) to the Ethora team from inside a session. The session's last few tool failures - tool name, error code, API request id - are attached automatically, so a report joins straight to the server-side log instead of arriving as a paraphrase. Works anonymously, so a problem that blocks sign-up can still be reported, and is exempt from OAuth scope so a read-only grant can still report a problem. A `Feedback` entry was added to the `search` / `fetch` docs corpus.
- Usage attribution: outbound API calls now carry `X-Ethora-Client: mcp/<version>` and `X-Ethora-Tool: <tool>`, which the API records as `client` and `source: mcp:<tool>` so MCP traffic can be told apart from the web app and counted per tool. Public unauthenticated endpoints (`/ping`, `/apps/get-config`) stay unattributed.
- `GET /.well-known/openai-apps-challenge` serves `ETHORA_MCP_OPENAI_APPS_CHALLENGE` for OpenAI apps domain verification.
- Agent flows over MCP: `flowsYaml` on `ethora-agents-create-v2` and `ethora-agents-update-v2` (empty string clears the script), with the authoring reference in the docs corpus as `doc:agent-flows` so a model can read the format before writing one. `FLOWS_INVALID` now says what failed and that nothing was saved.
- 64 tool descriptions gain a `Requires:` line naming their prerequisite tools; the envelope `meta` carries `sessionId` and `hosted` alongside `currentAppId` and `authMode` so a model can notice session drift.

### Security
- Tool results no longer include app credentials: `appSecret`, `tenantSecret`, `appToken`, passwords and similar keys are replaced with `[redacted]` at any depth (`src/redact.ts`), for every tool except the ones that exist to hand over a credential once (login, register, api-key-create, app-tokens create/rotate). New tool `ethora-app-credentials { appId, confirm: true }` reveals an app's `appToken` deliberately (requires the `admin` scope on `/mcp/oauth`); the App Secret is never returned over MCP. New docs entry `doc:credentials`.

### Changed
- Directory compliance: every tool now has a human `title` (top-level and `annotations.title`, see `src/toolTitles.ts`) and explicit `readOnlyHint` / `destructiveHint` / `openWorldHint` booleans; `ethora-wallet-erc20-transfer` is no longer offered on the hosted server (stdio only). The discovery document (`/.well-known/mcp`, `/`) publishes `auth` as an object (`open` + `oauth`) plus `description`, `stdio`, `vendor`, `contact`, matching the website copy.
- `ethora-wallet-get-balance` joins the transfer tool as stdio-only: the underlying lookup has no bounded timeout and a tool that never returns stalls the client's turn.
- Errors thrown by the tool layer itself (missing tokens, wrong auth mode, room or argument problems, missing configuration) are classified by family instead of falling back to `INTERNAL_ERROR`; a tool can also set its own UPPER_SNAKE code.

### Fixed
- `ethora-app-update` advertised `appDescription`; the API field is `appTagline` (the old name is kept as a deprecated alias).
- The crawl and reindex `-wait` tools reported `done: true` while the job was still queued; they now poll to a terminal status, with a default budget of 45s so the call fits inside a typical MCP client timeout.
- Every agent tool accepts both `agentId` and `agentIdOrAddress`, applied centrally so new agent tools inherit it.
- An explicit `ethora-auth-use-*` or `ethora-configure` choice was silently undone by the Bearer header being re-applied on the next request.
- `ethora-bot-widget-v2` on an API-created app returned a bare `HTTP_404`; it now returns `LEGACY_WIDGET_NOT_CONFIGURED` pointing at the widget snippet tool.
- `ethora-agents-import-v2` declares a typed bundle instead of `z.any()`, so an empty call is rejected at the protocol layer instead of reaching the API.
- Joi `is not allowed` / `is required` messages, `Not found userAcl` and axios' `Request failed with status code N` are rewritten into plain explanations.

## 26.9.1 - 2026-09-15

### Added
- `ethora-widget-embed-snippet`: generates the AI chat widget `<script>` tag (data-app-id, data-api-base, cosmetic attributes) with prerequisites; new env `ETHORA_MCP_WIDGET_URL` and `ETHORA_MCP_PUBLIC_API_URL`; `ethora-help { goal: "widget" }` and a recipe describe agent -> invite -> activate -> embed.

### Changed
- `ethora-agents-activate-v2` works in user auth: it finds the agent's bot instance in the app (created by `ethora-agent-invite-to-chat`) and sets `App.defaultBotInstanceId` + `botStatus: on` through the app update route (what the admin AI Widget dropdown does); the app-token `/v2/agents/:id/activate` route is only a fallback using the appToken captured from `ethora-app-create` / `ethora-app-select`. Accepts `chatJid` and `appId`. `ethora-bot-widget-v2` is documented as legacy-only.
- `ethora-app-create-chat`: `pinned` is optional (default false); it was a required boolean, which tripped agents.
- `ethora-app-select` switches to app-token auth only when an `appToken` is passed in that call, never because one was remembered from `ethora-app-create`.

### Fixed
- Agents and room tools now work in user auth mode (the hosted default). `ethora-agents-*`, `ethora-agent-invite-to-chat`, `ethora-bot-instance*`, broadcast and sources tools previously insisted on app-token auth while the backend routes reject app tokens (`/v2/agents*` are user-only, `/v2/apps/:appId/...` accept a user or B2B token). Gating now follows the backend: user or B2B on tenant routes, user on agent routes, app-token only where the backend really wants it (`/v2/bot`, widget, activate). `ethora-agents-list-v2` / `-create-v2` take an optional `appId` and use `/v2/apps/:appId/agents` so a new agent lands in the selected app.
- `ethora-chats-message-v2` / `ethora-chats-history-v2` called routes that no longer exist (`/v2/chats/messages`, `/v2/chats/history`). They now post through `/v2/apps/:appId/chats/broadcast` (one room) and read `/v2/apps/:appId/chats/:chatId/messages`, accept `roomJid` (`${appId}_${chatId}`) or `chatId` (Mongo `_id` or JID suffix), and the message tool gained `waitForReplySec` returning `replies` so an agent can check that an AI agent answered. `ethora-bot-message-v2` / `-history-v2` are deprecated aliases of the same.
- `ethora-help` goals `bot-manage` / `chat-test`, the recipes resource and the agents quickstart prompt now describe the user-mode path (create app, create room, create agent, invite, message with waitForReplySec) instead of the app-token / legacy-bot path that fails for API-created apps. Instructions tell hosted assistants to stay in user auth mode and explain the room JID format.

### Changed
- Initialize `instructions` now depend on how identity arrived: OAuth sessions (`/mcp/oauth`) and key-authenticated sessions (`/mcp/k/<key>` or a Bearer header) are told the connection is already authenticated and never to ask for a password or API key; only the open `/mcp` entry keeps the login / register guidance.

### Added
- Personal connector URL: `/mcp/k/<api-key>` authenticates URL-only clients
  (Claude.ai / ChatGPT custom connectors) without a login step. Register, login
  (`createApiKey: true`) and `ethora-api-key-create` return it as `connectorUrl`.
- OAuth entry point: with `ETHORA_MCP_AUTH_ISSUER` set, `/mcp/oauth` requires a
  Bearer token (401 + `WWW-Authenticate` with `resource_metadata` otherwise),
  serves RFC 9728 protected-resource metadata, validates tokens against the API
  once per session, enforces the JWT `scope` claim per tool (`read` / `write` /
  `admin`, derived from tool annotations; `INSUFFICIENT_SCOPE` on violation) and
  hides identity tools. `/mcp` stays open.
- `instructions` in the initialize result: hosted clients get the auth flow
  (status -> login/register -> API key), the app-create/app-select ordering and
  safety notes before the first tool call; stdio gets the env-var based flow.
- `search` and `fetch` tools (ChatGPT connector convention) over an in-memory
  corpus: the auth map, quickstarts and recipes split by heading, a hosted
  getting-started guide, an API keys guide, and one reference entry per tool
  with its inputs and annotations. Work unauthenticated.

### Changed
- Hosted mode idle session TTL default raised from 30 minutes to 4 hours
  (`ETHORA_MCP_SESSION_TTL_MS`).

### Fixed
- Annotations (`readOnlyHint` / `destructiveHint` / `idempotentHint`) added to the
  21 agents, bot-instance, messaging and export/import tools that lacked them, so
  clients can auto-approve read-only calls and confirm destructive ones.
- Error envelope: a 401 no longer triggers a token refresh on bearer/API-key,
  app-token or B2B sessions, and a failed refresh no longer masks the original
  API error (a revoked key now surfaces `REFRESH_RECORD_NOT_FOUND`).
  `error.message` prefers the API's own error text over the generic axios
  status message.

### Added — hosted mode (Streamable HTTP)
- `ETHORA_MCP_TRANSPORT=http` / `--http` starts the server as a Streamable HTTP
  service (`POST|GET|DELETE /mcp`, `GET /healthz`, `GET /.well-known/mcp`).
  stdio remains the default, so the npm CLI is unchanged.
- Per-session state: every `Mcp-Session-Id` has its own tokens, auth mode and
  selected app (AsyncLocalStorage). Idle sessions are evicted after
  `ETHORA_MCP_SESSION_TTL_MS` (default 30 min).
- `Authorization: Bearer <token>` on the HTTP endpoint binds the session to a
  user token / API key, an `appToken`, or a B2B token, chosen from the token
  type. No tool call needed.
- The caller's IP (`X-Forwarded-For` when `ETHORA_MCP_TRUST_PROXY=true`) is
  forwarded to the Ethora API so per-IP rate limits apply per client.
- `ETHORA_APP_DOMAIN_NAME`: fetch the App JWT from `/v1/apps/get-config` at
  startup instead of configuring `ETHORA_APP_JWT`.
- A `.env` file in the working directory is loaded at startup (env wins).
- `ethora-user-register` now takes an optional `password` (generated and
  returned once when omitted), calls the v2 signup endpoint, logs the new user
  in, and by default mints an API key (`createApiKey`, `apiKeyName`,
  `apiKeyTtlDays`). `ethora-user-login` gained the same `createApiKey` option.
- New tools: `ethora-api-key-create`, `ethora-api-key-list`,
  `ethora-api-key-revoke` (backed by `/v2/users/me/api-keys`).
- `ethora-status` reports `hosted` and `sessionId`; `ethora-help` and
  `ethora-doctor` explain the hosted auth paths.

### Changed
- `ethora-configure` refuses to change `apiUrl` on a hosted server (it is fixed
  per deployment); `appJwt` / `b2bToken` set via the tool are per session.
- `express` and `cors` are now direct dependencies.

## 26.9.0

### Packaging
- Added a `Dockerfile` (two stage, `node:22-alpine`, runs as the non-root `node`
  user) and a `.dockerignore`, so the server can run as a container and can be
  submitted to the Docker MCP Registry.
- Corrected the `license` field from `ISC` to `MIT`, matching `LICENSE`.
- Version numbering: `26.09` was not valid semver and could not be published to
  npm. Renumbered to `26.9.0`, following the existing year.month.patch scheme,
  and synced across `package.json`, `server.json`, `.plugin/plugin.json` and the
  `serverInfo` reported over MCP.

### Fixed
- `ethora-agents-delete-v2` named `ETHORA_ENABLE_DANGEROUS_TOOLS` in its tool
  description, but the gate the code reads is `ETHORA_MCP_ENABLE_DANGEROUS_TOOLS`.
  Following the description as written left the tool hidden.

### Added — Agents API + 2607 endpoint parity
- `ethora-agents-export-v2` / `ethora-agents-import-v2` — export an Agent as a JSON bundle and re-import it (into another App/tenant).
- `ethora-agents-delete-v2` — delete a saved Agent and its BotInstances (gated behind `ETHORA_MCP_ENABLE_DANGEROUS_TOOLS`).
- `ethora-bot-instance-diag` / `ethora-bot-instance-test-message` / `ethora-bot-instance-leave-chat` — BotInstance diagnostics, test messaging, and room removal.
- `ethora-messages-search-v2` — search an App's chat messages (GET /v2/apps/:appId/messages/search).
- `ethora-messages-context-v2` — fetch messages around a target message.
- `ethora-unread-counts-v2` — batch per-room unread counts for a set of users.
- `ethora-app-export-v2` / `ethora-app-import-v2` — export/import an App as a portable bundle.

### Fixed — B2B AI bootstrap on current backends
- API/B2B-created apps no longer auto-provision a legacy `aiBot` or seed a default room. `ethora-b2b-app-bootstrap-ai` now provisions (or reuses) a room, drives AI via the Agents API, and treats the legacy `PUT /v2/bot` step as a best-effort skip (was hard-failing with 422 `BOT_NOT_INITIALIZED`). `enableBot: true` now creates and invites an Agent instead of relying on the legacy bot.
- `ethora-b2b-bot-enable` / `ethora-bot-enable-v2` descriptions updated to flag that they target the legacy per-app `aiBot` and to point B2B callers at the Agents API.
- `ethora-agents-quickstart` recipe now creates a room explicitly (step 4b) instead of assuming a seeded default room.
## 26.5.3

- **Repo renamed `ethora-mcp-cli` → `ethora-mcp-server`** to match the npm package (`@ethora/mcp-server`) and the MCP ecosystem's vocabulary — a stdio MCP server is still an "MCP server" regardless of running locally. The registry `mcpName` becomes `io.github.dappros/ethora-mcp-server`; `package.json` / `server.json` / `.plugin/plugin.json` repo URLs updated to match. The npm package name is unchanged. (The old `io.github.dappros/ethora-mcp-cli` registry entry from 26.5.1/26.5.2 is now superseded.)
- **Add MCP tool annotations to all 80 tools** (`readOnlyHint` / `destructiveHint` / `idempotentHint` / `openWorldHint`). MCP clients use these to auto-approve read-only tools and warn on destructive ones — a UX improvement across every client, not just one.
- **Trim every tool description ~40%** (avg 692 → ~410 chars). Kept the structured `Auth:` / `Errors:` signal; the side-effect/idempotency prose moved into the machine-readable annotations above. Combined with the alias gating below, the default `tools/list` manifest drops from ~27.5K to ~21K tokens — lighter on every client's context budget.
- **Gate the 7 back-compat alias tools behind `ETHORA_MCP_ENABLE_ALIASES`** (off by default): the 5 dot-namespaced `ethora.b2b.*` tools + `ethora-bot-message-v2` + `ethora-bot-history-v2`. The canonical tools (`ethora-chats-message-v2`/`-history-v2`, `ethora-b2b-*`, `ethora-auth-use-b2b`, `ethora-wait-broadcast-job-v2`) cover the same ground. Same deny-by-default pattern as `ETHORA_MCP_ENABLE_DANGEROUS_TOOLS`.
- Add `scripts/sync-version.mjs` + `npm run sync-version` — stamps the version from `package.json` into `server.json`, `.plugin/plugin.json`, and `src/index.ts` in one step, removing the multi-file version-drift risk.
- README: add the env-var auth path for Claude Code (`claude mcp add … -e KEY=VAL …`) with a note that `ethora-configure` puts secrets into the conversation transcript; add a "Just trying it?" 60-second quickstart box so new developers aren't parsing the three auth modes first.
- Expand the README's MCP-client coverage: one-click **Install in VS Code / VS Code Insiders** buttons alongside Add to Cursor, and copy-paste setup for **Claude Code** (`claude mcp add`), **GitHub Copilot** (shares VS Code's `.vscode/mcp.json`), **Gemini CLI** (`~/.gemini/settings.json`), and **Codex CLI** (`~/.codex/config.toml`, `mcp_servers` table), plus the existing Claude Desktop / Windsurf / Cline. Standardised the server key to `ethora` across all examples.
- Fix the Add-to-Cursor button: GitHub's markdown sanitiser strips the `cursor://` scheme, so it now uses the `https://cursor.com/en/install-mcp?…` wrapper that redirects to the deeplink.
- Add Open Plugin support so the repo is discoverable by Open-Plugin-aware directories (e.g. cursor.directory's "Auto (GitHub)" detect):
  - `.plugin/plugin.json` — an [Open Plugin Specification v1.0.0](https://github.com/vercel-labs/open-plugin-spec) manifest. Its `version` field is a fourth version string to keep in sync on release (alongside `package.json`, `server.json`, and `index.ts` serverInfo).
  - `mcp.json` — standard MCP server config at the repo root. Auto-detectors scan for this *file* (they don't read the manifest's inline config), and Cursor's own plugin layout uses `mcp.json`. Not `.mcp.json` (leading dot) deliberately — that avoids colliding with Claude Code's project-config convention. The manifest's `mcpServers` field points at `./mcp.json` as the single source of truth.
  - Both files are repo-only — not shipped in the npm tarball (`files` is `["dist"]`), so no effect on the published package.

## 26.5.2

- Reframe the `package.json` and `server.json` descriptions to lead with chat/messaging + AI agents / chatbots and drop the ERC-20 wallet mention, matching Ethora's product positioning. The wallet tools themselves are unchanged. Ships with the next published version.
- Add `smithery.yaml` so the server can be discovered/installed via [Smithery](https://smithery.ai). Declares the stdio start command and the optional `ETHORA_API_URL` / `ETHORA_APP_JWT` / `ETHORA_B2B_TOKEN` config.
- Add `llms-install.md` with crisp, no-questions setup instructions for AI coding agents (e.g. Cline) — config block, per-client config-file locations, optional env vars, and a credential-free verification step (`ethora-status`).
- Add `assets/icon-400.png` (400×400 brand mark) for marketplace listings.
- Reframe the README opening to lead with chat/messaging + AI agents / chatbots; ERC-20 wallet tooling is still documented in the tool list but no longer in the headline.
- **Fix: default API URL.** The hardcoded fallback in `config.ts` was the pre-migration host `https://api.ethora.com/v1`, which now returns `410 Gone`. A fresh `npx @ethora/mcp-server` with no `ETHORA_API_URL` set was therefore pointing at a dead endpoint. Corrected to `https://api.chat.ethora.com/v1` (which the README and `server.json` already documented as the default).
- **Fix: MCP `serverInfo` version.** Was hardcoded `1.0.0` in `index.ts`; now `26.5.1` to match the package version that MCP clients display.
- Add `docs/cline-quickstart.md` — a human-followable step-by-step walkthrough for installing and testing the server in the Cline CLI.

## 26.5.1

- Add `mcpName` to `package.json` and a `server.json` manifest so the package can be published to the official [MCP Registry](https://registry.modelcontextprotocol.io/) (`io.github.dappros/ethora-mcp-cli`).
- Expand the package `description` to summarise what the server does.
- Fix `bin` entry: rename key from `@ethora/mcp-server` (which npm refused as a scoped bin name) to `mcp-server`. Users still invoke via `npx -y @ethora/mcp-server`.
- Fix `main` to point at the built `dist/index.js`.
- Add `prepublishOnly` script so `dist/` is always rebuilt before publishing (prior tarballs were shipping without the compiled output).
- Drop the stray leading zero in the version (`26.05.1` → `26.5.1`) so the published version matches what npm normalises to.
- Expand the descriptions of **all 80 tools** to explicitly document required auth mode, side effects, idempotency, failure modes, related tools, and per-parameter semantics. Lifts Glama TDQS Behavioral Transparency (the dimension where the scored tools sat at 2/5); no behavior change. Covers session/config + auth tools, the user-auth v1 tools, the broadcast/files/sources v1+v2 tools, the bot + agents v2 tools, the chats v2 tools, the B2B orchestrators, the generators, the users-batch v2 tools, and the app-tokens v2 tools.
