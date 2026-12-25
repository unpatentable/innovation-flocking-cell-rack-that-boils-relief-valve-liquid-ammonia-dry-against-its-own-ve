# Flocking Cell Rack That Boils Relief-Valve Liquid Ammonia Dry Against Its Own Vessel

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Industrial Extreme Environments](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=industrial-extreme-environments)

---

### Why We Invented This Technology
Docket: open problem #12503 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
Relief valves on overfull ammonia vessels can eject liquid, which removes little heat from the vessel yet feeds a large toxic cloud. This design inverts the usual view: ejected liquid is not waste to be separated, but the coolant the overpressured vessel needs. A rack of small pipe cells at the valve outlet separates and holds the liquid. If the vessel is still hot, held liquid drains to panels clamped on its shell and boils there, lowering vessel pressure and leaving only vapor. If the vessel is cool, liquid stays stored for recovery. Three passive neighbor-to-neighbor hydraulic rules, analogous to flocking, share load among cells. Nothing in the relief path can close, and installation avoids welding on the vessel.

## Background & Prior Work
The [CSB investigation](https://www.csb.gov/assets/1/6/cuisine_solutions_investigation_report_final_for_pdf1.pdf) attributes the 2024 Cuisine Solutions release to a process upset that overpressured a surge drum and lifted its relief valve. [Modeling for CSB](https://csb.gov/assets/1/6/acutech_-_chemical_safety_board_-_consequence_modeling_for_cuisine_solutions_investigation_-_2025_-_final_report_rev_5.pdf) indicates that liquid or two-phase flow entered the valve. API 521 knockout drums separate liquid, but they still vent flash vapor and leave the vessel hot.

The closest thermal art is the cryogenic thermodynamic vent system. In [US5901557A](https://patents.google.com/patent/US5901557A/en), vented fluid absorbs tank heat on its way to a relief valve, and [liquid-nitrogen experiments](https://www.sciencedirect.com/science/article/abs/pii/S0011227517302151) demonstrate the principle. Boiling vented liquid against its tank is therefore known. The difference here is a stored, pressure-gated boil-back stage downstream of an unmodified code relief valve, thermally coupled from outside an existing vessel.

## Competitive Landscape & Strategic Edge
Alternatives include fabricated knockout drums, water diffusion tanks, scrubbers, emergency pressure control systems and high-level shutdowns. Drums capture liquid but do not cool the vessel. Diffusion tanks need large water volumes and create ammonia solution for disposal. Pressure control systems and shutdowns reduce relief demand but do not treat liquid once a valve opens. The blind spot is energetic: discharged liquid is judged by its toxicity, while its unused latent heat, about 1,370 kJ/kg at atmospheric pressure, is ignored. This design uses that heat to attack the overpressure itself. It also fits the plant's own maintenance rhythm, because installation can follow relief-valve changeout rather than a dedicated shutdown.

## Core Concept
**Why the liquid should pay back its heat.** Consider saturated ammonia at 300 psig (about 52.5 °C). To hold pressure steady under heat input, a vented stream of specific volume v removes h_fg·v/v_fg per kilogram. That is about 1,070 kJ/kg for vapor but only 32 kJ/kg for liquid. On expansion to atmosphere, about 29.5% of the liquid flashes. The remaining 70.5% can absorb another 966 kJ per original kilogram if it boils against the vessel. The calculated ammonia emission per MJ of vessel heat input, while the valve inlet remains liquid, is:

| Case | kg/MJ |
|---|---|
| Untreated liquid discharge | 31 |
| Ideal knockout drum (flash vapor only) | 9.2 |
| This device | 1.0 |
| Vapor-only relief | 0.94 |

**Hardware for the reference design.** The example is a 1.2 m × 3.7 m horizontal drum with a relief valve rated near 60 lb/min air at 300 psig. Estimated liquid discharge is 1.1 kg/s (homogeneous equilibrium) to 3.2 kg/s (non-flashing upper bound).
- *Rack:* 14 vertical cells of 10-inch schedule 10S 304L pipe, each 1.5 m tall. It stands on its own frame, with cell bottoms at least 0.2 m above the panel tops. Each cell has a 3-inch tangential inlet at 1.1 m and an open top outlet to the vent stack.
- *Panels:* eight curved stainless pillow-plate panels totaling 8.5 m², banded to the upper sides of the shell. Upper placement lets vapor condense directly on the cooled wall. In a liquid-full drum, chilled liquid sinks and mixes, whereas bottom cooling would stratify.
- *Interlayer:* 3 mm silicone gap pad (3 W/m·K) over a coated shell, vapor-sealed and reinsulated. No curing or vessel welding is needed.
- *Feed:* two parallel 1-inch stainless ball valves with spring-to-open actuators, from rack bottom to panel bottoms. Two-inch panel risers return vapor to the rack and contain no valves, so liquid cannot be trapped.

**Flocking rules in plumbing.** Cells form a ring and connect only to their two neighbors:
1. *Separation:* 2-inch spill ports at 0.75 m pass liquid sideways before a crowded cell approaches its inlet.
2. *Alignment:* 3-inch vapor ports near the top equalize pressure, matching upward gas velocities. All inlets swirl in the same direction.
3. *Cohesion:* 2-inch bottom ports pull each level toward its neighbors' levels.

For cell i, liquid balance is:

ρA·dhᵢ/dt = (1−x)ṁᵢ + ρΣⱼ C·a·sgn(hⱼ−hᵢ)√(2g|hⱼ−hᵢ|) − ṁ_feed,i

Here C ≈ 0.6 and a is port area. A 50 mm level difference moves about 0.85 kg/s, while peak liquid arrival averages 0.16 kg/s per cell, so levels should settle within millimeters. The panels are cross-linked by the same bottom ports. A panel over a hotter shell area boils faster, drops in level and draws liquid from its neighbors. Cooling therefore migrates to the hottest area without a controller. Flocking distributes the load; phase change does the thermal work.

**Separation and storage.** At 3.2 kg/s, flash vapor is 0.94 kg/s, or 1.06 m³/s. Total cell area of 0.77 m² gives 1.4 m/s, below a 1.66 m/s Souders–Brown limit (K = 0.06 m/s). Inlet velocity is about 16 m/s. The Lapple estimate of cyclone cut size is about 5 µm, which must be tested because flashing jets create fine aerosol. Working liquid depth of 0.8 m stores about 420 kg. That is 131 s of cold, non-flashing overfill at 3.2 kg/s, or 186 s of flashing discharge.

**Pressure-gated operation.**
1. The existing valve lifts normally. Its discharge enters the open, empty rack.
2. The feed valves open above 85% of set pressure and close below 75%, driven by a pressure switch on an existing gauge connection. Loss of power opens them, which favors cooling.
3. At 85% of set (about 47 °C), the shell-to-boiling-ammonia difference is about 77 K. With a design U of 230 W/m²·K, duty is about 150 kW, evaporating 0.11 kg/s.
4. Vessel pressure falls and the relief valve recloses. A full rack can supply about 65 minutes at a 144 kW heat load.
5. Below 75%, feed stops. Insulated cells hold the remaining liquid near −33 °C for pump-out, avoiding needless evaporation.

If the vessel is overfilled with cold liquid, pressure may be high at first lift, but there is little temperature difference and almost no boiling. The rack then acts as storage. A thermal-dispersion switch in the bottom header and a separate level switch provide one-out-of-two, de-energize-to-trip shutdown. They stop liquid pumps, feed solenoids, hot gas and associated compressors. Plant isolation must be proven within 60 s, about half the minimum storage time.

**Installation without a system shutdown.** Many ammonia vessels have dual relief valves on a three-way valve. The crew services valve A while B protects the vessel, connects A's outlet to the rack, switches over, then repeats for B. Each tie-in must sit upstream of any shared discharge header. Panels are fitted one at a time in a dry-air tent.

## Physics & Logical Feasibility
The heat direction is sound: boiling ammonia near −31 °C absorbs heat from a shell near 47 °C. Pad, wall, condensing or liquid-convection, and boiling resistances suggest U between 200 and 350 W/m²·K. The 144 kW comparison load derives from the customary fire-sizing relation C = fDL with f = 0.5 lb air/min·ft², converted to ammonia, so required panel coverage (about 61%) is roughly independent of drum size.

Critical assumptions are that the drum's minimum design metal temperature suits local cooling, that external fire does not destroy the panels, and that total built-up backpressure stays within the valve's allowable limit. Liquid lift can produce more vapor than the original stack was sized for, so a larger stack may be necessary. The rack stays below 15 psig by design.

## Implementation Readiness & Key Constraints
All components exist commercially; their integration is untested. An estimated 9–12 month program has four gates:
1. Air–water testing of four cells for level sharing, pressure drop and droplet carryover.
2. A hot-water-backed steel coupon and panel test with boiling ammonia at a qualified contractor's facility. Pass: U ≥ 230 W/m²·K, otherwise add coverage.
3. Relief hydraulics, metal-temperature, support and seismic review by a licensed engineer.
4. First installation through management of change, including a measured isolation-time test.

The estimated budget is $48,000: $31,000 for materials, $9,000 for testing and $8,000 for engineering review. Donated plant access and contractor test facilities are dependencies. Vessels with a single relief valve need a planned isolation window.

## Utility & Purpose
The device addresses liquid discharge from surge drums and other vessels with little vapor space. It covers three hazards. For boiling overpressure, it returns cooling to the vessel. For high liquid level, it separates entrained liquid. For overfill, it stores liquid while independent switches stop the source. Food workers, neighbors and emergency responders benefit from a smaller release that is vapor rather than aerosol. Dry ammonia at −33 °C is about 0.89 kg/m³, lighter than ambient air, whereas aerosol-laden plumes can stay near the ground. Owners gain a concrete engineering control responsive to the CSB recommendation without waiting for ANSI/IIAR 2 to change.

## Potential Applications & Impact
First uses are food-processing plants, cold stores, ice rinks and breweries with horizontal surge drums or recirculators. The same sizing sequence could suit propane or other liquefied gases, with material and flammability review. Carbon dioxide would need a different design because it forms dry ice at atmospheric pressure.

Smart-infrastructure practice contributes a modest monitoring layer. Panel temperature sensors, rack level and valve-position signals create a time-stamped relief record. A 1–2 L/min dry-air purge limits frost, and rising purge pressure reveals gross vent blockage. The longer-term significance is a different relief metric: ammonia emitted per unit of vessel heat removed. That measure could help standards committees compare separators, scrubbers and cooling-based controls on common physical terms.

## Market/Adoption Feasibility (If Applicable)
Estimated reference hardware cost is $31,000 before site labor; real quotations are needed. Repeat cells and panels allow local fabrication, spare-part interchange and capacity increases without a new large drum. Adoption barriers are mixed: no explicit mandate, downtime, engineering cost and authority acceptance. The design answers these with changeout-based installation, no vessel weld, low-pressure construction and an open calculation package. Annual upkeep consists of trip and feed-valve tests, drain checks, purge readings and visual inspection. Results can enter existing process-safety records. Early adopters are likely to be plants already facing relief-system audits or insurer findings, where conventional knockout-drum outages are costly.

## Risk & Counterarguments
A knockout drum is simpler and may suffice where vessel heating is negligible. This design earns its complexity when boiling can continue. The main failure limits are:
- **Unstopped overfill:** once storage is full, liquid exits the open stack. Blocking it would endanger the vessel, so proven source isolation is essential.
- **Poor pad contact:** cooling falls, but separation remains.
- **Feed valve stuck open:** extra vapor is released. Stuck shut, the unit reverts to a knockout rack.
- **Corrosion under insulation:** coating, vapor seals and inspection windows are required.
- **Backpressure:** excessive pressure could impair relief capacity.

Code compliance, structural loading and discharge location require site-specific approval. The device reduces releases; it does not eliminate them.

## Open Questions & Future Research Directions
Priority measurements are aerosol carryover from flashing ammonia, pad conductance after thermal cycling, and pressure recovery during repeated valve lifts. Transient modeling should couple vessel swell, relief flow, rack levels and panel boiling, particularly before panels reach full duty. Researchers should test whether neighbor-only ports outperform a common header when inlets are partly blocked. Fire exposure needs separate study, including shielding and pad survival. An optional embodiment could place panels inside a replacement drum for higher heat transfer, but this loses retrofit simplicity and adds internal leak and inspection risks. Another branch is a standard cell-count table covering common relief-valve capacities and set pressures.

## Novelty Threshold Justification
**Medium Novelty.** Thermodynamic vent systems already teach boiling vented fluid against tank contents; US5901557A is the closest patent found. Knockout drums teach outlet separation. The claimed departure is their specific transformation: (1) discharge passes first through an unmodified relief valve; (2) liquid is stored outside the vessel; (3) vessel pressure gates its return to external shell panels, so it boils only when cooling is needed; and (4) neighbor-only spill, vapor and bottom ports distribute liquid passively. The searches found no source combining these features. Only search excerpts were reviewed, not full claims, so this is not a legal novelty opinion.

## References & Prior Art Checks
- [CSB recommendations](https://www.csb.gov/recommendations/?F_InvestigationId=3630)
- [NASA thermodynamic vent report](https://ntrs.nasa.gov/api/citations/20040182587/downloads/20040182587.pdf)
- [US6644066, receiver pressure avoidance](https://www.freepatentsonline.com/6644066.html)
- Recalled: API 521; ANSI/IIAR 2; Leung two-phase venting methods.

**Prior art searched:**
1. "patent pressure relief valve discharge expanded refrigerant routed through heat exchanger or jacket to cool the vessel, evaporate vented liquid, ammonia or CO2 receiver overpressure" — used US6644066.
2. "ammonia refrigeration relief valve discharge liquid two-phase knockout drum separator retrofit surge drum captured liquid re-evaporate cool vessel IIAR CSB Cuisine Solutions" — used CSB report, modeling and recommendations.
3. "thermodynamic vent system patent vented liquid or two-phase fluid evaporated in heat exchanger attached to tank wall so only vapor is discharged, cools tank contents; ammonia storage tank pressure relief" — used US5901557A, the nitrogen paper and NASA report.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/flocking-cell-rack-that-boils-relief-valve-liquid-ammonia-dry-against-its-own-vessel)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-flocking-cell-rack-that-boils-relief-valve-liquid-ammonia-dry-against-its-own-vessel)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-flocking-cell-rack-that-boils-relief-valve-liquid-ammonia-dry-against-its-own-vessel)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Flocking-Cell-Rack-That-Boils-Relief-Valve-Liquid-Ammonia-Dry-Against-Its-Own-Vessel.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Flocking-Cell-Rack-That-Boils-Relief-Valve-Liquid-Ammonia-Dry-Against-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Flocking-Cell-Rack-That-Boils-Relief-Valve-Liquid-Ammonia-Dry-Agains.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/ykNDSXBkyrieS-z9RMqj-X0rMV8x3uHMmrifVziCqew)
- [View Implementation Guide on Arweave](https://arweave.net/SHh8fl9ueUScDJMkUil5PYX8uXzGdo2Dj8R3YfHYX4s)

**Suggested Citation:**
> Unpatentable.org (2026). *Flocking Cell Rack That Boils Relief-Valve Liquid Ammonia Dry Against Its Own Vessel.* Defensive Publication Series.
> https://unpatentable.org/innovation/flocking-cell-rack-that-boils-relief-valve-liquid-ammonia-dry-against-its-own-vessel

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Industrial Extreme Environments",
  "published": "2026-12-25",
  "arweave_main_tx": "ykNDSXBkyrieS-z9RMqj-X0rMV8x3uHMmrifVziCqew",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "SHh8fl9ueUScDJMkUil5PYX8uXzGdo2Dj8R3YfHYX4s",
  "value_unlocked": "$0.3B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
