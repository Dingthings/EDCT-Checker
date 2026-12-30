# DX Toolbox

FAA EDCT / ground delay program lookup with release (p-time) tracking, tower hours, D-ATIS, wind calculator and ATCSCC advisories.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.7.8** | 2026-12-30 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.7.8 beta** | 2026-12-30 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

All pages share one version number. A page that has not had the latest update yet keeps its older number.

## Different in beta

- Flight times and EDCTs come from FAA SWIM only. Main uses FAA AADC only.
- Times are checked every minute through the FAA Data Relay. Main checks every 10 min.
- The arrival airport is optional when you add a flight.

**Test** mixes FAA SWIM and FAA AADC times: the newest wins.

## Recent changes in main

### v2.7.8 (2026-12-30)
- Advisories: Pop up new ones opens a small window with just the latest advisory whenever a new one comes in, and replaces the one before it. Your browser has to allow pop-ups for this site: ticking the box checks that.

### v2.7.7 (2026-12-30)
- D-ATIS and Tower Hours pop-outs open with the search box showing. 🔍 hides it, and your choice is remembered.
- Advisories: GDP and GS share one GDP / GS checkbox, in both colors. Each advisory still has its own yellow GDP or pink GS label.

### v2.7.6 (2026-12-30)
- Clear split: main shows FAA AADC times only, beta shows FAA SWIM times only, and test mixes both.
- Main, beta and test no longer mix up their results: each page keeps its own times and alerts. The flight list, order and p-times are still shared, and a change on one open page now shows on the others.
- Flight rows wrap neatly in a narrow window.
- Advisories: the type filter is now checkboxes, so you can show several types at once.
- Fixed: no more "ETD control removed" alert when a flight from another country takes off.
- Fixed: a release no longer alerts after the flight has left, when FAA SWIM already shows it airborne.
- Advisories use much less data (needs the relay update).
- Fixed: a flight that departed stays on the list as departed instead of changing to Not found after it lands.

### v2.7.3 (2026-12-30)
- Quick select: the airline box is now a search. Type an airline, a flight number or both (UAL, 1234, UA12) and matches show as you type. Click one to add it, or press Enter when only one is left.
- Quick select: flights are in flight number order.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR runways and tower hours (28-day cycle, updated by the FAA Data Relay), FAA SWIM via FAA Data Relay. For reference only, not for operational use. This README is updated with each version.</sub>
