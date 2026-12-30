# DX Toolbox

FAA EDCT / ground delay program lookup with release (p-time) tracking, tower hours, D-ATIS, wind calculator and ATCSCC advisories.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.7.3** | 2026-12-30 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.7.3 beta** | 2026-12-30 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

All pages share one version number. A page that has not had the latest update yet keeps its older number.

## Different in beta

- Flights and EDCTs use FAA SWIM and FAA AADC together, and the newest time wins. Main uses AADC.
- Times are checked every minute through the FAA Data Relay. Main checks every 10 min.
- The arrival airport is optional when you add a flight.
- Advisories: GDP and GS share one filter and one notification checkbox.

## Recent changes in main

### v2.7.3 (2026-12-30)
- Quick select: the airline box is now a search. Type an airline, a flight number or both (UAL, 1234, UA12) and matches show as you type. Click one to add it, or press Enter when only one is left.
- Quick select: flights are in flight number order.

### v2.7.2 (2026-12-30)
- The new-version box shows sooner: the page now checks a few seconds after it opens, then every 5 minutes and when you come back to the tab.

### v2.7.1 (2026-12-30)
- Advisories: the highlight colors are now off until you tick Highlight.

### v2.7.0 (2026-12-30)
- Clearer version numbers: main, beta and test now share one number, with the page name after it (2.7.0, 2.7.0 beta, 2.7.0 test).
- Advisories: ⧉ Pop out opens them in their own window, with the newest one fully open and the rest closed below. A new advisory takes the top spot by itself. 🔍 shows the search bar.
- D-ATIS and Tower Hours pop-outs: 🔍 hides or shows the search bar. Small windows start with it hidden. Hovering over ⧉ Pop out shows that Ctrl+click opens a tab.
- Advisories: light orange highlight for issued GDPs and ground stops, light green for cancellations (CNX). The Highlight checkbox turns them off. GDP labels are yellow, GS labels pink.
- A box at the bottom of the page tells you when a newer version is online, with a button to update.
- The top bar stays on screen when you scroll, and has a toolbox icon by the name.
- The SWIM relay is now called FAA Data Relay.
- Fixed: an advisory you had open closed at the next automatic check.
- Pop-out windows no longer repeat the flight checks, so FAA AADC gets fewer requests. Keep the main page open for flight alerts.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR runways and tower hours (28-day cycle, updated by the FAA Data Relay), FAA SWIM via FAA Data Relay. For reference only, not for operational use. This README is updated with each version.</sub>
