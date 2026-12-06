# THE FULL ATLAS — Canonical Diagrams Index

Collected: 2026-12-05 (America/Vancouver). Collection + audit only — no diagram
was redrawn, edited, or "fixed". Every file in this folder is a byte copy of a
pre-existing estate file; the original path is recorded for each.

Currency baseline: `~/workspace/factory-1to1/ESTATE-MAP.md` (built 2026-12-05
from live reads of the running system) plus the estate's recorded Dec 4, 2026
model cascade (Kimi K3.1 Pro → Mistral Large 4 → StepFun Step-5 → Nemotron
550B). Verdicts: MATCH = still matches current wiring on the evidence compared;
STALE = demonstrably differs; UNKNOWN = cannot verify in this pass (reason
given); NOT FOUND = named target searched for and not located as a file.

**Totals: 35 files collected. Verdicts: MATCH 0 · STALE 3 · UNKNOWN 29 ·
NOT FOUND 3 (named targets/searches, listed at the end).**

---

## Coverage statement — what was searched, where, how

All searches run against `~/workspace` with `find` (name patterns,
case-insensitive), excluding `node_modules/`, `target/`, `.git/`, and the Go
module cache under `tools/` where noted. `~/.hatch` does not exist on this VM
(checked directly); the Space (artifact) sources live in `~/workspace/ts-spaces/`,
with preview/version data in `~/workspace/space_data/` and
`~/workspace/space-versions/`.

| # | Pattern / search | Hits | Estate-canonical hits |
|---|---|---|---|
| P1 | `find . -iname '*lucidota-stack*' -o -iname '*lucidota-live*' -o -iname '*stack-architecture*'` | 7 paths | `ts-spaces/lucidota-stack-architecture/`, `ts-spaces/lucidota-live-dashboard/`, `space_data/` preview dirs for both, `space-versions/lucidota-live-dashboard/`, 2 imagine_media stack-diagram files |
| P2 | `find . \( -iname '*.mmd' -o -iname '*.mermaid' -o -iname '*.dot' -o -iname '*.drawio' -o -iname '*.excalidraw' \)` | 88 | free-stack `architecture.mmd` (+6 duplicate copies in cutecity-git, full-send backup, repomix ×2, spec-reconciliation, cutecity-recovery), lucidota-rfc ×3 `.mmd`, luci-rfc ×1, wreck-plugin-map ×1, kimi-40 ×2 `.dot`. Remainder: 39 temporal-graph data `.dot` files (relationship-graph data, not architecture), 2 casework `security_paths.dot`, third-party testdata/upstream (pprof, go-containerregistry, redis cmake, sun-eater upstream `.drawio`) |
| P3 | `find . \( -iname '*diagram*' -o -iname '*architecture*' -o -iname '*stack*' -o -iname '*flow*' \) \( -iname '*.png' -o -iname '*.svg' -o -iname '*.webp' -o -iname '*.jpg' \)` | 170 | imagine_media ×2 stack diagrams, cute-city-investor-pdf `07-organelle-architecture.png`, wreck-one-pager `diagram.png`. Remainder overwhelmingly third-party: Android SDK drawables, llama.cpp fixtures, OPERATION-NEPOTISM harvested repos, Ghidra docs, upstream docs |
| P4 | Targeted listing/search of `~/workspace/odin-map/`, `~/workspace/factory-takeover-2026-11-24/`, `~/workspace/ts-spaces/` (names matching arch/atlas/map/stack/diagram), `~/workspace/atlas-mapping/` | — | `ts-spaces/diogenes-architecture/` found; odin-map and factory-takeover yielded no architectural diagrams (see NOT FOUND) |
| P5 | Term-frequency comparison of diagram sources vs `factory-1to1/ESTATE-MAP.md` (grep counts for eventd / Exchange / Kimi / Mistral / cron / hook / ledger / Louisiana / named components) | — | Evidence cited per verdict below |

---

## Collected diagrams

### 1. LUCIDOTA Stack Architecture (Space source)
- Copy: `stack-arch__lucidota-stack-architecture.html`
- Original: `~/workspace/ts-spaces/lucidota-stack-architecture/index.html`
- Origin: the `lucidota-stack-architecture` Space (artifact) source tree;
  `space.json` + `.harness/` build records in the same tree.
- Date: 2026-10-11 (file mtime, UTC).
- Format: HTML (self-contained Space page, title "LUCIDOTA Stack Architecture").
- Verdict: **STALE** — the source contains 0 mentions of Exchange, Kimi,
  Mistral, or cron, while ESTATE-MAP.md records Exchange 23×, the Dec 4 model
  cascade (Kimi 8×, Mistral 6×), and crons 28×; it predates the Exchange
  claimant path, the model cascade, and the systemd-supervised eventd wiring
  that ESTATE-MAP documents as current.

### 2. Lucidota Live Dashboard (Space source)
- Copy: `live-dash__lucidota-live-dashboard.html`
- Original: `~/workspace/ts-spaces/lucidota-live-dashboard/index.html`
- Origin: the `lucidota-live-dashboard` Space source tree; versioned snapshots
  also exist under `~/workspace/space-versions/lucidota-live-dashboard/`
  (v1, v2 — not copied; the ts-spaces source is the canonical one).
- Date: 2026-12-05 (file mtime, UTC) — same day as the ESTATE-MAP census.
- Format: HTML.
- Verdict: **UNKNOWN** — same-day currency is plausible, but a dashboard's
  correctness is a property of its live data feeds, which cannot be verified
  from the static source in this pass (source mentions eventd 3× and Exchange
  1×, ledger 0×, cron 0×).

### 3. DIOGENES Architecture (Space source)
- Copy: `diogenes-arch__diogenes-architecture.html`
- Original: `~/workspace/ts-spaces/diogenes-architecture/index.html`
- Origin: the `diogenes-architecture` Space source tree.
- Date: 2026-10-12 (file mtime, UTC).
- Format: HTML (1,468 bytes — a stub-sized page).
- Verdict: **UNKNOWN** — the file is a minimal stub; Diogenes' verified state
  changed materially after October (the Dec 4 release gate work), and the stub
  carries too little content to diff against current wiring.

### 4–9. Lucidota RFC diagrams (signed set)
- Copies: `lucidota-rfc__a-orchestration.mmd` / `.png`,
  `lucidota-rfc__b-topology.mmd` / `.png`,
  `lucidota-rfc__c-receipt-verification.mmd` / `.png`
- Originals: `~/workspace/lucidota-rfc/diagrams/` (each file carries a `.sig`
  signature sidecar in the original tree; signatures were not copied).
- Origin: the Lucidota RFC diagram set (orchestration / topology /
  receipt-verification), agent-authored and signed 2026-11-20.
- Dates: 2026-11-20 (file mtimes, UTC).
- Formats: Mermaid (.mmd) + rendered PNG.
- Verdict: **UNKNOWN** (all six) — design-level RFC diagrams; no node-by-node
  diff against ESTATE-MAP.md was performed in this collection pass, and the
  RFC predates the Dec 5 live census by two weeks.

### 10. LUCI architecture
- Copy: `luci-rfc__luci-architecture.mmd`
- Original: `~/workspace/luci-rfc/luci-architecture.mmd` (companion document:
  `RFC-LUCI-001.md` in the same tree, not a diagram, not copied).
- Origin: LUCI RFC — control-plane design (Gate / Router / Capability Index /
  Empirical Memory / Inference Metrics over Rust execution infrastructure).
- Date: 2026-11-30 (file mtime, UTC).
- Format: Mermaid.
- Verdict: **STALE** — of its named control-plane components, only Louisiana
  appears in ESTATE-MAP.md (7×); "Repair Terminator", "Capability Index", and
  "Empirical Memory" occur 0 times in the current-wiring map. The diagram's
  component names do not match the wiring as censused on Dec 5.

### 11–12. Wreck plugin map
- Copies: `wreck__wreck-plugin-map.mmd`, `wreck__wreck-plugin-map.png`
- Originals: `~/workspace/wreck-plugin-map/wreck-plugin-map.mmd` / `.png`
  (`.sig` sidecars in the original tree, not copied).
- Origin: Wreck plugin/crate inventory mapping lane (see `WORKLOG.md` in the
  original tree).
- Date: 2026-11-20 (file mtimes, UTC).
- Formats: Mermaid + rendered PNG.
- Verdict: **UNKNOWN** (both) — a Nov 20 snapshot of the Wreck crate/plugin
  graph; crate-level equivalence against the current tree was not re-verified
  in this pass.

### 13. Free-stack architecture
- Copy: `free-stack__architecture.mmd`
- Original: `~/workspace/free-stack/architecture.mmd` (canonical copy; six
  duplicate copies exist in cutecity-git, full-send/.backup-stage, repomix
  ×2, spec-reconciliation, and cutecity-recovery — duplicates not copied).
- Origin: free-stack programme plan (Oct 5–7, 2026 working tree:
  MASTER-PLAN-2026-10-05.md and dated logs alongside it).
- Date: 2026-10-06 (file mtime, UTC).
- Format: Mermaid (layered flowchart: operator / brains / build / create /
  glue / output layers).
- Verdict: **STALE** — its "free AI inference (router order)" layer predates
  the Dec 4, 2026 operator model cascade recorded in ESTATE-MAP.md and estate
  memory; ESTATE-MAP.md mentions free-stack only 2× and documents the current
  estate as the organelle/Rust system, not this Oct 2026 layering.

### 14–19. KIMI-40 v3 architecture set
- Copies: `kimi40__SYSTEM.dot`, `kimi40__SYSTEM.svg`, `kimi40__40-PLACEMENT.dot`,
  `kimi40__40-PLACEMENT.svg`, `kimi40__SYSTEM-MAP.md`, `kimi40__40-WIRING.md`
- Originals: `~/workspace/kimi-40-wide/kimi40-v3/architecture/` (a
  `wiring.json` also lives there; it is data, not a diagram, and was not
  copied).
- Origin: KIMI-40 campaign, v3 architecture lane — authority/information-flow
  and placement diagrams for the 40-lane system.
- Date: 2026-11-30 (file mtimes, UTC).
- Formats: Graphviz (.dot) + rendered SVG; two Markdown map/wiring documents.
- Verdict: **UNKNOWN** (all six) — SYSTEM.dot labels itself "authority and
  information flow (target)": it is a target architecture, not an as-built
  record, so it cannot MATCH current wiring by its own framing; whether the
  target was reached is not established by these files.

### 20–30. Cute City investor-PDF diagram series (11 assets)
- Copies: `investor-pdf__01-ecosystem-overview.png`,
  `investor-pdf__02-subgraph-organelles.png`,
  `investor-pdf__03-subgraph-cutecity.png`,
  `investor-pdf__04-map-harbour-green.png`, `investor-pdf__05-geo-coverage.png`,
  `investor-pdf__06-timeline.png`, `investor-pdf__07-organelle-architecture.png`,
  `investor-pdf__08-ecosystem-scale.png`, `investor-pdf__09-control-planes.png`,
  `investor-pdf__10-claim-reconciler.png`, `investor-pdf__11-interfaces.png`
- Originals: `~/workspace/cute-city-investor-pdf/assets/` (`.sig` sidecars in
  the original tree, not copied; descriptions and hashes in
  `assets/ASSET-MANIFEST.md`).
- Origin: visual-assets lane for the Cute City investor PDF, rendered
  2026-11-20 with matplotlib/PIL/networkx from the then-current ecosystem
  census (per ASSET-MANIFEST.md: e.g. #01 aggregates 2,284 nodes / 1,325
  edges; #07 shows the organelle system architecture; #09 the control planes
  A–G). #04/#05 are geographic maps and #06 a timeline — included because
  they are numbered members of the same canonical diagram series.
- Date: 2026-11-20 (manifest render date; file mtimes agree, UTC).
- Format: PNG, 3300 × 2550.
- Verdict: **UNKNOWN** (all eleven) — point-in-time renders of the Nov 20
  census; the underlying counts were not re-censused in this pass, so neither
  MATCH nor STALE is proven for the series.

### 31–32. Wreck one-pager diagram
- Copies: `wreck-one-pager__diagram.png`, `wreck-one-pager__diagram.html`
- Originals: `~/workspace/wreck-one-pager/build/diagram.png` / `diagram.html`
  (built by `build-one-pager.py` in the same tree).
- Origin: Wreck one-pager build lane.
- Date: 2026-11-20 (file mtimes, UTC).
- Formats: PNG + HTML source.
- Verdict: **UNKNOWN** (both) — no comparison of the one-pager's depicted
  Wreck wiring against ESTATE-MAP.md was performed in this pass.

### 33. Lucidota stack diagram (AI-generated image)
- Copy: `imagine__lucidota-stack-diagram.webp`
- Original: `~/workspace/imagine_media/media-generation-lucidota-stack-diagram-0-14d6f46b-b8cd-49b1-a0c8-d48f7aa9c753.webp`
  (generation record: `media-generation-lucidota-stack-diagram-1791702736.json`
  alongside it).
- Origin: media-generation pipeline output.
- Date: 2026-10-11 (file mtime, UTC).
- Format: WebP image.
- Verdict: **UNKNOWN** — an AI-generated illustration, never an authoritative
  wiring record; its depicted stack was not diffed against ESTATE-MAP.md.

### 34. Cute City stack diagram (AI-generated image)
- Copy: `imagine__cute-city-stack.webp`
- Original: `~/workspace/imagine_media/media-generation-cute-city-stack-0-5625b339-9947-4e70-b8f0-d5d08afe282e.webp`
- Origin: media-generation pipeline output.
- Date: 2026-11-27 (file mtime, UTC).
- Format: WebP image.
- Verdict: **UNKNOWN** — same basis as #33: generated illustration, not a
  verified wiring record.

### 35. Memory-system architecture
- Copy: `memory-system__architecture.png`
- Original: `~/workspace/city/memory-system/docs/architecture.png`
- Origin: memory-system project documentation under `~/workspace/city/`.
- Date: 2026-10-13 (file mtime, UTC).
- Format: PNG.
- Verdict: **UNKNOWN** — no current-wiring baseline for the memory-system
  project was located in ESTATE-MAP.md to diff against in this pass.

---

## NOT FOUND

1. **Factory-takeover diagrams** — searched
   `~/workspace/factory-takeover-2026-11-24/` with
   `find … -iname '*diagram*' -o -iname '*.mmd' -o -iname '*.svg' -o -iname '*architecture*'`.
   No architectural diagrams exist in that tree; the `.svg` hits are
   unrelated SkidZ game art and self-host-package UI icons inside scratch /
   evidence subtrees.
2. **Odin map architectural diagrams** — `~/workspace/odin-map/` was searched
   in full (file listing plus a Markdown grep for `mermaid|diagram`, zero
   hits). The tree is a geographic mapping project: City of Vancouver /
   TransLink / lidar open-data layers under `layers/`, and rendered
   geographic maps under `build/` (`odin-map.html`, `odin-map-city.html`,
   etc.). Those are maps of the city, not architectural diagrams of the
   estate, and were not collected.
3. **Estate-authored `.drawio` / `.excalidraw` files** — pattern P2 found
   none. The only `.drawio` hit in the estate is third-party upstream
   (`sun-eater/upstream/agent-governance-toolkit/docs/diagrams/architecture-overview.drawio`),
   which is not an estate diagram and was not collected. Likewise excluded as
   third-party/upstream: the sun-eater upstream architecture PNG/SVG set,
   OPERATION-NEPOTISM harvested-repo diagrams, and vendored toolchain docs.

## Exclusions (found but deliberately not collected)

- Duplicate copies of `free-stack/architecture.mmd` (6, listed under #13).
- `space-versions/lucidota-live-dashboard/` v1/v2 snapshots (superseded by
  the canonical ts-spaces source, #2).
- `temporal-graph/dots/*.dot` (39 files): relationship-graph data exports,
  not architecture diagrams.
- `casework-finish/**/security_paths.dot` (2 copies): a security-casework
  path graph from a client casework tree, not an estate architecture diagram.
- Signature sidecars (`.sig`) for the lucidota-rfc, wreck-plugin-map, and
  investor-PDF files: left in the original trees; the copies here are
  unsigned working copies of the same bytes.

— Muse
