# SORA Specific Operations Risk Assessment

The **Specific Operations Risk Assessment (SORA)** is the step-by-step method most drone regulators outside the United States use to decide whether a non-routine drone operation is safe enough to authorize. It covers operations that sit between simple rules and full certification, such as beyond visual line of sight (BVLOS) flight, flight over populated areas, heavy aircraft, and dropping material. The method produces a **Specific Assurance and Integrity Level (SAIL)** from I to VI. The SAIL sets how much proof of safety the regulator will ask for. SORA is published by JARUS, the Joint Authorities for Rulemaking on Unmanned Systems, a voluntary body of 70 members (68 countries plus EASA and EUROCONTROL). The United States is a listed member with an FAA contact, but **the FAA does not accept a SORA or a SAIL as a basis for approval**. For the program, SORA matters as a teaching framework and as a template for the safety cases the FAA does require. It is not a compliance pathway. This page describes SORA 2.5, the current version, as of December 18, 2026. [1] [2] [3]

## How the method works

SORA asks four questions. Who could the aircraft hurt on the ground? What could it hit in the air? Will it stay inside the volume the operator planned? Can the operator, crew, and aircraft be shown to be reliable? The answers become a Ground Risk Class (GRC) from 1 to 10, an Air Risk Class (ARC) from a to d, a containment level, and 17 Operational Safety Objectives (OSOs). Ground and air risk combine in a lookup table to give the SAIL. JARUS describes the SAIL as the level of confidence that the operation will stay under control, and stresses that it is not a failure rate. [1]

Every safety claim is judged by its **robustness**, which is the lower of its integrity (how much it reduces risk) and its assurance (how convincingly it is proven). Low assurance is a self-declaration, medium assurance means submitting evidence, and high assurance means a competent third party verifies it. Behind the tables sit explicit targets of fewer than one ground fatality per million flight hours and fewer than 1×10⁻⁷ mid-air collisions per flight hour in uncontrolled airspace. [1]

The ten steps run in two phases. Steps 1 through 9 derive the requirements: describe the operation, find the intrinsic ground risk, apply ground mitigations, find the initial air risk, apply strategic air mitigations, set the tactical mitigation requirement, determine the SAIL, set the containment level, and set the robustness of each OSO. The applicant and authority aim to agree on the final GRC, residual ARC, and SAIL before evidence is produced. Step 10 assembles the evidence into a Comprehensive Safety Portfolio, which is the basis for the authorization. [1]

## Ground risk

The intrinsic ground risk comes from the highest population density anywhere under the flight and its ground risk buffer, crossed with the aircraft's maximum characteristic dimension (blade tip to blade tip for a multicopter) and its maximum designed speed. If either value exceeds a column's limit, the aircraft moves one column to the right. [1]

| Max population density (people/km²) | 1 m / 25 m/s | 3 m / 35 m/s | 8 m / 75 m/s | 20 m / 120 m/s | 40 m / 200 m/s |
| --- | --- | --- | --- | --- | --- |
| Controlled ground area | 1 | 1 | 2 | 3 | 3 |
| Under 5 | 2 | 3 | 4 | 5 | 6 |
| Under 50 | 3 | 4 | 5 | 6 | 7 |
| Under 500 | 4 | 5 | 6 | 7 | 8 |
| Under 5,000 | 5 | 6 | 7 | 8 | 9 |
| Under 50,000 | 6 | 7 | 8 | 9 | 10 |
| Over 50,000 | 7 | 8 | Not SORA | Not SORA | Not SORA |

An aircraft of 250 g or less flying no faster than 25 m/s starts at 1 regardless of population. A controlled ground area is one where the operator ensures only involved people are present. Density should come from maps the authority designates, on a grid of 200 m by 200 m for flights below 500 feet. That grid creates a known trap for rural work: one farmhouse with four occupants in a cell reads as 100 people per square kilometer, which can lift a farm route by a full band. The ground risk buffer may use a 1:1 rule (buffer width equals the maximum height), or a smaller ballistic calculation for rotorcraft. [1] [4] [5]

Four mitigations lower the ground risk, each point of credit representing roughly a tenfold reduction in people at risk. The final GRC can never fall below the controlled ground area value for the aircraft's column, and a final GRC above 7 moves the operation into the certified category. [1] [4]

| Mitigation | Low | Medium | High |
| --- | --- | --- | --- |
| M1(A) Sheltering (people are indoors) | −1 | −2 | Not available |
| M1(B) Operational restrictions (fewer people actually present) | Not available | −1 | −2 |
| M1(C) Ground observation (crew steers around people) | −1 | Not available | Not available |
| M2 Impact dynamics reduced, such as a parachute | Not available | −1 | −2 |

## Air risk

The initial ARC follows a decision tree with twelve Airspace Encounter Categories. Flight below 500 feet in uncontrolled airspace over rural land is **ARC-b**. Most other low-level airspace, including controlled airspace, urban areas, and airport environments in uncontrolled airspace, is ARC-c, and an airport environment inside Class B, C, or D airspace is ARC-d. ARC-a requires atypical or segregated airspace that the authority accepts. The airport environment extends 5 nautical miles from a towered airport, 3 from an airport with an instrument procedure but no tower, and 2 from any other airport, which matches the exclusions in FAA blanket authorizations for spray drones. The operator can lower the ARC by showing that local traffic density is lower than the category assumes. Visual line of sight lowers the ARC by one class but never to ARC-a. [1] [6]

The residual ARC sets the Tactical Mitigation Performance Requirement, the standard for whatever replaces a pilot's eyes. ARC-b needs a low level (roughly half of intruders detected, for example with low-cost ADS-B In receivers), ARC-c a medium level (roughly 90 percent, for example with ground radar), and ARC-d a high level meeting detect-and-avoid standards. Visual line of sight satisfies the requirement at every level. [1] [7]

## SAIL and what it demands

| Final GRC | ARC-a | ARC-b | ARC-c | ARC-d |
| --- | --- | --- | --- | --- |
| 2 or less | I | II | IV | VI |
| 3 | II | II | IV | VI |
| 4 | III | III | IV | VI |
| 5 | IV | IV | IV | VI |
| 6 | V | V | V | VI |
| 7 | VI | VI | VI | VI |

ARC-c forces at least SAIL IV and ARC-d always means SAIL VI, so for a BVLOS operation over sparse land the airspace usually matters more than any ground mitigation. The SAIL then sets the required robustness of the 17 OSOs, which cover operator competence, manufacturing, maintenance, design standards, system reliability, the command and control link, procedures, crew training and fitness, external services, flight envelope protection, human factors, and environmental limits. At SAIL I eight objectives apply, all at low robustness. At SAIL VI all 17 apply at high robustness. The steepest step is from SAIL II to III, where design objectives first become mandatory, operational procedures move to high robustness, and the authority audits the operator before the first flight. [1] [8]

In the European Union the grade has concrete consequences. At SAIL I through III the designer and operator mostly declare compliance, at SAIL IV EASA must verify the design (billed at €250 per hour of staff time), and at SAIL V and VI the aircraft needs a type certificate. The UK charges SORA application fees by SAIL for 2026 and 2027, from £2,422 at SAIL I and £3,806 at SAIL II to £10,380 at SAIL III and £17,300 at SAIL V and VI. EASA's November 2026 figures show how operations cluster: 4,050 active authorizations, only 20 at SAIL III, none at SAIL IV, and an average wait of 155 days even at SAIL II. [8] [9] [10]

**Containment** is a separate step. The operator commits to limits on the average population in an adjacent area extending three minutes of flight at maximum speed (clamped between 5 and 35 km) and on outdoor assemblies within 1 km. Lower-SAIL operations often need more containment because their OSOs do less to prevent loss of control. Medium and high containment usually mean an independent flight termination system. [1] [7]

## Versions

SORA 2.0, which most published training material still describes, had eleven steps, a ground risk table built on operating scenarios, an emergency response plan counted as a mitigation, and 24 OSOs. Version 2.5, published by JARUS on May 13, 2024, moved ground risk to measured population density, split the first mitigation into sheltering, operational restrictions, and ground observation, folded the emergency response plan into OSO #08, merged the OSOs down to 17, and made containment a three-level step. Air risk and the SAIL table were left largely unchanged. A peer-reviewed comparison found that 2.5 often scores ground risk higher, by up to three points. SORA 3.0, centered on a new air risk model, has been in development since 2023 and had no release date as of December 2026. [4] [11] [12]

## Who uses it

As of December 18, 2026, SORA 2.5 is the acceptable means of compliance for the specific category in the European Union under Regulation 2019/947. EASA adopted it through ED Decision 2025/018/R (published September 29, 2025), and ED Decision 2026/010/R (published November 20, 2026) ends SORA 2.0 and the old predefined risk assessments on **January 1, 2027**. Most routine EU operators use predefined risk assessments, pre-filled SORA applications at SAIL II, and PDRA-S01 now explicitly allows dropping material for agriculture. EASA is drafting declaration-only standard scenarios that need no SORA from the operator, including a proposed scenario for visual line of sight agricultural and forestry work below 30 m with aircraft up to 750 kg, expected to apply around 2028. The UK has used its own UK SORA, adapted from 2.5, since April 23, 2025. Australia has required its AusSORA adaptation for complex operations since May 11, 2026. Canada uses a SORA-derived assessment for operations that still need a special flight operations certificate, although lower-risk BVLOS has not needed one since November 4, 2025. Switzerland, Norway, Spain, and Italy apply 2.5 directly, and New Zealand, Japan, and Brazil use SORA or adaptations of it. [2] [9] [13] [14] [15]

## Relationship to US rules

The FAA evaluates waivers and exemptions with its own safety risk management process under Order 8040.6A. The applicant identifies hazards and proposes mitigations, and FAA staff rate severity and likelihood on a risk matrix. The order does not mention SORA. The questions are similar, though, and the FAA's BVLOS waiver guidance asks about containment, command and control limits, detect and avoid, ground risk mitigations such as parachutes or restricted areas, and visual observers. A SORA-structured application answers those questions in an organized way. The [Part 108 BVLOS Rulemaking](part-108-bvlos-rulemaking.md) proposal uses five population density categories and a permit or certificate split rather than a SAIL. It cites SORA 2.5 for its 1,320 pound weight ceiling and its definition of a probable failure, and it considered and rejected the sheltering credit. AUVSI asked the FAA to accept SORA as an optional means of compliance, and the proposal did not adopt it. The FAA's Robert Reckert summarized the difference in September 2026 as similar methodology and outcomes inside a different framework. In practice the difference is who does the scoring: under SORA the applicant computes the grade and the regulator checks it, while under the FAA the applicant argues and the regulator scores. [3] [16] [17] [18]

## Related

- [Part 108 BVLOS Rulemaking](part-108-bvlos-rulemaking.md) is the US rule that would sort BVLOS operations by population category instead of SAIL.
- [Certificate of Waiver](certificate-of-waiver.md) is the current US route for BVLOS, where a SORA-style safety case is most useful.
- [Part 137 Agricultural Operations](part-137-agricultural-operations.md) covers the spray drone pathway that SORA does not replace.
- [Part 5 Safety Management Systems](part-5-safety-management-systems.md) is the FAA framework that SORA's hazard and mitigation logic parallels.
- [SORA and SAIL for the Drone Program](../analysis/sora-and-sail-for-the-drone-program.md) applies this page to the program's operations, courses, and purchases.

## Citations

[1] [JARUS SORA 2.5 Main Body (JAR-doc-25)](https://jarus-rpas.org/wp-content/uploads/2024/06/SORA-v2.5-Main-Body-Release-JAR_doc_25.pdf), JARUS, May 2024.
[2] [JARUS Members](http://jarus-rpas.org/members/), JARUS.
[3] [FAA Order 8040.6A, UAS Safety Risk Management Policy](https://www.faa.gov/documentLibrary/media/Order/Order_8040.6A.pdf), FAA, 2023.
[4] [JARUS SORA 2.5 Annex B, Ground Risk Mitigations](http://jarus-rpas.org/wp-content/uploads/2024/06/SORA-v2.5-Annex-B-Release.JAR_doc_27pdf.pdf), JARUS, May 2024.
[5] [SORA 2.5 and the population density problem](https://www.egis-group.com/all-insights/sora-25-and-the-population-density-problem), Egis, April 2025.
[6] [JARUS SORA Annex C v1.0, Strategic Air Risk Mitigation](http://jarus-rpas.org/wp-content/uploads/2024/06/SORA-Annex-C-v1.0.pdf), JARUS.
[7] [JARUS SORA 2.5 Annex E and Annex D v1.0](http://jarus-rpas.org/wp-content/uploads/2024/06/SORA-v2.5-Annex-E-Release.JAR_doc_28pdf.pdf), JARUS.
[8] [EASA ED Decision 2025/018/R, AMC1 Article 11](https://www.easa.europa.eu/en/document-library/agency-decisions/ed-decision-2025018r), EASA, September 2025.
[9] [EASA presentation on upcoming regulatory changes, SID 2026](https://www.luftfartstilsynet.no/globalassets/dokumenter/dronedokumenter/sid-presentasjoner/sid2026/innlegg-1--easa-om-kommende-regelverksendringer.pdf), Luftfartstilsynet, November 2026.
[10] [Charges for a UK SORA operational authorisation](https://www.caa.co.uk/drones/specific-category/uk-sora-based-operational-authorisations/charges-for-a-uk-sora-based-operational-authorisation/), UK CAA.
[11] [Main changes between SORA 2.0 and SORA 2.5](https://www.unifly.aero/wp-content/uploads/2025/09/Main-Changes-Between-SORA-2.0-and-SORA-2.5-1.pdf), Unifly, September 2025.
[12] [Comparison of SORA 2.0 and 2.5 ground risk](https://www.mdpi.com/2673-4591/90/1/47), del Estal Herrero et al., Engineering Proceedings, 2025.
[13] [EASA ED Decision 2026/010/R](https://www.easa.europa.eu/en/downloads/144506/en), EASA, November 2026.
[14] [Moving from OSC to UK SORA](https://www.caa.co.uk/drones/specific-category/moving-from-osc-to-uk-sora/), UK CAA.
[15] [Applying for complex drone operations: use AusSORA now](https://www.casa.gov.au/about-us/news-media-releases-and-speeches/applying-complex-drone-operations-use-aussora-now), CASA, 2026.
[16] [Normalizing UAS BVLOS Operations NPRM](https://www.govinfo.gov/content/pkg/FR-2025-08-07/html/2025-14992.htm), Federal Register, August 7, 2025.
[17] [AUVSI comment on the BVLOS NPRM](https://www.auvsi.org/wp-content/uploads/2025/10/AUVSI-BVLOS-NPRM-Comment-Final.pdf), AUVSI, October 2025.
[18] [FAA and EASA BVLOS regulation comparison](https://pickdrones.com/faa-easa-bvlos-regulation-comparison-2026/), PickDrones, 2026 (trade press).
