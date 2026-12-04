# Repository evidence and reuse map

Inspected 2026-12-04. Original repository-review scope was read-only source research without production records or customer drawings. Expanded source/drawing review has its own [coverage register](11-expanded-source-coverage.md). Tests in the original R01-R18 pass were inspected for coverage intent; the expanded Bidwright review later executed 114 targeted pure/mock-domain tests successfully. Local dirty/uncommitted state limits reproducibility; remote branches can differ from local HEAD. No code was copied. Private findings are intentionally summarized; unavailable public links do not imply nonexistent evidence.

## Selection method

Account metadata inventory: 450 repositories; 126 candidates from CAD/refrigeration/ammonia/P&ID/isometric/safety/estimating name and description terms. Deep-select actual schema-bearing owned projects plus relevant geometry/interchange references. Multiple worktrees are not separate product evidence. Generic chat apps, ML model forks without domain contracts, redundant digitization experiments and production customer forks were not deeply inspected. This is not a claim that every repository was audited.

## R01: refrigeration engineering workspace

Local working-tree snapshot, **no committed HEAD**, all source untracked at inspection; installed guidance package 0.2.5 also read. Evidence locations: `src/shared/types.ts:9-62`, `src/shared/cad-library.ts:5-157`, `src/server/store.ts:296-355,419-551,554-690`, `tests/storage.test.ts`, `tests/cad-library.test.ts` and engineering-scope guidance.

Implemented: stable record IDs, geometry definitions/occurrences, hashes, independent identity/applicability states, optimistic updates, transitive stale/review invalidation and evidence-gated closure/commissioning. Many record bodies remain generic JSON. Exact geometry-occurrence validation and revision-pinned dependencies are stronger requirements than the inspected implementation currently enforces. Controls/intake semantics partly exist as guidance, not typed subsystems. Reuse behavior contracts; do not call this a released or qualified engineering engine.

## R02: IPD-Studio

Local HEAD `35b78f035f92aaea368fd9bef0cfd827576eca6c`, clean. `src/model/types.ts:60-116,174-258,316-353`, `src/model/registry.ts:32-61`, `src/export/dexpi.ts:17-42`.

Implemented: drawing nodes/ports, loose endpoints, engineering registry separate from shapes and frozen issued snapshots. Tags are not sufficient canonical identity. DEXPI output explicitly states it is a projection without target-schema validation. Adapt drawing records and issue snapshots; do not claim interchange conformance.

## R03: ammonia layout application

Local HEAD `cd65e37cab3d8d1916a00d69d3a72c22246645ea`, clean. `app/src/lib/system/types.ts:12-18,147-148,185-225`, `app/src/lib/model/types.ts:171-201`, `app/src/lib/engineering/pipeSpec.ts:3-6,52-67`.

Implemented: persistent entities/allocations, authored overrides, source page/frame mapping, feed/defrost/circuit vocabulary. Embedded pipe schedule is explicitly an example, not an owner/code specification. Reuse the domain vocabulary and override boundary; require unit metadata and independent specification qualification.

## R04: P&ID reviewer

Local HEAD `606fc7ba3eff061cbe6542be52c72d0de963f22c`, untracked local tooling directories. `pid_review/models.py:50-169,197-209`; SQL migrations inspected; review/correction test execution was not established in this targeted inspection.

Implemented: hashed documents/pages, model runs/checkpoints, detection observations and immutable correction/review history. This is review-dataset infrastructure, not a plant connectivity model. Reuse evidence ledger concepts and keep model confidence separate from engineering acceptance.

## R05: NH3Manifold

Remote HEAD `09bf007287de9257e71e2372b85676ef9afa734d`; private, no license detected by GitHub. `NH3Manifold/PID/ExtractedElement.swift:5-68`, `Provenance.swift:4-12`, `SidecarSnapshot.swift:5-60`, `PipeTag.swift:5-29`.

Implemented: UUID observations, source PDF hash/pages, bounding regions, raw/edited text, analyzer runs and review state. Current sidecar version is 3 despite legacy naming. Reuse a versioned observation adapter; last-editor provenance is not full scientific lineage and accepted extraction is not installed identity.

## R06: Spoolyard

Public pinned HEAD [`5952def2deb12dea733c66eb1809a7c76ee7f57f`](https://github.com/dsmithnh3/spoolyard/tree/5952def2deb12dea733c66eb1809a7c76ee7f57f). Sources: [catalog/specification/physical node contract](https://github.com/dsmithnh3/spoolyard/blob/5952def2deb12dea733c66eb1809a7c76ee7f57f/src/core/model.ts), [PCF adapter and loss boundary](https://github.com/dsmithnh3/spoolyard/blob/5952def2deb12dea733c66eb1809a7c76ee7f57f/src/core/pcf.ts).

Implemented source distinguishes mm plant geometry from drafting offsets, fitting takeouts, dimensional provenance, specification revisions, joint gaps and stock lengths. PCF adapter documents UCI, sidecar preservation and fields lost in exchange. Useful fabrication/adapter concepts; no independent runtime or ISOGEN conformance test was performed. Embedded defaults still need project qualification.

## R07: NH3 takeoff application

Remote HEAD `662f77e6b7c9191f4e461f1800fe3c8b77aea252`; private upstream-derived AGPL application. `web/src/lib/pidAssets.ts:1-180`, `mcp/test/assetRegister.test.ts`, domain guidance.

Implemented: grouped line-label occurrences and ambiguous/unlinked/linked off-sheet associations with candidate reasons. These are not unique physical lines or traced process connections. Pressure is not inferred. Reuse the uncertainty distinctions through independent contracts; direct code reuse requires license review.

## R08: FrostByte

Remote HEAD `0053bd560041121d6a3583105f6a3a77028b323e`; private, no license detected. `src/frostbyte/types.py:9-81`, `thermo.py:21-41`, `piping.py:21-80`.

Useful thermodynamic, load and pressure-drop result vocabulary. Hard-coded atmosphere, approximate one-schedule dimensions and fixed fluid properties are unsuitable as canonical engineering defaults. Treat solver integration as a future qualified method with full input/property provenance, not a ready sizing engine.

## R09: estimating platform

Local `bidwright-original` checkout HEAD `d6ba38833ee09dd007cee3c33e7ce33a3bb8d96c`, untracked local tooling; remote default HEAD observed separately as `462615173eb7eb41968b27a3238d3c5cb68f09dd`. Local source is the inspected contract, not proof of current remote API equivalence. `apps/web/lib/api.ts:5923-6077`, `apps/api/src/services/revision-diff-service.ts:19-99,121-264`.

Implemented source includes model external IDs, dimensional quantities/method/confidence, takeoff links, authored/detected/inferred groups and revision impact separating quantity and specification changes. No universal CAD Studio exchange endpoint was verified. Keep canonical entity IDs and quantity methods; implement an explicit adapter after checking then-current API contracts. Pricing/labor remain receiver-owned.

## R10-R14: complementary local tools

| ID / workspace | Local snapshot and state | Evidence and bounded use |
| --- | --- | --- |
| R10 text-to-cad | `6ea07d578373c1bab39b3de966fc715e70599303`; untracked vector assets | `packages/cad/README.md:134-158`: XCAF/XBF prototypes/instances/units and namespace-based document IDs; bind to independent engineering UUIDs |
| R11 OpenIso | `379ec24ca58cc40a54796cede156272d5aa973b4`; untracked lockfile | `openiso/model/geometry.py:14-150`, `model/skey.py`, roadmap schema: symbol anchors/serialization; not physical nozzles or verified whole-plant PCF interchange |
| R12 pid-guidance-aws-local | `4a1371b88c6455065a0915dc3835e793b7d73d13`; clean | Graph-generator models/converter: observation primitives and XML projection; generated confidence defaults/enumerated nozzles cannot become engineering certainty |
| R13 pid-to-pnid | Not a Git repository at inspected root | `tools/convert.py:173-188,311+`: symbol-to-sheet transforms and inferred rotation; keep observations and inference separate |
| R14 diagram-design | `7f93786876564e3c2f6bc0978d2ae98ae684761a`; clean | Diagram templates/examples useful for communication; no canonical plant schema found in targeted discovery |

## R15-R18: bounded secondary inspection

| ID / source | Snapshot | Reuse decision |
| --- | --- | --- |
| R15 Industrial-Refrigeration-App | Remote `0fe9e983c4a8889d9d754ea631702052974126b4`; private | Core Data v2 Equipment and PID models supply legacy field vocabulary; free-text engineering values and silent malformed-JSON defaults are migration hazards |
| R16 v0-industrial-refrigeration-platform | Remote `53539aa8b0d11d4eedf9333e5cee96f4967bd8d3`; private | Sample-data UI/API, not demonstrated persistent engineering model |
| R17 ammonia-pro-estimator | Remote `9f3de1ef90a8ec97b662368c8a2b38ac123aa12b`; private, GitHub detects MIT | Prisma project/material/cost records; downstream commercial concepts, not refrigeration topology |
| R18 Openpid | Public [`3308306fa471ccfe53163c512a03aa5937c4fbae`](https://github.com/dsmithnh3/openpid/blob/3308306fa471ccfe53163c512a03aa5937c4fbae/src/engine/types.ts) | Typed facade supports ambiguous/company-specific tag decoding; full studio implementation not audited; no claim that editing features are absent |

## Reuse and verification limits

No dependency, source-code port or manufacturer asset import follows automatically from this map. Check per-file/upstream licenses and project permissions before implementation. Test presence is evidence of intended coverage only. Exact local SHAs do not cover untracked files; the uncommitted refrigeration workspace needs an owner-approved reproducible baseline before implementation reuse.

## Expanded current-main correction

The original R01-R18 sections retain their original snapshot scope. The [expanded register](11-expanded-source-coverage.md) records the current-main Bidwright review, both CircuitPro variants and six additional contract-bearing codebases. Total targeted contexts are now 26, without counting the Bidwright revisit twice.

R09's generic BIM/quantity observations are incomplete as a description of Bidwright original: current main also implements persisted drawing observations/attributes/relations and graph-plan/write consumers. Geometry-derived observation identity must remain separate from physical UUIDs, while receiver model rows can be recreated during ingestion. Attribute truth, existence and review are separate. Schematic relation length is not physical pipe length. The targeted pure/mock-domain suites passed 114 tests; no database integration or full application CI was run.

CircuitPro-main contains substantial P&ID persistence, read-through entity projections, topology grouping, optional scale-aware lengths and approximate ammonia calculations. Equipment/header/OPC/free endpoints still need physical-nozzle resolution. Partial rollups and pressure/phase defaults need explicit migration treatment. CircuitPro_NH3 remains an electrical PCB baseline in the inspected main. Neither name nor shared ancestry makes electrical pins qualified refrigerant ports.

The additional scene SDK implements real typed physical ports and a water-only hydraulic solver; the digitizer implements independent exchange-validator orchestration. Therefore claims that none of the sources has simulation, physical ports or validator machinery would be incorrect. The unresolved gap is the unified reviewed ammonia authority across identity, evidence, physical interfaces, revisions and issue workflows.
