# EDCT Flight Lookup

FAA EDCT / ground delay program lookup with release (p-time) tracking and tower hours.

| Build | Version | Date | Open |
|-------|---------|------|------|
| **Main** | **2.6.26** | 2026-12-10 | [https://dingthings.github.io/EDCT-Checker/](https://dingthings.github.io/EDCT-Checker/) |
| **Beta** | **2.6.31** | 2026-12-10 | [https://dingthings.github.io/EDCT-Checker/beta/](https://dingthings.github.io/EDCT-Checker/beta/) |

Every version is listed under [Releases](https://github.com/Dingthings/EDCT-Checker/releases) with its notes and the HTML file.

## In beta, not yet in main

### v2.6.31 (2026-12-11)
- Renamed to DX Toolbox.
- Plane icon for the browser tab and home-screen shortcut.

### v2.6.30 (2026-12-10)
- Tower hours, D-ATIS, Wind Calculator and Advisories windows fade and grow in when opened and fade out when closed.
- A new "EDCT changed" chip pulses once when it first appears.
- A newly added flight row flashes briefly so you can see where it landed; new advisories flash the same way when you open the window.
- Copy METAR keeps its width when it switches to "✓ Copied".
- Wind Calculator keeps the previous results on screen (dimmed) while it refreshes, so the window no longer jumps.
- All of this is off when the system asks for reduced motion.
- The top bar only re-measures when the window width changes (less work on slow machines).

### v2.6.29 (2026-12-10)
- Original blue is back (buttons, tabs and top bar).
- The wind window is titled "Wind Calculator".
- Wind Calculator loads faster without the relay: TAFs are fetched at the same time as METARs instead of after them.

### v2.6.28 (2026-12-10)
- Top bar: same colour as the ADD button so it stands out from the page again (tools in a translucent group); bigger UTC clock; same height and spacing as the old bar, medium-weight text; the theme button uses clear sun / moon / half-circle icons in full contrast instead of small emoji. The bar stays on one line at every window width: all labels stay until they no longer fit, then the version, switch / theme labels, title, date, tool labels and finally the title drop off in that order.

### v2.6.27 (2026-12-10)
- Phone polish: no grey flash when tapping; taps fire without delay; hover highlights only on mouse / trackpad, so they no longer stick after a tap; button labels are not selected by a long press; small number boxes no longer zoom the page on iPhone; the top bar stays clear of the notch in landscape; the phone's status bar matches the top bar; the Zulu clock no longer jitters as digits change; lists inside windows no longer scroll the page behind them.
- New top bar: plain bar in the card colour instead of solid blue; Tower hours, D-ATIS, Wind Calc and Advisories sit together in one tool group; bigger icons; the main / beta switch and theme button are quieter. Calmer blue accent in both themes.

## Main: v2.6.26 (2026-12-10)
- Buttons give a small press-in when clicked or tapped (off when the system asks for reduced motion).

---
<sub>Data: FAA ATCSCC AADC (live), FAA NASR tower hours (built in, 28-day cycle). For reference only, not for operational use. This README is updated with each version.</sub>
