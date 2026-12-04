# Editing tools and engineering workflows

Status: proposed. These workflows are the principal implementation investment alongside the [canonical records](03-engineering-data-model.md).

## Editing surface

| Tool | Required behavior |
| --- | --- |
| Selection and inspector | Select by persistent ID across model, diagram and schedule; show provenance and unknowns |
| Place / move / rotate | Numeric transforms, datum/elevation entry, grid/port snapping, locked-object feedback |
| Parameter editor | Units, limits, dependency preview and transactional validation before apply |
| Component insertion | Select pinned catalog revision, allocate tag, map ports and preview affected spools |
| Connect / disconnect | Explicit ports, compatibility result and intentional open-end markers |
| Simple route editor | Orthogonal waypoints, pinned fittings, elevation and slope constraints |
| Envelope overlay | Toggle physical, insulation, operation, access and removal geometry independently |
| Review panel | Findings by severity, affected object, evidence and resolution state |
| Revision comparison | Engineering field/topology/quantity changes, with geometry as supporting evidence |
| Drawing settings | Sheet template, view scale, annotation placement, readable labels and issue purpose |
| Undo / redo | Reverse draft commands through transactions; never rewrite an issued revision |

## Command contract

Proposed command kinds: `CreateInstance`, `SetParameters`, `SetPlacement`, `RetagInstance`, `ConnectPorts`, `DisconnectPorts`, `ReplaceDefinition`, `CreateRoute`, `EditRoute`, `DeleteInstance` and `SetRepresentationPlacement`.

Each command includes command ID, base revision, expected entity versions, typed payload, actor and reason. Apply commands through one boundary shared by UI and AI. Validate syntax, units, references, constraints and authorization/state before mutation. Return an explicit accepted/rejected result and field-level findings. Conflicting versions require refresh and reapplication; never overwrite newer work silently.

Preview computes affected records, geometry, representations and quantities. Apply records the change atomically and queues derived work. Invalid parameters do not partially update spools or disappear from the inspector. An intentionally incomplete design may be saved as a draft with visible unresolved findings, but cannot be mislabeled as validated.

## Primary vertical slice

1. Create a project with units, datum, tag policy and conceptual issue purpose.
2. Instantiate the three-line station template using pinned illustrative definitions.
3. Save individual components, ports, connections, placements and spool lengths.
4. Build the geometry and display the same IDs in the schedule and minimal P&ID view.
5. Move a valve or alter spacing; preview length changes and affected outputs.
6. Apply, regenerate, validate and inspect the drawing set.
7. Save/reopen; compare canonical records, IDs and quantities.
8. Issue a conceptual package with one revision and visible unknowns.

## Minimal P&ID workflow

R1 renders a basic symbol per component, tag, service and logical connection. Selection resolves the shared UUID. Simple symbol placement may use a generated layout with stored positions. An unresolved physical route does not erase a valid logical connection.

Defer symbol drafting tools, general CAD commands, automated PDF conversion, multi-sheet routing and full off-page editing. The first test is identity and topology consistency, not diagram-editor completeness.

## Equipment layout and connected piping workflow

R2 places equipment footprints/bodies in levels and spaces. A calibrated drawing underlay records two known points, real distance, transform, source page and calibration residual; missing or contradictory scale remains visible. No automatic inference of hidden building geometry.

Place equipment, inspect nozzle transforms and display service/removal envelopes. Connect selected nozzles through explicit logical links, then create an orthogonal physical route. Insert fittings with actual ports. Compute spool lengths from connection faces and allowances, rerun insulation/body/access checks, and reconcile quantities. Moving equipment must flag or regenerate affected routes; never stretch fittings to hide gaps.

## Validation and issue policy

Separate geometric, connectivity, specification, access, support and document checks. Each reports pass/fail/unknown/notApplicable. Unknown source data cannot produce pass.

- Always block malformed records, dangling references, invalid shapes used in output, failed generation and mixed-revision packages.
- In a conceptual issue, allow explicitly listed unknown ratings, placeholders and unresolved engineering reviews with prominent purpose and finding manifest.
- Confirmed physical clashes and incompatible connections block normal issue. An explicit review-only exception package may include them with its status in every sheet and manifest; it must never be labeled validated.
- Engineering/construction issue remains unavailable until separately defined release criteria and qualified review exist. Conceptual approval does not enable it.

Review states are draft → inReview → approved → superseded. Rejection returns work to a new draft. Editing an approved revision forks a draft; prior approvals stay with the old revision and scope. Approval records must identify purpose, reviewer and unresolved dispositions.

## Failure and recovery paths

| Trigger | Required outcome |
| --- | --- |
| Negative size, NaN or invalid unit | Reject before mutation; show field and allowed range |
| Tight spacing or removed port | Reject or preserve explicit incomplete draft; no omitted spool masquerading as success |
| Geometry timeout/crash | Cancel worker, record diagnostics, retain last valid artifacts marked stale |
| Older job finishes after newer edit | Discard as current result; retain job provenance if useful |
| Missing catalog revision or evidence | Show unresolved dependency; retain canonical records and last view |
| Disk full or interrupted save | Transaction rollback; explain recovery and keep last committed revision |
| Export partly fails | Write to staging; publish manifest only when all required outputs succeed |
| Delete connected component | Require explicit connection changes in same transaction |
| Unavailable AI provider | Direct editing and local record access continue |
| Schema mismatch | Reject unsupported version; preserve files and provide migration diagnostics |

## AI boundary and privacy

AI proposes commands with evidence and assumptions. Review previews before applying changes to approved-derived drafts. Do not grant model output direct SQL access or allow generated scripts to redefine authoritative records. Geometry workers consume validated snapshots and return artifacts/diagnostics.

Project controls specify which documents and fields may be sent to external providers. Show what context is included. Logs and public fixtures must exclude secrets and customer content. Tool availability is not permission to transmit project documents.

## Evidence intake and source-scoped editing

The [expanded source crosswalk](12-source-integration-and-model-deltas.md) adds an explicit intake work queue. Keep machine observations, manual corrections, proposed asset associations and accepted engineering records distinct. Re-running a detector replaces only that producer's derived output; it cannot erase a manual correction or promote all old observations. A reviewer selects the decision axis and exact source/entity version. Pending/unreviewed and notes-only records remain visible.

Drawing intake identifies view regions, legend scope, crop/rotation and calibrated scale per panel. A mixed plan/isometric sheet cannot share one measurement transform. Highlight unresolved OPCs, unclaimed linework and excluded regions with a named coverage denominator; never display successful parsing as completed engineering review.

The quantity inspector shows known subtotals and unresolved/excluded member counts, with source/method links. The catalog inspector shows original token, parsed alternatives, field-specific OEM bindings and use restrictions. Accepting an inferred correction requires its own scoped decision; it does not manufacture OEM confirmation.

## Isometric interaction contract

A 2D isometric projection cannot uniquely reconstruct a 3D point. Physical edits require explicit plane/axis/depth constraints and the same validated command boundary as layout edits. Pan and picking operate in declared view frames with screen-space tolerance and depth disambiguation; negative directions, risers and diagonal constraints need end-to-end tests. Undo/redo history is project/revision-scoped. Save failure produces visible unsaved/retry state rather than silently presenting an in-memory edit as durable. The [FlowLine review](15-flowline-investigation.md) supplies concrete counterexamples; glyph and annotation edits must remain separate from physical route/length changes.
