# Treadmill-Clutch Roller Trains for Whole-Trailer Load Transfer on Unmodified Trailer Floors

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Physical Internet](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=physical-internet)

---

### Why We Invented This Technology
Shippers, receivers and carriers all assume a truck and its driver must sit at the dock while freight is loaded or unloaded, because the trailer floor, the dock door and the forklift crew are treated as one inseparable serial process. Under that assumption US truck drivers were detained at 39.3% of stops in 2023 (driver self-reports in ATRI's 2024 study, as covered by trade press), losing 117-209 hours per driver per year and more than 135 million hours in for-hire trucking alone, at a cost of $3.6 billion in direct expenses plus $11.5 billion in lost productivity. It stays unsolved because the facility that causes the wait does not pay for it (fewer than half of detention invoices are paid), so nobody who controls the dock has a reason to engineer the wait away; meanwhile drivers lose mostly unpaid time and detained trucks afterwards average 14.6% higher speeds, a safety cost carried by everyone on the road.

### The Innovation
## Abstract
An articulated train of thin (≈52 mm) roller "ranks" burrows under conventionally floor-loaded pallets inside an unmodified trailer and moves the whole load in minutes. Each rank is a passive two-layer roller pack acting as an inverse treadmill: floor-driven lower rollers counter-rotate upper rollers, so freight stays stationary while the train passes beneath it (ghost mode). A pneumatic hose in each rank lowers skate wheels and brakes the upper rollers, locking freight to the train (carry mode). Ranks are agents that switch modes individually under one shared stroke. This enables pick-up from and set-down onto any floor, gap closing, load consolidation and axle balancing, with no trailer modification, rider pool or trailer pool.

## Background & Prior Work
Whole-load systems recalled from industry practice (Joloda Hydraroll tracks and skates, Ancra roller and chain floors, Keith Walking Floor) require modified trailers. Actiw LoadPlate slides a plate into standard trailers but only loads, using a stop gate. Slip Robotics' platforms ride with the freight, so they suit closed loops.

The counter-rotating principle exists at forklift scale. RollerForks and Cascade's "Roller load support" (US8752846) use floor-driven lower rollers to spin upper rollers so a fork slides under a stationary load; when lifted, the rollers retract. EP0467586A1 / US5374151 describe a deck inserted into a container with the full load and withdrawn alone, including a roller-stack variant.

The search found no system whose sections switch individually between stationary-load and carry transmission states and are coordinated along a trailer-length train under ordinary floor-standing pallets.

## Competitive Landscape & Strategic Edge
Incumbents fall into three groups: trailer-floor conveyors, which need captive fleets; riding robots, which need closed loops; and piece-by-piece autonomous forklifts or carton unloaders, which are still serial. The blind spot is the assumption that getting under floor-standing freight requires fork pockets, slip sheets or pre-placed riders. A kinematically "ghosting" surface needs none of these, because it never slides against freight or floor. The train stays at the building, serves many doors, and sets loads on the ordinary dock floor, so the floor itself becomes the buffer. The cost centre moves from per-trailer or per-door capital to a shared, mostly passive asset. Mixed-mode coordination adds functions that plate and skate loaders lack: consolidation, gap closing and metered set-down.

## Core Concept
**Architecture.** A train comprises 40 ranks at 0.4 m pitch (16 m). Each rank carries four lane modules ("skis") 0.30 m wide, centred at ±0.35 m and ±0.90 m (2.1 m overall), so straight, turned or pinwheeled 48×40 pallets always rest on at least two lanes. Ranks are joined by hinge couplers with ±3° stops and carry a common air line (4–6 bar) and a CAN or RS-485 bus. Lead ranks carry side guide rollers that bear lightly on the trailer scuff liner.

**Ghost mode (inverse treadmill).** Each ski holds 13 vertically stacked roller pairs at 30 mm pitch: steel tubes Ø25 × 2 mm wall, 280 mm long, with journals floating in vertical slots in the side rails. The lower rollers have a thin polyurethane sleeve for grip. Load passes pallet → upper roller → lower roller → floor in pure compression, so the frame carries nothing. The train moves at v_train; the lower roller rolls on the floor, and its top surface drives the upper roller's bottom surface. The upper roller's top surface therefore moves at v_top = −v_train relative to the frame, giving:

- v_load = v_train + v_top = 0

Freight is pinned to the ground frame while the train moves freely beneath it, in either direction, and nothing slides. Stack height is about 52 mm.

**Burrowing toe.** The lead rank tapers through graded pairs (Ø16, then Ø10) to a 2–3 mm spring-steel lip faced with UHMWPE at a 6–7° ramp. The four lane toes are staggered 150 mm longitudinally. Each lane lifts its share of a pallet edge in turn, and each lifted portion is immediately pinned by ghost rollers, which helps hold the pallet against the next toe.

**Carry mode (skate).** A lay-flat hose in each ski (≈40 mm contact width) presses down a strip of eight Ø40 mm polyurethane wheels per rank, each on two 608 skateboard-class bearings. Inflation raises the frame about 5 mm. The upper-roller journals seat in friction-lined V-saddles, which brakes them, while the lower rollers drop clear in their slots. Freight now rests on braked rollers fixed to a wheeled frame:

- v_top = 0, so v_load = v_train

Hose area per rank is about 0.061 m², so a 1 t rank load needs about 1.6 bar. Venting returns the rank to ghost mode.

**Agents and coordination (stroke, catch, feather).** Each rank agent has:

- a normally-vented 3/2 valve held open by a bus heartbeat;
- a hose pressure transducer, giving weight W ≈ p·A_eff in carry mode (estimated ±5–10% after calibration);
- an occupancy sensor (thin-film force strip of the kind used in pressure insoles, or a feeler roller);
- its index i in the train.

A stroke unit at the dock sill is the only propulsion and broadcasts encoder position x_train, so rank i knows its ground position X_i = x_train + 0.4·i. During insertion, occupancy edges build a ground-frame freight map of intervals labelled MOVE or STAY. The rules are:

1. A rank selects carry (catch) if the freight above it is MOVE, and ghost (feather) if it is STAY or the rank is empty.
2. A boundary rank under both classes follows the larger sensed load share.
3. A rank may hold carry only if every occupied rank between it and the next free gap in the travel direction is also in carry, or the gap exceeds the stroke length plus 0.1 m. Otherwise it withholds its ready token and the stroke unit does not move.
4. Modes change only when |v| < 0.02 m/s (about 1 s).
5. Loss of pressure or heartbeat vents the hose, so the rank fails to ghost and freight is pinned to the floor.

**Plays.**

- **Inbound.** Ghost-insert under the whole load, catch all, withdraw to the staging lane, feather all, and withdraw the train. The load now stands on the dock floor and the train is free for another door.
- **Outbound.** Burrow under a load pre-staged on the floor as shippers stage today, catch, push into the trailer, feather, and withdraw. The load is deposited without a stop gate.
- **Consolidation and gap closing.** Rear ranks carry group B while front ranks ghost beneath group A (or beneath freight already placed against the bulkhead). The stroke stops at a 20–50 mm gap, then all ranks catch.
- **Metered set-down.** Feather ranks in sequence during withdrawal to leave aisle gaps, or to drop stop-groups in different lanes.
- **Axle balance.** In carry mode, the tandem share of payload is R_t = Σ W_i (x_i − x_k)/(x_t − x_k), where x_k is the kingpin position and x_t the tandem centre. The train shifts the load before feathering.
- **Custody stamp (optional).** A UHF antenna strip at the sill, borrowed from race timing mats, timestamps each crossing.

**Stroke unit and timing.** The stroke unit is either a ballasted tug of at least 3 t, or a rack or pinch drive pinned into two drilled floor sockets at the door. It is rated 15 kN at 0.2 m/s (3 kW mechanical). At 0.2 m/s, insertion and extraction each take about 80 s, so machine time is about 3–5 minutes per trailer (an estimate from the stated speeds).

## Physics & Logical Feasibility
A 20 t load weighs 196 kN. The force budget, with resistance coefficients that are estimates needing measurement, is:

- **Ghost insertion:** 3–6% resistance gives 6–12 kN at full insertion.
- **Toe:** per lane, N(tan θ + μ) ≈ 2.5 kN × 0.27 ≈ 0.7 kN, well below the floor friction on the pallet's grounded remainder.
- **Carry rolling:** about 2% gives 4 kN, plus 6 kN on a 3% grade.

All are within the 15 kN stroke rating and small against the forklift braking loads that wheel chocks and vehicle restraints already resist.

Each carry wheel sees at most about 1.2 kN, within the paired-bearing capacity. Roller line loads are a few N/mm, far gentler than forklift tyres on the trailer floor or leveler. Compression buckling of the hinged train is bounded by the ±3° stops and suppressed where freight sits on it. Ghost pinning requires contact friction to exceed grade plus resistance (about 0.1), which wood on steel and polyurethane on wood satisfy. The clearance prerequisite is about 57 mm of added load height under the door header.

## Implementation Readiness & Key Constraints
- **Months 0–12:** build a single-lane, 4 m rig; measure ghost and carry resistance on hardwood, aluminium T-floor and dock concrete; run toe trials on new and damaged GMA pallets.
- **Months 12–24:** build a full 16 m train with a sill drive at one pilot dock; cross levelers; validate the interlock.
- **Months 24–48:** multi-site pilots; safety certification; open interface specification for sockets and bus.

Components are commodity: steel tube, lay-flat hose, 608 bearings, pneumatic valves and industrial fieldbus. Estimated cost is $40–70k per train, a few hundred dollars per door for sockets, and $8–15M of development to reach pilots, far below the ceiling.

Constraints are a straight 16 m staging lane behind the door, clean floors, shop air, and driver removal of load bars as today. Train mass is about 2 t (estimate), so it needs the stroke unit or a tug to move between doors.

## Utility & Purpose
The train converts a 30–60 minute serial forklift task into a transfer of a few minutes and removes the need for dock labour to be free when the truck arrives. Inbound loads are placed on the floor en bloc for later breakdown. Outbound loads are staged on the floor in advance and inserted when the truck docks. Drivers stop waiting, in line with the stated problem of detention at roughly 39% of stops. Beneficiaries are drivers and small carriers, who bear unpaid waiting; receivers such as grocery and retail distribution centres; and shippers without drop-trailer programmes. It works with existing pallets, trailers, levelers and restraints.

## Potential Applications & Impact
Immediate uses are live-unload receiving docks, cross-docks (pick, consolidate, re-insert) and LTL terminals building multi-stop loads from separately staged groups. Extensions include ISO containers at transload sites, refrigerated docks where shorter door-open time saves energy, air-cargo build-up areas, and metered set-down in manufacturing line-side lanes.

For the Physical Internet, the train is a vehicle-agnostic node interface: any floor becomes a transfer buffer, so relay and hub networks can exchange full loads between ordinary trailers without standard containers or trailer swaps. Per-rank weighing adds load-distribution data that can reduce overweight-axle reloads. As an open publication, the ghost/carry rank and its interlock rules could become a common building block for low-cost dock automation.

## Market/Adoption Feasibility (If Applicable)
Adoption needs no cooperation from carriers or trailer makers; a single facility can deploy unilaterally and see benefit at its own doors. One train can serve several doors because it does not stay under the load. At the estimated cost, payback depends on detention fees avoided, door turns gained and forklift hours shifted off-peak; these are site-specific and unverified. Barriers are staging-lane geometry, floor cleanliness discipline, mixed freight (floor-loaded cartons are excluded) and safety approval of a moving floor-level machine. Enablers are commodity parts, standard dock air and existing warehouse and yard management system appointment data.

## Risk & Counterarguments
- Stretch-wrap tails, broken bottom boards, protruding nails or debris may jam rollers or snag the toe.
- An isolated light pallet on a slick floor may be pushed and not climbed.
- Ghost resistance may exceed estimates on rough floors.
- Mixed-mode boundaries cause local slip under the minority-loaded pallet edge.
- Tall, unstable loads may shift during the 52 mm lift.
- Pinch and trip hazards require guarding, light curtains and compliance with applicable machinery and workplace safety rules.

Critics may argue that scaling the RollerForks principle is obvious. The answer is that the per-rank switchable transmission and its coordination logic, not the roller pair, deliver the new functions.

## Open Questions & Future Research Directions
- Measured resistance and wear of sleeved rollers over debris and moisture.
- Optimal toe geometry for damaged pallets and aluminium T-floors.
- Lateral tracking without steering on long strokes.
- Occupancy sensing robust enough to build the freight map.
- Weighing accuracy from hose pressure.
- Split left/right valves per rank to move pallet columns independently.
- Powered ranks with independent top and bottom drives, generalizing v_load = v_train + v_top to conveyor mode. This is an optional embodiment with higher cost and thickness.
- Lighter aluminium or composite rollers, and a container-length variant.
- A formal safety proof of the catch/feather interlock.
- An open standard for sill sockets and bus messages.

## Novelty Threshold Justification
**Medium Novelty.** The passive counter-rotating roller pair is known (RollerForks; Cascade US8752846), and a whole-load deck inserted and withdrawn alone is known (EP0467586A1 / US5374151). Three things are new relative to them:

1. An articulated, trailer-length train of ranks, each switchable between a stationary-load and a carry transmission state by a pneumatic wheel-lift that also brakes the upper rollers.
2. Coordinated mixed-state operation under a single stroke, with a ground-frame freight map and neighbour interlock, yielding consolidation, gap closing, metered set-down and axle balancing.
3. Fail-to-ghost safety and staggered pinning toes.

The three searches found no disclosure of this combination. They were not exhaustive.

## References & Prior Art Checks
- RollerForks principle: https://slipsheet-eltete.co.uk/attachments/rollerforks/ and https://meijer-handling-solutions.com/blog/2025/05/26/rollerforks-in-action/
- US7435047, fork-lift loading system with roller-driven surface: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7435047
- Cascade US8752846, roller load support: https://patents.google.com/patent/US8752846
- EP0467586A1 / US5374151, whole-load deck: https://patents.google.com/patent/EP0467586A1/en and https://patents.justia.com/patent/5374151
- US5181820A, separately driven roller sections: https://patents.google.com/patent/US5181820A/en
- From recall, no URL: Joloda Hydraroll, Ancra Systems, Actiw LoadPlate, Keith Walking Floor, Slip Robotics.

**Prior art searched:**
1. "RollerForks two layers of rollers roll under load palletless handling load stays stationary lower rollers floor upper rollers counter-rotate". Used: the Eltete and Meijer pages and US7435047.
2. "patent truck trailer loading plate "upper rollers" "lower rollers" counter-rotating inserted under entire load unmodified trailer whole load unloading at once". Used: US8752846, EP0467586A1, US5374151.
3. "segmented roller deck individually switchable sections counter-rotating rollers "load remains stationary" or carry mode selectively, trailer loading unloading pallets on floor, gap closing consolidation, patent". Used: US5181820A; the remaining results were partial or irrelevant matches.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/treadmill-clutch-roller-trains-for-whole-trailer-load-transfer-on-unmodified-trailer-floors)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-treadmill-clutch-roller-trains-for-whole-trailer-load-transfer-on-unmodified-trailer-floors)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-treadmill-clutch-roller-trains-for-whole-trailer-load-transfer-on-unmodified-trailer-floors)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Treadmill-Clutch-Roller-Trains-for-Whole-Trailer-Load-Transfer-on-Unmodified-Trailer-Floors.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Treadmill-Clutch-Roller-Trains-for-Whole-Trailer-Load-Transfer-on-Unmo.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Treadmill-Clutch-Roller-Trains-for-Whole-Trailer-Load-Transfer-on-Un.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/hYkGhEIuoaTfniQfht6HRVsmW2U8UgIIcSt2-_C62uk)
- [View Implementation Guide on Arweave](https://arweave.net/Quq7pWdbRkDe-bSi7dtO81qCjcsVLcUdpWb5tYlOl-k)

**Suggested Citation:**
> Unpatentable.org (2026). *Treadmill-Clutch Roller Trains for Whole-Trailer Load Transfer on Unmodified Trailer Floors.* Defensive Publication Series.
> https://unpatentable.org/innovation/treadmill-clutch-roller-trains-for-whole-trailer-load-transfer-on-unmodified-trailer-floors

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Physical Internet",
  "published": "2026-12-09",
  "arweave_main_tx": "hYkGhEIuoaTfniQfht6HRVsmW2U8UgIIcSt2-_C62uk",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Quq7pWdbRkDe-bSi7dtO81qCjcsVLcUdpWb5tYlOl-k",
  "value_unlocked": "$26B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
