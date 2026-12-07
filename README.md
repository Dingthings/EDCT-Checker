# EDCT Flight Lookup

FAA EDCT / ground delay program lookup with release (p-time) tracking and tower hours.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.4.8** | 2026-12-04 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.5.9** | 2026-12-06 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

Every version is listed under [Releases](https://github.com/Dingthings/EDCT-Checker/releases) with its notes and the HTML file.

## In beta, not yet in main

### v2.5.9 (2026-12-06)
- D-ATIS: spelled-out runway pairs such as "RWY 1 6 LEFT 3 4 RIGHT CLOSED" (DEN) now read as 16L and 34R, so both ends show as closed.
- Cautions after a runway ("ALL RWY 8 ARRIVALS USE CAUTION FOR VNY EAST TRAFFIC PATTERN", BUR) no longer highlight it.
- A runway assigned for landing or departure that the same ATIS also lists as closed (CLT "DEPS EXPECT 18" with "RWY 19L, 18 CLSD") stays in the box with a red outline and ⚠, instead of disappearing.
- "PAEW OFF DEP END RWY 26 ON RWY 17 35" (PHL, work in progress) is not a departure runway.
- Runways in a sentence with DISREGARD (IAD "RNAV Y RWY 19C, RNAV Z RWY 19C, DISREGARD NOTE") are chart notes, not runways in use.
- Airport list: an airport you have typed in full (DEN / KDEN) stays in the list, highlighted, instead of the list closing; ▾ also highlights the current airport.
- D-ATIS: "VISA" / "VA" (visual approach) count as landing (OKC "SIMUL VISA RWY 35L AND RWY 35R"); runways only "AVBL ON RQ" (on request) are not in use.

### v2.5.8 (2026-12-06)
- Fix (phones / tablets): D-ATIS and Tower hours windows closed right after opening. The on-screen keyboard made the page look like a small window, which switched to the ATIS-only view. That automatic switch now happens only with a mouse / trackpad (desktop window resized small); on touch screens the windows stay open, and the boxes no longer grab focus, so the keyboard does not pop up by itself. Pop out still opens the ATIS-only view.

### v2.5.7 (2026-12-06)
- Tower hours: link to the airport's page in the FAA Chart Supplement search (current edition; the airport PDF is one click from there). The edition number is worked out from the date, so the link stays current.

### v2.5.6 (2026-12-06)
- D-ATIS fixes from a check of every airport on the live feed: "RNAV OFF THE GROUND DEPTG RWY 8R" is a departure, not landing (ATL; the nearest landing / departure word wins); "SIMUL DEPS IN USE, EXPECT 19L, 18" (CLT); "ARVNG AND DEPG" (BUR); "LND RY 4" (LGA); "7R, 7L APPROACHES IN USE" (ANC); "APPCHS" (MCO).
- Not runways in use (no highlight): tower frequency notes "TWR FREQ FOR RWY 10L" (FLL, PDX), "RUNWAY 8L/26R IS NOT GROOVED" and "HOLD SHORT OF RWY 9 IS 8100FT" (MIA).

### v2.5.5 (2026-12-06)
- Airport closed ("ARPT CLSD", "AD CLSD", "AIRPORT CLOSED") shown as a red AIRPORT CLOSED banner at the top of the ATIS with that NOTAM line; the phrase is red in the text, and the "runways not detected" box is hidden.
- Tower hours note shortened ("For reference only" is already at the top).
- Airport list matched to atis.info: Long Beach, Tucson and Fresno removed (no D-ATIS there), Van Nuys added, Palm Beach is KDJT (typing PBI still finds it). Autocomplete matches airport codes only (FAA or ICAO). List is A-Z; airports you have loaded 3+ times show first under "Frequent" (also first in suggestions), each with a plain-text preview of the runways in use (e.g. Ldg 34R 35L · Dep 25 34L).
- When landing and departing runways are the same, they show as one row: Landing & departing (Ldg/Dep in the preview). Partly different runways stay as two rows.
- More runway wordings from a check of all 76 airports on atis.info: "RY26L & RY26R", "VIS APR", "JETS DEPART RUNWAYS" (ONT), lists without commas "RY 18R 18C 18L" (MEM), "RWY 16 L/R" (VNY), "RWY 01" shown as 1 (ALB). Not runways in use: taxiway closures between runways (HNL), "NO CAT 3 ILS RUNWAY 30" (OAK), "PAPIS NOT INSTALLED" (OKC), condition codes without the word ("RWY 7L 5 5 5", ANC). "FIELD IS CLOSED" (SAN) also shows AIRPORT CLOSED.
- Arresting gear / approach-end notes ("RWY 1R APPROACH END BAK14, OTS") no longer highlight the runway.

### v2.5.4 (2026-12-06)
- D-ATIS shown as the raw ATIS text: information-letter tile, ARR/DEP label and time header removed. The opening section up to the end of the METAR (after the altimeter) is highlighted; the rest is plain text. Landing / departing runway boxes stay above the text.
- Source box: D-ATIS source (atis.info) and disclaimer added.
- Runway detection now reads RUNWAY, RY, "R WY" / "R Y" (broken spacing), RWY25 (no space), "17R AND LEFT" (= 17L) and spelled-out runways such as "RUNWAY 3 4 LEFT", also with "FULL LENGTH" / "AT BRAVO" between runways. Runways in use (landing / departing) are highlighted in the text again; other runway mentions (equipment out of service, obstacles, condition reports and braking action) stay plain.
- "Highlight runways" checkbox under the ATIS (window and pop-out) to turn runway highlighting off; remembered.
- When no runways are found, the box still shows Arrival or Departure.
- Loaded time and refresh link moved next to the Highlight runways checkbox.
- Pop out button in Tower hours too: opens the small window on the Tower hours tab.
- D-ATIS footer: source, Canada link and Full tool on separate lines.
- Link to the NAV CANADA ATIS page (AeroView) in the D-ATIS footer, and in the message when a Canadian airport (CY.. / CZ..) is looked up.
- Pop-out window: tabs to switch between D-ATIS and Tower hours (the airport carries over). On the full site they stay separate pop-ups.
- Light / dark button in the pop-out window, with its own setting independent of the main tool.
- D-ATIS footer (window and pop-out) shows the source; "⚠️ For reference only" sits at the top of the Tower hours and D-ATIS windows and the pop-out. Tower hours disclaimer marked with ⚠️.
- Airport box: list of US airports with D-ATIS drops straight down as you type, with the best match as grey ghost text (LA → LAX, KLA → KLAX, or a city such as Denver). Tab or → accepts, ↑/↓ picks from the list, Enter loads. ▾ button at the right of the box opens the full list.
- Runways are now assigned to landing or departing by the nearest landing / departure word (also "APP"), so one sentence with approaches and departures (LAX) is split correctly; runways without "RWY" after an approach word ("RNP APCHS 6R", "DEPARTURES IN PROG 25R", "ARR 6, DEP 1", "DEPS EXPECT 1L", "RNAV X 33L") are read too; "ILS RWY 10L IN USE" counts as landing. Not treated as runways in use (no highlight, not in the boxes): taxiway notes ("TWY C NORTH RWY 28R CLOSED" is not a runway closure), cautions, hold-short notes, approaches NOT AUTHORIZED, IM / OM and centerline lights OTS, DISREGARD notes, RAIL / REIL lights, marking / lead-off / centerline notes ("CL MARKINGS OBSCURED"), midpoint RVR, noise-sensitive notes, frequency notes ("RWY 17R AND RWY 17C TWR FREQ"), departure turn instructions ("RWY 20L DEPTS TURN LEFT") and "for correct RWY identification" notes; a closed runway never shows as in use. "RUNWAY 9R HOLDING PAD CLSD" (holding pad, exit, shoulder, lights, ILS closed) is not a runway closure. Approach line removed from the runway box (runways only).
- Closed runways (e.g. "RWY 16R CLSD") highlighted in red; closed taxiways are not highlighted.

### v2.5.3 (2026-12-05)
- D-ATIS simplified: decoded weather chips and flight-category badge removed (the original METAR text is shown); landing and departing runways stay as bold boxes; closed-runway row and CLSD / caution highlighting removed. Runway numbers in the text stay highlighted.

### v2.5.2 (2026-12-05)
- Fixed the D-ATIS pop-out window switching back to the full tool when snapped or resized: a popped-out window now stays ATIS-only at any size (also after reload), with a "Full tool" link to leave it.

### v2.5.1 (2026-12-05)
- D-ATIS made readable at a glance: big information letter, flight category (VFR/MVFR/IFR/LIFR), runways in use pulled out (landing / departing / closed) and the approach in use, the METAR part highlighted with altimeter, wind, visibility, weather, sky and temperature as chips. Runways, closures and cautions (LAHSO, wind shear, bird activity) are highlighted in the text.
- ATIS-only view: when the window is small (e.g. snapped into a corner, about 720 x 620 or less) the page shows just the D-ATIS and refreshes every 2 minutes; it goes back to the full tool when enlarged. Pop out button opens a small ATIS-only window. Last airport is remembered.

### v2.5.0 (2026-12-05)
- New D-ATIS button next to Tower hours: shows the current digital ATIS (arrival / departure or combined, information letter and time) for airports that have one. Source: atis.info (tested working from the hosted page).

### v2.4.9 (2026-12-05)
- D-ATIS button using datis.clowd.io (withdrawn: that feed refuses requests from the hosted page; beta reverted to 2.4.8).

## Main: v2.4.8 (2026-12-04)
- Flight details no longer show tower hours for the origin and destination; tower hours stay in the Tower hours window.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR tower hours (built in, 28-day cycle). For reference only, not for operational use. This README is updated with each version.</sub>
