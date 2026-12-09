# EDCT Flight Lookup

FAA EDCT / ground delay program lookup with release (p-time) tracking and tower hours.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.5.9** | 2026-12-06 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.6.11** | 2026-12-09 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

Every version is listed under [Releases](https://github.com/Dingthings/EDCT-Checker/releases) with its notes and the HTML file.

## In beta, not yet in main

### v2.6.11 (2026-12-09)
- Optional relay on your own computer (swim_relay.py), off until turned on under Source → SWIM relay: D-ATIS comes from the FAA (SWIM STDDS, shown as "FAA SWIM") and Wind Calc METAR / SPECI / TAF from aviationweather.gov. Whatever the relay doesn't have, or when it is off or blocked (e.g. work Wi-Fi), falls back to atis.info and Iowa Mesonet / NWS as before. Each label shows where it came from.

### v2.6.10 (2026-12-08)
- Narrow window / phone: Add flight comes first, then the flight details and the Flights list; Quick select, Notifications and Source move below the list. The flight details card uses smaller text so it takes less room.
- Wind Calc: each airport shows how many of its runways meet your minimum length / width (e.g. "Runways ≥ 9,000 × 150 ft: 3 of 6"), and the length × width column now also shows on phones.
- Every airport box (EDCT search, Tower hours, D-ATIS, Wind Calc) also takes the airline / IATA code where it differs from the FAA code, e.g. FCA for Glacier Park (FAA GPI, ICAO KGPI), MQT for Marquette (SAW), SCE for State College (UNV). FAA and ICAO codes still come first: an IATA code that is also another airport's FAA code keeps meaning that airport. 358 US airports, from OurAirports.

### v2.6.9 (2026-12-08)
- Wind Calc: TAFs issued by the airport's own weather office (e.g. KBUF) showed the bulletin header ("KBUF 081745 AAA TAFBUF TAF …"); only the TAF itself is shown now, and an amended or corrected TAF is labelled TAF AMD / TAF COR.
- Wind Calc: minimum runway length and width update the table as you type; values under 5000 ft / 100 ft go back to the minimum, since only runways at least that size are built in.

### v2.6.8 (2026-12-08)
- Wind Calc: a special report is labelled SPECI (in the label, the report text and the table column). Iowa Mesonet / NWS do not mark it, so a report away from the station's usual minute past the hour (e.g. :52) counts as a SPECI.

### v2.6.7 (2026-12-08)
- Wind Calc: with an ETA, a red "Low vis warning: below 2 NAVAID" shows when the TAF lines in effect then (prevailing, TEMPO or PROB) forecast visibility below 1 SM or a ceiling (BKN, OVC or VV) at or below 400 ft. TEMPO / PROB lines with no wind are now read too (they are still marked in the TAF).

### v2.6.6 (2026-12-08)
- Wind Calc: METAR was hours behind in 2.6.5 (SGF showed 1452Z), because Iowa Mesonet marks a report as routine or special only some time after it arrives. All reports are requested again and the 5-minute samples are skipped by their own markings instead (MADISHF tag, or an on-the-5-minute time with no remarks).

### v2.6.5 (2026-12-08)
- Wind Calc uses only published METARs and SPECIs. Iowa Mesonet also carries 5-minute ASOS samples formatted like a METAR (e.g. SGF 1730Z), which were showing up as the latest METAR; those are now skipped. The NWS fallback no longer uses its between-hour observations either.

### v2.6.4 (2026-12-08)
- Wind Calc: with an ETA entered, a red warning shows when the airport's tower is closed at that time (FAA tower hours, same data as the Tower hours window); seasonal / special schedules show the FAA text to check, and airports without a tower are noted.

### v2.6.3 (2026-12-08)
- Copy METAR leaves out the remarks (RMK …).

### v2.6.2 (2026-12-08)
- D-ATIS: 📋 Copy METAR button on each ATIS copies the weather part as a standard METAR (e.g. KDEN 081853Z 23009KT 10SM FEW150 02/M08 A3013 RMK AO2): ATIS name, information letter, spoken altimeter and periods removed, ICAO and day added; a special becomes SPECI.

### v2.6.1 (2026-12-07)
- Wind Calc: METAR and TAF are always shown for each airport (or a note when one is not available). METARs now come from the Iowa Environmental Mesonet in one request for all airports, so AWOS fields such as XWA that have no METAR text on NWS get the full current METAR (NWS is the fallback); TAF stays from NWS.

### v2.6.0 (2026-12-07)
- New 💨 Wind Calc button: enter one or more airports (e.g. DEN COS APA) and every runway at least 5000 ft long and 100 ft wide (FAA runway data built in, like the tower hours) is checked against the current METAR with your own crosswind and tailwind limits. Enter an ETA (HHMM Z) to also check the TAF line in effect then (plus any TEMPO / PROB covering it); the full TAF is shown with that line marked. Each runway end shows ✓ / ✗ with headwind or tailwind and crosswind, and a summary lists the runways within limits. Gusts and variable winds (180V240) count as the worst case, VRB as full crosswind and tailwind; a manual wind (e.g. 27015G25) can be entered instead. Limits, minimum length / width and the airport list are remembered; changing them redraws at once (weather is kept for 5 minutes). Weather from NWS (api.weather.gov).

### v2.5.10 (2026-12-07)
- D-ATIS: runway surface reports ("RWY 23 BARE AND WET", dry, snow, ice, slush, frost, compacted, % covered) are not highlighted as runways in use (BUF), nor are condition codes written "RWY 16 CC 5, 5, 5" (PVD).
- "VIS 26R, VIS 27L, VIS 28" (visual approach, ATL) counts as landing.
- A localizer frequency after the runways (DTW "SIMUL VISUAL RY 21L, RY 22R USE Z LOC FREQ 111.95 APCH IN USE") no longer hides them; only tower / ground / clearance frequency notes do.

## Main: v2.5.9 (2026-12-06)
- D-ATIS: spelled-out runway pairs such as "RWY 1 6 LEFT 3 4 RIGHT CLOSED" (DEN) now read as 16L and 34R, so both ends show as closed.
- Cautions after a runway ("ALL RWY 8 ARRIVALS USE CAUTION FOR VNY EAST TRAFFIC PATTERN", BUR) no longer highlight it.
- A runway assigned for landing or departure that the same ATIS also lists as closed (CLT "DEPS EXPECT 18" with "RWY 19L, 18 CLSD") stays in the box with a red outline and ⚠, instead of disappearing.
- "PAEW OFF DEP END RWY 26 ON RWY 17 35" (PHL, work in progress) is not a departure runway.
- Runways in a sentence with DISREGARD (IAD "RNAV Y RWY 19C, RNAV Z RWY 19C, DISREGARD NOTE") are chart notes, not runways in use.
- Airport list: an airport you have typed in full (DEN / KDEN) stays in the list, highlighted, instead of the list closing; ▾ also highlights the current airport.
- D-ATIS: "VISA" / "VA" (visual approach) count as landing (OKC "SIMUL VISA RWY 35L AND RWY 35R"); runways only "AVBL ON RQ" (on request) are not in use.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR tower hours (built in, 28-day cycle). For reference only, not for operational use. This README is updated with each version.</sub>
