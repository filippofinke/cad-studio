# Research synthesis: the industrial ammonia model to build

Research date: 2026-12-04. Recommendation: retain CAD Studio's application and geometry workflow, then implement the researched [domain contract](03-engineering-data-model.md) through the [bounded implementation plan](10-model-implementation-and-validation.md).

## Scope and evidence quality

The account inventory contained 450 repositories. Name/description triage identified 126 potential CAD, refrigeration, P&ID, safety or estimating candidates. The original targeted pass covered 18 repositories/workspaces beyond CAD Studio. The expanded pass revisited Bidwright main, added two CircuitPro contexts and six contract-bearing sources, for 26 contexts, plus the installed refrigeration plugin guidance. The expanded review also inspected relevant content in all 17 unique supplied source collections; see the [coverage register](11-expanded-source-coverage.md). This is a relevance-driven investigation, not an exhaustive audit of all repository contents. Fork presence, README claims and test filenames do not establish production readiness.

The research combined actual local/remote source contracts with 30 primary-source groups: government requirements/guidance, standards-publisher metadata, OEM literature, open engineering exchange specifications and geometry/units/property documentation. The [source register](09-primary-source-register.md) records what each source supports and its limitations. The [repository register](08-repository-evidence.md) distinguishes implemented structures, guidance-only concepts, uncommitted work and unexecuted tests.

No customer drawings, proprietary product data or private source code are copied into this public documentation. Private findings are summarized as general modeling requirements. The Bidwright targeted pure/mock-domain run passed 114 tests; this does not establish database integration or full CI. CircuitPro application builds/tests, solver qualification, factory acceptance and engineering compliance assessment were not performed. The [focused checks](13-focused-check-results.md) record separate geometry/drawing verification.

## Main finding

Useful pieces already exist, but no inspected implementation joins all of these into one dependable engineering contract:

1. Evidence-backed observations and conflicting claims.
2. Persistent equipment/port identity and project-qualified catalog definitions.
3. Logical process intent, physical routing, OEM internal paths and signals.
4. Calibrated geometry, independent envelopes and phase/mode context.
5. Revision-pinned calculations, requirements, reviews and issued deliverables.
6. Quantity and interchange projections with explicit loss/unknown reporting.

The central investment remains records, editing and workflows. Adding more geometry generators or another AI provider would not close these gaps.

## Research-driven changes from the first proposal

| Original simplification | Research finding | Model decision |
| --- | --- | --- |
| One knowledge-status enum | Confidence, origin, identity, review and applicability are independent | Separate Fact axes, InstalledIdentity and scoped ReviewDecision |
| Equipment definition and instance | OEM family, ordered variant and installed serial are different | ProductFamily → ProductVariant → ComponentDefinition → ComponentInstance, plus InstalledIdentity |
| Geometry file linked to equipment | Repeated occurrences and partial references need exact mapping | Hash + definition revision + occurrence + frame/transform + project applicability |
| One port/connection graph | Pilot logic and signal wiring do not equal external refrigerant pipes | Four related graphs with typed port domains |
| Service fixes flow | Defrost changes device state, direction and fluid condition | Mode-specific PortFlowAssignment and sequence records |
| Existing/proposed/remove lifecycle | Staged installation and operating mode are different axes | Phase membership and phase-specific connections, independent of modes |
| One cut length per spool | Fabricated assemblies contain multiple physical pieces | PipePiece cut length and Spool membership/boundaries |
| OD and pressure class sufficient | End standards, actual walls, differential limits and conditional ratings matter | ConnectionSpecification, PipeSize and RatingEnvelope |
| Generic clearance | Bare-body, insulation, operation, maintenance, removal and airflow differ | Separate envelopes, requirements and findings |
| Revision pins input IDs | IDs alone resolve changing values | Exact version references and immutable input snapshots/hashes |
| Detection becomes an asset | Labels repeat; ambiguous connectors and inferred ports require review | Observation/proposal boundary, external ID maps and explicit unknown endpoints |
| Export means interchange works | Existing adapters have known losses and unproven conformance | Versioned target validation and loss reports |

These decisions combine [repository evidence](08-repository-evidence.md), [expanded sources](11-expanded-source-coverage.md) and [E01-E30](09-primary-source-register.md); they are not a claim that those systems already implement the proposed unified model.

## Ammonia-specific information that must remain explicit

- Architecture and circuits: pumped/flooded/DX, pressure levels, recirculation basis, hot-gas defrost, oil and water services, and secondary/cascade boundaries.
- Duty and performance: refrigeration load, heat rejection, shaft/electrical power, ambient conditions, suction/discharge state, OEM selection inputs and applicability range.
- State and limits: design/working/operating pressures and temperatures, gauge/absolute/differential basis, sensor range, control/alarm/trip/relief settings and deviation consequences.
- Piping: specification revision, nominal size system, actual dimensions, material, joint/end standards, fitting takeouts, slopes, insulation, supports and movement/load evidence.
- Controls: mode, command versus feedback, permissive, transition, timeout, reset/restart and failure behavior. Leave unknown settings unknown.
- Safety: protected volumes, relief paths/destination and design basis, machinery-room detection/ventilation/emergency functions, access/egress and review evidence.
- Asset lifecycle: installed identity, inspections/deficiencies, design changes, commissioning prerequisites and immutable acceptance scope.

Model completeness enables engineering review; it is not regulatory acceptance. Process coverage, jurisdiction, standard edition/adoption and applicable exclusions require explicit assessment. No universal support spacing, insulation thickness, valve sequence, access distance or sizing constant is established by this research.

## Reuse strategy

Use native CAD Studio as the product host. Borrow general contracts through independently implemented adapters and tests, not by merging whole applications. The repository register identifies:

- Strong evidence/review patterns in the refrigeration workspace and P&ID reviewer.
- Authored P&ID/drawing separation and ambiguity handling in drawing tools.
- Ammonia system/specification vocabulary in the layout application.
- Observation IDs, document hashes and review states in intake tools.
- Physical/drafting separation and PCF loss boundaries in Spoolyard.
- Geometry prototype/occurrence concepts in text-to-cad.
- Model quantities, external identity and revision-impact vocabulary in the estimating platform.

Inspect current API contracts when implementing estimate exchange; do not bind to an assumed old DTO or a local production endpoint. Check actual code/assets/license provenance before direct reuse, especially embedded copyleft editors or upstream-derived applications. This research adds no dependency and copies no implementation.

## Information still needed before project-specific engineering

| Missing input | Responsible evidence source | Why it remains open |
| --- | --- | --- |
| Jurisdiction, AHJ and adopted editions | Project owner and qualified engineer/AHJ | Website publication date does not establish adoption |
| Design cases, loads, simultaneity and conditions | Accepted design basis | Generic examples cannot fix plant duty |
| Installed equipment and nozzles | Nameplates, submittals and field survey | Catalog family is not installed identity |
| Actual port/end/rating/performance data | Order-certified OEM documentation | Proportional placeholders do not qualify connections |
| Pipe specification and dimensional tables | Approved owner specification and applicable standards | Example schedules are not authority |
| Service/removal/airflow envelopes | Exact-model OEM guidance and project review | Body geometry alone cannot demonstrate access |
| Insulation and support/load criteria | Project specifications, calculations and structural interfaces | No numeric criteria qualified in this research |
| Controls, setpoints and relief/ventilation design | Approved studies, OEM logic and qualified calculation methods | Initial application is not a plant controller or sizing authority |
| Redistribution and AI use rights | Rights holder and project policy | Public availability is not universal reuse permission |

These are structured unknowns with next actions, not reasons to block conceptual modeling or to invent defaults.

## Next investment

Implement one complete R1 transaction: create an identified component from a pinned definition, instantiate its ports, connect it, persist it, show it in 3D/minimal P&ID/schedule, edit it, regenerate quantities and issue a clearly conceptual revision. Then expand into R2 equipment arrangements and connected routing. The [validation plan](10-model-implementation-and-validation.md) turns the research into checkable engineering software requirements.

## Subsequent codebase evaluation

The [four-option foundation evaluation](16-codebase-foundation-evaluation.md) adds actual CAD Studio build, current CircuitPro audit, Zenit package/app checks and a narrow cross-component adapter experiment. It recommends retaining the current host for the next R1 delivery while making the engineering core portable. The recommendation does not promote existing scripts, drawing wires or PDF markup records into canonical physical authority, and it does not select a permanent host before the integrated workflow is demonstrated.
