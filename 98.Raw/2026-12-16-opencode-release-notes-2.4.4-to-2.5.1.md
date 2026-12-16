# GitHub Release Notes · opencode v2.4.4–v2.5.1（原文转写）

> 来源：GitHub 仓库 anomalyco/opencode 的 releases API（`/repos/anomalyco/opencode/releases/tags/<tag>`），2026-12-16 抓取
> 生成：API 返回的 `body` 字段逐字转写，未删改；标题与发布时间取自同一响应
> 用途：raw 层原始来源（只读）；提纯版见 [[03.Engineering/Common_Area/Linux/opencode-version-log]]


## v2.4.4（2026-12-03）

发布页：https://github.com/anomalyco/opencode/releases/tag/v2.4.4

### Highlights

- **Custom Model Responses in HTTP Hooks**: Plugins using the `session.http.request` hook can now set `event.response` to answer model HTTP requests directly, making custom gateways, mocks, and request interception straightforward. ([#67635](https://github.com/anomalyco/opencode/pull/67635))
- **Pop-Out Settings and Swatch Theme Picker**: Pop Settings into its own window with live cross-window sync, and browse themes in a searchable popover with 5-color swatches and live preview. ([#67759](https://github.com/anomalyco/opencode/pull/67759), [#67752](https://github.com/anomalyco/opencode/pull/67752))
- **Jump to Sessions by ID and Deep Links**: Paste a session ID into the Command Palette in Desktop or TUI to jump straight to any session across servers, or open sessions directly via `opencode://session/<id>` deep links. ([#67779](https://github.com/anomalyco/opencode/pull/67779), [#64180](https://github.com/anomalyco/opencode/pull/64180))
### Core

#### Improvements

- Enabled each model's recommended API from `models.dev` by default and removed the `recommended_api` flag. ([#67250](https://github.com/anomalyco/opencode/pull/67250))
- Added `experimental.tool.auto` and `experimental.permission.save` managed policy actions, with required prompts for unparseable shell commands when shell deny policies are active. ([#67687](https://github.com/anomalyco/opencode/pull/67687), [#67867](https://github.com/anomalyco/opencode/pull/67867))
- Kept both the start and end of long shell output when truncating, renamed the shell result field `outputPath` to `fullOutputPath`, and stopped deleting saved shell output when old commands are evicted. ([#67159](https://github.com/anomalyco/opencode/pull/67159), [#67421](https://github.com/anomalyco/opencode/pull/67421), [#67666](https://github.com/anomalyco/opencode/pull/67666))
- Filtered OpenRouter models using account preferences and loaded Sign in with ChatGPT models and speeds from the account's model list. ([#67375](https://github.com/anomalyco/opencode/pull/67375), [#67469](https://github.com/anomalyco/opencode/pull/67469))
- Increased the default header timeout for Gemini and DeepSeek models to 10 minutes, and added OAuth token revocation when removing GitLab, xAI, and DigitalOcean sign-ins. ([#67243](https://github.com/anomalyco/opencode/pull/67243), [#67406](https://github.com/anomalyco/opencode/pull/67406))
- Allowed `session.http.request` plugin hooks to answer model HTTP requests directly by setting `event.response`. Thanks @nv-nedelman-1. ([#67635](https://github.com/anomalyco/opencode/pull/67635))
- Allowed versioned MCP skills to run without asking by default and included attached MCP clients in MCP instructions. ([#67384](https://github.com/anomalyco/opencode/pull/67384), [#67382](https://github.com/anomalyco/opencode/pull/67382))
- Added `opencode machine update` for remote worker updates and tightened workspace sandbox confinement and per-OS path case-sensitivity. ([#67315](https://github.com/anomalyco/opencode/pull/67315), [#67202](https://github.com/anomalyco/opencode/pull/67202), [#67211](https://github.com/anomalyco/opencode/pull/67211), [#67632](https://github.com/anomalyco/opencode/pull/67632))
- Updated bundled `ripgrep` to 15.2.0 and added SHA-256 content deduplication to the experimental Blob API. ([#67392](https://github.com/anomalyco/opencode/pull/67392), [#67016](https://github.com/anomalyco/opencode/pull/67016), [#67662](https://github.com/anomalyco/opencode/pull/67662))
- Added experimental `mcp_resilience` and Code Mode durability and multi-turn worker improvements behind feature flags. ([#62756](https://github.com/anomalyco/opencode/pull/62756), [#67628](https://github.com/anomalyco/opencode/pull/67628), [#67411](https://github.com/anomalyco/opencode/pull/67411))

#### Bug fixes

- Kept assistant message token counts accurate to context size across Anthropic fallback and compaction turns while preserving billed cost accuracy. ([#67833](https://github.com/anomalyco/opencode/pull/67833), [#67758](https://github.com/anomalyco/opencode/pull/67758))
- Retried in-flight MCP tool calls aborted when a concurrent request triggers a session-expiry reconnect. ([#67852](https://github.com/anomalyco/opencode/pull/67852))
- Let retry hooks handle `content-filter` finishes and classified `sensitive_words_detected` responses as content-policy errors. Thanks @gsimone. ([#67757](https://github.com/anomalyco/opencode/pull/67757), [#67585](https://github.com/anomalyco/opencode/pull/67585))
- Displayed Claude usage limit reset times in local time. ([#67876](https://github.com/anomalyco/opencode/pull/67876))
- Serialized whole-file writes with concurrent edits, preserved permission denial reasons through tool error wrappers, and normalized tool errors replaced by `execute.after` hooks. ([#67091](https://github.com/anomalyco/opencode/pull/67091), [#67098](https://github.com/anomalyco/opencode/pull/67098), [#67223](https://github.com/anomalyco/opencode/pull/67223))
- Stopped auto-unarchiving archived sessions when sending prompts, commands, skills, or shell calls, and recovered parent wakes after subagent reports. ([#67365](https://github.com/anomalyco/opencode/pull/67365), [#63416](https://github.com/anomalyco/opencode/pull/63416))
- Fixed loopback URL detection for `localhost.`, unbracketed `::1`, and non-IPv4 `127.*` hostnames, canceled piped stdin waits on abort in `opencode run`, and allowed `blob:` media in the Web UI CSP. Thanks @AdemGhalleb and @richard-fairthorne. ([#67420](https://github.com/anomalyco/opencode/pull/67420), [#65910](https://github.com/anomalyco/opencode/pull/65910), [#64303](https://github.com/anomalyco/opencode/pull/64303))

### TUI

#### Improvements

- Added session navigation by ID in the Command Palette and Session List. Thanks @gsimone. ([#67779](https://github.com/anomalyco/opencode/pull/67779))
- Respected `metadata.required` approval policies in `autoaccept` mode and `opencode run --auto`. ([#67687](https://github.com/anomalyco/opencode/pull/67687), [#67867](https://github.com/anomalyco/opencode/pull/67867))

#### Bug fixes

- Reloaded textarea keybindings live when config changes without restarting TUI. Thanks @OpeOginni. ([#66127](https://github.com/anomalyco/opencode/pull/66127))

### Desktop

#### Improvements

- Added usage badges in the composer model trigger, a dedicated Free section in the model picker, an OpenCode account switcher, a Go usage meter, and a sign-in-first OpenCode connect flow. ([#66845](https://github.com/anomalyco/opencode/pull/66845), [#66847](https://github.com/anomalyco/opencode/pull/66847), [#66848](https://github.com/anomalyco/opencode/pull/66848), [#66849](https://github.com/anomalyco/opencode/pull/66849), [#66850](https://github.com/anomalyco/opencode/pull/66850))
- Added paintable drag-to-toggle for model visibility, bulk Enable all / Disable all menus on direct providers, and configurable title generation models in Settings. Thanks @gsimone. ([#67754](https://github.com/anomalyco/opencode/pull/67754), [#67756](https://github.com/anomalyco/opencode/pull/67756), [#67747](https://github.com/anomalyco/opencode/pull/67747))
- Added pop-out Settings windows with cross-window sync, a redesigned theme picker with color swatches and live preview, and the ability to hide any server across tabs, inbox, and notifications. ([#67759](https://github.com/anomalyco/opencode/pull/67759), [#67752](https://github.com/anomalyco/opencode/pull/67752), [#67520](https://github.com/anomalyco/opencode/pull/67520))
- Added unified cross-server Command Palette search with instant session-ID lookup, `opencode://session/<id>` deep links, a Regenerate title action, a "Full session" option at the top of `/fork`, and Close on pinned tab context menus. ([#67779](https://github.com/anomalyco/opencode/pull/67779), [#64180](https://github.com/anomalyco/opencode/pull/64180), [#67608](https://github.com/anomalyco/opencode/pull/67608), [#67748](https://github.com/anomalyco/opencode/pull/67748), [#67731](https://github.com/anomalyco/opencode/pull/67731), [#67499](https://github.com/anomalyco/opencode/pull/67499))
- Redesigned the Automations tab inspector, added session links and GitHub PR status to Browser New Tab, showed relative folder paths in the file viewer toolbar, and updated OpenMono to 1.001. ([#67373](https://github.com/anomalyco/opencode/pull/67373), [#67580](https://github.com/anomalyco/opencode/pull/67580), [#67800](https://github.com/anomalyco/opencode/pull/67800), [#66907](https://github.com/anomalyco/opencode/pull/66907))

#### Bug fixes

- Disabled the touch composer on Desktop, ignored accidental Stop clicks within 400ms of Send, fell back to physical keys on non-Latin keyboard layouts, and kept floating surfaces clickable over desktop drag regions. ([#67612](https://github.com/anomalyco/opencode/pull/67612), [#67542](https://github.com/anomalyco/opencode/pull/67542), [#66179](https://github.com/anomalyco/opencode/pull/66179), [#67285](https://github.com/anomalyco/opencode/pull/67285))
- Filtered hidden models out of Recent and Favorites, synced external archive events in Inbox, tracked inbox session cutoffs per server, and removed the 5-minute client timeout on `/btw`. ([#67756](https://github.com/anomalyco/opencode/pull/67756), [#67546](https://github.com/anomalyco/opencode/pull/67546), [#67442](https://github.com/anomalyco/opencode/pull/67442), [#67674](https://github.com/anomalyco/opencode/pull/67674))
- Showed quote and note previews in the prompt queue, hid Allow always when a permission request cannot be saved, and fixed SSR rendering for selects and menus. ([#67544](https://github.com/anomalyco/opencode/pull/67544), [#67687](https://github.com/anomalyco/opencode/pull/67687), [#67330](https://github.com/anomalyco/opencode/pull/67330))

### Extensions

#### Bug fixes

- Fixed VS Code line selection ranges so selections ending at column 0 of the next line do not include that trailing line. ([#67527](https://github.com/anomalyco/opencode/pull/67527))

## v2.4.5（2026-12-04）

发布页：https://github.com/anomalyco/opencode/releases/tag/v2.4.5

### Highlights

- **MCP Servers Survive Dropped Connections**: When an MCP server drops, its tools stay available and reconnect on the next call, and new sessions start with each server's saved tool list instead of waiting for it to connect. ([#67926](https://github.com/anomalyco/opencode/pull/67926), [#67899](https://github.com/anomalyco/opencode/pull/67899))
- **New Question UI in Desktop**: Answer an agent's questions with a click, a number key or by typing your own answer, with Markdown in the question and answers checked before they're sent. Turn it off in Settings > Experimental. ([#68047](https://github.com/anomalyco/opencode/pull/68047))
- **Run an Automation Now**: Click Run now next to Pause on an active timer automation in Desktop to run it right away. It counts as a normal run, and its schedule doesn't move. ([#68034](https://github.com/anomalyco/opencode/pull/68034))

### Core

#### Improvements

- MCP servers stay usable through dropped connections: tools stay listed, the next call reconnects, failed first starts retry, and saved tool listings let new sessions start without waiting for slow servers. A server that's gone (a missing command, or a URL that answers 404 or 410) is dropped instead of retried. The `mcp_resilience` flag was removed. ([#67926](https://github.com/anomalyco/opencode/pull/67926), [#67899](https://github.com/anomalyco/opencode/pull/67899), [#67913](https://github.com/anomalyco/opencode/pull/67913), [#67896](https://github.com/anomalyco/opencode/pull/67896), [#68357](https://github.com/anomalyco/opencode/pull/68357))
- With no default model configured, `opencode run` without `-m`, ACP and API clients that don't name a model now use the model of your most recent session, and a session keeps the model it last ran on. ([#68099](https://github.com/anomalyco/opencode/pull/68099))
- Bundled ripgrep 16.0.0 with releases and put it on the shell tool's `PATH`. ([#66856](https://github.com/anomalyco/opencode/pull/66856))
- Anthropic-compatible endpoints that stream thinking without a signature (GLM, DeepSeek and others) keep their thinking across turns. If an endpoint rejects it, OpenCode retries once without it, and the new `compatibility.requireSignature` setting forces either behavior. ([#68182](https://github.com/anomalyco/opencode/pull/68182), [#68062](https://github.com/anomalyco/opencode/pull/68062))
- The Code Mode catalog now lists namespaces and pinned tools, and the model finds other tools with `search`. ([#68086](https://github.com/anomalyco/opencode/pull/68086))

#### Bug fixes

- Fixed several MCP reconnect and sign-in problems: "no valid session ID" replies, a 401 after a token refresh, a rejected early refresh signing you out, sign-ins from another process, stdio servers hanging on close, tool calls resent after a reconnect, and lost replies waiting for the deadline. ([#67897](https://github.com/anomalyco/opencode/pull/67897), [#67895](https://github.com/anomalyco/opencode/pull/67895), [#67997](https://github.com/anomalyco/opencode/pull/67997), [#67900](https://github.com/anomalyco/opencode/pull/67900), [#67902](https://github.com/anomalyco/opencode/pull/67902), [#67901](https://github.com/anomalyco/opencode/pull/67901), [#67991](https://github.com/anomalyco/opencode/pull/67991), [#68053](https://github.com/anomalyco/opencode/pull/68053), [#68068](https://github.com/anomalyco/opencode/pull/68068))
- Declining a permission ends the turn cleanly, a failed tool call stops its parallel siblings, and interrupted or broken provider streams no longer leave steps open. ([#68079](https://github.com/anomalyco/opencode/pull/68079), [#68077](https://github.com/anomalyco/opencode/pull/68077), [#68075](https://github.com/anomalyco/opencode/pull/68075), [#68113](https://github.com/anomalyco/opencode/pull/68113))
- Queued prompts stay queued when a restart resumes a turn, moving an idle session no longer wakes it, and deleting or moving a session cancels its pending forms and permission requests. ([#67880](https://github.com/anomalyco/opencode/pull/67880), [#68090](https://github.com/anomalyco/opencode/pull/68090), [#68080](https://github.com/anomalyco/opencode/pull/68080))
- A session's summary is rebuilt after a revert, a manual rename survives title regeneration, and sessions loaded mid-stream show the text streamed so far. ([#68100](https://github.com/anomalyco/opencode/pull/68100), [#68122](https://github.com/anomalyco/opencode/pull/68122), [#68097](https://github.com/anomalyco/opencode/pull/68097))
- The shell tool honors `cwd` as `workdir`, and the patch tool keeps a trailing blank line. ([#68184](https://github.com/anomalyco/opencode/pull/68184), [#68106](https://github.com/anomalyco/opencode/pull/68106))
- Worktree refresh and removal work when the project checkout is gone, and a worktree whose start command fails is rolled back. ([#67891](https://github.com/anomalyco/opencode/pull/67891), [#68108](https://github.com/anomalyco/opencode/pull/68108))
- OpenAI-compatible providers without a `baseURL` report a configuration error for image, embedding and decision models instead of sending your key to another host. ([#68174](https://github.com/anomalyco/opencode/pull/68174))
- The automation scheduler survives storage failures. ([#68145](https://github.com/anomalyco/opencode/pull/68145))
- A `.opencode` folder inside the global config directory (`~/.config/opencode/.opencode`) now loads. ([#68342](https://github.com/anomalyco/opencode/pull/68342))
- Code Mode `// @input:` blocks accept loose spacing and unquoted or double-quoted tags instead of running their text as code. ([#68369](https://github.com/anomalyco/opencode/pull/68369))
- SAP AI Core accepts both of its package names. Thanks @jerome-benoit. ([#67848](https://github.com/anomalyco/opencode/pull/67848))

### TUI

#### Improvements

- `opencode` and `opencode mini` accept `-p` as a short form of `--prompt`. ([#68021](https://github.com/anomalyco/opencode/pull/68021))
- `opencode api` streams responses as they arrive and stops cleanly when piped to `head`. ([#67856](https://github.com/anomalyco/opencode/pull/67856))
- Mermaid diagrams fit the width of the markdown they're in. ([#68268](https://github.com/anomalyco/opencode/pull/68268))
- Markdown math renders in replies: `$…$` and `\(…\)` inline, `$$…$$` and `\[…\]` as display math. Plugins can supply the inline renderer with `context.markdown.registerInlineMathRenderer`. ([#68341](https://github.com/anomalyco/opencode/pull/68341))

#### Bug fixes

- `@file#7` attaches only line 7. Use `@file#7-` for line 7 to the end of the file. ([#68332](https://github.com/anomalyco/opencode/pull/68332))
- Redo removes the prompt text undo restored, a single Esc no longer arms the next run to interrupt, and Windows paths pasted in WSL attach the file. ([#68098](https://github.com/anomalyco/opencode/pull/68098), [#68085](https://github.com/anomalyco/opencode/pull/68085), [#68005](https://github.com/anomalyco/opencode/pull/68005))
- `opencode serve --port` rejects out-of-range ports with a clear error. ([#67711](https://github.com/anomalyco/opencode/pull/67711))

### Desktop

#### Improvements

- The New question UI is now on by default: answer with a click, a number key or by typing, with Markdown questions and answers checked before sending. Thanks @Pablo-aps. ([#68047](https://github.com/anomalyco/opencode/pull/68047), [#67999](https://github.com/anomalyco/opencode/pull/67999), [#67989](https://github.com/anomalyco/opencode/pull/67989), [#68026](https://github.com/anomalyco/opencode/pull/68026))
- The model picker and provider settings show each OpenCode workspace provider under the name Console sends, in a flat list. ([#68180](https://github.com/anomalyco/opencode/pull/68180))
- Run an automation now from the automations list, edit the pairing address when pairing a device, and see when a response was sent by hovering its duration. ([#68034](https://github.com/anomalyco/opencode/pull/68034), [#67733](https://github.com/anomalyco/opencode/pull/67733), [#67995](https://github.com/anomalyco/opencode/pull/67995))
- Added a setting to turn off automatic update checks, and turned on smooth scrolling by default on Linux. ([#68277](https://github.com/anomalyco/opencode/pull/68277), [#68148](https://github.com/anomalyco/opencode/pull/68148))
- Screen readers can use composer suggestions. ([#67958](https://github.com/anomalyco/opencode/pull/67958))
- Corrected Korean translations and unified their terms. Thanks @hyungraekim-bagelcode. ([#67274](https://github.com/anomalyco/opencode/pull/67274))

#### Bug fixes

- Signing in to OpenCode no longer waits 10 seconds or says models are still loading. ([#68180](https://github.com/anomalyco/opencode/pull/68180), [#68183](https://github.com/anomalyco/opencode/pull/68183))
- On Windows, a staged update is no longer unpacked on every start, and delta updates download correctly. ([#68288](https://github.com/anomalyco/opencode/pull/68288), [#68276](https://github.com/anomalyco/opencode/pull/68276))
- Long permission lists scroll, and a new permission request no longer replaces the one on screen. ([#68043](https://github.com/anomalyco/opencode/pull/68043), [#68250](https://github.com/anomalyco/opencode/pull/68250), [#68139](https://github.com/anomalyco/opencode/pull/68139))
- Rich text copied from Office apps pastes as text, the vertical tabs sidebar remembers its width, and the Inbox no longer loads archived sessions. ([#68197](https://github.com/anomalyco/opencode/pull/68197), [#68275](https://github.com/anomalyco/opencode/pull/68275), [#68171](https://github.com/anomalyco/opencode/pull/68171))
- Catalog reads retry after a timeout, a session whose creation failed is cleaned up, and cron descriptions stay correct for partial-hour minute lists. ([#68102](https://github.com/anomalyco/opencode/pull/68102), [#68093](https://github.com/anomalyco/opencode/pull/68093), [#68052](https://github.com/anomalyco/opencode/pull/68052))

### SDK

#### Improvements

- Server plugins can list, create, read, answer and cancel session forms through `session.form`. ([#67863](https://github.com/anomalyco/opencode/pull/67863))
- Experimental: run a timer automation now with `client.experimental.automation.run`, and filter the blob list by mime type with `mime`. ([#68034](https://github.com/anomalyco/opencode/pull/68034), [#68315](https://github.com/anomalyco/opencode/pull/68315))
- Experimental push callbacks accept any https relay. The SDK's `experimental.push.relays` option and `OPENCODE_EXPERIMENTAL_PUSH_RELAYS` were removed. ([#68153](https://github.com/anomalyco/opencode/pull/68153))

#### Bug fixes

- A duplicate permission request ID returns 409 Conflict instead of 500, and importing a session with existing message IDs returns 409. ([#68073](https://github.com/anomalyco/opencode/pull/68073), [#68074](https://github.com/anomalyco/opencode/pull/68074))
- The client reports server startup failures even when a child process keeps stderr open. ([#68281](https://github.com/anomalyco/opencode/pull/68281))

## v2.4.6（2026-12-08）

发布页：https://github.com/anomalyco/opencode/releases/tag/v2.4.6

### Highlights

- **Audio and video file reading**: Read supported audio and video files directly with the `read` tool on Gemini native APIs (`generate-content` and `interactions`), with dedicated rolling media budgets and compaction size estimates. ([#68384](https://github.com/anomalyco/opencode/pull/68384), [#68388](https://github.com/anomalyco/opencode/pull/68388))
- **Automatic media and payload recovery**: Sessions recover automatically when a provider rejects too many attachments or an oversized request body by trimming older inline media before falling back to compaction, and password-protected PDFs are caught before send. ([#68824](https://github.com/anomalyco/opencode/pull/68824), [#68911](https://github.com/anomalyco/opencode/pull/68911))
- **Inline attachment mentions in Desktop**: Pasting an image in the composer inserts an `@filename` pill at the cursor, typing `@` lists current attachments with thumbnails, and `Alt+Click` on an attachment inserts a mention. ([#68157](https://github.com/anomalyco/opencode/pull/68157))
- **Managed policy to disable remote access**: Enterprise admins can deny `experimental.server.pair` (`*`) to block pairing links, paired sessions, non-loopback requests, and remote tunnel startup while keeping local access working. ([#68919](https://github.com/anomalyco/opencode/pull/68919))

### Core

#### Improvements

- Detect and read 15 supported audio and video formats inline on Gemini native routes (`generate-content` and `interactions`), with rolling budgets (60 MiB / 4 clips down to 30 MiB / 2 clips) and size-based compaction token estimates. ([#68384](https://github.com/anomalyco/opencode/pull/68384), [#68388](https://github.com/anomalyco/opencode/pull/68388), [#68645](https://github.com/anomalyco/opencode/pull/68645))
- Add `experimental.server.pair` managed policy action to turn off server pairing, paired sessions, non-loopback HTTP requests, and remote tunnel startup. ([#68919](https://github.com/anomalyco/opencode/pull/68919))
- Add the `classify` Code Mode tool when decision models are available, add `"decision"` to `opencode.models`, and enable `opencode.session.interrupt` without `full_codemode`. ([#68644](https://github.com/anomalyco/opencode/pull/68644), [#68976](https://github.com/anomalyco/opencode/pull/68976))
- Upgrade the Code Mode JavaScript engine (`psychoscript`) from `0.11.0` to `0.15.0` and prepend a notice when `agent()` leaves a session's Code Mode guide. ([#68975](https://github.com/anomalyco/opencode/pull/68975), [#68959](https://github.com/anomalyco/opencode/pull/68959), [#68998](https://github.com/anomalyco/opencode/pull/68998))
- Allow subagent prompt automations to set a target `model` (`providerID/modelID[#variant]`) and report live `running` status for active shell and code automation runs. ([#68503](https://github.com/anomalyco/opencode/pull/68503), [#68521](https://github.com/anomalyco/opencode/pull/68521))
- Infer `http://` for loopback and `https://` for remote bare `--server` hosts, rejecting non-`http(s)` schemes at parse time. ([#68410](https://github.com/anomalyco/opencode/pull/68410))
- Forward session goal changes to ACP clients via `session_info_update` metadata (`opencode/goal`). ([#68394](https://github.com/anomalyco/opencode/pull/68394))
- Support `NPM_CONFIG_REGISTRY` and `npm_config_registry` with connect timeouts in the install script. ([#68993](https://github.com/anomalyco/opencode/pull/68993))
- Sign bundled Windows `rg.exe` and `opencode-pty.exe` helpers during release builds and bump `@opentunnel/client` to `0.6.2`. ([#68760](https://github.com/anomalyco/opencode/pull/68760), [#68853](https://github.com/anomalyco/opencode/pull/68853))
- Bundle `models.dev` catalogs (`anthropic`, `openai`, `opencode`) in `@opencode/ai`, cache version-fenced compiled gzipped snapshots in KV, and refresh the bundled catalog snapshot. ([#68242](https://github.com/anomalyco/opencode/pull/68242), [#68631](https://github.com/anomalyco/opencode/pull/68631), [#68583](https://github.com/anomalyco/opencode/pull/68583))
- Read `GEMINI_API_KEY` and `GOOGLE_API_KEY` fallbacks for the Google provider in `@opencode/ai`. ([#68544](https://github.com/anomalyco/opencode/pull/68544))
- Extend `@mention` attachment labeling and deduplication to PDF, audio, and video prompt attachments. ([#68157](https://github.com/anomalyco/opencode/pull/68157))
- Speed up startup and hot paths across session search, message projection, MCP lazy-loading, `edit`, `html-markdown`, streaming video uploads, and push notifications. ([#68629](https://github.com/anomalyco/opencode/pull/68629), [#68632](https://github.com/anomalyco/opencode/pull/68632), [#68633](https://github.com/anomalyco/opencode/pull/68633), [#68637](https://github.com/anomalyco/opencode/pull/68637), [#68810](https://github.com/anomalyco/opencode/pull/68810))
- Clarify parallel tool-call independence and multi-step Code Mode scripting in system prompts. ([#68947](https://github.com/anomalyco/opencode/pull/68947), [#68950](https://github.com/anomalyco/opencode/pull/68950))
- Remove the experimental `model_speeds` flag, `/speed` and `/fast` commands, and speed selector. ([#68766](https://github.com/anomalyco/opencode/pull/68766))

#### Bug fixes

- Recover sessions automatically from provider media-count (`media-limit`) and payload-too-large rejections by learning route or session bounds with cache-preserving headroom and falling back to compaction when no media remains. ([#68824](https://github.com/anomalyco/opencode/pull/68824))
- Replace password-protected PDFs with an error notice before sending them to providers so stored files do not fail subsequent turns, ignoring non-array `/ID` entries after the trailer. ([#68911](https://github.com/anomalyco/opencode/pull/68911), [#69022](https://github.com/anomalyco/opencode/pull/69022))
- Sniff image magic bytes and validate inline base64 on tool outputs and outbound model requests to repair mislabeled image MIME types and reject empty, malformed, or non-image payloads. ([#69008](https://github.com/anomalyco/opencode/pull/69008))
- Classify OpenCode Go 403 subscription refusals (paused, lapsed, ended) as `provider.go-access` instead of credential errors so ACP editors stop asking users to log in again and prompts are restored to the composer. ([#68522](https://github.com/anomalyco/opencode/pull/68522))
- Replay OpenAI Responses `function_call` and `custom_tool_call` items with `status: "completed"` and preserve continuation chains when `max_output_tokens` changes value. ([#68992](https://github.com/anomalyco/opencode/pull/68992), [#68610](https://github.com/anomalyco/opencode/pull/68610))
- Keep enabled `@ai-sdk/*` providers' own environment and settings instead of forcing keyless mode when no stored credential exists. ([#68585](https://github.com/anomalyco/opencode/pull/68585))
- Arm workspace `keepWarm` alarms reliably, retry failed idle-scheduling callbacks, fence `saveBinding` by generation, and send EOF on remote stdin stream errors. ([#68809](https://github.com/anomalyco/opencode/pull/68809), [#68812](https://github.com/anomalyco/opencode/pull/68812))
- Strip MIME parameters from MCP file results and classify stored media by bare MIME type. ([#68361](https://github.com/anomalyco/opencode/pull/68361), [#68390](https://github.com/anomalyco/opencode/pull/68390))
- Connect to Dropbox MCP without the `?codemode` query parameter to avoid 429 rate limits. ([#68582](https://github.com/anomalyco/opencode/pull/68582))
- Start a fresh session drain when a resume arrives while the previous execution is finishing cleanup. ([#68568](https://github.com/anomalyco/opencode/pull/68568))
- Stamp compaction-hook native windows with the session's model instead of the compaction agent's model. ([#68836](https://github.com/anomalyco/opencode/pull/68836))
- Strip `OSC7577_TOKEN` from child process environments at CLI startup. ([#68676](https://github.com/anomalyco/opencode/pull/68676))
- Re-check video generation job status inside polling ticks and record cancellation before stopping active pollers. ([#68762](https://github.com/anomalyco/opencode/pull/68762))
- Return a clear error when a code automation's return value exceeds the output byte limit. ([#68973](https://github.com/anomalyco/opencode/pull/68973))
- Emit newly shown existing tools in Code Mode catalog updates. ([#68677](https://github.com/anomalyco/opencode/pull/68677))
- Isolate `edit` return diffs from permission-hook metadata mutations and tolerate omitted metadata fields in Firecrawl and Parallel websearch responses. ([#68633](https://github.com/anomalyco/opencode/pull/68633), [#68638](https://github.com/anomalyco/opencode/pull/68638))
- Retry Windows lock directory creation on transient `EPERM` during directory deletion, and harden local staged writes and `spawnToFile` redirection. ([#68770](https://github.com/anomalyco/opencode/pull/68770), [#68363](https://github.com/anomalyco/opencode/pull/68363))
- Send an empty `description` for decision choice options that omit one, and tighten audio/video magic-byte checks to avoid UTF-16LE BOM false positives. ([#68743](https://github.com/anomalyco/opencode/pull/68743), [#68384](https://github.com/anomalyco/opencode/pull/68384))

### TUI

#### Improvements

- Show OpenCode Go 5-hour, weekly, and monthly allowance windows in `/usage`. ([#68413](https://github.com/anomalyco/opencode/pull/68413))
- List each slash command once in autocomplete while still matching and showing aliases when searched. ([#68880](https://github.com/anomalyco/opencode/pull/68880))
- Add `prompt.hints` setting (`Input -> Shortcut hints`) to hide shortcut hints below the prompt. ([#68395](https://github.com/anomalyco/opencode/pull/68395))

#### Bug fixes

- Unmount off-screen transcript rows on terminal resize when scrolled away from the bottom to keep resizing fast. ([#68416](https://github.com/anomalyco/opencode/pull/68416))
- Serialize and atomically write prompt history and stash files. ([#63056](https://github.com/anomalyco/opencode/pull/63056))

### Desktop

#### Improvements

- Support `@`-mentioning attached prompt images and files, auto-inserting mentions on image paste and on `Alt+Click` of attachment tiles. ([#68157](https://github.com/anomalyco/opencode/pull/68157))
- Replace the empty side-panel New tab view with a flat launcher stack and contextual `+` dropdown menu, moving Browser into the launcher menu (and removing the recently closed side tabs view). ([#68593](https://github.com/anomalyco/opencode/pull/68593))
- Show OpenCode Go usage on the connected provider row in Settings and add the `/usage` slash command. ([#68413](https://github.com/anomalyco/opencode/pull/68413))
- Display subagent provider logos with model and effort tooltips in the session activity pill, and prevent tooltips from flashing while scrolling under a stationary pointer. ([#68460](https://github.com/anomalyco/opencode/pull/68460))
- Step through an agent reply's images with the left and right arrow keys in image preview. ([#68452](https://github.com/anomalyco/opencode/pull/68452))
- Show live running status and poll every second after clicking "Run now" on a shell or code automation. ([#68521](https://github.com/anomalyco/opencode/pull/68521))
- Pop Settings into a separate window with `mod+shift+,` instead of the header icon button. ([#67970](https://github.com/anomalyco/opencode/pull/67970))
- Allow clicking the question dock header to fold or unfold it, with animated height transitions when switching questions. ([#68559](https://github.com/anomalyco/opencode/pull/68559))

#### Bug fixes

- Cache custom theme background colors in `localStorage` so startup avoids flashing the default background. ([#68561](https://github.com/anomalyco/opencode/pull/68561))
- Preserve `#`, `?`, `%XX`, and `\` in remote machine file paths and clean up stream ticket expiry timers on disposal. ([#68381](https://github.com/anomalyco/opencode/pull/68381))

### SDK

#### Improvements

- Add `@opencode/sdk/environment` and `@opencode/sdk/environment/effect` subpaths for custom `WorkspaceProvider`, `EnvironmentDriver`, and `WorkerTransport` integrations, and promote `Environment`, `Workspace`, and `Tool.RegistrationError` into `@opencode/schema`. ([#68443](https://github.com/anomalyco/opencode/pull/68443), [#68435](https://github.com/anomalyco/opencode/pull/68435))
- Add `reconnectDelay` option to `createClientConnection` in `@opencode/client/solid`. ([#68428](https://github.com/anomalyco/opencode/pull/68428))

#### Bug fixes

- Filter RPC event subscriptions by event type upstream inside the shared event hub so unrelated events do not fill subscriber queues. ([#68027](https://github.com/anomalyco/opencode/pull/68027))
- Cancel late-resolving response bodies when an embedded `OwnedFetch` request aborts early, and raise the minimum PTY handoff request timeout to 3 seconds. ([#68813](https://github.com/anomalyco/opencode/pull/68813), [#68168](https://github.com/anomalyco/opencode/pull/68168))

### Extensions

#### Bug fixes

- Preserve rejected Promise errors from plugin OAuth `authorize` and `refresh` handlers instead of converting them into defects. ([#68827](https://github.com/anomalyco/opencode/pull/68827))
- Keep `providerMetadata` compatibility alongside `native` on plugin session hook messages. ([#68531](https://github.com/anomalyco/opencode/pull/68531))

## v2.5.0（2026-12-09）

发布页：https://github.com/anomalyco/opencode/releases/tag/v2.5.0

### Highlights

- **One connection per remote MCP server**: Remote MCP servers now share one connection across all your open directories instead of opening one per directory, which with many directories open added up to hundreds of connections. Set `pool: false` on a server to opt out. ([#68977](https://github.com/anomalyco/opencode/pull/68977))
- **Copilot Auto tiers**: Copilot Auto adds Efficiency, Balance and Intelligence variants, and models load for `COPILOT_GITHUB_TOKEN` connections. ([#63093](https://github.com/anomalyco/opencode/pull/63093), [#69152](https://github.com/anomalyco/opencode/pull/69152))
- **Home search across the server**: Desktop Home search finds sessions by title across the whole server, not only the recent ones. ([#68892](https://github.com/anomalyco/opencode/pull/68892), [#69099](https://github.com/anomalyco/opencode/pull/69099))

### Upgrade notes

- **`plugin.use` policy is stricter.** It now checks what npm actually installs, so a Git or URL plugin needs an allow rule for its exact source (`github:acme/plugin`, `git+https://…`): wildcards such as `allow acme-*` no longer match Git or URL sources, and under `deny *` they're blocked. Aliases are checked as the real package (`x@npm:pkg` as `pkg`), and a spec npm can't parse is blocked whenever any `plugin.use` deny exists. ([#69172](https://github.com/anomalyco/opencode/pull/69172))

### Core

#### Improvements

- Add Copilot Auto tier variants and stop advertising PDF input for Gemini on Copilot chat completions. ([#63093](https://github.com/anomalyco/opencode/pull/63093), [#69148](https://github.com/anomalyco/opencode/pull/69148))
- Pool remote MCP servers that use the 2026-07-28 protocol across directories with the same config. Set `pool: false` on a server to keep one connection per directory. ([#68977](https://github.com/anomalyco/opencode/pull/68977))
- Match non-ASCII words in Code Mode tool search, honor `redirect: "manual"` and `"error"` in Code Mode `fetch`, and shorten the `execute` description to fit under 2048 characters. ([#69020](https://github.com/anomalyco/opencode/pull/69020), [#69042](https://github.com/anomalyco/opencode/pull/69042), [#69169](https://github.com/anomalyco/opencode/pull/69169))

#### Bug fixes

- Load the Copilot model list for `COPILOT_GITHUB_TOKEN` connections. ([#69152](https://github.com/anomalyco/opencode/pull/69152))
- Resolve managed config from the machine instead of the launch environment: Windows `ProgramData` on the system drive, and the macOS account name from the OS. ([#69132](https://github.com/anomalyco/opencode/pull/69132), [#69173](https://github.com/anomalyco/opencode/pull/69173))
- Check `plugin.use` policy against what npm actually installs, including aliases, `..` paths and Git sources. ([#69172](https://github.com/anomalyco/opencode/pull/69172))
- Start forks and reverts from the instruction state at their boundary, so a revert keeps its prompt cache. ([#69000](https://github.com/anomalyco/opencode/pull/69000))
- Drop `temperature`, `top_p` and `top_k` for models that reject them, sign Bedrock requests with the provider's region, and send empty assistant content on Workers AI tool calls. ([#69016](https://github.com/anomalyco/opencode/pull/69016), [#69242](https://github.com/anomalyco/opencode/pull/69242), [#69017](https://github.com/anomalyco/opencode/pull/69017))
- Treat Copilot's `user_request_timeout` as a request that is too large, so compaction shrinks it instead of retrying. ([#69149](https://github.com/anomalyco/opencode/pull/69149))
- Report failed, cancelled and expired video jobs as clear failures, and read Google's `queued`, `idle`, `requires_action` and `budget_exceeded` video statuses. ([#69276](https://github.com/anomalyco/opencode/pull/69276), [#69300](https://github.com/anomalyco/opencode/pull/69300))

### TUI

#### Improvements

- In the media viewer, `←`/`→` move between items and `⇧` plus the arrows seek 5 seconds or pan a zoomed image. Other app keys stay off while the viewer is open. ([#69107](https://github.com/anomalyco/opencode/pull/69107), [#69212](https://github.com/anomalyco/opencode/pull/69212))
- Show where `artifact_publish` publishes in its permission prompt. ([#69153](https://github.com/anomalyco/opencode/pull/69153))

#### Bug fixes

- Save pasted images in prompt history to disk instead of inline. ([#69123](https://github.com/anomalyco/opencode/pull/69123), [#69213](https://github.com/anomalyco/opencode/pull/69213))

### Desktop

#### Improvements

- Search sessions by title across the whole server from Home. ([#68892](https://github.com/anomalyco/opencode/pull/68892), [#69099](https://github.com/anomalyco/opencode/pull/69099))
- Close a project from Settings → Workspaces. Closing a project there or from Home also closes its tabs. ([#69108](https://github.com/anomalyco/opencode/pull/69108), [#69113](https://github.com/anomalyco/opencode/pull/69113))

#### Bug fixes

- Keep Home search from clearing while server results load. ([#69099](https://github.com/anomalyco/opencode/pull/69099))
- Show the touch composer's action bar only while writing, with Stop always reachable. ([#69175](https://github.com/anomalyco/opencode/pull/69175))
- Leave Settings for another open tab or Home when the tab you came from was closed. ([#69108](https://github.com/anomalyco/opencode/pull/69108))

### SDK

#### Improvements

- Paired sessions stay signed in until the server password changes. ([#69039](https://github.com/anomalyco/opencode/pull/69039))
- Add the experimental `experimental.mcp.app.resource` and `experimental.mcp.app.call` endpoints, off unless `mcp_apps` is on. ([#68890](https://github.com/anomalyco/opencode/pull/68890))

### Extensions

#### Bug fixes

- Make artifact provider retries safer: Vercel no longer decrypts env values to resume, and Cloudflare rejects bindings that map to the same resource name. ([#69154](https://github.com/anomalyco/opencode/pull/69154))

## v2.5.1（2026-12-09）

发布页：https://github.com/anomalyco/opencode/releases/tag/v2.5.1

### Highlights

- **Faster desktop tab strip**: The titlebar tab strip no longer does work per tab for every other tab, so windows with many open tabs stay responsive. ([#69411](https://github.com/anomalyco/opencode/pull/69411))
- **Model picker follows other clients**: The composer's model and agent pickers update when another client changes the session's model or agent. ([#69482](https://github.com/anomalyco/opencode/pull/69482))

### Core

#### Improvements

- Report Claude Agent plan limits as quota errors with their reset time instead of retrying them. ([#69369](https://github.com/anomalyco/opencode/pull/69369))
- Keep MCP Apps `ui://` resources out of the model's resource list. ([#69443](https://github.com/anomalyco/opencode/pull/69443))

#### Bug fixes

- Finish OpenAI structured refusals as a content-filter result, so a refused step shows "Provider blocked the response" instead of ending as normal text. ([#69281](https://github.com/anomalyco/opencode/pull/69281))
- Record interrupted Code Mode sub-calls separately from errors, and repair top-level calls against Code Mode's input schema. ([#68000](https://github.com/anomalyco/opencode/pull/68000), [#69414](https://github.com/anomalyco/opencode/pull/69414))
- Retry the blob hash migration on the next start after a temporary file read error instead of dropping the file. ([#69195](https://github.com/anomalyco/opencode/pull/69195))
- Only send a string `provider` setting to OpenAI-compatible hosts. ([#69248](https://github.com/anomalyco/opencode/pull/69248))
- Fail cleanly on Windows when a `.cmd` or `.bat` command gets an argument with a line break (cross-spawn 7.1.2). ([#68515](https://github.com/anomalyco/opencode/pull/68515))

### TUI

#### Bug fixes

- Cut reverts at the reverted message's place, so queued and steered prompts after it stay correct. ([#68219](https://github.com/anomalyco/opencode/pull/68219))

### Desktop

#### Bug fixes

- Cut reverts at the reverted message's place, so queued and steered prompts after it stay correct. ([#68219](https://github.com/anomalyco/opencode/pull/68219))
