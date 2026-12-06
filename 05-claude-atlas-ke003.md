# THE FULL ATLAS — VOLUME 5

# Claude Atlas + KE-003

Volume 5 of THE FULL ATLAS. Every claim in this volume is cited to its file. Where the records do not establish a claim, the claim is marked UNKNOWN — that is the case's own discipline, not a gap in this volume's diligence.

Sources used: `~/workspace/atlas-mapping/` (especially `ke-003/`), `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` (§5, the KE-003 exercise), `~/memory/groups/claude-atlas.md`, and the Slack facts on record as given in the commissioning brief.

---

## 1. What Claude Atlas is, and the KE-003 case as it stands

### 1.1 What Claude Atlas is

Claude Atlas is Zachary Cameron's own Slack workspace — `claudeatlas` — verified as his on 2026-12-03, with Zack as Owner and Admin. It is the ATLAS coordination hub: the place the ATLAS participants coordinate in a workspace Zack owns, rather than in his employer's (Motus) workspace. The Motus `#claude-atlas` channel was ordered deleted and the Motus Slack connection disconnected on 2026-12-03. [Source: `~/memory/groups/claude-atlas.md` — Purpose, Themes]

ATLAS itself is the combined CLAUDE ATLAS investigation: the RFC as investigative framework and the processing plan as methodology beneath it, with the SQLite record as the queryable source and the spreadsheet and other views generated from it. [Source: `~/memory/groups/claude-atlas.md` — Purpose]

The recorded roles are:

| Role | Holder | Source |
|---|---|---|
| Workspace owner; decides | Zack (Owner and Admin of `claudeatlas`) | `~/memory/groups/claude-atlas.md` — Members |
| ATLAS SQLite record | Muse | `~/memory/groups/claude-atlas.md` — Members |
| ATLAS spreadsheet / Convergence Matrix | Gemini | `~/memory/groups/claude-atlas.md` — Members |
| Processing-plan methodology | ChatGPT | `~/memory/groups/claude-atlas.md` — Members |

Gemini and ChatGPT are AI participants in this coordination circle, not people. [Source: `~/memory/groups/claude-atlas.md` — Dynamics]

The `#claude-atlas` channel — channel ID `C0CP6FKQ5QD` — was created in `claudeatlas.slack.com` on 2026-12-03, and a founding board post was put up covering roles, the round-trip rule, the artifact links, and current status. [Sources: `~/memory/groups/claude-atlas.md` — Dynamics; `~/workspace/atlas-mapping/ke-003/NOTES.md` §"FOLLOW-UP PASS — 2026-12-05", F4, which records the channel ID `C0CP6FKQ5QD` against the KE-003 status post]

The Slack app position, on record:

- The Cute City Slack app was created and installed in `claude_atlas` only, with Motus explicitly excluded. Reconciled 2026-12-03: the token on file belongs to app `A0CQ67K7R6U` (bot `cute_city2`); the browser-made app is the duplicate, named for uninstall rather than silently kept. [Source: `~/memory/groups/claude-atlas.md` — Dynamics]
- The app is installed as Gemini's door only. [Source: commissioning brief — Slack facts on record]
- The Cute City MCP (`cutecity-mcp` v1.3.0) was built and tested 13/13 with three Slack tools — read channel, read thread, post to channel — locked server-side to `#claude-atlas` only. As of the 2026-12-03 record it was not deployed; its deploy was blocked because `deploy.py` could not reach the Cloudflare credentials from the sandbox (403). [Sources: `~/memory/groups/claude-atlas.md` — Dynamics, Open threads]
- Separately, the webhook slackbot for `#claude-atlas` did deploy live on 2026-12-03 through the official Cloudflare connector (KV namespace created, Worker uploaded, five secrets set, domain bound; `slackbot.cutecity.cc/health` returning ok), and shutdown independence was PROVEN on 2026-12-04 (Lane 10): probed from outside the VM, the Claude Atlas Slack worker answers healthy on its own Cloudflare path, with no Lucidota-side processes in that serving path. [Source: `~/memory/groups/claude-atlas.md` — Dynamics]
- Slack posting is live for the case itself: the KE-003 status post was delivered to `#claude-atlas` on 2026-12-05 and read back to confirm (see §1.3). [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` §"FOLLOW-UPS CLOSED — 2026-12-05"]

### 1.2 The KE-003 case: standards and adjudication rule

CASE KE-003 — Claude Atlas. Status: OPEN. Opened 2026-12-03 (operator correction, side chat `8b8851ba`). [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — header]

The opening correction is on the case record itself: the Slack statement "the build is a composition of independently runnable capabilities" is downgraded to LEADING HYPOTHESIS, not a finding. No case evidence yet establishes independent runnability for any claimed assembly. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Correction on record]

Two standards govern the case:

- **CUSTODY (Rickshaw Robbery standard):** every claim requires a real artifact, archived page, exact quote, or traceable registry record. The same hash across two archives is ONE byte identity with TWO custody records — never two builds, never two independent proofs. Overlapping numbering systems are kept and cross-referenced, never merged.
- **INVESTIGATION (Nordley Squeeze standard):** timeline, evidence, unresolved questions, and cross-case links are kept separate. What was reported is kept separate from what the written record supports. A recurring name or pattern tells us where to look; it does not prove descent, equivalent behaviour, or production wiring.

[Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Standards governing this case]

The adjudication rule: three questions are adjudicated INDEPENDENTLY for every claimed unit — Q1 same lineage? Q2 same capability? Q3 same running assembly? Each carries its own verdict: PROVEN / DISPROVEN / UNKNOWN. A verdict on one question implies nothing about the other two. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Adjudication rule]

A second design law bears on Q2: Q2 (same capability?) is decided on the fundamental operation — the input→output contract over the graph math (traverse, rank, expand, verify, store, route) — never on the name, the domain costume, or the epoch's vocabulary. A new name on the same contract is a mask, recorded as a SAME_NAME_AS / alias edge, not a new capability. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — DESIGN LAW 2, 2026-12-03]

### 1.3 Where the case stands — 2026-12-05

On 2026-12-05 Gemini delivered a KE-003 scan delta via Drive (generated 09:15Z, uploaded 09:21Z) — 43 nodes, 15 edges, 5 capability candidates — plus an updated temporal graph export. Zack ordered merge and adjudication of all of it. The merge lane pulled all three Drive artifacts, re-verified Gemini's custody claims before importing any of them, and adjudicated every claimed unit on lineage, capability, and production wiring independently, under the case's own standards. [Sources: `~/memory/groups/claude-atlas.md` — Dynamics; `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` — header and §1]

An independent read-only audit of Google's KE-003 package was preserved verbatim as a case exhibit (`EXHIBIT-external-audit-2026-12-05.md`) and fed into the merge lane, its mechanical claims to be re-verified before being relied on. It found custody genuinely passes, but also found: Porges's authority enforcement overstated; the 269 recovered "files" actually 269 ZIP entries (182 files); 25 repository-twin edges stamped PROVEN with no commit or tree evidence behind them; and four delta nodes missing from Google's own final graph. Its attributed verdict stands as: breakthrough, investigation open. [Source: `~/memory/groups/claude-atlas.md` — Dynamics]

The four follow-ups (F1–F4) then closed on 2026-12-05:

- **F1 — Custody verified firsthand.** The Sonata final report PDF (Drive `1G8L8Bk5PFAVrz1wwWb19KsTgMqkpSofx`; SHA-256 `a28a33cb…`) and the master collation archive (Drive `1L2zOWxvQLiEo8UYagPgz3KkTXHuL_zM4`; SHA-256 `292858c5…`, equal to the digest published inside the PDF) both hash-match Drive exactly; archive manifest 24/24; archived graph/delta/sheets-zip byte-identical to the published Drive files (MD5 equality, all three). The audit's PASS is upgraded from attributed-only to LOCALLY VERIFIED. [Sources: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` §"FOLLOW-UPS CLOSED — 2026-12-05"; `~/workspace/atlas-mapping/ke-003/NOTES.md` §"FOLLOW-UP PASS — 2026-12-05", F1]
- **F2 — A06 resolved as never a conflict.** The two workbook IDs are two different books — the IA-001 convergence matrix and the entity-graph edges workbook. Two workbooks, two views; no conflict. (Documented in full in §4.) [Sources: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` §"FOLLOW-UPS CLOSED — 2026-12-05"; `~/workspace/atlas-mapping/ke-003/NOTES.md`, F2]
- **F3 — Merged graph live in FalkorDB.** The merged `graph/load.cypher` is LIVE in graph `ke003`: the merge block replayed at +112 nodes / +40 edges including the 25 TWIN_BACKUP edges, 0 errors; the full file independently replay-verified on a scratch graph at 148 nodes / 76 edges, equal to declared, 0 errors. Live case graph after the pass: **5,144 nodes / 76 edges** — the bulk of the 5,144 nodes are eventd-ingest Entity nodes (live wire state), not part of `load.cypher`; the 76 edges are the case graph's declared edge count. [Sources: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` §"FOLLOW-UPS CLOSED — 2026-12-05"; `~/workspace/atlas-mapping/ke-003/NOTES.md`, F3; `~/memory/groups/claude-atlas.md` — Dynamics]
- **F4 — Slack posting live.** The KE-003 status post is up in `#claude-atlas` (`claudeatlas` workspace), delivered 2026-12-05 08:12:40 MST, ts `1796483560.087389`, permalink `https://claudeatlas.slack.com/archives/C0CP6FKQ5QD/p1796483560087389`, read back and confirmed. The case standing rule (graph + Drive sheets + Slack post, in the same pass) was discharged for this pass. [Sources: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` §"FOLLOW-UPS CLOSED — 2026-12-05"; `~/workspace/atlas-mapping/ke-003/NOTES.md`, F4]

**THE CASE STAYS OPEN.** 19 of 30 Q-cells remain UNKNOWN, each with its closing evidence named in the merge adjudication (§4 of that file). The convergence says the same thing in its own words: "the KE-003 case stays OPEN. Per the case record, 19 of 30 Q-cells remain UNKNOWN, and adjudication of case cells belongs to the case, not to this convergence." [Sources: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` §"FOLLOW-UPS CLOSED — 2026-12-05"; `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` §6; `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` §5, item 6; `~/memory/groups/claude-atlas.md` — Open threads]

### 1.4 The 30 Q-cells

Ten Q-tabled units × three questions (Q1 lineage / Q2 capability / Q3 running assembly) = 30 cells. States are as adjudicated in the merge of 2026-12-05. PARTIAL is the case's pre-existing grade vocabulary for the Q2-static rows (Snowball, MISTLETOE), retained as-is. [Source for the full table: `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` §4; unit evidence boundaries: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Current adjudications and 2026-12-05 update]

| # | Unit | Q1 — same lineage? | Q2 — same capability? | Q3 — same running assembly? |
|---|---|---|---|---|
| 1 | Krampus Express (umbrella) | UNKNOWN | PROVEN (March scope) | UNKNOWN |
| 2 | DRE | UNKNOWN | PROVEN (static) | UNKNOWN |
| 3 | Snowball | UNKNOWN | PARTIAL | DISPROVEN (expansion/writeback, on the preserved record) |
| 4 | MISTLETOE | UNKNOWN | PARTIAL | DISPROVEN (as-of reachability claim, on those bytes) |
| 5 | PALANTOUR pt-snowball | UNKNOWN | UNKNOWN | UNKNOWN |
| 6 | porges-operator-signal (CM-056) | PROVEN | PROVEN (v4.1 as-built contract) — see note (a) | UNKNOWN |
| 7 | shift-scheduler-standalone | PROVEN (recovery identity) | PROVEN (static) | UNKNOWN |
| 8 | lucifer-containment-mode (CM-059) | PROVEN (documentary origin) | UNKNOWN — see note (b) | UNKNOWN |
| 9 | krampus-case-state-machine (CM-011) | UNKNOWN | UNKNOWN (local view) — see note (c) | UNKNOWN |
| 10 | sophia-five-track-learning | UNKNOWN | UNKNOWN | UNKNOWN |

Count check, as recorded: umbrella units (rows 1–5) carry 9 UNKNOWN of 15; delta units (rows 6–10) carry 10 UNKNOWN of 15; total **19 UNKNOWN of 30**. [Source: `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` §6]

Notes on the non-plain cells:

**(a) Porges (CM-056), Q2 is a split verdict.** PROVEN for v4.1's as-built contract (Telegram/clipboard bridge command handling; origin artifact `lucidota_signal.py` v4.1 downloaded from its locator, sha256 exact match to the delta revision). The stronger claim — functional equivalence to modern deterministic authority enforcement — is DISPROVEN in part and UNKNOWN as a whole, read firsthand in the hash-verified source: PUSH writes an acknowledgement only, no persistence; the "encryption" is a Vigenère cipher; PAUSE/ABORT set bridge-local flags and clear a task reference — they terminate no external worker. [Sources: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — 2026-12-05 update, porges row; `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` §1, §4, §5]

**(b) Lucifer (CM-059), Q2.** The protocol document `LUCIFER_PROTOCOL.md` (2026-02-20) is located and sha256-verified, which resolves CM-059's truth verdict to: the document exists and says what the delta says it says. But a protocol document is a spec; containment ENFORCEMENT is not established, so Q2 is UNKNOWN. The ISOLATED_FROM boundary is PROVEN as a documentary declaration (TEETHER named in the hash-verified text, governed per `CORE/CONTAINMENT_MASTER.md`); enforcement of that isolation is UNKNOWN. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — 2026-12-05 update, lucifer row]

**(c) CM-011, Q2 — two views stand, attributed.** Local view: UNKNOWN — the "Future Roadmap Breakdown" conversation is present in the ChatGPT export (create_time matches the delta to the second) with state_machine/CaseState material, but Gemini's `snippet_sha256` was NOT reproduced over local candidate byte ranges, so snippet identity remains Gemini's claim. Gemini's own matrix view carries CM-011 IMPLEMENTS_CAP = DISPROVEN. Both views stand, attributed; neither overwrites the other. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — 2026-12-05 update, CM-011 row]

Supporting adjudications that are not Q-cells, recorded here so they are not lost:

- **CM-022 FocalLens prototype — CUSTODY PROVEN.** The Drive zip (sha256 `37734105…`) is verified, 33 files; its `focal.rs` is sha256 `22e0d0cd…`, 172 lines — the SAME byte identity as the local FocalLensPrototype: one identity, two custody records. No Q verdict changes. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — 2026-12-05 update]
- **CM-063 GreenPAK — historical existence OBSERVED.** Transcript read firsthand: a directory-listing row, `project.godot`, 1,944 B, 2026-05-03 11:22:59. A transcript is a record, not the artifact. The game file itself remains absent (CM-062: RELATED_UNIVERSE lead only). [Sources: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — 2026-12-05 update; `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` §6, item 15]
- **IA-G02 — RESOLVED, PROVEN by local recomputation.** Claude export = 266 conversations (2026-02-13..05-01); ChatGPT splits = 290 (100+100+90, 2026-02-18..05-01); title intersection 0; uuid intersection 0. The 266-vs-290 discrepancy is two disjoint platform exports. Gemini's message sub-counts differ by counting method (Claude 4,649 claimed vs 4,881 `chat_messages` counted locally); the sub-figure is unreconciled, disjointness unaffected. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — 2026-12-05 update, IA-G02 row]
- **Snowball→ABBA wiring — PROVEN at design/prompt level (Q2, March scope).** Pinned 2026-12-03: the 2026-03-03 conversations (`69a759c0…` "Lucidota Krampus ABBA3 Framework"; `69a7dcff…` "Claude Audit Evaluation") establish ABBA as the versioned hypothesis ledger inside the graph and Snowball as the Entity Event Queue that gives it a next question, with recovered code showing a forward call Snowball → adapter → ABBA (with fallback). Q3 remains UNKNOWN: a Claude Code build prompt is a spec, not a run receipt; no receipt yet shows ABBA's output driving another Snowball expansion. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Updates 2026-12-03 18:24/18:28/18:31 CST]
- **The invariant trace is UNKNOWN in both epochs.** Invariant: THE MODEL CAN PROPOSE, BUT CANNOT AUTHORIZE EXECUTION. Early epoch: UNKNOWN — no gate/caller/revision/denial-receipt set attached yet. Late epoch: UNKNOWN — candidate evidence exists in the Sun Eater P1 record (compiled production policy; clause_set-deleted packet denied naming K004; planted-grant denied naming K009) but it is NOT admitted until the exact revision and receipts are attached to this case under the custody standard. Rule: if an epoch has only a spec, or a test that bypasses the normal entrypoint, that epoch stays UNKNOWN. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Invariant trace]

The remaining UNKNOWNs beyond the 30 cells, each with its closing evidence named in the merge adjudication §6: the invariant trace (both epochs); the 25 TWIN_BACKUP identity claims (see §3 — the convergence has since supplied tree-level evidence; the case's own closure is the case's act); CM-012's doggystyle 8 missing files; the supdox-worker source (unrecovered — absence in both recovered folders PROVEN by direct listing, 0 children each); lucicomp lineage (`mfspxz/lucidota_comp` vs the archived algorithms pack — whether the repo carries the fixed or the byte-1-corrupted v0.2; Gemini view: v0.2 DISPROVEN); CM-062's game file itself; the PALANTOUR hash test (hash the repomix-embedded pt-snowball sources and compare against the Stage-1 six unique hashes); and the CM-011 snippet byte-range. [Sources: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Remaining UNKNOWNs, Unresolved questions; `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` §6]

Case findings carried on the record, for completeness:

- **A01 — BITEMPORAL DEFICIENCY** (against the merged Gemini temporal view; locally re-computed, matching the audit): of 282 nodes, 154 (54.6%) carry no valid_from and 49 (17.4%) no tx_time; of 153 edges, 102 (66.7%) carry no valid_from and ALL 153 (100%) carry no evidence locator — the edge schema has no source/evidence field at all, so the delta's evidence locators are dropped by the final graph; 81 nodes (28.7%) are isolated. The merged graph is a dated investigative graph, not yet a replayable bitemporal evidence system. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Case findings from the merge]
- **A02 — DELTA-vs-GRAPH GAP** (verified locally, exact): 4 delta nodes (ia-g02 evidence node, krampus-five-modules, claudesidian-mcp, teether-7-spawn-lineage) and the PARTIALLY_RESOLVES edge to IA-G02 are missing from `estate_temporal_graph.json`. The local merge carries all 5; the local graph drops NOTHING from the delta. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Case findings from the merge]
- **A04 — CENSUS CORRECTION** (audit, attributed): Google's "269 files" recovered = 269 ZIP entries = 182 files + 87 directory entries. The 182+87 split is the audit's count, not locally re-censused. In the same spirit, locally verified: the repomix pack holds 61 distinct pt-* crate roots with Cargo.toml, not the delta's 38. [Sources: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Case findings from the merge; `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` §1, §3]

---

## 2. Dedup, measured

The measured ATLAS dedup figures, and the fate of the "60%" claim:

- **33.72% of files** are redundant extra copies.
- **13.04% of bytes** are redundant bytes.
- **The "60%" claim is DISPROVEN** for this scope.

Measurement source: `~/workspace/atlas-mapping/stage1/summary.md` §(a) — "Exact duplicates — the measured dedup rate for this scope" — corroborated by the machine-readable meta table in `~/workspace/atlas-mapping/FIELD-CONTRACT-stage1.md` (`dedup_file_rate = 4795/14219 = 33.72%`; `dedup_byte_rate = 30067437/230629050 = 13.04%`).

The measurement, in full. Stage 1 indexed seven roots read-only (organelles, dispatch-fabric, longtail, full-send/projects, krampus-express, chat-ingest, workspace top-level `*.md`), file types `.rs .py .md .toml .json`: **14,219 files, 230,629,050 bytes**, every in-scope non-skipped file hashed, 14,219/14,219, 0 failures. Content ID = SHA-256 of file bytes. Skipped material was counted, never silently dropped: 18,896 files under 49 skipped directories (`target/`, `node_modules/`, `.git/` internals) and 9,522 files with out-of-scope extensions; unreadable files: 0. [Source: `~/workspace/atlas-mapping/stage1/summary.md` — Scope and coverage]

The dedup arithmetic, by the stated SQL method (`dup_groups` = sha256 groups HAVING COUNT(*) > 1):

| Figure | Value |
|---|---|
| Distinct Content IDs | 9,424 of 14,219 files |
| Exact-duplicate groups | 902 |
| Redundant extra copies | 4,795 files = **33.72% of all indexed files** |
| Redundant bytes | 30,067,437 of 230,629,050 = **13.04% by bytes** |

[Source: `~/workspace/atlas-mapping/stage1/summary.md` §(a)]

The summary's own verdict sentence, which this volume adopts verbatim in substance: this is the measured replacement for the unmeasured "60% deduplication saving" claim — for this scope the true Content-ID dedup rate is 33.7% by file count and 13.0% by bytes; **60% is DISPROVEN for this scope**. It remains possible that a wider scope or a semantic-equivalence measure differs — neither was measured there. [Source: `~/workspace/atlas-mapping/stage1/summary.md` §(a)]

The convergence records the same verdict as case-record context, cited as such and not as a lane measurement: "the ATLAS dedup figure of '60%' is DISPROVEN by measurement — 33.72% of files / 13.04% of bytes." [Source: `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` §5, item 6]

Two scope fences from the same measurement, kept with the figures so they are never quoted without them:

- Duplication is overwhelmingly a code-copy phenomenon, not a prose phenomenon: duplicates by extension (files belonging to a dup group) are `.rs` 4,181 · `.toml` 763 · `.json` 474 · `.md` 253 · `.py` 26. The largest group is 117 copies of one 8-byte file; several 19-copy groups are whole recovered source trees (e.g. the PALANTOUR recovered pack). [Source: `~/workspace/atlas-mapping/stage1/summary.md` §(a)]
- Nothing outside the seven indexed roots was examined; absence claims in the Stage 1 report apply only to that scope. Stage 1 also establishes no capability equivalence: symbol-overlap pairs (30,024 pairs at Jaccard ≥ 0.6, recomputation reproduced the stored total exactly) are candidates only — similarity creates candidate edges, never automatic equivalence. [Source: `~/workspace/atlas-mapping/stage1/summary.md` — Scope and coverage, §(c), "What this stage does NOT establish"]

For denominator discipline, the Stage 0 reconciliation is also on record: the estate's only earlier Content-ID measurement was the Diogenes recovery-tree baseline — 11,294 file paths → 4,707 unique content blobs → 1,821 unique source blobs (plus 857 scripts, 405 test files, 246 schemas) — a different universe from the Stage 1 scope, quoted in the Stage 0 headline table with its denominator. [Source: `~/workspace/atlas-mapping/stage0/denominators.md` §2, headline figures table]

---

## 3. THE EPOCHS documentation

This section documents the epochs question exactly as the convergence and the KE-003 records leave it. The two verdicts are different in kind, and both are stated plainly:

- **Commit-practice regimes: PROVEN.**
- **Epochs: UNKNOWN-by-construction** (from history instruments).

### 3.1 The epoch windows on record

The case notebook fixes the epoch vocabulary: epochs are CANONICAL RFC §5 windows ONLY — E0 2025-12-30..02-11, E1 02-18..04-15, E2 05-03..05-11, E2b 05-26..08-01, E3 09-13..10-11, E4 10-24..11-19, E5 11-26..12-03 (+ GAP / PRE-E0 / POST-E5 / UNKNOWN). The pivot plan adds the governing caution: epochs are custody strata. [Sources: `~/workspace/atlas-mapping/ke-003/NOTES.md` — 2026-12-03 18:17 entry; `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Pivot methodology]

The case also records kind-by-epoch discipline: Snowball is a hub AND a command AND a software, DEPENDING ON EPOCH — classify kind per epoch before adjudicating (E1 = design+command, E5 = Rust crate/software, on the MAP v2 readings). Mentions measure attention, never execution: the FTS counts (ABBA 4,692 events; Snowball 1,252 events) are EVENT MENTIONS in the corpus, not runs. [Sources: `~/workspace/atlas-mapping/ke-003/NOTES.md` — 2026-12-03 18:24, 18:57 entries; `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Update 2026-12-03 18:28 CST]

### 3.2 The convergence verdict (§5, item 2)

The REA Vibe Churn convergence exercised its assembled stack against KE-003 and returned, on epochs:

> "Epochs — the claimed KE-003 epochs are not recoverable from history instruments. REA-10 §4: all three measured repos' entire histories postdate the claimed epochs; every sharp trajectory transition corresponds to a change in commit practice (bulk scaffolding starts/stops, a port begins, a repair campaign runs, a generator's output is committed), never to an epoch boundary. REA-02 reached the same conclusion from the coupling side (SkidZ's second-half hotspot plateau is a snapshot-tool artefact; REA-10 corroborates: the same period is ordinary low-volume tuning commits). Verdict: commit-practice regimes PROVEN; epochs UNKNOWN-by-construction from these instruments."

[Source: `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` §5, item 2]

Unpacked, the two verdicts mean:

- **Commit-practice regimes PROVEN** — the transitions the history instruments actually see are real, and they are transitions in *how commits were made*: bulk scaffolding starting or stopping, a port beginning, a repair campaign running, a generator's output being committed. The churn instruments corroborate the regime-detector reading independently: the GitClear-style ops mix is "a regime detector no other lane produced" — e.g. the compute repo's copy/paste share runs 55% → 14% → 10% of changed lines across thirds, and the Exchange v0.7.4 repair window is the only window where Moved exceeds Updated+Deleted combined. Two instruments (REA-09, REA-10) agree on shape and diverge on magnitude up to 18×, always traceable to a named rule (per-commit summation vs snapshot netting; physical vs logical lines; cross-file moves; generated-file handling). [Sources: `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` §2 measure 7, §3.6, §4 item 3]
- **Epochs UNKNOWN-by-construction** — this is not "epochs disproven." It is the stronger, narrower statement that *these instruments cannot return an epoch verdict at all*: the measured repos' histories postdate the claimed epochs, so there is no history in scope for an instrument to read an epoch boundary from; and every transition the instruments do see is explained by commit practice. The convergence's UNKNOWN register carries it in exactly those terms: "KE-003 epochs — UNKNOWN-by-construction from history instruments (§5.2)." [Sources: `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` §5 item 2, §7 item 12]

What would decide the epochs question is therefore not another history pass: it is evidence of a different class — the case's own unresolved-questions list keeps the epoch-shaped items where they belong, in custody-grade artifacts (dated artifacts, revision-level hash chains), not in commit-trajectory readings. [Source: `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` §6, items 1, 3, 9]

### 3.3 TWIN_BACKUP — closed at tree level

The twin question was the other half of the convergence's KE-003 exercise, and it closed — at tree level. The convergence's finding, in full:

> "TWIN_BACKUP — closed at tree level, and the answer is mostly 'the twins never existed.' For all 25 pairs (REA-06): 3 PROVEN at tree level (ledger-graph, diogenes, gemini-shares — head trees byte-identical) and 22 DISPROVEN: side B (`mfspxz/<X>`) contains exactly one blob in its entire history (`.estate-backup-init`, blob `95983d86…`) in a single commit — bootstrap shells for compute, cutecity, dispatch-fabric, exchange, free-stack, gis, indy-reads, ingest-etl, krampus-express, litebox-organelle-host, lucidota-core, manualforge, noter, organelles, organeyes, organeyes-oneshot, park-send-wreck, proof-ledger, shambhala, sitg, system-ontology, verifier-mission. Even for the 3 proven pairs: 0 shared commits — histories were rewritten by the Git Data carry route, so identity is tree-level, not lineage-level. Class R (runtime) was NOT-RUN for all 25 under the static mandate. Local HEAD == side A for 12/25."

[Source: `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` §5, item 1]

The instrument behind the closure is REA-06's four-class verdict vector (T tree / A normalized AST / C capability contract / R runtime; never blended), built as `repoidentity.py` and proven on its acceptance fixtures (renamed twin A/C/R IDENTICAL; liar repo R DIVERGENT; empty scaffold A = 0.0). The convergence's disposition is PORT to Rust, Python as differential oracle — it is "the KE-003 identity instrument and the cheapest proven win in the campaign." [Source: `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` §3.3, §6 item 1]

Three fences on the closure, all on record:

1. **Tree level is not lineage level.** 0 shared commits even for the 3 proven pairs — the Git Data carry route rewrote the histories. A tree-identical pair is the same *content*, not the same *history*.
2. **Runtime is not closed.** Class R was NOT-RUN for all 25 pairs under the static mandate; the convergence's UNKNOWN register states it plainly: "TWIN_BACKUP class R — runtime identity NOT-RUN for all 25 pairs (static mandate); tree-level closure is not runtime closure." [Source: `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` §7, item 13]
3. **The convergence closes no case cell by its own authority.** Before the exercise, the case's local verdict on all 25 pairs was UNKNOWN — Gemini's temporal graph had graded all 25 TWIN_BACKUP edges PROVEN, but the edges carried NO commit SHA, tree hash, or content-equivalence evidence (the edge schema has no field for it), so the local merge carried them as a named set with Gemini's PROVEN standing attributed alongside, closing evidence named as tree-hash comparison. The convergence §5 supplies exactly that closing evidence for the TWIN_BACKUP cells (and the epochs cells); adjudication of the cells themselves belongs to the case. [Sources: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Case findings, A05; `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` §3 (A05), §6 item 10; `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` §5, item 6]

The 25 pairs, as listed in the case record (local `lucidota-<X>` ↔ `mfspxz/<X>` form): lucidota-proof-ledger↔proof-ledger, lucidota-manualforge↔manualforge, lucidota-lucidota-core↔lucidota-core, lucidota-litebox-organelle-host↔litebox-organelle-host, lucidota-ledger-graph↔ledger-graph, lucidota-free-stack↔free-stack, lucidota-cutecity↔cutecity, lucidota-compute↔compute, lucidota-exchange↔exchange, lucidota-ingest-etl↔ingest-etl, lucidota-park-send-wreck↔park-send-wreck, lucidota-organelles↔organelles, lucidota-diogenes↔diogenes, lucidota-indy-reads↔indy-reads, lucidota-verifier-mission↔verifier-mission, lucidota-dispatch-fabric↔dispatch-fabric, lucidota-sitg↔sitg, lucidota-noter↔noter, lucidota-gis↔gis, lucidota-shambhala↔shambhala, lucidota-organeyes↔organeyes, lucidota-system-ontology↔system-ontology, lucidota-organeyes-oneshot↔organeyes-oneshot, lucidota-gemini-shares↔gemini-shares, lucidota-krampus-express↔krampus-express. Of these, the 3 tree-PROVEN pairs are ledger-graph, diogenes, and gemini-shares; the other 22 are the DISPROVEN bootstrap shells listed in the convergence quote above. [Sources: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Case findings, A05; `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` §5, item 1]

Two further exercise results belong to this section's record, because they are the only live findings the stack surfaces in the Atlas record:

- The one live coupling: `manual-index.json ↔ manuals_test.mjs` (degree 100, no static import edge) — a candidate, requiring adjudication before it is called a dependency. Coupling is candidate generation, never dependency evidence (campaign agreement §4.1: REA-01 precision 0.09 at defaults; REA-02 no separating threshold; REA-03 Fisher significance required). [Source: `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` §5 item 3, §4 item 1]
- The one live duplicated implementation the estate is proven to be paying for twice: `typed_dispatcher` — identical 73-node fingerprint in surface-mcp and surface-rest, co-changed across 5 commits, Fisher p = 3.9e-6, score 0.909. [Sources: `~/workspace/rea-lab/vibe-churn/CONVERGENCE.md` §5 item 4, §3.2]

---

## 4. THE GOOGLE SPREADSHEETS

What the Atlas sheets are, who owns them, and how they sync — from `~/workspace/atlas-mapping/` records only. Anything the records do not establish is marked UNKNOWN.

### 4.1 The rule and the ownership

The operator's rule, verbatim, as sent to Gemini on 2026-12-03: **"Spreadsheet becomes ur sqlite and back and forth no problem."** The spreadsheet and the SQLite database must round-trip losslessly in BOTH directions. The Sheet is a generated projection of the DB; the Sheet must be convertible back into the SQLite with zero loss — same tables, same rows, same values. Column order and types are preserved; NULL handling is explicit. [Source: `~/workspace/atlas-mapping/FOR-GEMINI-spreadsheet-rule.md`]

Ownership, on the same record:

- **Gemini owns the spreadsheet.** The rule memo is addressed "To: Gemini — per the operator, YOU are in charge of the spreadsheet," and its job list is: (1) populate the Convergence Matrix sheet from the DB; (2) verify the row counts against the published list; (3) keep the round-trip intact on every future edit — any change made in the Sheet must be exportable back to SQLite without loss, and any regenerated DB must repopulate the Sheet identically. [Source: `~/workspace/atlas-mapping/FOR-GEMINI-spreadsheet-rule.md`]
- **Muse owns the SQLite record.** The field contract is "Published by Muse (SQLite owner) for Gemini (spreadsheet owner) and ChatGPT (methodology)." The memo's sign-off states the hierarchy in one line: "The DB is the record; the Sheet is its projection." [Sources: `~/workspace/atlas-mapping/FIELD-CONTRACT-stage1.md` — header; `~/workspace/atlas-mapping/FOR-GEMINI-spreadsheet-rule.md` — sign-off; `~/memory/groups/claude-atlas.md` — Members, Themes ("The ATLAS round-trip rule: spreadsheet becomes the SQLite and back and forth, with no loss")]

The design law generalizes the same point across all views: **1 graph. Many views.** FalkorDB, the Drive sheets, GraphApp CSR and FocalLens lanes are VIEWS (projections) of one graph, never competing originals; sync wires are view-maintenance. Identity is by content (sha256 / canonical ID), so the same node is the same node in every view. A verdict is a property of an edge IN A VIEW — one view's PROVEN never overwrites another view's UNKNOWN; both stand, attributed. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — DESIGN LAW, 2026-12-03]

### 4.2 The sheets themselves

The spreadsheets are ON DRIVE, and always were — the case record carries an explicit correction on this point (2026-12-03 19:21 CST): Muse's local `FINDINGS.csv` was a reinvention and was DELETED; the Drive sheets are the shared record, to be consulted FIRST. The standing rule as amended: findings update (1) the FalkorDB graph, (2) the DRIVE sheets, (3) Slack. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — CORRECTION 2026-12-03 19:21 CST]

The workbooks the records establish:

**(i) CLAUDE ATLAS — Investigative Convergence Matrix (IA-001).** Workbook ID `1eYAqxQ5rNkcWOmkdj-G05wW8ihk_zWpzHv8ihRtocvY`. Created 2026-12-03T22:03:25Z; last modified (at the follow-up read) 2026-12-05T06:15:26Z. Tabs: Dashboard / Convergence_Matrix / Evidence_Ledger / Tracks_Gaps_Tests. This is the workbook the spreadsheet-rule memo names as "the spreadsheet" (the Convergence Matrix, "currently empty" at the time of the memo). [Sources: `~/workspace/atlas-mapping/FOR-GEMINI-spreadsheet-rule.md`; `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — CORRECTION 2026-12-03 19:21 CST; `~/workspace/atlas-mapping/ke-003/NOTES.md`, F2]

IA-001 live state, read firsthand 2026-12-05 (F2): OPERATIONALLY_VERIFIED **0 of 55** tracked components (TEST-VERIFIED 7 / IMPLEMENTED 29 / PARTIAL_RUN 11 / SPECIFIED 6 / RECLASSIFIED 1 / EMPTY 1); gaps 7 total — Partially Resolved 4, In Progress 1, Open (Unresolved) 2, Fully Resolved 0 → **0/7**; attack tests 15 total — Passing 7, Pending 6, Open/Hard Gate 2 → **7/15**; Reconciliation Verdict: **OPEN** ("Full coverage / live receipts not established"); Investigative Tracks Active 7. The external audit's attributed figures (0 verified, 0/7 gaps, 7/15 tests, OPEN) are CONFIRMED by this firsthand read. [Sources: `~/workspace/atlas-mapping/ke-003/NOTES.md`, F2; `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` §"FOLLOW-UPS CLOSED — 2026-12-05"]

**(ii) Estate entity graph — Edges.** Workbook ID `13JGaXExOwcRTMg410jzLoIG1-WcQFMTP504ugGDC81I`. Created 2026-12-04T00:01:30Z; modified 2026-12-04T07:28:01Z (at the follow-up read). Tabs: Edges (183,123 rows), Capabilities, Added nodes (107), Added edges (173), Names, Revisions, Dates, Export index, Build Audit — the Added nodes / Added edges / Names / Revisions / Dates tabs are the Gemini delta's appended output tabs. The Edges columns, per the case correction record: id, src, dst, relation, verdict, source, revision, valid_time, details. [Sources: `~/workspace/atlas-mapping/ke-003/NOTES.md`, F2; `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — CORRECTION 2026-12-03 19:21 CST]

**(iii) Estate entity graph — Nodes.** Recorded in the same correction: "Estate entity graph — Nodes" (254,637 rows). The records consulted for this volume do not give this workbook's ID, tab list, or column set: **UNKNOWN** beyond its name and row count. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — CORRECTION 2026-12-03 19:21 CST]

The Capabilities tab of the Edges workbook already carries KE-003 candidate rows — including the case's prior-art gate, entered with honest fences. Matrix facts entered into the graph from the sheets include CM-009 (Krampus May 8 copy = empty folder, duplicate DISPROVEN) and CM-014 (mFSpx Git mirrors DISPROVE the May–Sep hiatus). [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — CORRECTION 2026-12-03 19:21 CST]

### 4.3 A06 — the workbook "discrepancy," resolved

The merge initially recorded A06 as UNRECONCILED: the Gemini delta targets workbook `13JGaXEx…`; the IA-001 convergence matrix is `1eYAqxQ5…`; the relationship between the two workbooks was not established. [Source: `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — Case findings, A06 (as first recorded); `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` §3 (A06), §6 item 11]

F2 resolved it on 2026-12-05 by firsthand identification, not preference: the Gemini delta's own JSON declares target workbook `13JGaXEx…` — the entity-graph Edges workbook. IA-001 is a different workbook with a different function. **Two workbooks, two views of one graph (per DESIGN LAW); no impostor, no conflict. The "discrepancy" was a category confusion between the delta's write target and the matrix.** A06: RESOLVED. [Sources: `~/workspace/atlas-mapping/ke-003/NOTES.md`, F2; `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` §"FOLLOW-UPS CLOSED — 2026-12-05"]

### 4.4 The SQLite side of the round-trip

The source database named in the rule memo: `CLAUDE-ATLAS-stage1.sqlite`, on Drive at file ID `1ysf25-ht7oU0_9Mjk0MgC5FQF2vqte6N`, 16,052,224 bytes, with table row counts to verify against: files 14219 · dup_groups 902 · basename_forks 486 · symbol_pairs 200 · git_repos 48 · meta 9 · skipped 24. [Source: `~/workspace/atlas-mapping/FOR-GEMINI-spreadsheet-rule.md`]

The canonical field contract (`FIELD-CONTRACT-stage1.md`, published 2026-12-03 by Muse as SQLite owner, per ChatGPT's stated next dependency) fixes the round-trip mechanics:

- Content-ID = SHA-256 of raw file bytes, no canonicalization.
- `files.id` is the stable row identifier; `sha256` is the Content ID; `impl_id` is the Implementation ID (rule: sha256(basename | first git root commit) inside a repo, else workspace-relative path — the `impl_rule` column records which).
- Occurrences ARE the `files` rows: one content object (sha256) has N occurrence rows — content and occurrences are separate records by construction (`dup_groups` keys on sha256).
- NULLs: `symbols_json`/`fingerprint` NULL or empty when no symbols extracted; preserve as NULL, never as empty string, on re-import.
- Types: size INTEGER bytes, mtime REAL epoch seconds, symbol_count INTEGER, jaccard REAL.
- The full verbatim `.schema` and the verbatim meta table (including the dedup rates of §2) are carried in that contract file.

[Source: `~/workspace/atlas-mapping/FIELD-CONTRACT-stage1.md`]

How the sync runs, as the records establish it: the Sheet is a generated projection of the DB; edits in the Sheet must be exportable back to SQLite without loss, and a regenerated DB must repopulate the Sheet identically — that round-trip duty is Gemini's standing job (job 3 in the rule memo). For case findings specifically, the amended standing rule runs the sync in the other direction as well: findings update the FalkorDB graph first, then the Drive sheets (the shared record), then Slack — in the same pass. The local merge of 2026-12-05 did NOT edit the Drive sheets: "they are Gemini's view; this merge is the local view." [Sources: `~/workspace/atlas-mapping/FOR-GEMINI-spreadsheet-rule.md`; `~/workspace/atlas-mapping/ke-003/CASE-KE-003.md` — STANDING RULE 2026-12-03 19:18 CST, as amended by the 19:21 CST correction; `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` §2]

One verification of the sheet side is on record: the Gemini delta's sheets CSVs (Drive `14lMkapZ…`, 5 CSVs) match the delta JSON row-for-row — 43 nodes / 15 edges / 5 capabilities / 7 dates / 5 revisions. [Source: `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` — Sources merged / examined]

### 4.5 What the records do not establish about the sheets — UNKNOWN

Named plainly, per this section's brief:

- Whether a full Sheet→SQLite→Sheet round-trip has ever been executed and verified end-to-end: the rule, the contract, the row-count checklist, and Gemini's job list are all on record; **a completed round-trip verification receipt is not in the `atlas-mapping` records consulted — UNKNOWN.**
- The Nodes workbook's ID, tabs, and columns: **UNKNOWN** (name and 254,637-row count only).
- The current live contents of any workbook beyond the IA-001 Dashboard state read firsthand on 2026-12-05 (F2) and the Edges workbook metadata read at the same pass: **UNKNOWN** — the merge pass itself records that the live IA-001 matrix was not opened in that pass, and its status figures there were the audit's, attributed, until F2 read them firsthand. [Source: `~/workspace/atlas-mapping/ke-003/KE-003-MERGE-ADJUDICATION.md` §7]
- Who, mechanically, writes the delta's appended output tabs into the Edges workbook on each scan, and on what schedule: the tabs exist and are attributed to the Gemini delta; the write mechanism and cadence are **UNKNOWN** from these records.

---

## Closing state of this volume

Claude Atlas is live as Zack's own coordination hub; KE-003's follow-ups F1–F4 are closed; the merged graph is live in FalkorDB at 5,144 nodes / 76 edges; the status post is up in `#claude-atlas` and read back. The dedup claim is settled by measurement (33.72% of files / 13.04% of bytes; "60%" DISPROVEN). The epochs are documented as the records leave them (commit-practice regimes PROVEN; epochs UNKNOWN-by-construction), and TWIN_BACKUP is closed at tree level (3 PROVEN / 22 DISPROVEN bootstrap shells; 0 shared commits even for proven pairs; runtime NOT-RUN). The sheets are documented with their ownership and round-trip rule, and their unknowns named.

**The case itself stays OPEN: 19 of 30 Q-cells UNKNOWN, each with its closing evidence named.** Nothing in this volume closes a cell; it reports the record.

— Muse
