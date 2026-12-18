# New-drone market survey for the AERO courses, first pass (2026-12-18)

This was web research by five Claude research agents on 2026-12-18, one each for databases and compliance, small drones, workhorse multirotors, spray drones, and fixed-wing. Prices are US dealer or manufacturer prices seen in November and December 2026, with the source given. **UV** marks anything unverified. Nothing here has been checked by Kyle yet. The official DCMA Blue UAS portal returned 503 throughout, so Blue status comes from trackers that copy it (FlightBrief, Nebli) and from manufacturers. Several big retailers (B&H, Amazon, Best Buy) blocked automated fetches, so most prices are from Adorama, Drone Nerds, Advexure, DSLRPros and manufacturer stores. The fallback the task names, computer use on the Mac server, was not used.

This file is the first of several survey parts in this directory; the [README](README.md) explains how they fit together. The same text is saved as a note on the Hippo task "Research every new drone on the market for the drone program courses".

**Key:** NDAA = complies with NDAA sourcing rules. Blue = on the DCMA Blue UAS Cleared List. CN = made in China. MTOW = maximum takeoff weight. 44807 = needs a §44807 exemption because MTOW is 55 lb or more. MAVLink/ArduPilot/PX4 = open flight control.

## Main findings

1. **No existing database is enough on its own.** ndaacompliantdrones.com is the best place to start: CC BY 4.0, CSV/JSON export, compliance flags. But it has about 50 aircraft and no prices, DJI, spray drones or trainers. The later database phase can import it and add prices.
2. **FCC rules now drive what can be bought.** From 2025-12-22 no new foreign drone model can get FCC authorization. DJI and Autel models authorized before that date can still be sold, but stock is thin and many items are backordered to 2027-02. DJI's own US store lists no drones. **Pending PS Docket 26-189** would also end sales of already-authorized foreign drones that are spray, thermal, LiDAR, dock, or 55 lb and over, 180 days after a final order. No final order has been issued as of mid-December 2026. That puts DJI Agras, XAG, Matrice 4T and M400 at risk, along with their parts and battery supply.
3. **Federal grant money (USDA HSI, Perkins, NSF) cannot buy DJI or Autel** under the American Security Drone Act. State Strong Workforce money is not bound by that Act, but check district policy.
4. **Section 232 tariffs since 2026-09-03:** 25% on small imported drones, 100% on drones over 55 lb, thermal drones and docks. Imported prices will rise as pre-tariff stock runs out, so get written quotes with a validity date.
5. **Shortlist candidates for the courses:**
   - **Trainers:** DJI Mini 3 ($465) or Potensic Atom ($270–350) if NDAA isn't required. Horizon SAFE foam trainers ($250–370) and Heewing VTOL foam ($407–771) for stick-and-rudder flying.
   - **Open autopilot lab:** Holybro X500 V2 or X650 kits ($508–899), ModalAI Starling 2 ($2,950–4,200), Applied Aeronautics Albatross ($7,999 ready to fly).
   - **NDAA mapping (small):** Parrot ANAFI Ai ($5,350). DJI Matrice 4E ($5,099) and Mavic 3M ($5,729) are the reference, but they are not NDAA-compliant.
   - **Blue swappable-payload workhorses:** IF800 Tomcat ($26.5–29.5k airframe, $37–54k kits), Freefly Astro Max ($28,995 Blue), IF1200 ($29–39k).
   - **Blue fixed-wing mapping:** WingtraRAY ($23.1k hardware, $36.5k with PPK) or Quantum Trinity Pro ($21–25k plus camera).
   - **Spray:** Hylio Pegasus HYL-30 ($16–27k) is the **only current US-made sprayer under 55 lb**, so it needs no 44807 exemption. Hylio Ares HYL-150 ($46k bundle) is the **only Blue-listed sprayer**. DJI T25/T25P ($12.4–25k) is the cheapest industry-standard option, but it is not NDAA-compliant and is exposed to Docket 26-189.

## 1. Is there already a public drone database?

**No single source is enough.** The best starting dataset is **ndaacompliantdrones.com** (https://ndaacompliantdrones.com/). It covers about 50 enterprise and public-sector aircraft with flags for AUVSI Green, DCMA Blue, the older DIU Blue, the Nebraska list, and the FCC ID. It was updated 2026-12-13 and is exportable as CSV and JSON under CC BY 4.0. It has **no prices, no DJI, no spray drones and no consumer trainers**. Combine it with the Blue list, agdronedirectory (spray prices), the software lists in section 3, and dealer price checks.

| Source | What it covers | Prices / flags | Export |
|---|---|---|---|
| ndaacompliantdrones.com | About 50 compliant enterprise aircraft. Updated 2026-12-13 | Compliance flags, no prices | **CSV/JSON, CC BY 4.0** |
| DCMA Blue UAS portal: https://bluelist.dcma.mil | The official Cleared List and Framework list | Compliance only | None. The page loads by JavaScript and returned 503 when checked |
| FlightBrief Blue tracker: https://flightbrief.news/topics/blue-uas/ | Copy of the DCMA Cleared List (79 entries) with additions and removals. Checked 2026-12-16 | Blue only | HTML |
| agdronedirectory.com | Spray drones, 623 US spray operators, grants tracker. Prices read 2026-11-11 | **Prices**, no NDAA flags | Not stated |
| uas-forge.com/forge | Described in a search result as 335 platforms with NDAA status and country of origin (**unverified**) | NDAA flag (claimed) | Not stated |
| PetaPixel Compare: https://petapixel.com/compare/drone/p/882173/ | Consumer and prosumer specs, launch prices, 2026 DJI models | Launch price | No |
| MITRE Drone Selector: https://droneselector.mitre.org/tools/frdi-drone-selection-guide/drone-selector.html | Selector for first responders. Returned 403, mostly 2023 data | Legality filters | No |
| Drone Industry Insights: https://droneii.com/product/the-drone-company-database | 1,413 *companies* (not models). About $1,653 per paid Excel licence | n/a | Paid Excel |
| Advexure Blue/NDAA page: https://advexure.com/pages/ndaa-compliant-blue-uas-drones | Dealer list | Dealer prices | No |

## 2. Compliance landscape, December 2026

**Blue UAS.** Management moved from DIU to DCMA. A 2025-07 memo set the effective date as 2026-01-01, and the handover reportedly happened on 2025-12-03. DCMA's US-X unit in Palmdale, CA runs the list. There are now two tiers, "Cleared" and the narrower "Select". AUVSI runs **Green UAS** (22 platforms as of 2026-11-28), not Blue, and since 2025-07 Green-certified aircraft are added to Blue automatically. Sources: https://dronelife.com/2025/07/17/diu-expands-blue-suas-list-to-include-green-suas-platforms-clarifies-certification-pathways/ and https://uasmagazine.com/articles/diu-transfers-blue-uas-cleared-list-to-dcma-to-accelerate-secure-drone-procurement

**Blue Cleared List aircraft** (79 entries, as FlightBrief read it 2026-12-12). These are the ones relevant to the program: Skydio X10, X10D, X2D, R10. Teal 2, Black Widow. Parrot ANAFI UKR and UKR XLR. Ascent Spirit. EagleNXT eBee TAC and eBee VISION. Easy Aerial Osprey and Sparrow. **Freefly Astro Max, Alta X Gen2 and Alta X Blue. Harris Aerial Carrier H6 (Electric, Heavy Lift, Hybrid). Hylio HYL-150 ARES (Blue). Inspired Flight IF800 and IF1200. Quantum Systems Trinity Pro and Vector AI. Vantage Vesper and Trace. WingtraOne Gen II and WingtraRAY. Skyfront Perimeter 8.** ModalAI Seeker and Stinger. Hoverfly Spectre. Two caveats: Parrot ANAFI USA GOV/MIL was reportedly removed 2026-12-12 (one source, **unverified**), and ACSL PF2 is listed as cleared by a reseller but is not in FlightBrief's roster (**unverified**).

**FCC Covered List.** On 2025-12-22 the FCC added *all foreign-produced UAS and critical components*, specifically including DJI and Autel. **New foreign models cannot receive FCC authorization, so they cannot be legally imported or marketed in the US.** Models authorized before the listing can still be sold and used, for example Mavic 4 Pro, Mini 5 Pro, Air 3S and Neo 2; that grandfathering runs to 2029-01-01. Exemptions:
- Blue UAS-listed and Buy American (at least 65% domestic) drones, extended to 2028-01-01 on 2026-07-21.
- Drones with a Department of War Conditional Approval, with no end date.
- DJI and Autel are excluded from every exemption.

Sources: https://www.calt.iastate.edu/post/foreign-made-uas-stay-fcc-covered-list-dji-and-autel-challenges-proceed · https://www.commercialuavnews.com/fcc-extends-drone-exemptions-proposes-military-grade-ban · https://uavcoach.com/dji-ban/

**Pending FCC action, PS Docket 26-189** (DA 26-758, 2026-07-21). It would also stop import and marketing of *already-authorized* foreign drones in these categories: thermal, LiDAR, docks, aircraft of 55 lb or more, and **ag spray drones such as DJI Agras and XAG**. Comments closed 2026-09-02. There is no final order as of mid-December 2026. If adopted, it takes effect 180 days after publication in the Federal Register. Drones already owned are not affected. **This is a big risk for any DJI or XAG spray purchase.** Sources: https://droneauthority.org/news/fcc-military-grade-uas-import-ban-docket-26-189 · https://docs.fcc.gov/public/attachments/DA-26-758A1.txt

**DJI litigation.** DJI's Ninth Circuit challenge to the FCC action is pending; its opening brief was due 2026-11-02. Separately, DJI's 1260H designation as a Chinese military company was upheld in 2025-09 and is on appeal.

**American Security Drone Act** (effective 2025-12-22). Federal funds, including grants, may not buy or operate drones made by covered foreign entities. OMB M-26-02 implements the Act: https://www.whitehouse.gov/wp-content/uploads/2025/11/M-26-02-Ensuring-Government-Use-of-Secure-Unmanned-Aircraft-Systems-and-Supporting-United-States-Producers.pdf. Some of the paths to compliance reportedly lapse 2027-01-01: https://www.maynardnexsen.com/publication-american-security-drone-act-wind-down-your-foreign-made-uas-purchases. Reading this for Cuesta: Perkins, NSF and USDA money should not buy DJI or Autel, while state or district funds such as Strong Workforce are not bound by the Act. This is an interpretation, not legal advice.

**California.** No enacted state law on foreign-made drones was found. AB 1160 failed on 2026-02-02, and SB 99 and AB 955 were not enacted. Check the district's own procurement policy.

## 3. Mapping and flight software lists (for seeding the catalog)

| Software | Supported-aircraft list | Non-DJI aircraft named |
|---|---|---|
| PIX4Dcapture Pro | **Discontinued 2025-07-31** (https://support.pix4d.com/hc/pix4dcapture-pro-legacy-product) | Pix4D *processing* names eBee, Sentera, Quantix, Yuneec, Autel EVO, Skydio 2/X2/X10, Wingtra, Delair UX11, ACSL Soten, Freefly, Parrot ANAFI/USA |
| DroneDeploy | https://dronedeploy.com/product/supported-drones | Anzu Raptor RTK (flight). WingtraOne, Skydio X10 and Freefly Astro (processing) |
| ArcGIS Flight (formerly Site Scan) | https://doc.esri.com/en/arcgis-flight/latest/get-started/requirements.html | Freefly Astro, Astro Max, Astro Prime. All others are DJI |
| Dronelink | https://www.dronelink.com/supported-drones | Anzu Raptor. Autel EVO II (unofficial). Parrot not supported |
| UgCS | https://www.sphengineering.com/flight-planning/ugcs-commander | Inspired Flight, Freefly, Watts, any PX4/ArduPilot MAVLink aircraft. Acecore, Autel, Yuneec, WISPR (**unverified**) |
| Litchi | https://flylitchi.com/drones | DJI plus SkyRover X1 |
| Skydio | https://www.skydio.com/developer-tools | X10, X10D, X2 through the Cloud API |
| Auterion | https://auterion.com/product/powered-by-auterion/ | Freefly Astro, Censys Sentaero 5, DeltaQuad Evo, Avy Aera, Acecore Zoe, Lucid Bots Sherpa |
| ArduPilot RTF | https://ardupilot.org/copter/docs/common-rtf.html | Holybro S500/X500/X650, Hexsoon EDU450/650, CUAV X4, ARACE Angel, 3DR Quad Zero |
| PX4 complete vehicles | https://docs.px4.io/main/en/complete_vehicles/ | ModalAI Starling 2, DroneBlocks DEXI 5, PX4 Vision Kit, Holybro Kopis 2, Crazyflie 2.1 |

**What the lists show:** the non-DJI aircraft with the most third-party mapping support are Freefly Astro (DroneDeploy, ArcGIS Flight, UgCS, Auterion), Anzu Raptor (DroneDeploy, Dronelink), Inspired Flight (UgCS), Skydio X10 and Wingtra.

## 4. Small consumer, prosumer, training and compact enterprise drones (integrated camera, under about 5 kg)

These are DJI prices at Adorama on 2026-12-18, since DJI's own US store lists no drones. All DJI and Autel aircraft are not NDAA-compliant, not Blue and made in China, and run proprietary flight control. "Legal" below means the model received FCC authorization before 2025-12-22 and can still be sold.

| Model | US status | Price (source, date) | Weight | NDAA/Blue/CN | Payload | Flight control / SDK | Mapping software | Battery | Link |
|---|---|---|---|---|---|---|---|---|---|
| DJI Mini 5 Pro | Legal, but not officially launched in the US. Has LiDAR, so exposed to Docket 26-189 | $959 Fly More with RC-N3. $999–1,089 with RC 2 (Adorama). $759 base (DroneXL) | <250 g (UV) | N/N/Y | Fixed 1" 50 MP | Proprietary | DJI Fly waypoints | Proprietary smart | https://www.dji.com/mini-5-pro |
| DJI Mini 4 Pro | No new units (used only at Adorama, discontinued at B&H) | was $759 | 249 g | N/N/Y | Fixed | Proprietary; MSDK (UV) | DJI Fly; Dronelink (UV) | Smart | https://www.dji.com/mini-4-pro |
| DJI Mini 3 | Legal, in stock | **$465 with RC** (Adorama) | 248 g | N/N/Y | Fixed 1/1.3" | MSDK v5 (UV) | Dronelink / DroneDeploy via MSDK (UV) | Smart | https://www.dji.com/mini-3 |
| DJI Mini 4K | Legal; stock being cleared | ~$299 (UV) | <249 g | N/N/Y | Fixed | Proprietary | None | Smart | https://www.dji.com/mini-4k |
| DJI Neo / Neo 2 | Legal (Neo is *not* in the toy exemption) | Neo $159, $268 with RC-N3. Neo 2 $259, low stock (Adorama) | 135 g / ~151 g | N/N/Y | Fixed | Proprietary | None | Smart | https://www.dji.com/neo |
| DJI Flip | Legal | $545.99 Fly More with RC 2, backordered to 2027-02 | 249 g | N/N/Y | Fixed | Proprietary | None | Smart | https://www.dji.com/flip |
| DJI Air 3 / Air 3S | Legal | Air 3 $1,099. Air 3S $1,099; Fly More $1,399 | 720 g | N/N/Y | Fixed dual | Proprietary | DJI Fly waypoints | Smart | https://www.dji.com/air-3s |
| DJI Mavic 4 Pro | Legal, through importers | $3,999 Creator Combo | ~1,063 g (UV) | N/N/Y | Fixed triple | Proprietary | DJI Fly | Smart | https://www.dji.com/mavic-4-pro |
| DJI Avata 2 / Avata 360 | Legal (the 360 was authorized 2025-11-19) | Avata 2 $619–814 combo, backordered. Avata 360 $719, Fly More $979 | 377 g | N/N/Y | Fixed | Proprietary | None | Smart | https://www.dji.com/avata-2 |
| DJI Lito 1 / X1 (2026) | **Not legal in the US** | n/a | <249 g | N/N/Y | n/a | n/a | n/a | n/a | https://dronexl.co/2026/04/23/dji-lito-x1-and-lito-1-launch-globally/ |
| **DJI Matrice 4E** | Legal, in stock | **$5,099** | 1,219 g (MTOW 1,420 g) | N/N/Y | Fixed 4/3" wide + tele + LRF; E-Port PSDK accessories | MSDK + PSDK | DJI Pilot 2, Terra, FlightHub 2; DroneDeploy (UV) | 4S Li-ion, 99.5 Wh smart | https://enterprise.dji.com/matrice-4-series/specs |
| DJI Matrice 4T | Legal; thermal, so exposed to 26-189 | $6,899 | 1,219 g | N/N/Y | Fixed wide/tele/640 IR/LRF | Same as 4E | Pilot 2 | Same as 4E | same |
| DJI Matrice 4TD / 4D (dock airframes) | Legal; exposed to 26-189 | 4TD $7,640; 4D $4,999 | ~1.85 kg (UV) | N/N/Y | Fixed | MSDK/PSDK | FlightHub 2, Dock 3 | Smart | https://enterprise.dji.com/matrice-4d-series |
| **DJI Mavic 3M (Multispectral)** | Legal, sold new | **$5,729 with RC** | ~951 g (UV) | N/N/Y | Fixed RGB + 4-band MS + sunlight sensor | MSDK/PSDK | Pilot 2, Terra, SmartFarm; Pix4Dfields (UV) | Smart, 100 W hub | https://enterprise.dji.com/mavic-3-m |
| DJI Mavic 3E / 3T | Discontinued; remaining stock only | 3E ~$4,599 (UV) | ~915 g | N/N/Y | Fixed | MSDK | Pilot 2, DroneDeploy, Pix4D, Site Scan | Smart | https://www.dslrpros.com/dji-mavic-3-thermal-care-basic.html |
| Autel EVO II Pro V3 | Legal (authorized before the ban) | $2,099 Rugged; $2,999 RTK (Adorama) | ~1.19 kg | N/N/Y | Fixed 1" 6K | Autel MSDK | Autel Explorer; third-party (UV) | Smart | https://shop.autelrobotics.com/ |
| Autel EVO II Dual 640T V3 | Legal; thermal (26-189) | $4,799; $5,799 RTK | ~1.19 kg | N/N/Y | Fixed IR + EO | Proprietary | Autel Enterprise | Smart | same |
| Autel EVO Max 4T / 4N | Legal; thermal | 4T $5,199–5,299. 4N $11,191 bundle, backordered | 1,665 g | N/N/Y | Fixed wide/zoom/IR/LRF | Autel SDK; Android controller | Autel Enterprise | 4S hot-swap, proprietary | https://www.autelpilot.com/products/autel-robotics-evo-max-4t |
| Autel EVO Lite 6K Enterprise | Line discontinued 2025-07 | $2,059, backordered | ~866 g | N/N/Y | Fixed | Proprietary | Autel | Smart | https://blog.dronetrader.com/autel-evo-lite/ |
| SkyRover X1 / S1 / V1 | Legal for now; maker is named in the FCC's proposed ban on DJI proxy brands | X1 $413, Fly More $489. S1 $299–389. V1 $879 (Adorama) | <249 g | N/N/Y | Fixed | Proprietary | Litchi supports X1 | Smart | https://dronexl.co/2026/04/09/skyrover-stay-in-us-dji-ties-questions/ |
| Specta Mini / Air (Cogito) | Proxy-brand risk | Mini ~$209 (UV) | <249 g | N/N/Y | Fixed | Proprietary | None | Smart | https://dronedj.com/2026/07/21/amazon-dji-drone-alternatives-fcc/ |
| **Skydio X10** | Blue (added 2026-07-08) | Quote. Starter kit with VT300-L $21,000 (Adorama, backordered). Resellers $15–20k | ~2.1 kg (MTOW 2.75 kg) | Y/Y/N | Sensor package chosen at purchase (VT300-Z or VT300-L) + 4 accessory bays | Proprietary; Skydio Cloud API | Skydio 3D Scan; DroneDeploy processing | Li-ion 154 Wh, proprietary; 230 W dual charger | https://www.skydio.com/x10/technical-specs |
| Skydio X10D / R10 | Blue | X10D ~$16k (UV). R10 quote | 2.1 kg / 785 g | Y/Y/N | Fixed | X10D: MAVLink | ATAK / 3D Scan | Proprietary | https://www.skydio.com/x10d |
| **Parrot ANAFI Ai** | Legal | **$5,350** (Drone Nerds, reserve, 2–4 weeks) | 898 g | Y (claimed, UV)/N/N | Fixed 48 MP | **Open:** Air SDK, Ground SDK, Olympe, Sphinx simulator | FreeFlight 7 photogrammetry; PIX4Dcloud | LiPo 6,800 mAh, proprietary; USB-C | https://www.parrot.com/us/drones/anafi-ai |
| Parrot ANAFI USA (GOV/MIL) | End of life at Drone Nerds; reportedly removed from the Blue list 2026-12-12 (UV) | $7,000, out of stock; GOV ~$14k (UV) | ~500 g | Y/?/N | Fixed zoom + thermal | Ground SDK | FreeFlight 6 | Smart | https://www.parrot.com/us/drones/anafi-usa |
| Parrot ANAFI UKR (GOV) | Blue | $16,910 (Adorama; now "Contact Us") | 959 g | Y/Y/N | Fixed day/night/IR | Air SDK (UV) | FreeFlight 8 | Proprietary | https://www.dronenerds.com/products/parrot-anafi-ukr-drone |
| Teal 2 / Red Cat Black Widow | Blue | Quote. Black Widow $26,758 (UV, Advexure) | 1.25 / 1.93 kg | Y/Y/N | EO/IR | MAVLink; PX4 (UV) | ATAK | Proprietary | https://advexure.com/products/red-cat-black-widow-srr-drone-system |
| Anzu Raptor / Raptor T | DJI-licensed design; FCC proposes a ban (DA 26-832); reportedly discontinued | Raptor launched at $5,099. Raptor T RTK $8,099 (UV) | ~920 g | Disputed/N/partly | Fixed | Proprietary | **DroneDeploy, Dronelink** | Proprietary | https://docs.fcc.gov/public/attachments/DA-26-832A1.pdf |
| BRINC Lemur 2 | US-made | Quote; ~$10–20k (UV) | 1.5 kg | Y (claimed)/N/N | Fixed 4K + thermal + LiDAR | Proprietary | n/a | Proprietary | https://brincdrones.com/lemur-2/ |
| Vantage Vesper / Trace | Blue | Vesper ~$6,900–8,490 (UV). Trace $11,999 bundle (UV) | 597 g / ~160–215 g | Y/Y/N | Fixed EO/IR | Proprietary; MAVLink (UV) | ATAK | Proprietary | https://www.maverickdrone.com/es/products/trace-2-4ghz-uav-bundle-inspection |
| **ModalAI Starling 2 / 2 Max** | US-assembled; not Blue | Starling 2 from $2,950 (UV). 2 Max $3,200–4,200 (ModalAI pages conflict) | 280 g / 500 g | Y (claimed)/N/N | Fixed nav cameras; VOXL 2 | **Open: PX4, MAVLink, ROS** | QGroundControl | Li-ion | https://www.modalai.com/products/starling-2-max |
| ModalAI Stinger Vision FPV | Blue (2026-07-10) | $2,800–3,400 (pages conflict) | 575 g | Y/Y/N | Fixed | PX4 on VOXL 2 | n/a | Standard LiPo (UV) | https://www.modalai.com/collections/drones |
| ACSL SOTEN | Japan-made; not Blue | Bundle Plus $11,250. Thermal bundle $23,840 (Adorama) | 1.72 kg (MTOW 2.0 kg) | Y/N/N | **Camera swaps in one touch:** 20 MP / zoom / IR / multispectral | Proprietary (MAVLink) | TAKEOFF app; Pix4D processing | 94 Wh smart Li-ion | https://www.adorama.com/acssotenbubu.html |
| HoverAir X1 / X1 Pro / ProMax | Legal (older models) | $240 / $679 / $700, backordered | 125–192 g | N/N/Y | Fixed | Proprietary | None | Smart | https://hoverair.com/ |
| Potensic Atom / Atom 2 | Legal. Atom 3 is **not** legal in the US | $270 ($350 Fly More) / $320 ($440 Fly More), backordered | <249 g | N/N/Y | Fixed 3-axis | Proprietary | None | Smart | https://potensic.com/ |
| Holy Stone HS720G etc., Snaptain P40/P30 | Probably legal (UV) | **Prices not verified** (retailer sites blocked) | n/a | N/N/Y | Fixed | Proprietary | None | n/a | holystone.com · snaptain.com |
| **VEX AIR** | FCC Conditional Approval 2026-06-04 | $699 kit (UV) | UV | UV/N/foreign-made | Modular mission modules | **VEXcode AIR (Blocks/Python) + simulator** | n/a | 900/1,200 mAh packs | https://kb.vex.com/hc/en-us/articles/38749895688340-Features-of-the-VEX-AIR-Drone |
| Easy Aerial Sparrow, Orqa MRM2 | Blue / defense FPV | Not published | n/a | Y | n/a | n/a | n/a | n/a | https://ezaerial.com/ |

## 5. Workhorse multirotors with swappable payloads, and heavy lift

| Model | Type | Price (source) | Empty / MTOW | Max payload | Under 55 lb? | NDAA/Blue/CN | Payload interface; payloads | Flight control | Mission software | Batteries / charger | Link |
|---|---|---|---|---|---|---|---|---|---|---|---|
| DJI Matrice 350 RTK | quad | **Discontinued.** Leftover stock $7,630 (Global Drone HQ) | 6.47 / 9.2 kg | 2.7 kg | Y | N/N/Y | DGC 2.0 (single/dual/up), E-Port, SkyPort V2; L2, P1, H30T | Proprietary | Pilot 2, Terra, FlightHub 2, MSDK apps | 2× TB65 smart; BS65 | https://enterprise.dji.com/matrice-350-rtk |
| **DJI Matrice 400** | quad | ~$10,450 list, no batteries. DSLRPros $9,800 sale. TB100 ~$1,892, BS100 ~$1,925 (UV) | 9.74 kg with battery / 15.8 kg | 6 kg | Y | N/N/Y | 4× E-Port V2, SkyPort V3/X-Port; L3, L2, P1, H30T | Proprietary | Pilot 2, Terra | 1× TB100 977 Wh; BS100 | https://www.dslrpros.com/products/dji-matrice-400 |
| DJI FlyCart 30 | coax octo, cargo | $20,560 (Target); B&H "no longer available" | ~42.5 / 95 kg (UV) | 30–40 kg | **No, 44807** | N/N/Y | Cargo box / winch | Proprietary | DeliveryHub | 2× DB2000 | https://altitudehobbies.com/products/dji-flycart-30-delivery-drone-system |
| DJI FlyCart 100 | coax octo | **Not sold in the US** | 55 / 170 kg | ~80 kg | No | N/N/Y | n/a | n/a | n/a | n/a | https://uavcoach.com/dji-flycart-100/ |
| **Inspired Flight IF800 Tomcat** | quad | IFT shop $26,500 sale / $29,500 regular (sold out). Kits $37,070 (Herelink + LR1) to $54,250 (GS-ONE + Sentera 6X) | 8.5 kg with batteries / 11.5 kg | 3.0 kg | Y | Y/**Y**/N | Smart Dovetail (Freefly-compatible); Sony LR1, Gremsy VIO F1, Sentera 6X/65R, ROCK R3, GeoCue, MicaSense | **ArduPilot**, Cube Orange+ | GS-ONE or Herelink GCS; UgCS, QGC, Mission Planner | 2× IB388 smart 6S 17 Ah, hot-swap. Set $1,500, kit $4,000 | https://shop.inspiredflight.com/products/if800-tomcat |
| **Inspired Flight IF1200 / IF1200A** | hex | IFT $34,000 sale / $39,000 regular (sold out; "from $28,500"). $29,000 Herelink (Adorama) to $37,500 GS-ONE (Drone Nerds). $49,745 with GS-ONE + LR1 (DSLRPros, Dec 2) | 16.3 kg with batteries / 24.9 kg (54.9 lb) | 8.6 kg | **Y, just** | Y/**Y**/N | UPI 2.1/3.0 + Smart Dovetail + rails; GeoCue TV641, EchoONE, iXM-100, LR1, VIO | ArduPilot, Cube Orange+, dual Here4 | Same as IF800 | 2× 12S 16 Ah smart LiPo; TA3000. Set $2,250, kit $5,900 | https://shop.inspiredflight.com/products/if1200 |
| **Freefly Astro Max** | quad | **$28,995 NDAA/Blue** (Doodle Labs radio). $22,995 non-NDAA (Herelink). Batteries and charger extra | 3.52 / 8.7 kg | 3.0 kg | Y | Y/Y (FlightBrief; Nebli copy disagrees, so verify)/N | Smart Dovetail; LR1, Flux L1/O1/H1, VIO F1, Sentera 6X, Hovermap ST-X | **Auterion PX4** (Skynode) | **ArcGIS Flight, DroneDeploy (processing), UgCS**, Auterion Mission Control | 2× SL8-Air 6S 157 Wh; SL8 fast charger | https://store.freeflysystems.com/products/astro-max-ndaa-blue |
| Freefly Alta X Gen2 | quad, heavy | $39,650; Essentials kit $45,985 | 11.2 / 34.9 kg (76.9 lb) | 15.1 kg | **No, 44807** (unless lightly loaded) | Y/Y (Alta X Gen2 and Blue package)/N | Smart Dovetail + Pixhawk payload bus; LR1, YellowScan, GeoCue, Headwall | Auterion PX4 | AMC | 2× Tattu Plus 12S 16 Ah | https://store.freeflysystems.com/products/alta-x-gen2 |
| Harris Aerial Carrier H6 Electric | hex | Quote only | MTOW "55 lb" | 8 kg | Borderline (must be configured under 55 lb) | Y/Y (2026-06-05)/N | Quick-release; Phoenix LiDAR, LR1, MicaSense | ArduPilot, Cube Orange | Herelink, MAVLink tools | 2× 12S 16 Ah smart; 48 min | https://advexure.com/pages/harris-aerial-h6-electric |
| Harris H6 Hybrid / H6HL | hex | Quote | H6HL 55 / 95 kg | 8 / 40 kg | Hybrid UV; H6HL **No** | Y/Y/N | Same | ArduPilot | Same | Hybrid: 2.4 kW EFI generator, 240 min | https://harrisaerial.com |
| Ascent (Robinson) Spirit | coaxial | Core $13,999 (Drone Nerds); kits by quote | 1.8 kg core / 6.1 kg | 3 kg, top and bottom | Y | Y/Y/N | Ascent mounts | Pixhawk Cube (MAVLink) | QGC, UXV, Auterion | 12S Li-ion, proprietary; 58 min | https://dronenerds.com/products/ascent-aerosystems-spirit-uav-core-k257-dronenerds |
| Ascent NX30 / SPARTAN | coaxial | Quote | 3.6 / 13.6 kg | 6.9 kg | Y | Y/N/N | Modular | Pixhawk Cube | Same | 12S Li-ion | https://unmannedsystemstechnology.com/wp-content/uploads/2022/04/2025-NX30-Platform-Specs_Feb-FINAL.pdf |
| Draganfly Commander 3XL | quad | From $23,495 | 15 / 25 kg (55.1 lb) | 10 kg | Borderline | Y (claimed)/N/N | Swappable (UV) | Cube (UV) | UV | 2× 16 Ah | https://draganfly.com/commander-3-xl/ |
| Vision Aerial Vector / SwitchBlade-Elite | hex / tricopter | Vector $20,950. SwitchBlade-Elite $13,990 (resellers); RobotLAB ag pack with Altum-PT by quote | n/a | 5 / 2 kg | Y | Y (claimed, Montana)/N/N | Tool-free swap | UV | Flight Deck (no subscription) | 2 packs; 40–50 min | https://shop.frontierprecision.com/?p=6275 |
| Acecore Noa / Zoe | hex / quad | Noa from €30,900 (~$32,850); Zoe no price | Noa MTOW 36.8 kg | 20 / ~5 kg | Noa **No** | Y (claimed)/N/N (NL) | Side panel I/O | Auterion (Zoe) | UV | UV | https://dronexl.co/2025/10/17/acecore-noa-heavy-lift-drone |
| Easy Aerial SAMS-T | tethered | Quote | 16 kg system | 3.5 kg | Y | US-made; Osprey/Sparrow are Blue | Multi | UV | UV | Tether | https://ezaerial.com/ |
| **Holybro X650 dev kit** | quad, open trainer | **$899** (Holybro) | n/a | ~3–4 kg | Y | N/N/Y | Open rails | **PX4 or ArduPilot**, Pixhawk 6C/6X | QGC / Mission Planner | Your own 6S LiPo | https://holybro.com/products/x650-development-kit |
| **Holybro X500 V2 dev kit** | quad, open trainer | **$508+** (Holybro) | n/a | small | Y | N/N/Y | Rails | PX4 / ArduPilot | QGC / Mission Planner | Your own 4S LiPo | https://holybro.com/products/px4-development-kit-x500-v2 |
| Gone or not buyable | n/a | Watts Innovations closed 2024-07. Sony Airpeak S1 sales ended 2025-03. Teledyne FLIR SIRAS last buy 2025-08. Harris H4C ships 2027 | | | | | | | | | |

### Payloads (price each separately)

| Payload | Type | Price (source) | Fits | NDAA / origin | Link |
|---|---|---|---|---|---|
| DJI Zenmuse L3 | LiDAR + dual 100 MP | $17,400–17,499 | M400 only | N / CN | https://altitudedrones.com/collections/dji-payload-sensors |
| DJI Zenmuse L2 | LiDAR + 20 MP | $12,430–14,499 | M300/M350/M400 | N / CN | same |
| DJI Zenmuse P1 | 45 MP full-frame mapping camera | $6,250–7,630 | M300/M350/M400 | N / CN | same |
| DJI Zenmuse H30T | zoom/thermal/LRF | $9,460–14,299 | M300/M350/M400 | N / CN | same |
| Sony ILX-LR1 | 61 MP body | $2,950 body only. $10,529 as Trinity payload | Via integrators | Japan | https://www.dpreview.com/news/7855515647 |
| Freefly LR1 payload | LR1 + gimbal + lens | $8,745 | Astro, Alta X | Blue kits | https://store.freeflysystems.com/products/lr1-payload |
| Gremsy VIO F1 | EO/IR gimbal | $13,599–13,827 | Smart Dovetail (Freefly, IF) | Y | https://volatusdrones.com/products/gremsy-vio-f1-for-astro-alta-x-gen2 |
| **MicaSense RedEdge-P** | 5-band MS + pan | **$8,395–8,495** | Generic / SkyPort / Wingtra / Trinity | US | https://dronefly.com/products/micasense-rededgep |
| MicaSense Altum-PT | MS + thermal | $15,495–15,995; $17,944 with SkyPort | Generic | US | https://www.dslrpros.com/products/micasense-altum-pt |
| **Sentera 6X** | Multispectral | $9,750 sensor only. $13,925 with Smart Dovetail gimbal | Astro, IF800 | US | https://store.freeflysystems.com/products/sentera-6x-sensor-with-gimbal-smart-dovetail |
| Sentera 65R | 65 MP RGB | Quote; M350 package $39,900 | IF800, DJI | US | https://globaldronehq.com/collections/sentera |
| ROCK R3 V2 / R3 Pro V2 / Ultra | LiDAR | $20,000 / $27,000 / $49,995 | M350 SkyPort, IF800, Alta | **Not NDAA** (per ROCK) | https://rockrobotic.com/compare-products/ |
| Freefly Flux L1 / O1 | LiDAR (Livox) | L1 $13,995; O1 is the NDAA version | Astro | L1 not NDAA | https://store.freeflysystems.com/products/flux-l1 |
| Emesent Hovermap ST-X | SLAM LiDAR | $26,000 Astro kit. $70,310 Astro Max autonomy bundle | Astro, DJI | Australia | https://advexure.com/products/emesent-hovermap-st-x-astro-kit |
| GeoCue TrueView 641 | NDAA LiDAR | Quote; IF1200 + TV641 kit $110,250 | IF1200 | Y | https://shop.inspiredflight.com/collections/all |
| Teledyne EchoONE | LiDAR | Quote; IF1200 kit $126,250 | IF1200 | UV | same |
| Phase One iXM-100 / P5 | 100/128 MP | iXM-100 $45,300–67,000; P5 quote | IF1200, Alta X, DJI | Denmark | https://dronenerds.com/products/phase-one-100mp-camera-ixm-100-72187-phase-one |
| YellowScan Mapper+/Navigator/Surveyor Ultra | LiDAR | Call for price | Multi | France | https://shop.frontierprecision.com/product/yellowscan-surveyor-ultra-3-yssvkit30-integrated-system/ |

## 6. Spray and spread drones

Every spray drone needs Part 137 and a §107.36 exemption. "Under 55 lb?" asks only whether it can avoid a §44807 exemption. "CA" means it holds an FCC/DoW Conditional Approval.

| Model | Tank gal [spreader] | MTOW | Under 55 lb? | Price (source) | NDAA/Blue/CN | Flight control / software | Batteries & charging | FCC status | Link |
|---|---|---|---|---|---|---|---|---|---|
| **Hylio Pegasus HYL-30** | 2.5 [4 gal / 21 lb] | **54.99 lb** | **Yes** | Starts $15,999. Bundle $27,045 (pre-order, Apple Farm Service; unavailable at Drone Spray Pro) | Y/N/N (Texas) | Hylio; AgroSol GCS on GroundLink | 12S 16 Ah LiPo; 9 kW charger, 100–240 V | US-made | https://www.hyl.io/pegasus |
| **Hylio Ares HYL-150** | 13 [20 gal / 110 lb] | 220 lb | No | Starts $44,450. **$45,999 bundle** with 3 batteries, charger and RTK. Extra battery $2,550 | Y/**Y** (only Blue sprayer)/N | Same as Pegasus | 18S 30 Ah; 9 kW dual charger | US-made | https://www.hyl.io/ares |
| Hylio Atlas HYL-300 | 30 [50 gal] | UV | No | Starts $59,999; bundle $64,998 | Y/N/N | Same | 6× 18S 30 Ah, 2 per flight | US-made | https://www.hyl.io/atlas |
| Hylio AG-272 / AG-230 | 18 / 8 | 223 lb | No | ~$56k / ~$31k; legacy dealer stock | Y/N/N | AgroSol | LiPo | US | https://www.agdronereport.com/spray-drones |
| **DJI Agras T25** | 5.3 [55 lb] | 115 lb | No | $12,999.99–13,500 | N/N/Y | Proprietary; DJI Ag / SmartFarm | DB800; C8000 or D6000i generator | Authorized before cutoff | https://ag.dji.com/t25 |
| **DJI Agras T25P** | 5.3 [55 lb] | 117 lb | No | $12,399 airframe + remote, no battery (Talos). $19,895 ready to fly (Drone Spray Pro). $24,999.99 premium, sold out | N/N/Y | Proprietary | DB800 | Authorized 2024-09 | https://ag.dji.com/t25p |
| DJI Agras T40 | 10.6 | UV | No | $19,999 drone only (remaining stock) | N/N/Y | Proprietary | Smart | Authorized | https://www.dji.com/t40 |
| DJI Agras T50 | 10.6 [110 lb] | 203 lb | No | $17,999 drone; $19,999 with remote; ~$29,999 full set | N/N/Y | Proprietary | DB1560; C10000 or D12000iE | Authorized | https://ag.dji.com/t50 |
| DJI Agras T55 (2026) | 13.2 [121 lb] | 209–227 lb | No | $13,868 airframe (10–12 weeks). $25,500 basic kit. $31,999.99 premium, sold out | N/N/Y | Proprietary | DB1050/1580; C7000 or D8000iE | Authorized 2025-12-19, three days before cutoff | https://ag.dji.com/t55 |
| DJI Agras T70P | 18.5 | 225–287 lb | No | $29,199.99 full set, sold out | N/N/Y | Proprietary | C12000 needs 380 V 3-phase for 12 kW | Authorized 2025-04 | https://ag.dji.com/t70p |
| DJI Agras T100 | 26.4 [220 lb] | 386 lb | No | $21,818 airframe; $39,999 ready to fly | N/N/Y | Proprietary | DB2160; C12000 or D14000iE | Authorized (the dual-battery variant is not) | https://ag.dji.com/t100 |
| XAG P100 Pro | 13.2 | ~194 lb (UV) | No | $19,008.80 | N/N/Y | XAG One | Smart; GC4000+ | Authorized; XAG grantee code deferred 2026-07-16 | https://www.xa.com/en/p100pro |
| XAG P150 / P150 Max | 18.5 / 21.1 | 276 lb / UV | No | P150 $21,492; $30k kit. Max $19,990 drone; kits $28,900–45,822 | N/N/Y | XAG One | Smart supercharge | Same as P100 Pro | https://xa.com/en/p150/p150specs |
| EAVision J70 / J100 / J150 | 12 / 12–16 / 18.5 | n/a / 254 / 330 lb | No | J70 $26,995. J100 $32,995 "fly all day" (~$20k base). J150 $32,497–40,495 | N/N/Y | Proprietary | Integrated battery; 9 kW cooled charger | Authorized | https://agrispraydrones.com/eavision-j150 |
| Agri Spray Drones AGRI 225 | 22 | UV | No | Not announced; ships early 2027 | N/N/**Y** (built by EAVision) | ASD app | UV | No CA yet | https://agrispraydrones.com/ |
| ABZ Innovation L50 / L30 | 13.2 / 7.9 | 238 lb / UV | No | L50 $37,132 ready to fly. L30 $19,754 aircraft; $34,595 ready to fly (Drone Nerds) | UV/N/N (Hungary) | Proprietary | Li-ion smart | L50 CA 2026-06-12 | https://www.dronenerds.com/collections/agriculture |
| **Elevon Aerial Ag Z30** | 8 [65 lb] | 146 lb (empty 54 lb) | No | **$23,950**, including registration and 44807 petition help | UV/N/assembled in Illinois, ~65% US parts | UV | 14S 30 Ah | CA 2026-05-15 | https://elevonaerialag.com/drones/z30/ |
| Elevon Z50 / Z80 | 13 / 21 | 224 lb | No | $28,950 / $36,950 | UV | UV | 18S 30 Ah | CA | https://elevonaerialag.com/drones/z50/ |
| Ceres Air C20 "Caroline" | 18.5 | UV | No | $40,000 pre-order by 2026-12-31; $42,000 MSRP from 2027-01-01 | UV/N/US with foreign parts | UV | UV | CA 2026-06-22 | https://raptordynamic.com/products/ceres-air-caroline-spray-drone |
| Ceres Air C31 / C40 | 31–40 | 573–616 lb | No | $34,750 platform; $57,998 ready-to-fly kit | UV | UV | UV | CA | https://ceresair.com |
| Revolution Drones I-19 | 19–20 | UV | No | "From $38,999"; $46,250 package; ~$49,500 after tariffs | Claimed/N/~78% US | Revolution | UV | No CA; tariffs apply | https://revolutiondronesusa.com/ |
| Revolution R-32/37/40 | 32–40 | UV | No | From $72,000–75,500 | Claimed | Same | UV | n/a | same |
| Exedy AYRE CX | 13.2 | UV | No | $1,000 reservation; deliveries spring 2027 | UV/N/Michigan | US software | 34 Ah LiPo | CA 2026-07-24 | https://exedydrones.com/products/ |
| Talos T60X | 13.2 | UV | No | $16,999 ready to fly (one dealer, Oct). Sold out at Talos | N/N/likely CN | UV | UV | UV | https://talosdrones.com/collections/talos-t60x |
| Vector HD580 | 18.5 | 309 lb | No | $29,997 sale (list $36,999) | N/N/Y | UV | 18S 38 Ah | Authorized | https://raptordynamic.com/products/the-new-hd580 |
| TTA M4E | 1.3 | **33 lb** | **Yes** | $3,999–5,999, **sold out** | N/N/Y | UV | UV | UV | https://rippingitoutdoors.com/products/tta-m4e-spraying-drone-1-3gal-5l-agricultural-drone-sprayer |
| Pyka Pelican 2 (fixed-wing) | 80 | 1,400 lb | No | **$580,000** ready to fly | UV/n/a/N (Alameda, CA) | Pyka autonomy | 90 kWh swappable | US | https://www.flypyka.com/pelican-2 |
| Rantizo Harvest 100 | UV | UV | No | Undisclosed; sold mainly as a service. Central Valley launch Q1 2027 | Claimed/n/a/N | UV | UV | n/a | https://globalaginvesting.com/rantizo-targets-californias-61-2b-farm-economy-as-harvest-100-launch-spotlights-u-s-built-heavy-lift-drones/ |

**Full-kit cost:** plan on 1.5 to 2 times the airframe price. Flying all day takes 3–4 or more batteries, a 7–14 kW charger, a generator or 3-phase power, an RTK base, a mixing tank and a trailer. A trailer adds roughly $5–20k (UV). DJI's C12000 charger drops to 3 kW on single-phase power.

**Company changes:**
- Guardian Agriculture (SC1) shut down in 2025-08.
- Raptor Dynamic (formerly Hse-UAV) stopped selling XAG on 2026-07-27.
- AgEagle is now EagleNXT and has no spray drone.
- Hylio launched Pegasus, Ares, Atlas and the Photon scout ($13k) at CES 2026.
- Revolution is moving production from Brazil to North Carolina.

**Not found:** Kray, Joyance, LeadingEdge PV40X, "Sky Raider", "Spray Drone USA", "American Ag Drone". The agent's search budget ran out before it could retry these, so they are not confirmed to be gone.

## 7. Fixed-wing and fixed-wing VTOL

DJI makes no fixed-wing aircraft.

| Model | Type | Price (source) | MTOW | Endurance / coverage | NDAA/Blue/CN | Payloads | Flight control | Software | PPK/RTK | Battery | Link |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **WingtraRAY** | VTOL tailsitter | Hardware $23,100, with a software plan required. **PPK bundle $36,500**. PPK + MAP61 $52,300 (Advexure). Add-ons: SURVEY61 $15,800, parachute $10,900, battery set $1,500, charger $970 | 5.2 kg | 59 min; 550 ha with MAP61 | Y/Y (with WingtraPilot BLU)/N (Swiss) | Swappable MAP61, SURVEY61/24, INSPECT, RedEdge-P, LiDAR | Proprietary | WingtraPilot (Essential/Pro/Unlimited); Pix4D, Metashape, DroneDeploy processing | PPK, 3 cm | 2× 99 Wh smart; 200 W dock | https://advexure.com/products/wingtra-wingtraray |
| WingtraOne Gen II | VTOL tailsitter | $21,194–23,273 base kit; probably being replaced by RAY | 4.5 kg | 59 min | Y/Y/N | 42/61 MP RGB, oblique, RedEdge-P, Altum-PT | Proprietary | WingtraPilot | PPK | 99 Wh Li-ion | https://www.adorama.com/wingtra-one-gen-ii-mapping-drone-base-kit-fixed-wing-enterprise/p/wgwopempg2 |
| **Quantum Trinity Pro** | VTOL tilt-rotor | **$21,260 sale** (Blue Skies); $23,790–24,980 (Drone Nerds). Cameras extra, e.g. ILX-LR1 $10,529. Rental $5,000/week | 5.75 kg | 59 min by default (90+ possible); 700 ha | Y/Y/N (Germany) | Quick-lock: RX1R II, ILX-LR1, RedEdge-P, Altum-PT, oblique, Qube 240 LiDAR | Quantum Skynode | QBase 3D | PPK; iBase included | 3 proprietary packs included | https://blueskiesdroneshop.com/products/quantum-systems-trinity-pro |
| EagleNXT eBee X (also eBee Ag) | Fixed-wing, hand launch | Airframe $11,067 (regular $13,500, sold out). Aeria X / S.O.D.A. 3D cameras $4,830 each. Battery $644 | 1.6 kg | 90 min; 220–500 ha | Not claimed/N/N | S.O.D.A., Aeria X, Duet T (RGB + thermal), Duet M (RGB + MS), Sequoia+ | Proprietary | eMotion; Pix4D, DroneDeploy | RTK/PPK option | Proprietary LiPo | https://dronefly.com/products/sensefly-ebee-x-without-payload |
| EagleNXT eBee TAC | Fixed-wing | Conflicting: $7,059 airframe, $12,688 bundle, other listings $20,000–33,925. **Get a written quote** | 1.6 kg | 90 min | Y/Y/N | As eBee X, minus thermal | Proprietary | eMotion | RTK/PPK | Proprietary | https://www.dronenerds.com/collections/drones-enterprise-drones-blueuas/products/sensefly-ebee-tac-without-payload |
| Censys Sentaero BVLOS (S5/S6) | VTOL | Call for price | ~18 lb empty (UV) | 1.2–2 h; 55–90 mi | Y/N/N (US) | Field-swappable LiDAR, cameras | Auterion | CensWise | RTK option | 2 packs | https://www.censystech.com/ |
| DeltaQuad Evo / Evo TAC | VTOL | Quote | 10–11 kg | ~4.5 h; 245–270 km | UV/N/N (NL) | 2 bays: RGB, MS, LiDAR, thermal | Auterion PX4 | Auterion Suite, ATAK | RTK/PPK | 6S 22 Ah semi-solid-state | https://www.deltaquad.com/resources/technical-specifications |
| Event 38 E400 | VTOL | Quote | 20 lb | 90 min | Y/N/N (Ohio) | RX1R II, RedEdge-MX, Altum-PT | ArduPilot (UV) | E38 GCS | PPK in payload | UV | https://event38.com/fixed-wing/e400-vtol-drone/ |
| Event 38 E455 | Heavy VTOL | Quote | Under 55 lb with 7 lb payload; can be over | 2 h | Y/N/N | LR1, Phase One P5, RESEPI LiDAR, Altum-PT | UV | GCS | n/a | n/a | https://event38.com/fixed-wing/e455-vtol-drone/ |
| Atmos Marlyn Cobalt | VTOL tailsitter | Quote; company status UV (site down) | ~7 kg | 210+ ha | UV/N/N (NL) | RX1R II, oblique, Altum | Proprietary | Atmos | PPK | Dual smart | https://www.unmannedsystemstechnology.com/feature/atmos-talks-to-ust-about-the-vtol-fixed-wing-marlyn-cobalt/ |
| Delair UX11 | Fixed-wing | Quote; EU subscription from €1,250/month | ~1.5 kg | ~59 min | UV/N/N (France) | RGB or RGB + IR | Proprietary | Delair | PPK | Proprietary | https://delair.aero/ |
| **Applied Aeronautics Albatross** | Fixed-wing, hand launch | **$7,999 ready to fly** (cameras, batteries and radio extra). Kit $4,600 | 10 kg | Up to 4 h | Partly (assembled in the US; US autopilot +$450)/N/some parts CN | Open bay, 2–4.4 kg | **PX4 / ArduPilot** | QGC / Mission Planner | Add your own | Standard LiPo | https://store.appliedaeronautics.com/albatross-uav-rtf/ |
| Red Cat FlightWave Edge 130 Blue | Tricopter VTOL | ~$10k kit at launch (UV) | ~1.2 kg | 60–125 min | Y/Y/N | EO/IR, mapping array | PX4 | UV | UV | UV | https://www.commercialuavnews.com/security/flightwave-launches-the-edge-130-tri-copter-uas |
| Skyfront Perimeter 8 | Hybrid gas-electric octocopter | From $49,900 | **57 lb, over 55** | 5 h empty | Y/Y/N (Redwood City, CA) | >5 kg bay | ArduPilot / PX4 | QGC / MP | n/a | Gas + battery | https://skyfront.com/perimeter-8/ |
| Helvetis Jabali (new 2026-12) | VTOL | From $80,000 | n/a | ~10 h | n/a/N/N | n/a | n/a | n/a | n/a | n/a | https://dronexl.co/2026/12/11/helvetis-jabali-vtol-drone-starting-price/ |
| JOUAV CW-15 | VTOL | Quote; JOUAV gives $25–60k+ | ~14.5 kg (UV) | 2–3 h | N/N/**Y** | 61 MP, oblique, LiDAR, EO/IR | Proprietary | Eagle Map | Yes | Self-heating | https://www.jouav.com/products/cw-15.html |
| Foxtech Great Shark 330 / Baby Shark 260 | VTOL kits | $9,369–13,179 / $8,479–9,869 (Foxtech store; the Pro page says China-only sales) | 24 / ~12 kg | ~2 h | N/N/**Y** | Foxtech cameras | ArduPilot, Cube Orange | Mission Planner | RTK option | Standard 6S LiPo | https://store.foxtech.com/uav/vtol |
| Autel Dragonfish Standard / Pro | Tilt-rotor VTOL | $90,250 / $211,300 list | 19 kg (Pro) | ~3 h | N/N/**Y** | EO/IR gimbals | Proprietary | Autel | n/a | 822 Wh smart | https://www.maverickdrone.com/products/dragonfish-pro-series |
| Defense or not for sale | n/a | Quantum Vector AI/Twister, eBee VISION ($42–45k), VXE30, Penguin C (90 lb), P5 Transwing, AV Puma; Quantix Recon ended 2023 | | | | | | | | | |

### Low-cost fixed-wing trainers (all made in China; fine for stick-and-rudder and ArduPilot labs)

| Model | Price (source) | Flight control | Notes | Link |
|---|---|---|---|---|
| Heewing T1 Ranger VTOL PNP | $406.99 (Race Day Quads) | FX-405 (ArduPilot target) | Radio and LiPo not included | https://www.racedayquads.com/products/heewing-pnp-t1-ranger-vtol-twin-motor-wing-grey-choose-version |
| Heewing T2 Cruza VTOL PNP | $771 with case; fixed-wing version ~$339–354 | FX-405 T2 + GPS | | https://nextfpv.com/products/hee-wing-t2-cruza-vtol-pnp-with-carrying-case |
| Volantex Ranger 2000 PNP | $219.99 | Add your own (Kakute H743-Wing $73 or Pixhawk 6C $199) | 2 m pusher | https://www.hobbyzone.com/products/volantexrc-ranger2000-pnp-2000mm-rc-glider-fpv-rc-aircraft-5ch-78.7''-75708 |
| X-UAV Mini Talon | $301.98 kit (UV) | Add your own | V-tail | https://rcbuying.com/?p=42587 |
| E-flite Apprentice STS 1.5 m RTF | $369.99 (Horizon) | SAFE stabilization | Transmitter, smart LiPo and charger included | https://www.horizonhobby.com/product/apprentice-sts-1.5m-rtf-basic-smart-trainer-with-safe/EFL370001.html |
| HobbyZone AeroScout S 2 RTF | $249.99–269.99; $399.99 with RealFlight | SAFE | | https://www.horizonhobby.com/product/aeroscout-s-2-1.1m-rtf-basic-with-safe/HBZ380001.html |

## 8. Gaps and next steps

- **Prices not found:** Holy Stone and Snaptain; Harris, Censys, DeltaQuad, Event 38, Atmos and Delair (quote only); Phase One P5; YellowScan; spray trailers and generators alone. Most quote-only US and Blue makers need a written quote, ideally through state or GSA contracts.
- **Conflicts to resolve:** Freefly Astro Max Blue status (FlightBrief says yes, Nebli says no); eBee TAC price ($7k–34k listings); Parrot ANAFI USA possibly removed from Blue on 2026-12-12; ModalAI price pages disagree.
- **Not checked:** Rotor Riot / Unusual Machines training quads, CUAV kits, Autel Alpha/Titan, Inspired Flight's mission-software list, California procurement rules beyond the failed bills.
- **Watch:** a final order in FCC PS Docket 26-189, which would hit spray, thermal, LiDAR and 55 lb+ foreign drones, and the Blue/domestic exemption that runs to 2028-01-01.
- **Not done:** saving each manufacturer's spec sheet and promo material as its own Markdown file. This survey links each product page instead. A later pass could add per-aircraft pages, starting from these tables and the CSV from ndaacompliantdrones.com.
- **Later phase (not started):** a database agents can read and write, with a website viewer.
