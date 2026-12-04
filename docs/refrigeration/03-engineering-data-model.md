# Canonical engineering data model

Status: proposed domain contract v3, researched 2026-12-04; not an implemented database schema or an approved refrigeration design. This replaces the original generic CAD-oriented proposal. A deployed `schemaVersion` must be assigned through tested migrations, not inferred from this document's version.

Read with the [research synthesis](07-research-synthesis.md), [repository evidence](08-repository-evidence.md), [primary sources](09-primary-source-register.md) and [implementation/validation plan](10-model-implementation-and-validation.md). Source labels below identify evidence; the software entities and field choices are engineering-model proposals, not structures mandated by those sources.

## 1. Authority, scope and implementation stages

The authoritative project is a versioned engineering model. Python, BREP/STEP, display meshes, drawings and estimate exchanges are projections. Logical process intent, physical routing, OEM internal topology and signals are distinct graphs linked through explicit IDs.

Implement a general engineering core plus the `industrial-ammonia` profile. NH3 must not be assumed for every future project. Mixed-refrigerant plants and secondary fluids must retain separate circuits and fluid identities. The initial profile covers conceptual arrangements; future thermodynamic, pressure-loss, relief, ventilation and structural calculations require individually qualified methods.

| Stage | Required behavior |
| --- | --- |
| R1 | Identity, evidence/unknowns, definitions/variants, ports, straight spools, geometry linkage, save/reopen, revisions, minimal P&ID and coherent conceptual issue |
| R2 | Equipment specifications, design cases, phase/mode records, connected orthogonal routing, insulation/access/support evidence and scenario-aware checks |
| R3+ | Production isometrics, recognition/exchange adapters, estimation integration, validated calculations and lifecycle workflows |

Required fields must exist in records introduced at that stage. `Fact<T>` may contain an explicit unknown; required does not mean a fabricated value. Later-stage records may be absent with capability status `notImplemented`, not a successful empty result.

## 2. Common types and evidence semantics

Versioned mutable aggregates have `id: UUID`, `projectID: UUID` where project-owned, `entityVersion: UInt64`, UTC timestamps, `createdBy: ActorID` and optional tombstone. IDs are opaque and independent of tags, file paths, array indices and CAD face numbering. A revision snapshot identifies immutable entity versions; mutable current status is a projection over append-only decisions/events.

Immutable content revisions and events (source revisions, calculation results, review decisions, issue receipts) instead carry `id`, creation time/actor and content hash; corrections append superseding records. They are not updated or tombstoned in place. Current artifact validity and review status are projections; frozen snapshots preserve their historical values.

`Ref<T>` is a typed entity UUID. `VersionRef<T>` is `{id, entityVersion}`. `List<T>` is ordered only where stated; otherwise relations use explicit join records with uniqueness constraints. Unknown enum values are rejected or retained in a versioned extension without being interpreted as an existing case. Every plain internal ID resolves inside the enclosing immutable project snapshot, never against current mutable state. Cross-snapshot, source and library references require VersionRef or content hash. Project snapshots embed or content-address all pinned library definitions needed to reopen offline. Shared immutable library references are the explicit exception to same-project ownership.

| Type | Required fields / semantics |
| --- | --- |
| `Fact<T>` | `value: T?`, `valueState: unknown/known/notApplicable`, `origin: observed/extracted/inferred/calculated/catalog/illustrative/userDeclared`, `verification: unreviewed/reviewed/rejected/stale`, `claimIDs[]`, `unknownReason?`, `nextAction?`, `notApplicableReason?` |
| Quantity | `decimal: String`, `quantityKind`, `unitID`, `sourceDecimal?`, `sourceUnitID?`, `uncertainty?`, `conversionMethodVersion?`; finite base-10 string, parsed without silent rounding |
| Pressure | Quantity plus `basis: absolute/gauge/differential`, `referenceLocation?`, `atmosphereFact?`; converting gauge↔absolute requires an explicit atmosphere |
| Temperature | Quantity plus `kind: absolute/interval`; absolute K and temperature-difference K have different conversion behavior |
| Ratio | Decimal plus `basis`; vapor mass quality, void fraction, circulation ratio and utilization are different quantities |
| Transform | Translation in mm plus normalized quaternion, parent frame reference; rigid, right-handed; display conversion separate |
| CoordinateFrame | `name`, `units`, `axisConvention`, `originBasis`, `parentID?`, `transformToParent?`, `sourceClaimIDs[]` |
| ExternalIdentifier | `namespace`, `externalID`, `sourceRevision`, `validity`; unique per external model/document namespace/revision, independent of canonical mappings |
| ExternalIdentityMapping | `externalIdentifierID`, `canonicalVersionRefs[]`, `direction`, `mappingRunID`, `disposition`, `losses`; explicit many-to-many projection links, no duplicate identity records |
| DependencyEdge | Exact `inputVersionRef`, optional field path, `dependentVersionRef`, `purpose`, optional calculation/artifact hash |

`unknown` requires null value and reason/next action. `notApplicable` requires null value and a reason. Known engineering facts require at least one claim. Unknown/notApplicable facts may have an empty claim list but retain the actor/reason. Rejected claims remain evidence and cannot automatically supply an accepted value. `known` can still be illustrative or unreviewed. Approval, installed identity, geometry fidelity and extraction confidence are independent axes. A confidence score never implies verification. Competing claims remain separate until resolved.

Every unqualified engineering scalar in the tables means `Fact<Quantity<quantityKind>>`; geometry uses finite `Point3<frameID>` coordinates and derived lengths use `Quantity<Length>`. Choice fields with unresolved values use `Fact<Enum>`. String labels, IDs and statuses are not quantities. Head is length with fluid/case basis; velocity, mass flow, density, energy, duty, area and volume each have a distinct kind. Uncertainty is `{kind: absolute/relative/range, valueOrBounds, unitID?, basis, coverage?}`; bounds must be ordered and unit-compatible. Negative values are allowed only where the quantity kind permits; absolute temperature/pressure, dimensions and capacity constraints are explicit.

Use mm for geometric coordinates, SI quantity kinds for calculations and configurable display units. Power distinguishes shaft/electrical/refrigeration duty/heat rejection; a unit such as kW alone does not identify meaning. Retain mass versus force and absolute versus differential pressures. Preserve reported precision; do not infer accuracy from decimal places. [E20-E22](09-primary-source-register.md)

SQLite is the proposed project store. Decimal quantities serialize as text plus validated unit/kind; kernel coordinates may use Float64 under recorded tolerances. Indexed entity references, same-project foreign keys and transactions enforce integrity. Extensions must have namespace/schema/version and cannot bypass core safety fields. DTOs, persisted records and geometry-worker snapshots are separate contracts.

R1 uses one explicitly named baseline InstallationConfiguration and scoped refrigeration OperatingMode, a draft PipingSpecification with unknown properties permitted, straight PipePiece records, and Assembly/Spool membership. It implements spatial/dimensional interface checks but cannot report full specification compatibility as passed while required engineering properties are unknown. Multi-mode concurrency, branched routing and engineering calculations remain later capabilities.

### Controlled states

| Domain | Initial vocabulary |
| --- | --- |
| Definition qualification | illustrative/sourced/qualified/retired |
| Geometry fidelity | original/validatedReference/partialVisualization/placeholder/rejectedDiagnostic |
| Parameterization | fixed/illustrativeParametric/qualifiedParametric/unavailable |
| Project applicability | notEvaluated/referenceOnly/reviewedForProject/rejected |
| Connection / route | proposed/accepted/rejected/stale/unresolved |
| Review / revision | draft/inReview/approved/superseded; decisions accept/reject/requestChanges |
| Requirement | open/partial/blocked/readyForReview/closed |
| Commissioning gate | open/blocked/inReview/completed/stale |
| Validation outcome | pass/fail/unknown/notApplicable |

New domain states require versioned contract changes; do not silently fold unfamiliar values into a success/default branch. Identity and artifact states are defined in their record sections.

## 3. Project, plant hierarchy and design basis

| Record | Required fields beyond common fields | Relations / validation |
| --- | --- | --- |
| Project | `name`, `profile`, `schemaVersion`, `unitPreferences`, `tagPolicyID`, `tolerancePolicyID`, `activeRevisionID` | Configuration versioned; explicit issue purpose |
| Site | `name`, `location: Fact`, `jurisdiction: Fact`, `AHJ: Fact`, `ambientBasisID?`, `coordinateFrameID` | No guessed jurisdiction from generic documents |
| Facility | `siteID`, `name`, `levelIDs[]`, `spaceIDs[]` | Physical organization |
| Level | `facilityID`, `name`, `elevation: Fact<Quantity>`, `datumID` | Named roof/floor datum |
| Space | `levelID`, `name`, `boundary`, `height: Fact`, `use`, `designCaseIDs[]` | Closed, non-self-intersecting boundary; room is not automatically a regulatory process |
| RefrigerationSystem | `name`, `architecture`, `refrigerantCircuitIDs[]`, `designBasisID` | Architecture pumped/flooded/DX/cascade/other/unknown; multiple stages allowed |
| Circuit | `systemID`, `fluidID`, `purpose`, `pressureLevelIDs[]`, `memberIDs[]` | Refrigerant, glycol/brine, oil, water, air and electrical systems remain distinct |
| ProcessBoundary | `name`, `memberAssetIDs[]`, `interconnectionBasis`, `inventoryAssessmentIDs[]`, `applicabilityAssessmentIDs[]` | Regulatory boundary distinct from a room, file or drawing |
| FluidSpecification | `designation`, `chemicalIdentity`, `CAS: Fact`, `composition: Fact`, `concentrationBasis`, `propertyReferenceIDs[]`, `classificationClaims[]` | Pure/mixture/solution distinguished; classification conflicts retained |
| PressureLevel | `circuitID`, `name`, `operatingStateIDs[]`, `basisClaims[]` | Named suction/intermediate/high side; no universal fixed pressure |
| ServiceDefinition | `code`, `name`, `color`, `circuitID`, `description` | Owner legend; service label does not fix phase or flow in every mode |
| DesignBasis | `scope`, `sourceRevisionRefs[]`, `dutyCases[]`, `ambientCases[]`, `codesAndSpecifications[]`, `assumptions[]`, `unknowns[]` | Immutable accepted basis revision |
| DesignCase | `name`, `operatingConfigurationID`, `ambient`, `loads[]`, `boundaryStates[]`, `simultaneity`, `availabilityAssumptions`, `status` | Capacity/design values explicit Facts; no invented coincidence factors |
| InventoryAssessment | `processBoundaryID`, `caseID`, `fluidID`, `regionVersionRefs[]`, `inventoryKind`, `totalMass: Fact`, `regulatedSubstanceMass: Fact`, `compositionBasis`, `methodRef`, `uncertainty`, `effectiveDate`, `evidenceRefs[]` | Kind maximumIntended/estimated/actual; deduplicate overlapping regions; no solid-envelope volume as charge |
| ThresholdRule | `ruleIdentifier`, `ruleVersion`, `substanceQualifier`, `quantityKind`, `threshold`, `comparator`, `exceptions`, `effectiveDate`, `sourceRefs[]` | Versioned criterion; OSHA/EPA comparators not silently conflated |
| ThermodynamicState | `fluidID`, `caseID`, `locationRef`, `stateInputs[]`, `phase`, `quality: Fact`, `massFlow: Fact`, `propertyRunID?` | Input pair, pressure basis, phase interpretation and property method retained |
| OperatingLimit | `ownerID`, `quantityKind`, `low: Fact`, `high: Fact`, `caseIDs[]`, `deviationConsequences`, `sourceClaimIDs[]` | Safe limit distinct from design rating, sensor range, alarm, trip or relief setting |

Useful design cases include normal/part-load, startup, shutdown, standby, pump-down, hot-gas defrost/recovery, maintenance isolation, failures and ambient extremes. Applicability and concurrence require project review; naming a case does not analyze it. Requirements for process safety information motivate this separation. [E01](09-primary-source-register.md)

## 4. Catalog, orderable configuration and installed identity

| Record | Required fields | Invariants |
| --- | --- | --- |
| ProductFamily | `manufacturer`, `family`, `kind`, `sourceRefs[]` | Search grouping only; not an ordered part |
| ProductVariant | `familyID`, `revision`, `orderCode: Fact`, `configuration`, `connectionOptions[]`, `ratingEnvelopeID?`, `performanceDataIDs[]`, `sourceRefs[]` | Published revision immutable; order-specific unknowns explicit |
| ComponentDefinition | `catalogKey`, `revision`, `kind`, `variantID?`, `parameterDefinitions[]`, `portTemplates[]`, `geometryDefinitionID?`, `envelopeTemplates[]`, `qualification`, `sourceRefs[]` | Reusable engineering template; pin exact revision |
| FunctionalPosition | `tag`, `function`, `systemID`, `tagAliasIDs[]` | Persistent functional location independent of replacement serial-numbered asset |
| TagAlias | `ownerID`, `namespace`, `tag`, `validFrom`, `validTo?`, `reason` | Preserve historical tags; collision policy explicit |
| PortTemplate | `stableKey`, `domain`, `localFrame`, `connectionSpecificationVersionRef?`, `allowedConnectionCount`, `sourceRefs[]` | Definition-owned subordinate record; migration maps stable keys explicitly |
| SlotAssignment | `assemblyID`, `slotKey`, `memberInstanceID`, `interfaceMapping[]`, `sourceRefs[]` | Ordered slots; explicit parent-interface to child-port mapping |
| ComponentInstance | `definitionVersionRef`, `tag`, `parameterValues`, `serviceIDs[]`, `phaseMembershipIDs[]`, `specificationRefs[]` | Equipment, valve, fitting, pipe, instrument, support or structure; one physical object, multiple representations |
| InstalledIdentity | `instanceID`, `manufacturer: Fact`, `model: Fact`, `serial: Fact`, `nameplateClaimIDs[]`, `identityState` | State unknown/candidate/exactProduct/fieldVerified; catalog match alone cannot verify installation |
| AssetAssignment | `functionalPositionID`, `instanceID`, `effectiveFrom`, `effectiveTo?`, `reason`, `evidenceRefs[]` | Replacing a serial-numbered item creates a new instance; position/tag may remain |
| ParameterDefinition | `key`, `type`, `quantityKind?`, `bounds?`, `choices?`, `defaultFact?`, `expression?`, `sourceRefs[]` | Acyclic constrained expressions; no arbitrary executable parameter input |
| Assembly | `kind`, `ownerInstanceID?`, `memberInstanceIDs[]`, `interfacePortIDs[]`, `templateVersionRef?`, `slotAssignments[]` | Kind physicalAssembly/fabricationGroup/logicalGroup; only physicalAssembly imposes one physical parent per child; slots/interface mappings explicit; no containment cycles |
| RatingEnvelope | `ownerVersionRef`, `pressureTemperatureLimits[]`, `material/connectionConditions`, `operatingDifferentialLimits[]`, `limitingMemberVersionRefs[]`, `derivationOrReviewRef`, `sourceRefs[]` | Nominal class, working pressure, operating differential and assembly limitation differ |
| PerformancePoint | `ownerVersionRef`, `caseID`, `inputs`, `outputs`, `scope`, `validityDomain`, `selectionArtifactID` | Conditional performance; not an unconditional nameplate capacity |

Never combine family, housing, selected modules, coil/pilot variant and installed asset into a single free-text model number. Main fluid connection, module seat, pilot channel and sensing tap are different interfaces. [E08-E12, E17](09-primary-source-register.md)

## 5. Geometry and representation identity

| Record | Required fields | Invariants |
| --- | --- | --- |
| AssetPayload | `sha256`, `mediaType`, `relativePath`, `byteCount`, `units: Fact`, `usageRights` | Payload deduplication does not merge source aliases or placements |
| GeometryDefinitionRevision | `definitionKey`, `revision`, `assetRefs[]`, `sourceFrameID`, `fidelity`, `parameterization`, `validity`, `limitations` | Fixed OEM geometry cannot be dimensionally stretched to fit |
| GeometryOccurrence | `geometryDefinitionVersionRef`, `occurrenceKey`, `parentOccurrenceID?`, `localTransform`, `visibility`, `sourceOccurrenceRef` | Repeated identical shapes retain distinct occurrence identity |
| GeometryLink | `instanceID`, `geometryOccurrenceVersionRef`, `assetHash`, `mappingEvidenceRefs[]`, `projectApplicability`, `transformChain` | Resolves exact occurrence and hash; model-file membership alone insufficient |
| Placement | `instanceID`, `parentPlacementID?`, `frameID`, `transform`, `spaceID?`, `locked` | Physical pose independent of diagram pose; no cycles |
| Envelope | `ownerID`, `kind`, `shapeRef`, `localFrameID`, `modeIDs[]`, `phaseIDs[]`, `sourceRefs[]`, `completeness` | Physical/insulation/operation/service/removal/airIntake/airDischarge/egress reserved separately |
| ClearanceRequirement | `ownerID`, `envelopeID`, `obstructionClass`, `minimum: Fact`, `conditions`, `authorityRef`, `reviewDisposition` | OEM airflow, service and personnel requirements not interchangeable |

Record source units and up-axis at import. Affine source transforms may be retained as evidence, but accepted physical placement uses a rigid transform after explicit unit conversion. Reject hidden scale, shear or mirror of fixed equipment unless a separately qualified mirrored variant is selected. Unsupported or partial geometry makes a clash conclusion indeterminate. A bounding-box screen is not an exact solid-intersection or access-path test. [R01-R03](08-repository-evidence.md), [E13-E15, E23](09-primary-source-register.md)

The project root frame is right-handed Z-up in mm. Accepted Placement owns the equipment-to-project rigid pose; source definition geometry owns source-to-definition conversion; GeometryOccurrence owns definition-to-local-assembly placement; GeometryLink binds those frames without applying a second placement. Composition uses column vectors: `p_project = T_placement × T_occurrence_chain × T_sourceConversion × p_source`. Every transform edge has one owner; no double application. Pixel/PDF frames cannot parent physical placements without an accepted Calibration. GeometryLink.transformChain records edge references, not duplicate transforms.

## 6. Ports and the four connected graphs

| Record | Required fields | Validation |
| --- | --- | --- |
| Port | `ownerInstanceID`, `stableKey`, `domain`, `localFrameID`, `interfaceGeometry`, `connectionSpecificationID?`, `availability`, `sourceRefs[]` | Domain process/pilot/sensing/signal/power/support; required field may be unknown; never infer connectivity from touching |
| ConnectionSpecification | `sizeSystem`, `nominalSize: Fact`, `OD: Fact`, `bore: Fact`, `endType: Fact`, `dimensionalStandard: Fact`, `material: Fact`, `ratingEnvelopeID?` | Thread/flange/weld standards and preparations explicit; same OD insufficient |
| LogicalConnection | `endpointA`, `endpointB`, `circuitID`, `status`, `flowAssignments[]`, `sourceRefs[]` | Accepted endpoints are ports or explicit boundary nodes; inferred candidates stored as proposals |
| BoundaryNode | `name`, `kind`, `domain`, `expectedService`, `resolutionState`, `sourceRefs[]` | Off-sheet, tie-in, intentional open, unknown endpoint; incomplete draft, not a fabricated nozzle |
| PortFlowAssignment | `portID`, `modeID`, `direction`, `phase: Fact`, `stateID?`, `availability` | Direction inlet/outlet/bidirectional/noFlow/unknown; external axis is geometric, not process direction |
| InternalPath | `assemblyID`, `fromInterfaceID`, `toInterfaceID`, `modeConditions`, `function`, `configurationEvidence` | OEM pilot/series/parallel channels separate from external plant pipe |
| SignalConnection | `fromSignalPortID`, `toSignalPortID`, `signalType`, `range: Fact`, `logicRole`, `sourceRefs[]` | Signals cannot be counted as refrigerant pipe |
| PhysicalConnection | `jointID`, `logicalConnectionIDs[]`, `phaseID`, `status` | A physical route can realize several logical relations through explicit mapping |

One logical graph expresses intended refrigerant/process relationships. A second graph records physical joints, fittings and routes. OEM internals form a third graph; instrumentation and safety signals form a fourth. Do not turn every OCR line crossing into a junction or every IFC port into a complete ammonia control model. [E10, E19](09-primary-source-register.md)

`allowedConnectionCount` defaults must be definition-specific. A tee is a fitting with three ports, not three pipes sharing an arbitrary endpoint. Accept direct joints only when size/end/rating/service and spatial checks all permit; report incompatible or unknown separately. Direction and internal paths can change during defrost. [E12](09-primary-source-register.md)

## 7. Piping, spools, insulation and supports

| Record | Required fields | Invariants |
| --- | --- | --- |
| Line | `tag`, `circuitID`, `serviceID`, `logicalConnectionIDs[]`, `specificationVersionRef`, `designCaseIDs[]`, `insulationVersionRef?` | Designation is a property, not the graph primary key |
| PipingSpecification | `name`, `revision`, `owner`, `materialBands[]`, `scheduleBands[]`, `endRules[]`, `fittingDefinitionRefs[]`, `designBasisRefs[]` | Contractor examples are not code; applicability depends on size, temperature and case |
| PipeSize | `system`, `nominalDesignation`, `OD`, `wall: Fact`, `schedule: Fact`, `standardVersionRef` | Nominal size and schedule are identifiers; actual dimensions needed for calculations |
| Route | `lineID`, `phaseID`, `nodeIDs[]`, `segmentIDs[]`, `fittingInstanceIDs[]`, `logicalRealizationRefs[]`, `constraints`, `status` | Branched graph permitted; ordered point chain is only a simple route subtype |
| RouteNode | `routeID`, `kind`, `point`, `portID?` | Fitting/end/boundary/waypoint; no hidden topology at crossing |
| RouteSegment | `routeID`, `startNodeID`, `endNodeID`, `pipePieceID`, `centerlineGeometry`, `centerlineLength`, `slopeConstraint?` | Nonzero geometry; explicit dimensions/spec; future curves distinguish arc length from chord |
| Joint | `portAID`, `portBID`, `type`, `assemblyAllowance`, `fieldOrShop`, `phaseMembershipIDs[]`, `weldID?`, `inspectionRefs[]` | At most one active mate per single-mate port/phase; no self-joint |
| PipePiece | `instanceID`, `endPortIDs`, `centerlineLength`, `cutLength: Fact`, `lengthMethodVersion`, `endPreparations`, `allowanceRefs[]` | Cut length for one physical piece only; no negative result |
| Spool | `tag`, `memberInstanceIDs[]`, `jointIDs[]`, `boundaryPortIDs[]`, `fabricationState`, `pieceScheduleArtifactRef?` | A spool assembly has multiple pieces and potentially >2 boundaries; do not assign one ambiguous cut length |
| InsulationSpecification | `name`, `revision`, `thicknessBands[]`, `material`, `jacket`, `vaporBarrier`, `componentAllowances[]`, `sourceRefs[]` | No global thickness from color or service name |
| Support | `instanceID`, `kind`, `supportedMemberIDs[]`, `attachmentIDs[]`, `restraints`, `loadCaseIDs[]`, `adequacyAssessmentID` | Hanger/shoe/saddle/clamp/guide/anchor differentiated |
| Attachment | `supportID`, `targetID?`, `localInterface`, `detailRefs[]`, `capacity: Fact` | Missing roof/building structure stays unresolved |
| SupportAssessment | `supportIDs[]`, `loadCases`, `weightsAndContentsBasis`, `movementBasis`, `methodRef`, `results`, `reviewDecisionID?` | Geometric contact is not structural/thermal adequacy |

A RouteSegment belongs to exactly one PipePiece and one Route; a PipePiece owns exactly two end ports and one or more ordered geometric segments (one straight segment in R1). Route nodes bind individual physical ports or explicit route waypoints. Different ports on one fitting are connected through that fitting's reviewed internal passage, never by coordinate equality. Joint joins exactly two distinct physical ports. A logical relation is physically realized only when a mapped continuous path reaches its endpoints in the selected installation configuration; completeness is verified separately from process correctness.

LengthAllowance is a typed subordinate record: `{kind: fittingTakeout/weldGap/socketInsertion/threadEngagement/flangeMakeup/other, amount: Fact<Length>, referenceBasis: center/face/tangent/headerOutside/other, portVersionRef, sourceRefs[]}`. Unknown required takeouts yield unknown cut length, not a guessed subtraction.

Derive lengths from connection faces/tangents with fitting takeouts, weld gaps and end allowances. Record which components are included. Centerline run length, ordered stock length, cut length and equivalent hydraulic length are distinct measures. A terminal nozzle size does not automatically select the full route size.

Loads may include dry equipment/pipe, contents, insulation, maintenance, thermal, wind/seismic and other applicable cases, each with evidence. Full calculations remain outside R1/R2; permit records and external reports without claiming an implemented solver. ASME's public scope distinguishes piping from vessels/compressors/pumps. [E24-E25](09-primary-source-register.md)

## 8. Typed ammonia equipment specifications

Each record below references its owning `ComponentInstance` or pinned `ProductVariant`; every engineering value uses `Fact` and units. These are proposed minimum property groups, not mandatory values to invent for every object. Pump NPSH, vessel MDMT/data reports, air throw, cleaning/freeze protection and electrical details need their own type-specific OEM/project sources before qualification; the citations below do not verify every field.

| Property group | Required modeled fields |
| --- | --- |
| CompressorSpecification | Technology, refrigerant, suction/discharge/economizer/oil ports, speed range, displacement, selected duty, shaft/electrical/motor ratings, oil-cooling method, operating envelope and OEM selection reference |
| VesselSpecification | Role, orientation, geometric/internal volume, design pressure/temperature, allowable limits/MDMT where documented, material, nameplate/serial, code stamp/data report references, nozzles, level ranges, insulation and supports |
| PumpSpecification | Fluid/case, flow/head, differential reference, NPSH requirement and available-basis reference, motor/electrical, minimum-flow/operating limits, suction/discharge/drain/vent ports |
| EvaporatorSpecification | Feed pumped/flooded/DX, rated duty with air/refrigerant conditions, circulation basis, fan data, air throw pattern evidence, defrost method, liquid/suction/hot-gas/drain ports, drain-pan/heater data, service/removal envelope |
| CondenserSpecification | Technology/cells/circuiting, selected heat rejection with condensing/ambient conditions, fan/pump data, discharge/liquid drain/equalizer/purge/water ports, airflow and maintenance envelopes, operating/shipping weights, water-service references |
| ValveSpecification | Function, permitted refrigerants/services, end standards, face-to-face, Cv/Kv with unit/convention, flow orientation, differential operating limits, actuator/coil/pilot configuration, de-energized/fail/normal states independently sourced |
| HeatExchangerSpecification | Side-specific fluid, ports, duty, design/operating cases, pressure-drop limits, material, side volumes, cleaning and freeze-protection basis |
| InstrumentSpecification | Measured variable, process connection, range, accuracy, signal/power, mounting, calibration references and loop assignment |
| ElectricalSpecification | Voltage, frequency, phase count, power/current with basis, enclosure/classification evidence and isolation interface |

Cooling duty is not compressor shaft power; condenser duty is not evaporator duty without a supported heat balance. Catalog performance is conditional. Preserve selection-tool/version/input case/output artifact and distinguish approximate catalog geometry from order-certified drawings. [E09, E15, E17](09-primary-source-register.md)

## 9. Modes, phases, controls, relief and machinery-room safety

| Record | Required fields | Boundary |
| --- | --- | --- |
| OperatingMode | `name`, `scopeRefs[]`, `portFlowAssignments[]`, `stateAssignments[]`, `caseIDs[]` | Refrigeration/defrost/pumpDown/etc.; not installation phase |
| OperatingConfiguration | `caseID`, `stateAssignmentIDs[]`, `installationConfigurationID`, `concurrencyAssumptions` | One resolved mode/state per scoped device; different evaporators may refrigerate and defrost concurrently |
| OperatingStateAssignment | `scopeRef`, `modeID`, `deviceStateFacts[]`, `portFlowAssignmentIDs[]`, `precedence` | Unique effective assignment per target in configuration; contradictory overrides reject |
| OperatingSequence | `scopeRefs[]`, `phaseIDs[]`, `transitionIDs[]`, `initiation`, `termination`, `abort`, `recovery`, `reviewVersionRef` | Branching transitions explicit; order alone is insufficient |
| SequenceTransition | `fromPhaseID`, `toPhaseID`, `guardRef`, `priority`, `timeoutAction`, `resetConditions` | Deterministic branch selection; guard is typed predicate over signal/state refs |
| SequencePhase | `sequenceID`, `order`, `entryConditions`, `commands[]`, `feedback[]`, `exitGuard`, `timeout: Fact`, `abortBehavior` | No copied example timers or setpoints as defaults |
| ControlCase | `triggerRefs[]`, `condition`, `modeIDs[]`, `proposedActions[]`, `permissives`, `dependencies`, `reset`, `restart`, `unknowns`, `reviewRefs[]` | Study record; no live control execution |
| InstrumentLoop | `function`, `instrumentIDs[]`, `signalConnectionIDs[]`, `setpointRefs[]`, `diagramRefs[]` | Symbol/tag classification does not determine actual fail behavior |
| Setpoint | `role`, `targetID`, `value: Fact`, `basis`, `deadband: Fact`, `delay: Fact`, `sourceRefs[]` | Alarm/trip/control/relief identified; safety setting selection requires separate method/review |
| InstallationPhase | `name`, `predecessors[]`, `effectiveInterval`, `membershipIDs[]`, `isolationBoundaryRefs[]` | Existing/staged/proposed/removed kept separate from operating modes |
| PhaseMembership | `phaseID`, `targetRef`, `state`, `effectiveInterval`, `sourceRefs[]` | State retained/proposed/staged/isolated/disconnected/commissioned/removed; authoritative join record |
| InstallationConfiguration | `name`, `selectedPhaseIDs[]`, `resolvedMembershipVersionRefs[]`, `evaluationTime` | Resolve one effective state per object/joint; overlapping contradictory phases reject |
| VolumeRegion | `ownerInstanceID`, `regionKey`, `fluidID`, `internalVolume: Fact`, `boundaryInterfaceIDs[]`, `sourceRefs[]` | Distinct vessel sides, valve cavities and pipe bores; no exterior-body volume substitution |
| ProtectedVolume | `regionVersionRefs[]`, `operatingConfigurationID`, `boundaryDeviceStates[]`, `volumeBasis`, `protectionAssignmentIDs[]`, `unknowns` | Can span branches/assets; deduplicate member regions |
| ProtectionAssignment | `reliefDeviceID`, `protectedVolumeID`, `applicableCaseIDs[]`, `pathRefs[]`, `reviewRefs[]` | Many devices to many volumes; validity conditional on path/configuration |
| HazardScenario | `initiatingEvent`, `scopeRefs[]`, `caseIDs[]`, `deviation`, `consequences`, `safeguardRefs[]`, `assumptions`, `analysisRefs[]`, `actionRequirementIDs[]` | Hazard/PHA evidence container, not an automated PHA |
| DetectionStudy | `spaceID`, `detectorIDs[]`, `location/coverageBasis`, `alarmActionRefs[]`, `calibration/TestPlanRefs[]`, `sourceRefs[]` | No unsourced placement/setpoint defaults |
| VentilationStudy | `spaceID`, `modeIDs[]`, `intake/exhaustPathRefs[]`, `fanDataRefs[]`, `power/controlRefs[]`, `calculationRefs[]`, `assumptions`, `reviewRefs[]` | External sizing evidence supported; solver not implied |
| IsolationStudy | `operatingConfigurationVersionRef`, `boundaryPortIDs[]`, `closedDeviceIDs[]`, `potentialTrappedVolumeRefs[]`, `verificationRefs[]`, `status` | Resolves installation configuration and snapshot; all protected/trapped regions use that context; screening remains a proposal until verified |
| ReliefDeviceRecord | `instanceID`, `protectedVolumeIDs[]`, `setPressure: Fact`, `capacity: Fact`, `ratingFluid/conditions/method`, `allowedBackpressureBasis`, `basis`, `inlet/outletPortIDs`, `certificateRefs[]`, `installationHistory[]` | Certificate never substitutes for sizing/design basis |
| ReliefSystemStudy | `scenarioRefs[]`, `protectedVolumes[]`, `inletPaths[]`, `dischargePaths[]`, `destination`, `backpressureBasis`, `methodRefs[]`, `calculationRefs[]`, `reviewRefs[]` | No automated relief sizing in initial releases |
| MachineryRoomSafetyStudy | `spaceID`, `detectionRefs[]`, `ventilationRefs[]`, `emergencyActions[]`, `accessAndEgressRefs[]`, `designBasisRefs[]`, `openRequirements[]` | Ventilation capacity, detector setpoints and placement remain unknown without evidence |
| SafetyFunction | `hazardRef`, `initiatorIDs[]`, `logicRefs[]`, `finalElementIDs[]`, `response`, `independenceBasis`, `testRequirementRefs[]` | A label does not confer SIL or regulatory qualification |

A selected InstallationConfiguration resolves physical existence/mates before any mode-dependent analysis. A port cannot have two active mates merely because their joints reference different selected phases. Operating configurations change flow/device state, not physical joint cardinality. Command/feedback entries are typed `{targetRef, actionOrExpectedState, valueFact?, signalPortRef?, sourceRefs[]}`; guards use a versioned bounded predicate language over known states and measurements, never unrestricted executable strings.

Retain separate electrical-loss, actuator-failure and normal commanded states. Evaporator sequences may change several line states and flows; modular valves may have internal series/parallel pilot relationships. [E10, E12](09-primary-source-register.md) Safety and lifecycle records preserve design evidence rather than turn model completeness into compliance. [E01, E18](09-primary-source-register.md)

## 10. Evidence, calculations, requirements and asset lifecycle

| Record | Required fields | Guard |
| --- | --- | --- |
| Document | `name`, `mediaType`, `sourceAliases[]`, `confidentiality`, `rights`, `currentRevisionRef` | Logical document identity independent of payload changes |
| SourceReference | `documentVersionRef?`, `uri?`, `locator`, `retrievedAt`, `rights`, `availability` | Metadata can remain unavailable; only actual payloads qualify as artifacts |
| SourcePage | `documentVersionRef`, `pageIndex0`, `printedLabel: Fact`, `width/height`, `rotation`, `cropBox`, `frameID` | Globally zero-based physical page; retain original source convention on import |
| DocumentRevision | `documentID`, `revisionLabel`, `payloadHash`, `retrievalDate`, `confidentiality`, `usageRights` | Immutable source; changed URL payload creates new revision |
| EvidenceClaim | `subjectRef`, `fieldPath`, `assertedValue`, `origin`, `provenance`, `sourcePageRef?`, `region?`, `coordinateFrameID?`, `limitations`, `author`, `reviewState`, `conflictSetID?` | Source page convention explicit; inferred links remain candidates |
| ExtractionRun | `sourceHash`, `model/checkpointHash`, `toolVersion`, `configurationHash`, `taxonomyVersion`, `outputs[]`, `diagnostics` | Optional confidence requires method/basis; no synthetic 0.9/1.0 defaults |
| Calibration | `sourcePageRef`, `sourceFrameID`, `targetFrameID`, `controlPoints[]`, `method`, `residual`, `reviewRefs[]` | PDF points/pixels/symbol space/world mm are distinct |
| ConflictResolution | `claimIDs[]`, `selectedClaimIDs[]`, `rejectedClaimIDs[]`, `rationale`, `reviewer`, `date` | Preserve alternatives and history |
| CalculationRun | `methodID/version`, `inputVersionRefs[]`, `inputSnapshotHash`, `propertyBackend?`, `propertyVersion?`, `referenceState?`, `assumptions`, `outputs`, `validityDomain`, `diagnostics` | Immutable numerical result; stale validity stored separately |
| StandardReference | `publisher`, `identifier`, `edition`, `addenda`, `errata`, `clauseLocator?`, `retrievedAt`, `rights` | Latest published ≠ adopted/applicable |
| ApplicabilityAssessment | `process/siteScope`, `standardOrRuleRef`, `decision`, `quantityBasisRefs[]`, `thresholdRuleVersionRef?`, `jurisdiction`, `rationale`, `reviewer`, `effectiveDate` | applies/doesNotApply/unknown; no threshold-only compliance badge |
| Requirement | `scopeRefs[]`, `sourceVersionRef`, `acceptanceCriterion`, `evidenceVersionRefs[]`, `status`, `acceptanceNote`, `reviewRefs[]` | Closed requires evidence and scoped acceptance; stale evidence reopens |
| TestPlan | `scopeRefs[]`, `procedureVersionRef`, `method`, `acceptanceCriteria`, `interval: Fact`, `intervalBasis`, `trigger`, `requiredEvidence` | Inspection/test requirement separate from completed record; no global interval |
| OperationalReadinessEvidence | `kind`, `affectedScopeRefs[]`, `procedureVersionRefs[]`, `training/communicationRefs[]`, `acceptanceRefs[]` | Kind procedureUpdate/training/communication/PHAActionClosure/startupReview |
| InspectionRecord | `assetVersionRef`, `date`, `performer`, `procedureVersionRef`, `results`, `evidenceRefs[]`, `deficiencyIDs[]` | Append-only; distinguish source report from interpretation |
| Deficiency | `assetID`, `finding`, `disposition`, `interimSafeguards`, `dueDate: Fact`, `closureEvidenceRefs[]` | Closing requires verified resolution evidence |
| ChangeRecord | `technicalBasis`, `safetyImpact`, `affectedVersionRefs[]`, `replacementInKindAssessment`, `temporaryExpiry: Fact`, `authorizationRefs[]`, `procedure/PSIUpdateRefs[]`, `operationalReadinessRefs[]`, `effectiveState` | Design edit is not automatically an accepted MOC |
| CommissioningGate | `prerequisiteRefs[]`, `verificationItems[]`, `evidenceVersionRefs[]`, `reviewer`, `scope`, `status` | Required items and prerequisites verified/current before completion |

EvidenceClaim.provenance is a discriminated union: document `{documentVersionRef, sourcePageRef?, region?}`; extraction `{runVersionRef, observationExternalID}`; calculation `{runVersionRef, outputPath}`; catalog `{definitionOrVariantVersionRef, fieldPath}`; declaration `{actorID, timestamp, reason}`; inference `{inputClaimVersionRefs[], method/version}`. This permits non-document facts without fabricating a PDF source. Every variant preserves original observed values and correction history. Commissioning prerequisites may explicitly reference MOC decisions, PHA-action closure, procedure revisions and training/communication evidence where applicable.

OSHA/EPA motivate process-specific coverage, process safety information and lifecycle evidence. Their thresholds and obligations differ; preserve comparator, units, effective rule and assessment basis, including state requirements. [E01-E04](09-primary-source-register.md) Rule editions require addenda/errata and adoption tracking. [E05-E07](09-primary-source-register.md)

Property calculations must pin backend/version, fluid identifier/composition, input pair, phase treatment and enthalpy/entropy reference state; errors near saturation must not silently select a phase. Safety classifications need their own authoritative reviewed source rather than being imported uncritically from an equation-of-state library. [E20, E26](09-primary-source-register.md)

## 11. Drawings, quantities, exchange and governance

| Record | Required fields | Invariants |
| --- | --- | --- |
| DrawingSet / DrawingSheet | Set/document ID, independent sheet number/title, source revision, template revision, scale, issue purpose | Sheet number not a source-file page index |
| Representation | `entityID`, `sheetID?`, `kind`, `pose2D?`, `style`, `sourceVersionRef`, `symbolDefinitionRevision?` | 3D, footprint, symbol and schedule refer to same entity |
| DiagramLink | `logicalConnectionID`, `sheetID`, `polyline2D`, `offPageReference?` | Drawing path is not pipe centerline |
| QuantityItem | `entityVersionRefs[]`, `quantity: Quantity`, `method/version`, `basisClass`, `verification`, `sourceRevisionID`, `includedItems`, `exclusions` | basisClass measured/allowance/extracted; no double count assemblies and children |
| EstimateExchange | `sourceProjectID`, `sourceRevisionID`, `exchangeID`, `itemIDs[]`, `externalIDMap`, `deltaType`, `checksum`, `receiverMappingVersion` | Idempotent; dimensions and spec changes distinct; receiver owns pricing |
| InterchangeRun | `format`, `targetSchemaVersion`, `adapterVersion`, `externalIDs`, `validationReport`, `lossReport`, `sourceHash`, `outputHash` | DEXPI/IFC/PCF projections require independent target validation |
| ValidationRun / Finding | Run input revision/hash and rule set; finding rule/version, entities, severity, pass/fail/unknown/notApplicable, evidence and disposition | Unsupported check is not a pass |
| ChangeSet | `baseRevisionID`, `commandIDs[]`, `expectedEntityVersions`, `actor`, `reason`, `idempotencyKey`, `validationRunID` | Atomic, optimistic, replay-safe |
| Revision | `parentID?`, `snapshotHash`, `purpose`, `status`, `changeSetIDs[]` | Immutable snapshot; historical records resolve their pinned versions; initial history is a single-parent chain with no automatic branch merge |
| ReviewDecision | `revisionOrArtifactHash`, `scope`, `purpose`, `actor`, `decision`, `timestamp`, `limitations` | Visual acceptance, library publication, engineering review and regulatory acceptance separate |
| DerivedArtifact | `revisionID`, `inputHash`, `toolchain/templateVersions`, `sha256`, `state`, `diagnostics` | queued/building/current/stale/failed; out-of-order jobs cannot become current |
| IssuePackage | `revisionID`, `artifactIDs[]`, `manifestHash`, `purpose`, `issuer`, `issuedAt`, `openFindingIDs[]` | One frozen revision; staged output publication atomic |

DEXPI 2.0.1 and IFC 4.3 port relationships inform adapters, not the entire internal schema. Keep namespace mappings and loss reports; a Proteus-shaped XML file or a PCF symbol key does not demonstrate conformance. [E19, E27](09-primary-source-register.md), [R02-R06](08-repository-evidence.md)

## 12. Integrity, revision and migration rules

- Same-project references (except pinned immutable shared-library dependencies), unique active tags within configured scope, no self-joints and no placement/assembly cycles are database/domain invariants.
- Multi-connection membership and phase-specific topology use join records; do not persist duplicated arrays and indexes as competing authorities.
- Delete/replace operations must include explicit connection/representation consequences; tombstone historical instances. Never recycle an old UUID for replacement equipment.
- Changes invalidate exact dependent calculations, artifacts and review assessments transitively. Preserve historical approvals and immutable outputs; append new validity/disposition events.
- Update catalog revisions only through opt-in migration with port mapping, quantity/envelope differences and review implications. Fixed geometry is never silently scaled.
- TolerancePolicy names distance, angle, overlap volume, mesh display and quantity comparison separately with units and method/version. No arbitrary global rounding or acceptance threshold.
- Save, migrate, import and issue are transactional. Validate archive paths/hashes; reject newer schemas clearly; restore prior state on failure.
- AI uses the same typed command boundary as UI. No arbitrary SQL or generated-script ownership of authoritative records. Preserve project context-sharing controls.

TagPolicy is a versioned configuration containing namespace/scope, pattern, reserved aliases and allocation/nonreuse policy. TolerancePolicy is a versioned configuration containing named quantity-typed thresholds, method versions and applicability; an unspecified threshold yields unknown rather than a default pass. Published sheets retain stable allocations even when draft sheets are inserted or removed. ExternalIdentityMapping records may be many-to-many across source/target entities and include model/document namespace, source/target revisions, direction and mapping/loss disposition; one assembly may project to several exchange components.

## 13. Proof required before implementation claims

Retag, move and insert components without changing unrelated identities; persist/reopen exact values and topology; compute auditable individual piece lengths; show the same ID in minimal P&ID/3D/schedule; reject incompatible ports and invalid edits; distinguish unknown clearance/support from pass; preserve old outputs when a worker fails; prevent stale results and mixed-revision issue. See the [conformance scenarios](10-model-implementation-and-validation.md) for source-linked examples and future tests.

## 14. Expanded evidence and integration records

These additions follow the [source crosswalk](12-source-integration-and-model-deltas.md). They use the common Fact, immutable-revision and dependency rules above. They are contract proposals, not a requirement to implement every table in R1. Exact private source locators are held outside this repository.

| Record | Required fields / relationships | Invariant / introduction |
| --- | --- | --- |
| RemoteSourceObject | Provider/namespace, external ID, MIME, available modified/revision metadata, retrieval event, payload hash when available | Provider locator is not a content hash; unavailable revision stays unknown; R1 |
| SourceRepresentation | Source revision, representation kind, extraction/export method/version, content hash, source-to-representation mapping, coverage | Parsed PDF text and rendered page are separate derived artifacts; R1 |
| SourcePackageManifest | Container hash, members, dependencies, purpose, rights/use status, completeness | No automatic execution; missing companion makes package incomplete; R1 import |
| PackageMemberReference | Container hash, normalized member path, member hash, size, CRC where available, format, unit/frame scope | Archive member need not have a remote object ID; reject traversal paths; R1 import |
| UnitAssignment | Source representation/context, declared/inferred unit, evidence, applicability and review | A STEP file can contain inch and mm contexts; a DXF metric flag alone does not settle scale; R1 |
| SourceTableBinding | Source revision/hash, physical zero-based page plus printed label, table/row/column/cell or merged span, header/footnote references, configuration join, source role | Field-level source bindings survive sparse cells and multi-source row assembly; R2 library |
| SourceValueEncoding | Raw token, source unit/default policy, conditional encoding, parsed alternatives, method/version, missing reason | Negative tokens may use a different pressure unit; no unreviewed blank-to-default conversion; R1 source facts |
| SourceDefaultPolicy | Source revision/field scope, condition, stated fallback, applicability and review | Describes document behavior; does not assert a project fact; R1 |
| ReviewFlag | Claim/version/field binding, original token, proposed correction, rationale/method, severity, disposition, use restriction and decision refs | Structural parse success does not remove engineering-use restriction; R1 library |
| RecognitionRun | Source revision, producer/version/configuration, input representations, output hashes, coverage/status/errors | Source-scoped rerun owns its derived output only; R4 |
| ImageRepresentation | Page/frame, raster hash, DPI/dimensions, crop/rotation and transform, parent/tile offsets | Every bbox maps back through explicit invertible transforms; R4 |
| RecognitionObservation | Run/source/frame, kind, bbox/polyline, raw/normalized/edited value, alternatives, method score, existence/promotion/review facets | Not a canonical component; multiple observations can reference one tag; R4 |
| ObservationCorrection | Original observation version, replacement/delta, actor/time, reason, evidence and supersession | Append-only; manual changes survive reruns; R4 |
| ObservationAssociation | Observation refs, candidate canonical refs, relation kind, inference basis/units/tolerance, disposition and decision | Proximity/tag attachment cannot silently create accepted physical topology; R4 |
| OPCResolution | Source/target document-sheet-connector refs, designator/line candidates, direction basis, evidence and resolution state | Unresolved/conflicting cross-sheet match remains visible; R4 |
| EvaluationRun | Dataset/version/split, ground-truth provenance, task/domain/taxonomy, method/version, class metrics, coverage, evidence context and outcome | Empty/no-ground-truth evaluation cannot pass; synthetic evidence is labeled; R4 |
| QuantityCompleteness | Quantity result, expected/included/excluded/unresolved member counts, coverage denominator, reasons | Partial known subtotal is never labeled complete; R1 |
| ImportReconciliationReceipt | Input/output hashes, source namespace/revision, canonical mappings, additions/changes/removals, preserved overrides, unresolved links/errors | Receiver transient row IDs never replace canonical UUIDs; R4 |
| ValidatorResult | Interchange run, validator/version, executed/notRun/failed status, covered semantics/schema/graphics, diagnostics and artifact hash | Missing validator is not pass; separate independent checks; R3+ adapters |

ReviewDecision gains explicit `axis` (existence/tagReading/attributeTruth/topology/installedIdentity/catalogQualification/projectApplicability), target field/version and evidence context. Notes without a verdict cannot close a review. An acceptance on one axis cannot implicitly accept another. This refines the earlier review model without introducing a second authority.

## 15. Equipment, performance and fabrication detail

| Record | Required fields / relationships | Invariant / introduction |
| --- | --- | --- |
| RatingBasis | Quantity kind, refrigerant, operating/ambient conditions, published versus normalized/actual duty, source method/version | Nominal tons are not automatically actual heat rejection; R2 |
| AggregationBasis | Each/per-cell/per-module/total role, count, parent configuration, quantity/power basis | Motor shaft/nameplate/input quantities remain distinct; R2 |
| CorrectionMethod | Input/output kinds, multiplicative direction, family/refrigerant applicability, grid axes/units/domain, missing cells, interpolation policy/version and qualification | No extrapolation or dash-to-zero/one fallback without a qualified policy; R5 calculation, R2 evidence |
| HeatBalanceBoundary | DesignCase, included/excluded load allocations, compressor/oil-cooler branches and heat destination, evidence | Different oil-cooling boundaries produce different condenser duties; R2 |
| FluidChamber | Equipment instance/version, medium/service, region memberships, interfaces and evidence | Shell/tube and distinct chambers cannot share one flattened rating; R2 |
| PressureBoundary | Chamber/part scope, paired design/MAWP/temperature/MDMT/external-pressure facts, source and certification scope | Manufacturer certification is not whole installed-system acceptance; R2 |
| NozzleScheduleEntry | Stable mark/key, chamber, physical port, projection/station/clocking, datum/view/frame, configuration applicability and source | Drawing coordinates require view/datum interpretation; no invented nozzle from equipment endpoint; R2 |
| InsulationAssignment | Piece/component/region scope, system/thickness/jacket, accessory/valve-box treatment, zone and envelope refs | Straight length alone cannot quantity all insulation; R2 |
| InventoryStateAssignment | DesignCase/region, medium, fill level/fraction and liquid/vapor state, source/method | Region volume differs from case-dependent charge; R2 |
| BOMDefinitionRevision / BOMLine | Immutable assembly definition, parent/member identity, item/order/SAP alias, quantity/unit/basis, count role and source | Nested kits and separately counted children cannot inflate totals; R3 |
| WeldRecord | Joint/piece endpoints, prep, weld ID/type/length basis, process/procedure revision and inspection refs | Planned weld is not completed/accepted weld; R3 |
| FabricationTraceability | Piece/member, material heat/lot, MTR, procedure/welder refs, inspection/as-built state and evidence | Missing heat/certificate stays unknown; R3 |
| ProcedureTemplateRevision | Source/revision, applicability, steps/prerequisites/restoration and required evidence | Blank checklist is template, not completed InspectionRecord; R2+ |
| EngineeringRuleVersion | Source/edition, applicability, required inputs, algorithm/version, precedence/conflict/termination policy and qualification | No current requirement inferred from archived publication alone; R5 |
| RuleEvaluation / ProposedGraphChange | Rule/version and pinned input snapshot, findings, proposed command diff, preconditions, conflicts, decision and resulting snapshot | Evaluation cannot mutate accepted graph; reviewed command validates atomically; R5 |

Equipment-specific groups retain auxiliary pump vent/seal/oil/drain ports, startup/minimum-flow/protection cases, valve module ordering and temporary test/restoration procedures. Service, refrigerant and external/internal topology scope remain explicit. Support interfaces reference loading state, certified geometry and attachment/load evidence; a support solid touching pipe does not settle adequacy.

Scene/telemetry adapters must preserve frame conversion and domain boundaries. The inspected water hydraulic implementation is evidence of an actual solver, not an ammonia property method. No visualization, telemetry binding or simulation result writes plant commands or approves engineering records through an implicit path.

## 16. Panel-level drawing semantics

`DrawingViewRegion` records source representation revision, page index, region geometry/frame, `viewKind` (schematic/plan/elevation/section/isometric/detail/legend), `scaleState` (known/notToScale/unknown), optional reviewed scale, view rotation/orientation, datum/legend scope and canonical representation links. One page can contain multiple view regions with different scale and coordinate meaning. Measurements require an applicable reviewed region transform; no page-wide scale inheritance across an unscaled panel. Preserve original printed scale text as evidence. This requirement follows direct representative drawing review, not a claim of automatic view segmentation.
