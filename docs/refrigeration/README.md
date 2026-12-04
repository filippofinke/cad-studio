# Industrial Refrigeration Studio blueprint

Status: proposed product specification, grounded in a working conceptual prototype. Updated: 2026-12-04. These documents describe intended behavior unless explicitly identified as verified. They do not announce implemented releases or approve an engineering design.

## Read in this order

| Document | Responsibility |
| --- | --- |
| [Concept and capabilities](01-concept-and-capabilities.md) | Product boundary, users, capabilities and investment decisions |
| [Valve station proof of concept](02-valve-station-proof-of-concept.md) | Evidence, limitations, drawing review and concrete gaps |
| [Engineering data model](03-engineering-data-model.md) | Researched v3 domain contract: entities, fields, relationships and invariants |
| [Reusable component system](04-reusable-component-system.md) | Catalog definitions, instances, ports, envelopes and qualification |
| [Editing and engineering workflows](05-editing-and-engineering-workflows.md) | Commands, validation, review, issue and recovery behavior |
| [Roadmap and release gates](06-roadmap-and-release-gates.md) | Working proofs first, vertical slice and measurable release criteria |
| [Research synthesis](07-research-synthesis.md) | Findings, revised decisions, reuse strategy and unresolved inputs |
| [Repository evidence](08-repository-evidence.md) | Original 18-context review, expanded current-main findings and reuse limits |
| [Primary-source register](09-primary-source-register.md) | 30 official/OEM/open-specification source groups and limitations |
| [Model implementation and validation](10-model-implementation-and-validation.md) | Acceptance scenarios and migration gates |
| [Expanded source coverage](11-expanded-source-coverage.md) | All 17 supplied collections, current mains, actual scope and exclusions |
| [Source integration and model deltas](12-source-integration-and-model-deltas.md) | Evidence crosswalk, imports, quantity completeness and investment order |
| [Focused check results](13-focused-check-results.md) | Drawing/sidecar, station workflow and component-family findings |
| [Completion and independent review](14-review-and-completion-audit.md) | Requested-deliverable crosswalk, review outcomes and publication boundary |
| [FlowLine investigation](15-flowline-investigation.md) | Verified starter tests, concrete editing/export defects and isometric integration lessons |
| [Codebase foundation evaluation](16-codebase-foundation-evaluation.md) | Four host options, 20 Zenit packages, verified builds/tests and staged decision |

## Decision summary

Retain the current native application host for the next R1 slice; put engineering authority in independent packages and reuse agent/geometry/viewer/drawing infrastructure through adapters. The [codebase evaluation](16-codebase-foundation-evaluation.md) records why a whole-app migration or blank rewrite is not presently recommended. Invest primarily in engineering records, reusable components, editing tools and engineering workflows. Generated Python and meshes become derived artifacts rather than the authoritative project.

Start with a reusable valve station vertical slice. Introduce a minimal P&ID representation early to prove shared identity. Expand into equipment arrangements and simple connected piping before isometrics, drawing recognition, estimating integration or engineering rules.

Initial navigation has three areas: Project, Layout and Documents. Specialized equipment templates do not require separate applications or a dozen independent editors.

## Evidence and scope

The CAD Studio baseline source review used commit `ed2ccaf44d3948f2e60339cdd018bae3e76aa44f`. The local Test Project was inspected on 2026-12-04; its geometry was independently rebuilt and checked. See the [evidence report](02-valve-station-proof-of-concept.md) for exactly what was and was not verified.

Customer files, local project artifacts and manufacturer assets are not included here. The existing upstream license remains unchanged. Additional libraries and asset redistribution require their own review; this specification authorizes no new production dependency.

## Documentation governance

The data model document owns entity terminology. The component document owns catalog qualification. The workflow document owns state transitions. The roadmap owns release gates. Changes that contradict another document must update both in the same PR.

Use `verified`, `proposed`, `unknown` and `deferred` explicitly. Unknown dimensions or ratings remain unknown; illustrative geometry must not silently become verified data. Numerical suitability percentages are not evidence of readiness.

## Research update

The v3 model proposal incorporates expanded current-main repository research, actual Drive/DEVONthink/local evidence and primary internet references. Read the research synthesis before choosing implementation scope. Most source suites were inspected only; 114 targeted Bidwright pure/mock-domain tests were executed and passed. The focused-check report distinguishes station regeneration checks from absent product capabilities. The research does not qualify solvers or regulatory compliance. No private source code, customer files or licensed standards tables are included.
