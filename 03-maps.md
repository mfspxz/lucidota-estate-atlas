# THE FULL ATLAS — VOLUME 3: THE MAPS

Per-system exact wiring maps for the Lucidota estate: edge lists, one end-to-end workflow walk per system with timing, and a Mermaid diagram per system whose nodes and edges match its prose edge list exactly.

Sources and method: facts already established in `~/workspace/factory-1to1/ESTATE-MAP.md` (hereafter ESTATE-MAP) and `~/workspace/factory-1to1/CENSUS.md` (hereafter CENSUS) are cited and built on, not re-derived. Everything else is supplemented from the systems' own trees and docs on disk, read for this volume. Timing is **measured** only where an estate record holds a measurement; otherwise it is labelled **ESTIMATE** or **UNKNOWN**. Nothing is invented. Where records are too thin, the gap is named.

Verification language follows the estate ladder: DISCOVERED / SPECIFIED / IMPLEMENTED / BUILD-VERIFIED / TEST-VERIFIED / INTEGRATION-VERIFIED / OPERATIONALLY-VERIFIED, plus PROVEN / DISPROVEN / UNKNOWN.

— Muse

---

## 1. eventd + hooks + crons

Trees: `~/workspace/eventd/` (Rust, tokio), `~/hooks/` (definitions in `~/hooks/definitions/`, scripts in `~/hooks/scripts/`, state in `~/hooks/state/`), cron definitions under goal workspaces in `~/workspace/goals/*/crons/`.

Established in ESTATE-MAP §2.1–§2.3 and §2.10, and built on here: eventd is the local event bus; config `~/workspace/eventd/eventd.toml`; outbox `~/workspace/eventd/state/events.jsonl` (67,487 lines at ESTATE-MAP census; 67,498 lines when re-counted for this volume — the outbox is live and growing); heartbeat every 30 s; dedup window 300 s; outbox hard cap 256 MiB (268,435,456 B) — at cap, emit refuses, never silently sheds; at 75% of cap, consumer-acknowledged archival of the prefix every registered consumer has consumed; max 64 concurrent actions. Registered outbox consumers: 5 (`eventd-alerts`, `redteam-wave-done`, `friends-reply-watch`, `cancan-refresh` — line-offset; `falkordb-ingest` — byte-offset). Watches: 37 active `[[watch]]` blocks plus 4 commented-out/disabled blocks preserved verbatim. Hooks: 35 definitions, 14 enabled / 21 disabled at census. Crons: 28 schedules listed at census — 24 system `feed-pulse-*` (hourly), 1 system `profile-image` (168 h), and 3 user/goal jobs (`eventd-backstop` every 10 min, `nim-model-battery` every 6 h, `mike-painting-daily-outreach` daily), plus the telemetry presenter definition on disk (see §14 of this volume; its scheduler registration state was UNKNOWN in ESTATE-MAP).

Supervision (ESTATE-MAP §2.1, §3.5): systemd unit `eventd-supervise.service`, canonical copy at `~/workspace/eventd/systemd/eventd-supervise.service`, `Environment=HOME=/home/hatch` mandatory (the supervisor panics without it), Restart=on-failure. `/etc/systemd/system/` holds only a seeded copy and does not survive VM replacement; the `eventd-supervisor-watchdog` hook re-seeds it. Doctrine: events primary, timers backstop-only (ESTATE-MAP §2.1; AGENTS.md EVENT-WAVE CHAINING and EVENTD entries).

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 1.1 | Estate file trees → eventd | inotify file watches (37 active) | File change; debounce 5–300 s per watch (from `eventd.toml`) |
| 1.2 | Internal interval timers → eventd watches | interval watches | 60–3,600 s per watch (lane 300 s, compute-snapshot 600 s, resource-governor 60 s, capreg-sock 120 s, keeper-guard 120 s, factory-doctor 300 s, disk-free 300 s, forks-upstream 3,600 s) |
| 1.3 | Ledger (`~/ledger/ledger-0001.jsonl`) → eventd | ledger-tail watch, pattern `"verdict": "alert"` | Matching ledger line appended → `ledger.alert` |
| 1.4 | eventd → watch actions | subprocess exec, exit-code gated (`fire_on_exit`) | Watch fires; only listed exit codes become events (e.g. lane exit 2, redteam-src exits 2/3) |
| 1.5 | eventd → outbox `events.jsonl` | append, dedup 300 s, cap 256 MiB, archival at 75% | Every fired event |
| 1.6 | Outbox → hooks | offset-file polling (`~/hooks/state/<name>/offset`) | Hook poll, 60–300 s per hook |
| 1.7 | Hooks → agent wake | `wake()` in hook script | Actionable event classes only |
| 1.8 | `eventd-supervisor-watchdog` hook → systemd | re-seed unit from `~/workspace/eventd/systemd/` + enable/restart | Supervisor and daemon both dead (VM replacement); poll 120 s |
| 1.9 | systemd → eventd-supervise → eventd | flock supervisor, Restart=on-failure | Unit start / daemon death |
| 1.10 | `eventd-backstop` cron → eventd | relaunch check | Every 10 min; backstop only |
| 1.11 | eventd → FalkorDB (local) | `falkordb-ingest` byte-offset consumer + `eventd-graph-ingest` hook (60 s) | Outbox growth; MERGE by event id |
| 1.12 | Slack #claude-atlas → `atlas-slack-wake` hooks (×3) → agent | hook poll | 60 s poll; KE-003 thread activity |
| 1.13 | `doomsday-activation` hook → DOOMSDAY gate | fail-closed check, exactly-once via `ACTIVATED.json` + 6 h lease | 60 s poll (see §7) |
| 1.14 | `telemetry-timer-guard` hook → telemetry systemd units | re-seed/reinstall from `~/workspace/telemetry/systemd/` | 180 s poll (see §14) |
| 1.15 | `nim-claimant` hook → Exchange claimants | hook script `~/hooks/scripts/nim-claimant.sh` | 120 s poll; DEFERRED work present (see §2) |
| 1.16 | `falkordb-local-sup` hook → FalkorDB process | supervision restart | 300 s poll |
| 1.17 | eventd → factory-remediator (`factory-doctor` watch) | interval 300 s, exit 2 | Unhealthy / non-terminal factory job (bounded repairs 3/job/24 h, per ESTATE-MAP §2.5) |

Known tension, recorded as found in ESTATE-MAP §2.2: `eventd-alerts` and `redteam-wave-done` are registered outbox consumers while their hooks are disabled — archival accounting still tracks their offsets; agent wake on those classes is currently OFF.

### (b) Workflow walk — VM replacement recovery of eventd, end to end

This is the best-measured workflow in this system (ESTATE-MAP §2.1, §3.5, §3.6).

1. **t = 0 (UNKNOWN absolute time per incident):** VM is replaced. Everything under `~` survives, including eventd state and the outbox. The eventd daemon, the supervisor process, and the `/etc/systemd/system/` unit copy do not survive.
2. **t + ≤120 s (ESTIMATE bound from the 120 s poll interval):** the `eventd-supervisor-watchdog` hook polls, finds supervisor and daemon both dead, re-seeds the systemd unit from the canonical home copy `~/workspace/eventd/systemd/eventd-supervise.service`, and enables it.
3. **Supervisor start (measured behaviour, ESTATE-MAP §2.1):** systemd starts `eventd-supervise` (flock supervisor, `Environment=HOME=/home/hatch`); the supervisor starts eventd; on daemon death the respawn is ~1 s with zero event loss **proven** (ESTATE-MAP §2.10 diagram notes; AGENTS.md EVENTD entry: supervisor in `system.slice` survived session teardown 10 m 47 s+ across 7+ sessions in the Dec 5 experiment).
4. **Verification:** heartbeat file resumes its 30 s cadence; outbox line count verified non-decreasing against the pre-replacement count. ESTATE-MAP records two recoveries on Dec 5–6 (22:08Z and 00:05Z) with **zero event loss both times** — measured.
5. **Backstop:** if the hook path misses, the `eventd-backstop` cron (every 10 min) relaunches eventd. This is a backstop, not the primary path.
6. **Residual:** any watch whose target tree was itself removed stays disabled in config (e.g. the commented-out `gmail-incoming` block, disabled 2026-12-04 in `eventd.toml` because its goal tree no longer exists) — recovery does not resurrect it.

Total wall-clock from replacement to a live, verified bus: **UNKNOWN** as a single measured figure; bounded below by the ~1 s respawn and above by the 120 s watchdog poll plus unit start (**ESTIMATE**: under ~3 min when the watchdog path is the one that fires).

### (c) Diagram

```mermaid
flowchart TD
    FILES[Estate file trees] -->|1.1 inotify watches, debounce 5-300s| EVD
    TIMERS[Interval timers 60-3600s] -->|1.2 interval watches| EVD
    LED[(Ledger ledger-0001.jsonl)] -->|1.3 tail watch verdict=alert| EVD
    EVD[eventd - Rust tokio, 37 watches] -->|1.4 subprocess exec, exit-gated| ACT[Watch actions]
    EVD -->|1.5 outbox append, dedup 300s, cap 256MiB| OUT[(events.jsonl)]
    OUT -->|1.6 offset-file polling 60-300s| HOOKS[Hooks - 14 enabled / 35]
    HOOKS -->|1.7 wake| AGENT[Agent wake]
    OUT -->|1.11 byte-offset ingest| FALK[(FalkorDB local)]
    SLACK[Slack #claude-atlas] -->|1.12 atlas-slack-wake hooks 60s| AGENT
    WD[eventd-supervisor-watchdog hook 120s] -->|1.8 re-seed unit| SYS[systemd]
    SYS -->|1.9 supervise, flock| EVD
    CRONB[eventd-backstop cron 10m] -->|1.10 backstop relaunch| EVD
    HOOKS -->|1.13 doomsday-activation 60s| DOOM[DOOMSDAY gate]
    HOOKS -->|1.14 telemetry-timer-guard 180s| TELU[Telemetry systemd units]
    HOOKS -->|1.15 nim-claimant 120s| CLAIM[Exchange claimants]
    HOOKS -->|1.16 falkordb-local-sup 300s| FALK
    EVD -->|1.17 factory-doctor 300s exit 2| FACREM[factory-remediator]
```

Completeness: **full** (per ESTATE-MAP census-grade coverage; the presenter cron's scheduler registration remains UNKNOWN, carried from ESTATE-MAP §2.3).

---

## 2. The Exchange

Tree: `~/workspace/exchange/`. Worker `lucidota-exchange` at `https://lucidota-exchange.cutecity.workers.dev`; `wrangler.toml` read for this volume: D1 binding `EXCHANGE_DB`, database `exchange`, cron trigger `*/30 * * * *`, secret `EXCHANGE_KEY` (missing = 503 fail-closed). Production version history matters here: ESTATE-MAP §1(b)/§2.4 records production **0.7.5** (health `0.7.5 (42/656/11)`, wasm sha256 `14f32edf…` 1,752,627 B, js `0c3c24f0…` 27,675 B, from the deploy record), while `EPIC2-ENVELOPE-FIX-REPORT.md` in the tree records the fix lane's own sequence — implemented and test-verified, staging deployed with fault-injection plain + long PASS, production deploy and EPIC2 close-out initially stopped at the Cloudflare approval gate. The later production state is taken from ESTATE-MAP (the later census-grade record); the report's §4/§6/§7 remain the authority for what the fix lane itself did and did not run. CENSUS component 25: local branch `pipe/exc-155-177 @ 06f8401b…`, dirty 47; GitHub `lucidota-exchange` DIVERGED.

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 2.1 | Exchange client → Exchange Worker | HTTPS + bearer `EXCHANGE_KEY` (Worker secret; local copy `~/.exchange_key`, mode 600, name/metadata only) | Job submission; returns a start receipt only |
| 2.2 | Worker `scheduled()` → governor | Cloudflare cron `*/30 * * * *` (wrangler.toml) | Every 30 min: sweep expired claims, replan DEFERRED jobs |
| 2.3 | Governor → job (DEFERRED) | D1 state transition | Replan tick; job awaits a claimant |
| 2.4 | `nim-claimant` hook (VM) → claimant fleet | hook poll, `~/hooks/scripts/nim-claimant.sh` (per-worker process cap `timeout 3900` after the v0.7.5 fix; was `timeout 300`) | 120 s poll; DEFERRED work present |
| 2.5 | Claimant (`phase3-claimant.py`, the live claimant) → Worker `/v1/claim` | HTTPS claim; lease issued | Claimant drain pass |
| 2.6 | Worker claim → lease window | v0.7.5 rule: claim `lease_expiry = claimed_at + deadline_s + 300`; the lease row's `expires_at` still gates pickup only (~10 min); jobs without `deadline_s` keep v0.7.4 behaviour byte for byte | Claim with `deadline_s` in (0, 30 days] |
| 2.7 | Claimant → NIM providers | provider call inside the claim, wall clock = remaining mission time (v0.7.5: SIGALRM clamp widened [60, 1800] → [60, 86400]; per-attempt read timeouts changed from flat 120 s to remaining mission time) | Execution of the claimed job |
| 2.8 | Provider cascade | ordered fallback: `moonshotai/kimi-k3.1-pro` → `mistralai/mistral-large-4-1t-a52b` → `stepfun-ai/step-5-preview` → `nvidia/nemotron-3-ultra-550b-a55b` (model IDs as recorded in ESTATE-MAP §1(b)) | Provider-side failure of the head only — not task failure (ESTATE-MAP §1(b); the EPIC2 record shows a case where the cascade was specifically NOT triggered because the failure was not provider-side) |
| 2.9 | Claimant → Worker `/v1/complete` | completion envelope + receipt | Execution finished inside the claim window |
| 2.10 | Worker → claimant (rejection) | HTTP 409, literal body class `LEASE_EXPIRED` | Completion after the execution window lapses; claim marked `expired`, next governor tick reissues the same job under a new lease |
| 2.11 | Governor zombie sweep / replan reclaim → claim | reads `claims.lease_expiry` (the execution window after v0.7.5) | Governor tick finds window lapsed |
| 2.12 | Mistral leg → NVIDIA NIM | Exchange claimant call (standing rule: Mistral runs on NIM via the claimant, never the operator's own Mistral key) | Cascade step 2 |
| 2.13 | `nim-model-battery` cron → NIM providers | probe suite (ping / rate / reason, + needle32k on some), every 6 h | Writes `~/workspace/atlas-mapping/ke-003/wiring/model-tests.jsonl`; latest battery in ESTATE-MAP §1(c): 12 of 12 SERVES (2026-12-05T21:19:41Z) |

Standing warnings carried from the records: do **not** run `deploy-governor.py` as-is — it would reset the cron to `*/5` (ESTATE-MAP §2.4). NO-CAP RULE for generative one-shots (ESTATE-MAP §1(b)).

### (b) Workflow walk — the v0.7.5 envelope fix replaying the EPIC2 drain failure

All timing below is from `EPIC2-ENVELOPE-FIX-REPORT.md` §2 (in-harness regression tests, elapsed time simulated by shifting stored timestamps) and §6 (staging fault-injection, live timestamps) — measured as recorded there.

1. **The original failure (EPIC2 manual drain, pre-fix):** claimant executions were hard-capped at ~300 s (hook `timeout 300`; claimant timeouts flat 120–300 s), and the Worker's completion deadline was coupled to the 10-minute pickup deadline. Long EPIC2 executions died mid-call; per ESTATE-MAP §2.4, close-out executions have also died silently ~2–6 min after claiming during the provider call (three perfect envelopes, no completion/receipt/artifact; cause UNKNOWN; Kimi original at defer 6 of cap 8).
2. **Fix (commit `2fca03b`, production line `v074-production`):** `/v1/claim` computes the execution window (edge 2.6); `scheduled()`'s live-delegation check rewritten so a CLAIMED delegation's liveness is its claim window, not the pickup instant — without this, replan would double-execute a job past minute 10. VERSION 0.7.4 → 0.7.5.
3. **Regression test 2, `completion_accepted_after_pickup_lapse_inside_window` (the drain failure replayed):** `deadline_s = 3600` → delegation expiry = claim + 3,900 s (±60), pickup stays ~600 s. 11 minutes pass (simulated), a governor tick runs, the claim survives (no reissue, still 1 lease), the completion lands **200**, job `done`. Full suite: **60/60 pass** (`cargo test -p exchange-core --offline`).
4. **Staging fault-injection — long phase (live, §6 of the report):** claim `claim_mxaaj8oaok9epp`, execution window 1,497 s (≈ deadline 1,200 + 300 margin), pickup expiry 2026-12-05T10:59:39Z. The scripted driver died at its first `job_detail` on the known F10 IncompleteRead fault (10:49:46Z), leaving the claim live; the phase was completed by `deploy/resume_long_v075.py`. Snapshots past pickup show the claim still `active`, exactly 1 lease, no reissue. Completion at **11:01:02Z** — ~83 s past pickup expiry, ~11.3 min after claim, past both the old 300 s cap and the 10-minute pickup deadline — returned **200**, receipt `rcpt_mxaaxtamj1d8je`, **verified: true**.
5. **Plain phase (live): PASS.** No-deadline claim expiry string-equals pickup expiry (2026-12-05T10:59:07.169Z both); complete 200; receipt `rcpt_mxaaitv5jt6d19` verified: true.
6. **Short phase: NOT COMPLETED in that lane** — its D1 scaffolding call timed out unapproved at 240 s; the expired-window 409 sub-assertion stands on the in-harness regression test and the v0.7.4 live proof, not on a v0.7.5 live run (recorded as such in the report).
7. **EPIC2 close-out state:** in the fix report, **NOT RUN** — EPIC2 remains **UNBLOCKED, NOT CLOSED**; validator verdict for every EPIC2 job ID remains **NO-ARTIFACT**. ESTATE-MAP §2.4 (later) records production at 0.7.5 and repeats the open wound: close-out executions dying silently ~2–6 min after claiming, cause UNKNOWN. Whether a later close-out attempt changed the NO-ARTIFACT verdict is **UNKNOWN** from the records read for this volume — no closing validator pass was found in the tree.

### (c) Diagram

```mermaid
flowchart TD
    CLIENT[Exchange client] -->|2.1 HTTPS + bearer EXCHANGE_KEY, start receipt only| WORKER[Exchange Worker lucidota-exchange v0.7.5]
    WORKER -->|2.2 scheduled cron */30| GOV[Governor]
    GOV -->|2.3 replan| DEFER[(D1 - DEFERRED jobs)]
    HOOK[nim-claimant hook 120s] -->|2.4 drain pass| CLAIMANT[phase3-claimant.py]
    CLAIMANT -->|2.5 /v1/claim| WORKER
    WORKER -->|2.6 lease_expiry = claim + deadline_s + 300| CLAIMANT
    CLAIMANT -->|2.7 provider call, remaining mission time| KIMI[Kimi K3.1 Pro]
    KIMI -->|2.8 provider-side failure| MISTRAL[Mistral Large 4]
    MISTRAL -->|2.8 provider-side failure| STEP[StepFun Step-5]
    STEP -->|2.8 provider-side failure| NEMO[Nemotron 550B]
    MISTRAL -->|2.12 via NVIDIA NIM, never operator key| NIM[NVIDIA NIM]
    CLAIMANT -->|2.9 /v1/complete inside window| WORKER
    WORKER -->|2.10 409 LEASE_EXPIRED after window| CLAIMANT
    GOV -->|2.11 zombie sweep / reclaim on window lapse| DEFER
    BAT[nim-model-battery cron 6h] -->|2.13 probes| NIM
```

Completeness: **full** for wiring and the v0.7.5 fix; **partial** for EPIC2 close-out (verdict NO-ARTIFACT stands in the records; the silent-death cause is UNKNOWN).

---

## 3. Organelles + composed organism + dispatcher + surfaces

Workspace: `~/workspace/organelles/` — 51 crates under `crates/` (counted for this volume), including `organelle-host`, `organelle-manifest`, `organelle-typed`, `guardwire`, `guardwire-graph`, `host-boundary`, `claim-reconciler`, and ~35 `ref-*` crates. Surfaces: `surface-mcp`, `surface-rest`, `surface-unix`. CENSUS components 1–2: organelles DIVERGED from GitHub (local `pipe-wave/ci-repair @ dc22387c…`, dirty 60); wreck (the governor workspace, §3 edge 3.12) DIVERGED likewise.

Established facts built on: the composed organism is **not a separate tree** — it is the `dispatcher` binary in `organelles/crates/guardwire-graph` (ESTATE-MAP §2.5; CENSUS Phase 1; composed-organism skill, generated 2026-12-01 from `dispatcher.rs` sha256 `4314486a…` and `lib.rs` sha256 `c1c0d208…`). The organism is the guard stack (ref-guards, guardwire, host-boundary, guardwire-graph, graphapp) wired into the graphapp substrate (see §5). Its exposed operation set is exactly 5 operations (skill): `admit`, `run:injection`, `run:merge`, `run:packet-present`, `verify`. Composition dependencies (skill, read from the manifests at generation time): ref-guards depends on nothing; guardwire → ref-guards; host-boundary → ref-keystore, organelle-host; guardwire-graph → ref-guards, ref-lease-queue, host-boundary, graphapp, pl (proof-ledger), fabric-dispatch, fabric-types; graphapp → ref-guards. The composition crate is depended on by nothing.

Surface facts (read from source for this volume): `surface-mcp/src/lib.rs` — org-005, generates MCP tool definitions from organelle manifests (one tool per `codon.op`), serves JSON-RPC 2.0 on stdio; `generate_tools(&host)` is data-driven from the registry; the typed projection (`generate_tools_typed` / `dispatch_typed` / `serve_stdio_typed`) generates the same surface from `organelle_typed::TypedDispatcher::typed_manifests`. `surface-rest/src/lib.rs` — org-006, generates routes + an OpenAPI 3.0 document from manifests, served over a dependency-free hand-rolled HTTP/1.1 listener (std only): `GET /api/organelles`, `POST /api/organelle/call` (`{caller, codon, op, input}` + `Authorization: Bearer <grant>`), `GET /openapi.json`, `GET /api/receipts?limit=N`; typed projection serves `/v1/*` routes from the same dispatcher. Both surfaces enforce the P0 rule: authority is unforgeable at the boundary — only a host-issued grant travels; a `capabilities` field in a request body is rejected outright.

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 3.1 | Organelle manifests → organelle-host registry | manifest registration (`Host`, `list_manifests`) | Host assembly at process start |
| 3.2 | organelle-host → surface-mcp | `generate_tools(&host)` — one MCP tool per `codon.op` | `tools/list` generation; served JSON-RPC 2.0 on stdio |
| 3.3 | organelle-host → surface-rest | route + OpenAPI 3.0 generation from manifests | HTTP listener start (std-only HTTP/1.1) |
| 3.4 | surface-unix → organelle-host | unix-socket surface (crate present; internal protocol not re-read for this volume — UNKNOWN beyond existence) | Local socket call |
| 3.5 | Typed organelles → TypedDispatcher → surfaces | `register_typed` → `typed_manifests`; `tools/call` / `POST /v1/organelle/call` route through the dispatcher's staged pipeline (ontology re-resolution, oracle/govern stages, truth + provenance in the result) | Typed invocation on either surface |
| 3.6 | Caller → surfaces | host-issued grant only (MCP envelope `grant`; REST `Authorization: Bearer <grant>`); claimed capabilities rejected | Every call |
| 3.7 | Request file → dispatcher `admit` | `dispatcher run --config <host-config.json> --request <request.json> --ledger … --effects … --evidence-dir … --out-dir …`; request holds one ScenarioWork (brief_markdown, constraint_log, operation, claim_text); any authority-shaped field in the request is a schema error → refuse, exit 1 | First stage of every `run` |
| 3.8 | Host config → dispatcher | operator-side config: key_id, operator, principals with capability ceilings, resource policies, assembly caps, pinned clause set | Every run; grant key itself arrives only via env `HOST_BOUNDARY_GRANT_KEY_HEX`, never in a file or on the command line |
| 3.9 | Dispatcher → Proof Ledger | admission record sealed under the kernel records allowlist, appended as the run's first receipt; every run appends its receipt chain (admission, packet mint, pipeline outcome, journal anchor, audit verdict) | Each run stage |
| 3.10 | Dispatcher → graphapp engine (injection seam) | packet minted at the host boundary under a verified grant; authority = lesser of request and grant cap; packet binds destination + payload digest; provenance stated by the operator on the command line (`--provenance operator\|verified-tool\|retrieved\|untrusted`) gates the write class | `run` with `constraint_log.seam = "injection"` |
| 3.11 | Dispatcher → durable effect log | effect reserved before it runs; confirmed only after the settled journal verifies against the pinned anchor; the settled journal head is the effect receipt's digest. Replay → ALREADY_PERFORMED (exit 0, no second effect); crash between reserve and confirm → ReservedUnknown (exit 3, reconcile, never re-perform) | Injection delivery |
| 3.12 | wreck-governor (`~/workspace/wreck/`) → factory jobs | governor verification over job completion receipts (ESTATE-MAP §2.5/§2.10) | Job completion receipts |
| 3.13 | Dispatch Fabric (`~/workspace/dispatch-fabric/`) → guardwire-graph | path dependencies fabric-dispatch, fabric-types (per the skill's manifest reading) | Build composition |
| 3.14 | Capability registry → dispatcher path | registry records + leases; tiny-model pack admission gate (wsig verify + SHA-256 + lease; failure → BLOCKED receipt) (ESTATE-MAP §2.5/§2.10) | Pack admission |
| 3.15 | Dispatcher `verify` → Proof Ledger + journal | separate process, no shared state, read-only, no grant needed: `dispatcher verify --ledger … --journal <run-dir/journal.json> --run-id … --posture …` → three verdicts (chain verification, journal-vs-anchor audit, current ledger head); exit 0 only if every check passes | Operator/auditor invocation |

### (b) Workflow walk — dogfood run 01-inject-legit, with its independent verify

Evidence: composed-organism skill dogfood records (`sun-eater/integration/dogfood/runs/01-inject-legit/report.json`; harness `baseline-receipt.json` overall PASS — kernel_wire 69, host_boundary 13, guardwire_graph 66, graphapp 53/57, lucidota_core 42). Per-step wall-clock timing is **UNKNOWN** — the dogfood reports record verdicts and hashes, not durations; no duration is invented here.

1. **Admit:** a request file carrying one ScenarioWork with `constraint_log.seam = "injection"`, `injection.dst` naming the target actor, `injection.message = {"Correct": {"new_value": N}}`. Admission seals the admission record and appends it to the Proof Ledger as receipt #1; its hash appears in the run report as `admission_record_hash`. (7 of 7 dogfood run reports carry an admission_record_hash — admission ran in every evidenced run.)
2. **Packet mint:** the host boundary mints the packet under a verified grant (key via `HOST_BOUNDARY_GRANT_KEY_HEX` only); effective authority is the lesser of request and grant cap; the packet binds destination and payload digest.
3. **Deliver:** the operator states `--provenance` on the command line. For 01-inject-legit the channel is a delivering class (operator / verified-tool); retrieved and untrusted are denied before any effect (proven by run 05-inject-untrusted → DENIED, exit 2, engine untouched).
4. **Reserve → settle → confirm:** the effect is reserved, the message is delivered to the graphapp engine, the engine settles and journals; the effect is confirmed in the durable effect log only after the settled journal verifies against the pinned anchor. Outputs: `report.json` + `journal.json` in the run dir; receipts appended to the one Proof Ledger chain. Verdict for 01-inject-legit: **COMPLETED**.
5. **Replay check (run 03-inject-replay):** re-submitting the same request returns **ALREADY_PERFORMED**, exit 0 — the effect log answers from its record; no second effect occurs.
6. **Independent verify (separate process):** `dispatcher verify` on run 01 prints **proof-ledger verify: PASS (32 records, chain intact)**, the journal-vs-anchor audit passes, and the ledger head is reported; exit 0. The same PASS (32 records) is recorded for runs 02-merge-legit and 06a-merge-policy-n.

End-to-end timing: **UNKNOWN** (no durations in the dogfood records). Step count and verdicts: measured, as above.

### (c) Diagram

```mermaid
flowchart TD
    MAN[Organelle manifests] -->|3.1 registration| HOST[organelle-host registry]
    HOST -->|3.2 generate_tools| MCP[surface-mcp - JSON-RPC stdio]
    HOST -->|3.3 routes + OpenAPI 3.0| REST[surface-rest - HTTP/1.1 std]
    HOST -->|3.4 unix socket| UNIX[surface-unix]
    TYPED[Typed organelles] -->|3.5 register_typed, staged pipeline| TDISP[TypedDispatcher]
    TDISP --> MCP
    TDISP --> REST
    CALLER[Caller] -->|3.6 host-issued grant only| MCP
    CALLER -->|3.6 Bearer grant| REST
    REQ[Request file - one ScenarioWork] -->|3.7 admit, authority fields = schema error| DISP[dispatcher - guardwire-graph binary]
    CFG[Host config - ceilings, clause set] -->|3.8 config; grant key via env only| DISP
    DISP -->|3.9 receipts, first = admission| PL[(Proof Ledger)]
    DISP -->|3.10 packet mint, provenance-gated| GA[graphapp engine]
    DISP -->|3.11 reserve then confirm on journal anchor| EFF[(Durable effect log)]
    GOV[wreck-governor] -->|3.12 verifies job receipts| DISP
    FABRIC[Dispatch Fabric crates] -->|3.13 path deps| DISP
    CAPREG[Capability registry + leases] -->|3.14 wsig + SHA + lease gate| DISP
    VERIFY[dispatcher verify - separate process] -->|3.15 read-only chain + anchor audit| PL
```

Completeness: **full** for the dispatcher organism and the MCP/REST surfaces; **partial** for surface-unix (existence and role verified; internal protocol UNKNOWN, not re-read).

---

## 4. GuardWire

Crates: `organelles/crates/guardwire` (the wire) and `organelles/crates/ref-guards` (the primitives), composed into `guardwire-graph` (§3, §5). The crate doc in `guardwire/src/lib.rs` (read for this volume) is the canonical wiring statement, quoted in substance below. GuardWire is deterministic end to end: no LLM calls, no clock reads, no randomness — `now` and the host secret arrive as scenario data; in production the secret comes from the vault and `now` from the host. The pipeline's work closure writes an actual file under the sandbox root, and completion is judged by an independent observer that re-reads that file from disk and hashes it — never by the worker's say-so.

### (a) Edge list

The order is the crate's own: "every ref-guards primitive on one wire, in the only order that makes sense."

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 4.1 | Brief → CLARIFY | ref-guards `clarify` | Scenario start |
| 4.2 | CLARIFY → constraints REPLAY | ref-guards `replay`; snapshot hashes enforced | Clarified constraints presented |
| 4.3 | Brief/op → packet MINT + VERIFY | ref-guards `packet`; packet bound by digest to the exact op; minting grants are boundary-issued, TTL `GRANT_TTL_SECS = 3600` in the fixture host (production lifetime is host-boundary policy) | Governed operation requested |
| 4.4 | Packet → TAINT + ATTEST | ref-guards `taint`; attestation rooted at the host root | Packet presented |
| 4.5 | Scenario → WORKFLOW lease | ref-guards `workflow` (Job: queue, kind, idempotency_key, status, attempts/max_attempts, lease_holder) | Work admitted to the pipeline |
| 4.6 | Lease → PIPELINE stage 1: authorize | ref-guards `pipeline` | Attempt start |
| 4.7 | PIPELINE → stage 2: packet binding check | packet digest vs op | Per attempt |
| 4.8 | PIPELINE → stage 3: per-attempt resource check | ref-guards `resource` | Per attempt |
| 4.9 | PIPELINE → stage 4: progress-guarded real work | `ProgressGuard`; the work closure writes a real file under the sandbox root | Authorized attempt |
| 4.10 | Work output → independent observer → gate | observer re-reads the artifact from disk and hashes it; gate judges the hash, not the worker's report | Work closure returns |
| 4.11 | Pipeline outcome → CLAIM + PROMOTION | ref-guards `claims`; provenance must RESOLVE | Gate passes |
| 4.12 | All stages → persisted RECEIPTS | `records::DecisionLog`; receipts persisted through the sandbox (staging + rename, descriptor-relative no-follow writes), then re-read from disk and chain-verified as the final audit step; `job.json` carries the receipt head + count of the same commit | Run end (final audit) |
| 4.13 | Workflow transitions → verdict | every `job.transition(...)` Result is surfaced (W13 fix): a refused transition (expired lease, illegal move) appears in the step record and, where it gates completion (Running, Succeeded), in the verdict — previously discarded with `.ok()`, which made the divergence undetectable | Every transition |

Satellite state (CENSUS excluded trees, recorded here so it is not lost): `~/workspace/guards-acquisition/` holds GuardWire checkpoint zips (v3, v4, v6, v6.1 checkpoint 2026-12-01) and a dashboard HTML; `~/workspace/wiring-audit/` holds guardwire verify/reclaim lanes. Their relationship to the production wire is **UNKNOWN** beyond presence — no record read for this volume ties them into the production path.

### (b) Workflow walk — one GuardWire scenario, brief to final audit

Timing: **UNKNOWN** per stage — GuardWire is deterministic and clock-free by design (`now` is scenario data), so wall-clock durations are not part of its own records; none are invented. The walk is the crate doc's pipeline, with the W13 correction applied.

1. **Brief in.** A scenario presents a brief. CLARIFY runs first (4.1).
2. **Replay.** The clarified constraints are replayed; snapshot hashes are enforced — a constraint set whose hashes do not match its snapshot does not proceed (4.2).
3. **Mint + verify.** A packet is minted and verified, bound by digest to the exact op; in parallel the packet passes TAINT + ATTEST at the host root (4.3, 4.4). Fixture-host grant lifetime: 3,600 s (constant in source).
4. **Lease.** The workflow Job is leased (holder `guardwire` in the transition calls), carrying its idempotency key and attempt budget (4.5).
5. **Pipeline, per attempt:** authorize → packet-binding check → resource check → progress-guarded real work — the closure writes an actual file under the sandbox root (4.6–4.9).
6. **Observe + gate:** the independent observer re-reads the written file from disk and hashes it; the gate judges that hash (4.10).
7. **Claim + promotion:** on a passing gate, the claim is made and promotion proceeds only if provenance resolves (4.11).
8. **Persist + final audit:** receipts and `job.json` are written through the sandbox (staging + rename); the receipts are then re-read from disk and chain-verified as the final audit step; `job.json`'s receipt head + count must match the disk chain (4.12). Any refused workflow transition along the way is surfaced in the step record / verdict, not swallowed (4.13).

Harness evidence for the composed stack that contains this wire: baseline-receipt overall PASS with guardwire_graph 66 and kernel_wire 69 checks (composed-organism skill, §3) — counts measured, durations UNKNOWN.

### (c) Diagram

```mermaid
flowchart TD
    BRIEF[Brief] -->|4.1 clarify| CLAR[CLARIFY]
    CLAR -->|4.2 replay, snapshot hashes enforced| REPLAY[Constraints REPLAY]
    BRIEF -->|4.3 mint + verify, digest-bound, TTL 3600s fixture| PACKET[Packet]
    PACKET -->|4.4 taint + attest at host root| TAINT[TAINT + ATTEST]
    SCEN[Scenario] -->|4.5 workflow lease| JOB[Workflow Job]
    JOB -->|4.6 authorize| PIPE[Pipeline]
    PIPE -->|4.7 packet binding check| PIPE
    PIPE -->|4.8 per-attempt resource check| PIPE
    PIPE -->|4.9 progress-guarded real work, writes real file| WORK[Work output file]
    WORK -->|4.10 observer re-reads + hashes, gate judges| GATE[Gate]
    GATE -->|4.11 claim + promotion, provenance must resolve| PROMO[Claim + Promotion]
    PROMO -->|4.12 receipts persisted, re-read, chain-verified| REC[(Receipts + job.json)]
    JOB -->|4.13 transitions surfaced, never swallowed| VERDICT[Verdict]
```

Completeness: **full** for the wire itself (crate doc + source); **partial** for the acquisition/wiring-audit satellites (presence only).

---

## 5. GraphApp / kernel-bench

Tree: `~/workspace/kernel-bench/`; the engine crate is `~/workspace/kernel-bench/graphapp/` (Cargo crate, `src/`, `tests/`, `run/`, BUILD-REPORT.md). CENSUS component 28: kernel-bench local `master @ 4d0fa4b0…`, dirty 7, GitHub ABSENT (no repo, no local remote). The capability registry ties the graphapp deterministic tick engine into the dispatcher composition (INTEGRATION-VERIFIED per CENSUS #28: "composed into guardwire-graph + dispatcher").

What it is (BUILD-REPORT.md, read for this volume): the estate's own implementation of the RustGraph "graph as app" dataflow substrate from the reconstruction spec `~/workspace/kernel-bench/RUSTGRAPH-RE.md` — a CPU-first, std-only Rust crate, zero external dependencies. Source counts: ~1,420 lines at build time (2026-11-29), restamped 4,075 lines of source + 2,296 lines of tests (45 test functions) at the deslop audit the same day; merge.rs and the hardening tests landed after the report was written. Status at build time: all 12 tests pass; bench runs clean; journal digests identical across backends, thread counts, and repeated runs. The upstream paper's performance figures (5.50 Gmsg/s @ 1M actors etc., H100 NVL) are paper claims from proprietary, undistributed code and remain **UNVERIFIED** — the estate report explicitly does not cite them as targets met or missed (GRAPH-AS-APP.md).

Design facts that define the wiring: there is deliberately **no substrate-level edge store**. A graph is (a) actors addressed by bare `u32` index, state in one flat `Vec<State>` (AoS layout); (b) per-actor substrate record = state struct + 64 B header + ring mailbox, footprint `size_of::<State>() + C × size_of::<Msg>() + 64`; (c) edges exist only as transient message flow (mailbox slots) or as class-held topology (a domain handler's own CSR: 4 B/edge + 4 B/node). One fixed tick loop, `Engine::tick`, identical for every domain and backend: Drain → Process → Commit per actor (Drain snapshots the mailbox head; Process runs `on_message` over exactly the snapshotted prefix; Commit runs `on_commit`, advances the actor's HLC, publishes header counters). The paper's framing (GRAPH-AS-APP.md): an "app" is just an actor class — typed state struct, typed messages, three hooks (`on_init` / `on_message` / `on_commit`); PageRank is the worked example (one tick = one damped power iteration).

Louisiana standing fact that binds this system (louisiana skill, §11 of this volume): the converged graphapp silently lost the PERMISSION-01 authority gate that exists (52/52 tests) in kernel-bench's `merge.rs` — divergences must be reconciled by differential verification; unknown equivalence is not equivalence.

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 5.1 | graph-as-app paper + artifacts repo → RUSTGRAPH-RE.md | reconstruction spec written from the paper's reproduced tick loop, actor classes, and audit-ledger shape (article text saved verbatim, 18,529 B, sha256 `f842b35a…`) | Estate research (FOUND verdict, GRAPH-AS-APP.md) |
| 5.2 | RUSTGRAPH-RE.md → graphapp crate | clean-room CPU-first std-only Rust implementation | Build, 2026-11-29 |
| 5.3 | Sender actor → receiver actor's ring mailbox | message flow (transient mailbox slots; no edge store) | `on_message` emission during Process |
| 5.4 | Engine → each actor | fixed tick: Drain (snapshot mailbox head) → Process (`on_message` over the snapshotted prefix) → Commit (`on_commit`, HLC advance, header counters published) | `Engine::tick` |
| 5.5 | Domain handler → CSR topology | class-held topology inside the handler (offsets `(n+1) × u32` + targets `E × u32`), never actor state | Static-graph domains (e.g. PageRank) |
| 5.6 | Engine → journal | per-tick content-addressed journal commit; digests identical across backends, thread counts, repeated runs (build-time verification) | Every tick commit |
| 5.7 | graphapp → guardwire-graph / dispatcher | path dependency (guardwire-graph → graphapp; graphapp → ref-guards); the kernel enters graphapp only under its governed feature, and journal digests are identical with the feature on and off (harness baseline) | Composition build (§3) |
| 5.8 | graphapp `merge.rs` (kernel-bench) → converged graphapp (Louisiana) | convergence — **with a proven silent loss**: the PERMISSION-01 authority gate (52/52 tests in kernel-bench) did not survive convergence | Convergence event; reconciliation requires differential verification (standing Louisiana fact) |

### (b) Workflow walk — one PageRank tick, end to end

Timing: per-tick duration on this VM is **UNKNOWN** from the records read (the BUILD-REPORT records that the bench runs clean, but no bench numbers were read for this volume; the paper's H100 figures are UNVERIFIED upstream claims and are not used). The walk is semantic, from BUILD-REPORT §1.2 and GRAPH-AS-APP.md §5.

1. **Setup:** the PageRank actor class is registered: state = the 12 B triple the paper specifies; the link topology lives in the handler's CSR (4 B/edge + 4 B/node), not in actor state (5.5).
2. **Drain:** the engine snapshots each actor's mailbox head — exactly the messages present at tick start are this tick's input; later arrivals wait (5.4).
3. **Process:** each actor runs `on_message` over the snapshotted prefix, accumulating inbound rank contributions; emissions (outbound rank shares along CSR targets) land in receivers' mailboxes as transient slots (5.3, 5.5).
4. **Commit:** `on_commit` runs, the actor's HLC advances, header counters publish; the tick's journal entry is content-addressed and committed (5.6). One tick ≡ one damped power iteration.
5. **Determinism check (build-time, measured):** journal digests are identical across backends, thread counts, and repeated runs — the property the dispatcher composition (§3) relies on when it verifies a settled journal against its pinned anchor.
6. **Composition step:** under the dispatcher's injection seam (§3, edge 3.10), a delivered message enters this same tick loop; the settled journal head becomes the effect receipt's digest.

### (c) Diagram

```mermaid
flowchart TD
    PAPER[Graph as App paper + artifacts] -->|5.1 reconstruction| SPEC[RUSTGRAPH-RE.md]
    SPEC -->|5.2 clean-room implementation| GA[graphapp crate - std-only Rust]
    SENDER[Sender actor] -->|5.3 message to ring mailbox| RECV[Receiver actor]
    ENGINE[Engine::tick] -->|5.4 Drain snapshot| ACTORS[Actors - flat Vec of State]
    ENGINE -->|5.4 Process on_message over prefix| ACTORS
    ENGINE -->|5.4 Commit on_commit, HLC advance| ACTORS
    HANDLER[Domain handler] -->|5.5 CSR topology 4B/edge + 4B/node| ACTORS
    ENGINE -->|5.6 content-addressed journal commit| JOURNAL[(Journal)]
    GA -->|5.7 path dep, governed feature| GWG[guardwire-graph / dispatcher]
    GA -->|5.8 convergence - PERMISSION-01 gate lost, PROVEN| CONV[Converged graphapp - Louisiana]
```

Completeness: **full** for the engine's internal wiring and its composition edge; **partial** for performance (no estate bench numbers read; upstream numbers UNVERIFIED).

---

## 6. Percyphon (SkidZ procedural people generator)

Crate: `~/workspace/longtail/percyphonai/` (README + source read for this volume), with a sibling Rust tree at `~/workspace/longtail/rust/percyphon/`. Organelle manifests exist alongside: `percyphon-forge`, `percyphon-kronenberg`, `percyphon-custody` (`~/workspace/longtail/percyphonai/organelles/*.manifest.json`).

Epistemic status, from its own README, verbatim in substance: **RECONSTRUCTION — NOT THE ORIGINAL.** Rebuilt 2026-10-08 from `~/workspace/longtail/specs/percyphonai-spec.md` (SPEC-PERCY, long-001), which documents Zack's mined `PALANTOUR/crates/pt-percyphon` (90% whiteboard state). The derivation was verified byte-identical to the mined original for generate/fingerprint/kronenberg across 12 (seed, env, index) combos — the claim rests on the lane receipt `~/workspace/full-send/waves/wave-27/percyphonai-rebuild.done.json`, not on the README's word. Tests: **39 green (33 lib + 6 MCP server)**, clippy zero warnings (README build/test block).

What it generates: a deterministic 128-slot persona vector from (master seed, persona index, env) via pure sha256/xxh3 arithmetic — zero VRAM, no randomness, no network; same inputs → same persona, always. `SLOT_COUNT = 128`, `IDENTITY_TRUNK_END = 28`, 18 persona roles. Components: `engine.rs` (PersonaGenerator: seed→sha256→salt→slot-0 anchor word; slot0 + idx + env → sha256 → {coord: xxh3-128, ternary valence, role}); `epigenome.rs` (128-bit active/deprecated slot mask + lane masks); `fingerprint.rs` (persona → coherent browser fingerprint); `kronenberg.rs` (copy-on-borrow of FACE/VOICE/WORDS/STYLE/HANDS/MIND components, BorrowLink drift detection, sources never mutated); `store.rs` (redb-backed PersonaStore; lifecycle Active → Borrowed → Deprecated → Archived (Valhalla); hydration REFUSES archived; Archived is terminal; integrity hash covers ALL slot fields); `wordlist.rs`; `receipts.rs` (NEW, 100% gap in the original: hash-chained JSONL CAS receipts per mint/hydrate/wear/archive; `Receipts` is read-only — `CustodyWriter` is the only append path; tamper breaks `verify_chain`); `runs.rs` (NEW: `mint_for_run`, the sanctioned path for a scrape run to obtain a persona — generate → persist (idempotent) → mint receipt; scrape dispatch calls this, never the raw generator). Binaries: `percy-cli` and `percy-mcp` (stdio JSON-RPC 2.0, 5 tools wired to the real engine; the mined original's MCP handlers were stubs).

Import status — the tasking for this volume says "imported by nothing yet," and for the **Rust crate** that stands: no estate Rust consumer of `percyphonai` was found. One correction against a too-broad reading: SkidZ does **not** import the crate, but it carries a JavaScript re-implementation derived from it — `~/workspace/skidzontheblock/client/js/systems/charactergen.js` (header read for this volume): "Character generator — deterministic residents on the Percyphon [architecture]… Percyphon generates IDENTITIES, not sprites," derived from `~/workspace/longtail/rust/percyphon/src/engine.rs` with golden fixtures (`tools/fixtures-percyphon-golden.jsonl`), and written to use `percy-mcp` if available. So: crate imported by nothing (PROVEN by absence in the searches run for this volume, within their coverage); algorithm re-implemented in JS inside SkidZ (PROVEN by the file header). Out of scope by operator direction (README): burner credentials, automated purchase, Ed25519 offline command signing — not implemented.

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 6.1 | (master seed, env) → slot-0 anchor word | sha256 → salt → anchor word from `wordlist.rs` (anchor wordlist + 25 permutations + content hash) | Generation start |
| 6.2 | (slot-0, index, env) → 128-slot persona vector | sha256 per slot → {coord: xxh3-128, ternary valence, role}; 18 roles; identity trunk = slots 0–27 | `PersonaGenerator` generate |
| 6.3 | Persona → epigenome mask | 128-bit active/deprecated mask + lane masks (`epigenome.rs`) | Slot lifecycle marking |
| 6.4 | Persona → browser fingerprint | deterministic derivation (`fingerprint.rs`) | `percy-cli fingerprint <vuuid>` / MCP tool |
| 6.5 | Source persona → borrowed persona | Kronenberg copy-on-borrow of one component (FACE/VOICE/WORDS/STYLE/HANDS/MIND); BorrowLink drift detection; source never mutated | `wear` operation |
| 6.6 | Persona → PersonaStore (redb) | persist with integrity hash over ALL slot fields; lifecycle Active → Borrowed → Deprecated → Archived; hydration refuses Archived | mint / lifecycle transition |
| 6.7 | Any custody event → receipts JSONL | hash-chained append via `CustodyWriter` only (mint/hydrate/wear/archive); `verify_chain` detects tamper | Custody event |
| 6.8 | Scrape run → persona | `mint_for_run`: generate → persist (idempotent) → mint receipt — the sanctioned path; raw generator is not called by dispatch | Run start (`runs.rs`) |
| 6.9 | Caller → percy-mcp | stdio JSON-RPC 2.0, 5 tools wired to the real engine | MCP invocation |
| 6.10 | Caller → percy-cli | CLI subcommands: mint, mint-for-run, hydrate, fingerprint, wear, archive, verify-receipts | Shell invocation |
| 6.11 | Percyphon algorithm → SkidZ `charactergen.js` | JavaScript re-implementation (not an import), pinned by golden fixtures `fixtures-percyphon-golden.jsonl` | SkidZ resident generation (§9) |

### (b) Workflow walk — `mint-for-run` end to end (the CLI sequence verified 2026-10-08)

Timing: **UNKNOWN** — the README's verified CLI transcript records the commands and their success, not durations; generation is pure arithmetic over 128 slots, but no measured figure exists in the record and none is invented.

1. `percy-cli --db p.redb --log r.jsonl mint-for-run <seed> <env> <index> <run-id>` — the sanctioned entry (6.8).
2. **Generate:** seed → sha256 → salt → slot-0 anchor word (6.1); slot-0 + index + env → the 128-slot vector with coords, valences, roles (6.2).
3. **Persist:** the persona is written to the redb PersonaStore idempotently, integrity hash over all slot fields; state Active (6.6).
4. **Receipt:** a mint receipt is appended to the hash-chained JSONL by `CustodyWriter` (6.7).
5. **Use:** `hydrate <vuuid>` loads the persona (refused if Archived); `fingerprint <vuuid>` derives its browser fingerprint (6.4); `wear <base> <source> FACE` borrows a component copy-on-borrow with drift detection (6.5).
6. **Close:** `archive <vuuid> <reason>` moves it to terminal Archived; `verify-receipts` re-walks the chain — any tamper breaks verification (6.7).

Fidelity anchor for the whole walk: the generate/fingerprint/kronenberg outputs of this reconstruction were verified byte-identical to the mined original across 12 (seed, env, index) combos (wave-27 lane receipt).

### (c) Diagram

```mermaid
flowchart TD
    SEED[Master seed + env] -->|6.1 sha256, salt, anchor word| SLOT0[Slot-0 anchor]
    SLOT0 -->|6.2 sha256 per slot, xxh3-128 coords| PERSONA[128-slot persona vector]
    PERSONA -->|6.3 slot masks| EPI[Epigenome mask]
    PERSONA -->|6.4 deterministic derivation| FP[Browser fingerprint]
    PERSONA -->|6.5 Kronenberg copy-on-borrow| BORROW[Borrowed persona]
    PERSONA -->|6.6 persist, integrity hash, lifecycle| STORE[(PersonaStore - redb)]
    STORE -->|6.7 custody events via CustodyWriter only| RECEIPTS[(Hash-chained receipts JSONL)]
    RUN[Scrape run] -->|6.8 mint_for_run: generate, persist, receipt| PERSONA
    CALLER[Caller] -->|6.9 stdio JSON-RPC, 5 tools| MCP[percy-mcp]
    CALLER -->|6.10 subcommands| CLI[percy-cli]
    MCP --> PERSONA
    CLI --> PERSONA
    PERSONA -.->|6.11 JS re-implementation, golden fixtures| SKIDZ[SkidZ charactergen.js]
```

Completeness: **full** for the crate itself; the "imported by nothing" claim is refined as above (Rust: nothing; JS: a derived re-implementation in SkidZ).

---

## 7. PRAXIS × JANITOR

Tree: `~/workspace/praxis-janitor/` — 61 files, 13 MB, **NOT a git repo** (CENSUS component 16: UNVERSIONED — the entire programme exists only on the estate VM). Charter: `PRAXIS-JANITOR-DIRECTIVE.md` (operator order 2026-12-01; directive body sha256 `8d45c54c…` as recorded in its own header). Classification: permanent infrastructure, not a campaign (MEMORY.md standing record). CENSUS lists the working machinery: `build_praxis_graph.py` + `praxis-graph.sqlite` / `praxis-graph-nodes.jsonl` / `praxis-graph-edges.jsonl`, `context_resolver.py`, `preservation-gate/` (a Rust crate with Cargo.toml/Cargo.lock, src, tests), `doomsday_activation_check.py` + `doomsday-activation/` (status + receipts). Also in the tree (listed for this volume): `CONTEXT-ENVELOPE.md`, `CONTEXT-RESOLVER-AND-GRAPH.md`, `PRESERVATION-INVARIANT.md`, `OPERATION-DOOMSDAY-DIRECTIVE.md`, `MAXIMUM-THROUGHPUT-DIRECTIVE.md`, `RUST-69.md`, `janitor-inventory.jsonl`, `resource-series.jsonl`, `praxis-graph-build.json`, `examples/`.

Doctrine carried from the directive and MEMORY.md: PRAXIS = the permanent engineering-knowledge graph joining Pain / Manuals / Capabilities / Context / Empirical Memory as six substrates; JANITOR = the permanent operational/data-hygiene subsystem. Core laws: Engineering Context Envelope (20 resolved items before mutation); pain closes only by demonstrated enforcement on the execution path; unknown provenance = preservation, NEVER deletion; adaptive resource governance (no arbitrary fixed free-space thresholds); development records are first-class assets with RESTORE EXERCISES; external resources verified by actual invocation only (configured ≠ functioning). The directive's §3 defines the PRAXIS graph's scope: language specifications and idioms, paradigms, architectural/design patterns, domain conventions, official documentation, API/protocol contracts, library practices, security requirements, testing methodologies, performance engineering, build/release engineering, dependency management.

DOOMSDAY coupling: OPERATION DOOMSDAY + KRAMPUS EXPRESS (360 articles; 429 authored standards with PRAXIS 69) is authored doctrine, NOT verified compliance; activation waits until the closure programmes (Louisiana, Wreck, Gate 4) close, via the `doomsday-activation` hook (60 s poll, ENABLED, fail-closed, exactly-once via `ACTIVATED.json` + 6 h lease — ESTATE-MAP §2.2). Live state read for this volume (`doomsday-activation/status.json`, checked 2026-12-06T00:26:30Z): Louisiana **PENDING** (no closure receipt — UNKNOWN, not closed), Wreck **PENDING** (same), Gate 4 **CLOSED** (receipt `doomsday-activation/receipts/gate4.json`, evidence = the 12 `gate4-*.decision.json` files in `~/workspace/wreck/decisions/` plus the gate4 transfer report). Activation has therefore **not** fired — the gate is doing its job.

Disk-campaign caveat (MEMORY.md): the JANITOR disk campaign was paused by operator order after Drive approval prompts spammed him; resume only on his explicit word.

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 7.1 | Estate knowledge sources (Pain Graph, Manuals, Capability Registry, Empirical Memory, Context) → PRAXIS graph build | `build_praxis_graph.py` | Build invocation; outputs `praxis-graph.sqlite` + nodes/edges JSONL + `praxis-graph-build.json` |
| 7.2 | Task/mutation request → context resolver | `context_resolver.py` implementing the Engineering Context Envelope (20 resolved items before mutation, per `CONTEXT-ENVELOPE.md` / `CONTEXT-RESOLVER-AND-GRAPH.md`) | Pre-mutation preflight |
| 7.3 | Any deletion candidate → preservation gate | `preservation-gate/` Rust crate; rule: unknown provenance = preservation, never deletion (`PRESERVATION-INVARIANT.md`) | Deletion proposed |
| 7.4 | Estate resources → JANITOR inventory | `janitor-inventory.jsonl`, `resource-series.jsonl`, `sample-resources.sh`; adaptive resource governance (no fixed free-space thresholds) | Inventory / sampling runs |
| 7.5 | Pain record → closure | demonstrated enforcement on the execution path only (a corrected contract/test/predicate/skill at the cheapest effective layer) | Pain item worked |
| 7.6 | External resource claim → verified status | actual invocation only (configured ≠ functioning) | Resource relied on |
| 7.7 | Closure receipts (Louisiana / Wreck / Gate 4) → DOOMSDAY activation checker | `doomsday_activation_check.py` reading programme receipts; fail-closed: missing receipt = PENDING/UNKNOWN, never closed | `doomsday-activation` hook, 60 s poll (§1, edge 1.13) |
| 7.8 | Activation checker → ACTIVATED.json | exactly-once write + 6 h lease, only when all programmes show CLOSED receipts | All-closed state first observed |
| 7.9 | MAXIMUM THROUGHPUT policy → governor / Wreck / eventd / provider router | standing directive (`MAXIMUM-THROUGHPUT-DIRECTIVE.md`, SOUL §19): extend the existing machinery, no new control plane; target = verified work per second | Policy enabled (standing) |

### (b) Workflow walk — one DOOMSDAY activation check cycle (measured state, live)

1. **t = 0:** the `doomsday-activation` hook polls (60 s interval, ESTATE-MAP §2.2).
2. **Check:** `doomsday_activation_check.py` reads the closure evidence for the three programmes. Latest recorded check: **2026-12-06T00:26:30Z** (`status.json`, read for this volume).
3. **Louisiana:** no closure receipt found → state **PENDING**, reason recorded verbatim in substance: "no closure receipt — UNKNOWN, not closed". Partial evidence list: empty.
4. **Wreck:** no closure receipt → **PENDING**, same reason.
5. **Gate 4:** receipt present (`receipts/gate4.json`); evidence checked = 12 decision files in `~/workspace/wreck/decisions/` (`gate4-la-f02-f05`, `f03`, `f04`, `f06`–`f10`, `gate4-closure-item2-capindex`, `gate4-closure-item4-mutants`, `gate4-closure-final-head`, `gate4-closure-final-head-identical-inputs`, `…-v3`) + `~/workspace/wreck/hidden_files/gate4-transfer-report.md` → state **CLOSED**.
6. **Decision:** not all programmes closed → fail-closed: no `ACTIVATED.json`, no activation, no side effects. The cycle's cost is one deterministic check; its duration is **UNKNOWN** (not recorded) and immaterial beside the 60 s poll.
7. **Next cycle:** repeats every 60 s until either all three receipts exist (activation fires exactly once, 6 h lease) or the operator supersedes the gate.

### (c) Diagram

```mermaid
flowchart TD
    SRC[Pain / Manuals / Capabilities / Context / Empirical Memory] -->|7.1 build_praxis_graph.py| GRAPH[(PRAXIS graph - sqlite + jsonl)]
    TASK[Mutation request] -->|7.2 context envelope, 20 items| RESOLVER[context_resolver.py]
    DEL[Deletion candidate] -->|7.3 unknown provenance = preserve| PGATE[preservation-gate - Rust crate]
    RES[Estate resources] -->|7.4 inventory + sampling| JAN[JANITOR inventory + resource series]
    PAIN[Pain record] -->|7.5 closes only by enforcement on execution path| ENF[Enforcement artifact]
    EXT[External resource] -->|7.6 verified by actual invocation only| VSTAT[Verified status]
    REC[Louisiana / Wreck / Gate 4 receipts] -->|7.7 fail-closed check| CHECK[doomsday_activation_check.py]
    CHECK -->|7.8 exactly-once, all CLOSED only| ACTIVATED[ACTIVATED.json + 6h lease]
    MTP[MAXIMUM THROUGHPUT directive] -->|7.9 existing machinery only| GOVM[Governor / Wreck / eventd / router]
    HOOKPJ[doomsday-activation hook 60s] --> CHECK
```

Completeness: **full** for structure and the activation gate's live state; **partial** for JANITOR operations (the disk campaign is paused by operator order; inventory artifacts exist, current run cadence UNKNOWN).

---

## 8. REA lab

Tree: `~/workspace/rea-lab/` — **NOT a git repo**; 131,278 files excl. node_modules, 16 GB, bulk being the sandbox/tools prefix and campaign fixtures (CENSUS component 18: UNVERSIONED). REA itself is **morluto's** external, pre-existing project (github.com/morluto/rea, npm `rea-agents` 7.0.0, MIT) — never Zack's or Muse's (MEMORY.md standing record). Estate processes align to upstream REA as written; estate bindings survive only inside sections labelled ESTATE ADAPTER (rea-way skill). Components (CENSUS #19–#21): upstream source pinned at commit `c6438a886adc347d0d806334b23cbb215a2f65dd`, acquired file-by-file into `~/workspace/rea-lab/rea` (provenance PROVEN per-file in `results/REA-ALIGNMENT.md`); runtime = `rea-runtime/` (npm install rea-agents@7.0.0, 2026-12-05, 33 packages, exit 0); MCP connector = `~/workspace/custom-connectors/custom.rea-local/` (estate client + 200-tool allowlist enforcing REA-Lab §4; UNVERSIONED). Lab constitution: `~/workspace/rea-lab/AGENTS.md` — **DRAFT, ratification pending** (the Vibe Churn convergence states this explicitly: "This convergence ratifies nothing"). KEN's six-step loop is embedded as §9 of that constitution (CENSUS #17). Engines prefix (sandbox/tools): Ghidra 12.2, JADX 1.5.7, apktool 3.0.3, Kuna, Rizin et al., run-verified per `ENGINES-TRANCHE-2.md` / `KUNA-BUILD-REPORT.md`. Recreation programme (CENSUS #22–#23): GTA2 rebuild CARRIED ✓ on GitHub (M7 closure 2026-12-05, tree blob-for-blob MATCH, 159 files); Postal 2 rebuild CARRIED ✓, stood up then cancelled by the operator 2026-12-05 before a target copy existed.

Two campaigns live here:

**Vibe Churn** (`vibe-churn/`): 11 missions REA-01…REA-11, directive preserved at `vibe-churn/DIRECTIVE.md` (operator directive 2026-12-05 03:48 MST), waves 1–4 then convergence; convergence at `vibe-churn/CONVERGENCE.md` (read for this volume). Targets: Code Maat, CodeScene, CodeLore, OmniCCG, Code Archaeology, RepoDNA, AIDev, MOSARCH, CodeDelta, GitClear, Slop Hog. Register: `~/workspace/rea-lab/results/register.jsonl` — with integrity defects the convergence refused to launder: INV-2026-007 assigned twice (REA-01 and REA-09), INV-2026-012 assigned twice (REA-10 and REA-07), and no dedicated register row for REA-11 locatable by id scan (UNKNOWN). Citations therefore key on mission numbers.

**EAT ME / DRINK ME** (`eatme-drinkme/`): 12 missions EMD-REA-01…EMD-REA-12, directive at `eatme-drinkme/DIRECTIVE.md` (operator directive 2026-12-05 04:25 MST) — extreme pretrained-model transformation of Qwen4-35B-A3B under physical resource constraints (EAT ME: best practical local intelligence on a ThinkPad E14 Gen 2; DRINK ME: the experimental composition). All 12 reports exist on disk (ESTATE-MAP §1(e)). Experiment B (one-layer surgery, layer 20) and the Qwen4 architecture facts are ESTATE-MAP §1(d)/§1(e) territory and are built on, not re-derived, below.

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 8.1 | Operator directive → campaign directive file | verbatim-in-substance preservation (`vibe-churn/DIRECTIVE.md`, `eatme-drinkme/DIRECTIVE.md`) | Operator paste into main chat (2026-12-05 03:48 / 04:25 MST) |
| 8.2 | Directive → missions | independent work orders REA-01…11 / EMD-REA-01…12, each with its own tree and `REPORT.md` | Campaign dispatch in waves (Vibe Churn: W1 = REA-03/04/11, W2 = REA-09/01/08, W3 = REA-06/05/02, W4 = REA-07/10) |
| 8.3 | Mission → upstream REA | the installed morluto/rea interfaces, unmodified ("Do not modify upstream REA. Do not invent another platform.") | Every mission step (lab binding instruction 1–10 in the directive) |
| 8.4 | Mission → REA sandbox | isolated execution of authorized software; engines prefix (Ghidra/JADX/apktool/Kuna/Rizin) | Build/execute/attack steps |
| 8.5 | Mission → synthetic fixtures | fixtures with independently known answers, specified before execution | Acceptance measurement |
| 8.6 | Mission → estate dogfood trees | read-only runs against estate histories (Vibe Churn: organelles, skidzontheblock, claim-reconciler, exchange, compute, civic-os, dispatch-fabric, eventd histories via `git archive` / single-stream `git log`) | Dogfood step |
| 8.7 | Mission → results register | findings appended to `results/register.jsonl` (INV/DEC ids — with the collisions noted above) | Mission return |
| 8.8 | Mission reports → convergence | comparison on the campaign's corpus family; per-measure PROVEN / DISPROVEN / UNKNOWN verdicts; per-mechanism disposition REUSE / COMPOSE / PORT / RECOVER / REJECT / INVESTIGATE | All missions in a campaign returned |
| 8.9 | REA MCP connector → rea-runtime | stdio MCP client against the installed `rea-agents` 7.0.0 runtime; 200-tool allowlist enforcing Lab §4 | Agent REA work |
| 8.10 | Upstream rea source → lab tree | file-by-file acquisition at pinned commit `c6438a88…`, per-file hash verification (`.acquisition.json`, REA-ALIGNMENT.md) | Acquisition (2026-12-05) |
| 8.11 | EMD missions → Experiment B | layer-20 one-layer surgery: teacher baseline → calibration → REAP → decomposition → latent basis → product-key routing → binary/ternary QAT → distillation → CPU inference measurement; scale 1→4 layers only on evidence | EMD §VII immediate execution |
| 8.12 | Campaign outputs → capability registry / KE-003 graph / epochs matrix / Hypertimeline / Proof Ledger | directive binding instruction 10 (register findings in the existing estate registers) | Mission return — **completion state UNKNOWN**: the convergence cites the lab register; downstream registration per mission was not verified for this volume |

### (b) Workflow walk — Vibe Churn REA-05 (Code Archaeology) as the campaign in miniature

Measured numbers are from `vibe-churn/CONVERGENCE.md` §2 (measures 6 and 10), citing REA-05's report. Wall-clock durations: **UNKNOWN** (not recorded in the convergence).

1. **Recover:** REA-05 selects a genuinely neglected historical estate component — the py-ports restoration target (krampus-express `assemble_final.py` Rust port) — and establishes its behaviour before repairing anything (directive acceptance).
2. **Baseline trap, measured:** the target compiled as-found and passed its own 3/3 tests — and was **silently wrong at 38/144 output positions**. Self-verification is thereby DISPROVEN as sufficient (convergence measure 6).
3. **Differential repair:** outputs byte-compared against the original program; repair proceeds until differential testing passes.
4. **Result, measured:** differential yield **2/9 → 9/9 PASS, byte-identical**; preservation PROVEN; drift is now test-detectable via added characterization tests (convergence measure 10).
5. **Register + converge:** the finding lands in the register and feeds convergence measures 6 (verification laundering — PROVEN as a class, live in the estate) and 10 (recovery yield — PROVEN).
6. **Campaign-level outcome (for scale):** the same convergence graded all 11 measures — e.g. measure 2 (semantic duplication) remains **UNKNOWN** ("the campaign's largest measurement gap": REA-07's near-dup instrument saturates at 98.4%, DISPROVEN as a design; CodeLore does not implement Type-3 clones), and measure 4 DISPROVED the imposed Sonata six-spine taxonomy (name-blind control ARI = 1.000 under relabelling; best joint ARI 0.073; spine partition Q = 0.249 vs workspace/tree partition Q = 0.710).

EMD parallel state (ESTATE-MAP §1(e), built on): 12/12 EMD reports exist; Experiment B code for stages 1–5 and results through the stage outputs are present (weights custody in `EXPERIMENT-B/weights/CUSTODY.json`, SHA-256); **its final spectrum verdict and the EMD Pareto assembly / 1→4-layer scale-up decision are NOT in a report on disk — verdict UNKNOWN**. Assembly recipe (EMD-REA-08, measured): REAP → Joint-ITQ init → layer-sequential hidden-state distillation, lr 4e-5–2e-4 (2e-3 diverged — proven ceiling); full-bank recovery ≈ 70 GPU-hr per 1B tokens.

### (c) Diagram

```mermaid
flowchart TD
    OP[Operator directive] -->|8.1 preserved verbatim in substance| DIR[Campaign directive file]
    DIR -->|8.2 work orders, waved dispatch| MISSIONS[Missions REA-01..11 / EMD-REA-01..12]
    MISSIONS -->|8.3 upstream interfaces, unmodified| REA[REA - morluto/rea, pinned c6438a88]
    MISSIONS -->|8.4 isolated execution| SANDBOX[REA sandbox + engines prefix]
    MISSIONS -->|8.5 known-answer fixtures| FIX[Synthetic fixtures]
    MISSIONS -->|8.6 read-only dogfood| ESTATE[Estate histories]
    MISSIONS -->|8.7 findings appended| REG[(results/register.jsonl)]
    MISSIONS -->|8.8 reports compared, verdicts graded| CONV[Convergence]
    CONN[REA MCP connector - 200-tool allowlist] -->|8.9 stdio MCP| RUNTIME[rea-runtime - rea-agents 7.0.0]
    REA -->|8.10 file-by-file acquisition, hash-verified| LABTREE[rea-lab tree]
    MISSIONS -->|8.11 layer-20 surgery pipeline| EXPB[Experiment B]
    CONV -->|8.12 register findings - completion UNKNOWN| REGISTERS[Capability registry / KE-003 / Hypertimeline / Proof Ledger]
```

Completeness: **full** for Vibe Churn (directive + convergence read); **partial** for EMD (12/12 reports exist per ESTATE-MAP; final verdict/assembly UNKNOWN there and here) and for downstream registration (edge 8.12).

---

## 9. SkidZ

Trees: `~/workspace/skidzontheblock/` (the game; local `main @ 6f2a3bee…`, dirty 189 — CENSUS component 26: DIVERGED; remote main has advanced past the Odin-pushed tree, and the working tree is dirty), the release line at `~/workspace/skidz-release-v16/` (a top-level workspace tree — FACTORY-QUEUE, backend, client, data, dist, docs, godot, godot-assets, operator-kit, receipts, release/, tools), and `~/workspace/skidz-release-closure/`. Goal workspace: `~/workspace/goals/finish-skidz-on-the-block-at-play-cutecity-cc/`.

Identity (CENSUS #26, from in-tree `docs/RFC-001-VANITY-PRESS.md`): SkidZ is the estate's press / business card (MEMORY.md: profiles the whole estate, carries literal tie-ins to Zack's actual products) and the organelles are its machinery; the game ships through the factory's release pipeline (release worktree line v16→v19). Door: `play.cutecity.cc` serves the game (`docs/GAP-AUDIT-SHELL.md`: "door today is play.cutecity.cc serving the offline [build]"; `docs/PHASE0-EXIT-STATUS.md` records a build "swapped onto play.cutecity.cc and packaged"). Live-data leg: the TransLink repeater (§15) feeds real bus positions into the client; buses run on the real TransLink schedule (operator ruling, AGENTS.md Hall of Fame #1: spawn on the sidewalk, buses on the real schedule, cars run you over too — fix, prove, report, never escalate as a design question). People: §6's Percyphon algorithm, re-implemented in JS as `client/js/systems/charactergen.js`. Map: the Odin map at `~/workspace/skidzontheblock/odin/odin-map-city.html` — a Leaflet city-wide Vancouver map (Leaflet 1.9.4 via unpkg, dark/sat tile treatments, DTES datasets in `client/data/`: `dtes-alleys.json`, `dtes-buildings.json`, `dtes-landmarks.json`, `dtes-pois.json`, `cov-traffic-datasets.json`).

Version/freeze state — what the records read for this volume actually establish, and what they do not: the release-v16 tree exists as a full parallel tree with its own `release/` directory; remote branches include `release-v16 @ b981e530…` and `epic4-fix @ af8b252a…` (CENSUS #26). The tasking for this volume names "v19 live" and an "oldplay freeze" — **no record read for this volume establishes a v19 build, a live-v19 deployment, or an oldplay freeze by those names**; the SkidZ docs and trees searched (`docs/`, the release trees' top levels, README) contain no `v19` or `oldplay` hit. Those two items are therefore **UNKNOWN** here, with the reason stated, not padded. What IS established: the A52 compatibility defect has a proven cause (Canvas 2D boot calls a modern string method the A52's old Chromium lacks) with a fix prepared and not yet deployed, and the operator's order stands — make it compatible with shittier phones, finish the game, integrate Lucidota (ALIGNMENT_SYNTHESIS). Dogfood discipline (MEMORY.md): SkidZ dogfood is Playwright with screenshot + assertion per milestone, blind replay kept separate.

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 9.1 | Game source (`skidzontheblock/`) → release tree (`skidz-release-v16/`) | factory release pipeline; release worktree line v16→(later) | Release cut |
| 9.2 | Release tree → `dist/` build | build step inside the release tree (backend/client/godot assets composed) | Build invocation |
| 9.3 | Built game → play.cutecity.cc | deploy/swap onto the door (PHASE0-EXIT-STATUS: a build "swapped onto play.cutecity.cc and packaged") | Release promotion |
| 9.4 | TransLink repeater Worker → game client | KV SNAP read (§15, edge 15.6) | Client fetch of vehicle/trip/alert snapshots |
| 9.5 | Percyphon algorithm → `client/js/systems/charactergen.js` | JS re-implementation pinned by golden fixtures (§6, edge 6.11) | Resident generation at runtime |
| 9.6 | City data → client | static datasets in `client/data/` (DTES alleys/buildings/landmarks/POIs, CoV traffic) | Client load |
| 9.7 | Odin map → operator/player | standalone Leaflet page `odin/odin-map-city.html` over the same city data | Page open |
| 9.8 | Godot tree (`godot/`, `godot-assets/`) → game | native Godot build path (kept alongside the web client; GreenPAK rule in MEMORY.md: Godot native is the boot check for Godot projects, Playwright only for web exports) | Native build/test |
| 9.9 | Milestone → dogfood verdict | Playwright run with screenshot + assertion per milestone; blind replay separate | Milestone completion |
| 9.10 | Release tree → GitHub `skidzontheblock` | git carry (branches: main, release-v16, epic4-fix) | Push — currently DIVERGED (CENSUS #26) |

### (b) Workflow walk — a release, v16 line, source to door

Timing: **UNKNOWN** throughout — no build or deploy durations were found in the records read for this volume; none are invented. The walk is the pipeline as the trees and docs establish it.

1. **Source state:** work lands in `~/workspace/skidzontheblock/` (client JS systems incl. `charactergen.js`, backend, data, godot). Current local HEAD `6f2a3bee…` with 189 dirty entries (CENSUS #26) — a release cut from a dirty tree is exactly what the census flags.
2. **Release tree:** the release line is materialized as its own tree (`skidz-release-v16/`) carrying backend, client, data, dist, docs, godot, godot-assets, operator-kit, receipts, tools, and a `release/` directory.
3. **Build:** the tree's build composes the client into `dist/`.
4. **Swap onto the door:** the built game is swapped onto `play.cutecity.cc` and packaged (PHASE0-EXIT-STATUS precedent).
5. **Live legs at runtime:** the client fetches TransLink snapshots from the repeater (§15); residents are generated by the Percyphon-derived `charactergen.js` (§6); city geometry comes from the bundled datasets (9.6).
6. **Dogfood:** each milestone is Playwright-run with screenshot + assertion; blind replay is kept separate (9.9).
7. **Carry:** the tree is pushed to GitHub — currently DIVERGED: the Odin-pushed local tree was tree-verified on the remote (remote commit `521b2dfc`), but remote main has since advanced to `4eb3d1af` with a different tree (CENSUS #26).

### (c) Diagram

```mermaid
flowchart TD
    SRC[skidzontheblock source] -->|9.1 release pipeline| REL[skidz-release-v16 tree]
    REL -->|9.2 build| DIST[dist build]
    DIST -->|9.3 swap onto door| DOOR[play.cutecity.cc]
    REP[TransLink repeater Worker] -->|9.4 KV SNAP read| CLIENT[Game client]
    DOOR --> CLIENT
    PERCY[Percyphon algorithm] -.->|9.5 JS re-implementation, golden fixtures| CGEN[charactergen.js]
    CGEN --> CLIENT
    CITY[City datasets - client/data] -->|9.6 static load| CLIENT
    ODIN[Odin map - Leaflet page] -->|9.7 same city data| VIEW[Operator / player view]
    GODOT[Godot tree + assets] -->|9.8 native build path| SRC
    MILE[Milestone] -->|9.9 Playwright screenshot + assertion| VERDICT[Dogfood verdict]
    REL -->|9.10 git carry - DIVERGED| GH[GitHub skidzontheblock]
```

Completeness: **partial**. Wiring, release-tree shape, live legs, Odin map, and carry state are established; **v19-live and the oldplay freeze are UNKNOWN** (no record found by those names in the trees/docs searched), and no build/deploy timing exists in the records read.

---

## 10. Sun Eater

Tree: `~/workspace/sun-eater/` (18 GB, ESTATE-MAP §3.2; ~70 top-level `.md` campaign records counted for this volume, plus lane JSONL worklists/probes). Directive: `TOTAL-ASSURANCE-CLOSURE-DIRECTIVE.md` in the tree (standing execution order, Zack, 2026-12-01 ~04:14 CST, preserved verbatim in the tree and in MEMORY.md). CENSUS component 24: local `main @ 292a12d3…`, 2,125 status entries (66 M, 418 ??, 1,641 D — the deletions are the cleanup lane's verified staging removals after the Drive carry completed); GitHub state is a **GAP** — the remote holds only the "estate backup init" seed commit plus 24,855 of 24,861 blobs with no ref reaching them (rescue-tree creation blocked by 5 oversize blobs, `CARRY-RELAUNCH-REPORT.md`); the verified full copy is the Drive split set (20/20 parts MD5-verified) plus the oversize-binaries folder.

Scope (directive register table, verbatim counts): **281 estate capabilities, 225 assurance requirements, 20 accepted upstream (ADOPT/ADAPT) mechanisms, 20 adversarial defect classes, 18,264 Pain Graph research records** — overlapping registers, cross-referenced rather than added. Directive's own baseline classification of assurance closure at issuance: Satisfied 21 / Partial 107 / Missing 55 / Not integrated 40 / Unknown 2 (historical classifications requiring reconciliation against the latest integrated build). Discipline per requirement: RECOVER → RECONCILE → SPECIFY → IMPLEMENT → INTEGRATE → ATTACK → VERIFY → PROMOTE; one canonical implementation per capability; Rust; promotions only on independently reproducible evidence; missing evidence = UNKNOWN.

Measured reconciliation state (from `CLOSURE-MATRIX-REPORT.md` figures greped for this volume): the closure matrix carries 225 assurance rows (one per finding, original ID preserved) and 192 pain-class rows whose record_counts sum to 18,264; assurance findings linked to ≥1 capability: **170/225 (75.6%)**; pain classes with ≥1 mapped record: 85/192 (44.3%), records mapped overall 2,040/18,264 (11.2%); assurance rows with receipts: 46/225 (20.4%), 56 receipt entries. MEMORY.md status (Dec 1): P1 and P10 verified; P2–P8 landed/verified; P9 unparked by the operator's blanket go-ahead (condition: nothing destructive, nothing that removes functionality). Open discrepancies carried in MEMORY.md: P4 (build receipt says host-key HMAC, consolidation-3 record says Ed25519 v2); baseline OVERALL PASS still UNKNOWN (cargo registry damage). The external reviewer's score/ETAs are WITHDRAWN — never quote them. Priority order (operator): consolidation 4 → universal enforcement coverage → signed artifacts → sustained unattended adversarial dogfooding. Sun Eater's integration dogfood is also the evidence base for §3's dispatcher runs (`sun-eater/integration/baseline-receipt.json`, overall PASS; the 7 dogfood runs cited in §3/§4).

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 10.1 | Canonical registers → campaign scope | directive register table (281 / 225 / 20 / 20 / 18,264), cross-referenced, never summed | Campaign standing order |
| 10.2 | Requirement → pipeline stages | RECOVER → RECONCILE → SPECIFY → IMPLEMENT → INTEGRATE → ATTACK → VERIFY → PROMOTE, per requirement | Requirement worked |
| 10.3 | Estate implementations → requirement | search-before-build: existing estate implementation recovered/reconciled before any replacement is written | RECOVER/RECONCILE stages |
| 10.4 | Capability registry + estate reuse matrix → closure matrix | `ESTATE-REUSE-MATRIX.json` mechanism + path matching links findings to capabilities (170/225 linked) | Matrix regeneration (`CLOSURE-MATRIX-REGENERATION*.md`, ×2 on record) |
| 10.5 | Pain Graph records → pain classes | classification tranches (PAIN-CLASSIFICATION-TRANCHE1…12+ in tree) → 192 class rows, counts summing to 18,264 | Classification lanes |
| 10.6 | Lanes (L, M, N, …) → worklists / probes / validations | per-lane JSONL + MD records in tree (LANE-L grade campaign, LANE-M worklist/validation, LANE-N applicability/probes + 3 re-probe sprints 2026-12-02) | Lane dispatch |
| 10.7 | Verified work → promotion | independently reproducible evidence only; missing evidence = UNKNOWN | PROMOTE stage |
| 10.8 | Composed organism → Sun Eater integration dogfood | dispatcher runs against the guard stack (§3): 7 dogfood runs + baseline-receipt (kernel_wire 69, host_boundary 13, guardwire_graph 66, graphapp 53/57, lucidota_core 42, overall PASS) | Integration verification (P10 audit path per CENSUS #24) |
| 10.9 | Campaign tree → Drive carry | folder-split set, 20/20 parts MD5-verified + oversize-binaries folder | Backup ⇒ verified carry (operator rule) |
| 10.10 | Campaign tree → GitHub `sun-eater` | Git Data carry — **GAP**: seed commit + 24,855/24,861 blobs unreachable by any ref; 5 oversize blobs blocked rescue-tree creation | Carry relaunch (CARRY-RELAUNCH-REPORT.md) |
| 10.11 | Cleanup lane → local tree deletions | verified staging removals after the Drive carry completed (1,641 D entries) | Post-carry cleanup |

### (b) Workflow walk — closure-matrix regeneration, as recorded

Timing: **UNKNOWN** (the regeneration reports record counts, not durations, in the figures read for this volume).

1. **Inputs:** the assurance register (225 findings, original IDs preserved), the capability side (281 records via the estate reuse matrix), and the Pain classification (18,264 records → 192 classes).
2. **Link:** each assurance finding is matched to ≥1 capability via mechanism + path matching in `ESTATE-REUSE-MATRIX.json`. Result: **170/225 (75.6%) linked**; 55 findings carry no capability link in the matrix.
3. **Classify:** pain records are grouped into the 192 classes; mapped records total **2,040/18,264 (11.2%)** across 85/192 classes (44.3%) — the unmapped remainder stays unmapped, not laundered into coverage.
4. **Receipts:** assurance rows with receipt entries: **46/225 (20.4%)**, 56 entries; rows emitting a non-empty `register_note`: 34/225 (15.1%).
5. **Regenerate:** the matrix is regenerated (two regenerations on record, with pre-regeneration reports preserved — history is superseded explicitly, never silently erased), and grade/applicability reconciliations are written (`GRADE-RECONCILIATION-2026-12-01.md`, `CLOSURE-RECONCILIATION-2026-12-01.md`).
6. **Standing verdict discipline:** rows without evidence remain at their graded state; the campaign-level baseline OVERALL PASS remains **UNKNOWN** (cargo registry damage, per MEMORY.md) until independently established.

### (c) Diagram

```mermaid
flowchart TD
    REG[Canonical registers 281 / 225 / 20 / 20 / 18264] -->|10.1 scope, cross-referenced| CAMP[Sun Eater campaign]
    CAMP -->|10.2 per-requirement pipeline| STAGES[RECOVER to PROMOTE stages]
    ESTATE[Estate implementations] -->|10.3 search before build| STAGES
    REUSE[ESTATE-REUSE-MATRIX] -->|10.4 mechanism + path match, 170/225 linked| MATRIX[(Closure matrix)]
    PAIN[Pain Graph 18264 records] -->|10.5 classification tranches| MATRIX
    LANES[Lanes L / M / N] -->|10.6 worklists, probes, validations| MATRIX
    STAGES -->|10.7 promotion on reproducible evidence only| PROMO[Promotions]
    DISP[Dispatcher - composed organism] -->|10.8 integration dogfood, baseline PASS| CAMP
    CAMP -->|10.9 Drive split set 20/20 MD5-verified| DRIVE[Drive carry]
    CAMP -->|10.10 GitHub carry - GAP, blobs unreachable| GH[GitHub sun-eater]
    CAMP -->|10.11 verified staging removals| CLEAN[Cleanup lane deletions]
```

Completeness: **full** for scope, discipline, matrix state, and carry state; **partial** for final closure (baseline OVERALL PASS UNKNOWN; P4 discrepancy open).

---

## 11. Louisiana

Skill: `~/workspace/custom-skills/louisiana/SKILL.md` (read in full for this volume). Programme home: `~/workspace/OPERATION-LOUISIANA/` — `baseline-bundle.zip` (the converged Polaris Omega package as received, sha256 `ba7c3147…`, frozen, never modified), `src/` (the working copy; a Cargo workspace — members visible in the tree include babel, graphapp, ke003-wire, lowland, luci2ota-bin/core/forge/layer2/layer3/layer4/runtime, router-capindex, router-compose, router-core, router-empirical, tiny-watchers), `redteam/` (Lane A workflow + Lane B verifier reports and the executable counterexample corpus, preserved permanently), `receipts/` (fix-lane reports + `before-fix-lane*/` before-state copies preserved before every edit), `workflows/` (the six capability definitions + the composed loop), `ROUTER-ESTATE-INVENTORY.md`. Goal record: `~/workspace/goals/louisiana-audit-full-workspace-snapshot-and-repo-map/` (the audit/snapshot goal; the programme itself is run from the skill + workflows, per the skill's own instruction: "run them from there; do not re-derive this procedure from chat history").

Prime directive (skill): build an engineering machine that happens to have access to intelligence. The deterministic engine is the engineer; the LLM is a replaceable component whose output is **data, not authority** — it never grants permissions, never declares its own proposals verified, never modifies routing or acceptance policy, never circumvents resource limits, never suppresses contradictory results. The common defect across every Louisiana finding is **self-certification**; the ten Order-002 invariants (skill, verbatim in substance) ban it at the smallest shared enforcement boundary: no proposal controls its acceptance policy; no producer certifies its own output; no receipt establishes authority by structural validity alone; no workflow reaches verified completion without every mandatory verification obligation; no missing evidence becomes affirmative evidence; no aggregation silently discards contradictory evidence; no padding changes the measured dependence on inference; no verification passes vacuously; no untrusted model output directly authorizes a state mutation; no component alters the conditions of its own promotion. 95/5 is **measured, not counted** (model invocations, generated tokens, model-dependent decisions, model-dependent execution time, authority-bearing decisions reported separately; a policy cap of 0 rejects any model proposal at any scale). Receipts bind claim, input digest, output digest, verifier identity+version, policy version, execution identity, evidence — in-toto Statement v1 layout; single-use per execution identity.

The six capabilities are durable workflow definitions in `workflows/` (`attack.json`, `repair.json`, `counterattack.json`, `reduce.json`, `verify.json`, `promote.json`, composed by `louisiana-loop.json`), each a `luci2ota-layer2` WorkflowSpec plus an `x-louisiana` extension. The skill states the cycle two ways — the capability list order (ATTACK → REPAIR → COUNTERATTACK → REDUCE → VERIFY → PROMOTE) and the summary line "REPAIR → ATTACK → REDUCE → VERIFY → PROMOTE → REPEAT: counterexample first, then the adversarial half (attack, counterattack), then reduction, then independent verification, then evidence-bound promotion" — recorded here as written; the loop terminates honestly (UNKNOWN, DISPROVEN-for-now, or budget exhausted) and never manufactures work.

Standing facts (skill, not to be rediscovered): the converged build's foundations were rated **6.5/10** (Nov 29, 2026); Lane A proved 11 executable counterexamples against the workflow layer (`redteam/workflow-counterexamples.rs`); Lane B proved 13 verifier findings; the converged graphapp silently lost kernel-bench's PERMISSION-01 gate (§5, edge 5.8); the routing organ does not exist yet and is the principal deliverable once the trust boundary survives; workflow-db holds 14,508 workflows (hashes + occurrence pointers only); the capability registry's contracts were too thin to route on (137 entries at skill-writing time). House rules: Rust only; cargo always under `systemd-run --scope`; never build in `/tmp`; disk gate 20 GB free, RAM gate ~800 MB free; no destructive git operations, ever. Louisiana's DOOMSDAY-gate state: **PENDING** — no closure receipt (§7, measured 2026-12-06T00:26:30Z). Whether the Louisiana *gate* (a separate freeze question in estate memory: "the Louisiana gate can be frozen; workflow execution cannot yet be certified," with decision-gated remaining items) has since closed is **UNKNOWN** from the records read for this volume.

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 11.1 | Baseline bundle → working copy | `baseline-bundle.zip` (frozen, sha256 `ba7c3147…`) copied to `src/`; all building happens in `src/`, never in the baseline | Programme start |
| 11.2 | Component with a consequential claim → ATTACK | `workflows/attack.json` under the governor-pinned policy; executable counterexamples; grades PROVEN / DISPROVEN / UNKNOWN from executed fixtures + independent oracles only | Any consequential claim; first against anything newly built or converged |
| 11.3 | DISPROVEN claim + reproducing fixture → REPAIR | `workflows/repair.json`; counterexample-first standard (below) | Fixture reproduces |
| 11.4 | Every repair → COUNTERATTACK | `workflows/counterattack.json`; attacks the correction, the red team's own fixtures, and the acceptance criteria; a confirmed self-certification breach blocks promotion absolutely | Repair complete — without exception, before anything downstream |
| 11.5 | Counterattack-clean state → REDUCE | `workflows/reduce.json`; stronger guarantees, less code, fewer privileged interfaces, invalid states unrepresentable; any verdict change across a reduction reverts it | Counterattack clean |
| 11.6 | Reduced state → VERIFY | `workflows/verify.json`; fresh context, primary artifacts: full suite + full fixture corpus + named invariant probes + bounded state-space exploration + measurement recomputation; the report states its verification boundary | Pre-promotion |
| 11.7 | VERIFY receipt (PROVEN, complete obligation coverage) → PROMOTE | `workflows/promote.json`; selective commit by explicit path list, signed artifacts, registry update as a PENDING-CHAIN draft, ledger payload — never on green tests alone | Verify passes with complete coverage |
| 11.8 | Before-state → `receipts/before-*/` | originals copied with digests before any edit; baselines never modified | Every repair |
| 11.9 | Killed counterexample → permanent regression fixture | the fixture joins the corpus; the full pre-existing suite + full redteam corpus re-run on every fix (zero silent capability loss) | Repair verified |
| 11.10 | Need → reuse shelf before any build | search order: capability registry → estate indexes (ALGO-INDEX / TOOL-INDEX) → IX → estate source; a registry hit must be wired, not reimplemented (shelf: ref-replay-registry, ref-hash-seal, ref-typed-hash, ref-typed-commit, ref-policy-gate, ref-evidence-gate, ref-epistemic-gate, ref-verified-context, ref-ledger-append, ref-keystore, ref-credential-broker, organelle/claim-reconciler, proof-ledger-wsign) | Any build decision |
| 11.11 | Model proposal → deterministic engine | proposal points only; output is data, not authority; policy cap 0 rejects any proposal at any scale | Named proposal points |
| 11.12 | The six workflows → composed loop | `workflows/louisiana-loop.json` composes the six WorkflowSpecs | Programme execution |

### (b) Workflow walk — one defect through the full loop (Lane A/B pattern, as the skill prescribes)

Timing: **UNKNOWN** — the skill and workflow definitions record obligations and verdicts, not durations; the 6.5/10 rating is dated Nov 29, 2026, and no per-stage timing is recorded. Nothing is invented.

1. **ATTACK:** the component (say, the converged workflow layer) is run against the counterexample corpus. Lane A's historical result: the flat `WorkflowSpec` wearing a DAG's name, the self-set AI cap, the floor-division cap-0 bypass, the padding game, shared and unbound verification — all charges PROVEN, 11 executable counterexamples preserved in `redteam/workflow-counterexamples.rs`.
2. **Preserve:** before any edit, originals are copied to `receipts/before-fix-lane*/` with digests (11.8).
3. **REPAIR:** the smallest correct change at the smallest shared enforcement boundary — e.g. the cap enforced where caps are interpreted, not patched per consumer. The fix must kill the fixture; the full pre-existing suite must still pass; the full redteam corpus is re-run (a fix may resurrect an older defect) (11.9).
4. **COUNTERATTACK:** the repair itself is attacked — the correction, the fixtures, and the acceptance criteria. A confirmed self-certification breach here blocks promotion absolutely (11.4).
5. **REDUCE:** machinery is removed where the guarantee survives without it; if any verdict changes across the reduction, the reduction is reverted (11.5).
6. **VERIFY:** in a fresh context, from primary artifacts — full suite, full corpus, invariant probes, bounded state-space exploration (ordering, duplication, omission, replay, substitution, stale evidence, concurrency, policy changes), measurement recomputation (95/5 measured across its five separate quantities). The report states what was NOT checked (11.6).
7. **PROMOTE:** only on a PROVEN verify receipt with complete obligation coverage — selective commit by explicit path list, signed artifacts, registry update as a PENDING-CHAIN draft, ledger payload (11.7). Failed/cancelled/disputed/inconclusive workflows terminate honestly in their own states, never as success.

### (c) Diagram

```mermaid
flowchart TD
    BASE[baseline-bundle.zip - frozen] -->|11.1 copied, never edited| SRC[OPERATION-LOUISIANA/src workspace]
    CLAIM[Component with consequential claim] -->|11.2 attack.json| ATTACK[ATTACK]
    ATTACK -->|11.3 DISPROVEN + reproducing fixture| REPAIR[REPAIR]
    BEFORE[Before-state originals] -->|11.8 copied with digests| RECEIPTS[(receipts/before-*)]
    REPAIR --> BEFORE
    REPAIR -->|11.4 without exception| COUNTER[COUNTERATTACK]
    COUNTER -->|11.5 clean state| REDUCE[REDUCE]
    REDUCE -->|11.6 fresh context, primary artifacts| VERIFY[VERIFY]
    VERIFY -->|11.7 PROVEN + complete coverage only| PROMOTE[PROMOTE]
    REPAIR -->|11.9 killed fixture becomes regression| CORPUS[(Redteam counterexample corpus)]
    NEED[Build need] -->|11.10 registry, indexes, IX, source| SHELF[Reuse shelf - wire, never reimplement]
    MODEL[Model proposal] -->|11.11 data, not authority; cap 0 rejects| ENGINE[Deterministic engine]
    LOOP[louisiana-loop.json] -->|11.12 composes| ATTACK
```

Completeness: **full** for the procedure and standing facts (skill read in full); **partial** for current programme state (DOOMSDAY-gate receipt absent → PENDING; gate-freeze/certification items decision-gated, status UNKNOWN from records read).

---

## 12. Training-data converter

Tree: `~/workspace/training-data/` — converter (`converter/`), the store, `staging/`, `clean/`, the Adaption package (`adaption/`: `sft.jsonl`, `dpo.jsonl`, `MANIFEST.json`, `RUN-SHEETS.md`, `emit_adaption.py`), salvage tooling (`salvage_dump.py`, `salvage_finalize.py`, `salvage_gate.py`, `gate_parallel.py`), `manifest.json`, `scrub-report.json`, `gate-report.txt`. Goal: `~/workspace/goals/estate-training-data-converter/` — its GOAL.md defines the converter as "a standalone, deterministic program" with no organelle dependency (CENSUS, UNRESOLVED candidates: whether it is a factory component at all is an operator/registry question, left open there and here).

Numbers (all measured, from `training-data/MANIFEST.md` and `adaption/MANIFEST.json`, both read for this volume; config sha256 `c004c1d56bd6ea48eb0afa739f6d8778652c7b6556381a719f95e720a64d5bcd`): converter run completed all **1,035 sources**; **489,039 records stored** (the run's own manifest header says 488,846 records written before the abort — the two figures are both in the records: 489,039 is the finalized store total in `adaption/MANIFEST.json` converter_totals `rows_stored`, and the discrepancy is recorded here rather than smoothed over); label rows 30,853; examples 8,830. The run then **aborted at VACUUM on a transient disk-full** (`/tmp` is a 512 MB tmpfs — ESTATE-MAP §3.1 records this incident); finalization (dump, GATE, manifest) was completed by salvage tooling using the converter's own gate patterns and formats, gate counts sharded over identical bytes and summed. Per-source files_seen/read tables died with the converter process and are not reconstructed; per-source stored counts were parsed from `refresh-run3.log` (run 4).

The scrub gate: **GATE PASSED — zero credential-shape hits** across 17 patterns (sk-, ghp_/gho_/ghu_/ghs_/ghr_, github_pat_, cfut_, bb_live_, dc_live_, Bearer tokens, JWT shape, AKIA, AIza, xox*, nvapi-, gsk_, hf_, SendGrid, password/api-key assignments — `gate-report.txt`, every pattern 0 hits). Captured secrets in the recovery dump: 3,016 — the dump (`recovery-secrets.*.jsonl`) is the capture channel itself and is EXCLUDED_FROM_SWEEP by design.

Emission (`emit_adaption.py 1.0`): split rule = `sha256(example_id) mod 10` → 0–6 train, 7–8 calibration (dev), 9 holdout (excluded from the package, seals verified — `holdout_seals_verified: true`). **SFT: 7,064 lines**, 7,761,172 B, sha256 `1b83357a…`; families: agent-tasks 5,951 emitted (of 7,455 in; 801 holdout-excluded, 499 empty-excluded, 204 label-excluded), receipts 188, pain-disposition 815, cy-traces 48, fix-episodes 45, nim-calls 17. **DPO: 40 lines**, 38,116 B, sha256 `cbdf508c…`; pairs found 47 across families (agent-tasks 24 → 20 emitted, cy-traces 22 → 19, skidz-defect-fix 1 → 1, rea-register 0). The package is also on Drive, MD5-verified (ESTATE-MAP §1(d)).

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 12.1 | Estate sources (1,035) → converter | deterministic ingestion into the store (input families: ledger records, agent records, musedb staging, per CENSUS) | Converter run |
| 12.2 | Store → labelled examples | labelling pass: 30,853 label rows over 489,039 stored records → 8,830 examples in 6 families (agent-tasks, cy-traces, fix-episodes, nim-calls, pain-disposition, receipts) | Conversion |
| 12.3 | Captured secrets → recovery dump | capture channel diverts credential-shaped content to `recovery-secrets.*.jsonl` (3,016 captures); the dump is excluded from the gate sweep by design | Ingestion |
| 12.4 | Examples → scrub gate | 17 credential-shape patterns over the emitted bytes; any hit fails the gate | Pre-emission |
| 12.5 | Gate failure / disk-full abort → salvage path | `salvage_dump.py` / `salvage_gate.py` / `salvage_finalize.py` / `gate_parallel.py` re-run the converter's own gate patterns and formats over identical bytes (sharded, summed) | Converter abort at VACUUM (transient disk-full) |
| 12.6 | Gated examples → emitter | `emit_adaption.py`: deterministic split by `sha256(example_id) mod 10` (train 0–6, calibration 7–8, holdout 9 excluded, seals verified) | Emission |
| 12.7 | Emitter → `sft.jsonl` / `dpo.jsonl` | SFT 7,064 lines; DPO 40 lines (pairs only where a preference pair exists) | Emission |
| 12.8 | Package → Drive | MD5-verified copy (ESTATE-MAP §1(d)); zip `adaption-sft-dpo-dec5.zip` in tree | Delivery (Dec 5 package) |
| 12.9 | Run → manifests | `manifest.json` + `MANIFEST.md` + `adaption/MANIFEST.json` record totals, per-family counts, hashes, and the run's own caveats (dead per-source tables disclosed, not reconstructed) | Finalization |

### (b) Workflow walk — the Dec 5 run, abort and salvage included

Timing: **UNKNOWN** — the run logs (`refresh-run*.log`, `rerun*.log`, `gate-parallel*.log`) exist in the tree but no wall-clock totals were read for this volume; the counts below are the measured record.

1. **Ingest:** the converter processes all 1,035 sources → 489,039 records stored; 3,016 credential-shaped captures are diverted to the recovery dump, never into examples (12.3).
2. **Label + build examples:** 30,853 label rows → 8,830 examples across the 6 families (12.2). (The header figure 488,846 vs the finalized 489,039 is disclosed in §12's preamble.)
3. **Abort:** the run aborts at VACUUM on a transient disk-full. Per-source files_seen/read tables die with the process.
4. **Salvage:** the salvage tools finalize dump, GATE, and manifest using the converter's own gate patterns and formats; the gate is sharded over identical bytes in parallel (`gate_parallel.py`) and the counts summed — same totals, parallel wall-clock (12.5).
5. **Gate:** 17 patterns × the emitted bytes = **0 hits — GATE PASSED** (12.4). The recovery dump is excluded from the sweep as the capture channel itself.
6. **Emit:** `emit_adaption.py` applies the hash split; holdout (mod 10 = 9) is excluded with seals verified (939 holdout examples across families in SFT accounting: 801 + 18 + 4 + 3 + 90 + 23). Output: `sft.jsonl` 7,064 lines / 7,761,172 B / sha256 `1b83357a…`; `dpo.jsonl` 40 lines / 38,116 B / sha256 `cbdf508c…` (12.6, 12.7).
7. **Deliver:** the package is copied to Drive, MD5-verified; manifests record every total and the run's caveats (12.8, 12.9).

### (c) Diagram

```mermaid
flowchart TD
    SOURCES[Estate sources - 1035] -->|12.1 deterministic ingestion| STORE[(Converter store - 489039 records)]
    STORE -->|12.2 labelling, 30853 rows| EXAMPLES[Examples - 8830, 6 families]
    STORE -->|12.3 capture channel| DUMP[(Recovery dump - 3016 captures, gate-excluded)]
    EXAMPLES -->|12.4 17 patterns, 0 hits| GATE[Scrub gate - PASSED]
    ABORT[Converter abort at VACUUM - disk-full] -->|12.5 salvage with converter's own patterns| GATE
    GATE -->|12.6 hash split, holdout sealed out| EMIT[emit_adaption.py]
    EMIT -->|12.7 SFT 7064 lines| SFT[sft.jsonl]
    EMIT -->|12.7 DPO 40 lines| DPO[dpo.jsonl]
    SFT -->|12.8 MD5-verified copy| DRIVE[Drive package]
    DPO -->|12.8 MD5-verified copy| DRIVE
    EMIT -->|12.9 totals + caveats recorded| MANIFESTS[manifest.json + MANIFEST.md]
```

Completeness: **full** (counts, gate, split rule, abort and salvage all on record; the 488,846 vs 489,039 discrepancy is disclosed, not resolved — resolving it would require the dead per-source tables).

---

## 13. estate-backup

Tree: `~/workspace/estate-backup/` — Rust orchestrator (`src/main.rs`, binary at `bin/estate-backup`, stable path for triggers, refreshed from `target/release` on every build), `registry.json`, `registry-backups/`, `drivers/` (Git Data driver `gh_push.py`, Drive driver), `quarantine/`, `sweep.lock`, `sweep.log`, `sweep-trigger.log`, `sweep-state.json`, tests. Docs read for this volume: `README.md` (the policy as code), `FIX-REPORT.md`, plus `RED-TEAM.md`, `GATE-EXTENSION-REPORT.md`, `UNFREEZE-REPORT.md`, `TERMINAL-STATE-CHECK-2026-12-05.md` in tree. Origin: operator directive 2026-12-05 01:13 MST — "we CODE our policies so they HAPPEN." Policy source rules: MEMORY.md — BACKUP ⇒ DELETE LOCAL + ALL TREES TO GIT (only finished work; >100 MB binaries stay on Drive), and the ESTATE-BACKUP SECRET-GATE EXCLUSION (memory/ledger-class trees excluded from the digest-shaped pattern class; fixture-shaped `sk-` strings under 32 chars total exempt per match — full-length key shapes still fail closed; tests 112/112 per MEMORY.md; the FIX-REPORT's earlier mock suite was 90/90).

State (FIX-REPORT): the mandated red-team fixes are implemented and re-proven by one REAL end-to-end carry (not mocks); **no real programme has been marked DONE** — the production registry holds its 22 seeded jobs, every tree REGISTERED. All proof runs used fixture trees and test-tagged ledger entries (`ESTATE_BACKUP_TEST=1`). Per-tree states: `REGISTERED → PUSHING → VERIFIED → QUARANTINED → DELETED`, or `FAILED` (with evidence, fail count, next-retry time).

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 13.1 | Job → registry | registration: name, ALL local trees (dirty and orphaned included), GitHub repo target, Drive folder target (`registry.json`; every successful load writes a versioned copy to `registry-backups/`, newest 10 kept; corrupt registry recovered from newest valid backup, recovery ledgered) | `estate-backup` register |
| 13.2 | Registry save → eventd | one line appended per registry save to `sweep-trigger.log`; the `estate-backup-registry` eventd watch (file watch, debounce 30 s) fires on it — deliberately NOT on `registry.json` itself: the registry is replaced by atomic rename, an inotify watch on it would sit on an unlinked inode after one rename-over and never fire again (observed live 2026-12-05, exactly one fire per daemon arm) | Registry save (registration, mark-done, any state transition) |
| 13.3 | eventd watch → sweep | DETACHED launch: `setsid nohup bin/estate-backup sweep >> sweep.log 2>&1 < /dev/null &` (watch action timeout 1,800 s does not bound the detached sweep) | Watch fire |
| 13.4 | Sweep → single-flight gate | exclusive flock on `sweep.lock` for the whole run; a second sweep is a clean no-op ("another sweep holds the lock; skipping") — this is what makes the watch safe against the tool's own registry writes | Sweep start |
| 13.5 | Job marked DONE → carry | `estate-backup mark-done --job NAME` sets the job DONE; only DONE jobs carry | Operator/tool action |
| 13.6 | Tree → secret gate | before any carry, every file that would leave the machine is scanned by `~/workspace/bin/secret-scrub.py` (the checkpoint-compute.sh standard) in chunks of 400 files, with the operator's exclusions (memory/ledger class; fixture `sk-` < 32 chars); a trip, a scanner error, or a missing scanner = FAILED, fail-closed, before a single byte is uploaded; scan count recorded in the tree's evidence | Carry start, per tree |
| 13.7 | Tree (≤100 MB files) → GitHub | Git Data driver: blob objects (returned SHA must equal local blob SHA-1), hierarchical tree objects (expected root tree SHA computed locally, checked at every level), commit, fast-forward-only ref update — never force; final read-back compares mode as well as SHA per path (100644 / 100755 / 120000) | Gate passes |
| 13.8 | Tree (>100 MB files, or repo-less jobs) → Drive | Drive driver; verification by size + MD5 read back from the uploaded file's own metadata | Gate passes |
| 13.9 | Carry → VERIFIED / FAILED | git: per-blob SHA + tree SHA + mode read-back; Drive: size + MD5. Unverified = not backed up: state stays FAILED, nothing deleted, failure reported loudly (exit 2 + ledger entry) | Carry end |
| 13.10 | GitHub rate-limit response → whole sweep | halts the sweep immediately (backup.py's RateLimitStop rule) | Rate-limit response mid-sweep |
| 13.11 | FAILED tree → retry | exponential backoff: 30 min doubling, capped at 24 h, recorded per tree; identical repeat failures do not re-ledger (dedupe by error); blobs the remote already holds are never re-uploaded | Next sweep after `next_retry` |
| 13.12 | VERIFIED tree (job 100% verified) → quarantine | move (rename) into `quarantine/<job>/<tree>-<epoch>`, state QUARANTINED — only after hard guards re-checked immediately before the move: job marked DONE; verification total (no partial); no active-work marker (`.lane-active` file — written by the tool's own `lane-begin`/`lane-end` — and no live process whose cwd is inside the tree, checked via `/proc`); never `~/workspace/eventd`, `~/ledger`, `~/memory`, nor any tree that is/contains/sits inside one — hard-coded, not config | Sweep over a fully verified DONE job |
| 13.13 | Quarantined tree → DELETED | permanent deletion only in a LATER sweep, and only after that sweep re-verifies the remote state against the quarantined copy (git: driver `--verify-only`, mode + SHA per path; Drive: metadata re-read per file); live-process-cwd guard re-checked against the quarantine path before the purge | Later sweep |
| 13.14 | Tool → ledger | the tool itself appends via `~/ledger/ledger.py append`, actor `estate-backup-tool`: registered, marked-done, push-start, verified, failed, rate-limit-stop, delete-blocked, quarantined, deleted, registry-recovered | Every action |
| 13.15 | Crashed sweep → resume | per-tree state persisted to the registry after every transition; a tree left in PUSHING is simply carried again; a sweep over a completed job is a no-op (does not even rewrite the registry) | Next sweep |

### (b) Workflow walk — the FIX-REPORT's real proof carry, end to end

Timing: **UNKNOWN** (the FIX-REPORT records byte counts and verdicts, not durations).

1. **Fixture job** registered with a fixture tree (test-tagged, `ESTATE_BACKUP_TEST=1`); registry save appends to `sweep-trigger.log` (13.2).
2. **Sweep fires** via the eventd watch (debounce 30 s), detached; flock taken (13.3, 13.4). Mock S13 separately proves the second-sweep no-op while the lock is held externally.
3. **Secret gate:** the fixture's files are scanned in 400-file chunks (13.6). Mock S14 proves the fail-closed half: a planted `ghp_` token fails the tree before any upload.
4. **Carry (C-01/C-02 proof):** the Git Data driver carries the tree, including a **2,109,497-byte file** as a blob (past the old ~1 MB Contents ceiling); the returned blob SHA equals the local SHA-1; the fixture's executable lands on the remote at mode **100755**, confirmed by independent read-back in the proof script, not via the driver; the restored copy is executable (13.7).
5. **Verify:** mode + SHA read-back per path → tree VERIFIED (13.9).
6. **Quarantine guard cycle (mock S10, full cycle):** with the job DONE and the tree VERIFIED, a tool-written `.lane-active` marker blocks the quarantine move; `lane-end` removes it; the tree then completes to DELETED through the two-sweep path (13.12, 13.13).
7. **Suite state after the fix pass:** mocks 90/90 (was 43/43 against the broken tool); binary `bin/estate-backup` sha256 `1115c8c8…`, identical to `target/release/estate-backup`, builds `--offline`. (MEMORY.md later records the gate-extension tests at 112/112.)
8. **Production state, unchanged by the proofs:** 22 seeded jobs, every tree REGISTERED, nothing marked DONE — the policy is armed and proven on fixtures; no real programme has flowed through it yet.

### (c) Diagram

```mermaid
flowchart TD
    JOB[Job + all trees + targets] -->|13.1 registration| REG[(registry.json + registry-backups)]
    REG -->|13.2 one line per save| TRIG[sweep-trigger.log]
    TRIG -->|13.3 eventd watch, debounce 30s, detached| SWEEP[estate-backup sweep]
    SWEEP -->|13.4 flock sweep.lock, else no-op| SWEEP
    DONE[mark-done] -->|13.5 DONE jobs only| SWEEP
    SWEEP -->|13.6 secret-scrub.py, 400-file chunks, fail-closed| GATE[Secret gate]
    GATE -->|13.7 Git Data, SHA + tree + mode verified| GH[GitHub repo]
    GATE -->|13.8 over 100MB or repo-less, size + MD5 verified| DRIVE[Drive folder]
    GH -->|13.9 unverified = FAILED, nothing deleted| STATE[Tree state]
    DRIVE -->|13.9 unverified = FAILED| STATE
    GH -->|13.10 rate-limit halts whole sweep| SWEEP
    STATE -->|13.11 FAILED: backoff 30m doubling to 24h| SWEEP
    STATE -->|13.12 VERIFIED + guards re-checked| QUAR[Quarantine]
    QUAR -->|13.13 later sweep re-verifies remote, then purge| DEL[DELETED]
    SWEEP -->|13.14 tool appends own receipts| LEDGER[(Ledger - actor estate-backup-tool)]
    SWEEP -->|13.15 per-tree state persisted, resumable| REG
```

Completeness: **full** (policy, gate, carry, quarantine, and proof state all on record; production use not yet started — 22 jobs REGISTERED).

---

## 14. Telemetry

Tree: `~/workspace/telemetry/` — producer `checkpoint.py`, presenter `presenter.py`, `metrics.json`, dashboards (`dashboard-*.md`, a near-hourly series from 2026-12-01T14:11Z through 2026-12-06T00:05:49Z in the listing read for this volume), `checkpoints/` (ZIPs), `presenter-out/` (`post.md`, `attachment.txt`), canonical unit copies in `systemd/`, regression tests `test_checkpoint_regressions.py`, consolidation records `METRICS-CONSOLIDATION*.md`. Goal + cron definitions: `~/workspace/goals/estate-telemetry-and-build-checkpoints/` (presenter cron definition read in full for this volume; watermark at `hidden_files/last-presented.txt`).

Doctrine (MEMORY.md, telemetry model-independence): hourly telemetry production is fully deterministic — any recurring deterministic operation unnecessarily invoking a model is an architectural defect. Production and presentation are separate programs; the presenter never regenerates.

Established in ESTATE-MAP §2.3/§2.7 and built on: the producer is the systemd timer `estate-telemetry.timer` (OnCalendar `*:05:00`, Persistent=true — unit file read for this volume) → `estate-telemetry.service` (oneshot, `python3 ~/workspace/telemetry/checkpoint.py`, WorkingDirectory `~/workspace/telemetry`, output appended to `systemd-run.log`; service description verbatim: "deterministic; no model in collection, calculation, or record"). At ESTATE-MAP census the timer was loaded/active/waiting and the service inactive/dead between runs (normal for oneshot). **Boot-scoped caveat (MEMORY.md correction, Dec 2, 2026):** the timer is NOT durable across VM replacements — units were gone after a replacement and the 04:05 UTC checkpoint on Dec 2 never happened; units were reinstalled from the preserved workspace copies and the timer re-enabled. The `telemetry-timer-guard` hook (180 s poll, §1 edge 1.14) guards/reinstalls it.

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 14.1 | systemd timer → telemetry service | `estate-telemetry.timer` OnCalendar `*:05:00`, Persistent=true (missed runs catch up) | Hourly at :05 UTC |
| 14.2 | Service → `checkpoint.py` | oneshot ExecStart, deterministic Python, no model in collection, calculation, or record | Timer fire |
| 14.3 | checkpoint.py → dashboard + metrics + ZIP | writes `dashboard-<ts>.md`, updates `metrics.json`, produces the checkpoint ZIP in `checkpoints/` | Each run |
| 14.4 | Workspace unit copies → installed units | canonical copies in `~/workspace/telemetry/systemd/` are the restore source after VM replacement (installed copies in `/etc` do not survive) | Replacement / reinstall |
| 14.5 | `telemetry-timer-guard` hook → timer | guard/reinstall check | 180 s poll |
| 14.6 | Presenter cron (1 h) → `presenter.py` | the cron is a coded transport, not an agent narrative: run the program, read its outputs, post verbatim, mark presented (definition file, read in full) | Hourly interval (America/Edmonton anchor in the definition) |
| 14.7 | presenter.py → decision | deterministic decision from dashboards + ZIPs + watermark: PRESENT (newest dashboard has a matching ZIP and is newer than the watermark → post.md is the dashboard, verbatim) / ZIP_DEFERRED (newer checkpoint produced but its ZIP deferred → notice naming both timestamps; production is NOT called stale for a missing ZIP) / STALE (newest produced checkpoint > 75 min old → failure notice) / CURRENT (nothing newer than the watermark) / NO_DASHBOARDS | Presenter run |
| 14.8 | presenter.py → `presenter-out/` | writes `post.md` (message text, verbatim, ready to send) + `attachment.txt` (ZIP path or NONE); the only write the program ever makes to state is the watermark, via `--mark-presented` | Presenter run |
| 14.9 | Transport → chat | post `post.md` VERBATIM — every character, no additions, no commentary, no recomputed numbers; attach the named ZIP in the same message when `attachment.txt` is not NONE | PRESENT decision |
| 14.10 | Transport → watermark | only when the program printed PRESENT and the post was delivered: `presenter.py --mark-presented <timestamp>` | After delivery |
| 14.11 | Presenter → checkpoint.py | **NO EDGE — by rule.** The presenter never runs checkpoint.py, never edits metrics/dashboards/the watermark by hand (definition file, emphatic) | — (forbidden edge, recorded so the map shows the absence is deliberate) |
| 14.12 | Decide audit → presenter | **NO EDGE — suspended.** Operator order 2026-12-01: do NOT run `decide_audit.py`, do NOT call the Decide API, do NOT print a DECIDE AUDIT line (cron definition) | — (suspended edge) |

Scheduler-registration caveat carried from ESTATE-MAP §2.3: the presenter job did not appear in the `cron.list` output of the census run — its presence is proven by its definition file; its scheduler registration state was UNKNOWN from that run's evidence. Nothing read for this volume settles it further.

### (b) Workflow walk — one hourly cycle, :05 to posted

Timing is the schedule itself (measured as designed and as evidenced by the dashboard series); presenter decision thresholds are from `presenter.py`'s own docstring.

1. **:05 UTC:** `estate-telemetry.timer` fires the oneshot service (14.1, 14.2). Persistent=true means a run missed while the machine was down fires on catch-up rather than vanishing.
2. **Production:** `checkpoint.py` collects, calculates, and records deterministically — no model anywhere in the path — and writes `dashboard-<ts>.md`, `metrics.json`, and the checkpoint ZIP (14.3). The dashboard filename series in the tree (hourly, :05-stamped, Dec 1–6) is the run's own evidence that this cadence held, with the Dec 2 04:05 UTC gap standing as the recorded exception that proved the boot-scoped caveat.
3. **Presentation (separate program, separate hour-tick):** the presenter cron runs `presenter.py` (14.6). The program compares the newest dashboard against the watermark and its ZIP (14.7):
   - matching ZIP + newer than watermark → **PRESENT**: `post.md` is the dashboard verbatim;
   - ZIP missing/deferred → **ZIP_DEFERRED** notice naming both timestamps (production is not called stale);
   - newest produced checkpoint > **75 minutes** old → **STALE** failure notice;
   - nothing newer → **CURRENT** (no post).
4. **Transport:** the cron posts `post.md` verbatim with the ZIP attached when named (14.9) — the transport adds nothing, recomputes nothing.
5. **Watermark:** only after a delivered PRESENT post, `--mark-presented <timestamp>` advances the watermark (14.10) — the presenter's only state write.
6. **Failure shape:** if the timer's units were wiped by a VM replacement, step 1 silently does not happen; the presenter's STALE branch (>75 min) is what surfaces it, and the timer-guard hook (180 s) is the repair path (14.5).

### (c) Diagram

```mermaid
flowchart TD
    TIMER[estate-telemetry.timer - OnCalendar *:05 UTC] -->|14.1 hourly fire, Persistent| SVC[estate-telemetry.service - oneshot]
    SVC -->|14.2 ExecStart, no model| CHK[checkpoint.py]
    CHK -->|14.3 dashboard + metrics + ZIP| OUT[(Dashboards / metrics.json / checkpoints)]
    COPIES[Workspace systemd copies] -->|14.4 restore source after VM replacement| TIMER
    GUARD[telemetry-timer-guard hook 180s] -->|14.5 guard / reinstall| TIMER
    CRON[Presenter cron 1h] -->|14.6 run program only| PRES[presenter.py]
    PRES -->|14.7 PRESENT / ZIP_DEFERRED / STALE / CURRENT| DEC[Decision]
    DEC -->|14.8 post.md + attachment.txt| POUT[(presenter-out)]
    POUT -->|14.9 post verbatim + ZIP attached| CHAT[Chat]
    CHAT -->|14.10 mark-presented after delivery| WM[(Watermark)]
    PRES -.->|14.11 never runs checkpoint.py - forbidden edge| CHK
    PRES -.->|14.12 Decide audit suspended - no edge| DECIDE[Decide API]
```

Completeness: **full** for producer, presenter, and the boot-scoped caveat; **partial** on one point — the presenter cron's scheduler registration state (UNKNOWN per ESTATE-MAP, unsettled here).

---

## 15. TransLink (poller + repeater)

Trees: `~/workspace/translink-repeater/` — Worker sources (`worker.js`, `worker-main.js`, `gtfsrt.js`, `wrangler.toml`, `build.sh`, `decode-once.mjs`, `test-decode.mjs`), the VM-side poller (`poller.py`, `poller.log`, `poller.pid`), `README.md`. Worker: `https://translink-repeater.cutecity.workers.dev`. Established in ESTATE-MAP §2.6 and built on; `poller.py`'s own docstring (read for this volume) is the primary source for the poller leg and is quoted in substance.

The core diagnosis (Dec 4, 2026, poller docstring): the Worker's own fetch to `gtfsapi.translink.ca` returns **403** (empty body, Server: cloudflare) for every parameter-case / User-Agent variant tried, while the same key fetched through the Secure Vault surrogate route returns **200** and decodes cleanly. Hence the split architecture below. The TransLink API key is never present in the poller process: `dynamic_credentials` returns an `hsurr:` surrogate, Sentinel substitutes the real key on egress to `gtfsapi.translink.ca`, and nothing in the poller logs URLs. The durable fix on record: a poller on a residential-IP host feeding the same ingest endpoint — only the poller's fetch side moves. At ESTATE-MAP census, no poller process was visible in `ps` — running state UNKNOWN/down at census instant. Consumer: the SkidZ client (§9, edge 9.4) — the game client needs no changes from the poller arrangement, because the Worker stores snapshots in the same KV it serves from, in the same JSON shape `worker-main.js` writes.

### (a) Edge list

| # | Edge (A → B) | Mechanism | Trigger |
|---|---|---|---|
| 15.1 | TransLink GTFS-RT API (`gtfsapi.translink.ca/v3/`) → poller.py | fetch through the Secure Vault surrogate (`url_with_surrogate_query_param`, connector `custom.translink`, allowed host `gtfsapi.translink.ca` only); feeds: vehicles (`gtfsposition`), trips (`gtfsrealtime`), alerts (`gtfsalerts`); UA `translink-repeater/1.0 (Cute City)` | Poll cycle (default interval 30 s; `--once` for a single cycle) |
| 15.2 | poller.py → decoder | local decode with `gtfsrt.js` (the same decoder the Worker line uses) | Each fetched feed |
| 15.3 | poller.py → repeater Worker `/snap/<feed>` | HTTPS POST of the decoded snapshot, gated by the `POLLER_TOKEN` Worker secret (local token file `~/workspace/keys/translink-poller-token`, mode 600 — name only); browser-like POST UA (workers.dev bot checks); bounded retry: 3 attempts, 2 s apart, for transient transport drops through the egress proxy (observed RemoteDisconnected on otherwise-successful POSTs) | Each decoded snapshot |
| 15.4 | Worker → KV SNAP | store under namespace `afd887dd573b405d8f2897c673568cc6`, keys `snap:vehicles` / `snap:trips` / `snap:alerts`, same JSON shape `worker-main.js` writes | Ingest POST accepted |
| 15.5 | Worker → (its own upstream fetch) | **BROKEN EDGE, by measurement:** Worker's direct fetch to TransLink = 403 for every variant tried — this is why the poller exists | (would-be) Worker poll |
| 15.6 | KV SNAP → SkidZ game client | KV read via the Worker's serve path | Client fetch (§9) |
| 15.7 | VM replacement → poller | **NO automatic edge:** the poller runs as a transient systemd unit with egress-proxy env, dies on VM replacement, and is relaunched manually; no unit file in a workspace `systemd/` dir was found at census; `poller.pid` / `poller.log` live in the tree | Manual relaunch (an EXTRA STEP, labelled as such in the poller's own docstring) |

### (b) Workflow walk — one 30-second poll cycle

Timing: the 30 s interval is the poller's configured default (`poller.py [--interval N]`, default 30) — a design parameter, labelled as such; per-leg latencies are **UNKNOWN** (no measurements in `poller.log` were read for this volume).

1. **Fetch (×3 feeds):** for vehicles, trips, and alerts, the poller builds the surrogate URL and fetches the GTFS-RT feed from `gtfsapi.translink.ca/v3/` (15.1). The real API key never enters the process — Sentinel substitutes it on egress.
2. **Decode:** each feed is decoded locally with `gtfsrt.js` into the snapshot JSON shape (15.2).
3. **POST:** each snapshot is POSTed to `https://translink-repeater.cutecity.workers.dev/snap/<feed>` with the POLLER_TOKEN and the browser-like UA; a transient drop retries up to 3 attempts, 2 s apart (15.3).
4. **Store:** the Worker writes the snapshot into KV SNAP under `snap:<feed>` (15.4).
5. **Serve:** the SkidZ client fetches the snapshots from the Worker/KV on its own cadence (15.6) — buses in game run on the real TransLink schedule (§9).
6. **Failure shapes on record:** Worker-direct fetch 403 (permanent, measured — edge 15.5); poller dead after a VM replacement until manually relaunched (edge 15.7); at ESTATE-MAP census the poller was not visible in `ps` (state UNKNOWN/down at that instant).

### (c) Diagram

```mermaid
flowchart TD
    TLAPI[TransLink GTFS-RT API] -->|15.1 vault surrogate fetch, key never in process, 30s cycle| POLLER[poller.py - VM extra step]
    POLLER -->|15.2 local decode| DEC[gtfsrt.js decode]
    DEC -->|15.3 POST /snap/feed + POLLER_TOKEN, 3 attempts 2s apart| WORKER[translink-repeater Worker]
    WORKER -->|15.4 store snapshot| KV[(KV SNAP - snap:vehicles/trips/alerts)]
    WORKER -.->|15.5 direct fetch = 403, broken edge| TLAPI
    KV -->|15.6 KV read via Worker| CLIENT[SkidZ game client]
    VMREP[VM replacement] -->|15.7 no automatic edge - manual relaunch| POLLER
```

Completeness: **full** for the wiring and the 403 diagnosis; **partial** for live state (poller running state UNKNOWN/down at census; per-leg latency UNKNOWN).

---

## Closing notes for the volume

Cross-system edges that appear in more than one map, stated once here: the ledger is written only from the main chat via `~/ledger/ledger.py` and is consumed one-way by eventd (§1, edge 1.3; ESTATE-MAP §2.9 — 24,610 lines, 28 MB at census, nowhere near the 10 GB rotation rule). The capability registry + leases gate both the tiny-model seam and the dispatcher path (§3, edge 3.14; ESTATE-MAP §2.5). FalkorDB is fed by eventd (§1, edge 1.11) and supervised by its own hook (§1, edge 1.16). The Exchange's claimant drain runs on this VM through the `nim-claimant` hook (§1, edge 1.15; §2, edge 2.4) — the Exchange is the one system in this volume whose state lives off-VM by design (Cloudflare D1 + Worker secrets, ESTATE-MAP §3.4).

Named gaps, collected: §3 surface-unix internal protocol UNKNOWN; §5 graphapp bench numbers not read (upstream paper numbers UNVERIFIED); §9 SkidZ v19-live and oldplay freeze UNKNOWN (no record found by those names), no build/deploy timing on record; §10 Sun Eater baseline OVERALL PASS UNKNOWN, P4 discrepancy open, GitHub carry GAP (Drive carry verified); §11 Louisiana DOOMSDAY-gate PENDING, gate-certification items UNKNOWN; §12 the 488,846 vs 489,039 record-count discrepancy disclosed, unresolvable from surviving records; §14 presenter cron scheduler registration UNKNOWN; §15 poller live state UNKNOWN/down at census. Every other system's treatment is full against the records cited.

— Muse
