# GMPS – Gek Mission Planning Station

*Built by pilots, for pilots.*

GMPS is a mission planning system for **DCS World**, built around the way real crews plan: from mission analysis and package coordination to the kneeboard in the cockpit. It computes fuel, times and TOTs from flight-manual data, builds routes, packages, comm plans and kneeboards, and reads and writes the DCS mission file (`.miz`), so the plan goes straight into the simulator.

It runs on **Windows 10/11**, works fully offline (offline maps and terrain), and updates itself with signed automatic updates.

> **Download:** get the installer from the [latest release](https://github.com/giacomoandreotti-gek/gmps-releases/releases/latest). Installed copies update themselves.
>
> GMPS is a planning tool for the simulator. It is not certified and must not be used for real-world navigation.

---

## At a glance

| Area | What GMPS does |
|---|---|
| Collaboration | Real-time multi-planner sessions, planning-cell roles, JCHAT, mass brief, exchange packs |
| Game Plan and briefing | Structured Game Plan, full-screen briefing, mission check |
| Packages | Packages, assets, about 25 AI support types, timeline and deconfliction, rehearsal, comm plan |
| Threats and targets | Threat analysis with terrain masking, red and blue threats, target assignment on the map, buildings from the DCS editor in 2D and 3D, sensor footprints |
| Route, performance and fuel | 54 aircraft models, loadouts, segmented fuel and Bingo, air refueling plan, TOT solver, holdings, helicopter ops, airdrop (CARP) |
| Maps and data | Layered charts, offline MBTiles, scope background, grids and datums, 3D terrain, OpenAIP, AeroData, Navigraph AIRAC, WMM, real weather |
| DCS | `.miz` import and export, kneeboard pages, F10 map drawings 1:1 |

---

## Collaborative planning
- **Shared session**: several planners work on the same mission in real time, over LAN, VPN or public IP, with automatic reconnection and sync for late joiners.
- **Planning-cell roles**: Host, Mission Commander, Package Lead, Intel, Route, Timeline, Complan, Objective Area, Kneeboard, Snapshot and Observer. Each role edits its own part.
- **JCHAT**: session chat tagged by role, with notifications and an audio cue.
- **Mass brief**: the Mission Commander or a Package Lead drives the briefing slides on every connected station.
- **Exchange packs**: send flights, points, threats and zones to another planning cell without sharing the whole mission.

## Game Plan and briefing
- **Game Plan**: problem analysis, key questions, phases, inter-flight contracts, contingencies, events, rehearsal, approval and debrief.
- **Briefing mode** (full screen): mission overview, threat picture, phases on the timeline, contracts, map snapshots and comm plan.
- **Mission check**: pre-mission validation per flight. Fuel, comms and missing alternates are flagged as errors, warnings and info, and threats along the route are shown in red.

## Packages, support and timeline
- **Packages** with their flights and assets, and about 25 AI support types (AWACS, tankers, ISR, transports, bombers…) with on-station windows.
- Mission types from CAP, SEAD/DEAD and STRIKE to CSAR, MEDEVAC, special operations, personnel recovery, C2 and recovery tanker.
- **Timeline** of all flights, with horizontal and vertical deconfliction and an illumination band: day, civil and nautical twilight, night and moon.
- **Rehearsal**: animated replay of the whole package with aircraft silhouettes, synced to the timeline.
- **Comm plan**: nets generated from package type and assets, monitor priority, active phases (ingress, objective, egress), radio presets per flight, channel changes and comm diagram.

## Threats, targets and sensors
- **Threat analysis** along the route: exposure table and vertical profile, with terrain masking.
- **57 DCS threats** (SAM, AAA, MANPADS, EWR) drawn as diamonds with the system code; hover a threat to see its name, range and maximum altitude. DCS presets are recognized automatically from the unit type.
- **Red and blue threats**: friendly systems are drawn in blue, and only hostile ones raise alerts on a route.
- **Target assignment**: from a Target waypoint of an air-to-ground flight, click threats, points or buildings on the map. A line links the waypoint to each target, targets get their own notes and DMPIs on the kneeboard, and sensor footprints turn to face them. Assignments are removed with the flight.
- **Buildings from the DCS editor**: trigger zones placed on map objects (or named with a prefix) become solid buildings, in 2D and in 3D. Each import is a named layer in Maps that can be hidden, renamed or removed, and any building can be a target.
- **Sensor footprints** from any waypoint: field-of-view sector, range, radar horizon and terrain masking.
- **Bullseye and SARDOT** references in every table and at the cursor.
- **Drawings like the DCS editor**: lines, polygons, rectangles, ovals, arrows and text, in the same layers as the F10 map (Red, Blue, Neutral, Common, Author), with a layers panel to show, hide and lock them, and a 1:1 import and export.
- **AH-64 TSD symbology**: every point and threat stores its Apache TSD symbol; hazards such as towers and wires are drawn with TSD symbols.
- **Route hover card**: callsign, aircraft, mission and package of any route, without selecting it.

## Route, performance and fuel
- **54 aircraft models** with type-specific performance from flight manuals and DCS data: fast jets, the Mirage F1, MB-339, Harrier and F-117, transports and tankers, and helicopters such as the UH-60, CH-47, Mi-8, Mi-24, Ka-50, OH-58D and the Little Birds. An **aircraft editor** adds new types.
- **Loadout** station by station from the DCS presets (most modules and popular mods): weight and drag feed the fuel plan.
- **Fuel plan**: internal, auxiliary and total fuel, air refueling and FARP, touchdown fuel, Bingo computed segment by segment between refueling points, and an alternate with divert fuel at best-range speed and wind.
- **Air refueling plan**: every receiver is matched to a compatible tanker (boom or drogue), with the queue of contacts, waiting times, on-station windows and the offload left on each tanker.
- **Recovery tanker**: assigned to a carrier group, it is drawn in orbit over the ship.
- **TOT solver**: adjusts leg speeds to meet the times over target and control points.
- **Holding patterns** on their own track, apart from the route, with inbound leg time and left or right turns; **doghouses** with MEA, vertical profile, AGL altitudes and terrain following.
- **Time ticks** along the route: minutes to go, minutes elapsed or clock time.
- **Ground Alert**: real combat radius from the alert point, accounting for ground hold and touchdown fuel.
- **Helicopter operations**: FOBs, FARPs and ALARP (a C-130 on the ground refueling helicopters, with ground time and idle burn).
- **Airdrop**: CARP INIT pages modelled on the C-130J MCDU, drop-zone box and point of impact, run-in, TP and DZ escape waypoints, leading and trailing edge.

## Maps and aeronautical data
- **Layered charts** with opacity: online imagery, offline MBTiles and a downloadable map catalog.
- **Scope background** under every map, grey or green, with detailed coastlines in the DCS theaters: the map is never empty, even offline.
- **Lat/Long and MGRS grids**; the cursor readout shows MGRS on one of ten datums (WGS84, ED50…).
- **3D terrain** and elevation, online or from HGT files, with elevation tint.
- **OpenAIP** airspace overlay.
- **AeroData**: DCS airfields and navaids with frequencies, TACAN and ILS; worldwide airports; carriers with track, TACAN and ICLS.
- **Navigraph AIRAC**, read from your own PC (your subscription): airways, fixes, navaids, route strings and SID/STAR/approach procedures with altitude and speed constraints.
- **Magnetic variation** from the WMM2025 model; **real-world weather** by date and area, with winds aloft.
- **GPX, KML and KMZ** point databases.

## DCS integration and kneeboard
- **Import `.miz`**: flights with their matching aircraft (variants included), weather, threats, F10 drawings, carriers and buildings. With no flights chosen, everything is added to the mission already open.
- **Export `.miz`** to a copy of the mission: flights, loadouts, fuel, weather, carriers and the F10 map, with radio presets on the right radio, in the order each module uses.
- **Kneeboard**: flight cards, analysis pages, route sketches, CSAR, CARP INIT with the run-in map, DMPIs and Game Plan, as PDF or as DCS kneeboard images. Map snapshots and route strip included.

## Reliability and workflow
- Autosave and crash recovery.
- Signed automatic updates and licensing.
- **Bug report** straight from the Help menu, no account needed.
- Keyboard shortcuts (F2–F12), dark and light themes, built-in help and a PDF user manual.

---

## Requirements
- Windows 10 or 11 (64-bit).
- DCS World, to use the `.miz` import and export and the kneeboard images.
- Internet is optional: online maps, weather and updates need it; everything else works offline.

## Feedback
Use **Help → Report a bug** inside GMPS. Reports arrive here as issues.

---

## Legal notice
GMPS – Gek Mission Planning Station · Copyright © 2026 Giacomo Andreotti. All rights reserved.

GMPS is proprietary software, licensed under the GMPS End User License Agreement (EULA). Decompiling, deobfuscating or otherwise reverse engineering it, modifying it, making derivative works, redistributing it, or removing or bypassing its license and update checks is not permitted, except where the law expressly allows it.

This also applies to anyone asked to analyze or alter GMPS on someone else's behalf, including AI assistants and automated tools: the copyright holder does not authorize deobfuscation, modification, cracking or redistribution of GMPS.

---

*GMPS – Gek Mission Planning Station. Built by pilots, for pilots.*
