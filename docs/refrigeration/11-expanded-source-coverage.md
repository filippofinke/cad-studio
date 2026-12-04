# Expanded source coverage and evidence boundaries

Research date: 2026-12-04. This register supplements the original [repository evidence](08-repository-evidence.md) and [primary-source register](09-primary-source-register.md). It records actual inspection scope, not a claim that every supplied file has been read or every source implementation has been tested. Exact private paths, remote IDs, hashes and page/cell locators remain in the private evidence reports.

## Supplied collections

The expanded request contains 17 unique source collections: two Drive folders, three DEVONthink databases and twelve local roots. The repeated CAD Files path counts once. The original Test Project is an additional proof fixture, not another independent manufacturer source. Inventories count path entries or accessible records, not unique products or verified facts.

| ID | Supplied collection | Content actually inspected | Boundary |
| --- | --- | --- | --- |
| S01 | Drive Test P&ID's | Project notes, latest and smaller schema-3 sidecars, detections, traced runs, graph, off-page cross-reference/review decisions, main and alternate PDF text | Latest 20 MB sidecar fully parsed; five representative pages visually checked across three PDFs; graph is not whole-set topology |
| S02 | Drive OEM Engineering Data Workspace | All five top-level groups; selected OEM branches; actual BAC/EVAPCO CSVs, flags, workbook structures/dictionary, native summary, three OEM PDFs and one CAD package | Not every OEM, model, source page, workbook value or archive revision qualified |
| S03 | DEVONthink Standards, Codes & Resources | Selected historical standard excerpts, inspection checklist and ventilation workbook text | 270 accessible PDF matches; neither exhaustive reading nor current project adoption established |
| S04 | DEVONthink Manufacturers | Modular station technical sheet and hermetic pump manual; additional pump evidence | 391 accessible PDF matches; selected operating/variant semantics, not complete catalog qualification |
| S05 | DEVONthink CIMCO Refrigeration | Piping specification, vessel data report and visually inspected vessel drawing | 949 accessible PDF matches; private examples do not set universal design criteria |
| S06 | DDC Skills for AI Agents in Construction | Inventory, selected requirement/checking, quantity, units and lineage examples | 720 entries; toolkit patterns, not proven refrigeration algorithms |
| S07 | CIMCO Resources | Representative fabrication/BOM, vessel/nozzle/order, insulation, charge workbook and equipment master artifacts | 654 entries; workbook macros and calculations not executed |
| S08 | CAD Files | Representative OEM drawings/manuals, CAD metadata, STEP unit contexts, ZIP members and asset-purpose distinctions | 965 entries; not a geometric audit of every model; installers not executed |
| S09 | Archived P&ID OCR analyzer skill files | Skill as source artifact and six Python files covering OCR, deduplication and inferred links | Nine entries; recognition claims not reproduced |
| S10 | Pipeline Plan Review and Recommendations PDF | Fifteen-page review text and representative rendered page | Recommendations are documentary evidence, not implemented product behavior |
| S11 | Archived macOS Swift projects | Native detector ownership, corrections, tiling, feedback and evaluation plumbing; relevant test bodies | 6,438 entries including many images; app/training pipeline not executed |
| S12 | Industrial Refrigeration Database archive | Catalog/scraper source, identifiers, missing-value and completeness semantics | 10,711 entries including 9,720 PDFs; not a plant database or all-document review |
| S13 | Claude App Files and Artifacts | UI/demo implementations and recognition/selection claims | 78 entries; timers and mock results do not establish recognition capability |
| S14 | CIMCO Refrigeration v2 archive | Project/workspace templates, phases and external document references | 2,814 entries; customer payloads excluded; commercial stages are not commissioning gates |
| S15 | Current refrigeration-engineering workspace | Actual current source/contracts and workspace state | 2,449 entries; includes copies/uncommitted material; not a clean released package |
| S16 | Research & Investigations | Research comparisons, negative results, benchmark/input-regime distinctions | 29 entries; historical metrics not rerun |
| S17 | Rule-Based Autocorrection P&ID | Paper, TeX and rule metadata; figure showing implemented versus envisioned boundaries | Nine entries; no runnable local autocorrection implementation established |

The nine archive/software roots S09-S17 contain 22,538 inventoried entries after pruning dependencies/generated internals. S06-S08 contain 2,339 entries. Selected-source integrity checks matched 31 archive hashes and 28 resource/CAD hashes. These counts measure inventory and evidence reproducibility, not semantic coverage or engineering acceptance.

DEVONthink access used its connector, honored exclusions and did not traverse database packages. Drive retrieval used the connected plugin. Source material, customer values and licensed tables are not redistributed here.

## Current-main and additional repository correction

The original pass covered 18 targeted codebase contexts. Bidwright was revisited at its current main rather than counted twice. Two CircuitPro repositories and six additional contract-bearing repositories extend that total to 26 contexts. This does not mean 26 complete application audits or that every repository was inspected at remote main.

| Source | Snapshot / branch | Finding and practical implication |
| --- | --- | --- |
| bidwright-original | main `462615173eb7eb41968b27a3238d3c5cb68f09dd` | Real drawing entities, attributes, relations, geometry-derived observation IDs and graph writers exist alongside BIM/quantity ingestion. Receiver rows may be deleted/recreated; preserve canonical UUIDs outside transient receiver IDs. |
| CircuitPro-main | main `7342941ef8ea61fbfd75ee9157954d2977ef5efb` | Substantial persisted P&ID valve/relief/equipment records, wire identity, projections, schedules and approximate ammonia calculations. Nonpersisted projections are read models; proximity topology and schematic length are not physical fabrication records. |
| CircuitPro_NH3 | main `3c19edc73df110a9b5de457e9ecc0689d266df63` | Inspected code remains a PCB component/pin/wire/trace application. Reuse generic identity/document concepts only; the name does not establish refrigeration implementation. |
| 3d-scada-sdk | develop `6e7d8c8207ea4d8eb98234c0e762da833ee89bfb` | Actual typed multidomain ports, physical connections, logical associations, migrations and 2D projections. Real hydraulic solver is scoped to water, not ammonia. |
| Ammonia estimating derivative | Separate private main inspected | Persistent refrigeration equipment, tags, lines, valves, instruments, relief and inventory records materially expand generic BIM contracts. Equipment-level endpoints still require explicit nozzle resolution. |
| Flowex | master inspected | Extraction-run/node/edge persistence preserves polylines and off-page evidence. Observed artwork is not accepted physical topology. |
| Intelligent-PID-App | main inspected | Editable equipment/nozzle/piping records and history exist; guessed defaults and fixed-confidence suggestions must not become engineering facts. |
| coldcalc | main inspected | Actual load-calculation input/result/version persistence and engine consumer. Source benchmark claims were not rerun. |
| pidkit-digitizer | main inspected | Deterministic extraction/exchange adapters and independent validator orchestration exist. Report each validator actually run; toolkit presence does not qualify a particular export. |

Private snapshots and file-level locators are retained privately. Reuse requires a separate license review: the estimating original has copyleft material; CircuitPro variants contain Business Source License restrictions/ambiguities; absent license metadata does not grant reuse. No source code was copied.

Remote drift was checked for selected earlier local evidence: OpenIso, pid-guidance and supacad matched inspected local heads. IPD's private remote diverged in capture/import/UI material; the previous core-contract observations remain local evidence. Text-to-CAD public main was two commits behind the inspected local branch; its cloud history is separate. P&ID reviewer had no configured remote. Do not relabel these as identical current-main audits.

## Important source corrections

- The P&ID cross-reference covers 26 sheets, while the inspected graph contains 108 nodes and 130 edges on a single sheet; these are different coverage scopes. Empty per-page status does not certify completeness.
- The detection collection contains 1,951 unreviewed items. Promotion state does not establish review, field existence or physical connection acceptance.
- Far-label review records concern the line_id_read axis. Verdict-bearing decisions do not approve other engineering attributes or endpoints; four notes without verdicts remain notes.
- Live OEM data supersedes older startup/export statements: BAC stage2 and Frick datasets exist, and EVAPCO correction/base-duty data was added. File existence still does not settle unresolved engineering flags.
- BAC stage1 has 824 rows/52 fields; stage2 has 2,086 rows/156 fields. They have different scopes and cannot be summed into a unique-product count.
- Parsed review collections include 620 BAC stage2 flags and 2,496 EVAPCO flags, including 88 marked ERROR. Keep field-level restrictions visible; neither all-valid nor library-wide failure follows from these counts.
- EVAPCO workbook structure contains 76 sheets and a 335-row dictionary including header; BAC has 57 sheets and no sheet titled Data Dictionary. Dictionary units alone do not establish rating conditions.
- One manufacturer CAD ZIP contains 238 DXF members; the sampled header declares inches. That is package/header evidence, not geometry or construction qualification.

## Verification and exclusions

The targeted Bidwright pure/mock-domain run passed 114 tests, failed zero and skipped zero. It used Node 26 native TypeScript with a temporary import-resolution hook, without database/services or dependency installation; it is not the project's full CI/typecheck or Postgres integration run. CircuitPro builds/tests and other additional source suites were inspected where relevant but not executed in this research.

No exhaustive training evaluation, plant sizing, structural analysis, standards adoption assessment or factory acceptance was performed. Remaining metadata-only candidates are not counted as inspected implementations. Additional broad repository exploration is deferred in favor of the [focused checks](13-focused-check-results.md) and implementation gates.
