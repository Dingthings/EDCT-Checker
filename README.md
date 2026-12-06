# EDCT Flight Lookup

FAA EDCT / ground delay program lookup with release (p-time) tracking and tower hours.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.1.2** | 2026-11-30 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.5.3** | 2026-12-05 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

Every version is listed under [Releases](https://github.com/Dingthings/EDCT-Checker/releases) with its notes and the HTML file.

## In beta, not yet in main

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

### v2.4.8 (2026-12-04)
- Flight details no longer show tower hours for the origin and destination; tower hours stay in the Tower hours window.

### v2.4.7 (2026-12-04)
- Source box: heading renamed "Source"; flights line shows the live AADC feed address with DEN as the example (the feed uses FAA codes, not K-prefixed ICAO).

### v2.4.6 (2026-12-04)
- Data sources box reformatted into a labelled list (flights & EDCTs, ground delay programs, tower hours, time zones) with links to the FAA sources; the confirm-with-airline note is set apart.

### v2.4.5 (2026-12-04)
- Tower hours: "FAA NASR 28-day data" in the Source line now links to the FAA NASR subscription page for that cycle.

### v2.4.4 (2026-12-04)
- Tower hours window: "Zulu" row renamed "Hours".

### v2.4.3 (2026-12-04)
- Tower hours show Zulu only (local time in brackets and the "Local" row removed); the window keeps the Zulu, FAA text and Local time rows.

### v2.4.2 (2026-12-04)
- Seasonal tower hours (e.g. KVGT "0600-2000 OCT-MAR; 0600-2100 APR-SEP") now pick the schedule for today's date and show OPEN / CLOSED with Zulu times. Also handles date ranges like "1 NOV-15 MAR" / "OCT 1-APR 30" and DST-based schedules ("DALGT TIME" / "STANDARD TIME", "EST / EDT"). Schedules that still can't be read reliably are shown as the FAA text.

### v2.4.1 (2026-12-04)
- Tower hours show Zulu first (e.g. "CLOSED now · 1400-0400Z (0700-2100 MST)"), with a separate Zulu row in the Tower hours window. Zulu equivalents are for today's date, so they shift by an hour when DST starts or ends.

### v2.4.0 (2026-12-04)
- Tower hours are now built in: the FAA NASR tower-hours table (737 towers, effective 2026-11-26; the same FAA data AirNav shows) is embedded, so no PDF and no links. Look up any airport, and flight details show OPEN / CLOSED for origin and destination.
- Times shown in airport local time with the Zulu equivalent. FAA "Z++" hours are moved 1 hour earlier during DST; weekday/weekend schedules are handled. Seasonal or special schedules are shown as the FAA text.
- Removed: Chart Supplement PDF upload / link loading and the AirNav links. The page warns when the embedded data is older than one 28-day cycle.

### v2.3.1 (2026-12-04)
- AirNav link (opens airnav.com in a new tab) for every airport in the Tower hours window and for the origin and destination in flight details, so tower hours can be checked even without a loaded Chart Supplement. AirNav shows tower hours in local time, already adjusted for DST.
- Disclaimer added: tower hours are for reference only, not for operational use.
- Parser fixes from testing on a real Chart Supplement page: ICAO codes printed with spaces, "svc continuous" towers, cycle dates read from the page footer, page-break text no longer runs into the airspace line.

### v2.3.0 (2026-12-03)
- New Tower hours button (header): load the FAA Chart Supplement PDF (single airport page or a regional volume) and look up any airport's tower / Class D hours, shown in Zulu and local with OPEN / CLOSED now.
- Hours marked ‡ are moved 1 hour earlier while Daylight Saving Time is in effect at that airport (Chart Supplement rule); unmarked hours are used as printed.
- Loaded airports are remembered in this browser; flight details show the origin and destination tower status when available. The cycle's expiry date is shown and flagged when out of date.
- Version 2.3.0 (2.2.x numbers were used by builds that were reverted).

## Main: v2.1.2 (2026-11-30)
- GDP detection: the FAA NAS Status, OIS and advisory pages cannot be read from a page hosted elsewhere (browser blocks them), so when NAS Status is unreadable the AADC control field is now trusted: anything other than "No GDP" counts as a ground delay program (shown as "per FAA AADC"). SFO/LAS-type GDPs now get the yellow banner and the main Quick select group instead of "possible GDP".
- New key under the flight list explaining the time letters (A, C, E, L, M, N, P, S, T) and the status pills.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR tower hours (built in, 28-day cycle). For reference only, not for operational use. This README is updated with each version.</sub>
