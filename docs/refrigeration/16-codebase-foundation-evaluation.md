# Codebase foundation evaluation and staged decision

Evaluated 2026-12-04. Status: recommended implementation direction for the next R1 vertical slice; no application migration, new product repository or production dependency was introduced by this research. This follows the [FlowLine investigation](15-flowline-investigation.md), the [canonical model](03-engineering-data-model.md) and the independent source/build/package audits. The earlier [completion review](14-review-and-completion-audit.md) predates this supplement.

## Decision

Retain CAD Studio as the working application host for the next valve-station R1 increment. Implement a separate, portable engineering core and persistence boundary; integrate selected ZenitPDF packages behind typed adapters. Keep CircuitPro as a valuable P&ID workflow/source candidate subject to identity, review, concurrency and rights gates. Do not move the whole product to CircuitPro or ZenitPDF now, and do not start a blank host rewrite on current evidence.

This chooses a delivery path, not an eternal host. CAD Studio's script/manifest/history model is not the engineering authority. Every evaluated option needs the new canonical core: physical UUIDs/ports/pieces, evidence-backed unknowns, typed quantities, transactional commands, revisions and coherent issue. Keep those independent of Project UI objects, PIDWire keys, PDF MarkupIDs, mesh node names and worker scripts.

The current R1 goal is a persistent, editable conceptual station with minimal shared-identity P&ID and coherent output. It is not yet a comprehensive PDF takeoff application or a complete intelligent P&ID authoring replacement. Re-evaluate the host when actual workflow evidence changes that priority.

## Verified snapshots and methods

| Source | Snapshot | Investigation boundary |
| --- | --- | --- |
| CAD Studio | Research branch application source at `7590bf540753f222d0a5fc5c62b1cbb35892cadc`; application source unchanged from original baseline | Project/store/output/history/worker/parser/UI composition inspected; whole Debug application built; previous station experiments remain separate evidence |
| CircuitPro-main | `b5225cc841cea5313dddf7da356ce0ac476dadca` | Current source, callers, persistence, topology/review, target/dependency settings and selected tests; separate temporary clone |
| ZenitPDF | `2a5bca189a3e3da1096b8d04f720a58f4fc90d35` | All 20 proposed package manifests classified; critical source contracts and persistence/ledger operations inspected; selected tests and app compilation |
| External adapter probe | Private temporary SwiftPM evaluation executable | Real Zenit measurement engine plus unchanged CAD Studio parser/mesh source; six assertions, no new production host/domain store |

Source/line locators, exact commands, logs and narrow synthetic fixtures are retained privately. Independent codebase audits and a decision reviewer informed this recommendation. Test counts prove the selected paths only; neither source size nor cold-build duration is a product-readiness score. No manual complete application UI workflow, distribution signing/notarization, plant engineering calculation or legal clearance is claimed.

Public source entry points: [CAD Studio worker adapter](../../CADStudio/Python/ModelBuilder.swift), [project metadata store](../../CADStudio/Project/ProjectStore.swift), [Zenit architecture](https://github.com/dsmithnh3/ZenitPDF/blob/2a5bca189a3e3da1096b8d04f720a58f4fc90d35/Docs/Architecture/README.md), [measurement manifest](https://github.com/dsmithnh3/ZenitPDF/blob/2a5bca189a3e3da1096b8d04f720a58f4fc90d35/Packages/ZPDFMeasurementEngine/Package.swift), [persistence manifest](https://github.com/dsmithnh3/ZenitPDF/blob/2a5bca189a3e3da1096b8d04f720a58f4fc90d35/Packages/ZPDFPersistence/Package.swift), [schema inventory defense](https://github.com/dsmithnh3/ZenitPDF/blob/2a5bca189a3e3da1096b8d04f720a58f4fc90d35/Packages/ZPDFPersistence/Sources/ZPDFPersistence/Database/ProjectSchemaInventory.swift) and [third-party notices](https://github.com/dsmithnh3/ZenitPDF/blob/2a5bca189a3e3da1096b8d04f720a58f4fc90d35/THIRD-PARTY-NOTICES.md). Private CircuitPro file/line evidence is retained in its audit rather than copying implementation here.

## Four options compared

| Option | Existing advantage | Remaining work / constraint | Recommendation |
| --- | --- | --- | --- |
| CAD Studio host + new engineering core | Existing station geometry/drawings, native windows/panes and mesh ingestion; compiling small host; MIT source | Replace script-owned authority and regex parameter writes; add engineering store/commands/editor/minimal P&ID; harden save/issue | Use for the next R1 slice with portable packages |
| CircuitPro as primary host | Rich actual P&ID workspace, extraction, editing, typed records and review behavior | Monolithic application-library dependency closure; wire/source identity reconciliation, review rerun semantics, definition pinning and actor boundaries; license ambiguity | Conditional later host/subsystem; not the present product-wide authority |
| ZenitPDF as primary host | Real modular PDF/measurement/ledger infrastructure, document lifecycle and durable persistence | Large PDF/markup-centered AppKit host; page/markup IDs and quantity/schema assumptions differ from physical engineering model | Prefer package-level reuse; choose full host only for a PDF-takeoff-first product |
| New thin integration app/repository | Explicit ownership and composition; external reuse is technically feasible | Still needs the same engineering core plus windows/navigation/document/command integration; new repository alone solves no authority problem | Keep available; require a demonstrated host-specific blocker before rewriting |

## Why CircuitPro is not adopted unchanged

The inspected target is one application library pulling UI, project-library, MLX/VLM/embedding, Markdown and SQLiteVec dependencies. CanvasKit is a source folder with feature-specific calls, not an independently buildable canvas product. Moving files into packages first would not remove these dependencies automatically.

Current persisted valve/relief/equipment and editing records are real and strategically useful. However, equipment/header-tap/OPC/free drawing endpoints are not qualified physical nozzle records. PIDEntity is a read projection rather than a second authoring table. Project/library definition hydration and mutable live snapshots need version-pinned, self-contained engineering equivalents.

Two concrete identity/review gates remain in current source:

- Junction merging can rekey wires while pipe metadata retains obsolete wire-ID assumptions. A repository characterization test expects the actual missing-wire failure. A passing characterization is not a fix.
- Junction review decisions persist through serialization but reclassification replaces junctions and resets review decisions to pending without reconciliation. Reopen survival and rerun survival are different requirements.

SwiftPM and Xcode targets also have different language/concurrency settings. The canonical core should use strict Swift 6 boundaries instead of adopting unchecked live-reference snapshots. Root licensing parameters remain incomplete/restrictive; inspect upstream ownership and distribution rights before direct product-code adoption. This evaluation makes no license-clearance claim.

## Why Zenit packages are useful without adopting its whole model

Actual source supports pure page geometry/measurement APIs, scale/calibration provenance, Decimal takeoff quantities, staged saves, crash markers, integrity checks, migrations and hostile-package refusal. These capabilities address demonstrated gaps in the earlier station and FlowLine experiments.

The type and persistence boundaries still matter:

- PDFPoint is page space, while world geometry and physical ports use explicit engineering frames/units. ZPDFGeometry is not a 3D BREP kernel.
- QuantityDimension supports length powers (including area/volume), angle, currency and count/ratio; it does not provide the required mass/time/pressure/temperature/flow/thermal-duty semantics or gauge/absolute basis.
- Ledger rows and reports are keyed to markup identities. Missing-input values can be excluded from a known subtotal; engineering expected/included/excluded/unresolved membership must wrap that result.
- Project schema validation intentionally rejects foreign/altered objects. Adding engineering tables requires maintained first-party migrations/inventory changes or a deliberately separate domain store with a coherent commit protocol. Do not disable defensive validation.
- Saved PDF revisions, measurement audit and durable working-copy recovery are useful but do not equal immutable snapshots of all engineering entities, topology, calculations and issued artifacts.

The full AppKit app also owns NSDocument lifecycle, menus, tools, presenter graphs and takeoff commands. Importing its portable CanvasCore helpers does not import that entire interactive editor. A successful app compile is not evidence that this domain migration is cheap.

## All 20 proposed Zenit packages

These are integration decisions based on inspected manifests and selected implementation samples, not a claim that every method/test in every package was qualified.

| Package | Use decision | Important dependency / ownership constraint |
| --- | --- | --- |
| ZPDFContracts | Adapter DTO vocabulary/reference | Dependency-free, but PDF/takeoff-specific; do not make it the engineering canonical model |
| ZPDFGeometry | Reuse page algorithms behind frame boundary | Contracts; page transforms, polygons, scale resolution and spatial index |
| ZPDFMeasurementEngine | First adapter candidate | Contracts + Geometry + vendored Clipper2; preserve measurement basis/source/calibration and review |
| ZPDFSnapEngine | Later PDF interaction adapter | Contracts + Geometry + VectorExtraction; snapping cannot accept a physical joint |
| ZPDFVectorExtraction | Reuse as source-observation producer | CoreGraphics scanner; not equipment identity or semantic connectivity |
| ZPDFCanvasCore | Selective helper reuse | UIPresentation + PDFKitBridge; not a complete canvas/editor |
| ZPDFPDFKitBridge | Document adapter | Contracts + VectorExtraction + Objective-C exception barrier; PDF input remains document evidence |
| ZPDFPersistence | Adopt durability patterns; deliberate schema adaptation | Pinned GRDB + Spreadsheet; existing domain/schema/manifest guards remain intact |
| ZPDFQuantityLedger | Projection/report adapter | Contracts + FormulaEngine; add canonical member IDs, pinned revisions and completeness |
| ZPDFFormulaEngine | Takeoff formula adapter/reference | Contracts; dimensional takeoff grammar is not a refrigeration calculation authority |
| ZPDFCompare | Later revision-evidence adapter | PDFKitBridge + VectorExtraction; drawing difference is not automatically an engineering change |
| ZPDFDXF | Later interchange adapter | Drawing entities/units/layers/losses require mapping; no physical-port inference |
| ZPDFSpreadsheet | Bounded parser/archive utility | Grid-of-text cells and ZIP support; preserve field bindings, missing values and reviewed updates |
| ZPDFExport | Later issue projection | Ledger/formula/renderer/PDF/native XLSX closure; wrap with engineering snapshot/hash/issue validation |
| ZPDFSearch | Later evidence search | Persistence + PDFKitBridge; not a general engineering repository |
| ZPDFRasterAnalysis | Observation-only adapter | VectorExtraction; results remain proposals, never automatic snap targets or committed quantities |
| ZPDFMeasureDictionary | Read-only scale evidence | CoreGraphics PDF viewport/measure parser; resolve per-view applicability and review |
| ZPDFDesignSystem | Reference/selective components | UIPresentation types; adapt controls to engineering inspectors/commands |
| ZPDFCollaboration | Later review-pattern reference | Contracts; shared-folder markup merging is not engineering approval or topology reconciliation |
| ZPDFTestingSupport | Test-only reuse | Synthetic fixtures; keep outside production targets and recognition-accuracy claims |

MIT root licensing and individual third-party notices were inspected. Import decisions still require pinned dependency/asset provenance and normal production dependency selection. No new production dependency was added by the evaluation.

## Executed build and verification results

| Check | Actual outcome | Scope / limit |
| --- | --- | --- |
| CAD Studio Debug macOS Xcode build | Exit 0, BUILD SUCCEEDED | Real application target; no existing app test target identified; no UI launch or distribution qualification |
| CircuitPro SwiftPM cold build and JunctionReviewTests | Exit 0; six tests passed | Application library/CLI/test graph compiled; @main app target is excluded by this manifest. Orphan-identity characterization passes by expecting the failure |
| CircuitPro selected identity/reopen/rebuild checks | Exit 0; 31 tests in six suites passed | Includes one audit-only synthetic actual-topology rebuild characterization in a temporary clone; reset is observed, not fixed; not a full-suite claim |
| CircuitPro actual endpoint serialization harness | Exit 0; four endpoint cases preserve UUIDs and malformed UUID is rejected | Drawing endpoint identity only, not physical-port qualification; audit-only test lint also passed |
| Zenit Geometry / MeasurementEngine | Earlier same-snapshot runs: 112 / 224 tests passed | Reused verified results; not rerun simply to inflate verification |
| Zenit selected ledger checks | Exit 0; 18 tests in five suites passed | Exact totals, provenance and formula identity selections |
| Zenit focused persistence/recovery checks | Exit 0; 38 tests in five suites passed | Selected save/reopen/recovery/schema/migration/audit behavior |
| Zenit kill-durability and hostile-package checks | Exit 0; 12 tests in three suites passed, including six save-kill checkpoints | Real separate-process kill and hostile-schema/refusal cases; not every filesystem or power-loss condition |
| Zenit real app SwiftPM compilation | Exit 0, build complete | Compiles app dependency closure; assembled workers/extensions/signing/notarization and manual UI were not validated |
| Independent adapter executable | Exit 0; six assertions passed | Narrow host-independent module/mesh integration described below |

Both larger builds emitted existing warnings, including concurrency/deprecation diagnostics; passing compilation does not mean warning-free or fully hardened. The initial broad Zenit persistence selection included optional long benchmarks and was intentionally stopped; it is recorded as incomplete, then replaced by the completed focused functional run. No benchmark failure or full-suite pass is inferred. Cold-build times under concurrent research workloads are not comparative performance evidence.

Exact source-audit and decision-review reports were reconciled after these results. CircuitPro's successful library build is credited; its unresolved source semantics, rights and full app/UI gates remain separate from that success.

## Independent adapter proof

A separate temporary executable imported real Zenit Contracts/MeasurementEngine and compiled two unchanged MIT CAD Studio mesh/parser files, with the original notice retained. Six assertions passed: a negative-origin calibrated line measured 1 metre; a synthetic UUID survived retag/JSON roundtrip; its physical 1010 mm remained distinct from the plan's 1000 mm; nonfinite geometry was refused; a caller-side page/scale mismatch was refused; and the existing station 3MF loaded as 40 parts/9950 triangles.

This proves narrow host-independent buildability and value separation. It does not map all 40 generated labels to canonical UUIDs, implement ports or a production project store, qualify UI behavior, or pass R1. It supplies a practical extraction seam without making a blank-host rewrite necessary.

## Next implementation and host reconsideration gates

1. Add a pure Swift engineering domain package and transactional store boundary beside the current host. UI, recognition and Python consume/propose typed commands or versioned projections.
2. Replace one station edit path with canonical instance/port/piece records. Preserve source/version/unknowns, retag/move/undo/reopen identity and explicit connection results. Script text is derived output.
3. Integrate only the needed Zenit measurement adapter, retaining source frame/scale/formula version and completeness. Keep measured plan length separate from physical/fabrication quantities.
4. Generate minimal P&ID, geometry and schedules from one snapshot; stage output and publish only a coherent manifest. Exercise invalid edits, worker/save/export failure and stale job completion.
5. Measure the actual integration change set before adopting more UI or extracting broad subsystems. Reuse CircuitPro code only after rights and identity/review/concurrency gates are resolved; its observed behaviors remain valuable design evidence meanwhile.

Move to a new thin host if keeping CAD Studio requires pervasive rewriting of document/command lifecycle or makes major editors maintain separate canonical copies. Move to CircuitPro if P&ID digitization becomes the dominant daily workflow, rights are resolved and its workspace demonstrably reduces authoring work while reconciliation/reopen/strict-concurrency tests pass. Move to Zenit if PDF takeoff/revision review becomes the primary product and an independent engineering domain fits its lifecycle without compromised ownership. Stay with CAD Studio while the slice remains portable and editor integration avoids duplicate authority.

These are explicit reversal criteria. The recommendation is not based on repository names, raw package counts, inherited UI appearance or one successful geometry run. Existing [C01-C54](10-model-implementation-and-validation.md) remain future product acceptance scenarios, not passing tests implied by this architecture evaluation.
