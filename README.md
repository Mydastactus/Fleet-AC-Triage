# Fleet A/C — Driver Triage Checklist

An interactive, phone-friendly checklist for walking a driver through an A/C
complaint and producing a quick triage summary for the shop.

**Covers:** Freightliner Cascadia (2020–2024) · Kenworth T680 (2023) · Western Star 49X (2023)

## What it does

A fleet coordinator picks the truck, taps the driver's answers to a handful of
tool-free questions (main complaint, basic settings, does the compressor click,
airflow, condenser blockage, noise, etc.), and hits **Generate Triage Summary**.
The tool returns:

- A color-coded verdict — **Needs a Bay**, **Likely Quick Fix**, or **Info/Expectation**
- The likely problem area
- What to do / prep before the truck ties up a bay
- A clean text block to **copy into the work order**, plus a **Print / Save PDF** button

The diagnostic-software note and no-idle bunk-system note change automatically to
match the selected make (DiagnosticLink for Freightliner/Western Star, PACCAR ESA
for Kenworth).

## How to use

Just open the page in any web browser — phone, tablet, or shop PC. Nothing to install.

## Live link

Once GitHub Pages is turned on (see SETUP.md), the tool lives at:

`https://<your-github-username>.github.io/fleet-ac-triage/`

## Notes

For first-line triage only. Refrigerant work requires EPA 608 certification.
Always confirm refrigerant type on the under-hood label and follow the make's
OEM service manual before repair.
