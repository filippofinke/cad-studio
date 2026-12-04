# Canonical engineering data model

Status: proposed schema contract v1. This defines required domain records; database migrations and API contracts must implement and test it before claiming support. See [workflows](05-editing-and-engineering-workflows.md).

## Storage and common types

Use one versioned SQLite engineering store per project, with referenced evidence files and disposable derived artifacts. Foreign keys and transactions are mandatory. Store canonical exchange snapshots with an explicit `schemaVersion`; use additive migrations where possible and preserve a pre-migration backup. Reject unsupported newer schemas with a clear message.

Every entity has `id: UUID`, `createdAt`, `updatedAt`, `entityVersion: Int`, and `createdBy: ActorID`. IDs never derive from tags, array offsets, geometry topology or filenames. References are typed UUID foreign keys. Revisions capture immutable entity snapshots; historical references must resolve against their source revision.

Common value types:

| Type | Exact content and rule |
| --- | --- |
| Quantity | `value: Decimal`, `dimension`, `canonicalUnit`; finite, dimension checked; temperature absolute/difference distinguished |
| Point3 / Vector3 | Three finite millimeter coordinates / dimensionless components; project coordinates use Float64 precision |
| Transform | Translation Point3 and normalized quaternion; local-to-parent; right-handed project frame, Z up |
| `KnowledgeValue<T>` | `value: T?`, `status: unknown/illustrative/extracted/verified`, `evidenceIDs[]`, `verifiedBy?`, `verifiedAt?`; absent value cannot be verified |
| EvidenceReference | Document ID, page/region or external reference, hash, retrieval date and optional excerpt |
| ActorID | Local user or agent identity; provenance does not imply authentication or signature |
| DesignStatus | `draft/inReview/approved/superseded`; scoped to a revision and purpose |

Use mm for length, radians for angles, kg for mass, seconds for time, K for absolute temperature and Pa with explicit absolute/gauge reference for pressure. Display units are project preferences. Do not infer pipe nominal size from OD or derive pressure ratings from color or geometry.

## Project, organization and evidence

| Entity | Required fields beyond common fields | Relationships / constraints |
| --- | --- | --- |
| Project | `name`, `schemaVersion`, `unitPreferences`, `coordinateFrame`, `tagPolicy`, `tolerancePolicy`, `activeRevisionID` | Unique ID; tag uniqueness scope configured explicitly |
| ServiceDefinition | `code`, `name`, `color`, `medium`, `phase?`, `designConditions` | Project-owned; abbreviations configurable |
| DesignConditions | Pressure/temperature KnowledgeValues, pressure reference, operating case | Operating and design values remain separate |
| Facility | `name`, `projectID` | Parent of levels and spaces |
| Level | `facilityID`, `name`, `elevation` | Elevations use project datum |
| Space | `levelID`, `name`, `boundary`, `height?`, `designTemperature`, `use` | Boundary closed and non-self-intersecting |
| Document | `projectID`, `name`, `relativePath`, `mediaType`, `sha256`, `revisionLabel?`, `confidentiality` | Prevent paths escaping project; missing evidence visible |
| SourceReference | `documentID?`, `uri?`, `locator`, `sha256?`, `retrievedAt`, `usageRights` | At least one resolvable source; rights may be unknown |

## Catalog and physical instances

| Entity | Required fields | Invariants |
| --- | --- | --- |
| ComponentDefinition | `catalogKey`, `revision`, `kind`, `name`, `manufacturer`, `model`, `qualification`, `parameters`, `geometryTemplateID`, `portTemplates[]`, `envelopeTemplates[]`, `sourceIDs[]`, `supersedesID?` | Published revisions immutable; instances pin one revision |
| ParameterDefinition | `key`, `type`, `dimension?`, `default?`, `minimum?`, `maximum?`, `allowedValues?`, `expression?`, `sourceIDs[]` | Typed; acyclic expressions; no arbitrary executable input |
| ComponentInstance | `projectID`, `definitionID`, `tag`, `parameterValues`, `serviceID?`, `lifecycle: existing/proposed/remove`, `knowledgeStatus` | Unique active tag in configured scope; UUID survives retagging |
| Placement | `instanceID`, `parentPlacementID?`, `transform`, `spaceID?`, `locked` | One primary placement per physical instance; no parent cycles |
| Assembly | `name`, `memberInstanceIDs[]`, `templateID?`, `interfacePortIDs[]` | Group membership preserves child IDs; prevent containment cycles |
| Port | `instanceID`, `key`, `localTransform`, `nominalSizeSystem`, `nominalSize`, `OD`, `bore?`, `endType`, `material`, `rating`, `flowRole`, `serviceConstraints`, `allowedConnectionCount` | Stable port key per definition revision; orientation points outward |
| Envelope | `ownerInstanceID`, `kind`, `localShape`, `sourceIDs[]`, `knowledgeStatus`, `operatingCase?` | Kind: physical/insulation/access/removal/operation; not a material solid |

`kind` includes equipment, valve, fitting, pipe, instrument, support and structure. `qualification` is illustrative, sourced or qualified; promotion requires the component review process. Runtime Port records are instantiated from templates but retain IDs across compatible parameter edits. Removed ports require connection resolution.

## Logical connectivity and physical piping

| Entity | Required fields | Invariants |
| --- | --- | --- |
| LogicalConnection | `fromPortID`, `toPortID`, `serviceID`, `flowDirection`, `connectionStatus` | Endpoints exist; intentional open ends explicitly recorded |
| Line | `tag`, `serviceID`, `logicalConnectionIDs[]`, `specificationID?`, `designConditions`, `insulationSpecID?` | A logical line may have zero or multiple physical routes |
| PipingSpecification | `name`, `revision`, `sizeSystem`, `permittedMaterials`, `schedules`, `endRules`, `fittingDefinitionIDs[]`, `basisSourceIDs[]` | Immutable published revision; missing values block qualification |
| Route | `lineID`, `startPortID`, `endPortID`, `waypoints[]`, `segmentIDs[]`, `fittingInstanceIDs[]`, `routeConstraints`, `realizedConnectionIDs[]` | Connectivity and geometry checked separately; no unrecorded gaps |
| RouteSegment | `routeID`, `startPoint`, `endPoint`, `OD`, `schedule`, `material`, `slopeRequirement?`, `measuredCenterlineLength` | Nonzero length; finite; required slope checked against datum |
| Spool | `tag`, `routeID`, `memberIDs[]`, `endPortIDs[]`, `cutLength`, `centerlineLength`, `fabricationStatus` | Cut length uses fitting/end allowances; never substitute route length silently |
| Joint | `portAID`, `portBID`, `type`, `weldID?`, `allowance`, `inspectionRequirement` | Explicit allowed pair; coordinate tolerance and orientation checked |
| Support | `instanceID`, `supportedMemberIDs[]`, `attachmentIDs[]`, `loadCases[]`, `adequacyStatus`, `reviewReferenceIDs[]` | Adequacy is unknown until reviewed; proximity is insufficient |
| Attachment | `supportID`, `targetID?`, `type`, `location`, `detailReferenceIDs[]` | Unmodeled building interface stays unresolved |

Simple R2 routing supports orthogonal segments, elbows, tees and reducers from pinned definitions. Branches use actual fitting ports. Insulation thickness, jacket and fitting envelopes belong to an `InsulationSpecification` with revision and sources. Thermal movement, complex slopes and automated optimization remain deferred until specified and tested.

## Representations, quantities and governance

| Entity | Required fields | Purpose |
| --- | --- | --- |
| DrawingSheet | `number`, `title`, `revisionID`, `templateRevision`, `scale`, `issuePurpose` | Sheet metadata and deterministic output |
| Representation | `sheetID?`, `entityID`, `kind`, `placement2D?`, `style`, `sourceEntityVersion` | Links symbol, footprint or view to the same engineering ID |
| DiagramLink | `logicalConnectionID`, `sheetID`, `polyline2D`, `offPageReference?` | Diagram path is not a physical route |
| QuantityItem | `entityIDs[]`, `kind`, `value`, `unit`, `method`, `methodVersion`, `classification`, `sourceRevisionID` | Classification: measured/allowance/extracted; verification separate |
| ValidationFinding | `ruleID`, `ruleVersion`, `entityIDs[]`, `severity`, `result`, `message`, `evidenceIDs[]`, `disposition?` | Results: pass/fail/unknown/notApplicable; no data is not a pass |
| ChangeSet | `baseRevisionID`, `commands[]`, `actorID`, `reason`, `expectedEntityVersions`, `validationRunID` | Atomic, optimistic concurrency checked |
| Revision | `parentID?`, `snapshotHash`, `status`, `purpose`, `changeSetIDs[]` | Immutable once created; approvals append records |
| ReviewDecision | `revisionID`, `scope`, `actorID`, `decision`, `timestamp`, `comment` | Approval applies only to explicit scope/purpose |
| DerivedArtifact | `revisionID`, `inputHash`, `toolchainVersions`, `templateRevision`, `path`, `sha256`, `state` | State queued/building/current/stale/failed; outputs reproducible |
| IssuePackage | `revisionID`, `artifactIDs[]`, `manifestHash`, `purpose`, `issuedBy`, `issuedAt`, `openFindingIDs[]` | No mixed-revision outputs |

## Integrity and behavior rules

- Editing a tag does not recreate an instance. Inserting a valve does not renumber unrelated IDs.
- Deleting a connected object requires explicit disconnect/reconnect commands in the same transaction; restrict deletes that leave dangling references. Preserve history using tombstones.
- Canonical records commit independently of disposable geometry, but issued packages require successful generation and policy checks for one immutable revision.
- A failed build keeps the last valid artifact visible with its revision and a stale indicator; it must not appear current.
- Changing a parameter invalidates affected placements, routes, quantities and drawings through explicit dependency tracking. Catalog updates are opt-in migrations with a preview.
- Tolerances are named project settings: geometric overlap volume, connection distance and angular alignment. Do not reuse display mesh tolerances for engineering acceptance.
- AI cannot submit arbitrary SQL or overwrite an approved snapshot. It submits validated commands through the same boundary as direct editing.

## Minimal shared-identity fixture

Create instance `A` and ports `A.in`/`A.out`; show `A` as a 3D body, footprint, P&ID symbol and schedule row. Retag `A`; every representation resolves the new tag while retaining its UUID. Insert instance `B`, split a logical connection and require an explicit physical reroute. The diagram must show the new topology even while the physical route is marked stale. This is the R1 identity gate.
