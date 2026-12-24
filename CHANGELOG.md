# Changelog

## 1.3.6 — 2026-12-24

### Fixed

- Sync now preserves provider and model `compat` options supported by DSH `0.3.0-rc.4`, including OpenAI prompt caching, Chat Completions tool history, Anthropic message threads and mid-conversation changes, and Google strict mode. Each protocol still filters out unsupported options.
- The optional npm peer ranges now accept DSH `0.3.0-rc.4` and Schemastery `3.20.1` while retaining the previous ranges.

## 1.3.5 — 2026-12-03

### Changed

- **Direct DC AI Gateway model metadata** — reads `modalities`, `supported_endpoints`, `supports_thinking`, `max_output_tokens`, `context_length`, `owned_by`, and `displayName` directly from the DC AI Gateway `/models` listing.
- **Removed `models.dev` dependency** — dropped external `https://models.dev/api.json` fetching/caching, the `useModelsDev` config option, and the settings UI checkbox.

## 1.3.4 — 2026-11-24

### Fixed

- **Every settings route answered a bodyless `400` on DeepSeek Harness
  0.2.3.** Saving a key, `Test`, `Sync`, the quota/billing dashboard and the
  update check all failed with a bare `HTTP 400` and no explanation. The
  gateway, the API key and the plugin's own config were never at fault.

  `connection.admit()` delegates to `this.authentication.authenticate(...)`.
  Cordis resolves service members through an inject-checked proxy, so calling
  `admit()` from a context that injected only `connection` throws:

  ```
  cannot get property "connection.authentication" without inject
  ```

  The exception escaped the route handler, and the Host web server answers any
  escaped handler exception with `res.writeHead(400); res.end()` — no body, no
  content type. The page's `apiCall` only sees a non-JSON body, so it reports a
  meaningless `HTTP 400`.

  The route scope now injects `connection.authentication` alongside
  `connection`, which is what makes the fence callable at all. The Host's own
  authentication plugin declares both for the same reason.

- **The fence is handed `ConnectionTrustRequest` facts, not the raw request.**
  DSH 0.2.3's `admit` reads `{ headers, method, url, socket }` with an
  **absolute** `url`. It is not an `IncomingMessage`, whose `.url` is a bare
  path. The facts are now built the way the Host's own `webserver/authorize`
  listener and `dsh-market`'s `admissionFacts()` build them, so these routes are
  admitted exactly like a first-party route.

- **A throwing fence can no longer produce that bodyless `400`.** The whole
  admission step is guarded: an exception is logged and answered as a JSON
  `403 FORBIDDEN` instead of escaping. A fence that throws has admitted
  nothing, so failing closed is both the safe and the legible outcome — the
  page shows a real reason rather than a meaningless status code. This guard is
  what turned the inject bug above from an opaque `400` into a diagnosable
  `403` during the fix.

- **`requestRejection` is kept as the pre-0.2.3 fallback.** Older Hosts still
  expose only that spelling, and it takes the raw request; the plugin picks
  whichever entry point the running Connection service actually provides.

### Verified

- Reproduced against a running `0.2.3-alpha.2` Host with a valid signed session
  cookie minted from the profile's own credential secret: all six routes
  returned `400` with a 0-byte body and no `content-type`, while
  `dsh-market`'s routes returned `200` under the same cookie — confirming the
  fault was in this plugin's admission call, not in the Host's fence.
- After the fix, against the same Host: `/state`, `/billing` and `/update`
  answer `200` with JSON (`lastLive: true`, 26 models, `lastError: null`);
  `POST /test` answers `200` with `{"ok":true,"modelsCount":33}`;
  `POST /config` and `POST /sync` answer `200`; the POST-only routes answer
  `405` to a `GET` as designed; and the fence still refuses an
  unauthenticated request with `401` and a cross-site origin with `403`.

## 1.3.3 — 2026-11-19

### Added

- **`gemini-4-neon` now offers `xhigh`, like `gemini-4-hydrogen`.** The
  per-model Gemini table listed neon nowhere, so the id fell back to the common
  three levels and the deepest level the model supports could not be selected.
  Neon is in the same Gemini 4 generation as hydrogen and documents the same
  four levels.

  Taken from Google's own reference rather than from the gateway —
  <https://aistudio.google.com/docs/thinking>, "Controlling thinking" →
  "Levels Supported":

  | Model | Default thinking | Levels supported |
  | --- | --- | --- |
  | `gemini-4-neon` | On (`high`) | `low`, `medium`, `high`, **`xhigh`** |
  | `gemini-4-hydrogen` | On (`high`) | `low`, `medium`, `high`, **`xhigh`** |
  | `gemini-4-argon` | On (`medium`) | `low`, `medium`, `high` |
  | `gemini-4-carbon` | On (`medium`) | `low`, `medium`, `high` |

  The same page's prose says it outright: `xhigh` is "supported on
  `gemini-4-neon` and `gemini-4-hydrogen`", and `minimal` "not supported on
  Gemini 4 models or `gemini-3.8-flash`". So neon has exactly hydrogen's ladder
  — four levels, no `minimal`, no `max` — and argon/carbon keep three.

  As with hydrogen, `xhigh` is dropped from neon's ladder on
  `google-generative-ai` (pi-ai and `@google/genai` have no spelling for it) and
  kept on the OpenAI and Anthropic wires, where effort is a request field.

- **Every Gemini row now matches that documented table.** Two documented models
  were missing and silently fell back to `low`/`medium`/`high`:
  `gemini-3.1-flash-lite` and `gemini-robotics-er-2-preview` both document
  `minimal`, which the fallback hid. They are declared now, so a gateway that
  serves either model gets the right ladder — with `minimal` where the docs put
  it, and no `minimal` on Gemini 4 or `gemini-3.8-flash`, where the docs say it
  is unsupported.

- **The bundled offline snapshot carries `gemini-4-neon`** with its four-level
  ladder, so the model is selectable — at the right depth — before the API key
  is configured or while the gateway is unreachable. It also carries the
  corrected Claude 4.6 and GLM-5.3 ladders below, so the offline catalog never
  advertises a level the live one would not. The rest of the snapshot was left
  as it was; it predates the gateway's current model set, and
  `npm run snapshot` regenerates it whole.

### Fixed

- **GLM-5.3 offered an `off` that Z.AI rejects, and hid a `low` it supports.**
  Z.AI's Deep Thinking page documents exactly `max`/`high`/`low` for GLM-5.3 and
  GLM-5.3-FLASH — "any other input will result in an error" — and states those
  two models "no longer support disabling thinking", so `thinking.type:
  "disabled"` is itself an error. The old `none`/`high`/`max` ladder therefore
  advertised a level that failed and omitted `low`, which works. Both gateway
  GLM models now read `low`/`high`/`max`, and the GLM family default follows
  them (GLM-5.2's wider vocabulary maps onto these anyway: `medium`→`high`,
  `xhigh`→`max`).

- **Claude Opus 4.6 and Sonnet 4.6 offered `xhigh`, which Anthropic does not
  give them.** The effort page lists `xhigh` only for Opus 4.7 and later, Sonnet
  5 and 5.5, and Haiku 5.5, and says outright: "Not every model that supports
  `max` supports `xhigh`." The 4.6 per-model guidance lists medium/low/high/max
  and no `xhigh`. Both now read `low`/`medium`/`high`/`max`; Haiku 5.5 keeps all
  five, which its own guidance confirms.

- **`grok-4.5` would have offered `xhigh`, which it silently ignores.** xAI:
  "`xhigh` is available on `grok-4.6` and later. On models that do not support
  it, such as `grok-4.5`, requests with `xhigh` are treated as `high`." Offering
  it would report a depth the request never sends. Grok 4.6 and 4.7 keep four
  levels.

  These are the first entries in `MODEL_EFFORT_OVERRIDES`, a small exception
  table next to `GEMINI_LEVELS`: a family row is a vendor's current-generation
  vocabulary, and a model whose own page narrows it gets its own ladder.

### Verified

- Re-read every family's own reference rather than the gateway: DeepSeek
  (`none`/`low`/`high`/`max`), OpenAI (model-dependent; GPT-6 rejects `none`,
  GPT-6.1 Sol also rejects `minimal`), Gemini (per-model table), Anthropic (five
  levels, `xhigh` gated), xAI (four levels, `xhigh` from 4.6), Z.AI (three
  levels on 5.3), Alibaba (toggle only). All now match, and the README carries
  both the family rows and the per-model exceptions.

- `npm test` at 54 passing tests, including new assertions for the Claude 4.6
  and Grok 4.5 ladders and for GLM's three levels with no `off`.

### Docs

- **The upgrade command in the README did not upgrade anything.** It said to
  re-run `dsh plugin --profile web add github:dabeecao/dsh-dc-ai-api`, but pnpm
  records the *commit* a git dependency resolved to: the specifier is unchanged,
  so it reuses the lockfile entry and reinstalls the old commit. Applying this
  release to a profile that already had 1.3.2 reproduced exactly that — it
  reported success and left 1.3.2 in place. The README now says to add the
  release tag (`…#v1.3.3`), which changes the specifier and forces
  re-resolution, and notes that a ladder-only release still needs a restart,
  because the ladder comes from the plugin's code at sync time.

## 1.3.2 — 2026-11-14

### Fixed

- **The docs described the pre-1.3.1 thinking-vocabulary rule.** Two places in
  `README.md` and one in the 1.3.0 changelog entry still said Gemini's protocol
  makes `xhigh` and `max` "collapse onto `high`". That was true of 1.3.0, which
  relabelled an unsendable level; 1.3.1 changed the behaviour to *drop* it
  whenever a neighbouring level already covers the same Google level, so the
  picker offers exactly what the selected protocol can send. The prose now
  matches the code, and the README spells out the remaining clamp case (a
  ladder made only of `max`) and why the outcome is order-independent.

  No behaviour changed in this release — only the description of it. Existing
  profiles need no action.

### Verified

- `npm run check` unchanged at 53 passing tests; every Markdown table in
  `README.md` checked for consistent column counts.

## 1.3.1 — 2026-11-13

### Fixed

- **`gemini-4-hydrogen` was missing its `xhigh` thinking level.** The per-model
  Gemini table listed argon, which documents `low`/`medium`/`high`, but not
  hydrogen — released later, and the one Gemini 4 model with a fourth level.
  An unlisted id fell back to the common three, so the deepest level hydrogen
  offers could not be selected on any protocol.

  The gateway was measured to confirm the siblings really do not have it, and
  that hydrogen really does:

  | Model | `minimal` | `low` | `medium` | `high` | `xhigh` |
  | --- | --- | --- | --- | --- | --- |
  | `gemini-4-argon` | ✗ 502 | ✓ | ✓ | ✓ | ✗ 502 |
  | `gemini-4-hydrogen` | ✗ 502 | ✓ | ✓ | ✓ | ✓ |
  | `gemini-4-carbon` | ✗ 502 | ✓ | ✓ | ✓ | ✗ 502 |

  An unsupported `thinkingLevel` comes back as `502 — all active upstream
  providers failed`, which reads like an outage rather than a bad request, so
  offering `xhigh` on argon or carbon would make a healthy model look broken.
  Hydrogen's ladder is therefore declared explicitly, and the fallback for an
  unlisted Gemini id stays the universally accepted three.

### Changed

- **`xhigh` is dropped, not relabelled, when a wire format cannot spell it.**
  Google's protocol accepts only `minimal`/`low`/`medium`/`high` and pi-ai
  throws at request time on anything else, so a vendor level the endpoint has
  no spelling for is removed from that protocol's ladder — provided a
  neighbouring level already covers it. Hydrogen consequently advertises four
  levels on `openai-responses`, `openai-completions` and `anthropic-messages`,
  and three on `google-generative-ai`. Clamping to `high` remains only as the
  last resort, when dropping would leave a model with no reasoning at all.

  The choice is order-independent: `high` wins over `xhigh` because its name is
  the Google spelling, whichever one is declared first.

- Verified live that `xhigh` reaches hydrogen on the three wires that carry
  effort as a request field — `xhigh` produced 226 thinking tokens where `high`
  produced none on `/v1/responses`, and 147 on `/v1/chat/completions`.

## 1.3.0 — 2026-11-13

### Added

- **Anthropic Messages and Google Gemini wire protocols.** The route already
  offered the two OpenAI formats, but the gateway also serves each vendor's own
  API from the same host, and a model can behave differently depending on which
  one carries it. `api` now accepts `anthropic-messages` (`/v1/messages`,
  `x-api-key`) and `google-generative-ai`
  (`/v1beta/models/<id>:streamGenerateContent`, `x-goog-api-key`), and the
  settings page renders a card per protocol from the list the Host reports
  rather than hard-coding two.

  Four things had to become protocol-aware beyond the path:

  - **Endpoint root.** Each SDK appends its own version segment and they
    disagree. Anthropic's always adds `/v1`, so a `/v1` root would request
    `/v1/v1/messages`; Google's appends only `/models/<id>`, so `/v1beta`
  belongs in the root. `resolveRouteBaseURL()` derives the right form from the
  one address the user typed, and is idempotent so re-switching never stacks a
  prefix.
  - **Auth header.** `x-api-key` and `x-goog-api-key` replace the bearer token
  on their own endpoints, and Anthropic's listing also needs
  `anthropic-version`. The wrong header reads as a rejected credential rather
  than a wrong request.
  - **Listing shape.** Gemini identifies a model by `name: "models/<id>"` and
  never sets `id`, so reading the catalog through that endpoint would otherwise
  yield no usable ids at all.
  - **Thinking vocabulary.** Gemini accepts only
  `minimal`/`low`/`medium`/`high`, and pi-ai throws at request time on anything
  else. A vendor level with no Google spelling is dropped from that protocol's
  ladder rather than advertised and then failing; 1.3.1 refined this from
  relabelling to dropping, and explained why below.

- **Compat switches are filtered per protocol on write and on switch.** The
  host refuses a per-model `compat` field its protocol does not declare, so a
  block preserved from a previous protocol (a `chatTemplateKwargs` from
  Completions, say) would have turned "switch to Anthropic" into a failed
  settings write. Preserved blocks are now filtered against the target
  protocol, and `google-generative-ai` — which pi-ai gives no compat type —
  carries none.

### Changed

- **The connection test probes the selected protocol**, and reports the
  endpoint it used. A key valid on one native endpoint need not be valid on
  another, and the button's job is to answer "does *this* protocol reach the
  gateway".
- **`npm run snapshot` checks every protocol agrees** before writing. The
  snapshot describes models, not a protocol, so one listing is enough — but
  only if all four report the same set. A disagreement is now a warning naming
  the ids, instead of a catalog that silently omits models for one install.
- Bundled snapshot refreshed: 23 chat models from a 31-model gateway listing.

### Verified

- Unit tests cover the endpoint derivation (including idempotence), each native
  listing shape and auth header, the Gemini ladder clamping, and the per-protocol
  compat filter — 51 tests total.
- Live verification streamed one request through **all four protocols** for
  Claude, Gemini, GPT, DeepSeek, GLM and Grok at every level each ladder
  advertises. Every combination of protocol and model completed except the
  gateway's own translation gaps (DeepSeek and GLM on the Gemini wire format,
  and `max` on Claude through the OpenAI wires), which are upstream
  limitations rather than plugin ones.

## 1.2.8 — 2026-11-08

### Fixed

- **"No configurable plugin entry \"dc-ai-api\"" on every save.** Schemastery was
  resolved at runtime with `createRequire()` probing three anchors instead of
  being imported. That call runs while the profile is still composing, before
  module resolution for this plugin has settled, so it threw and the plugin
  exported no `Config` at all. An entry without `runtime.Config` is skipped by
  `settings.describe()`, which is why the page rendered and every write failed:
  the form itself never reached the settings service.

  It is now a plain `import '@deepseek-ai/schemastery'`, the form every
  first-party plugin uses, and the loader maps the bare specifier for us. Verified
  against a running profile: `runtime.Config` is present and the entry appears in
  `describe()` (27 namespaces instead of 26).

## 1.2.7 — 2026-11-08

### Fixed

- **Saving the settings form failed with "the dc-ai-api settings form is not
  available".** The write required `settings.describe()` to list this plugin's
  entry before it would write anything. `describe()` only reports entries that
  are active at the moment it is called, so a save issued while the profile was
  reloading — an HMR pass, or the window right after a reinstall — found no
  descriptor and refused with a generic message. The write now reads the
  revision on a best-effort basis and always calls `settings.update()`, which
  resolves the entry fresh at write time and reports precisely why a write is
  impossible (`No configurable plugin entry`, `has no volatile fields`, and so
  on) instead of a message that hid the cause.

## 1.2.6 — 2026-11-08

### Added

- **An update check on the settings page.** DeepSeek Harness does not track this
  plugin's releases: the plugin manager only offers version listing and update
  for a third-party package installed from a registry under its own name, and
  this one is installed as `github:dabeecao/dsh-dc-ai-api`. The config tab now
  shows the running version and a **Check for updates** button that compares it
  with `package.json` on the default branch, then links to the releases page.
  The check reads `raw.githubusercontent.com` rather than the GitHub REST API:
  the API allows 60 unauthenticated requests an hour, which a settings page
  would exhaust, while the raw endpoint is a plain CDN file with a five-minute
  cache. The answer is cached for six hours, and a failed check reports nothing
  rather than an error state.

## 1.2.5 — 2026-11-08

### Changed

- **The address check was simplified back to a convenience guard.** The previous
  release grew it into an allowlist with a full IPv6 parser, NAT64/6to4/Teredo
  decoding and a documented DNS-rebinding gap. That was the wrong frame: the
  person who sets `baseURL` is the person who installed the plugin and owns the
  machine, so there is no trust boundary to defend — they are *allowed* to reach
  their own gateway, which is what `allowPrivateBaseURL` is for. The check now
  covers loopback, RFC 1918 and link-local literals (including IPv4-mapped IPv6)
  and stops there. User-visible behaviour is unchanged; roughly 60 lines, a
  parser and a dozen tests are gone.

- **`allowPrivateBaseURL` is now a switch on the settings page** instead of a
  config-file-only field. A user who self-hosts the gateway on localhost or a
  LAN address could previously only enable it by editing `cordis.patch.yml` or
  calling the route by hand — while the error message told them to enable it.
  The error now names the switch and where to find it.
- **`modelsDevURL` is no longer configurable.** Whether to consult models.dev is
  the `useModelsDev` switch; where it lives is not a user decision. The URL is a
  constant, and it never accepts a private target even when
  `allowPrivateBaseURL` is on: the catalog is a public resource, so the switch
  that exists to reach your own gateway must not widen a second SSRF path.
- The two switches are exposed on **Connection & API Key** and reported by
  `/state`, so the page reflects the stored configuration instead of assuming.

## 1.2.4 — 2026-11-07

### Security

- **The base-URL filter let IPv4-mapped IPv6 addresses through.** `isPrivateIPv6`
  only matched the dotted-quad spelling (`::ffff:127.0.0.1`), but the WHATWG URL
  parser canonicalizes that to `::ffff:7f00:1` before the value reaches the
  filter, so the check was dead code: `https://[::ffff:127.0.0.1]/`,
  `https://[::ffff:a9fe:a9fe]/` (cloud metadata) and the whole RFC 1918 range in
  that form were accepted without `allowPrivateBaseURL`. Both spellings are now
  decoded.
- **The address filter is now an allowlist.** The previous version enumerated
  forbidden ranges, so every review found another spelling that slipped through
  (`::ffff:7f00:1`, then `::7f00:1`, NAT64, 6to4, `fe8::1`, ...). An IP literal
  is now accepted only when it is globally routable: IPv4 outside every
  special-purpose block, IPv6 inside `2000::/3`. Anything unenumerated is
  refused by default, and IPv6 literals are decoded to their eight groups
  instead of being matched as text, so equivalent spellings cannot diverge.
- **Three more IPv6 forms carrying an IPv4 address were also accepted:** the
  deprecated IPv4-compatible spelling (`::127.0.0.1` → `::7f00:1`), the NAT64
  well-known prefix (`64:ff9b::7f00:1`, RFC 6052) and 6to4 (`2002:7f00:1::`,
  RFC 3056) all reach 127.0.0.1 and are now decoded to their IPv4 target and
  judged by the IPv4 policy.
- **Compressed IPv6 forms defeated the range checks.** `fe8::1` (the same
  address as `fe80::1`) slipped past a link-local regex that required four hex
  digits, and the same held for the `f[cd]`, `fe[c-f]` and `ff` prefixes. Those
  matchers now accept the compressed form, and documentation space
  (`2001:db8::/32`) and the discard-only prefix (`100::/64`) are refused too.
- **`modelsDevURL` bypassed the URL policy entirely.** `fetchModelsDev` called
  the bare `fetch()` while every other request went through `safeFetch`, so
  pointing the settings field at `http://169.254.169.254/…` made the plugin fetch
  it — an SSRF vector independent of `baseURL`, with no redirect revalidation.
  It now goes through the same policy and hop-by-hop redirect check.

### Fixed

- A `200` response carrying an HTML error page surfaced as
  `SyntaxError: Unexpected token '<'`. Responses are now parsed through a helper
  that reports which endpoint answered with a non-JSON body.
- An empty (but syntactically valid) models.dev payload — `{}` or `[]` — was
  cached for the full six-hour TTL and silently stripped every model of its
  capabilities. A payload with no provider models is now rejected, keeping the
  previous good copy.
- The refresh button reported "Refreshed" even when every request failed: both
  helpers swallowed their own errors, so `Promise.all` never rejected and the
  success notice was set unconditionally. Success is now driven by their real
  outcome, and a success notice never renders next to an error banner.
- A missing quota rendered as `0%` used and "reset in 0m" instead of "—",
  contradicting the module's own rule that no value is fabricated. An unknown
  percentage now draws an undetermined bar, and an unknown reset time shows "—".
- The source badge hard-coded "—"; it now uses the `status.never` string that
  was already translated in all three languages.
- The settings tablist lacked `aria-controls`/`aria-labelledby` and arrow-key
  navigation, which the ARIA Authoring Practices require for a tablist.

## 1.2.3 — 2026-11-07

### Fixed

- The settings page could report **"Last error: no API key resolved for
  DC_AI_API_KEY"** immediately after a key was successfully saved and accepted
  by the gateway. Two independent causes:
  - a missing key was recorded as a *sync error*, so the keyless startup sync
    that runs before the key is picked up raised a red banner that contradicted
    the "online" badge and the setup gate. A missing key is now a state
    (`reason: 'no-key'`), never an error, and `getState()` never reports an
    error recorded while no key resolved;
  - `POST /dc-ai-api/sync` overwrote the state's `lastError` with `null`
    whenever the sync returned without an `error` field — which is every
    successful sync that had nothing to write. A genuine snapshot-fallback
    error was therefore erased on the second sync, and the banner flickered.
    The route now only adds an error for a sync that failed outright.
- Saving a key waited for the credential store to read the value back before
  the settings reload could start a sync, so the reload no longer races the
  write and sees an empty store.
- A no-op sync (signature already matching) now records the catalog outcome
  instead of leaving the previous sync's error in place.

## 1.2.2 — 2026-11-02

### Added

- First-run setup gate: until an API key is configured, the settings page
  shows one focused connect card (localized en/zh/vi) instead of a dashboard
  of offline data.
- Submitted API keys are verified against the gateway before anything is
  stored, and the write is refused unless the gateway accepts the key: an
  explicit credential rejection reports `INVALID_KEY`, any other verification
  failure (unreachable, timeout) reports `VERIFY_FAILED` — both localized on
  the page, so a wrong key or a wrong base URL can neither be saved nor open
  the setup gate.

### Optimized

- A sync without a resolved API key no longer sends the gateway a request it
  must refuse: it serves the bundled catalog immediately and reports the
  missing key.
- Test connection reports `MISSING_KEY` up front — localized on the page —
  instead of fetching unauthenticated and failing with a credential error.
- The models.dev index is built once per cached payload instead of on every
  sync (a WeakMap keyed by the immutable catalog object).
- A rejected credential (401/403) stops the model-list probe immediately
  instead of repeating the refusal on the fallback path.
- The bundled snapshot cache no longer memoizes a failed read; the next sync
  retries it.
- The settings page's one-second ticker only runs while a quota countdown is
  actually on screen.
- The gateway and models.dev fetches each get the full request timeout instead
  of sharing one deadline.

## 1.2.1 — 2026-11-02

### Fixed

- A settings write issued during an HMR reload was refused with "HMR
  transactions cannot be nested", so the provider profile silently kept the
  previous reasoning ladder. Writes now wait for the reload transaction to
  drain and retry, and a sync that still loses the race schedules one more
  attempt instead of giving up.

## 1.2.0 — 2026-11-01

Reasoning levels now come from each vendor's own API reference instead of from
probing the gateway.

### Changed

- **Gemini no longer offers `max`.** Google's thinking guide lists
  `low`/`medium`/`high` for `gemini-4-argon` and `gemini-3.8-flash`, and
  `minimal`/`low`/`medium`/`high` for the Flash-Lite line. `max` was never a
  Gemini level; the gateway merely accepted the spelling.
- **`minimal` is offered where Google documents it** (Flash and Flash-Lite),
  and the per-model table is honoured — `gemini-3-pro-preview`, for example,
  only has `low`/`high`.
- **`xhigh` is offered for OpenAI, Claude, and Grok**, which all document it.
- **DeepSeek gains `low`**, and its `off` now sends `none`, which really
  disables thinking.
- **GLM is its own family**: `none`/`high`/`max`, with `low` and `medium`
  mapped onto `high` upstream.
- **Qwen and unrecognised models offer a single thinking level**, because the
  vendor documents a toggle (`enable_thinking` + `thinking_budget`), not an
  effort scale.
- **`off` appears only where the vendor has a spelling that disables
  thinking.** Elsewhere it merely omitted the field and fell back to the
  vendor's default (thinking on), so the UI claimed to disable something it did
  not. Grok has no `off` at all — xAI states reasoning cannot be disabled.

## 1.1.0 — 2026-11-01

Security and correctness pass over the whole plugin.

### Security

- The five `/dc-ai-api/*` routes now pass `ctx.connection.admit()`, the same
  Host/Origin fence and signed-session check that guards `/api`. An
  unauthenticated browser gets `401`, a cross-site origin `403`.
- Removed `Access-Control-Allow-Origin: *` and the cross-site preflight. Before
  this, any website could repoint `baseURL` and receive the API key on the next
  request.
- `baseURL` is validated before any request: `http(s)` only, no embedded
  credentials, `https` for public hosts, and loopback / RFC 1918 / link-local /
  IPv6 unique-local targets refused unless `allowPrivateBaseURL` is enabled.
  Redirects are revalidated hop by hop.
- Removed the `debug()` logger that wrote the API key to
  `/workspace/dc-ai-api/debug.log`.
- The API key lives only in the credential store; `Config.apiKey` and the
  `apiKeyMasked` field are gone.

### Fixed

- Settings edits are persisted through `ctx.settings.update()`; they previously
  lived in memory and were lost on restart, then overwritten by the next sync.
- Settings writes are awaited, retried on `SETTINGS_CONFLICT`, and their failure
  reaches the page instead of being reported as success.
- `.volatile()` config fields are read through `.get()`; every option used to
  fall back to its default.
- Schemastery resolves from the running installation instead of a hardcoded
  `/opt/dsh` path.
- `/v1/models` is probed before `/models`, and a rejected credential is reported
  instead of silently falling back to the bundled snapshot.
- models.dev is cached for 6 hours and revalidated with `If-None-Match`.
- `maxTokens` is clamped to the context window.
- The provider profile is written only into a namespace the LLM service
  advertises for this route.
- User-tuned provider `compat` is merged instead of overwritten.

### Added

- Quota countdowns tick from absolute reset timestamps.
- Missing quota values render as `—` instead of a fabricated `$41.67` / `$200`.
- The page shows whether the catalog is live or the bundled snapshot, plus the
  last error.
- Locale support through `ctx.locale`: English and Chinese ship with the bundle,
  Vietnamese is a language pack, and the section follows
  **Settings → General → Language**.
- Accessibility: real buttons and radios, `htmlFor`, `aria-live`,
  `role="progressbar"`.
- 19 unit tests, `npm test` / `npm run check` scripts, and a `zh` locale file.

## 1.0.0

Initial release.
