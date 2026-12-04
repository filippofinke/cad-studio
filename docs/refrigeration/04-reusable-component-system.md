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

## Equipment-family coverage and qualification

This matrix records source coverage and remaining qualification work. It does not describe an implemented CAD Studio library. Selected manufacturer manuals, catalogs, engineering records and source-code contracts were inspected; none establishes a qualified reusable CAD Studio definition for every configuration in any family. A sourced catalog fact, validated geometry, installed identity and project applicability require separate decisions. See the [expanded source crosswalk](12-source-integration-and-model-deltas.md) and [equipment contracts](03-engineering-data-model.md#15-equipment-performance-and-fabrication-detail).

Every definition requires an immutable revision, exact variant or explicit unknown, field-level evidence and usage rights. Every physical port requires a stable key, role/domain, owning circuit or chamber, local connection-face frame/outward axis, end/dimensional/material/rating facts and configuration applicability. Unknown required facts remain visible. Symbol anchors, equipment-level endpoints and spatial proximity cannot supply missing physical nozzles or establish compatibility.

| Family | Required ports and compatibility fields | Actual inspected evidence available | Gap before qualified reusable publication |
| --- | --- | --- | --- |
| Valves | Main ends plus applicable pilot/sensing/drain interfaces; face-to-face, end preparation, direction/orientation, body/trim and pressure-temperature/differential limits; commanded/failure/manual states | Shut-off installation guidance, modular-valve technical data, exact-code CAD metadata and persisted valve-record software contracts | Resolve code/revision conflicts; validate exact end variant, port poses, operating envelope and service geometry. Never select the greatest rating across documents |
| Modular stations | External ports mapped to ordered housing slots/modules; internal passages and pilot/control relationships; body/module/coil/connection compatibility | Technical data distinguishes slot functions, configuration restrictions and module-dependent ratings/test procedures; fabricated assembly BOM evidence | Pin selected modules and interface mappings; derive limiting assembly envelope; preserve temporary test removals and required restoration. Family headline ratings are insufficient |
| Piping and fittings | Pipe ends; elbow/tee/reducer port count, axes, branch angles, center-to-end dimensions and bore transitions; size system, wall/schedule, material grade, dimensional/end standard and service bands | Service/material/size-banded piping specification, fabricated BOMs and source topology contracts; sampled symbols expose uncertain units | Qualify dimensional families, material/end/rating mapping and geometry; distinguish final cuts, field trim and weld allowances. A 2D fitting symbol is insufficient pressure-service evidence |
| Pumps | Suction/discharge plus selected vent return/drain/seal/oil interfaces; curve/impeller/speed/fluid/temperature, flow limits and NPSH basis; startup/protection cases | Actual pump manuals cover auxiliary topology, low-level/flow protection, startup/transient concerns and maintenance; kit BOM evidence | Selected curve/duty, auxiliary port/end transforms, isolation/service requirements and protective permissives need exact configuration evidence |
| Vessels | Marked nozzles assigned to chambers; relief/drain/vent/oil/level interfaces; datum/view/clocking; separate MAWP-temperature, MDMT-pressure and external-pressure requirements | Actual manufacturer report, visually inspected vessel/nozzle drawings, side-specific order form and inventory workbook contracts | Complete `FluidChamber`, `PressureBoundary` and `NozzleScheduleEntry` relationships; verify installed identity and certified geometry/support. Vessel certification does not establish relief-system or installation acceptance |
| Compressors | Suction/discharge and option-dependent economizer, oil cooling/injection/drain/service interfaces; stage, refrigerant, speed, capacity control, motor/starter and oil-cooling basis | Actual screw-compressor specifications distinguish booster/high-stage ratings, cooling/control options, weight exclusions and reference connection/dimensional data; CAD unit-context evidence | Order-certified nozzle ends/poses, option-specific package geometry/load and selected performance are incomplete. Preserve motor exclusions from package weight; oil-cooling choice changes interfaces and heat destination; reference dimensions do not qualify erection |
| Condensers | Refrigerant ends/counts plus makeup/overflow/drain/remote-sump/water interfaces; flow/refrigerant applicability, cell/module counts and conditional heat-rejection basis | Actual OEM PDFs, engineering datasets, correction-grid structure, flags and CAD package-member metadata; support-print requirements | Resolve model/configuration joins and withheld fields; obtain certified ports/support prints and qualified selection method. `RatingBasis`, `AggregationBasis`, `CorrectionMethod` and `HeatBalanceBoundary` must remain distinct |
| Evaporators | Liquid/suction/hot-gas/condensate/pan/drain interfaces by configuration; feed/recirculation, entering-air/suction/TD/humidity basis, sensible/latent/gross/net duty, fan and defrost options | Actual unit-cooler catalog distinguishes dry-coil ratings, service access, series/parallel hot-gas pan/coil arrangements and included check valve; family/air-discharge certification exceptions | Obtain selected nozzle ends/poses, pressure limits, weights/anchors and service dimensions. Defrost changes internal topology; rating method does not prove certification; family and airflow-option exclusions scope certification claims |
| Supports and frames | Support-domain pipe/equipment/building attachments; load states, restraint freedoms, movement, insulation interface and anchor/substrate evidence | Actual equipment references require certified support prints; insulation and fabricated-assembly sources establish interface/quantity context | Selected certified loads/anchors, building capacity, load-path review and qualified spacing/thermal method remain required. Geometric contact cannot establish support adequacy |
| Instruments | Process/sensing, signal/power/network and mounting interfaces; measured quantity/range/reference, wetted/end/rating compatibility, setpoint distinction and calibration/test basis | Controls source-column contracts, actual instrument persistence and typed-port/telemetry software contracts | Exact instrument datasheet, fitting, mounting/environment and calibration evidence were not inspected in this focused sample. A tag or telemetry binding cannot qualify a pressure interface, trip setting or safety function |

Maintenance, insulation and support are independent obligations for every family. The following fields require evidence or an explicit unknown/notApplicable reason; this table supplies no numeric clearance, thickness, spacing or load defaults.

| Family | Maintenance / operation / removal | Insulation treatment | Support and loading basis |
| --- | --- | --- | --- |
| Valves | Stem/operator travel, actuator removal, fastener/drain access and isolation | Body/bonnet/operator treatment, removable box and vapor-seal terminations | Valve/actuator mass, pipe loads, orientation and restraint |
| Modular stations | Module/pilot/coil withdrawal, isolation, temporary removal/restoration | Module/operator access and configuration-specific enclosure/box | Assembled housing/module/actuator loads and frame/pipe interfaces |
| Piping and fittings | Weld/flange inspection, bolt removal, drain access | Segment/component zone, ambient/temperature, jacket, fittings and valve allowances | Pipe/fluid/insulation load, attachments, movement and spacing-method evidence |
| Pumps | Seal/bearing/motor removal, vent/drain/oil operation and maintenance state | Cold surfaces and penetrations with service access | Base/anchors, alignment, nozzle loads and operating/dynamic cases |
| Vessels | Manway/nozzle/level/relief access, element withdrawal and inspection | Side/zone-specific paint, insulation, penetrations and support details | Saddle/leg/anchor geometry and chamber-specific fluid/load states |
| Compressors | Filter/motor/shaft/separator service, controls and isolation access | Separate cold, hot and oil-system surfaces | Complete package/motor/option mass, vibration/foundation/anchor and nozzle limits; source weight exclusions remain explicit |
| Condensers | Distinct intake/discharge, service, lifting/removal and seasonal protection | Refrigerant lines/accessories distinct from water/basin treatment | Shipping, operating, charged/overflow and heaviest-lift states with certified support geometry |
| Evaporators | Hinged-panel sweep, fan/motor/pan cleaning and removal, airflow zones | Defrost-specific insulated pan and piping/termination treatment | Installed hangers/attachments distinct from removable shipping supports; review applicable charged/frost/defrost load cases |
| Supports and frames | Fastener/adjustment inspection, replacement and temporary support needs | Thermal break, compression and vapor-seal interfaces | Member/joint/anchor load paths, movement freedoms and structural review |
| Instruments | Calibration/isolation access, element withdrawal and readability | Sensing/impulse-line thermal behavior and removable covers | Bracket/process loads, orientation and environment |

Use `Envelope`, `ClearanceRequirement`, `Requirement` and `TestPlan` for scoped access evidence; use `InsulationAssignment` for component/region treatment. Support interfaces retain loading state, certified attachment geometry and review references. A bare-solid clash pass does not establish insulated clearance, panel travel, removal access or structural adequacy. Missing evidence yields unknown, and unsupported checks remain visibly not implemented.

R1 should qualify a small representative library through reproducible placement, explicit mating, save/reopen and conceptual issue before expanding manufacturer coverage. This trades early catalog breadth for reviewable behavior. R1 retains stable definition/instance/port identities, baseline configuration/mode, straight-piece quantities, source claims/rights, separate envelopes and explicit maintenance/insulation/support unknowns. Equipment placeholders are allowed with fidelity and use limitations. Station assemblies require explicit parent-child interface mappings when represented; missing internal detail prevents a complete station qualification. R1 spatial compatibility remains separate from engineering specification compatibility.

R2 adds selected family specifications and cases, conditional `RatingBasis`/`AggregationBasis`, `HeatBalanceBoundary`, chamber/nozzle and inventory-state relationships, detailed `InsulationAssignment`, support/load and access evidence, module restrictions and procedure/restoration records. R3 adds `BOMDefinitionRevision`/`BOMLine`, `WeldRecord` and `FabricationTraceability`. Later calculations require qualified methods independently of catalog completeness; importing a correction grid does not qualify interpolation or a selection solver. Existing instances remain pinned when a new definition revision is published, with explicit port/envelope/quantity differences in the migration preview.

Acceptance must include conflicting valve revisions; a limiting station module; service-banded pipe specifications; missing pump auxiliary ports; chamber-specific vessel ratings and unresolved nozzle datums; compressor motor-weight exclusions and cooling options; condenser flow-dependent connections and unavailable correction cells; evaporator defrost topology and certification exclusions; and instrument tags without datasheets. Rotate, retag and reopen the same instance without changing port identity. Demonstrate that unknown insulation, access or support evidence cannot produce an adequacy pass, and that shipping supports cannot satisfy installed support requirements. These are proposed acceptance scenarios, not reported passing tests.

## Isometric glyphs and quantity identity

The [FlowLine starter review](15-flowline-investigation.md) demonstrates why symbols remain representations of canonical definitions/instances. A shared vector glyph can support canvas and PDF without supplying physical ports or fitting takeouts. BOM identity must preserve all selected end sizes/configurations, including reducer outlet, tee branch and olet/flange variants, with pinned specifications. A common primary NPS and symbol type is insufficient to merge procurement rows. Check rotated glyph/stroke/annotation bounds when exporting small drawings; anchor-only fit can omit a whole fitting.
