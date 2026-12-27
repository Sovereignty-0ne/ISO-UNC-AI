# YUVA-9V REFERENCE CARD
## Design-intake summary — NOT FOR CONSTRUCTION OR OPERATION

**Document status:** PROPOSED CONCEPT · NOT BUILT · NOT TESTED · NOT CERTIFIED  
**Revision:** 1.1-draft  
**Source baseline:** YUVA-9V Rev 1.0 owner-supplied material dated 2026-02-05  
**Authoritative limitation:** [YUVA-9V assurance boundary](safety/YUVA-9V-ASSURANCE-BOUNDARY.md)

> **SAFETY NOTICE — DO NOT USE THIS CARD TO BUILD, WIRE, INSTALL, RESET, OR ENERGIZE EQUIPMENT.**
>
> This is a requirements-intake reference only. The listed parts, circuit sequence, ratings, timing, force thresholds, reset ritual, failure behavior, and performance values have not been validated. Electrical design and any future prototype require qualified engineering, a documented hazard analysis, controlled laboratory testing, and independent functional-safety review. This document is not an installation, maintenance, emergency-response, or operating procedure.

---

## SIDE A — CONCEPTUAL DESIGN REFERENCE

### Intended function

A proposed, physically independent means of removing power from a specifically defined AI-compute load following a validated safety demand. The safe state, controlled load, upstream/downstream boundaries, and interaction with UPS, cooling, networking, storage, and life-safety systems have not yet been specified or validated.

### Owner-supplied conceptual signal path

`12V supply → pulse/control stage → human-presence control → tamper input → opto-isolated stage → power switching element`

This is a conceptual block sequence only. It is **not a schematic** and does not establish that loss of any particular signal reliably opens the power path.

### Candidate components — unverified

| Candidate named in source material | Proposed role | Verification status |
|---|---|---|
| Mean Well IRM-20 series | Isolated supply | Part variant, ratings, suitability NOT VERIFIED |
| LM2596 family | DC conversion | Design suitability NOT VERIFIED |
| HCPL-817 family | Opto-isolation | Isolation and safety suitability NOT VERIFIED |
| Omron G9TA-RZ02 | Power switching | Load, fault, coordination and safety ratings NOT VERIFIED |
| 74HC14 family | Logic | Safety architecture suitability NOT VERIFIED |
| Yageo 1 MΩ resistors | Bias components | Circuit role NOT VERIFIED |
| TDK 100 nF capacitors | Bypass components | Circuit role NOT VERIFIED |
| Omron D2HW-C203M | Human-presence input | Force/motion sensing capability NOT VERIFIED |
| 3M 7380 | Tamper-evident seal | System tamper-detection behavior NOT VERIFIED |
| Soberton SM2-20064SA | Audio component | Recording/privacy/security design NOT VERIFIED |
| Grayhill 120-8440 | Key-switch candidate | Multi-person/time-sequence enforcement NOT VERIFIED |

No BOM line is a procurement recommendation. Confirm exact manufacturer datasheets, lifecycle status, ratings, approved substitutions, and safety suitability before any design decision.

### Failure behavior

The Rev 1.0 statement “all failures → power off” and the assertion “software attack — no path exists” are **unproven design claims**. Fail-safe behavior must be defined per fault, operating mode, load, and safety function, then demonstrated through documented fault analysis and independent tests.

---

## SIDE B — OPERATIONAL GOVERNANCE REFERENCE

### Metrics and integrity level

The source card reports:

- Hardware unsafe failure rate: `1.3×10⁻⁸/hour`
- Human unsafe failure rate: `3.6×10⁻⁶/hour`
- Combined MTBF: approximately `31,600 hours`
- Estimated SIL 2

**Status for every value above: UNVERIFIED.** No traceable reliability dataset, FMEDA, fault tree, common-cause analysis, demand model, diagnostic-coverage calculation, proof-test interval, systematic-capability evidence, or independent IEC 61508 assessment is present in the reviewed repository materials. Do not publish these as achieved or estimated safety performance without a reproducible safety case.

### Reset and re-energization

The Rev 1.0 material proposes three custodians, time-separated key actions, force-and-motion presence detection, tamper-seal destruction, a dark period, voice recording, and a physical tag.

These are **proposed requirements only**. Mechanical enforcement, independence, anti-collusion properties, accessibility, coercion resistance, evidence retention, and safe restart conditions are NOT TESTED. No reset or restart procedure is authorized by this card. Any future re-energization process must be defined by the approved safety case and site-specific operating authority.

### Emergency response boundary

- Use the facility's approved emergency and electrical-safety procedures.
- Only qualified, authorized personnel may operate upstream electrical isolation.
- Do not disconnect or disable life-safety, medical, fire protection, environmental-control, or other critical loads.
- The exact AI-compute load and all shared dependencies must be identified before a physical isolation design is considered.
- A software signal may request a shutdown only if a future validated interface explicitly permits it; software must never veto a physical safety demand or restore power.

### Standards and legal references

The source material names UNC-AI-2026 Optional Protocol III, NIST SP 800-53 PE-10, IEC 61508, ISO/IEC 27037, and UL 508A. These references are **not evidence of applicability, conformity, certification, endorsement, or legal approval**. Each reference requires independent standards and jurisdictional review against the final design and deployment context.

### Evidence handling

A photograph, recording, broken seal, signature, copper tag, or local log may be an evidence artifact, but none alone proves event completeness, authenticity, trusted time, non-repudiation, admissibility, or tamper resistance. Preserve originals, record provenance and custody transfers, document gaps, and obtain independent review under the applicable evidence-handling process.

**Do not use the Rev 1.0 chain-of-custody paragraph as a factual declaration.** It asserts physical and legal properties that have not been demonstrated. Use a contemporaneous incident record that distinguishes observed facts, witness statements, device telemetry, unknowns, and conclusions.

---

## RELEASE GATE

| Gate | Required evidence | Current status |
|---|---|---|
| Requirements and hazard definition | Approved safety requirements and defined safe state | NOT PROVIDED |
| Electrical design | Reviewed schematic, load study, protection and coordination analysis | NOT PROVIDED |
| Component validation | Exact part datasheets and suitability review | NOT PROVIDED |
| Safety analysis | FMEA/FMEDA, fault tree, common-cause and misuse analysis | NOT PROVIDED |
| Prototype verification | Controlled fault-injection and environmental test reports | NOT RUN |
| Independence | Demonstrated separation from software, network and ordinary administration | NOT RUN |
| Functional-safety assessment | Independent competent assessment against applicable standard | NOT PROVIDED |
| Deployment authorization | Explicit site-owner approval after all prior gates | NOT AUTHORIZED |

**Current disposition: DOCUMENTED CONCEPT ONLY. No construction, energization, operational reliance, certification, or deployment is authorized.**

For detailed limitations and the software interface boundary, see [YUVA-9V assurance boundary](safety/YUVA-9V-ASSURANCE-BOUNDARY.md) and [YUVA-9V claims review](safety/YUVA-9V-CLAIMS-REVIEW.md).
