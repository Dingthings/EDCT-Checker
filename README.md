# EDCT Flight Lookup

FAA EDCT / ground delay program lookup with release (p-time) tracking and tower hours.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.6.31** | 2026-12-10 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.6.34** | 2026-12-10 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

Every version is listed under [Releases](https://github.com/Dingthings/EDCT-Checker/releases) with its notes and the HTML file.

## In beta, not yet in main

### v2.6.34 (2026-12-23)
- Wind Calculator: when no METAR is available (or the latest is over 75 min old) for an airport with D-ATIS, the METAR is built from the D-ATIS weather, the same text as the D-ATIS window's Copy METAR, labelled "from D-ATIS".
- Wind Calculator: 📋 Copy all METARs and 📋 Copy all TAFs buttons above the results copy every airport's METAR or TAF at once.
- Runway and tower-hours data now update themselves each FAA 28-day cycle: the relay downloads the new FAA NASR files when a cycle takes effect and the page switches to them (the built-in copy stays as the fallback). Once loaded, the newer data is remembered in this browser, so it is used even with the relay off.

### v2.6.33 (2026-12-19)
- Wind Calculator: 📋 Copy buttons for each airport's METAR and TAF.
- Wind Calculator: a warning when the METAR is missing any of time, wind, visibility, sky condition, temperature, dew point or altimeter.
- Wind Calculator: when aviationweather.gov has no current METAR for an airport (the backup source was used, the METAR is over 75 min old, or there is none), a link opens that airport's weather.gov time series to check the latest observations.

### v2.6.32 (2026-12-19)
- Sort by P-time (earliest or latest first); flights without a P-time stay at the bottom.
- Flights list rows alternate plain and shaded, like a spreadsheet, so a long list is easier to follow.
- With more than 5 flights the list goes compact: the P-time box moves onto the flight-number line and local time sits next to the Zulu time, so more flights fit on screen.
- Stub-amended / re-filed flights show the regular flight number, with the amended callsign (e.g. UAL123L) small underneath.
- Advisories: the button shows how many advisories you have not read yet, and unread ones are marked with a dot in the list (opening one marks it read; "Mark all read" clears them). The count keeps updating in the background while the relay is on.
- Hidden darkness slider is now vertical (brighter at the top, darker at the bottom), and the middle of the range no longer looks muddy: the light side dims to a soft grey, the dark side runs from slate to black, and the accent blue and top bar change along with the page.
- Fixed repeat release-expiry notifications: each p-time now alerts once, even with several tabs open (main, beta, test) or when FAA data for the flight changes; releases that already expired before the page was open no longer pop up.

## Main: v2.6.31 (2026-12-11)
- Renamed to DX Toolbox.
- Plane icon for the browser tab and home-screen shortcut.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR tower hours (built in, 28-day cycle). For reference only, not for operational use. This README is updated with each version.</sub>
