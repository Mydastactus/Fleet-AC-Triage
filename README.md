# Fleet A/C — Triage &amp; Tech Diagnostics

A two-tier, phone-friendly web tool for heavy-truck A/C complaints.

**Covers:** Freightliner Cascadia (2020–2024) · Kenworth T680 (2023) · Western Star 49X (2023)

## Two tabs, one link

**Tab 1 — Driver Triage.** A fleet coordinator picks the truck, taps the driver's
answers to tool-free questions, and hits **Generate Triage Summary**. Returns a
color-coded verdict (**Needs a Bay / Likely Quick Fix / Info**), the likely
problem area, what to prep, a **heat-safety flag** when it's 90°F+ with no cab
cooling, and a clean block to **copy into the work order** (with VIN, engine,
ambient temp). Also **Print / Save PDF**.

**Tab 2 — Tech Diagnostics.** The mechanic's reference: baseline test conditions
and ambient-compensated pressures, the gauge-pattern table, the clutch-won't-engage
electrical tree (ECU-commanded, transducer, relay/fuse, codes), the compressor-burnout
replace-list (replace the microchannel condenser — don't flush it), an SPN/FMI code
table, air-blend vs. coolant-side split for "one temp only," and the no-idle bunk
A/C battery-first tree (low-voltage disconnect, AGM load test).

The diagnostic software and bunk-system notes auto-switch by make
(DiagnosticLink for Freightliner/Western Star, PACCAR ESA for Kenworth). All three
are **R-134a** systems — the tool says so, and still tells the tech to confirm on
the under-hood label.

## How to use

Open the page in any browser — phone, tablet, or shop PC. Nothing to install.

## Live link (after GitHub Pages is on — see SETUP-GitHub-Pages.md)

`https://<your-github-username>.github.io/fleet-ac-triage/`

## Notes

For first-line triage and qualified-tech reference only. Refrigerant work requires
EPA 608 certification. Always confirm specs against the OEM service manual for the
specific VIN before repair.
