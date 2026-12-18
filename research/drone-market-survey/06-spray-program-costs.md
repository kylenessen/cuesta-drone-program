# Drone survey part 6: what a spray-drone training setup really costs (2026-12-18)

Wave 2 of the market survey, by a Claude research agent on 2026-12-18. This part looks past the airframe: support equipment, priced kits, spray makers the first pass could not find, the FAA and California credentials, training, insurance, and what other colleges have bought. Prices were read 2026-12-17 and 2026-12-18 unless dated. **UV** means unverified. The aircraft themselves are in section 6 of [the first pass](01-first-pass-survey.md).

**Two constraints shape every kit:**
- **Weight.** The DJI T25P's MTOW is 53 kg (~117 lb) spraying and 60 kg spreading, so it needs a §44807 exemption (https://ag.dji.com/t25p/specs). The Ares and Atlas are also over 55 lb. Hylio rates the Pegasus at 54.99 lb.
- **DJI supply.** DJI models authorized before the 2025-12-22 cutoff can still be sold while stock lasts. No new DJI or XAG models will come to the US, so parts and batteries may get scarcer and more expensive.

## 1. Support equipment

### Generators

| Item | Price | Notes |
|---|---|---|
| DJI D6000i (US) | $2,499, sold out | Charges a T25P battery in 9–12 min |
| **DJI D6000iE (California version)** | **$2,999**, in stock (Talos) | The version to use in California |
| DJI D12000iE / D14000iE | $4,999 | For the bigger Agras models |
| Predator 9500 inverter | $2,299.99 (Harbor Freight) | 7,600 W running |
| Honda EU7000iS | $4,899 | 5,500 W running |
| Typical spray-trailer generators | $4–10k; high-output $12–20k | Size for ~10 kW per charger plus 20% (Purdue PPP-160) |

Hylio's 9 kW H9 charger ships with 120 V and 240 V cables. Running one H9 at full rate takes roughly a 12 kW, 240 V generator (the agent's estimate). DJI's D-series generators feed DJI batteries directly and do not suit Hylio. Source: https://ag.purdue.edu/department/extension/ppp/resources/ppp-publications/mobile/ppp-160/trucks-and-trailers-for-drone-operations-part-1.html

### Batteries, chargers, RTK and spreaders

| Model | Battery | Charger / station |
|---|---|---|
| Hylio Ares, Atlas | 18S 30 Ah: $2,550 | H9 18S charger set $2,750; cooled charging station (holds 2) $2,200 |
| Hylio Pegasus | 12S 16 Ah: $899 | 9 kW charger $2,750 (a 12S SkyRC charger is $900) |
| DJI T25 / T25P | DB800: $1,399–1,899 | C8000: $1,499–1,799 |
| DJI T50 / T40 | DB1560: $2,499 (out of stock) | C10000: $1,699 (out of stock) |
| EAVision J150 | $3,999 | Station $2,999 + power supply $1,600 |
| EAVision J100 / J70 | $2,499–2,999 | Charger and cooler $2,999 |
| XAG P150 | B13970S: $1,249 | CM13600: $1,250 |

| RTK base option | Price |
|---|---|
| Hylio RTK base system | $1,500. DigiFarm network RTK $850/yr |
| DJI D-RTK 3 | $1,989–2,799, plus pole and tripod $899 |
| DJI D-RTK 2 | $3,838 |
| Emlid Reach RS4 / RS4 Pro | $3,899 / $4,599. The program's existing Emlid kit may serve here; Hylio compatibility is UV |

| Spreader | Price |
|---|---|
| Hylio Pegasus (4 gal) | $1,499 |
| Hylio Ares | $1,699–2,100 |
| Hylio Atlas | $1,999 |
| DJI T25P / T25 | $1,499 / $899 |
| EAVision J150 / J100 / J70 | $2,999 / $1,935 / $2,499 |

Main sources: shop.hyl.io, applefarmservice.com/equipment/hylio, talosdrones.com, shop.agrispraydrones.com, dronenerds.com, and a Nebraska PSC filing for XAG (https://psc.nebraska.gov/sites/default/files/doc/Nick_Herbig_Precision_Drone_Application_Attachment_F.pdf).

### Mixing stations, tenders and trailers

| Item | Price |
|---|---|
| Agri Spray Drones AutoMixer V4 (controller) | $6,999 |
| ASD DIY Mixing Station / Field-Ready Mixing Station | $10,999 / $14,999 (both out of stock) |
| ASD RoadRunner 350 truck-bed tender (350 gal, 80 GPM pump, 2× 30 A plugs) | $19,000 (sold out; earlier promo $12,500) |
| Top Notch DT1 20 ft trailer with MixMate | $76,067 (listing since removed, UV) |
| DJI trailer guide ranges | Basic $10–20k; mid $20–50k; advanced $50–100k (https://ag.dji.com/newsroom/spray-drone-trailer-guide) |
| Purdue example build | Pickup $60k + flatbed $30k + tanks, generator and plumbing $10k. A two-drone operation runs $100–200k |

No vendor prices were found for nurse tanks or transfer pumps. Purdue's sizing rules: pump flow above the drone tank volume per minute (more than 20 gpm for a 20 gal tank), 1-inch hose for 15–18 gpm, and cone tanks of 60–230 gal.

## 2. Priced kits

**(a) Hylio Pegasus training kit: about $37,400–41,000**

| Line | Price |
|---|---|
| Bundle: GroundLink, 3× 12S batteries, 9 kW charger, 2.5 gal sprayer | $27,045 |
| 3 extra batteries | $2,697 |
| 4 gal spreader | $1,499 |
| RTK base | $1,500 |
| Spare parts kit | $1,399 |
| Generator (Predator 9500 to Honda EU7000iS) | $2,300–4,899 |
| Small mix and nurse setup | ~$1,000–2,000 (UV) |

**(b) Hylio Ares kit: about $70,000–90,000**

| Line | Price |
|---|---|
| Bundle: 13 gal sprayer, GroundLink, RTK base, 3× 18S batteries, 1 charger | $45,999 |
| 3 extra batteries | $7,650 |
| Second H9 charger | $2,750 |
| Charging station (optional) | $2,200 |
| Spreader | $1,699 |
| Spare parts | $1,450 |
| 12–15 kW, 240 V generator | $4,000–10,000 (UV) |
| AutoMixer V4, or RoadRunner tender | $6,999 / $19,000 |

Hylio's own full-kit quote in a Nebraska filing was $67,150. That covers RTK, sprayer and spreader, 4 batteries, 2 chargers and spares ([part 3](03-contract-and-agency-prices.md)).

**(c) DJI T25P kit: about $31,500–34,500 without a mixer, $38,500–41,500 with one**

| Line | Price |
|---|---|
| Talos bundle: T25P, RC, 3× DB800, generator | $21,095. Charger version $19,895; airframe + RC only $12,399 |
| Swap to the California D6000iE | ~+$500 (UV) |
| 3 extra DB800 | $4,197–5,697 |
| C8000 charger for shop charging | $1,499–1,799 |
| Spreader | $1,499 |
| D-RTK 3 with pole and tripod | $2,888–3,698 |
| AutoMixer V4 (optional) | $6,999 |

For comparison, a complete Nebraska XAG P150 kit (8 batteries, 2 chargers, RTK, spreader) came to $45,949 in 2025-01.

## 3. Spray makers the first pass could not find

| Maker / model | Result |
|---|---|
| Kray Pro (fixed-wing ULV) | Only a weak "$20–25k" figure (UV); no US dealer |
| Joyance J100/J150 | Marked "Pending" on agdronedirectory; probably no FCC authorization (UV). The names may be confused with EAVision |
| **LeadingEdge PrecisionVision PV40X** | US-designed and built, 40 lb payload, sold by Target Specialty. Recommended retail $35,390 (paywalled source, UV). https://www.target-specialty.com/leat-precisionvision-40x-uas-incl-avionics-suite |
| **KaiDrones Riso X8** (new) | $25,000 base, 22 lb payload, built in Sugar Land, TX. "NDAA-pathway / fully compliant"; MTOW and shipping status unclear (launching 2026). https://www.kaidrones.com/ |
| Rantizo Harvest 100 | No price. Launched 2026-11-12 in Fresno, Tulare, Kings and Kern counties. Sold, leased or contracted, with pilot training |
| Hylio Photon | A scouting drone, not a sprayer. $14,295 bundle (2 batteries, 2 chargers, RGB gimbal) |
| AgroDrone, "American Ag Drone", Spray Drone USA, Agrowing, Sky Raider | No spray-drone products exist under these names. Agrowing makes sensors; SkyRaider is a camera drone |

## 4. Credentials, training and insurance

### FAA

| Step | Cost | Time |
|---|---|---|
| Part 107 knowledge test | ~$175 | 1–4 weeks of study |
| Registration of an aircraft over 55 lb (paper forms 8050-1/-2) | $5 | The FAA is 3–4 months behind |
| Medical certificate (over 55 lb) | AME fee | Sources conflict on 2nd vs 3rd class |
| §44807 exemption | No FAA fee | File 120 days ahead; ~60–90 days with a consultant |
| Part 137 certificate (Form 8710-3 to the FSDO) | No FAA fee | 90–180 days from a complete submission; often 6–9 months filed by yourself |

**Filing services (SprayCert comparison table, checked 2026-11-15):**

| Provider | Price |
|---|---|
| SprayCert DIY kit | $599 |
| Farmitude | $1,500 |
| Virginia Ag Drones | $2,000 |
| nuWay Ag, Raptor Dynamic, SkyTech | $2,500 each |
| Agri Spray Drones | $3,000 (UV) |
| Ripping It Outdoors | $3,550 |
| Rupprecht Law | $300–3,500 |
| Biosphere add-ons (night, swarm, BVLOS) | $600 each |
| Drone Spray Pro | Included with a Hylio purchase |

https://spraycert.datarabbit.com/

### California DPR and county

| Credential | Fees |
|---|---|
| QAC (individual applicator certificate) | $90 application + 2 exams at $115 = **$320**. Renewal $140 per 2 yr |
| QAL (applicator license) | $180 + 2 exams at $115 = **$410**. Renewal $270 per 2 yr |
| **Unmanned Apprentice Pest Control Aircraft Pilot** | $135 application + $115 apprentice exam + $115 Laws exam (waived for QAL/QAC/PCA holders) = **$250–365**. Plus $100 second-year fee; renewal $200 per 2 yr; 20 CE hours per 2 yr |
| Unmanned Journeyman | At least 1 year as Apprentice with 50 hours applying by UAS under a Journeyman |
| SLO County registration | Pilot $5–10; ag pest control business $50 (2024–25 letters, UV for current fees) |

Sources: https://cdpr.ca.gov/docs/license/fee_table.pdf and https://www.cdpr.ca.gov/wp-content/uploads/2025/06/pilot.pdf

**The gate for students:** DPR requires proof of FAA approval for the individual to fly UAS for pest control, plus FAA approval of the operation. In practice, students must fly under a Part 137 operator's approval, either the college's own certificate or a partner's. This ties directly to the open task "Track FAA Part 137 & Section 44807 exemption requirements for ag drone training".

### Training courses

| Provider | Format | Price |
|---|---|---|
| Agri Spray Drones 8-day training | In person, Boonville MO | $12,000 |
| ASD Part 107 class | In person | $500 |
| Raptor Dynamic | Virtual $300. On-site 2 days, buyers only: $3,000 for up to 4 students |
| Iowa State Spray Drone Essentials | 1 day | $300 |
| K-State Salina; MSU/Delta State (2027-03-03 and 04) | 2 days each | Not published |
| Elite Drone School Part 137 | Online | $97/mo or $840/yr |
| Harper Adams (UK) | 4 days | £3,499 |

No published prices were found for Hylio, DJI Ag or Rantizo training. Community college programs: Northeast CC (NE, 16-credit ag drone pilot certificate), Northwestern Michigan College with MSU, Sinclair CC, and **Fullerton College's Drone and Precision Agriculture Technician Certificate** (https://catalog.nocccd.edu/fullerton-college/degrees-certificates/machine-technology/drone-and-precision-agriculture-technician-certificate/).

### Insurance

Source: https://agdronedirectory.com/insurance, 2026-11.
- **With chemical and drift cover:** $2,500–6,000 per year (Purdue says $4,000–5,000).
- **Liability only:** from $400 per year.
- **Worked example for a $40k T40:** ~$10,457 per year in total. That is hull ~12.5% of value with a $4k deductible, plus $1–1.5k for $1M general liability, plus $3.5k for $100k chemical liability.
- **California minimums:** UV.

## 5. What other colleges bought

| Institution | What | Funding |
|---|---|---|
| Blue Mountain CC (OR) | Donated DJI Agras T40; full kit "close to $27k" | Maverick Drone donation, 2025-04 |
| Northeast CC (NE) | Spray-drone equipment and a tender trailer | $45,000 CHS Foundation grant, 2026-07 |
| Warren County CC (NJ) | More than 80 UAS, including over-55-lb sprayers; holds swarm waivers | $699k federal earmark (2024) after $750k (2022) |
| EAVision / Agri Spray Drones initiative | 25 J150s; academic track of 15 partners | Applications closed 2026-02-28 |
| Hartnell College with Monterey Bay DART (CA) | Part 107 course and drone curriculum in ag tech | James Irvine Foundation, 2026-05 |
| FoundationCCC SHIFT (CA) | Pyka electric spray aircraft with community college workforce links | $9M CARB and CEC, 2025-09 |
| **UC ANR Farm Robotics Academy (CA)** | **$20k over 2 years per site plus loaned commercial drones; one community college per region** | California Jobs First, 2025–27 (https://static1.squarespace.com/static/685d8c93a9a43520b500503f/t/68cc644c81ec6a46b41cca45/1758225484023/FRA-Grant-Request+For+Applications_v1.1.pdf) |
| Reedley, Fresno City, Clovis (AgTEC) | Drone demonstrations at Kearney REC; no purchases | 2025-05 |

No California community college has a documented spray-drone purchase. Cuesta would be among the first.

## Still unconfirmed

- What Cal Poly, Fresno State, Butte, Modesto, Merced and West Hills bought
- Petition-service prices from Elevon and Hylio
- Training prices from Hylio, DJI and Rantizo
- Nurse tank and pump prices
- California insurance minimums
