# Drone survey part 4: software, simulators, batteries, fire safety and peer college fleets (2026-12-18)

Wave 2 of the market survey, by a Claude research agent on 2026-12-18. Prices are USD, read 2026-12-18 unless dated otherwise. **UV** means unverified. The agent hit its web-search limit during the peer-program section. The repository's existing wiki pages [Mission Planning Software](../../wiki/topics/mission-planning-software.md) and [Photogrammetry Software](../../wiki/topics/photogrammetry-software.md) cover the same tools from the teaching side.

## 1. Processing software (photogrammetry, LiDAR, ag)

| Product | Commercial price | **Education price** | Notes |
|---|---|---|---|
| PIX4Dmatic (new tiers since 2026-01) | Analyst $2,061/yr; Standard $3,591/yr; Pro $4,491/yr | **Pro edu $1,100/yr or $2,200/3 yr**, floating, one device at a time. 25-seat Classroom price UV | Works with any aircraft. https://pix4d.com/pricing/pix4dmatic-educational |
| PIX4Dmapper | $3,990/yr | **$1,000/yr**. A 25-device perpetual student license is €5,430 at an EU reseller | https://pix4d.com/pricing/pix4dmapper-educational |
| PIX4Dfields | $1,592/yr | **$650/yr or $1,300/3 yr** | Multispectral ag. https://pix4d.com/pricing/pix4dfields-educational |
| PIX4Dcatch (iOS) | Pro $1,431/yr | Not published | Ground scanning with a phone |
| Pix4D education terms | n/a | Student, Professor and Classroom (25-seat) licenses, free course material, 50% off training. Prices rose 2026-01-05 | https://www.pix4d.com/education |
| **Agisoft Metashape** | Pro $3,499; Standard $179 (perpetual) | **Pro edu $549; Standard edu $59** (node-locked). Floating edu by quote | Any aircraft; LiDAR and multispectral too |
| **RealityScan 2.0** (formerly RealityCapture) | Free under $1M revenue | **Free for students and educators** | https://www.realityscan.com |
| **WebODM / OpenDroneMap** | Free; Windows installer $64–149 one-time | Same | Lightning cloud $24–99/mo |
| DJI Terra | Ag $300/yr; Standard $1,850/yr or $5,280 permanent; Flagship $3,700/yr or $10,580 | **Education 10-device $3,240** (Advexure; likely permanent, UV; limited to fewer than 500 photos per project) | Still sold in the US; best with DJI data. https://advexure.com/products/dji-terra-pro-education |
| **ArcGIS Drone2Map** | Standard $1,750/yr; Advanced $3,500/yr (Idaho state contract) | **Standard is free under the Esri Education Institution Agreement**; Advanced edu by quote | Any aircraft. https://community.esri.com/t5/education-blog/arcgis-drone2map-education-program-updates/ba-p/1197525 |
| ArcGIS Reality | Desktop $20,000/yr; Studio $9,500/yr | By quote; not in the Education Institution Agreement | A cheaper Reality Mapping user extension since 2026-05 |
| Site Scan for ArcGIS | Access $515/yr; Operator $5,150/yr; 25k images $15,500 | By quote | DJI-centric flight app |
| ArcGIS Flight | Free iPad app; needs a Mobile Worker user type or Site Scan Operator license | Probably covered by Cuesta's Esri agreement (UV) | Mainly DJI |
| DroneDeploy | Flight & Analysis $4,188/yr; Ag Lite $1,908/yr | Discounts through DroneDeploy.org; amount not published | UC Santa Cruz's CIDER program uses it |
| Propeller | Quote; ~$5–10k per site per year (UV); AeroPoints $999/yr | n/a | n/a |
| Virtual Surveyor | Free to €210 | n/a | Any aircraft |
| LiDAR360 (GreenValley) | Framework $4,300 (1 yr); modules $2,100 each | n/a | LiDAR data from any brand |
| **Terrasolid** | TerraScan €5,700 perpetual or €1,710/yr | **Academic subscriptions: TerraScan €855, TerraMatch €810, TerraModeler €540** | LiDAR data from any brand |
| QGIS | Free | Free | n/a |

## 2. Flight, mission and fleet apps

| App | Price | Aircraft supported |
|---|---|---|
| **UgCS** | PRO $1,090, EXPERT $1,890 (LiDAR), ENTERPRISE $2,790, perpetual per user; no education license listed | DJI + MAVLink (ArduPilot/PX4). The strongest third-party planner for non-DJI aircraft. https://shop.sphengineering.com/pages/ugcs-license-types-pricing |
| QGroundControl / Mission Planner | Free | PX4 / ArduPilot (most open NDAA airframes) |
| Auterion Mission Control | Quote | Auterion aircraft (Freefly Astro) |
| Dronelink | Hobbyist plan is one-time and allowed for education; Pro ~$18–36/mo (UV) | Mainly DJI |
| Litchi | $24.99–39.99 one-time; Pro $199/yr | DJI only (newer models need Litchi Pilot) |
| AirData UAV (fleet, logs) | Free to $164.89/yr | DJI, Skydio, Autel and others |
| DroneLogbook | ~$7–25 per user per month (UV) | Any aircraft |
| Measure Ground Control | Probably discontinued (UV) | n/a |
| Aloft (LAANC) | Free for individuals; enterprise price by quote | Any aircraft |

## 3. Simulators

| Simulator | Price | Notes |
|---|---|---|
| **RealFlight Evolution + InterLink DX** | **$199.99** one-time (Horizon) | Used at Mt. SAC |
| **Zephyr** | **Education: $200 per student per year**. Business $700 per license per year | Instructor dashboard. Runs on Windows and Mac, not Chromebooks. Needs Xbox or PlayStation controllers |
| DJI Flight Simulator Enterprise | ~$1,350, listed as discontinued at GetFPV | Probably end of life in the US; skip |
| Liftoff / VelociDrone / DRL | $10–20 each | FPV only |

## 4. Batteries and fire safety

Every pack in this table is a proprietary smart battery except the IF1200A's off-the-shelf Tattu pack. Packs over 100 Wh ship as hazmat, which lengthens lead times.

| Aircraft | Pack | Price |
|---|---|---|
| Inspired Flight IF800 | IB388 smart | **$1,500 for 2**. Kit of 4 batteries + 2 chargers + case: $3,400–4,000 |
| Inspired Flight IF1200A | **Tattu Plus 12S 16 Ah** (an off-the-shelf part) | Set of 2: $1,900–2,250. Single pack $742–839 from battery retailers |
| Freefly Astro | SL8-Air 157 Wh | **$695 each** (2 per flight) |
| Skydio X10 | 156 Wh | **$370 each**. Third-party 4-bay charger $1,695 |
| DJI M350 | TB65 | $1,075 (Advexure); range $700–2,291, volatile with tariffs |
| DJI M400 | TB100 | $1,720–1,750 |
| WingtraRAY | 99 Wh pair | $1,500 per pair |
| Quantum Trinity Pro | Proprietary | Quote (Trinity F90+ pack was $1,095) |

| Fire-safety item | Price |
|---|---|
| Justrite 231703 lithium-ion charging cabinet (4 kWh, 8 outlets, needs a dedicated GFCI circuit) | $3,299–3,593 |
| Securall Li118 charging cabinet (1 shelf) | $1,837–2,664 |
| Securall Li145 (4 shelves) | $3,127–4,113 |
| LiPo safe bags | $8–20 each |

## 5. What peer programs bought

- **Cuyamaca College** (surveying certificate, 2024-01 request): 16× DJI Mavic 3E Worry-Free Plus Combo at $5,326 each = $85,216. With coverage and service, $104,704 plus tax. Sized for 30 students in groups of 2–4. https://www.cuyamaca.edu/about-cuyamaca-college/planning/_files/program-review-files/2023-24-pr/program-review-annual-updates/supplies-equipment-furniture-requests/surveying_equipment_sef.pdf
- **Las Positas College:** FY25-26 purchase of Mavic 3 Pro drones from B&H. Spring 2026 advisory minutes say equipment is aging and batteries are failing. They propose 2× Mavic 3 Pro Enterprise + 3× Mavic 3 and accepted a donated mobile trailer. Details are from search snippets; the PDFs returned 503 on a second fetch.
- **Mt. San Antonio College:**
  - Aircraft: DJI, Skydio, Freefly, Autel.
  - Sensors: LiDAR, thermal, multispectral.
  - Software: RealityCapture, Metashape, Pix4D, Esri.
  - Simulator and scanners: RealFlight Evolution; Leica BLK and Matterport ground scanners.
  - https://www.mtsac.edu/photography/drone_program.html
- **Fullerton College:**
  - Growth: 165 to 430 students (2020-21 to 2024-25).
  - Offerings: LiDAR, solar, autonomous inspection and ROV certificates; the first US registered drone apprenticeship; a BS in Drone & Autonomous Systems launching 2026.
  - No public fleet list. Program review: https://committees.fullcoll.edu/wp-content/uploads/sites/82/2026/06/Drone-Technology-2025.pdf
- **Palomar College:** $800K NSF grant (2017). By 2022 its move from DJI to Blue sUAS was still incomplete. One course uses a fixed-wing aircraft.
- **UC Santa Cruz CIDER / DUCC:** ~$2.21M from the CA AgTech Alliance + $500K Jobs First for statewide instructor training. Partners include Orange Coast and Hartnell. Uses DroneDeploy. https://news.ucsc.edu/2025/09/ducc-uc-santa-cruz-led-drone-workforce-development-programs-for-californians/
- **UC ANR IGIS / DroneCamp:** a small fleet of fixed-wing and quadcopter aircraft with RGB, multispectral and thermal sensors.
- **Cal Poly SLO:** BRAE drone surveying course; the drone registry is internal only.
- **Hawaiʻi CC** (ag): Mavic 3 Multispectral and Matrice 350 RTK.
- **Sinclair College (OH):** OEM training partner for Flyability Elios 2 and Sky-Drones; indoor flight pavilion.
- **Lake Area Tech (SD):** 18-credit certificate; student cost $3,983; uses existing inventory.
- **Chandler-Gilbert CC (AZ):** UAS program started with a $1.3M district grant.
- **No public fleet data found:** Allan Hancock, Butte, College of the Sequoias, Chico State, Reedley (AgTEC names no models), Mesa CC.

## Takeaways

- **Cheapest full processing stack:** Drone2Map Standard ($0 under the Esri agreement), Metashape Pro edu ($549 per seat, perpetual), RealityScan (free), WebODM (free), and PIX4Dfields edu ($650/yr) for multispectral. For LiDAR, Terrasolid academic (~€855/yr) or LiDAR360 (~$4,300). All of these accept data from NDAA aircraft.
- **Mission planning for non-DJI aircraft:** UgCS ($1,090–1,890 perpetual) or the free QGroundControl and Mission Planner.
- **Batteries:** budget $700–1,750 per enterprise pack, plus one charging cabinet per lab ($1,837–3,600).
- **Simulators:** Zephyr at $200 per student per year, or RealFlight at $200 one-time per station.
- **Peer pattern:** California community colleges have mostly bought fleets of DJI Mavic 3E/3 Pro at about $5–5.3k each. Federal-fund rules and the FCC changes now push new purchases toward NDAA and Blue aircraft.
- **Still unknown:** Pix4D 25-seat classroom price; Esri education quotes for Drone2Map Advanced, Site Scan and Reality; the DroneDeploy.org discount; Trinity Pro battery price; fleet lists for the colleges above. These need vendor quotes or public-records requests.
