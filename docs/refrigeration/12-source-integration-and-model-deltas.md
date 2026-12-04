# Source integration, model deltas and investment order

Status: proposed implementation crosswalk, based on the [expanded source review](11-expanded-source-coverage.md). The [canonical model](03-engineering-data-model.md) owns entity definitions; this document identifies why they are needed and how to introduce them without expanding R1 into a complete plant engineering platform.

## Source-to-requirement crosswalk

| Evidence | Concrete gap | Required contract / workflow | First gate |
| --- | --- | --- | --- |
| Current valve station | Tagged solids are recreated from script; no enduring records/ports | Canonical instance UUIDs, pinned definitions, port instances, PipePiece and Joint records | R1 identity/edit/reopen |
| Bidwright original and CircuitPro records | Observation IDs and transient receiver IDs differ from asset identity | ObservationAssociation, ExternalIdentityMapping and receiver reconciliation receipt | R1 authored identity; R4 import |
| P&ID sidecars/review | Promotion, editing and label-reading decisions have narrower meaning than engineering acceptance | Axis-specific ReviewDecision, producer ownership and source-scoped reimport | R4 reviewed extraction |
| P&ID traced runs/OPCs | Unlabelled ink, ambiguous cross-sheet targets and inferred junctions remain | ObservationAssociation, OPCResolution and named coverage denominator | R4 topology proposal review |
| Native detector/archive | Tile offsets, correction history and empty evaluations can mislead | ImageRepresentation, RecognitionRun, ObservationCorrection and EvaluationRun | R4 benchmark |
| OEM tables/workbooks | Variant joins, sparse cells, merged headers and conditional units alter meaning | SourceTableBinding, SourceValueEncoding and competing field claims | R1 catalog evidence; R2 broader library |
| OEM review flags | Parsed/corrected does not mean OEM-confirmed or permitted for engineering use | ReviewFlag and claim-scoped use restriction | Catalog publication |
| OEM rating/factor data | Cooling duty, nominal tons, heat rejection and motor power differ | RatingBasis, AggregationBasis, CorrectionMethod and HeatBalanceBoundary | R2 cases; qualified calculations later |
| Pump/valve manuals | Aux interfaces, module-dependent operation and startup restrictions omitted by body models | Typed ports, internal paths, OperatingMode/OperatingConfiguration, DesignCase and ProcedureTemplateRevision | R2 equipment |
| Vessel drawing/form | Multiple chambers, nozzle datums, paired pressure/temperature limits | FluidChamber, PressureBoundary and NozzleScheduleEntry | R2 vessel |
| Fabrication drawings/BOM | Nested kits, piece lengths, welds and traceability exceed shape list | BOMDefinitionRevision/BOMLine, WeldRecord and FabricationTraceability | R3 fabrication |
| Charge/insulation worksheets | Region fill, conditional source units and accessories change quantities | FillState, InventoryStateAssignment and InsulationAssignment | R2 records; qualified inventory later |
| CAD/ZIP packages | Mixed unit contexts, companion assets and executable members | SourcePackageManifest/PackageMemberReference and scoped UnitAssignment | Import boundary |
| SCADA/exchange tools | Visualization, solver, telemetry and exchange validation have independent scopes | Method applicability, read-only telemetry boundary and per-validator receipts | Separate adapters after R1 |
| Autocorrection research | Graph edits can conflict or loop; proposed work may be mistaken for implementation | EngineeringRuleVersion/Evaluation and ProposedGraphChange | R5 reviewed proposals |

## Import and ownership contract

The canonical project-write service owns authored engineering records. Importers, geometry workers, recognition tools, schedule views and estimating receivers do not acquire a second mutable copy of that authority. Domain records, API/exchange DTOs, local drafts/cache entries and queued operations have separate types and mappings.

An import follows these steps:

1. Capture remote identity, MIME, available revision metadata and source payload hash. Preserve extraction/export representation identity separately.
2. Build a content-addressed manifest for files, archive members and dependencies. Do not execute an installer, workbook macro or embedded script as part of import.
3. Parse into staged observations/claims with explicit coordinate and unit frames. Preserve original tokens and unsupported values.
4. Produce a reviewable diff: additions, changed claims, unresolved joins, candidate associations, removals and previously reviewed/manual data affected.
5. Apply reviewed commands transactionally. Reimport only replaces the producer's own derived observations; corrections and authored records survive.
6. Save a reconciliation receipt with input/output hashes, canonical mappings, warnings, exclusions and validators actually run. A failure preserves the last committed project and actionable diagnostics.

A repeated unchanged import must not duplicate entities. A changed geometry-derived observation key may produce a new observation while retaining the physical asset UUID through reviewed mapping. Receiver-side row deletion/recreation must not replace CAD Studio identity. Disappearing source records require stale/orphan review rather than silent deletion of quantities or manual estimate allowances.

## Quantity honesty

Every result records quantity kind, units, source revision, method and completeness. Distinguish scale-free counts, measured plan lengths, schematic pixel lengths, 3D route centerlines, physical pipe-piece cut lengths, weld quantities and commercial allowances. Calibrating a P&ID does not turn it into fabrication geometry.

A rollup includes known subtotal, expected/included/excluded/unresolved member counts and reasons. Missing members yield partial/unknown, never an apparently complete subtotal. Assemblies and their children have explicit count roles to prevent double counting. A frame represented as one body has no inferred steel member takeoff.

Motor power records distinguish each/total and shaft/nameplate/input basis. Volume records distinguish coil/tank/sump/net-available, liquid/vapor region and operating/fill case. Rating corrections retain unavailable cells and applicability; a printed dash is neither zero nor a neutral factor. A condenser heat balance records where compressor and oil-cooling loads reject heat rather than assuming one universal formula.

## Evidence and review boundaries

Use separate dispositions for existence, tag reading, attribute truth, physical topology, installed identity, source qualification and project applicability. A label accepted by a reviewer does not approve the connected pipe or vessel pressure. A blank form is a procedure template, not a completed inspection. A document filename conflicting with its printed form type produces competing claims.

Missing source values retain why they are missing: absent, illegible, not rated, withheld, not applicable or unresolved. Source defaults are preserved as policies requiring review, not applied as known engineering values. Historical edition metadata cannot choose current project adoption.

Corrections append records linking original observation/claim, candidate replacement, method/rationale, reviewer and source version. Acceptance becomes stale when its dependency changes. Research reports, synthetic tests, model self-evaluations and independently reviewed field evidence retain distinct evidence contexts.

## What to build first

| Investment | Concrete deliverable | Reason / trade-off |
| --- | --- | --- |
| 1. Persistent editing slice | Identified station, explicit ports, pipe pieces, command validation, undo and reopen | Highest demonstrated gap; smaller scope than importing broad catalogs |
| 2. Qualified starter definitions | One reviewed configuration per initial component kind, with known/unknown dimensions and interfaces | Stronger than many visually plausible unqualified assets |
| 3. Coherent output | Revision-pinned STEP, readable drawings, component/piece schedules and manifest | Makes edits inspectable and catches divergence early |
| 4. Shared-identity diagram | Minimal symbols and logical edges linked to existing instance IDs | Tests common records while deferring a full diagram editor |
| 5. Equipment/route editing | Equipment ports, fittings, access/insulation envelopes and support evidence | Expands utility after persistence works |
| 6. Downstream adapters | Isometrics, reviewed recognition, estimating and qualified rule proposals | Reuses dependable records rather than creating parallel truth |

## Scope by release

R1 implements observation-free authored components with source claims and enough source-package metadata for reproducible imports. It need not implement training, telemetry, vessel fabrication or all OEM tables. Later schemas are versioned extensions behind explicit capability status. Unknowns remain first-class in every release.

R2 introduces the family-specific equipment and enclosure/interface records required by its selected layouts. R3 adds actual fabrication lineage when installation documentation is in scope. R4 introduces detailed recognition/evaluation and receiver contracts. R5 adds qualified rule evaluation and proposed edits. Store a versioned opaque source payload where a later adapter is unavailable; never reinterpret it as validated domain content.

Completion means passing the relevant [acceptance scenarios](10-model-implementation-and-validation.md), including negative cases, and reviewing the produced artifacts. Source inventory size, a successful mesh render and zero body overlaps are insufficient release gates.
