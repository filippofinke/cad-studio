# Model implementation and validation plan

Status: proposed build sequence derived from research; the scenarios below are future acceptance requirements, not passing application tests. The [domain contract](03-engineering-data-model.md) owns entity names; [release gates](06-roadmap-and-release-gates.md) own product sequencing.

## Implementation boundaries

Build the smallest complete workflow that exercises the core model. Persist source facts and IDs before adding broad equipment detail. Keep domain records independent of SwiftUI views, geometry worker payloads, exchange DTOs and estimate APIs. Use Swift 6 strict concurrency and a single transactional project-write boundary; external geometry/AI jobs return proposals or derived artifacts.

No new production dependency is authorized by this research. SQLite is the proposed persistence technology, build123d remains the initial geometry adapter, and interoperability/solver libraries require separate selection and validation.

## Buildable slices and deliverables

| Slice | Deliverable | Inputs / outputs | Acceptance before expansion |
| --- | --- | --- | --- |
| A: records and evidence | Versioned IDs, typed Facts/quantities, documents/claims, snapshot resolution and storage | Typed commands → transaction/event + immutable snapshot | C01-C06, C18, C38-C39, C50 |
| B: component vertical slice | Definitions/variants, instances/ports, baseline phase/mode, straight PipePiece and joints | Validated snapshot → geometry occurrence mapping + schedule | C07-C10, C13, C44 |
| C: identity across views | Minimal P&ID, 3D, footprint and schedule linked by ID | Canonical references → representation records/artifacts | C01, C11-C12 |
| D: coherent conceptual issue | Dependency invalidation, worker recovery and frozen package | Revision → validated staged output manifest | C14-C17 |
| E: equipment and routed piping | Typed equipment property groups, branches/fittings, envelopes/support evidence, scenario resolution | Equipment ports + reviewed spec → routes, pieces and findings | C19-C23, C37, C40 |
| F: downstream capabilities | Isometrics, observation adapters, estimate deltas and qualified calculations | Dependable records → separately validated projections | C24-C36, C41-C43, C45-C54 |

A-D together deliver R1; E delivers R2. F follows only after underlying record gates are dependable. This is not an instruction to implement every later-stage table before R1.

## Canonical synthetic R1 fixture

Use a redistributable synthetic version of the successful three-line station. Retain the baseline count of 40 modeled instances: one frame, 18 individual straight pipe pieces, 15 valve/strainer components and six stanchions. Frame member takeoff is explicitly excluded while the frame remains one illustrative body. Model each service group as a non-counted logical group/assembly container so grouping does not add duplicate physical quantities.

All dimensions remain illustrative. Set up explicit baseline installation/operating configurations, pinned definitions, a draft owner piping specification with unknown material/rating fields and individual physical end ports. Unknown full specification compatibility remains unknown even when spatial dimensions match.

Save an equipment/component schedule and a separate PipePiece length schedule. Each has stable row IDs and source revision. A Spool groups fabricated pieces/components and boundaries; its cut-length report lists member pieces rather than one ambiguous scalar.

## Acceptance and negative scenarios

| ID | Scenario | Required evidence/result | Basis |
| --- | --- | --- | --- |
| C01 | Retag a valve and reopen | UUID/port IDs unchanged; all views show new tag; old alias retained | R01-R03 |
| C02 | Convert absolute temperature and temperature interval | Correct distinct transformations; dimensional mismatches reject | E21-E22 |
| C03 | Convert gauge pressure without atmosphere | Unknown/rejected conversion; never hard-code sea-level pressure | R01, R08 |
| C04 | Two documents disagree on a nozzle | Both claims retained; accepted value requires scoped resolution | R04-R05 |
| C05 | Load past issue after current catalog changes | Exact pinned definitions, source hashes and values resolve offline | R01, R10 |
| C06 | Interrupt save/migration or import newer schema | Rollback or clear refusal; last committed project remains intact | Core integrity requirement |
| C07 | Insert valve into valid straight line | New instance/ports, explicit joint edits, adjacent lengths recomputed; unrelated IDs retained | Proof-of-concept gap |
| C08 | Insufficient spacing or invalid dimension | Reject or explicitly invalid draft; no silently omitted pipe | Proof-of-concept gap |
| C09 | Same OD but incompatible end standard | Incompatible or unknown; no automatic mate/adapter | E08-E11, R06 |
| C10 | Missing fitting takeout | Cut length unknown; no guessed length or zero fallback | R06 |
| C11 | Select P&ID symbol | Resolves the same entity as 3D/footprint/schedule | R02-R03 |
| C12 | P&ID connection changes before physical reroute | Logical topology updates; physical realization stale/unresolved | E19, E27 |
| C13 | Two identical OEM occurrences in one assembly | Distinct occurrence/instance IDs; correct transforms/hash links | R01, R10 |
| C14 | Geometry worker fails or old job finishes late | Last valid output visible as stale; old job cannot become current | Core job boundary |
| C15 | Source evidence revision changes | Dependent result/review becomes stale transitively; historical approval intact | R01, R04 |
| C16 | Export partially succeeds | No current issue manifest until all required outputs validate; clear diagnostics | Issue integrity requirement |
| C17 | Render six sheets | Review readability at intended print size, leaders, dimensions, tags, counts and revision consistency | Observed drawing issues |
| C18 | Null, malformed JSON, nonfinite value or duplicate external ID | Explicit error/quarantine and preserved source; no empty/zero/current-time fabrication | R05, R12, R15 |
| C19 | Tee/reducer route and equipment move | Three distinct tee ports; continuous mapped paths, revised pieces/quantities and no hidden gap | R06, E19 |
| C20 | Bare geometry clear but insulation/access intersects | Separate findings; missing required envelope gives unknown | E13-E15, E30 |
| C21 | Support contact but no load/attachment basis | Geometric observation only; adequacy remains unknown | E24-E25, R01 |
| C22 | One evaporator defrosts while another refrigerates | Scoped operating assignments coexist; mode-dependent flows resolve | E12 |
| C23 | Two selected phases create competing physical mates | Configuration rejected; two phase IDs do not excuse two simultaneous mates | Model topology invariant |
| C24 | Reimport unchanged PCF/DEXPI/IFC projection | Target schema/adapter validation plus explicit lost fields; no universal lossless claim | R02, R06, E19, E27 |
| C25 | Import repeated line-label observations | Multiple sightings do not inflate physical line/equipment count | R05, R07 |
| C26 | Reapply estimate exchange and change only specification | Idempotent items; respecification distinct from quantity delta; allowances retained | R09 |
| C27 | Calculate inventory across overlapping regions | Deduplicate region membership; distinguish maximum intended/estimated/actual and regulated-substance basis | E01-E04 |
| C28 | Missing phase/property method or safety setting | Unknown/unsupported, never successful engineering check; method/version/input case pinned when available | E10, E12, E20 |

## Expanded evidence and negative scenarios

| ID | Scenario | Required evidence/result | Basis |
| --- | --- | --- | --- |
| C29 | Reimport machine output after a manual correction | Replace only producer-owned observations; correction/review history and canonical UUID survive | S01, S11, current mains |
| C30 | Label-reading accepted; topology unreviewed | Separate decision axes; no implied asset/nozzle/connection approval | S01 |
| C31 | Proximity junction, free endpoint or ambiguous OPC | Candidate persists with frame/tolerance; accepted physical joint requires explicit ports and reviewed mapping | S01, CircuitPro |
| C32 | Zero detections or missing ground truth | Evaluation unknown/failed as applicable; never successful empty coverage | S11, S16 |
| C33 | Partial schedule with unresolved endpoints | Known subtotal plus included/unresolved/excluded counts; no complete-length claim | CircuitPro |
| C34 | Receiver deletes/recreates rows on re-ingest | Canonical IDs/mappings and manual allowances survive; stale/orphan links shown | Bidwright |
| C35 | Sparse/merged OEM row joins different configurations | Cell/header/model binding retained; mismatch quarantined, never shifted columns | S02 |
| C36 | Conditional pressure units, printed dash or blank default | Explicit raw encoding/missing reason; no zero/one/accepted default fabrication | S02, S07 |
| C37 | Nominal capacity versus actual duty, each versus total power | Rating/aggregation/heat-balance basis preserved; unknown basis blocks qualified result | S02 |
| C38 | Historical document, conflicting form name or corrected candidate | Competing claim and applicability/use restriction retained; no automatic current/OEM approval | S02-S05 |
| C39 | Mixed units or ZIP containing installer/companions | Per-context units and member hashes; no execution; missing dependencies explicit | S08 |
| C40 | Multichamber vessel and nozzle clocking | Chamber-specific paired limits and datum-aware port transforms | S05, S07 |
| C41 | Nested kit, planned weld and incomplete material certificate | Count role prevents double totals; planned/completed/accepted states remain separate | S07 |
| C42 | Available water solver or missing interchange validator | Unsupported ammonia method remains unsupported; each not-run validator reported | Additional repository review |
| C43 | Mixed-scale sheet with unscaled isometric | Measurement uses reviewed view-region transform; schematic/isometric pixels never become fabrication length | Focused visual review |
| C44 | Invalid spacing omits pieces and still exports | Command rejects or preserves invalid draft; issue gate blocks; last valid package intact | Focused dynamic failure |
| C45 | Rule proposals conflict, repeat or depend on changed inputs | Versioned applicability, ordering/conflict/termination policy; atomic reviewed commands, stale results | S17 |
| C46 | Compressor option or weight exclusion changes | Motor-excluded mass remains incomplete for installed load; oil-cooling ports/heat destination and stage-specific rating invalidate dependents | Focused OEM component review |
| C47 | Evaporator series/parallel defrost or shipping-support option | Internal passage/valve configuration, rating/certification scope and installed-support review update independently | Focused OEM component review |
| C48 | Instrument observation without exact datasheet/calibration | No invented process fitting/range/trip setting; qualification remains unknown and process/signal ports distinct | Component evidence gap |

## FlowLine-derived interaction and output scenarios

Supplementary evidence is in the [FlowLine investigation](15-flowline-investigation.md). These remain future CAD Studio acceptance requirements; the independent starter's ten supplied passing tests are a separate result.

| ID | Scenario | Required evidence/result | Basis |
| --- | --- | --- | --- |
| C49 | Reverse-axis, diagonal and riser edit through actual view transform; pan/pick after zoom | All signed directions/selected plane/depth honored; on-lattice points stable; no cumulative pan drift; projected overlap disambiguated without changing physical lengths | FlowLine math probes and gesture source |
| C50 | Switch projects before undo or inject save failure | Only selected project's command history applies; stale writes reject; failure has visible unsaved/retry state and preserved committed records | FlowLine undo/save probes |
| C51 | Same primary size with different reducer/tee/olet/flange configuration | Distinct procurement rows/definition pins and member mappings; no retroactive change from project defaults | FlowLine reducer BOM probe |
| C52 | Free sketch or unit/mode switch used for takeoff | Explicit scale/physical-unit basis; conversion changes display correctly; no suffix-only relabel or invented cut length | FlowLine unit probe |
| C53 | Export text with quotes, separators and line breaks | CSV parse-back recovers exact field values, row identities and quantities | FlowLine CSV failure |
| C54 | Fifty-row BOM, single glyph/empty drawing, remote annotations and each page/style option | Every required row visible across pages; full rendered bounds fit; header/footer reserve respected; chosen options actually applied and parity reviewed | FlowLine PDF probes and option source |

These scenarios require actual domain/storage/job/adapter tests once implemented, plus manual drawing and interaction review. A documentation linter cannot prove these behaviors.

## Migration from the original proposal

| Original construct | Researched replacement | Migration behavior |
| --- | --- | --- |
| KnowledgeValue single status | Fact value/origin/verification axes | Preserve original status as imported metadata; do not promote extracted to verified |
| ComponentDefinition with free model | Family/variant/definition plus installed identity | Create unresolved variant where order identity missing |
| Asset file link | Definition revision + occurrence + hash + frame mapping | Require explicit mapping; no nearest-shape installed-identity inference |
| One Spool cutLength | PipePiece lengths plus Spool membership | Transfer only unambiguous single-piece values; quarantine ambiguous aggregates |
| Route waypoint list | Typed nodes/segments/fittings and explicit realization | Straight routes map directly; branches need port-aware reconstruction |
| Existing/proposed/remove field | Phase membership and selected configuration | Create explicit baseline state; preserve original lifecycle label |
| Tag-based registry | UUIDs plus TagAlias and external namespace map | Deterministic import mapping, then permanent persisted UUIDs |
| Mutable approvals/input IDs | Immutable decisions and exact snapshot/version dependencies | Preserve old records as historical; do not reinterpret as current approval |

No deployed CAD Studio engineering database was found in the inspected baseline, so this is migration design for future/imported records, not a claim that a production migration has run. Preserve CAD Studio's original project scripts/output/history as source artifacts during any later import.

## Decisions to resolve with real project evidence

- Choose the first qualified manufacturer family/order configuration and obtain permitted dimensional/port/service-envelope data.
- Establish owner tag and pipe specifications, project tolerances and issue policy without copying illustrative contractor schedules.
- Agree the exact conceptual export exception workflow and reviewer roles.
- Create a committed, permission-cleared benchmark rather than depending on an uncommitted local workspace.
- Inspect current estimating receiver contracts before fixing exchange DTOs.
- Qualify target DEXPI/IFC/PCF versions and external validators before advertising support.
- Select engineering methods and licensed authority only after evidence-bearing inputs exist.

None of these choices requires broadening the first release into a full CAD/BIM replacement.
