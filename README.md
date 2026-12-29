# DX Toolbox

FAA EDCT / ground delay program lookup with release (p-time) tracking, tower hours, D-ATIS, wind calculator and ATCSCC advisories.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.6.46** | 2026-12-28 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.6.47** | 2026-12-28 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

Every version is listed under [Releases](https://github.com/Dingthings/EDCT-Checker/releases) with its notes and the HTML file.

## In beta, not yet in main

### v2.6.47 (2026-12-28)
- Add flight: the arrival airport is required again for now, because searching for it could read every FAA AADC airport. (Manual entries can still leave it blank.)

### v2.6.45 (2026-12-28)
- Quick select no longer scans the FAA AADC airports when the page opens. Press ↻ to scan. The scan stops if the FAA stops answering.

### v2.6.43 (2026-12-28)
- Release expiry is ignored once a flight has an actual departure time (A · Actual), including when that time comes from FAA SWIM. Before an expiry alert goes out, the page asks the relay whether the flight has just left, so it no longer alerts from data up to 10 min old.

## Recent changes in main

### v2.6.46 (2026-12-28)
- Add flight: the arrival airport is required again for now, because searching for it could read every FAA AADC airport. (Manual entries can still leave it blank.)

### v2.6.44 (2026-12-28)
- Quick select no longer scans the FAA AADC airports when the page opens. Press ↻ to scan. The scan stops if the FAA stops answering.

### v2.6.37 (2026-12-28)
- The FAA SWIM relay is now on by default on main, beta and test (it was on by default only on beta). If you turned it off yourself before, it stays off until you tick it again.
- Add flight: the arrival airport is optional. Leave it blank and the flight is searched for: first in the FAA SWIM flight data from the relay (when on), then in FAA arrival data already loaded, then across the FAA AADC airports, most likely first: airports with current programs, arrivals already in your list, the airline's hubs, the big hubs, then the rest, stopping as soon as it is found.

### v2.6.35 (2026-12-28)
- Add flight: Tab moves through the boxes normally again (airline, flight number, departure, arrival, ADD) instead of only switching between airline and flight number.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR runways and tower hours (28-day cycle, updated by the relay), FAA SWIM via relay. For reference only, not for operational use. This README is updated with each version.</sub>
