# Primary-source register

Retrieved/opened 2026-12-04 unless noted. These are 30 source groups, sometimes containing related pages. Each entry separates observed scope from proposed software implications. Public metadata is not licensed clause access, and a retrieved document is not necessarily the latest applicable document. The [data model](03-engineering-data-model.md) is an independent proposed contract.

## Government and process lifecycle

### E01 — OSHA process safety management

[29 CFR 1910.119](https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.119), particularly (d), (f), (i), (j), (l) and process-hazard-analysis provisions.

For covered processes, the text addresses process safety information, operating phases, pre-startup review, asset integrity and change management. Model process boundaries, limits/consequences, design evidence, inspections, deficiencies, change authorization and startup prerequisites. Coverage and project applicability require assessment; a record's existence does not satisfy an obligation.

### E02 — EPA RMP overview

[RMP Rule Overview](https://www.epa.gov/rmp/risk-management-program-rmp-rule-overview).

Coverage depends on a regulated substance exceeding a threshold in a process, with other obligations and state requirements separately relevant. Model rule version, boundary, inventory basis, decision/rationale and review. An ammonia tag or equipment count is insufficient.

### E03 — EPA regulated substances

[Regulated substances list](https://www.epa.gov/rmp/list-regulated-substances-under-risk-management-program).

The list identifies anhydrous ammonia, CAS 7664-41-7, at 10,000 lb; ammonia solutions at concentration 20% or greater are separately listed at 20,000 lb. Preserve substance/concentration, quantity basis, units and comparator. These values are reference evidence, not a completed coverage determination or a global application default.

### E04 — EPA submission/update triggers

[When RMPs must be submitted, updated and corrected](https://www.epa.gov/rmp/when-must-rmps-be-submitted-updated-and-corrected).

The FAQ relates coverage/update timing to process quantities and changes. Preserve assessment effective dates and change-triggered reassessment. Verify the applicable current rule and project facts; the FAQ is not the whole regulation.

## IIAR publication identity and applicability

### E05 — IIAR standards roles

[IIAR 1, 2022 public document](https://www.iiar.org/common/Uploaded%20files/iiar_docs/iiar%20standards/Standard%201/IIAR%201%202022%20English_full.pdf).

The suite summary distinguishes terminology, design, valves, installation, startup, inspection/testing/maintenance, operating procedures, decommissioning and existing-system safety. Model lifecycle scope and standard references. The suite summary does not establish all current editions, jurisdiction adoption or clause-level requirements.

### E06 — IIAR addenda and errata

[Publication addenda/errata](https://www.iiar.org/IIAR/IIAR/Technology_and_Standards/IIAR-Publications-Addenda---Errata.aspx).

Observed listings include IIAR 6-2025 corrections dated 2026-02-09, IIAR 9-2020 Addendum A 2024 with 2025 errata, and IIAR 2-2021 corrections dated 2024-07-25. Store edition/addenda/errata and retrieval date; do not label IIAR 6-2019 unconditionally current. Publication existence does not establish adoption or retroactivity.

### E07 — IIAR interpretations

[Standards interpretations](https://www.iiar.org/IIAR/Technology_and_Standards/ANSI_IIAR_Standards_Interpretations.aspx).

The index organizes interpretations by standard/topic. Model interpretation references and reviewed applicability. An index question is not its answer; read the actual interpretation before implementing a rule.

## OEM valves, operating cases and configuration

### E08 — Danfoss ICF station configuration

[ICF data sheet, document revision 2019.11](https://assets.danfoss.com/documents/latest/41902/AI251686497769en-US1101.pdf).

Housing, module arrangement, application and connection choices affect identity/dimensions; ordering needs more than a family name. Separate family, orderable variant, slot configuration, pipe interfaces and installed identity. Maximum physical dimensions are not automatically maintenance clearances. URL path `latest` does not prove the retrieved revision is newest.

### E09 — Danfoss ICF conditional capacity

[ICF 15/20/25 capacities, revision 2017.01](https://assets.danfoss.com/documents/latest/150287/AI184486432234en-US0301.pdf).

Application tables depend on refrigerant, operating conditions, differential pressure and configuration. Model selected performance with full conditions and validity scope. Historical example capacities, openings and circulation assumptions must not become universal sizing defaults.

### E10 — Danfoss ICS pilot-operated valve

[ICS data sheet, revision 2023.09](https://assets.danfoss.com/documents/latest/317284/AI241186442033en-001402.pdf).

Body/function module/top cover and pilot configuration are distinct. Pilot arrangements include series and parallel paths, and installed pilots can limit assembly pressure applicability. Model internal interfaces, configuration and member-dependent effective limits separately from external pipes. A CAD port graph alone does not establish hydraulic behavior.

### E11 — Danfoss SVA variants

[SVA-S/SVA-L data sheet, revision 2024.08](https://assets.danfoss.com/documents/latest/423546/AI377236007167en-000502.pdf).

Arrangement, size, material, dimensions, mass and directional operating differential vary by configuration. Model these as sourced variant properties. Pressure class alone does not establish operation against differential pressure or installed suitability.

### E12 — Danfoss ammonia/CO2 application handbook

[Application handbook, revision 2025.01](https://assets.danfoss.com/documents/latest/470491/AB137786416217en-000801.pdf).

Ammonia application examples distinguish multiple service lines and state changes through defrost and recovery. Model scoped modes, sequences, valve/fan actions, transition guards and case simultaneity. NH3 and CO2 examples must remain distinct; example setpoints, timers and arrangements are not project-approved values.

## OEM equipment layouts, selections and certificates

### E13 — BAC arrangement-dependent airflow

[Layout guidelines, revision 202602](https://baltimoreaircoil.com/download_api_endpoint/6692/J74_PAHBvi_LayoutGuidelines_202602.pdf).

Model/arrangement, obstructions and intake/discharge geometry affect airflow guidance. Model independent airflow envelopes and reviewed layout assessments. No universal clearance value follows.

### E14 — BAC airflow versus maintenance

[PT2/PFi/PCC layout guidelines, revision 20230719](https://baltimoreaircoil.com/download_api_endpoint/5890/J96_PAHBvi_LayoutGuidelinesPseries_20230719.pdf).

Model-specific intake guidance and maintenance access are separate. Preserve target faces, configuration conditions, requirement purpose and source. Do not reuse one distance for every equipment family or clearance type.

### E15 — BAC condenser performance context

[Evaporative condenser engineering manual, revision 20150914](https://baltimoreaircoil.com/download_api_endpoint/1186/j208_tr_ecengineeringmanual_20150914.pdf).

Air recirculation and design conditions affect performance and layout evaluation. Model heat-rejection case, ambient wet bulb and selection/report basis. Historical literature supports the conditional-performance distinction, not a current product selection or universal derating formula.

### E16 — BAC piping manual announcement

[Official manual announcement](https://baltimoreaircoil.com/news/published-media/new-evaporative-condenser-piping-manual-support-reliable-efficient).

The announcement identifies condenser piping balance and hydrostatic-overpressure protection as manual topics. It motivates explicit circuit/branch/protected-volume records. The announcement is not the manual and supports no dimensional, sizing or protection rule.

### E17 — FRICK selection and geometry limitations

[SPC design limitations/mechanical characteristics, document revision 2021-02](https://docs.johnsoncontrols.com/industrialrefrigeration/r/FRICK/en-US/High-Pressure-Rotary-Screw-Compressors-SPC/2021-02/2021-02/Design-limitations-and-mechanical-characteristics).

The manufacturer directs operating-envelope assessment through its selection tool and qualifies reference dimensional/performance information. Store OEM selection artifact, tool version, input case and output revision. Approximate catalog data is not an order-certified connection/support basis.

### E18 — Hansen relief certificates

[Certificate portal](https://certs.hantech.com/).

The portal provides date-dependent certificate access and states a five-year online retention limitation. Preserve downloaded certificate hashes, retrieval and asset identity. It does not establish relief sizing, set pressure, replacement interval or project acceptability.

### E30 — EVAPCO layout and maintenance distinction

[Equipment Layout Manual, 2023](https://www.evapco.com/sites/evapco.com/files/2023-12/Equipment%20Layout%20Manual%202023.pdf), introduction and maintenance/unit-piping sections.

The manual distinguishes equipment-layout/recirculation concerns from maintenance and piping space. Model these as independent conditions and envelopes with exact product applicability. Do not generalize example performance reductions or clearances into universal constants.

## Data exchange, units and geometry

### E19 — IFC port semantics

[IFC 4.3.2.0 distribution ports](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/IfcDistributionPort.htm) and [port connection relationship](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/IfcRelConnectsPorts.htm).

Ports represent substance, power or communication interfaces with placement/direction/system semantics; connections are explicit relationships and reject self-reference. Model typed interfaces and stable mappings. IFC does not supply the proposed full ammonia operating/safety model or make imports automatically lossless.

### E20 — CoolProp state and reproducibility

[High-level API](https://coolprop.org/coolprop/HighLevelAPI.html) and [Ammonia fluid page](https://coolprop.org/fluid_properties/fluids/Ammonia.html), docs observed as 8.1.0.

The API distinguishes phase/saturation inputs and relative enthalpy/entropy references. Pin fluid, backend/version, input pair, phase handling and reference state for calculation runs. The documentation is not solver qualification for a plant and must not become the authority for safety classification or pressure design.

### E21 — NIST quantities and conversions

[SP 811 conversion factors by quantity kind](https://www.nist.gov/pml/special-publication-811/nist-guide-si-appendix-b-conversion-factors/nist-guide-si-appendix-b9).

Absolute temperature and temperature interval conversions differ. Model quantity kind with units and preserve source values. Unit conversion does not establish the engineering meaning of a power, pressure or ratio.

### E22 — QUDT quantity semantics

[QUDT overview](https://www.qudt.org/pages/QUDToverviewPage.html).

The ontology distinguishes quantity, quantity kind, unit and value. Use explicit semantic types and optional versioned vocabulary mappings. Full RDF/SHACL infrastructure is not required to implement this local application contract.

### E23 — build123d interchange

[Import/export guide](https://build123d.readthedocs.io/en/latest/how_to/import_export.html), retrieved development documentation; pin the actual installed runtime separately.

The guide distinguishes exact geometry, meshes, labels, assembly trees and unit handling by format. Keep canonical records independent of export files and test round trips. STL does not supply engineering identity/units; STEP labels do not replace a database.

### E27 — DEXPI current specification

[Specification catalog](https://dexpi.org/specifications/) and [2.0.1 specification](https://dexpi.org/specification/2.0.1/html/), released 2026-09-30.

The publisher recommends 2.0.1 in place of 2.0. Version 2 combines plant and process models with DEXPI XML; older Proteus-based projections need explicit adapters. Pin target schema and ID maps, validate outputs and report losses. The specification is CC BY 4.0; copying/adaptation needs attribution. No application conformance was tested here.

### E29 — CFIHOS lifecycle handover context

[IOGP JIP36 overview](https://www.iogp.org/workstreams/joint-industry-programmes/).

CFIHOS addresses structured equipment/engineering information handover across asset life. Consider later classification/handover mappings. Only the overview was inspected; no detailed CFIHOS field-level conformance mapping is claimed.

## Other standards: metadata only

### E24 — ASME B31.5

[B31.5 product scope, listing 2022](https://www.asme.org/codes-standards/find-codes-standards/b31-5-refrigeration-piping-heat-transfer-components).

Public scope covers refrigeration piping/heat-transfer components and identifies boundaries/exclusions including equipment. Model applicable code/specification separately for piping and equipment. The full normative text was not used; allowable stresses, joint rules or support spacing were not extracted. The older unprefixed URL returned 404 and was replaced by this verified publisher URL.

### E25 — ASME pressure vessels

[BPVC VIII Division 1 product scope, listing 2025](https://www.asme.org/codes-standards/find-codes-standards/bpvc-viii-1-bpvc-section-viii-rules-construction-pressure-vessels-division-1).

Public scope distinguishes vessel construction/design/inspection/certification. Retain vessel design/nameplate/data-report evidence as separate from pipe specifications. No vessel-design equations or project applicability were qualified.

### E26 — ASHRAE refrigerant reference boundary

[Refrigerant designation publisher page](https://www.ashrae.org/technical-resources/standards-and-guidelines/ashrae-refrigerant-designations).

Treat designation/safety-classification authority as a separately reviewed reference, rather than trusting incidental library metadata. No normative classification table, safety limit or rule is reproduced here. Publisher AI-use restrictions are visible; licensed material and derivative rule/symbol use need permission review before implementation.

### E28 — ISA instrumentation reference boundary

[ISA5.1 committee/publication page](https://www.isa.org/standards-and-publications/isa-standards/isa-standards-committees/isa5-1).

Publisher metadata identifies the 2024 instrumentation/control identification publication. Keep project-specific tag interpretation and symbol-library rights explicit. No normative symbol table or decoder is reproduced; publisher AI-use restrictions require permission review before licensed content enters tooling.

## Remaining research and access limits

This set supports data distinctions, not numeric engineering defaults. Obtain applicable licensed clauses and exact OEM/project evidence before implementing sizing, safety settings, support acceptance, fabrication rules or compliance checks. Preserve edition/addenda/errata, clause/page, jurisdiction, rights and reviewer. Failed or inaccessible source retrieval must remain a failed source record rather than a usable asset.
