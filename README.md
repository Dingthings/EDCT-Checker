# DX Toolbox

FAA EDCT / ground delay program lookup with release (p-time) tracking, tower hours, D-ATIS, wind calculator and ATCSCC advisories.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.6.37** | 2026-12-28 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.6.43** | 2026-12-28 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

Every version is listed under [Releases](https://github.com/Dingthings/EDCT-Checker/releases) with its notes and the HTML file.

## In beta, not yet in main

### v2.6.43 (2026-12-28)
- Release expiry is ignored once a flight has an actual departure time (A · Actual), including when that time comes from FAA SWIM. Before an expiry alert goes out, the page asks the relay whether the flight has just left, so it no longer alerts from data up to 10 min old.

## Recent changes in main

### v2.6.37 (2026-12-28)
- The FAA SWIM relay is now on by default on main, beta and test (it was on by default only on beta). If you turned it off yourself before, it stays off until you tick it again.
- Add flight: the arrival airport is optional. Leave it blank and the flight is searched for: first in the FAA SWIM flight data from the relay (when on), then in FAA arrival data already loaded, then across the FAA AADC airports, most likely first: airports with current programs, arrivals already in your list, the airline's hubs, the big hubs, then the rest, stopping as soon as it is found.

### v2.6.35 (2026-12-28)
- Add flight: Tab moves through the boxes normally again (airline, flight number, departure, arrival, ADD) instead of only switching between airline and flight number.

### v2.6.34 (2026-12-23)
- Wind Calculator: when no METAR is available (or the latest is over 75 min old) for an airport with D-ATIS, the METAR is built from the D-ATIS weather, the same text as the D-ATIS window's Copy METAR, labelled "from D-ATIS".
- Wind Calculator: 📋 Copy all METARs and 📋 Copy all TAFs buttons above the results copy every airport's METAR or TAF at once.
- Runway and tower-hours data now update themselves each FAA 28-day cycle: the relay downloads the new FAA NASR files when a cycle takes effect and the page switches to them (the built-in copy stays as the fallback). Once loaded, the newer data is remembered in this browser, so it is used even with the relay off.

### v2.6.33 (2026-12-19)
- Wind Calculator: 📋 Copy buttons for each airport's METAR and TAF.
- Wind Calculator: a warning when the METAR is missing any of time, wind, visibility, sky condition, temperature, dew point or altimeter.
- Wind Calculator: when aviationweather.gov has no current METAR for an airport (the backup source was used, the METAR is over 75 min old, or there is none), a link opens that airport's weather.gov time series to check the latest observations.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR runways and tower hours (28-day cycle, updated by the relay), FAA SWIM via relay. For reference only, not for operational use. This README is updated with each version.</sub>
