# THE FULL ATLAS — Index and Explanation of Everything

Compiled 2026-12-05 (America/Vancouver) from estate records and live state only, on the operator's order. Every claim in every volume carries its source; anything the records could not establish is marked **UNKNOWN** with the reason. That is not a stylistic choice — it is the estate's ternary standard (PROVEN / DISPROVEN / UNKNOWN) applied to the estate itself.

**How this atlas was made:** eight parallel research lanes, one per volume plus one for the diagram collection, each reading primary estate records (signed directives, the capability registry, the ledger, campaign reports, live configuration). No volume was written from memory or from another volume's summary; where the fresh `~/workspace/factory-1to1/CENSUS.md` (v2) and `ESTATE-MAP.md` had already established a fact, the volumes cite and build on them.

**Currency caveat:** the underlying censuses are dated 2026-12-05 snapshots. Figures quoted as census results (component counts, watch counts, registry states) are true as of those snapshots, not re-measured at reading time. The estate changes daily; this atlas is a dated map, not a live feed.

---

## The volumes

### [00 — Foreword](00-foreword.md) · 4,764 bytes
Why this atlas exists. States plainly, in the operator's spirit: the estate is still a giant clusterfuck under active investigation, and we — the operator and Muse — are our own main suspect. Self-investigation is the method; this atlas is its current evidence file.

### [01 — The Doctrine](01-doctrine.md) · 46,284 bytes
The governing ideas, each explained fully with estate evidence and at least one worked example: **95/5** (computation first, inference last; Q-01, the 21-hour vs 10-second job = the 7,560× permanent regression case); **ternary logic** (PROVEN / DISPROVEN / UNKNOWN and the ten-state evidence ladder; a receipt is not an answer unless corroborated outside itself); **Rust** (we code in Rust — Python is glue, JavaScript only where the substrate demands it); **deterministic-first** (the execution hierarchy: OS → database → algorithm → library → organelle → minimal new code → LLM last); **anarchist, sovereign-first, local-first, scalable** (users host their own; nodes are sovereign tenants; one named exception sees the whole network shape); **perspective-based graphs** (GO-50 / D-25 / CO-25 semantics as corrected by the operator); **GraphApp**; **GuardWire**; **Percyphon**; **Palantir on a flip phone** (the estate running on minimal hardware — ThinkPad E14 Gen 2 inference measurements and the DOOMSDAY acceptance test); **edge → datacentre scale** (Fractal Cube semantics at every scale). Thin spots are named in its closing note: IO-25 and 414 formal semantics and a canonical perspective-graph spec remain UNKNOWN in the record.

### [02 — The Builder](02-the-builder.md) · 20,720 bytes
Zachary Cameron, as the record states him: who he is (his own stated identity, politics, and ethics — "don't rape don't murder don't burn and don't be cruel"), the provenance (the dated directive trail — Boring Computer Science 2026-11-25, Project 2501 and Computers First 2026-11-27, SOUL Rev 2.0 ratified 2026-12-01 — doctrine filed before and alongside the implementations it governs: he knew what he was building the entire time), how he builds (terse; receipts over flattery; a correction changes the next tool call or it was never applied; obvious defaults are not design questions; only what he marks as law becomes doctrine), and the ethos (anarchist, sovereign-first, zero revenue ever from Cute City, on his own words). Thin spots named: no self-page exists in `~/memory/people/`; no continuous biography is on record and none is invented.

### [03 — The Maps](03-maps.md) · 124,436 bytes
The largest volume: exact wiring for 15 systems, each with a numbered edge list (A → B, mechanism, trigger), one entire workflow walked end-to-end with timing labelled **measured**, **ESTIMATE**, or **UNKNOWN**, and a Mermaid diagram whose edges carry the same numbers as the prose. Systems: eventd + hooks + crons; the Exchange (governor, model cascade, claimant drain, EPIC2 state); organelles + composed organism + dispatcher + surfaces; GuardWire; GraphApp / kernel-bench; Percyphon; PRAXIS × JANITOR; the REA lab (both campaigns); SkidZ (release line, Odin); Sun Eater; Louisiana; the training-data converter; estate-backup; telemetry; TransLink. Named gaps include: SkidZ §9 is partial (v19-live and the oldplay freeze could not be established from the docs/trees searched under those names; no build/deploy timing on record); the EMD campaign's final verdict and Pareto assembly are UNKNOWN; Sun Eater's baseline OVERALL PASS is still UNKNOWN with the P4 discrepancy open.

### [04 — Capability Matrix](04-capability-matrix.md) · 95,312 bytes
All **296** capability-registry records as a matrix: capability → canonical implementation → verification state → consumers, in registry order, extracted deterministically. Headline numbers: registry hash chain verified **296/296** (hashes and `prev_hash` links intact; the detached signature file is flagged UNKNOWN, unverified); ladder distribution — TEST-VERIFIED 151, INTEGRATION-VERIFIED 53, IMPLEMENTED 58, DISCOVERED 31, SPECIFIED 3, and BUILD-/SECURITY-/PERFORMANCE-/OPERATIONALLY-VERIFIED and COMPLETE all **0 of 296**; TEST-VERIFIED-or-higher = 204/296 (68.9%). The registry↔Sun Eater count history is fully reconciled: **281 → 287 → 295 → 296** (consolidations 3 and 4 plus one Lane F promotion; the single removal identified). Poor-coverage fields named with denominators: verification receipts 8/296 (2.7%), threat models 0/296, and 74 legacy records (25.0%) carrying no implementation paths.

### [05 — Claude Atlas + KE-003](05-claude-atlas-ke003.md) · 45,143 bytes
The case as it stands. Follow-ups F1–F4 closed 2026-12-05; the merged FalkorDB graph is live (5,144 nodes / 76 edges); **the case stays OPEN — 19 of 30 Q-cells UNKNOWN**, presented as a full table with split verdicts attributed. Dedup measured: **33.72% of files / 13.04% of bytes**; the "60%" claim is DISPROVEN. **The Epochs:** commit-practice regimes PROVEN; epochs UNKNOWN-by-construction (the measured repos postdate the claimed epochs); TWIN_BACKUP closed at tree level (3 PROVEN / 22 DISPROVEN, 0 shared commits even for the proven pairs). **The Google Spreadsheets:** Gemini owns the sheet, the SQLite record is the record, lossless round-trip is the rule — with the three workbooks documented (IA-001, Edges at 183,123 rows, Nodes at 254,637 rows). Named gap: no completed sheet→SQLite→sheet round-trip verification receipt exists in the records (UNKNOWN).

### [06 — The Failure Casebook](06-failure-casebook.md) · 39,945 bytes
Eleven cases from 2026-12-03 – 05 (plus the Dec 2 phantom-image rupture, re-dated honestly), each prosecuted in the same form: what failed → the evidence → how the system corrected it → the prevention mechanism built → current state. Cases: the EPIC2 jam (v0.7.3 `Instant::now()` panic on wasm32 starving the Exchange ~12 days — fix PROVEN, close-out still **OPEN**, executions dying silently, cause UNKNOWN); the SkidZ minimap whole-world-frame defect (CLOSED in v19, blind-replay proof); the phantom image (cause UNKNOWN, **OPEN**); the wsig blocker misreport (CLOSED as incident); the Dec 4 ten-failure register F-1…F-10 (OPEN in part); eventd and telemetry vs VM replacements (recovery pattern PROVEN, auto-start UNVERIFIED); the Dec 5 backstop failure (root cause UNKNOWN, OPEN); the factory census v1 scope miss (knowledge closed, exposure OPEN); the Eileen blind-replay FAIL (v18 repair CLOSED; fresh repeat's verdict not in the records); the Release-30 thin bundles (CLOSED, one mapper still unlocated); the NIM-30 token-sizing error (CLOSED). The synthesis names the pattern: the cases still open are exactly where the response stayed verbal instead of becoming architecture.

### [diagrams/](diagrams/INDEX.md) — Canonical diagram collection
35 pre-existing diagram files collected unmodified (space/artifact sources, the lucidota-rfc signed set, KIMI-40 v3, the Cute City investor series, Wreck, LUCI, free-stack, and more), each indexed with origin, date, and a currency verdict against the Dec 5 estate map: **MATCH 0 · STALE 3 · UNKNOWN 29 · NOT FOUND 3**. Finding: no pre-existing canonical diagram could be proven to still match current wiring; the LUCIDOTA Stack Architecture page, LUCI architecture, and free-stack diagram are demonstrably STALE (they predate the Exchange, the Dec 4 model cascade, and the cron layer). The fresh diagrams that do match live in Volume 3.

---

## How to use this atlas

- **Replicating the estate:** start with `~/workspace/factory-1to1/QODER-SETUP-INSTRUCTIONS.md` (the grab list and cleanroom rules), use Volume 3 for how the pieces connect once cloned, and Volume 4 for what each capability's verification state actually is.
- **Investigating a claim:** find it in the volume that owns it, follow its citation to the primary record, and check its ternary state. If the atlas says UNKNOWN, the estate does not currently know — treat any stronger claim from any agent (including Muse) as unproven.
- **Auditing Muse:** Volume 6 is the standing casebook. New failures belong there, in the same form, with the prevention mechanism named — a case without an architectural response is an open case.
- **Updating:** this atlas is a snapshot. When a volume's facts change materially, the volume is revised and this index's byte counts and dates are refreshed; stale volumes are worse than missing ones.

## Full source list (primary records the volumes rest on)

Standing context and directives: `~/AGENTS.md`, `~/SOUL.md` (Rev 2.0, ratified 2026-12-01), `~/USER.md`, `~/MEMORY.md`, `~/workspace/COMPUTATIONAL-COMPETENCE-DIRECTIVE.md`, `~/workspace/OPERATION-2501/PERPETUAL-CONVERGENCE-DIRECTIVE.md`, `~/workspace/go50-lab/charter/PROJECT-2501-RECURSIVE-INSTITUTE.md`, `~/workspace/factory-takeover-2026-11-24/OPERATION-BORING-COMPUTER-SCIENCE.md`, `~/workspace/praxis-janitor/` (PRAXIS-JANITOR, OPERATION-DOOMSDAY, MAXIMUM-THROUGHPUT directives; SOUL revision archive), `~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md`.

Censuses and maps: `~/workspace/factory-1to1/CENSUS.md` (v2), `~/workspace/factory-1to1/ESTATE-MAP.md`, `~/workspace/factory-1to1/QODER-SETUP-INSTRUCTIONS.md` (v2).

Registries and matrices: `~/workspace/capability-registry/registry.jsonl`, `~/workspace/sun-eater/` (closure matrix, campaign registers, carry reports), `~/workspace/rea-lab/results/register.jsonl`.

Systems: `~/workspace/eventd/` (+ `~/hooks/`), `~/workspace/exchange/` (incl. `EPIC2-ENVELOPE-FIX-REPORT.md`, `CLOUDFLARE-PROGRAMMATIC-CONTROL.md`), `~/workspace/organelles/` and the composed-organism skill, `~/workspace/kernel-bench/`, `~/workspace/praxis-janitor/`, `~/workspace/rea-lab/` (vibe-churn incl. `CONVERGENCE.md`; eatme-drinkme EMD-REA-01…12), `~/workspace/skidzontheblock/` + `~/workspace/skidz-release-v16/` + `~/workspace/skidz-art-spec/` + `~/workspace/skidz-art-gen/`, `~/workspace/odin-map/`, `~/workspace/training-data/` (incl. `adaption/RUN-SHEETS.md`), `~/workspace/estate-backup/`, `~/workspace/exposure-census/`, telemetry unit files and presenter source.

Cases and failures: `~/ledger/` (ledger JSONL, incl. seq 23177–23183 and 23520), `~/memory/2026-12-02.md`, `~/memory/2026-12-03.md`, `~/memory/2026-12-04.md`, `~/memory/2026-12-05.md`, `~/workspace/atlas-mapping/` (KE-003 incl. merge adjudication, stage-1 summary, field contract), `~/memory/groups/claude-atlas.md`.

Diagrams: the 35 collected files and their original paths, listed in [diagrams/INDEX.md](diagrams/INDEX.md).

— Muse
