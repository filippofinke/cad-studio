# Concept and capabilities

Status: proposed. See the [documentation index](README.md) and [release gates](06-roadmap-and-release-gates.md).

## Product concept

Industrial Refrigeration Studio is a native macOS application for conceptual refrigeration arrangements, connected equipment and piping records, coordinated drawings and traceable quantities. Its initial users are refrigeration designers, estimators and engineers reviewing preliminary layouts.

A designer should be able to assemble a station from known components, change its arrangement, inspect conflicts and export a package whose geometry, component schedule and revision all agree. The application must distinguish an illustrative envelope from manufacturer-qualified equipment and distinguish a completed geometric check from an engineering approval.

The principal new product investment is dependable engineering data and direct editing. AI proposes structured changes and assists with geometry or document interpretation; it does not own approved project records.

## Capability progression

| Area | Existing evidence | Proposed increment | Release |
| --- | --- | --- | --- |
| Geometry | Parametric valve station, separate parts, STEP and meshes | Deterministic component templates driven by records | R1 |
| Drawings | Six-sheet conceptual set | Versioned templates, readable annotations, traceable schedules | R1 |
| Components | Script-local metadata and grouped counts | Persistent instances, pinned definitions and ports | R1 |
| P&ID | No intelligent editor demonstrated | Read-only symbols and logical links sharing model IDs | R1 |
| Layout | Generated station arrangement | Direct placement, snapping, transforms and access envelopes | R2 |
| Piping | Straight scripted spools | Port-to-port orthogonal routes, fittings and measured lengths | R2 |
| Validation | Validity and solid-overlap checks | Connection, parameter, access and insulation checks | R1-R2 |
| Isometrics | Assembly presentation views demonstrated; production piping isometrics absent | Route-derived drawings and spool schedules | R3 |
| Drawing recognition | Not demonstrated | Evidence-backed proposals requiring confirmation | R4 |
| Estimating | Counts only | Revisioned quantity exchange and change reconciliation | R4 |
| Engineering rules | Not demonstrated | Reviewed, versioned rules with applicability and unknowns | R5 |
| IFC and full diagram editor | Not demonstrated | Evaluate after core records are dependable | Deferred |

## Initial scope

Support a conceptual steel frame and three configurable service lines: liquid feed, hot gas and wet suction. Hand valves, strainers, solenoids, check valves and regulators start as clearly marked envelope definitions. Adopt project-specific service names and colors rather than imposing a universal legend.

Support plan, front, side, section and isometric presentation views. An isometric presentation of an assembly is distinct from the later production of piping isometrics with spool and fitting information.

Equipment layouts later include compressors, vessels, pumps, evaporators and condensers. Their first representations may be verified footprints and connection coordinates with simplified bodies. Detailed internals are unnecessary for arrangement work.

## Architecture decisions and trade-offs

- Retain the CAD Studio host for the next R1 slice, with an independent engineering core and selected Zenit package adapters; keep CircuitPro/new-host adoption behind the [foundation decision gates](16-codebase-foundation-evaluation.md). Retain SwiftUI/AppKit and RealityKit for native interaction. Keep exact geometry in the geometry worker; mesh picking alone cannot certify exact dimensions.
- Use a versioned SQLite project store as the proposed canonical persistence layer, with Codable exchange snapshots. Compared with script/JSON-only projects this adds migration work but provides transactions and referential integrity. Do not add an ORM dependency until justified and approved.
- Use Swift 6 strict concurrency. Serialize writes through a project actor; run geometry outside the UI process with explicit job cancellation, timeouts and diagnostics.
- Keep build123d for bounded solids and exports. Generate simplified display meshes for large arrangements; benchmark before promising facility-scale performance.
- Keep ports and topology separate from shapes. A STEP file is geometric interchange, not a complete engineering database.
- Add libraries only when required by a release. DXF, IFC, graph libraries, thermodynamic packages and local AI providers are candidates, not prerequisites.

## Product boundaries

R1 does not size refrigeration systems, select valves, calculate pressure loss, certify structures or declare regulatory compliance. Later calculations must state method, applicability, inputs, evidence and reviewer disposition.

Maintenance access, insulation and support adequacy are explicit design records. A collision-free model cannot imply these have passed. See the [component system](04-reusable-component-system.md).

## Success at the product level

A user can reopen a project, edit a component, preserve its identity, see affected views become stale, regenerate them and issue a coherent conceptual package. Every quantity traces to records and every unresolved assumption stays visible. Recovery from an invalid edit or failed geometry job preserves the last valid project.
