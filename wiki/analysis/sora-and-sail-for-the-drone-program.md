# SORA and SAIL for the Drone Program

This analysis answers a question raised by a December 11, 2026 DroneLogbook announcement of a partnership with "Polaris SORA," a tool for SORA 2.5 assessments with "SAIL tracking." The short answer is that SORA and SAIL are the European-style risk grading system described in [SORA Specific Operations Risk Assessment](../regulations/sora-specific-operations-risk-assessment.md), and that they do not govern the program's flying. FAA approvals and California pesticide licensing do. SORA is still worth teaching, worth borrowing as the structure for FAA applications, and useful for shaping the flight range agreement. The program does not need to buy a SORA tool. The findings are current as of December 18, 2026.

## What actually governs the program's operations

Agricultural spraying stays on the [Part 137 Agricultural Operations](../regulations/part-137-agricultural-operations.md) path: a 44807 exemption, the streamlined Part 137 certificate, and a blanket authorization. A representative spray exemption from November 2024 (19537A) shows the conditions the FAA typically sets: visual line of sight at all times, 200 feet or lower in Class G airspace, no faster than 30 mph, at most three aircraft per pilot, 500 feet from people not involved, operations over uninhabited, segregated, private, or controlled-access property, a third-class medical for aircraft over 55 pounds, and exclusion zones of 5, 3, and 2 nautical miles around airports. Since April 1, 2026, Section 927 of the 2024 FAA Reauthorization has offered a parallel waiver route. It uses the same safety analysis as an exemption but needs no public interest finding, and it lists Part 137 among the rules to consider. BVLOS for mapping or research still runs through a section 107.31 [Certificate of Waiver](../regulations/certificate-of-waiver.md). [1] [2] [3]

The state layer is described in [California Pesticide Licensing](../regulations/california-pesticide-licensing.md). The point that matters for course design is that an unmanned apprentice may apply pesticides only under the direct and personal supervision of an unmanned journeyman, and journeyman status takes at least a year and 50 supervised hours. A spray course therefore needs at least one journeyman-certified instructor. Two questions remain open for CDPR and the San Luis Obispo County Agricultural Commissioner: whether water-only training flights fall outside CDPR's scope (they do not fall outside Part 137, which also covers seeding and fertilizing), and whether a community college district counts as a public agency whose staff need pest control adviser licenses. [4]

[Part 108 BVLOS Rulemaking](../regulations/part-108-bvlos-rulemaking.md) was still not final on December 18, 2026. As proposed, an agricultural permit would allow fewer than 10 aircraft only in Category 1 areas, more than a mile from any populated census cell with ten or more people. Anything denser would need an agricultural certificate with a safety management system, and the training permit is also limited to Category 1. Fields near farmhouses, labor housing, or busy roads would plausibly fall in Category 2 or 3. That inference has not been checked against LandScan data for any program site. The proposed manufacturer origin rule could also exclude the foreign-built spray fleet. The reasonable planning assumption is that Part 108 will not govern any 2027 term. [5]

## Where the program's operations would land under SORA

Running Cuesta-type operations through the SORA 2.5 tables shows how the grade responds to location. These are illustrative calculations, not regulator decisions, and they assume uncontrolled airspace below 400 feet away from airports and a spray drone no wider than 3 m tip to tip and no faster than 35 m/s.

| Scenario | Final GRC | ARC | SAIL |
| --- | --- | --- | --- |
| Visual line of sight spraying over an access-controlled college field | 1 | b | II |
| Visual line of sight spraying over remote or small-farm land, with ground observation credit | 2 to 3 | b | II |
| BVLOS spray or survey route past scattered farmhouses, with an operational restriction credit | 4 | b | III |
| The same route in an airport environment in uncontrolled airspace | 4 | c | IV |
| The same route within 5 NM of a towered airport | 4 | d | VI |
| The same route inside an access-controlled range with segregated airspace | 1 | a | I |

The lesson is that where the aircraft flies decides more than what it is. The same aircraft spans SAIL I to VI depending only on the ground beneath it and its distance from an airport. Aircraft size has cliff edges too. The DJI Agras T50 measures 2,800 by 3,085 mm unfolded. If its blade tip diagonal exceeds 3 m, which has not been verified, it moves to the 8 m column, where containment requirements rise and Europe's standard spraying route no longer applies. In Europe, routine visual line of sight spraying fits a pre-filled SAIL II assessment, and BVLOS over real farmland at SAIL III is where an authority audit, high-robustness procedures, and manufacturer design declarations begin. [6] [7] [8]

## The Polaris SORA and DroneLogbook partnership

Polaris SORA promises a live SAIL result with the rules driving it, guided and ten-step modes, map drawing of the flight volumes with population data, evidence tracking, and exports of a safety portfolio, an Excel compliance matrix, and KML files, with launch in the first quarter of 2027. Its website names no company, people, or pricing, the domain was registered on June 20, 2026 with private registration, and no trade press had covered the partnership by December 18. Its own disclaimer calls it a screening aid, not an authorization. DroneLogbook itself is an established Swiss logbook and compliance platform with a Part 137 agriculture edition. The launch timing lines up with the European Union's January 1, 2027 cutoff for SORA 2.0, and the product is aimed at European and UK operators. [9] [10]

Free tools cover what the program would need for teaching: EASA's eSORA, the UK CAA's online service, the Norwegian CAA's SORA 2.5 calculator, ZHAW's soratool.ch, and casex, an open-source Python library for SORA's ground risk models. Commercial tools such as getsora.eu (€200 a year), Dronedesk, SORA-Mate, and Unifly's Samwise automate the same core steps. Dronedesk, the most automated, explicitly does not support FAA submissions, and no US operators were found buying SORA tools for FAA work. [10]

## Training and curriculum

Paid SORA training is almost entirely European, from a 99 CHF online primer to a one-day live course from Unifly at €499 and multi-day courses at €1,550 to €2,400. No US-accredited SORA credential exists, and no US community college was found teaching SORA by name. US programs teach operational risk through FAA safety management, as this wiki does in [Applying Safety Management to the Drone Curriculum](sms-for-drone-curriculum.md). Free primary material is enough to build a strong unit: the JARUS SORA 2.5 main body and annexes, EASA's acceptable means of compliance and its 2023 workshop slides on the move from 2.0 to 2.5, CASA's AusSORA advisory circular, EASA's critical area assessment tool, Eurocontrol's February 2026 webinar, and DJI's SORA 2.5 webinar and Dock approval case study. [10] [11]

## Recommendations

The program should treat SORA as its internal language for risk and keep FAA and CDPR authorizations as its legal currency. The program does not need SORA to fly, but the discipline it imposes should help win FAA approvals, and SORA literacy will matter more as US BVLOS rules move to pre-assessed categories and graduates meet SORA-trained employers abroad.

A two to three week SORA 2.5 unit fits into an existing safety or regulations course in 2027. Students would take one concept of operations, such as a campus field spray mission, through the FAA risk matrix and through SORA with a free calculator, then compare both with what a section 107.31 waiver asks. The same structure should go into every FAA application the program files, starting now: flight volumes and buffer, population evidence, airport distances, containment through geofencing and flight termination, and crew, maintenance, and procedures. An FAA-funded ASSURE study found that weak, non-standard risk assessments are common in waiver applications, and a SORA-structured application addresses that directly. [12]

Spraying should stay within visual line of sight under the 44807 and Part 137 path, or test the Section 927 route, mirroring the 19537A conditions. Before the next spray section, the program should secure a journeyman-certified instructor, plan apprentice certificates for students, register with the county, and get written answers to the two open CDPR questions. BVLOS work should start with mapping and research over college-controlled land through a waiver, and course plans should not depend on Part 108 before late 2027.

The flight range agreement is the program's biggest regulatory lever. It should be written to create SORA's best case: controlled access with participant rosters, distance from the 5, 3, and 2 nautical mile airport rings, defined boundaries for geofence containment, and a sparsely populated surrounding area. The same features help under every US pathway, including Part 108's Category 1 and shielded areas and the controlled-access property condition in spray exemptions. The agreement can make the ground controlled, but only an authority can accept the airspace as segregated.

Before 2027 purchases, the fleet should be screened against SORA's 3 m size line, command link type (licensed or the newly opened 800 MHz band versus unlicensed, which Part 108 bars in Category 2), country of manufacture, and FCC Covered List exposure. The program should not buy Polaris SORA or another paid SORA tool now and should reassess in mid-2027 after launch reviews and a Part 108 final rule. The cheapest way to build in-house expertise is to send one instructor to a live SORA course and, if the college is not already a UAS-CTI member, to join so it qualifies for the Section 913 workforce grants of $5 million a year from FY2025 through FY2028. [13]

## Uncertainty

The SAIL results above are calculations from the published tables, not regulator rulings, and they assume ARC-b airspace that a site check could contradict. CDPR fees conflict between sources, CASA's final AusSORA values were not retrieved, the FCC Covered List status of spray drones rests on secondary reporting, and the T50's tip-to-tip span is unverified. Part 108's final text is not public, so its agricultural limits, right-of-way rules, and manufacturer origin rule could all change.

## Citations

[1] [FAA grant of exemption 19537A](https://downloads.regulations.gov/FAA-2022-0178-0009/attachment_1.pdf), FAA, November 12, 2024.
[2] [Section 927 waiver process](https://www.faa.gov/uas/commercial_operators/section_927_waivers), FAA, and [Federal Register notice](https://www.federalregister.gov/documents/2026/04/01/2026-06297/implementing-section-927-waiver-process-for-certain-unmanned-aircraft-operations), April 1, 2026.
[3] [Part 107 waivers](https://www.faa.gov/uas/commercial_operators/part_107_waivers), FAA.
[4] [CDPR pest control aircraft pilot certificate packet](https://www.cdpr.ca.gov/wp-content/uploads/2025/06/pilot.pdf), CDPR, revised July 2024, and [CDPR Compendium Chapter 3](https://www.cdpr.ca.gov/wp-content/uploads/2025/02/chapter_3.pdf).
[5] [Normalizing UAS BVLOS Operations NPRM](https://www.govinfo.gov/content/pkg/FR-2025-08-07/html/2025-14992.htm), Federal Register, August 7, 2025.
[6] [JARUS SORA 2.5 Main Body (JAR-doc-25)](https://jarus-rpas.org/wp-content/uploads/2024/06/SORA-v2.5-Main-Body-Release-JAR_doc_25.pdf), JARUS, May 2024.
[7] [DJI Agras T50 specifications](https://ag.dji.com/t50/specs), DJI.
[8] [EASA ED Decision 2026/010/R explanatory note](https://www.easa.europa.eu/en/downloads/144508/en), EASA, November 2026.
[9] [Polaris SORA](https://www.polarissora.com/), product website, checked December 2026.
[10] [Dronedesk comparison of Part 108, EASA SORA 2.5, and UK SORA](https://dronedesk.io/blog/faa-part-108-vs-easa-sora-2-5-vs-uk-sora-a-complete-comparison-of-bvlos-frameworks-2026/), Dronedesk, February 2026.
[11] [Unifly online SORA training](https://www.unifly.aero/online-sora-training/), Unifly, 2026.
[12] [ASSURE A25 final report](https://www.assure.msstate.edu/wp-content/uploads/2021/06/ASSURE-A25_Final-Report-16-Feb-2022-1.pdf), ASSURE, February 2022.
[13] [FAA Reauthorization Act of 2024, Public Law 118-63](https://www.govinfo.gov/content/pkg/PLAW-118publ63/html/PLAW-118publ63.htm).
