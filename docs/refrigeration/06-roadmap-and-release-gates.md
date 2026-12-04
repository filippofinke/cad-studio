# Roadmap, working proofs and release gates

Status: proposed sequencing. No calendar promises or implementation-completeness percentages. A release advances only after a reproducible demonstration satisfies its gate.

## Phase sequence

| Phase / release | Working deliverable | Exit gate | Deferred |
| --- | --- | --- | --- |
| P0: observed proof | Existing conceptual valve station and six-sheet set | Evidence captured; 40 valid parts and zero detected overlaps independently observed | Engineering qualification |
| P1: repeatability proof | Publishable synthetic fixture and environment manifest | Clean rerun, export checks and controlled parameter changes | Broad catalog |
| R1: vertical slice | Persistent reusable valve station, minimal P&ID and coherent conceptual package | Identity, edit, save/reopen, validation and issue gates below | Full diagram editor |
| R2: arrangements and piping | Equipment layouts and simple connected orthogonal piping | Port compatibility, fitting geometry, lengths, envelopes and route edit gates | Autonomous routing |
| R3: installation documentation | Route-derived isometrics and spool schedules | Quantities and drawings reconcile to one revision | Automatic recognition |
| R4: evidence and estimate exchange | Reviewed drawing recognition and quantity exchange | Provenance, confirmation, idempotent import and delta reconciliation | Autonomous design decisions |
| R5: reviewed engineering rules | Versioned applicable rules and calculation evidence | Known-answer cases, unknown handling, edition/applicability review | Automatic certification |
| Later | Full P&ID editor, IFC, collaboration and optimization | Separate evidence-based specifications | Unbounded platform expansion |

## P1: make the experiment repeatable

- [ ] Create a synthetic fixture suitable for public redistribution; do not copy customer data or unreviewed manufacturer assets.
- [ ] Record source script/input hashes, Python/build123d/OCP and drawing-tool versions, export settings and machine context.
- [ ] Run the full pipeline in a clean temporary output directory; report build, validation, drawing and export timings separately.
- [ ] Reimport STEP and verify component labels/counts, units and bounding dimensions; inspect PDF page count and rendering.
- [ ] Change spacing, one OD and an elevation. Record expected outputs and restore baseline inputs.
- [ ] Demonstrate invalid spacing, unsupported size and failed export with visible diagnostics.

The [focused review](13-focused-check-results.md) has already completed private baseline/spacing/elevation exports, STEP roundtrip, offset/OD checks, injected partial-export failure and original/edited drawing review. It also reproduced invalid-spacing export despite omitted pieces/overlaps. The checklist remains open for a permission-cleared committed fixture and the intended validated behavior; a reproduced failure is not a passing release gate.

P0 proves geometry feasibility. P1 qualifies a benchmark, not a refrigeration design. Bitwise equality of CAD/PDF files is not required unless the toolchain guarantees it; compare canonical records and semantic geometry metrics with documented tolerances.

## R1 vertical slice: one usable conceptual workflow

Implement the [data model](03-engineering-data-model.md), initial [component catalog](04-reusable-component-system.md) and [editing workflow](05-editing-and-engineering-workflows.md) together. Avoid building a database subsystem with no usable editor or a new editor without persistence.

### Acceptance scenario

1. Create the three-service station from definitions; save 40 baseline instances matching the proof fixture categories.
2. Display individual IDs, tags, ports, lengths and unknowns in the inspector/schedule.
3. Render a minimal P&ID using the same component and logical-connection IDs.
4. Retag a valve, move it 100 mm within a valid range and regenerate. Unrelated IDs remain unchanged; adjacent pipe-piece length changes reconcile with geometry.
5. Insert another valve with a new UUID and explicit port connections. Existing identities persist; counts and affected lengths update.
6. Attempt spacing that overlaps components. The command rejects or remains an explicitly invalid draft; no silent spool loss and no validated export.
7. Save, close and reopen. Canonical IDs, transforms, topology, values and knowledge statuses match exactly.
8. Export STEP, six readable drawing sheets, component/spool schedules and a revision manifest. All reference one snapshot.
9. Simulate a geometry failure. The last valid output remains available, labeled stale; the job reports failure.

### What success means

- No dangling references, duplicate active tags or silently discarded entities.
- Persistent identity survives retagging, valid edits, insertion and reopen.
- Every quantity traces to entity IDs and a versioned method.
- Every unknown remains visible in UI and applicable issued documentation.
- Drawing leaders and dimensions are legible at intended print size; review actual rendered pages.
- No claim of maintenance, insulation, compatibility or support approval without the relevant completed check and evidence.
- Automated tests cover identity, units, transactions, invalid edits, stale job results and artifact revision consistency. Manual review covers interaction and drawing readability.

## R2: equipment layouts and simple connected piping

Add calibrated underlays, levels/spaces, direct equipment placement, port snapping and route editing. Begin with simplified compressor, vessel, pump, evaporator and condenser definitions. Qualify each definition's port coordinates and envelopes separately.

Demonstrate a small room with at least two equipment items connected through a route containing straight segments, an elbow, a tee and a reducer. Verify every joint is recorded, end types/sizes are compatible or explicitly unknown, and no modeled segment gap is hidden. Distinguish cut lengths from centerline route lengths.

Move one equipment item and show route invalidation, correction, quantity updates and unchanged identity. Exercise a body clash, insulation clash, blocked service envelope, incompatible port and unresolved support review. Each must appear as its own finding; a zero-overlap result must not suppress the others.

Define performance targets after measuring representative small and larger synthetic projects. Record entity count, mesh complexity, hardware and latency distribution. Do not infer facility-scale performance from the station timing.

## R3: isometrics and installation documentation

Generate piping isometrics from dependable route, fitting, joint and spool records. Include line/service IDs, component tags, elevations, slopes where applicable, fitting/end details, weld IDs, individual pipe-piece cut lengths within spools and bill of materials.

Gate: independently reconcile drawing dimensions and quantities with records for straight, branched and reduced routes. Include signed-axis/plane/riser edits, multi-size fitting BOM identity, CSV parse-back, PDF pagination, complete glyph/annotation bounds and actual page-option application; the [FlowLine investigation](15-flowline-investigation.md) demonstrates failures that positive unit tests miss. Test orientation changes, hidden branches and revisions. Isometric annotation must not alter route geometry. Engineering issue remains separately controlled.

## R4: drawing recognition and estimating integration

Recognition produces candidate objects and links with document/page/region provenance and confidence. Human confirmation establishes project records; low confidence, contradictory tags and uncertain connections stay unresolved. Validate on a permission-cleared labeled set and report errors by class; choose acceptance thresholds before qualification.

Estimate exchange includes project/revision IDs, persistent item IDs, units, quantity method, measured/allowance/extracted classification, verification state and change status. Pricing/labor stay in the estimating product. Importing the same exchange twice must not duplicate items. Deleted/replaced items produce explicit deltas; never silently erase estimate allowances. Do not assume an existing BidWright API without inspecting its current contract.

## R5: engineering rules and calculations

Introduce rules only after records and review workflows are dependable. Each rule records edition, applicability, licensed source reference, algorithm version, required inputs, units, assumptions, severity and qualified review. Missing data yields unknown. Changes invalidate affected results and approvals.

Gate: reviewed known-answer calculations, boundary cases, unit conversions and non-applicable cases; reproduce results from an immutable revision. The rule engine supports review rather than automatically certifying compliance.

## Recommended investments, in order

1. Canonical records, identity, units and transactional persistence.
2. Initial reusable catalog, explicit ports and constrained parameter edits.
3. Direct editing, undo, dependency invalidation and failure recovery.
4. Readable drawings and traceable individual spool/component schedules.
5. Minimal shared-identity P&ID, followed by equipment layouts and connected piping.
6. Qualified evidence, access/insulation/support workflows and issue controls.
7. Isometrics, recognition, estimate exchange and reviewed rules after prior gates pass.

Do not spend the next iteration on branding, twelve workspaces, a large unqualified catalog or more elaborate printable models. Those do not resolve the demonstrated reliability gaps.

## Researched model prerequisites

Use the [v3 data model](03-engineering-data-model.md) and [conformance scenarios](10-model-implementation-and-validation.md) when implementing these gates. R1 uses an explicit baseline installation/operating configuration; later concurrent modes, branches and safety/lifecycle records do not require implementing every future solver before the first usable slice.

## Codebase delivery decision

Use the [foundation evaluation](16-codebase-foundation-evaluation.md) to implement R1 in the current host with independent domain/store packages. Do not postpone persistence/identity until after broad package or UI migration. Selected Zenit measurement infrastructure can be adapted incrementally; CircuitPro's rich P&ID behavior does not remove the new physical identity/reconciliation work. Reconsider the host against an actual integrated vertical slice and the documented reversal criteria before broad UI expansion.
