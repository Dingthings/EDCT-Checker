# EDCT Flight Lookup

FAA EDCT / ground delay program lookup with release (p-time) tracking and tower hours.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.6.10** | 2026-12-08 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.6.32** | 2026-12-10 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

Every version is listed under [Releases](https://github.com/Dingthings/EDCT-Checker/releases) with its notes and the HTML file.

## In beta, not yet in main

### v2.6.32 (2026-12-11)
- Plane icon for the browser tab and home-screen shortcut.

### v2.6.26 (2026-12-10)
- Buttons give a small press-in when clicked or tapped (off when the system asks for reduced motion).

### v2.6.25 (2026-12-10)
- Source card: only the SWIM relay switch and its status stay visible; the data sources fold into a "Data sources" drop-down.
- Notifications card: shorter labels and status messages.
- A small browser window no longer switches to the D-ATIS-only view by itself; only the D-ATIS pop-out window uses it.

### v2.6.24 (2026-12-09)
- Wind Calc: shorter note, just "Wind components corrected for magnetic heading and variation."

### v2.6.23 (2026-12-09)
- Wind Calc: note under the key that wind components are corrected for magnetic heading and variation (METAR / TAF winds are true; runway numbers are magnetic, so components use each runway's true heading).

### v2.6.22 (2026-12-09)
- Advisories: ↻ refresh button next to the search; the list also refreshes by itself every 30 s while the window is open (every minute in the background with notifications on). The relay now also reads the FAA advisory list every 90 s, so advisories that FAA SWIM sends late or not at all show up within a couple of minutes.

### v2.6.21 (2026-12-09)
- New 📋 Advisories window (needs the relay): ATCSCC advisories from FAA SWIM for the last 24 hours, in order and straight across 0000Z (the FAA advisory page starts a new day at 0000Z). Newest first by default; search, type filter (GDP, ground stop, reroute, other) and full text on click.
- Desktop notifications for new advisories while the tool is open in a browser tab (all, only GDP / ground stops, or only your Frequent airports); checks every minute.

### v2.6.20 (2026-12-09)
- D-ATIS pop-out: an airport with separate arrival and departure ATIS shows one runway box at the top (landing from the arrival ATIS, departing from the departure ATIS), so the runways are visible without scrolling; the two ATIS texts follow, each labelled with its letter.

### v2.6.19 (2026-12-09)
- Tower hours: the Chart Supplement link and the heading use the airport's FAA code whatever you type (IATA CLD, ICAO KCRQ or FAA CRQ all link to CRQ; MQT and KSAW to SAW), shown as e.g. "CLD → CRQ".

### v2.6.18 (2026-12-09)
- Wind Calc: runway lengths shown in full (7,500 × 150, not 7.5k).
- Wind Calc: an airport with no runway in the built-in list still shows its METAR, TAF, tower and low-vis warnings, with a note that its runways are under 5,000 × 100 ft.
- Wind Calc: KCRQ (Palomar, runway 06/24, 4,897 × 150 ft) added to the runway list as an exception to the 5,000 × 100 ft minimum; it is always checked and marked as below the minimum.

### v2.6.17 (2026-12-09)
- D-ATIS: PRM approaches count (ATL "ILS 8L, ILS PRM 9R, ILS PRM 10": landing 8L, 9R, 10); runway lists joined with OR count (FLL "ILS APCH RWY 10L OR 10R"); runways in a tower-frequency note are no longer highlighted (MIA "RWY 8L, RWY 8R FREQ 118.3 RWY 9, RWY 12 FREQ 123.9") or in "RUNWAY 9R LAHSO SIGNS NOT IN SERVICE" (ATL).

### v2.6.16 (2026-12-09)
- Fix: FAA AADC keeps the last program snapshot of an airport for months (e.g. CLL from 20 Dec 2025, SUN from July), and the tool counted those as current, so Quick select listed old programs as "Ground Delay Program in effect" and a lookup could match an old flight. AADC data more than 6 hours old is now treated as no current program: Quick select skips it, and a lookup says there is no current FAA data for that airport (with the date of the old snapshot).
- With the relay on, the GDP check uses the official FAA NAS Status list through the relay (the browser cannot read it directly); without it the AADC control field is used as before.

### v2.6.15 (2026-12-09)
- Relay is on by default in the beta build (main stays off); your own switch setting wins. If the relay can't be reached it is turned off for that visit with a red note, and the tool uses atis.info and Iowa Mesonet / NWS.
- Source lines follow the relay switch: D-ATIS says "FAA SWIM (relay), atis.info if missing" and Wind Calc says "aviationweather.gov (relay), Iowa Mesonet / NWS if missing" while the relay is on; with it off they name atis.info and Iowa Mesonet / NWS as before.
- Tower hours note shortened to "Does not include holidays, NOTAMs or temporary closures." (the For reference only warning and the Chart Supplement link already say to check).

### v2.6.14 (2026-12-09)
- Narrow window / phone: the top bar is compact: the title shortens to EDCT, the clock shows only the Zulu time, and Tower hours, D-ATIS, Wind Calc, the main / beta switch and the theme button show just their icons (names on hover), so the bar takes one line instead of three.
- D-ATIS: runways in obstacle notes (SLC "UNLIGHTED CRANE 120 FT AGL 1531 FT EAST OF RWY, 17") are no longer highlighted as in use. On phones the version pill is hidden (the version is still in the Version section at the bottom).

### v2.6.13 (2026-12-09)
- D-ATIS: runway pairs spoken with a one-digit end, e.g. LAX "RWY 2 5 LEFT 7 RIGHT CLSD" (25L / 7R), are read as one runway: both numbers are marked closed.
- D-ATIS: "AP CLSD" (e.g. FAA LGA text "LGA AP CLSD UNTIL 1100Z") now shows the red AIRPORT CLOSED banner, like AD / ARPT CLSD.

### v2.6.12 (2026-12-09)
- SWIM relay: built-in relay address, used when "Use relay" is turned on (still off by default). There is no address to enter.

### v2.6.11 (2026-12-09)
- Optional relay on your own computer (swim_relay.py), off until turned on under Source → SWIM relay: D-ATIS comes from the FAA (SWIM STDDS, shown as "FAA SWIM") and Wind Calc METAR / SPECI / TAF from aviationweather.gov. Whatever the relay doesn't have, or when it is off or blocked (e.g. work Wi-Fi), falls back to atis.info and Iowa Mesonet / NWS as before. Each label shows where it came from.

## Main: v2.6.10 (2026-12-08)
- Narrow window / phone: Add flight comes first, then the flight details and the Flights list; Quick select, Notifications and Source move below the list. The flight details card uses smaller text so it takes less room.
- Wind Calc: each airport shows how many of its runways meet your minimum length / width (e.g. "Runways ≥ 9,000 × 150 ft: 3 of 6"), and the length × width column now also shows on phones.
- Every airport box (EDCT search, Tower hours, D-ATIS, Wind Calc) also takes the airline / IATA code where it differs from the FAA code, e.g. FCA for Glacier Park (FAA GPI, ICAO KGPI), MQT for Marquette (SAW), SCE for State College (UNV). FAA and ICAO codes still come first: an IATA code that is also another airport's FAA code keeps meaning that airport. 358 US airports, from OurAirports.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR tower hours (built in, 28-day cycle). For reference only, not for operational use. This README is updated with each version.</sub>
