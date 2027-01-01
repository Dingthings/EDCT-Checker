# DX Toolbox

FAA EDCT / ground delay program lookup with release (p-time) tracking, tower hours, D-ATIS, wind calculator and ATCSCC advisories.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.7.12** | 2026-12-31 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.7.17 beta** | 2027-01-01 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

All pages share one version number. A page that has not had the latest update yet keeps its older number.

## Different in beta

- If FAA AADC limits or refuses requests, flight times come from FAA SWIM until it answers again.
- The arrival airport is optional when you add a flight: the FAA Data Relay finds it.

**Test** mixes FAA SWIM and FAA AADC times: the newest wins.

## Recent changes in main

### v2.7.12 (2026-12-31)
- When FAA AADC limits or refuses requests, the page stops asking it for a while (2 to 30 min) and uses FAA SWIM through the FAA Data Relay, every minute. A SWIM time is only used when it is newer than the last AADC time, and each flight shows which source its time is from. It goes back to AADC by itself.
- An open Details box now updates together with its flight in the list.
- The arrival airport is optional when you add a flight: the FAA Data Relay finds it.

### v2.7.10 (2026-12-30)
- Advisories: the type filter is a drop-down again.
- Pop up new ones: the window opens as soon as you tick the box, and Show now opens it at any time.

### v2.7.8 (2026-12-30)
- Advisories: Pop up new ones opens a small window with just the latest advisory whenever a new one comes in, and replaces the one before it. Your browser has to allow pop-ups for this site: ticking the box checks that.

### v2.7.7 (2026-12-30)
- D-ATIS and Tower Hours pop-outs open with the search box showing. 🔍 hides it, and your choice is remembered.
- Advisories: GDP and GS share one GDP / GS checkbox, in both colors. Each advisory still has its own yellow GDP or pink GS label.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR runways and tower hours (28-day cycle, updated by the FAA Data Relay), FAA SWIM via FAA Data Relay. For reference only, not for operational use. This README is updated with each version.</sub>
