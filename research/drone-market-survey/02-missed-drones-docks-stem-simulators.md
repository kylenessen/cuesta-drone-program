# Drone survey part 2: drones the first pass missed, docks, STEM and simulators (2026-12-18)

This is wave 2 of the market survey, by a Claude research agent on 2026-12-18. It continues [the first pass](01-first-pass-survey.md). **UV** means unverified. The agent's search budget ran out partway through, so some rows rest on a single source.

## A. Rule updates since the first pass

- **FCC Conditional Approval list** (DA 26-1284, 2026-12-02; https://docs.fcc.gov/public/attachments/DA-26-1284A1.txt). It has 24 entries, each approving one model. They are: xCraft, FlyingBasket FB3, Percepto Air Max with base station, Voliro T, Manna 383.2, Dronus K500L with Nest V2 dock, Ascento, Exedy Ayre CX, Parallel Flight Firefly, Real-Time Robotics HERA, Ceres, Flock Alpha, ABZ L50, VEX AIR, Blueflite Cobalt 461, Verity Series 4, Air VEV, Elevon, Air6 Systems, Sees.ai, SiFly Q12, Mobilicom (communications hardware and software, not a drone), ScoutDI Scout 137 and Verge X1.
- **Conditional Approvals no longer lapse on 2026-12-31.** They stay valid as long as the maker follows its onshoring plan. The Blue UAS and Buy American exemptions run to 2028-01-01. Source: FCC fact sheet, 2026-07-21, https://docs.fcc.gov/public/attachments/DOC-423277A1.txt
- **Tariffs from 2026-09-03.** One dealer blog reports 100% on drone docks and thermal drones (https://dronebundle.com/blog/dji-dock-3). Only that blog gives the 100% figure and its scope, so treat it as UV.
- **Blue UAS list.** At least 20 aircraft were added in 2026 (https://flightbrief.news/articles/blue-uas-list-drones-added-2026/).

## B. Inspection, confined-space, contact and cleaning drones

| Model | Type | US price | Weight | Origin / NDAA / FCC | Payload | Flight control / software | Battery | Link |
|---|---|---|---|---|---|---|---|---|
| Flyability Elios 3 | Caged indoor drone with LiDAR | Quote only. One aggregator says $25k (unreliable) | 1.96 kg; MTOW 3.3 kg | Swiss. Already-authorized model; no Conditional Approval. NDAA UV | 4K + radiometric thermal; Surveying, UT and RAD payloads | Proprietary; Flyability Inspector | Swappable smart LiPo, 12.5–17 min | https://www.flyability.com/elios-3 |
| Nolvis X1 (formerly Terra Xross 1) | Indoor confined-space, GNSS-free, LiDAR | **$30,980** (Dronefly, sold out, seen 2026-12-18); an earlier listing showed $23,980 | 1.8 kg | Japan; FCC UV | Fixed 4K camera + LiDAR + 10,480-lumen light | Proprietary; Nolvis X1 Cloud | 3× 5,200 mAh, 10 min | https://www.dronefly.com/products/nolvis-x1-indoor-inspection-drone |
| ScoutDI Scout 137 | Tethered confined-space drone | Quote only; North American partner is Measur (Canada) | ~3.2 kg | Norway; FCC Conditional Approval 2026-03-17 | Camera and lights; ultrasonic thickness (UTM) and gas-sensor add-ons | Proprietary | Tether power | https://measur.ca/pages/learn/continuous-inspection-scoutdi-scout-137 |
| Voliro T | Contact NDT drone with tilting rotors, 30 N push force | Quote, lease or subscription through MFE Inspection Solutions | UV | Swiss; FCC Conditional Approval 2026-10-30 | Swappable NDT probes (ultrasonic thickness and others) | Proprietary | UV | https://mfe-is.com/product/voliro-t/ |
| Skygauge | Contact ultrasonic drone, thrust-vectoring | Quote only | UV | Canada; no Conditional Approval | Force-sensing UT probe | Proprietary | UV | https://dronelife.com/2023/06/12/a-new-drone-for-industrial-ultrasonic-inspections-skygauge-robotics/ |
| **Lucid Bots Sherpa** | Exterior cleaning and coating drone (tethered hose) | **$45,750** launch kit, or $1,576/mo (lucidbots.com/pricing, 2026-12-18). Resellers from $50,325 | UV | US (Charlotte, NC); an NDAA model is offered | Window and Shield payloads, Power Tether | Proprietary; Lucid app | 8 batteries included | https://lucidbots.com/sherpa-drone |

## C. Tethered and persistent drones

| Model | Price | Origin / NDAA | Notes | Link |
|---|---|---|---|---|
| Fotokite Sigma+ (launched 2026-01-05) | Quote (L.N. Curtis, Safeware, Frontier Precision) | Swiss with a Boulder, CO office; no Conditional Approval | One-button tethered launch; 12 MP + 320/640 thermal; 24 h; 45 m ceiling | https://fotokite.com/fotokite-sigma-plus-tethered-drone/ |
| Hoverfly LiveSky / Spectre | "Contact for price" | US; Blue (2025-02) and Green | Up to 3 payloads | https://shop.darley.com/product/spectre/01tUS00000FPEVPYA5 |
| Easy Aerial Osprey / tethered systems | Quote | US (NY); NDAA. Osprey is Blue (listed 2024-01-19) | Mobile tethered system is 145 lb with a 330 ft tether | https://easyaerial.com/mobile |

## D. US mapping, enterprise, ag-scouting and heavy-lift aircraft the first pass missed

| Model | Type | US price (source, date) | Weight | Origin / NDAA | Payload | Flight control | Software | Battery | Link |
|---|---|---|---|---|---|---|---|---|---|
| **Freefly Astro Prime** | Compact mapping quad | **$26,000** with LR1 payload and Pilot Pro (Adorama, listing date UV). Astro Prime Blue $26,000, 14–16 week lead (Freefly store, listing date UV). Essentials kit $32,255 (UV) | Payload up to 1.5 kg | US; Blue/NDAA version | Sony LR1 61 MP | PX4-based, as the Astro line (UV for this model) | Esri ArcGIS Flight, QGC-based | Smart LiPo, 37 min | https://freeflysystems.com/astro |
| **WISPR SkyScout 2 / 2+** | Mapping and inspection quad | **SkyScout 2 $16,950; 2+ $30,564** (Dronefly, sold out, 2026-12-18) | 5.3 lb; MTOW 12 lb | US-made; 2+ is Blue (2026-07) | S-Port swappable RGB/thermal/LiDAR, 3.85 lb | **Open: ArduPilot on Cube Orange+** | WISPR GCS; WISPR Cloud for PPK | 2× 4,350 mAh 22.8 V hot-swap, 35 min | https://www.dronefly.com/products/wispr-skyscout-2-with-skyboss-smart-controller |
| Skyfish Osprey | Survey and inspection quad (an M30/M300-class alternative) | Quote (UV) | UV | Montana; Blue 2026-05-05 | Swappable incl. LR1 | UV | Skyfish autonomy | UV | https://dronelife.com/2025/05/20/skyfish-launches-osprey-a-new-american-made-drone-designed-to-compete-with-dji/ |
| **Applied Aeronautics SkyBeam** (2026-05) | Modular heavy-lift quad | **From ~$10,000** | Payload 14 lb | US; NDAA claimed by the company | Swappable rail | **Open: PX4 / MAVLink** | Any MAVLink GCS | 60+ min | https://dronelife.com/2026/05/19/us-heavy-lift-drone-skybeam/ |
| Harris Aerial H4C | Compact medium-lift quad | ~$30k (single source, Sep 2026) | UV | US; NDAA | Payload-agnostic | UV | UV | UV | https://www.thedroneu.com/blog/commercial-uav-expo-2026/ |
| **Hylio PHOTON** | Ag scouting quad | **$12,999** (dealer listing, date UV) | 3.1 lb; MTOW 7.7 lb | US (Texas); NDAA UV | 4K wide + tele on a 3-axis gimbal; optional 640 thermal and LRF; RTK | UV | AgroSol | 6S 14.5 Ah, 55 min | https://irp.cdn-website.com/8331f801/files/uploaded/PHOTON+Spec+Sheet+US+Customary+Units+1.2.pdf |
| Sentera PHX | Fixed-wing ag mapping | Price on request; current sales status UV (Sentera is now part of John Deere) | UV | US | 6X multispectral or 65R | UV | FieldAgent | 59 min; 300+ acres/hr | https://enterprise.dronenerds.com/?p=5866 |
| A2Z Longtail Dual | Delivery and patrol hexacopter | UV | UV | UV | Winch or RGB/thermal/spotlight | UV | AirDock | Dual battery | https://www.commercialuavnews.com/commercial-uav-expo-2026-exhibitor-announcements |
| Avy Aera | Fixed-wing VTOL with dock | Quote; US availability UV | Payload 3 kg | Dutch; no Conditional Approval | RGB, thermal, MedBox | Proprietary | Avy | 100–150 km | https://avy.eu/product/aera |
| WingXpand | Backpackable fixed wing | Not published | UV | US; Blue status unconfirmed | UV | UV | UV | UV | https://uavcoach.com/wingxpand/ |

## E. Docks, for teaching drone-in-a-box operations

| Model | US price | Aircraft | Origin / status | Link |
|---|---|---|---|---|
| Skydio Dock for X10 | $36,000 dock only on the NCSA list (see [part 3](03-contract-and-agency-prices.md)). An aggregator estimate of ~$57,744 matches the DFR kit. Yearly dock, Remote Ops and cellular plans are extra | X10 | US; Blue | https://www.adorama.com/skydio-x10-dock-plan-cellular-data/p/skydr4dokpln |
| DJI Dock 3 | **$15,799–15,890** dock only; ~$23.4–26.4k with Matrice 4D/4TD (Sep 2026). Backordered at Adorama | Matrice 4D/4TD | China; not NDAA. Exposed to the 100% dock tariff (UV) and to Docket 26-189 | https://dronebundle.com/blog/dji-dock-3 |
| Hextronics Atlas | Quote | DJI M300/M350 | US; Advexure lists the dock as Blue/NDAA (the DJI aircraft are not) | https://advexure.com/products/hextronics-atlas |
| Hextronics Eclipse (Helios drone + Luna dock), shown at CUAV 2026 | UV | Helios: 50 min, 60 mph | US; NDAA UV | https://autonomyglobal.co/meet-hextronics-helios-drone-part-of-its-new-eclipse-integrated-drone-dock-stack/ |
| Percepto Air Max | Robot-as-a-service or quote | Air Max | Israel; FCC Conditional Approval 2026-11-06 | https://percepto.co/solutions |
| Ondas / American Robotics Optimus 1-EX | Robot-as-a-service | Optimus | Blue (2026-01) | https://dronelife.com/2026/01/29/ondas-optimus-drone-secures-federal-procurement-approval-via-dcma-blue-list/ |
| Dronus K500L + Nest V2 | UV | K500L | Italian; Conditional Approval 2026-10-02 | DA 26-1284 |

## F. Education and STEM hardware

| Model | Type | US price (source, date) | Origin / NDAA | Flight control / programming | Link |
|---|---|---|---|---|---|
| **DroneBlocks DEXI 3 single kit** | PX4 build kit with Raspberry Pi CM5 | **$799** (2026-12-18). Pitsco resells it at $1,999 kit, $2,495 ready to fly, $9,999 for a 5-pack | "US-made, NDAA-compliant" per the site | **Open PX4**; Python, ROS | https://droneblocks.io/product/dexi-3-single/ |
| DroneBlocks DEXI-5 PX4 developer kit | Larger PX4 developer drone | $2,149–2,645 (listing, date UV); 5-pack $10,500–13,225 | Same as DEXI 3 | PX4, ROS 2 | https://droneblocks.io/product/autonomous-drone-kit-level-iii-dexi-px4-rtf/ |
| **Robolink CoDrone EDU** | Small indoor coding drone | **$249**; 12-pack $3,599–3,999 | Made by Byrobot (Korea; UV). Already authorized, so still sold | Python, Blockly; Aerial Drone Competition | https://www.robolink.com/blogs/roblog-link/codrone-edu-price-update-keeping-stem-and-cte-accessible-2 |
| Robolink CoDrone EDU Plus | Coding drone with cameras | Price TBA; ships in the 2026–27 school year | "NDAA 889 compliant" | Computer vision | https://www.robolink.com/pages/codrone-edu-plus |
| **Bitcraze Crazyflie 2.1+** | Open-source nano research quad, 29 g | **$240** at RobotShop US with tariff; $270 starter bundle (listing dates UV) | Swedish design; FCC status UV | **Fully open** firmware and hardware; Python, ROS 2 | https://www.bitcraze.io/products/crazyflie-2-1-plus/ |
| Duckietown Duckiedrone DD24 | Raspberry Pi autonomy build kit (soldering required) | $599, sold out (2026-12-18) | Commodity parts; not NDAA | Open F405 firmware + Pi 4 | https://get.duckietown.com/products/autonomous-raspberrypi-quadcopter-duckiedrone-dd24 |
| **Pitsco Drone Infinity Kit** | Build-your-own micro drone | **$499** ($459.50 each for 10+; 2026-12-18) | "Section 889 compliant" (not an NDAA §848 claim) | Open iNav (configuration only, no coding) | https://www.pitsco.com/products/drone-infinity-kit |
| Pitsco Echo Drone 5-pack / 10-pack | Ready-to-fly classroom drones | $1,195 / $3,299 (listing dates UV) | UV | UV | https://www.pitsco.com/products/echo-drone-5-pack |
| Pitsco drone programs | Curriculum bundles | Elementary $1,199; Middle School Flight $4,799; High School Engineering $10,499 (listing dates UV) | n/a | n/a | https://www.pitsco.com/products/high-school-drone-engineering-program |
| Quanser QDrone 2 | University research quad (Jetson) | Quote; sold in a 3-drone research lab bundle | Canada | Open (QUARC / Simulink, Python) | https://www.quanser.com/products/qdrone-2/ |
| Drone Legends | K-12 curriculum program | $12,500, or $6,499 small class (2025) | UV | FlyCode app | https://www.thedronegirl.com/2025/06/18/drone-legends-review/ |
| Gone | n/a | **Tello EDU discontinued 2023-08-07** (DJI closed its US STEM division). Parrot Mambo discontinued 2019. Makeblock Airblock discontinued | n/a | n/a | https://dronedj.com/2024/01/04/dji-education-drone-shutdown-us/ |

## G. Simulators

| Product | Price | Notes | Link |
|---|---|---|---|
| **Zephyr** (Little Arms) | **$200 per student per academic year** (EDU flyer, 2026-03) | Part 107-style training with LMS; not Chromebook-compatible | https://uavcoach.com/wp-content/uploads/2026/03/Zephyr-PDF.pdf |
| RealFlight Evolution | $69.99 on Steam. $179.99–199.99 with Interlink DX controller. 2026 content pass $70 | RC fixed-wing, heli and multirotor | https://www.realflight.com/product/realflight-evolution-2026-year-content-pass/RFL2026YCP.html |
| DJI Flight Simulator Enterprise | ~$2,139 (Australian dealer) or ~€1,600 (Spain); no US price; US availability UV. Energy edition ~€7,449 | Chinese | https://www.bhphotovideo.com/c/product/1451751-REG/dji_cp_en_00000138_dji_flight_simulator_enterprise.html |
| VelociDrone | ~$26–30 | FPV; used by Scholastic Drone Sports | https://www.nextfpv.com/products/velocidrone-fpv-simulator-base-license |
| Liftoff / Liftoff: Micro Drones | $19.99 / $15.99 | FPV | https://steamdb.info/app/410340 |
| DRL Simulator | ~€8–16 | FPV racing | https://store.steampowered.com/app/641780 |

## H. Not buyable, discontinued, or not small

- **Yuneec H520E / H850 / Typhoon:** treat as unavailable. There is no US dealer, and Adorama's H520E listing is "no longer available". https://yuneec.online/
- **Teledyne FLIR:** SIRAS sales ended 2025-08-31. Black Hornet 4 and Rogue 1 are military only, so FLIR has no civilian small drone. https://dronelife.com/2025/08/04/teledyne-flir-oem-ends-sales-of-siras-drone/
- **Sony Airpeak S1:** sales ended 2025-03-31.
- **Zipline, Wing:** delivery services only; they don't sell aircraft.
- **Matternet:** sold as a system or service.
- **MightyFly:** cargo contracts only.
- **Elroy Air:** not small; not researched.
- **Not found:** "Mammoth" and "Arace". US heavy-lift alternatives are SkyBeam, Powerus H1000 and Envirotech (https://dronelife.com/2026/07/23/powerus-us-made-heavy-lift-drones-agriculture/).
- **2026 Blue additions that are mostly defense,** with no civilian price: Purple Rhombus Grackle, EchoMAV MONARK, Vector HAMMER F1 and Longbow, COLSA Talon and Crest, Envision PROTEUS, Sky-Watch Heidrun, Skyborne Cerberus.

## Takeaways for the program

- **Best-value open-autopilot aircraft found in this pass:** WISPR SkyScout 2 (ArduPilot, Blue family, $16,950) and SkyBeam (PX4, ~$10k) for mapping and heavy-lift labs.
- **Coding and autonomy:** DEXI 3 ($799) and Crazyflie 2.1+ ($240).
- **Build labs:** Pitsco Drone Infinity ($499).
- **Simulator for the Part 107 course:** Zephyr at $200 per seat per year.
- **Inspection:** Nolvis X1 (~$31k) is the only confined-space drone with a public US price. Sherpa ($45,750) is the only cleaning drone with one.
- **Unverified prices:** Harris H4C, Skyfish Osprey, Percepto, Skygauge and Hoverfly. The Astro Prime product page returned 404, so its price comes from Adorama listings. Confirm against bluelist.dcma.mil and fcc.gov/supplychain/coveredlist before buying.
