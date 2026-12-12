> **Source:** [`context/systems/mcp-servers.md`](https://github.com/chromelot/life-command-center/blob/main/context/systems/mcp-servers.md) in the private workspace repo. Do not edit this mirror directly.

# MCP Servers

Inventory of every MCP server configured in this workspace, plus how to choose between them.

## Quick selection guide

| If you need to... | Call MCP |
|---|---|
| Create or move a Todoist task | `todoist` |
| Read or update a Notion personal-side DB (Tasks, Projects, Workouts, Values, etc.) | `notion-personal` |
| Read or update a Notion work-side DB (CL Tasks, CL Projects, TG Features, Team) | `notion` |
| Look up or create a Pipedrive deal/activity/contact | `pipedrive` |
| Read Knack customer/photographer/job records | `knack` |
| Read Knack assets / equipment records | `knack-assets` |
| Get or send a Gmail message; read/write Calendar; read/write Drive | `google` |
| Send SMS or check Quo call transcripts | `quo` |
| Run a Process Street workflow check, manage runs/tasks | `processstreet` (API-key MCP) |
| Send a Teams message via the CL Bot, look up convIds | `teams` |
| Read Hubstaff hours / activity | `hubstaff` |
| Read Time Doctor hours / who's tracked (contractors) | `timedoctor` |
| Pull body comp + watch metrics in one call | `health-data` |
| Skin condition context (logs, meds snapshot, Drive index) | `skin-care` |
| List Make scenarios / pull blueprints for n8n migration | `make` |
| Read exported Zapier JSON for n8n migration | `zapier-export` |
| List/read Paperform forms, submissions, products, webhooks, Papersign | `paperform` |
| Read / write Turbo Gear MongoDB | `mongodb` |
| Look up GitHub PRs / commits | `github` |
| Pull Airtable roster / employee lookup / platform IDs | `airtable` |
| Control Elegoo Neptune 4 Pro (status, G-code, print jobs) | `neptune-printer` (lcc-hub LAN only) |
| Create / read FigJam flowcharts (shapes, connectors) | `TalkToFigma` (lcc-hub + Figma Desktop open) |
| Custody calendar / Matthew OFW events / co-parent messages (read-only) | `ofw` |
| QuickBooks Online — P&L, accounts, admin snapshot, read-only query, categorize purchase (write needs approval) | `qbo` |
| Run a command or read a file on `lcc-hub` or `tg-hub` from Claude | `hub-shell` (Claude custom connector) |

## Servers

### todoist — primary daily task driver

- **Token (personal workspace)**: `45703e887d680663d4fdd69689876c5f5fc0ddb9` — MCP + Cursor agent **default** for Aaron's personal tasks
- **Token (Chrome Lot admin)**: `TODOIST_ADMIN_TOKEN` in `n8n/.secrets.local` — team workspace; used by n8n PD↔Todoist sync and CL Bot. **Cursor agents must not use this token for personal tasks.**
- **Tools**: `get_task`, `get_tasks`, `get_completed_tasks`, `create_task`, `update_task`, `complete_task`, `reopen_task`, `delete_task`, `get_projects`, `create_project`, `add_comment`
- **Critical exclusion**: `Shopping List` (`6W36wRPXj8qC2RCc`, personal) is excluded from all planning workflows. Aaron uses it at the store only.

#### Two workspaces — do not mix

| Workspace | ID | Who uses it | Cursor agent default? |
|---|---|---|---|
| **Personal** | (none on project) | Aaron's life, habits, health, personal admin, dev mirrors | **Yes** — always default here |
| **Chrome Lot** | `172492` | Shared team execution — PD mirrors, CL recurring ops | **No** — double confirmation required (`context/rules.md`) |

**Anti-pattern:** Personal habits (skin log, gym, journal, etc.) must **never** use Chrome Lot projects such as `Recurring` or `Pipedrive`. Personal workspace has **no** `Recurring` project — if an agent picks `Recurring` (`6VrfxRV66H7GwQQg`), that is Chrome Lot workspace.

#### Personal workspace project IDs

| Project | ID | Notes |
|---|---|---|
| Inbox | `6VRWV4VxrMr285jv` | Quick capture, triage daily |
| Physical Warm Up & Spirit | `6fMXPxXq8X2XQwcM` | Morning routine |
| Morning Setup | `6Vq243QXJjHvJ2mM` | Morning routine |
| Gym Work | `6fMXQmM8PrwWFqfc` | Workout tracking |
| Office | `6VpxxqrxF655M5QQ` | Personal desk/admin work, health tracking mirrors |
| Errands | `6VmM476xRh7pPjHj` | Personal errands (not PD mirror destination) |
| Evening | `6VrPwCwfr5QmcwX2` | Evening routine |
| Pending Aaron | `6g3hXfFffjP8RxVH` | Waiting on Aaron |
| Shopping List | `6W36wRPXj8qC2RCc` | **EXCLUDED from planning workflows** |
| Lists | `6gxrCgXHWqr5M4JG` | Reference lists |
| Download | `6gXV7PWwWfqXHm8C` | Download queue |

#### Chrome Lot workspace project IDs (`172492`)

| Project | ID | Notes |
|---|---|---|
| Pipedrive | `6gfPq74rf2fJwGJx` | **Retired** — archived shared CRM mirror; staff work is Turbo Gear CRM + companion app |
| Recurring | `6VrfxRV66H7GwQQg` | **CL team recurring ops only** — not for personal habits |
| Customer Projects | `6VpXPGr3F574xMwc` | CL customer work |
| Fake Demos | `6Vm7xh838xXRGVWm` | CL demo tasks |
| Sales Packets | `6cQpR3qQHrj5F49p` | CL sales prep |
| Same Day To Do | `6VmQrCh6h5X7FfFh` | Urgent same-day CL items |
| Project Tracker | `6Vm7x4mHwgqrqVJp` | CL project tracker |
| Random | `6Vm7cjxM2xVXGC36` | CL misc |

### pipedrive — Chrome Lot CRM

Domain: chromelot. Sales Pipeline 1, CS Pipeline 6, Dormant Pipeline 12. Full configuration → [pipedrive.md](pipedrive.md).

### cl-data — hosted CL Data Agent (Teams + grants)

- **Repo path**: `agents/cl-data/` (`agent-sdk validate`, `agent-sdk eval`, `agent-sdk deploy --dir agents/cl-data`)
- **Slug**: `cl-data` (Cursor Team Chrome Lot, status `running`, application id in `agent-sdk deployment get cl-data --json`)
- **ZPT grants**: `GET /api/work-accounts/:teamsUserId/grants` with bearer `DATA_AGENT_TOKEN` (`secrets/data-agent.json` → Pages + hosted agent)
- **QBO (read)**: live Chrome Lot file via `DEV_REPORT_TOKEN` → `POST /api/cron-qbo?job=proxy` (D1 `QUICKBOOKS_LCC_*` on ZPT). Optional hosted `QBO_*` env for direct Intuit refresh. Reconnect: `GET /api/intuit/oauth` when `invalid_grant`.
- **Teams**: reached **through the team CL Bot** (no separate Azure bot — decision 2026-11-17). The CL Bot forwards 1:1 non-command messages to `https://api.cursor.com/internal/agentsdk/agents/91017c02-81e7-4e2e-9b4c-f6b89f6fec95/engine/v1/channels/clbot/ask` (header `x-cl-data-secret`); the agent answers via `https://n8n.turbogear.com/webhook/cl-data-reply`. Secret `CL_DATA_RELAY_SECRET` (`n8n/.secrets.local`) = deployment secret `CLBOT_RELAY_SECRET`. Details → `n8n/bots/cl-bot/teams-bot.md` (CL Data Agent relay). **Never** the personal LCC bot.
- **Hosting config**: new outbound hosts or secrets must be added to `hosting.egressDomains` / `hosting.secretNames` in `bot/agent.ts` — undeclared ones are silently unreachable on Cursor hosting. Deploy builds from GitHub `main`: push first, then `agent-sdk deploy --dir agents/cl-data` (`CURSOR_API_KEY_FILE=secrets/cursor-agents-api-key.txt`).
- **Grants**: a person's ZPT account needs `teams_user_id` (their AAD id) + `grants_json`. Aaron's `acc_owner` is mapped with the four read grants.

### notion-personal — Personal Notion

- **Token**: `secrets/notion-personal.json` (not in repo)
- **Claude**: remote connector [notion-claude](#notion-claude)
- **Role**: Projects, milestones, inboxes, meeting logs, journals, time-block databases, health data
- **Schemas**: → [notion-databases.md](notion-databases.md)

### notion — Business / Work Notion

- **Token**: `secrets/notion-work.json` (not in repo)
- **Claude**: remote connector [notion-claude](#notion-claude)
- **Role**: CL tasks, CL projects, TG features, team performance records, recurring task assignments
- **Schemas**: → [notion-databases.md](notion-databases.md)

### processstreet — API-key MCP v2.0 (active in Cursor)

- **Path**: `C:/Users/Aaron/.cursor/mcp-servers/processstreet-mcp/dist/index.js` in [`.cursor/mcp.json`](../../.cursor/mcp.json)
- **Auth**: `PROCESSSTREET_API_KEY` (org Integrations → API key). Works in Cursor without OAuth.
- **Rebuild after edits**: `cd C:\Users\Aaron\.cursor\mcp-servers\processstreet-mcp; npm run build` then reload MCP in Cursor.
- **Tool count**: ~44 tools (Cursor may cap at ~40 per session — highest-value tools load first).

#### Run operations (16 tools)

List/get templates, create/list/get/stop runs, list/get/complete/update run tasks, comments, webhooks.

#### Authoring operations (28 tools)

| Area | Tools |
|------|-------|
| Folders | `list_folders`, `create_folder`, `update_folder`, `delete_folder` |
| Templates | `create_workflow`, `duplicate_workflow`, `delete_workflow` |
| Revisions | `list_revisions`, `get_draft_revision`, `create_draft_revision`, `publish_revision` |
| Tasks (draft) | `list_revision_tasks`, `get_revision_task`, `create_revision_task`, `delete_revision_task` |
| Widgets | `list_task_widgets`, `create_task_widget`, `update_task_widget`, `delete_task_widget` |
| Logic | `list_logic_rules`, `create_logic_rule`, `delete_logic_rule` |
| Other | `get_workflow_permissions`, `list_data_sets`, `list/create/delete_scheduled_workflows`, `raw_api_request` |

**Authoring pattern**: edits target a **Draft** revision — `get_draft_revision` → add tasks/widgets → `publish_revision` when ready.

**API gaps** (use UI or `raw_api_request` experiments): `PUT /workflows/{id}`, `PUT` revision tasks, checklist authoring, pages/data-set create, assignment/due-date rules.

- **Production writes**: require explicit Aaron approval before execution.
- **Destructive ops — case-by-case approval every time** (never batch, never "cleanup" without asking): `delete_workflow`, `delete_folder`, `delete_revision_task`, `delete_task_widget`, `delete_logic_rule`, `delete_scheduled_workflow`, `delete_webhook`, `publish_revision`. **Do not call these to probe or test the API.** Read-only GET/list tools are fine without approval.
- **Key templates**: New Account Manager Setup (`oPFeGVUGtOquv2GPwkNPQg`, **draft v1.0** — publish pending review), Daily Closeout (`ub2zoqkxITISOM4RNAZALw`), Daily Operations Check-In, Daily Customer Notifications, Daily Helpdesk Clearing, Daily Hiring Follow Up, Daily Operations Support Checklist, Afternoon Photographer Check In, Checking Customers with Missing Cars, Customers with High Job Days Report, Customer Standards Onboarding, Customer Exit Checklist, New Hire Onboarding (`g7V9_B1K7z7rqgLS8Q1GEg`)

#### Official MCP — `https://mcp.process.st/mcp` (not used in Cursor yet)

Process Street's remote MCP (~105 tools, workflow authoring) requires **OAuth login**, not the API key. URL-only config in `mcp.json` fails with **"Missing Authentication Token"** because:

1. The `/mcp` endpoint rejects `X-API-KEY` (verified — returns that exact error).
2. Cursor must complete an OAuth browser sign-in; Claude/ChatGPT document this as a connector flow, not a bare URL.
3. Known Cursor bug: servers with OAuth discovery may ignore `headers` even if you paste the API key there.

**To retry official later**: Cursor Settings → MCP → add `process-street` with `"url": "https://mcp.process.st/mcp"` and use any **Connect / Sign in** button Cursor offers. Not supported if org uses SAML SSO. Until OAuth works in Cursor, keep `processstreet` (stdio) above.

### google — Gmail, Calendar, Drive, Sheets

- **Capabilities**: List/create/update/delete events, Gmail send/read, Drive read/list/share, Sheets append/update
- **Claude mail**: [gmail-claude](#gmail-claude). This Cursor server remains the calendar, Drive, and Sheets path.
- **Three calendars**:
  - **Work**: default / `aaron@chromelot.com` — business meetings, client calls
  - **Personal**: `hoegenauera@gmail.com` — personal appointments, social, medical
  - **Time Blocks**: `10283d615faeb91862fc0ccd8f3ac216c7299a58f2196185e912be8f3e3cbe83@group.calendar.google.com` — daily structure goals (movement-first: lift before work, deep work, ops, wind-down 9 PM). One-time overrides per week; recurring series is the fallback template. Full spec → [`time-blocks.md`](time-blocks.md) + [`config/time-blocks.json`](../../config/time-blocks.json).
- **Always pull all three calendars** when checking schedule. Merge and label `[Work]` / `[Personal]` / `[Time Block]`.
- **Before creating any event**: search both calendars for existing events at the same time or with similar subject. If a match exists, confirm with Aaron whether to modify the existing event or skip. Never create duplicates.

### quo — phone / SMS

- **Role**: Mobile capture channel
- **Capabilities**: Send/receive SMS, call transcripts, AI call summaries

### knack — legacy Chrome Lot ops DB

- **App ID**: `5d1621582487c7000af3055e`
- **Role**: Customers, jobs, photographers, invoices. Being replaced by Turbo Gear.
- **Field reference**: → [knack-fields.md](knack-fields.md)

### knack-chatgpt — Knack for ChatGPT and Claude

- **Path**: `mcp/knack-chatgpt/`
- **URL**: `https://knack-chatgpt.aaron-4ad.workers.dev/mcp`
- **Role**: Read-only Knack for a private ChatGPT plugin and for Claude. Same app as `knack`. Records are labeled with field names. No create, update, or delete.
- **Sign-in**: OAuth passphrase in `secrets/knack-chatgpt.json` (`loginPassphrase`). ChatGPT and Claude only: each client must use its own redirect (`chatgpt.com/connector_platform_oauth_redirect`, `claude.ai|claude.com/api/mcp/auth_callback`). Claude can register via `/oauth/register` (static client `knack-claude`) or its client metadata URL. Worker secrets: `KNACK_APP_ID`, `KNACK_API_KEY`, `LOGIN_PASSPHRASE`, `TOKEN_SECRET`.
- **Tools**: `search`, `fetch`, `image`, `list_objects`, `describe_object`, `query_records`
- **Images**: `fetch` lists Knack image, signature, and image-file fields with an image id and includes the first pictures in the tool result. `image` returns one picture plus a download link (`/files/…`) that lasts 2 hours. The link is signed with `TOKEN_SECRET` and does not need the chat login. Only JPEG, PNG, GIF, and WebP bytes are returned. The file is loaded from Knack (`assets.knackhq.com`, the `assets.knackhq.com` S3 bucket, or `api.knack.com`), not from an arbitrary URL stored on the record.
- **Deploy**: `node scripts/deploy-knack-chatgpt.mjs`
- **ChatGPT**: Plugins → Add custom MCP server → that URL → OAuth. Keep it personal. Do not publish it to the app directory. Lynn and Lexie use the same URL and the passphrase in `secrets/knack-chatgpt.json`.
- **Claude**: Settings → Connectors → Add custom connector → the same `/mcp` URL, advanced OAuth fields empty → the same passphrase.

### tg-chatgpt — Chrome Lot Turbo Gear for ChatGPT

- **Path**: `mcp/tg-chatgpt/`
- **Role**: Read-only Turbo Gear for a personal ChatGPT plugin. One passphrase for Aaron, Lynn, and Lexie. The Worker reads as the company, so all three see dealers, jobs, cars, invoices, tasks, people, QA, call-ins, products, workflows, tickets, and CRM. No create, update, or delete. Pay reports are not included.
- **Sign-in**: OAuth passphrase in `secrets/tg-chatgpt.json` (`loginPassphrase`). Worker secrets: `TG_ACCESS_TOKEN`, `LOGIN_PASSPHRASE`, `TOKEN_SECRET`.
- **Tools**: `search`, `fetch`, `list_objects`, `describe_object`, `query_records`
- **Cars**: a vehicle belongs to a dealer. Query Cars with `company_id` set to that dealer's id.
- **Deploy**: `node scripts/deploy-tg-chatgpt.mjs`
- **ChatGPT**: Plugins → Add custom MCP server → the URL ending in `/mcp` → OAuth. Keep it personal. Do not publish it to the app directory.

### zpt-chatgpt — Aaron's life log for ChatGPT and Claude

- **Path**: `mcp/zpt-chatgpt/`
- **Role**: Read-only Zero Pit Stop for Aaron's personal ChatGPT and Claude connectors. Every list he views in ZPT is in the catalog, including journal, habits, health, food, workouts, skin, the medication and supplement stack, leave-the-house times, Matthew's chores and completions, custody, values (`affirmation_groups`), goals, plan logs, the dev roadmap, projects, tasks, books, and taxes. The D1 `values` domain is not exposed (stale binary health rating). Device tokens, session tickets, OFW messages, and clinical screening scores are not exposed. `health` returns the daily health row with sleep stages, hourly heart-rate samples, SpO2, steps, distance, calories, and body composition. `money` reads the finance dashboard slice (tech spend included, account numbers omitted). `cursor_spend` reads the personal Cursor spend page. No create, update, or delete.
- **Sign-in**: OAuth passphrase in `secrets/zpt-chatgpt.json` (`loginPassphrase`). ChatGPT and Claude only: each client must use its own redirect (`chatgpt.com/connector_platform_oauth_redirect`, `claude.ai|claude.com/api/mcp/auth_callback`). Claude can register via `/oauth/register` (static client `zpt-claude`) or its client metadata URL. Worker secrets: `ZPT_INGEST_TOKEN`, `LOGIN_PASSPHRASE`, `TOKEN_SECRET`. The ingest token is the existing `MEDIA_INGEST_TOKEN`. The Worker only sends GET.
- **Tools**: `what_i_track` (which tool or list answers a question), `values_and_goals` (values in his words, active goals, latest weekly/monthly/quarterly/annual plan with every field grouped as health / intentions / targets / focus / reviews / actuals, last six weeks' health + intentions, whether this week has a committed plan, any `plan_sessions` draft from the last 10 days for a period not yet committed, and the next three weeks of Matthew's OFW custody; PHQ-2 / GAD-2 screening fields are left out), `custody` (another date window, up to 60 days; parent user ids are not returned), `childcare` (who takes Matthew to school and who picks him up — standing weekly template defaults plus confirmed rides per date after that household week is applied; who Aaron means Dad), `health` (daily sleep, hourly heart rate, SpO2, steps, distance, calories, body composition; `stages_known` false means stages were not in the push), `money` (finance dashboard scalars plus the newest tech-spend rows), `cursor_spend` (personal Cursor spend for a date range), `search`, `fetch` (a skin log or physique check-in includes its photos), `media` (one skin or physique photo by media id; other photos are refused), `list_objects`, `describe_object`, `query_records` (optional `habit_id`, `kind`, and `status`; each row includes a `line` of its fields)
- **Dates**: America/Chicago. A query with no dates uses the last 30 days. Search uses the last 45 days. The daily pill check-off that is logged is habit `supplements`. Habit `medication` is a separate series and is often empty, so an empty result is not missed doses. A skipped habit is not a miss.
- **Deploy**: `node scripts/deploy-zpt-chatgpt.mjs`
- **ChatGPT**: Plugins → Add custom MCP server → the URL ending in `/mcp` → OAuth. Aaron only. Keep it personal. Do not publish it to the app directory.
- **Claude**: Settings → Connectors → Add custom connector → the same `/mcp` URL, advanced OAuth fields empty → passphrase on the sign-in page.

### zpt-plan — ZPT planning and work management for Claude

- **Path**: `mcp/zpt-plan/`
- **Role** — Plan and manage work in ZPT. Call `planner_guide` for the full tool list. The connector reads committed GitHub `main` for Life Command Center (`lcc`) and the Turbo Gear app (`fe`), API (`api`), and work hub (`hub`). `queue_plan` validates and commits the plan and creates one ZPT task per step. Claude can edit or delete plans, tick steps with evidence, finish or cancel plans, and create, update, reorder, complete, or delete ZPT projects and tasks. `zpt_api_map` and `zpt_call` cover other ZPT reads and writes. The connector also offers ZPT change and pilot actions.
- **Sign-in** — The OAuth passphrase is stored as `loginPassphrase` in `secrets/zpt-plan.json`. The same ChatGPT and Claude redirect rules apply as for the life-log connector. Worker settings include `GITHUB_TOKEN`, `DEV_REPORT_TOKEN`, `LOGIN_PASSPHRASE`, `TOKEN_SECRET`, `LCC_HUB_ORIGIN`, and `LCC_HUB_BEARER_TOKEN`.
- **Deploy** — Run `node scripts/deploy-zpt-plan.mjs`. With `--queue-smoke`, it queues a temporary plan, reads its tasks and status, cancels it, and removes its file and project.
- **Claude** — Connect using the `mcpUrl` in Settings → Connectors. Use a separate Project from the life log and the prompt in `mcp/zpt-plan/README.md`. Claude can use `start_run` to start a plan on the plan driver on lcc-hub when Aaron asks, and `run_status` to check it.

### hub-shell — PowerShell and file access for Claude

Hub Shell is a [Claude custom connector](hub-shell.md) for PowerShell and file access on `lcc-hub` and `tg-hub`. It is available under Claude’s Connectors menu and absent from the Cursor Desktop MCP list.

- **Tools.** Every tool requires `host` set to `lcc-hub` or `tg-hub`. `list_dir`, `read_file`, `job_status`, and `job_output` are read-only (`readOnlyHint`). `run_command`, `write_file`, `start_job`, and `stop_job` require Claude approval.
- **Sign-in.** In Claude, go to Settings → Connectors → Add custom connector and enter `https://hub-shell.aaron-4ad.workers.dev/mcp` (`mcpUrl`). Leave the advanced OAuth fields empty and enter `loginPassphrase` at sign-in, as with `zpt-plan`. The passphrase, OAuth signing secret, and hub bearer tokens live in gitignored `secrets/hub-shell.json`.
- **Host reachability.** The Worker reaches `lcc-hub` at `https://lcc-hub-shell.zeropitstop.com` via the `audiobookshelf` tunnel to `127.0.0.1:8794`. Cloudflare Access is off after the service-token API returned forbidden. The local service still requires its host bearer token. The `tg-hub` service is installed on `127.0.0.1:8794` and holds only `tgHubBearerToken`. Tailscale Funnel serves it at `https://tg-hub.taila32703.ts.net/`. The Worker reaches that origin as `TG_HUB_ORIGIN`.
- **Deploy.** Run `node scripts/deploy-hub-shell.mjs`.
- **Rotate credentials.** Generate a new `lccHubBearerToken` or `tgHubBearerToken` in `secrets/hub-shell.json`, put only that host’s token on the host, redeploy the Worker so `LCC_HUB_BEARER_TOKEN` or `TG_HUB_BEARER_TOKEN` matches, and restart that host’s scheduled task (`LCC-HubShell` or `TG-HubShell`). To rotate the login passphrase or OAuth signing secret, update `loginPassphrase` or `tokenSecret` in the same file and redeploy to update `LOGIN_PASSPHRASE` or `TOKEN_SECRET`.

### knack-assets — Chrome Lot asset / equipment tracking

- **Path**: `mcp/knack-assets/` in workspace (local Node MCP)
- **App ID**: `635ad2b6b2c0fc0021463e07`
- **Credentials**: `secrets/knack-assets.env` (see `mcp/knack-assets/knack-assets.env.example`)
- **Tools**: `knack_assets_status`, `knack_assets_list_objects`, `knack_assets_get_fields`, `knack_assets_get_records`, `knack_assets_get_all_records`, `knack_assets_search_records`, `knack_assets_get_record`, `knack_assets_create_record`, `knack_assets_update_record`, `knack_assets_delete_record`, `knack_assets_get_view_records`, `knack_assets_create_view_record`, `knack_assets_update_view_record`, `knack_assets_delete_view_record`, `knack_assets_raw_request`
- **Setup**: `cd mcp/knack-assets && npm install && npm test` → register in `.cursor/mcp.json` → reload MCP
- **App map + remote-session access**: → [knack-assets.md](knack-assets.md)

Claude can read these records through the [knack-assets-claude remote connector](#knack-assets-claude).

### knack-assets-claude

The read-only Worker in `mcp/knack-assets-claude/` lets Claude read records from the Chrome Lot equipment tracker. Password and credential fields are omitted.

- **URL**: `https://knack-assets-claude.aaron-4ad.workers.dev/mcp`

- Deploy from the repository root with `node scripts/deploy-knack-assets-claude.mjs`.
- The deploy script maps the app credentials in `secrets/knack-assets.env` to Worker secrets `KNACK_APP_ID` and `KNACK_API_KEY`. It also sets `LOGIN_PASSPHRASE` and `TOKEN_SECRET`.
- In Claude, open Settings → Connectors → Add custom connector. Enter `Knack Assets` and the `mcpUrl` ending in `/mcp` from `secrets/knack-assets-claude.json`. Leave advanced OAuth settings empty, connect, and sign in with `loginPassphrase` from that file.
- Use `list_objects` and `describe_object` for schema. Use `search`, `query_records`, and `fetch` for records.

### knack-hiring — Chrome Lot hiring pipeline

Read-only. The live pipeline is Turbo Gear Hiring → [tg-hiring.md](tg-hiring.md). Do not write Knack from here.

- **Path**: `mcp/knack-hiring/` in workspace (local Node MCP; shares `mcp/knack-lib/`)
- **App ID**: `62a5c6a56f0bab001e15a42c`
- **Tools**: same 15-tool surface as `knack-assets` with `knack_hiring_*` prefix (status, CRUD, search, view CRUD, raw_request)
- **Setup**: `cd mcp/knack-hiring && npm install && npm test` → reload MCP

Claude can read these records through the [knack-hiring-claude remote connector](#knack-hiring-claude).

### knack-hiring-claude

The read-only Worker in `mcp/knack-hiring-claude/` lets Claude read records from the Chrome Lot hiring pipeline. Password and credential fields are omitted.

- **URL**: `https://knack-hiring-claude.aaron-4ad.workers.dev/mcp`

- Deploy from the repository root with `node scripts/deploy-knack-hiring-claude.mjs`.
- The deploy script maps the app credentials in `secrets/knack-hiring.env` to Worker secrets `KNACK_APP_ID` and `KNACK_API_KEY`. It also sets `LOGIN_PASSPHRASE` and `TOKEN_SECRET`.
- In Claude, open Settings → Connectors → Add custom connector. Enter `Knack Hiring` and the `mcpUrl` ending in `/mcp` from `secrets/knack-hiring-claude.json`. Leave advanced OAuth settings empty, connect, and sign in with `loginPassphrase` from that file.
- Use `list_objects` and `describe_object` for schema. Use `search`, `query_records`, and `fetch` for records.

### teams — Microsoft Teams + CL Bot

- **CL Bot**: Azure Bot Service, App ID `68b86187-62c1-4e9d-9f1f-cfa24878e943`. Bidirectional. Aaron DMs it or `@mentions` it in group chats. Multi-user: every team member has a `Person` record with role/dept-based permissions.
- **Conventions**: `n8n/conventions.md` — read first for any bot/n8n work.
- **Operating manual**: `n8n/bots/cl-bot/teams-bot.md`. **CL Bot** workflow id `V2jeZQL8icXHpV3W`.
- **Deploy**: `node n8n/bots/cl-bot/check-bot-codestrings.mjs && node n8n/bots/cl-bot/deploy-teams-bot.mjs` (stubs at `n8n/deploy-teams-bot.mjs` still work).
- **Inbound**: `POST /webhook/teams-bot` (Azure routes here; JWT-validated)
- **Outbound (any caller can use)**: `POST /webhook/teams-bot-send` with `{ text|html, convId|aadId|email }`
- **Skills surface**: `help`, `today`, `deals`, `pipeline`, `stale`, `add`, `connect/disconnect todoist`, `team status`, `cs health`, `pull <person>`, `chats here`, `whoami`, plus `admin *` family
- **Captured group chats**: `archive/teams-chats.md` (convId registry)
- **Scheduled PD Teams DMs**: retired for 9am Morning DM and 5pm Evening Defer (2026-06-06). Reconciler optional DM via `RECONCILER_DM_ENABLED` in deploy script.
- **Weekly Hours Report**: Tue 8 AM CT, lives inside the `Teams Bot` workflow itself

**Cursor Teams MCP** (separate from CL Bot — delegated Graph as Aaron):

- **Location**: `~/.cursor/mcp-servers/teams-mcp` (wired in gitignored `.cursor/mcp.json` → `mcpServers.teams`)
- **Build**: `cd ~/.cursor/mcp-servers/teams-mcp && npm run build`
- **Directory tools**: `teams_list_users` (optional `search`, `top`, `include_guests`), `teams_get_user` (`user_id` = GUID or UPN)
- **Also**: teams/channels/chats/messaging + `teams_list_members` (per team id)
- **Graph scope**: must include delegated **`User.Read.All`** on the MCP app registration; refresh token must be re-issued after adding the scope → `n8n/tools/teams-setup.md`
- **Not available** on Cloud Agents unless that MCP is registered on the agent environment (local lcc-hub Cursor has it)

### hubstaff — employee time tracking

- **Org**: 678423 (Chrome Lot)
- **API**: v2, base `https://api.hubstaff.com/v2`, rate limit 1000/hr
- **Auth**: rotating refresh token at `secrets/hubstaff-refresh-token.txt`. Access tokens expire in ~24-72 hours; refresh token rotates on each exchange.
- **Tools**: `hubstaff_get_organizations`, `hubstaff_get_members`, `hubstaff_get_weekly_hours`, `hubstaff_get_daily_activities`, `hubstaff_get_time_entries`, `hubstaff_get_projects`, `hubstaff_get_weekly_report`
- **Best for weekly review**: `hubstaff_get_weekly_report` with org ID — gives complete hours-per-member breakdown with names
- **Member + project IDs**: → [hubstaff.md](hubstaff.md)

### timedoctor — contractor time tracking

- **Path**: `mcp/timedoctor/` (local Node MCP, read-only)
- **API**: Time Doctor 2, `https://api2.timedoctor.com/api/1.0`
- **Auth**: `TIMEDOCTOR_TOKEN` + `TIMEDOCTOR_COMPANY_ID` in `n8n/.secrets.local` (same JWT the CL Bot uses). `TIMEDOCTOR_ENV_FILE` points at that file; the server loads only `TIMEDOCTOR_*` keys. Re-mint ~every 6 months → `n8n/bots/cl-bot/teams-bot.md`
- **Tools**: `timedoctor_status`, `timedoctor_list_users`, `timedoctor_list_projects`, `timedoctor_hours`, `timedoctor_worklog`, `timedoctor_raw_get` (GET only)
- **Dates**: `timedoctor_hours` / `timedoctor_worklog` take inclusive `YYYY-MM-DD` in America/Chicago. Default is today. Max 31 days.
- **Setup**: `cd mcp/timedoctor && npm install && npm test` → reload MCP in Cursor
- **Writes**: none. This MCP does not clock people in or edit time.

### skin-care — skin condition context

- **Location**: `mcp/skin-care/` in workspace (local Node MCP)
- **Registered as**: `skin-care` in `.cursor/mcp.json`
- **Tools**: `skin_source_status`, `skin_get_context({ days })`
- **Static context**: `context/self/skin.md`
- **Architecture**: → [skin-care.md](skin-care.md)
- **Setup docs**: `mcp/skin-care/README.md`
- **Smoke test**: `cd mcp/skin-care && node test-skin.mjs`

### health-data — body comp + watch metrics

- **Location**: `mcp/health-data/` in workspace (local Node MCP)
- **Registered as**: `health-data` in `.cursor/mcp.json`
- **Tools**: `health_source_status`, `health_get_summary({ days })`, `health_get_metric({ metric, days })`, `health_get_daily({ date })`, `health_get_streaks({ metric, days })`, `health_persist_recent({ days })`
- **Architecture**: → [health-data.md](health-data.md)
- **Setup docs**: `mcp/health-data/README.md`
- **Smoke test**: `cd mcp/health-data && node test-drive.mjs`

### make — Make.com scenario introspection (n8n migration)

- **Location**: `mcp/make/` in workspace (local Node MCP, live Make API)
- **Registered as**: `make` in `.cursor/mcp.json`
- **Auth**: `secrets/make.env` via `MAKE_ENV_FILE` — token from Make Profile → API
- **Tools**: `make_status`, `make_list_organizations`, `make_list_scenarios`, `make_get_scenario`, `make_get_blueprint`, `make_summarize_scenario`, `make_list_scenario_logs`
- **Setup docs**: `mcp/make/README.md` — copy `mcp/make/make.env.example` → `secrets/make.env`
- **Smoke test**: `cd mcp/make && node test-make.mjs`
- **Read-only** — no create/run/delete in v1

### zapier-export — Zapier export file parser (n8n migration)

- **Zapier is for understanding Zaps only (Aaron, 2026-12-12).** Never use the Zapier connector's app actions or API-request tools to search or act on another service; use that service's own connector. Zapier is being phased out and bills by usage.

- **Location**: `mcp/zapier/` in workspace (file-based, no live Zapier API)
- **Registered as**: `zapier-export` in `.cursor/mcp.json`
- **Auth**: none — reads JSON from disk via `ZAPIER_EXPORT_PATH` in `secrets/zapier.env`
- **Export source**: Zapier Settings → Security and data → Download my Zap workflows (unzip if ZIP)
- **Tools**: `zapier_export_status`, `zapier_list_zaps`, `zapier_get_zap`, `zapier_summarize_zap`, `zapier_search_zaps`
- **Setup docs**: `mcp/zapier/README.md` — copy `mcp/zapier/zapier.env.example` → `secrets/zapier.env`
- **Smoke test**: `cd mcp/zapier && node test-zapier.mjs`

### paperform — migration only (forms are moving into Turbo Gear)

Paperform is being replaced by Turbo Gear forms (`systems/tg-forms.md`). Use this MCP to read the old account during that move. Do not build new Paperform workflows.

### paperform — forms, submissions, e-sign (Paperform + Papersign API)

Claude uses the remote connector below, and Cursor continues to use the local MCP.

- **Location**: `mcp/paperform/` in workspace (local Node MCP, live Paperform API)
- **Registered as**: `paperform` in `.cursor/mcp.json`
- **Auth**: `secrets/paperform.env` via `PAPERFORM_ENV_FILE` — API key from Paperform account settings
- **Tools**: 58 total — forms, fields, submissions, partial submissions, products, coupons, webhooks, spaces, translations, Papersign documents/folders/webhooks, plus `paperform_raw_request` escape hatch
- **Plan tiers**: Standard (read + coupons + field updates), Business (form/webhook/space/translation/product writes), Papersign (e-sign endpoints). **403 = plan doesn't include endpoint.**
- **Cursor cap**: ~40 tools may load; high-value reads registered first; use `paperform_raw_request` for anything missing
- **Setup docs**: `mcp/paperform/README.md` — copy `mcp/paperform/paperform.env.example` → `secrets/paperform.env`
- **Smoke test**: `cd mcp/paperform && node test-paperform.mjs`
- **Production writes** (delete submission, update form, webhooks, etc.): require explicit Aaron approval in Cursor sessions

### paperform-claude

The Worker in `mcp/paperform-claude/` provides the full Paperform and Papersign API for Claude and ChatGPT, including writes.

- **URL**: `https://paperform-claude.aaron-4ad.workers.dev/mcp`
- **Deploy**: `node scripts/deploy-paperform-claude.mjs`

Worker secrets are `PAPERFORM_API_TOKEN`, `LOGIN_PASSPHRASE`, `TOKEN_SECRET`, and optionally `PAPERFORM_API_BASE`. The deploy script saves the sign-in details in `secrets/paperform-claude.json`.

In Claude, go to Settings → Connectors → Add custom connector, name it **Paperform**, and paste `mcpUrl` from the sign-in file. Leave advanced OAuth empty and enter `loginPassphrase` when prompted. In ChatGPT, use Plugins → Add custom MCP server and choose OAuth with the same URL and passphrase. Keep it personal and do not publish it.

| Tools | Names |
|---|---|
| Connection and API reference | `paperform_status`, `paperform_guide` |
| Forms | `paperform_forms_read`, `paperform_forms_write` |
| Fields | `paperform_fields_read`, `paperform_fields_write` |
| Submissions | `paperform_submissions_read`, `paperform_submissions_write` |
| Partials | `paperform_partials_read`, `paperform_partials_write` |
| Products | `paperform_products_read`, `paperform_products_write` |
| Coupons | `paperform_coupons_read`, `paperform_coupons_write` |
| Webhooks | `paperform_webhooks_read`, `paperform_webhooks_write` |
| Spaces | `paperform_spaces_read`, `paperform_spaces_write` |
| Translations | `paperform_translations_read`, `paperform_translations_write` |
| Papersign | `paperform_papersign_read`, `paperform_papersign_write` |
| File URL signing | `paperform_files` |
| Raw API access | `paperform_request` |

### gmail-claude — personal and work Gmail for Claude

Two Workers, one mailbox each. Each one refuses to answer if Google returns a different address.

- **Personal**: `https://gmail-personal-claude.aaron-4ad.workers.dev/mcp` for `hoegenauera@gmail.com`. Sign-in file `secrets/gmail-personal-claude.json`.
- **Work**: `https://gmail-work-claude.aaron-4ad.workers.dev/mcp` for `aaron@chromelot.com`. Sign-in file `secrets/gmail-work-claude.json`.
- **Path**: `mcp/gmail-claude/`
- **Deploy**: `node scripts/deploy-gmail-claude.mjs`
- **Tools**: `gmail_status`, `gmail_guide`, `gmail_read`, `gmail_write`, `gmail_request`. None are marked destructive, so Always allow does not ask. New tool names are frozen in `mcp/connector-tools.frozen.json`.
- **Work sign-in**: the existing `aaron@chromelot.com` Google refresh token (read, send, modify, and settings reads). A dedicated full-mailbox token in `secrets/gmail-work-claude-google.json` (`https://mail.google.com/`) is used instead when it is present. Create it with `node scripts/google-oauth-claude-gmail.mjs --account work --open`, then deploy again. That script does not change the shared MCP token.
- **Personal sign-in**: `secrets/gmail-personal-claude-google.json` from `node scripts/google-oauth-claude-gmail.mjs --account personal --open`. Until that file refreshes, the connector stays up and `gmail_status` says Google is not connected. The older `secrets/google-personal-gmail.json` token is read-only and Google rejected it.

In Claude, add a custom connector, paste the `/mcp` URL, leave advanced OAuth empty, and enter `loginPassphrase`. Set each tool to Always allow.

### notion-claude — personal and work Notion for Claude

Two Workers. Each one checks the integration's workspace and refuses the other.

- **Personal**: `https://notion-personal-claude.aaron-4ad.workers.dev/mcp` for the Personal workspace (`secrets/notion-personal.json`). Sign-in file `secrets/notion-personal-claude.json`.
- **Work**: `https://notion-work-claude.aaron-4ad.workers.dev/mcp` for the Chrome Lot workspace (`secrets/notion-work.json`). Sign-in file `secrets/notion-work-claude.json`.
- **Path**: `mcp/notion-claude/`
- **Deploy**: `node scripts/deploy-notion-claude.mjs`
- **Tools**: `notion_status`, `notion_guide`, `notion_read`, `notion_write`, `notion_request`. Notion API version `2022-06-28`. `notion_request` can pass another `version`.
- **Reach**: whatever that integration is already allowed to see and change. A page that is not shared with the integration stays hidden.

Connect in Claude the same way as Gmail, and set each tool to Always allow.

### neptune-printer — Elegoo Neptune 4 Pro (Moonraker / Klipper)

- **Location**: `mcp/neptune-printer/` in workspace (local Node MCP)
- **Registered as**: `neptune-printer` in `.cursor/mcp.json`
- **Auth**: `secrets/neptune.env` via `NEPTUNE_ENV_FILE` — `MOONRAKER_URL` (default `http://192.168.1.84`, port 80 proxy)
- **Host constraint**: **lcc-hub LAN only** — cloud agents cannot reach `192.168.1.x`
- **Tools**: `neptune_status`, `neptune_query_objects`, `neptune_list_files`, `neptune_gcode_script`, `neptune_upload_gcode`, `neptune_start_print`, `neptune_pause_print`, `neptune_resume_print`, `neptune_cancel_print`, `neptune_emergency_stop`, `neptune_restart_klipper`, `neptune_firmware_restart`, `neptune_restart_moonraker`, `neptune_server_info`
- **Slicing**: `node scripts/neptune-slice.mjs model.stl` (OrcaSlicer CLI)
- **Setup docs**: `mcp/neptune-printer/README.md`, `context/systems/neptune-4-pro.md`
- **Smoke test**: `cd mcp/neptune-printer && npm test`
- **Print/control writes**: require explicit Aaron approval in Cursor sessions

### ofw — OurFamilyWizard (read-only)

- **Location**: `mcp/ofw/` wrapper → npm `ofw-mcp` (third-party, [chrischall/ofw-mcp](https://github.com/chrischall/ofw-mcp))
- **Registered as**: `ofw` in `.cursor/mcp.json`
- **Auth**: `secrets/ofw.env` via `OFW_ENV_FILE` — `OFW_USERNAME`, `OFW_PASSWORD`
- **Write mode**: `OFW_WRITE_MODE=none` (read-only). OFW is court-of-record — never enable writes without per-action Aaron approval.
- **Key tools**: `ofw_list_events`, `ofw_get_profile`, `ofw_list_messages` (cache-backed)
- **Custody cache**: `node scripts/sync-ofw-custody.mjs` → `output/ofw-custody.json` and D1 `ofw_custody` / `ofw_cache` (the ZPT connector reads that record; it does not read OFW messages)
- **Setup docs**: `mcp/ofw/README.md`, `context/systems/ofw-custody.md`
- **Scheduled sync**: lcc-hub task `OFWCustodySync` (daily 6 AM CT) — `scripts/lcc-hub/register-ofw-custody-sync.ps1`

### mongodb — Turbo Gear primary database

- **Role**: TG application data
- **Tools**: standard MongoDB MCP query/update tools

### github — code repositories

- **Repos active in workspace**: `turbo-gear`, `turbo-gear-api`, `turbo-gear-workspace` (under `torchcommercialmedia` org)
- **Use for**: PR review, commit history, contractor activity tracking

### airtable — Chrome Lot roster (Payable Employees)

- **Base / table**: Admin `appv05uQhbcO6LAnO` / Payable Employees `tblU2vrGDcFTPXey9`
- **Token**: `AIRTABLE_API_TOKEN` in `n8n/.secrets.local` (or `secrets/airtable.env` via `AIRTABLE_ENV_FILE`)
- **Schema**: [`context/systems/airtable-roster.md`](airtable-roster.md)
- **Default first call**: `airtable_lookup_employee` when Aaron mentions a teammate and you need Todoist / Pipedrive / Hubstaff / AAD / Knack IDs
- **Tools**: `airtable_status`, `airtable_roster_schema`, `airtable_lookup_employee`, `airtable_list_records`, `airtable_get_record`, `airtable_create_record`, `airtable_update_record`, `airtable_create_field`
- **PII**: SSN, DL, mailing address, pay-event links redacted on read — see roster doc
- **Writes**: agents may add rows, update fields, and add columns when helpful; confirm with Aaron before changing bot permission checkboxes (`Sales & CS Manager`, `Photographer Manager`)

## Data pull scripts (deterministic, not MCPs)

Located in `scripts/` in the workspace. Use these BEFORE MCP calls when a workflow has a precomputed pull script — they handle date math in CST and parallelize API calls.

| Script | Used by |
|---|---|
| `scripts/weekly-data-pull.mjs` | Weekly meeting Phase 0 |
| `scripts/withings-sync.mjs` | Weekly / monthly / quarterly Phase 0 (writes body comp to Notion) |

**Key date formulas** (all use America/Chicago):
- `TODAY` = `new Date().toLocaleDateString('en-CA', { timeZone: 'America/Chicago' })` → YYYY-MM-DD
- `TOMORROW` = TODAY + 1 day
- `DAY_AFTER_TOMORROW` = TODAY + 2 days (used for Todoist completed-tasks `until` param, which is exclusive)
- `NINETY_DAYS_AGO` = TODAY - 90 days (Pipedrive overdue range)

**Retired scripts**: `morning-data-pull.mjs`, `evening-data-pull.mjs` were deleted when daily Cursor reviews were replaced by n8n workflows.

### qbo — QuickBooks Online (Chrome Lot)

- **Path:** `scripts/qbo-mcp/index.mjs` — `npm install` once in `scripts/qbo-mcp/`
- **Auth:** `secrets/quickbooks-lcc.json` on lcc-hub (refresh via `scripts/qbo-oauth.mjs`)
- **Tools:** `qbo_company_info`, `qbo_list_accounts`, `qbo_query` (SELECT only), `qbo_profit_and_loss`, `qbo_admin_snapshot`, `qbo_update_purchase_expense_account` (write — Aaron approval per txn)
- **Detail:** [quickbooks-online.md](quickbooks-online.md)

## MCP capabilities matrix

| Service | Read | Write | Known gaps |
|---|---|---|---|
| Knack | Records with filters, counts | Create/update/delete records | No aggregation; client-side processing required |
| Pipedrive | Deals, persons, orgs, activities | Create deals/persons/orgs, add activities/notes | Some pipeline metadata gaps |
| Todoist | Active tasks (filtered), projects, completed (by date) | Create/update/complete/reopen/delete | — |
| Google Calendar | Events by date range | Create/update/delete events | — |
| Gmail | List / read messages | Send messages, modify labels | — |
| Google Drive | List / read files | Create folders, share files | — |
| Google Sheets | Read/write cell ranges | Append rows, update values | — |
| Notion (both) | Query DB, get page, get block children | Create/update page, append blocks, archive | Block-level mutation is paginated |
| Hubstaff | Hours, activity, time entries, projects, members | None (read-only) | — |
| Time Doctor (`timedoctor`) | Users, projects, hours, worklog | None (read-only) | JWT in `n8n/.secrets.local`; re-mint ~6 months |
| Airtable | Payable Employees roster, schema, fuzzy name/email lookup | Create/update rows, add fields | PII redacted on read; Cloud fallback: `scripts/airtable-lookup.mjs` |
| Neptune printer | Status, temps, file list, object query | G-code, upload, start/pause/cancel print, E-stop, restarts | **lcc-hub LAN only** — cloud agents cannot reach `192.168.1.x`; print/control writes need Aaron approval |
| TalkToFigma | FigJam selection, nodes, export | Create shapes/connectors/stickies via plugin bridge | **lcc-hub only** — Figma Desktop + plugin + WebSocket :3055; see [figma-mcp.md](figma-mcp.md) |
| QBO (`qbo`) | Company, COA, SQL SELECT, P&L report, admin snapshot | Update purchase expense account (approved only) | ZPT has no `/api/qbo` yet — MCP + scripts only; tokens on hub + optional D1 via `/api/intuit/callback` |

## See also

- [figma-mcp.md](figma-mcp.md) — Talk to Figma MCP setup (lcc-hub)

- [../router.md](../router.md) — for any specific intent, route here first
- [notion-databases.md](notion-databases.md) — full Notion schema reference
- [pipedrive.md](pipedrive.md) — Pipedrive-specific config and quirks
- [knack-fields.md](knack-fields.md) — Knack field reference
- [hubstaff.md](hubstaff.md) — Hubstaff member + project IDs
- [health-data.md](health-data.md) — health-data MCP architecture