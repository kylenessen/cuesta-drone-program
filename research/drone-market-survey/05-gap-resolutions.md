# Drone survey part 5: resolving the first pass's gaps and conflicts (2026-12-18)

Wave 2 of the market survey, by a Claude research agent on 2026-12-18. **UV** means unverified. The official DCMA portal (bluelist.dcma.mil) returned 503 and failed TLS through the proxy, so all Blue list statuses below come from secondary copies. After the agent's web-search budget ran out, it read prices directly from retailers' own store catalogs, which are live at fetch time.

## 1. Freefly Astro Max and Astro Prime: Blue status

- **Astro Max is on the list (secondary evidence).** FlightBrief says the official list dates it 2025-02-14. A 2026-12-16 check found it on the full Cleared List page but missing from the portal's home-page table, which omits six aircraft: Astro Max, Alta X Gen2, Cerberus, Integrator, ScanEagle and PROTEUS. https://flightbrief.news/topics/blue-uas/
- **Why Nebli disagrees:** Nebli's 77-entry copy (2026-11-24) has Freefly only as "Alta X - Blue Package". It almost certainly copies the home-page table. Advexure, checked against the official list 2026-11-12, shows Astro Max cleared since the 2025-02 refresh.
- **Only the NDAA/Blue configuration counts:** Pilot Pro + Doodle Labs radio. Herelink versions are not Blue. https://docs.freeflysystems.com/astro/other-user-manuals/compliance/diu-blue-suas
- **Astro Max prices:**
  - NDAA/Blue: $28,995 at Freefly (in stock) and Advexure
  - Herelink: $22,995
  - Mapping Essentials Kit, NDAA/Blue: $43,725 (Advexure)
- **Astro Prime:** no separate list entry anywhere. Freefly's docs call the NDAA/Blue version compliant, so it probably rides on the Astro entry (UV). Its store pages now return 404, so it may be delisted (UV). Earlier prices were $33,000 (Drone Nerds, NDAA/Blue with LR1) and $26,000 (Adorama, Herelink).

## 2. Parrot ANAFI USA GOV/MIL: removed from the Blue list?

- **Only FlightBrief's change log reports the removal.** It says both editions disappeared on 2026-12-12 after being listed since 2022-08-25. It also notes a rename to "ANAFI USA GOV" between 2026-10-15 and 2026-10-21. https://flightbrief.news/data/changes/
- **No reason has been published.** Parrot's site still claims approval.
- ANAFI UKR and UKR XLR stay listed (since 2025-04-09).
- **Price:** ANAFI USA Gov $14,000 (Advexure, unavailable; same in DHS SAVER 2025-02). https://www.dhs.gov/sites/default/files/2025-02/25_0210_st_nustl_saver_blue_uas_market_survey.pdf

## 3. ACSL SOTEN and PF2

Neither is on any current copy of the Blue list. Claims that the PF2 is cleared look like a stale carry-over from old DIU lists. SOTEN is NDAA-compliant but not Blue.

SOTEN bundle prices (Drone Nerds / Dronefly):

| Bundle | Price |
|---|---|
| Basic Bundle Plus | $11,250 |
| Mission Package | $16,660 |
| Inspection | $16,940 |
| Survey RTK | $18,740 |
| **Agriculture (multispectral)** | **$22,345** |
| Thermal | $24,840–25,115 |

## 4. EagleNXT eBee TAC and eBee X

- **eBee TAC:** Drone Nerds' live store shows $7,059 for both the airframe and a much larger bundle, which suggests a pricing error. Older snippets show $20,000 and $33,925. **The best documented price is $24,438 on the GSA schedule** (DHS SAVER, 2025-02). Plan on $20–34k and get a quote.
- **eBee X:** quote-only ("Talk To Sales"). Adorama shows "no longer available". The only price found is $22,000 (affiliate page, UV). It is not Blue; the eBee TAC, VISION and Plaber are.

## 5. ModalAI prices

- **Starling 2 (non-Max) is no longer sold.** Only spare parts remain.
- **Starling 2 Max: $4,199.99** drone only (WiFi), $4,599.99 with battery and controller, $6,799.99 full kit with ToF and Microhard radio. The "from $3,199.99" card is stale. https://www.modalai.com/products/starling-2-max
- **Stinger Vision FPV (Blue):** $2,799.99 DIY self-assembly. $3,399.99 assembled, drone only. $5,499.99 with battery and controller. $7,999.99–8,999.99 with goggles. $12,299.99–17,999.99 for Boson+ thermal versions.

## 6. Inspired Flight software and new aircraft

- **Inspired's own software:** Inspired Ground Control (Android app on the GS-ONE), Elevate (cloud fleet management) and PilotGo (phone app). https://www.inspiredflight.com/inspired-suite
- **Third-party mission planning:** the IF docs cover QGroundControl and Mission Planner on Herelink setups, and **UgCS through MAVLink forwarding**. SPH's UgCS page lists the IF800, IF1200 and IF1200A. No official Esri, DroneDeploy or Pix4D flight support was found; any of them can process the imagery.
- **GS-ONE ground station:** quote-only.
- **No new aircraft in 2026.** The catalog still lists only the IF800 and IF1200.
- **2026 shop prices:**
  - IF800 airframe: $20,000–31,500
  - IF1200: $28,500–46,000
  - Blue/GS-ONE IF800 kits: $45,445 (LR1) to $54,250 (Sentera 6X)
  - LiDAR kits: $99,950–126,250
  - Herelink IF800 Mapping Kit: $37,070

## 7. Autel Alpha and Titan

- **Alpha:** $19,289, live on Autel's own US store. One year of Autel Care is $2,509. https://shop.autelrobotics.com/products/evo-alpha
- **Titan:** not available in the US.
- Autel is on the FCC Covered List, and Autel aircraft can't be bought with federal funds.

## 8. Budget trainers (live store prices)

| Brand / model | Price | Source |
|---|---|---|
| Holy Stone HS175D | $179.99 | https://store.holystone.com |
| Holy Stone HS360S | $179.99; 3-battery combo $316.65 | same |
| Holy Stone HS600 / HS600D | $399.99 / $486.99–599.99 | same |
| Holy Stone HS720G | Spare parts only; likely discontinued | same |
| Snaptain P30 / P30 Pro / P40 Lite | $129.99 / $269.99 / $449.99 | https://snaptain.com |
| Potensic Atom SE | $249.99 | https://store.potensic.com/products/atom-se |
| Ruko F11PRO 2 / U11MINI 4K / F11PRO 2 Plus | $299.99 / $299.99 / $499.99 | https://ruko.net |
| Ryze/DJI Tello | Not sold new; open-box only | https://www.ryzerobotics.com/tello |

**FCC status:** Holy Stone's FCC grants run to 2025-12-02, before the cutoff. Model-by-model FCC status for these brands was not verified (UV).

## 9. US-made and NDAA FPV trainers

- **Unusual Machines sells no complete drones,** only parts: Fat Shark HDO+ NDAA goggles ($980), Rotor Riot flight controllers and video transmitters. "Brave" is a $58 NDAA flight controller, not a drone.
- **Rotor Riot's Built & Tuned drones are not NDAA:** $100–540.
- **BetaFPV Cetus kits** are Chinese and mostly out of stock.
- **No NDAA 5-inch FPV trainer has a public civilian price.** The closest is ModalAI Stinger Vision (Blue, 3.5-inch) at $2,799.99 DIY. The practical route is a DIY build from NDAA parts, which fits the AERO 100 student-build approach in [the repository wiki](../../wiki/equipment/aero-100-student-built-drone.md).

## 10. WingtraOne Gen II

- **Replaced by WingtraRAY.** Wingtra says the Gen II was its flagship from 2017 to 2025. The last price was $19,900 (DHS SAVER, 2025-02). https://wingtra.com/wingtraone-gen-ii-drone/
- **WingtraRAY:** $23,100 hardware only. Blue since 2026-02-19.
- **RAY payloads:** MAP61 $15,800; SURVEY24 $2,500; INSPECT $24,300; LiDAR $69,000.
- **Add-ons:** parachute $10,900; DroneDeploy MAP61 bundle $60,625.
- https://www.dronenerds.com/products/wingtraray-assembly-wingtratwo-ray-bundle

## Note on the FCC exemption date

This agent cited FCC notice DA 26-22, which set the Blue and Buy American exemption to 2027-01-01. Part 1 and part 2 found that DA 26-761 (2026-07-21) extended it to **2028-01-01**. The later date is the current one.
