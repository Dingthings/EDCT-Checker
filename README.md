# DX Toolbox

FAA EDCT / ground delay program lookup with release (p-time) tracking, tower hours, D-ATIS, wind calculator and ATCSCC advisories.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.6.48** | 2026-12-28 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.6.48** | 2026-12-28 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

Every version is listed under [Releases](https://github.com/Dingthings/EDCT-Checker/releases) with its notes and the HTML file.

## Recent changes in main

### v2.6.48 (2026-12-28)
- The release timer stops soon after departure: flights with a p-time are checked with the relay at every refresh (every 10 min), including manual entries with an arrival airport. Main and beta are the same build again.

### v2.6.47 (2026-12-28)
- Add flight: the arrival airport is required again for now, because searching for it could read every FAA AADC airport. (Manual entries can still leave it blank.)

### v2.6.45 (2026-12-28)
- Quick select no longer scans the FAA AADC airports when the page opens. Press ↻ to scan. The scan stops if the FAA stops answering.

### v2.6.43 (2026-12-28)
- Release expiry is ignored once a flight has an actual departure time (A · Actual), including when that time comes from FAA SWIM. Before an expiry alert goes out, the page asks the relay whether the flight has just left, so it no longer alerts from data up to 10 min old.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR runways and tower hours (28-day cycle, updated by the relay), FAA SWIM via relay. For reference only, not for operational use. This README is updated with each version.</sub>
