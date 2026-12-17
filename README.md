# ROSE PULSE - UI/UX Design Collection (KV6014 Group 6)

This repository keeps my UI/UX design files, token exports, and handover notes for our KV6014 Group 6 project, **ROSE PULSE**, a responsive bilingual (English / Bahasa Melayu) event and cervical screening booking web app for ROSE Foundation.

- Live demo: https://rosepulse.up.railway.app
- Frontend repo synced against: `event-management-app` (`dev_demo` branch, commit `66c9261`, PRs #73 to #91)

## Folder Structure

- `12-16 Final Version/` - My final synced Figma source file (`.fig`), matching CSS design tokens, and final UI/UX handover report (in both `.pdf` for direct GitHub preview and `.docx` for editing).
- `11-24 Feedback for Ben/` - Mid-sprint UI review notes and layout feedback I shared with our frontend developer during integration.
- `11-10 Version/` - Earlier frozen 62-state prototype baseline used for Log Task 4 before the December frontend polish.

## Final Figma File (Synced with `dev_demo` `66c9261`)

The final prototype is maintained in my Figma workspace and synced with our December frontend build:

- Figma workspace (Desktop & Mobile): https://www.figma.com/design/pYDkExytPFljNjdhk04Zw4/ROSE-PULSE-%E2%80%94-62-States-Interactive-Prototype-Final-Version---12-16?t=TUPllpcREDwWTXs2-0
- Main pages inside the file: `01 · ROSE PULSE · Desktop journeys` (`1440x900`, 312 frames) and `03 · Mobile · Core & outreach journeys` (`390x844`, 313 frames)

Both entry frames index the 7 main web journeys: Discover, Applications, Bookings, Community leaders, Organizers, Attendance, and Help & information.

## Summary of Final Sync Updates

- Updated the Figma color and spacing variables (`ROSE · Design foundations`) to match the live frontend stylesheet (`#153B30` forest, `#347B62` green, `#EDD8B2` gold, `#F7FAF8` cream, `#FFFFFF` surface, `8/12/16/24px` spacing).
- Exported the matching CSS custom properties into `rose-design-tokens-final-66c9261-20261216.css` so the design specs and code stay aligned.
- Synced the mobile role slide-out drawers (EN/MS), WhatsApp share icon, 8-field guest application flow, offline draft unlock/resumption states, and waitlist/consent flows merged in PRs #73 to #91.
- Kept the 12 Nov and 15 Nov baseline canvases in the archive pages inside the `.fig` file so the iteration history across Log Tasks 1 to 4 stays easy to verify.

## Files in `12-16 Final Version/`

- `ROSE PULSE — 62 States Interactive Prototype(Final Version) -12-15.fig` - Full editable Figma source file (312 desktop frames, 313 mobile frames, 7 component families, 5 event photos, 9 variable collections, and November archive canvases).
- `KV6014_GP6_ROSE_PULSE_Final_Design_Handover_FirstPerson_20261216.pdf` - Final UI/UX handover report (PDF version for direct preview on GitHub).
- `KV6014_GP6_ROSE_PULSE_Final_Design_Handover_FirstPerson_20261216.docx` - Editable Word version of the same final handover report.
- `rose-design-tokens-final-66c9261-20261216.css` - Final CSS design tokens exported from my updated Figma variables.
