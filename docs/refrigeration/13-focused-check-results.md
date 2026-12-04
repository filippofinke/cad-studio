# Focused checks: results and remaining product gates

Observed 2026-12-04. These checks complete the selected evidence review: latest P&ID sidecar, representative drawing visuals, current station regeneration/edits and reusable-component coverage. They do not implement absent CAD Studio product capabilities or qualify a refrigeration design. Private reports preserve exact commands, locators, hashes, logs, renders and structured results; customer drawings and proprietary tables are not published.

## Check 1: latest sidecar and drawing evidence

**Completed.** The authenticated Drive-plugin raw artifact was materialized locally, parsed completely and SHA256-checked against provider metadata. The 20,378,046-byte latest sidecar is schema 3 with 26 page buckets and 23,433 elements. Its source-PDF hash matches the fetched 26-page main drawing. There were no duplicate element IDs or page-index/bucket mismatches.

| Measured field | Result | Meaning |
| --- | --- | --- |
| Review state | 23,432 pending; 1 accepted | Observation review coverage, not equipment quantities |
| Provenance | 23,306 machine; 127 userEdited | Editing does not imply acceptance |
| Category | 23,187 tag; 224 shape; 22 label | Native text contributes many observations unrelated to installed asset count |
| Analyzer runs | Eleven records, all marked success | Execution status only; historical finding counts cannot be summed into current unique detections |
| Bbox origins | 116 records have a negative first-pair coordinate | Preserve raw coordinates; resolve frame/crop semantics rather than silently clamp |

Representative visual review covered five complete physical pages across three PDFs: the main house legend, two main process schematics, a separate generic legend and an alternate sheet combining an isometric, plan and detail. Source bytes matched provider checksums; Poppler rendering and page inspection succeeded. No browser retrieval was used.

Concrete findings:

- Project-specific sensor/symbol meanings differ from generic legend examples. Store legend scope and evidence; a generic classifier label cannot override the house legend.
- Junction dots, crossing lines, arrows, illustration strokes and dashed controls coexist. Geometric intersection alone does not establish a physical connection; process and signal graphs remain separate.
- Off-page connectors carry destination sheet, designator and line identity as separate claims, with ambiguity/conflict disposition.
- A single sheet can mix a scaled plan, north marker, unscaled isometric and detail. Add `DrawingViewRegion` with panel boundary, view kind, scale state/value, rotation/frame and linked canonical entities. Do not apply one sheet-wide scale or infer fabrication length from an unscaled isometric.
- The separately inspected 26-sheet cross-reference and single-sheet 108-node/130-edge graph remain different coverage products. Neither complete JSON parsing nor rendered pages establishes complete process topology.

No all-page visual/tag audit, independently labeled recognition benchmark or cross-sheet engineering approval is claimed. Those are later application qualification gates, not unresolved file-access gaps.

## Check 2: station workflow and parameter changes

**Completed as a check of the existing proof.** Source script SHA256: `44c8f188b27f36e6a99665cb01fb46e3dbe6a7ca27fe079daadc56864bf97d9e`. Runs wrote only isolated derivatives. The installed CAD Studio Python environment supplied Python 3.12.13, build123d 0.13.0, OCP 8.0.1.1 and matplotlib 3.11.2. No dependency was installed.

| Case / executed verification | Actual result |
| --- | --- |
| Full baseline `model.py` | Exit 0; 40 valid parts; zero detected volumetric overlaps; full export pipeline 10.2 s |
| STEP reimport | Forty children/solids, all valid; correct 5625.784 × 1371.6 × 2133.6 mm bounds; labels retained with spaces normalized to underscores |
| LF spacing 508 → 608 mm, full export | Exit 0; 40 parts; zero overlaps; 9.2 s; drawing spacing 20 → 23.94 in; component positions/adjacent pipe lengths updated |
| LF offset moved 50 mm, geometry check | Forty valid parts, zero overlaps |
| LF OD 33.4 → 40 mm, geometry check | Forty valid parts, zero overlaps; illustrative size edit, not qualified nominal-size selection |
| LF spacing 50 mm, full export | Exit 0 despite four omitted pipe pieces and nine overlaps; STEP/STL/3MF/plate/PDF/manifest all emitted |
| LF elevation 914.4 → 1014.4 mm, full export | Forty valid parts, zero overlaps; drawing centerline 36 → 39.94 in; all pipe-piece lengths unchanged; regenerated LF sheet visually checked |
| Arbitrary positive LF OD 41.2345 mm, full export | Forty valid parts, zero overlaps; no catalog-size validation exists; conceptual notices remain |
| Injected STEP-export exception after mesh writes | Exception propagated; new STL/3MF remained beside old STEP/plate/drawings/manifest; stale manifest still recorded baseline spacing |
| Negative LF OD | Kernel `Standard_Failure` with empty message; missing actionable parameter validation |
| Original PDF review | Six A3 landscape pages rendered and visually inspected; no missing page/gross clipping; crowded leaders and small service annotations remain |

The baseline current frame is 221.49 × 54 × 84 in, not the historical chat's 144-in length. The manifest reports a 281 × 105 mm print plate footprint. Both values have been corrected in the [proof report](02-valve-station-proof-of-concept.md). Single timings are not throughput benchmarks; cumulative export log checkpoints are not independent phase durations.

The six LF pipe-piece lengths reconcile numerically after the spacing edit:

| Piece | Baseline mm | Edited mm |
| --- | ---: | ---: |
| LF-P1 | 1706.442 | 1506.442 |
| LF-P2 | 321.07 | 421.07 |
| LF-P3 | 327.1 | 427.1 |
| LF-P4 | 345.19 | 445.19 |
| LF-P5 | 339.16 | 439.16 |
| LF-P6 | 1706.442 | 1506.442 |

The mid-export fault was injected only in an isolated wrapper, which raised an expected `OSError` at the STEP writer after mesh output. The harness captured the exception; its own exit 0 does not mean export success. Hash comparison proved only the two model meshes changed, and the new STL matched the successful spacing-edited STL. This tests the script exporter, not CAD Studio UI recovery.

This shows coherent geometric/drawing parameter propagation. It does not create a persistent engineering length schedule: temporary metadata is cleared/rebuilt, and the manifest groups quantities into 17 rows. Fixed total pipe length is redistributed, so unchanged solid volume is expected; solid OD cylinders do not represent steel material volume.

## Check 3: complete source-to-issued-record trace

**Completed as a capability assessment; R1 is not passed.** The existing chain starts with illustrative script constants, not qualified OEM evidence. No test wrapper can make absent records persistent.

| Trace stage | Existing proof | Required next implementation |
| --- | --- | --- |
| Source evidence → definition | Placeholder constants; no evidence/definition revision pins | Claims, sources and published immutable definitions |
| Definition → instance | Reconstructed labels and transient `_META` | Persisted UUIDs, tag aliases and parameter state |
| Instance → ports | Face coordinates can be inferred from geometry | Stable port keys/instances with end/size/rating evidence |
| Ports → connection/piece | Gap geometry inferred from sequence | Explicit Joint/PipePiece and logical/physical mappings |
| Edit → reopen | Script regeneration works; no canonical project record roundtrip | Typed transactional commands, undo, save/reopen and stable unrelated IDs |
| Revision → drawings/BOM | Six conceptual sheets and grouped manifest | Immutable snapshot, individual schedules and coherent staged issue manifest |

Consequently insertion/retag/reopen identity, compatibility, maintenance access, insulation and support adequacy remain absent product capabilities. They are not tests that passed, nor defects in an implemented record layer. The tested invalid-spacing export is a demonstrated defect in the existing proof's validation/issue behavior.

## Check 4: reusable component coverage

The [component-system matrix](04-reusable-component-system.md#equipment-family-coverage-and-qualification) separates actual source evidence from implemented reusable definitions and project-qualified values. The common findings are explicit process/auxiliary ports, configuration-specific connection dimensions, independent service/removal/insulation envelopes and source-backed support interfaces. Availability of an OEM manual or model does not mean a definition is implemented or approved.

## Closed research tasks and implementation handoff

| Focused task | Research status | Product status |
| --- | --- | --- |
| Latest sidecar content and source binding | Complete parse/hash/consistency checks | Reviewed import adapter proposed |
| Representative drawing visuals | Complete five-page sample and all six proof sheets | Panel-aware representation and readable issue gates proposed |
| Station valid/invalid edits, elevation, arbitrary OD and partial-export failure | Complete isolated dynamic checks | Validation/export defect demonstrated; persistence slice absent |
| Equipment-family detail and evidence gaps | Complete matrix and release minimum | Starter catalog and qualifications still to implement |
| Source-to-model/release crosswalk | Complete documentation | Acceptance scenarios remain requirements until implemented/tested |

First implement persistent IDs/definitions/ports/pieces and input-boundary validation together with an inspector/editor. Then stage exports from one snapshot and add component/piece schedules. Demonstrate minimal P&ID shared identity before expanding equipment layouts. Isometrics, recognition, estimating and rules follow dependable records, as specified in the [roadmap](06-roadmap-and-release-gates.md).
