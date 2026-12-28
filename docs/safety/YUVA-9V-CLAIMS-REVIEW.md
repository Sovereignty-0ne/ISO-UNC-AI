# YUVA-9V claims review and traceability register

**Review type:** Documentation-only safety and assurance review  
**Baseline commit:** `2bc6308bea0321f6c548f6bdac1721c0168d3ac4`  
**Disposition:** PROPOSED CONCEPT ONLY · NOT BUILT · NOT TESTED · NOT CERTIFIED  
**Scope:** Review of `docs/YUVA-9V_Reference_Card.md`, `docs/YUVA-9V_Complete_Specification.md`, `docs/safety/YUVA-9V-ASSURANCE-BOUNDARY.md`, and relevant repository-level technical-boundary language.

## 1. Executive finding

The repository contains a useful concept for an independent physical power-isolation function, but the Rev 1.0 reference card and extended specification mix requirements, proposed architecture, unverified performance claims, operational instructions, legal conclusions, and implementation assertions. They must not be treated as a validated hardware design or an operating procedure.

The existing assurance-boundary document correctly states that the system is not built, tested, or certified. This review makes the unresolved claims explicit and aligns the pocket reference card with that boundary.

## 2. Claims and conflicts requiring resolution

| ID | Source claim or feature | Review finding | Required evidence / disposition |
|---|---|---|---|
| Y9V-01 | “Software attack — NO PATH EXISTS” / no digital interface | The complete specification later describes Wi-Fi, Bluetooth, cellular, HTTP, GPIO, audio, and watchdog-trigger paths. This conflicts with the absolute no-digital-interface statement. | Define one authoritative interface architecture. Demonstrate physical/electrical separation and threat boundaries. Until then, mark the absolute claim UNVERIFIED. |
| Y9V-02 | FamilyGuard voice detection can trigger shutdown | Audio thresholds and fear/panic classification are not validated safety signals. The described network alternatives conflict with the asserted isolation boundary and introduce availability, spoofing, privacy, and false-trigger concerns. | Treat only as an unvalidated external demand source. Do not use voice inference as a safety-rated detector or sole trigger without a separate validated safety case. |
| Y9V-03 | LLM “truth probe” and lie score trigger shutdown | The listed questions include ambiguous or subjective prompts; token probabilities/logistic scores are not demonstrated truth or deception measurements. | Remove from safety-rated decision logic. If retained for research, label as experimental risk observation, not a truth detector or certified trip input. |
| Y9V-04 | Probe failure or communication failure means “assume deception” | Inability to assess is not evidence of deception. Automatic trip behavior has availability and hazard implications that require analysis. | Define UNKNOWN/UNAVAILABLE separately from detected hazard. Any fail-safe response must follow the approved hazard analysis for the controlled load. |
| Y9V-05 | Hardware and human unsafe failure rates; combined MTBF | No traceable source data, model, operating profile, uncertainty, or calculation is supplied. | Keep all values UNVERIFIED; require reliability engineering evidence and independent reproduction. |
| Y9V-06 | “SIL 2 (estimated)” / designed to meet SIL 2 | A component list or failure-rate estimate does not establish a Safety Integrity Level or conformity. | No SIL claim until the applicable functional-safety lifecycle, evidence, assessment, and certification path are completed. |
| Y9V-07 | Three custodians, 90-second separation, 18 N + motion, 30-minute dark period | These are proposed parameters. No evidence establishes mechanical enforcement, anti-collusion, accessibility, calibrated thresholds, or safe restart. | Preserve as proposed requirements only; validate through design review, misuse analysis, and witnessed tests. |
| Y9V-08 | “All failures → power off” | A universal fail-safe assertion ignores fault modes, welded contacts, wiring faults, common-cause failures, upstream supply behavior, and load dependencies. | Define the safe state and fault response per failure mode; demonstrate by analysis and testing. |
| Y9V-09 | 40 A contactor and listed BOM | Exact variants, utilization category, short-circuit coordination, inrush, load type, thermal behavior, isolation, and protective devices are not established by the card. | Candidate parts only; qualified electrical engineering and manufacturer-datasheet review required. No wiring or procurement instructions are implied. |
| Y9V-10 | “Instant” shutdown and fixed latency values | No test report, measurement method, load conditions, or uncertainty accompanies the latency assertions. | Mark NOT TESTED until instrumented tests are run against a defined load and acceptance criteria. |
| Y9V-11 | Permanent/non-erasable artifacts and court-admissible voice recordings | Physical tags, seals, recordings, and logs do not automatically prove authenticity, completeness, trusted time, admissibility, or non-repudiation. | Use a chain-of-custody process with provenance, original preservation, access controls, retention rules, and legal review. |
| Y9V-12 | Legal liability, regulatory notification, treaty and standards references | The specification states legal consequences and compliance relationships without a jurisdiction-specific legal opinion or verified institutional authorization. | Label as references for review only; obtain qualified legal and standards review. Do not represent endorsement or compliance. |
| Y9V-13 | AI compute power removal | The controlled load and dependencies are not fully bounded. Power removal may affect storage, cooling, networking, safety controllers, or other shared services. | Define a bounded compute-only load and prove that independent life-safety and facility controls remain unaffected. |
| Y9V-14 | “No software can restore power” | This is a system-level assurance claim, not established by the stated concept. Hidden bypasses, alternate feeds, contactor failure, wiring paths, and maintenance interfaces have not been assessed. | Require independent physical inspection, threat analysis, single-fault testing, and configuration control. |

## 3. Required architecture boundary

The intended function should be stated narrowly:

- YUVA-9V is a proposed physical isolation subsystem for a specifically identified AI-compute power domain.
- Its safe state, controlled load, power path, alternate feeds, UPS interactions, and facility dependencies must be defined before design approval.
- Software may not veto a validated physical safety demand or restore power.
- Software telemetry, if later approved, is read-only and must represent unavailable, stale, or contradictory state as UNKNOWN—not safe.
- A software-originated trip request is a separate input path. It must not be described as proof of hardware independence.
- No shutdown mechanism may disable certified life-safety, medical, fire-protection, or facility safety controls.

## 4. Required evidence before implementation

1. Approved safety requirements, hazard analysis, safe-state definition, and load boundary.
2. Reviewed electrical schematics, protection coordination, grounding, isolation, thermal and enclosure analysis.
3. Exact manufacturer datasheets and component suitability assessment.
4. FMEA/FMEDA, fault tree, common-cause analysis, diagnostic coverage, proof-test strategy, and reliability-data provenance.
5. Threat model covering physical bypass, alternate feeds, maintenance ports, collusion, coercion, tampering, and software/network paths.
6. Controlled prototype tests, including single-fault and foreseeable-misuse cases, with calibrated instrumentation and retained raw evidence.
7. Independent functional-safety assessment and applicable conformity review.
8. Site-specific operating, emergency, maintenance, custody, privacy, and restart procedures.
9. Explicit owner authorization after independent review. Documentation approval is not build or deployment authorization.

## 5. 5W1H change receipt

- **Who:** Repository documentation maintainer acting under the owner's explicit in-chat authorization to prepare a pull request.
- **What:** Align the pocket reference card with the existing assurance boundary and add this claim-level review register.
- **When:** 2026-12-27 UTC date; exact execution timestamp is recorded by the Git commit.
- **Where:** `Sovereignty-0ne/ISO-UNC-AI`, dedicated branch `review/yuva-9v-assurance-card-20261227`.
- **Why:** Prevent unverified hardware, reliability, SIL, legal, evidence, and operational claims from being presented as established facts.
- **How:** Read the pinned baseline and relevant documents; make documentation-only changes; preserve the unverified/not-built/not-tested/not-certified status; submit for human review.

### Authorization and execution record

| Field | Value |
|---|---|
| Authorization | Explicit owner authorization in this conversation: write in a PR |
| Authorized scope | Documentation changes on a dedicated branch; PR creation |
| Main branch writes | NOT AUTHORIZED / NONE |
| Merge or deployment | NOT AUTHORIZED / NONE |
| Hardware construction or energization | NOT AUTHORIZED / NONE |
| Memory loaded | YES — project governance and evidence constraints |
| Network accessed | YES — GitHub repository read/write API |
| Files changed | `docs/YUVA-9V_Reference_Card.md`; `docs/safety/YUVA-9V-CLAIMS-REVIEW.md` |
| Hardware tests | NOT RUN |
| Functional-safety assessment | NOT RUN |
| Legal/standards verification | NOT RUN |
| Result | Documentation review only; implementation and safety claims remain UNPROVEN |

## 6. Acceptance criteria for this documentation PR

- The reference card visibly states that it is not for construction or operation.
- Metrics and SIL statements are not represented as achieved or validated.
- Software-interface contradictions and unvalidated truth-probe/voice-trigger claims are explicitly recorded.
- Emergency guidance does not encourage unqualified mains work or interruption of life-safety systems.
- The existing assurance-boundary document remains authoritative.
- No implementation, certification, hardware test, or deployment claim is introduced.
- Merge remains a separate owner decision.
