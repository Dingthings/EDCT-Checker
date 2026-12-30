# DX Toolbox

FAA EDCT / ground delay program lookup with release (p-time) tracking, tower hours, D-ATIS, wind calculator and ATCSCC advisories.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.6.67** | 2026-12-29 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.6.73** | 2026-12-29 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

Every version is listed under [Releases](https://github.com/Dingthings/EDCT-Checker/releases) with its notes and the HTML file.

## In beta, not yet in main

### v2.6.73 (2026-12-29)
- Fixed: SWIM times could be older than FAA AADC. Flights in a delay program are now checked with both, and the newest time is shown.
- Times from the relay are checked every minute instead of every 10 min, so changes and departures show sooner. FAA AADC is still read at most every 10 min per airport.
- Advisories: GDP and GS are one type in the filter and the notification choices.

### v2.6.70 (2026-12-29)
- Controlled flights now show the current SWIM departure time as the main time. The program flight list only tells whether a flight is controlled: its own EDCTs go out of date and are no longer shown. In a check of SFO flights on Dec 29 the SWIM times matched FAA AADC.

### v2.6.69 (2026-12-29)
- Fixed: an EDCT from SWIM could be hours old, because the program lists it came from are only sent when a program is issued or revised. A SWIM EDCT is now used on its own only if the relay marks it as current and it is within 5 min of the SWIM departure estimate. Otherwise FAA AADC decides, as on the main page.

### v2.6.68 (2026-12-29)
- Fixed: D-ATIS missed a runway listed after an intersection note, e.g. 10L at ORD in DEPS EXP RWYS 9C FROM F F 9200 FT AVL, 10L FROM DD.

### v2.6.66 (2026-12-29)
- No changes. New number so that main (2.6.65) stays below beta and test.

### v2.6.64 (2026-12-29)
- Adding several flights with no arrival airport no longer overloads FAA AADC: the searches share one queue and the airports already read, with at most 30 airports per 10 min in all open tabs together. If the FAA refuses a request, searching pauses for 10 min.

### v2.6.63 (2026-12-29)
- Test notification: press it a few times.

### v2.6.61 (2026-12-29)
- Advisories: Volcanic labels are green, so they stand out from GDP.
- Notifications box: compact layout, a checkbox for EDCT moves, and FAA advisories can be turned on or off there. Alerts on is the main switch for all of them.
- Source box: the relay status sits on the same line as its checkbox.
- Fixed: the date next to the version number was stuck on 2026-12-10.

### v2.6.59 (2026-12-29)
- Advisories: the notification choices have the same colored labels as the list.

### v2.6.57 (2026-12-29)
- Advisories: AFP (airspace flow programs) and Volcanic are their own types in the filter and the notification choices. They stay on if you had Other ticked.
- Fixed: an advisory whose title is not about a delay program or ground stop (e.g. FCA RQD) could be labelled GDP.
- Notifications: the minute boxes show when a new value needs Enter, and confirm when it is saved.
- Ground stop is shortened to GS in the advisory types and Quick select.

### v2.6.55 (2026-12-29)
- Top bar: the name shows as DX Toolbox, or DX when there is no room (no more DX Tools).
- Advisories: choose what to be notified about with checkboxes: All, or any mix of GDP, Ground stop, Reroute and Other.

### v2.6.51 (2026-12-29)
- Quick select is back: airports with a GDP or ground stop now come from FAA advisories, with no FAA AADC scan. Only the airport you pick is read from AADC. Type an airline to list only its flights.
- New Clear all button above the flight list. It asks you to confirm first.
- Advisories: a divider marks where each Zulu day starts.
- The top bar keeps the DX Toolbox name (or DX Tools) in narrow windows whenever it fits.
- Shorter tooltips on the top bar buttons.
- Help is shorter and split into tabs.
- D-ATIS and Tower Hours: Ctrl+click Pop out to open them in a browser tab.

### v2.6.50 (2026-12-29)
- EDCTs now come from FAA SWIM first: the relay reads the flight list of each delay program, airlines included.
- FAA AADC is only a backup. It is asked when the relay is off or does not know the flight, when the arrival airport has a GDP or ground stop but SWIM has no EDCT for the flight, or when an airspace flow program is active and the relay has no flight list for it.
- When the EDCT and the current SWIM departure estimate are 5 min or more apart, both are shown.
- New Help page: how to turn on notifications in Edge and Chrome, and how to use each feature.
- The release timer stops soon after departure for manual entries too, if they have an arrival airport.
- The connection test is now part of the Source box.

### v2.6.41 (2026-12-28)
- Release expiry is ignored once a flight has an actual departure time (A · Actual), including when that time comes from FAA SWIM. Before an expiry alert goes out, the page asks the relay whether the flight has just left, so it no longer alerts from data up to 10 min old.

### v2.6.39 (2026-12-28)
- Removed Quick select, and with it the scan of every FAA AADC airport on page load.
- Fixed: a blank arrival now really uses the FAA SWIM flight data from the relay. In 2.6.37 that step never matched, so every search went to the AADC scan.
- The AADC search is only a fallback now: at most 30 likely airports, two at a time, and it stops as soon as the FAA refuses a request.
- When AADC has no record of a flight or cannot be read, its times are shown from FAA SWIM, marked "SWIM". SWIM does not say whether a time is controlled, so those rows never count as an EDCT or as no EDCT.

## Recent changes in main

### v2.6.67 (2026-12-29)
- Fixed: D-ATIS missed a runway listed after an intersection note, e.g. 10L at ORD in DEPS EXP RWYS 9C FROM F F 9200 FT AVL, 10L FROM DD.

### v2.6.65 (2026-12-29)
- New Help page: how to turn on notifications in Edge and Chrome, and how to use each feature.
- D-ATIS and Tower Hours: Ctrl+click Pop out to open them in a browser tab.

### v2.6.62 (2026-12-29)
- Test notification: press it a few times.

### v2.6.60 (2026-12-29)
- Advisories: Volcanic labels are green, so they stand out from GDP.
- Notifications box: compact layout, a checkbox for EDCT moves, and FAA advisories can be turned on or off there. Alerts on is the main switch for all of them.
- Source box: the relay status sits on the same line as its checkbox.
- Fixed: the date next to the version number was stuck on 2026-12-10.

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR runways and tower hours (28-day cycle, updated by the relay), FAA SWIM via relay. For reference only, not for operational use. This README is updated with each version.</sub>
