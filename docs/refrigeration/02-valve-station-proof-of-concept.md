# Valve station proof of concept: evidence and improvements

Status: verified conceptual geometry experiment with unverified engineering assumptions. Review date: 2026-12-04.

## Test and evidence boundary

The existing installed CAD Studio generated a local Test Project from a conceptual industrial ammonia rooftop valve station prompt. Reviewed artifacts were `model.py`, `output/manifest.json`, the six rendered PDF pages and export file presence. The local artifacts are not committed to this public repository.

The initial independent run checked build/validity/collisions only. The subsequent focused review regenerated the complete pipeline in isolated copies, reimported STEP, exercised valid/invalid parameter edits and visually inspected all six original sheets. Original user files were preserved. This verifies conceptual generation, not manufacturing or engineering approval. See the [focused results](13-focused-check-results.md) for execution details and absent capabilities.

## Generated outputs

- Steel skid/frame with end support beams and six pipe stanchions.
- Three service lines: blue liquid feed, red hot gas and green wet suction, with darker component bodies.
- Individually labeled valve and spool geometry; STEP, STL, colored 3MF and scaled print-plate files were present.
- Editable numeric parameters for frame dimensions, pipe ODs, elevations, offsets, spacing and proportional valve geometry.
- Six-sheet PDF plus SVG sheets and a preview PNG.
- Grouped component schedule and conceptual warnings.

| Parameter | Generated value |
| --- | --- |
| Current frame | 221.49 × 54 × 84 in (5625.784 × 1371.6 × 2133.6 mm) |
| Liquid feed OD / centerline | 33.4 mm, approximately 1.315 in / 36 in |
| Hot gas OD / centerline | 60.3 mm, approximately 2.375 in / 42 in |
| Wet suction OD / centerline | 114.3 mm, 4.5 in / 48 in |
| Print model | 1:20; manifest reports approximately 281 × 105 mm plate footprint |

The initial chat reported a 144-in frame, but the inspected current script and outputs use 221.49 in. The original inline length comment and prior documentation were stale; source hashes distinguish this current evidence.

Flow sequences are illustrative, not approved selections:

- Liquid feed: hand valve → strainer → solenoid → check → hand valve.
- Hot gas: hand valve → strainer → solenoid → regulator → check → hand valve.
- Wet suction: hand valve → strainer → regulator → hand valve.

## Independent geometry result

```text
Parts: 40
Invalid shapes: 0
Detected volumetric overlaps: 0
Build + validity + overlap check: 0.74 seconds (one local run)
```

The count reconciles to 1 frame, 18 individual straight pipe pieces, 15 valve/strainer components and 6 stanchions. Full isolated baseline regeneration later completed in 10.2 seconds; STEP reimport retained 40 valid solids and correct bounds. A valid spacing edit completed in 9.2 seconds. These are single local observations, not performance guarantees or reproduction of the historical 18-second timing. The script calls pieces spools, but fabricated Spool assemblies require explicit member/boundary records.

The check first excludes disjoint bounding boxes, then intersects candidate solids and reports common volume above 0.01 mm³. Touching faces, service clearance violations and incompatible connections are outside that check. Its threshold belongs to this experiment, not a future engineering tolerance policy.

## Drawing output review

| Sheet | Content | Finding / required improvement |
| --- | --- | --- |
| 1 | Assembly front, plan, side, isometric and parts list | Credible arrangement; crowded balloon leaders cross the assembly |
| 2 | Section A-A and preliminary list | Actual cut geometry; add individual connection and spool data |
| 3 | Frame and stanchions | Useful concept; no member qualification, welds, anchorage or load basis |
| 4 | Liquid feed | Much unused sheet space; enlarge views and annotations |
| 5 | Hot gas | Same layout issue; add connection ends and installation details |
| 6 | Wet suction | Same layout issue; clarify spool IDs and measurable lengths |

The PDF contains conceptual/placeholder notes. This establishes drawing generation feasibility, not installation or fabrication readiness. Additional detail includes component model and source, port numbers, end preparations, fitting dimensions, spool cut lengths, weld/joint IDs, slope/elevation basis, insulation, support attachments, tolerances and revision status.

## Concrete gaps

| Gap | Observed behavior | Required correction |
| --- | --- | --- |
| Identity | Tags derive from sequence order | Persistent UUIDs; display tags are editable attributes |
| Persistence | `_META` is temporary; manifest groups types | Save individual components, ports, connections and sources |
| Invalid edits | Tested 50-mm LF spacing omitted four pipe pieces and generated nine overlaps | Reject invalid command or retain an explicit invalid draft; never silently drop geometry |
| Export validation | Invalid-spacing run exported despite omissions/overlaps; injected STEP failure left new meshes beside old drawings/manifest | Severity gates and explicit conceptual export policy |
| Pipe representation | Solid cylinders without walls | Separate envelope geometry from material and inventory calculations |
| Valve dimensions | Proportional multipliers | Qualified definition revisions with manufacturer evidence |
| Support interface | Flat stanchions meet pipe bottoms | Saddles/clamps, attachments, loads and adequacy review |
| Takeoff | Counts but no persisted individual spool lengths | Route/spool records with auditable quantity rules |
| Engineering checks | No access, insulation or end compatibility assessment | Explicit envelopes, port rules and unknown statuses |
| Reuse | One generated script owns construction and drawing logic | Versioned templates and deterministic geometry adapter |

## What the proof establishes

The stack can generate a bounded, coherent conceptual arrangement with separate solids and multiple drawing views. It is a suitable baseline fixture for the next vertical slice. It does not establish persistent connectivity, stable identity through editing, qualified catalog data or dependable engineering issuance.

## Recommended next experiment

Private isolated hashes, environment records and edit/export checks now exist; preserve a separately approved-to-publish synthetic fixture for CI. Replace temporary metadata with canonical records. Repeat the completed spacing/offset/OD checks against future canonical records, then insert/retag/reopen components to verify stable IDs, explicit compatibility outcomes, updated piece lengths and consistent views. Exercise missing definition and staged-export recovery against the implemented record/worker boundary before expanding scope. Existing script checks are documented separately from these future product gates.
