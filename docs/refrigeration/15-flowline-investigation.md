# FlowLine archive and isometric-starter investigation

Observed 2026-12-04. Supplement to the previous [source coverage](11-expanded-source-coverage.md) and [completion audit](14-review-and-completion-audit.md). This is a newly supplied source collection and an additional starter-code context; the earlier 17-collection/26-context counts describe their original scope. No vendor code/resources, source drawing or private payload is included here.

## Recommendation

Use this source to inform a small isometric interaction/projection adapter over the [canonical engineering model](03-engineering-data-model.md). Retain persistent component/port/piece/revision authority in CAD Studio. The starter demonstrates basic UUID-backed sketches, a compact canvas/palette workflow, procedural glyphs and model-space lengths, but its current behavior needs substantial hardening before dependable quantities or installation output.

A standalone sketch prototype can test interactions early with explicit conceptual limitations. Production piping isometrics remain R3, after persistent records and connected routing. This investigation does not justify replacing the proposed domain model with a separate drawing-only database or advancing recognition/rules ahead of record gates.

## What was inspected and verified

The collection contains a static vendor-app investigation, an evidence bundle, bulk approximate pseudo-C, reconstructed reference material and a separate macOS Swift starter. The vendor app and starter are different targets; starter defects below are not attributed to the shipped vendor app.

| Evidence | Actual check | Boundary |
| --- | --- | --- |
| Vendor binary copy | SHA256 matches archive manifest; Mach-O load command retains cryptid 1 and one 4096-byte encrypted range | Binary was not run or decrypted; directory naming does not prove decryption |
| Evidence bundle | Parsed 183 records with unique IDs; 173 builtin/ten Ghidra records; three unknown entries | 47,915 pseudo-C files were counted, not independently verified as source; much of a binary may be SDK/runtime code |
| Report traceability | Full report reference set checked against exported IDs | One unavailable record is explicitly disclosed by the archive; historical counts/address/handoff text also drift |
| Starter source | Complete twelve Swift source files, test file, specification, manifest and relevant project configuration inspected | Clean-room/original-code language is the archive's provenance claim, not independently established development history |
| Starter build/tests | Isolated Xcode macOS test run succeeded: ten tests in one suite passed | Positive/basic unit coverage; no manual editor interaction session or vendor runtime test |
| Focused probes | Compiled unchanged model/math/store/export source with an external Swift harness; generated CSV/PDF artifacts and structured results | Harness exit 0 records observations, including incorrect behavior; it is not a passing product-acceptance suite |
| Output review | Strict CSV parse; PDF page/text checks; visual review of synthetic 50-row BOM and single-fitting drawing | Source-specific synthetic examples, not a full export qualification |
| Style lint | Installed default SwiftLint exited 2: 61 errors/41 warnings | No project lint configuration supplied; predominantly style/naming, distinct from compiler/test success |

Original collection files were not edited. Selected hashes, commands, logs, probe source/results and synthetic renders are retained in the private research evidence directory. No dependency was installed.

## Implemented patterns worth considering

- Codable/Sendable project, pipe, fitting and weld structs have UUIDs. This is actual basic persistent sketch identity, stronger than the valve-station script's temporary metadata, while still lacking version-pinned definitions, explicit ports and reviewed engineering identity.
- Main-actor observable editor state, a project sidebar and compact fitting palette support a focused native workflow. Engineering mutations still require a validated transactional command boundary.
- One procedural glyph definition serves canvas and PDF paths. Independently authored symbol geometry can be shared, but transforms, annotation layout, style and content bounds must also match for whole-document parity.
- Three-dimensional endpoint math provides Euclidean model length. It does not supply real-world scale, fitting takeouts, joint allowances or physical pipe cut length automatically.
- Grouped schedules and separate CSV/BOM/drawing exports are useful projections once canonical member/configuration identity and output validation are dependable.

## Concrete findings

| Priority / finding | Observed or source-derived result | Required correction / product implication |
| --- | --- | --- |
| High: signed drawing/riser math | Direct delta (-4,0,0) snapped to zero. Vertical screen delta passed through the actual z=0 inverse and Shift-allowed snap also yielded zero. Diagonal (2,2,0) became (3,3,0) | Explicit drafting plane/axis/depth, signed directions and consistent lattice normalization. Test full input pipeline rather than supplying an artificial z value |
| High: project-scoped undo | Rename A, select B, undo: A reverted while B remained selected | History scoped by project/revision; stale captured project writes rejected. Undo in one project cannot silently mutate another |
| High: failed-save honesty | Invalid temporary storage root logged a save error while in-memory rename remained applied; API exposed no failure result | Typed failure/unsaved/retry state and prior committed-state recovery. Atomic individual-file writes are insufficient for whole workflow integrity |
| High: BOM configuration identity | Two reducers with equal inlet size/different outlet sizes merged into one row, quantity two | Group by pinned orderable variant/configuration, not only primary NPS/type. Preserve member IDs and count/quantity basis |
| High: physical-unit semantics | API change inches→mm kept a 100-unit pipe numeric100, merely changing suffix; complete scale/mode editing was not wired | Canonical physical lengths or explicit free-sketch units; conversion-aware display; reviewed calibration before physical takeoff |
| High: BOM PDF completeness | Fifty synthetic rows emitted one page; extraction contained only rows0–32; visual review showed clipping, inverted table placement and overpainted text | Correct coordinates, pagination, repeated headings, wrapping and exact row-coverage checks |
| High: glyph/annotation bounds | A single large relief-valve fitting produced a drawing with header/footer/border but no visible fitting | Fit rendered bounds including rotated glyphs, strokes, text and welds; define empty/degenerate cases and reserve header/footer regions |
| Medium: export controls | Source ignores selected Tabloid size by always using Letter base; color flag is passed but unused; lean angle not applied | Honor or remove options; verify page size/orientation/style/layers and canvas/export parity |
| Medium: CSV escaping | Material text containing comma/quotes failed strict CSV parsing | Escape quotes, separators and line breaks; parse back to original fields and quantity semantics |
| Medium: gesture/picking | Source repeatedly adds cumulative translation to pan; picking inverse-projects to z=0 before 3D distance; click placement relies on a minimum-distance drag | Baseline/incremental pan, screen-space hit tolerance and depth disambiguation; actual click/drag/zoom interaction tests. These concerns were not UI-reproduced |

These findings are from the inspected starter source and isolated probes. The ten passing supplied tests do not cover or refute them. The current investigation documents defects; it does not fix the starter.

## Gaps against the specification and refrigeration requirements

Several specification features are broader than the implemented wiring: free/scaled conversion, project sharing/import, complete spec pickers and fitting overrides, offset runs and lean rotation. Serialized fields and readable content-type declarations do not prove a working UI workflow. Keep feature claims at the level demonstrated.

The starter has no explicit physical port/joint graph, definition revision pins, evidence claims, required unknowns, service/rating compatibility, insulation/access/support envelopes, immutable engineering snapshots or coherent issue manifest. Its welds are drafting annotations, not fabricated/inspected weld records. Built-in material defaults have no project service qualification. Fitting symbol size is not port-to-port distance or a dimensional standard.

The vendor reference/reconstruction tier remains reference-only and is not copied into CAD Studio. The archive's clean-room label alone does not establish provenance or asset redistribution rights. No protected-page decryption or trial/entitlement work is needed for this product investigation.

## Model and workflow consequences

Use existing ComponentInstance/Port/Joint/PipePiece, representation links, DrawingViewRegion and scoped annotation records. No new competing canonical graph is needed. Isometric presentation state includes plane/axis selection, view transform, symbol placement and annotation offsets, while physical edits use the shared command service. Deleting/retagging/moving preserves canonical identity and updates exact dependent quantities and views.

BOM keys must include the complete orderable configuration: reducer inlet/outlet, tee run/branch, olet type, flange/end variants and pinned specification. Keep source instance IDs and incomplete/excluded member status. Changing a project default never silently rewrites already instantiated/published specifications.

An output contract must cover page settings, all rendered extents, pagination and CSV parse-back, in addition to successful file creation. Defer a general diagram editor; a bounded route-derived isometric adapter plus a small, independently authored symbol catalog is the recommended later investment. See the added [C49-C54 scenarios](10-model-implementation-and-validation.md#flowline-derived-interaction-and-output-scenarios).
