# Reusable refrigeration component system

Status: proposed. Canonical names and fields are defined in the [data model](03-engineering-data-model.md).

## Definition, instance and representation

A definition is a versioned catalog item; distinguish its product family and orderable configuration from installed identity using the researched data model. An instance is a specific project object with persistent identity and a pinned definition revision. Its body, footprint, diagram symbol, access zones and schedule row are linked representations. Copying an instance creates a new UUID and requires tag allocation; changing placement does not create a new instance.

A geometry template consumes typed parameters and returns named bodies, stable port keys, envelopes and diagnostics. It must not assign engineering ratings from body size. Geometry caches use definition revision, parameter hash and toolchain version. Preserve exact geometry for export and simplified meshes for navigation.

## Required catalog content

| Category | Minimum data and representations |
| --- | --- |
| All components | Kind, manufacturer/model or explicit placeholder, revision, source, usage rights, parameter constraints, geometry fidelity, weight status and notes |
| Valves | Face-to-face, end types, nominal sizes, flow direction, body/actuator envelope, operator travel, service access, ratings and source conditions |
| Strainers | Ends, face-to-face, basket removal direction/distance, drain interface and orientation constraints |
| Pipe | OD, size system, material, schedule/wall status, end preparation, length convention and insulation reference |
| Fittings | Port count, angles, center-to-end dimensions, branch orientation, size transitions and dimensional basis |
| Equipment | Footprint, nozzle transforms, operating/shipping weight status, service/removal envelopes, support interfaces and document references |
| Supports | Saddle/clamp interface, insulation interface, attachments, load cases, movement constraints and review status |
| Frames | Member records where takeoff requires them, attachment points, connection details and structural review references |
| Instruments | Process/signal ports, symbol, mounting, measurement role and source records |

Initial library: hand valve, strainer, solenoid, check, regulator, straight spool, illustrative stanchion and station frame. Next: elbows, tees, reducers and equipment envelopes for compressors, vessels, pumps, evaporators and condensers. Do not promise manufacturer coverage before obtaining and checking data.

## Explicit connection ports

Each process port records a stable key, outward axis, connection face origin, nominal size system/size, OD, bore if known, end type, material, rating and mode-specific flow constraints. Equipment nozzle coordinates are relative to the equipment origin. Rotating equipment transforms its ports; it does not change their identity.

Connection evaluation reports compatible, incompatible or unknown with reasons:

1. Check service and directional constraints.
2. Check nominal size system, end types, geometry and orientation.
3. Check material/specification and pressure/temperature applicability when supplied.
4. Require an explicit fitting or adapter for transitions.
5. Check endpoint distance and opposed axes against project tolerances.

Matching OD alone never establishes compatibility. Unknown rating or end preparation remains unknown. Physical contact never creates a connection without a topology record.

## Envelopes and adequacy

Maintain separate physical body, insulation, operation, maintenance and removal envelopes. Envelope dimensions have sources and knowledge status. Check access against building geometry, equipment and other reserved zones; distinguish a warning about intersecting access zones from an actual blocked removal path. R2 supports straight removal corridors; complex maneuvering analysis is deferred.

Insulation includes pipe thickness/jacket and component-specific allowances. Check insulated envelopes, not only bare pipe solids. Unknown insulation prevents a qualified clearance conclusion.

Support adequacy requires defined loads, spacing basis, attachments, building interface and reviewer disposition. Include equipment/pipe weight, fluid and insulation assumptions, and applicable movement/load cases in the review record. The application initially tracks this evidence; it does not perform structural certification. A geometric support contact is only an interface observation.

## Catalog qualification workflow

1. Import a source document or model; record hash, revision and rights.
2. Create an illustrative draft definition with explicit unknown fields.
3. Enter dimensions and ports with page/region references.
4. Compare geometry bounding dimensions, face-to-face and port coordinates with evidence.
5. Validate permitted parameter combinations and envelope transforms.
6. Review qualifications, service/rating applicability and asset distribution rights.
7. Publish an immutable definition revision; existing instances stay pinned.

Retire incorrect definitions without deleting historical revisions. Notify affected projects and provide a migration preview showing changed ports, envelopes and quantities. Require explicit mapping when port keys change.

## Reuse and regression acceptance

For every initial definition, demonstrate default/minimum/maximum valid values, rejected invalid values, deterministic geometry and stable port IDs. Verify mirrored or rotated placement, missing source handling, unknown ratings, export labels and round-trip project persistence. A manufacturer model import must not automatically mark its metadata verified.

For a station template, expose assembly interface ports and parameter constraints. Internal component IDs belong to instances created from the template. Reapplying a template must present a change preview rather than replacing all children and losing review history.

## Research alignment

Use independent physical, insulation, service, removal and airflow envelopes; fixed OEM geometry must not be stretched to fit. Persist individual PipePiece lengths inside fabricated Spool assemblies. Catalog qualification, installed identity and project applicability remain separate decisions. See the [research synthesis](07-research-synthesis.md) and [source register](09-primary-source-register.md).
