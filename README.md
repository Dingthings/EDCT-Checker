# DX Toolbox

FAA EDCT / ground delay program lookup with release (p-time) tracking, tower hours, D-ATIS, wind calculator and ATCSCC advisories.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.7.6** | 2026-12-30 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.7.6 beta** | 2026-12-30 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

All pages share one version number. A page that has not had the latest update yet keeps its older number.

## Different in beta

- Flight times and EDCTs come from FAA SWIM only. Main uses FAA AADC only.
- Times are checked every minute through the FAA Data Relay. Main checks every 10 min.
- The arrival airport is optional when you add a flight.
- Advisories: GDP and GS share one filter and one notification checkbox.

**Test** mixes FAA SWIM and FAA AADC times: the newest wins.

## Recent changes in main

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

### v2.7.2 (2026-12-30)
- The new-version box shows sooner: the page now checks a few seconds after it opens, then every 5 minutes and when you come back to the tab.

### v2.7.1 (2026-12-30)
- Advisories: the highlight colors are now off until you tick Highlight.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR runways and tower hours (28-day cycle, updated by the FAA Data Relay), FAA SWIM via FAA Data Relay. For reference only, not for operational use. This README is updated with each version.</sub>
