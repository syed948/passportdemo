# Passport — Interactive Prototype

A clickable, deployable demo of the Passport ("cleo.") Work Passport app,
covering the full worker journey plus the employer shared view.

## Two versions
- **index.html — Web version.** The app shown inside a laptop/browser frame,
  with a screen navigator, flow controls (Back / Next / progress), keyboard
  arrows, and a fake browser chrome. Best viewed on a computer.
- **mobile.html — Mobile version.** The app shown inside a phone. On a real
  phone it goes full-screen with a floating flow dock and an "All screens"
  picker. Best viewed on a phone (or add to home screen as a PWA).

Toggle between them from the top-right control.

## Works anywhere — no server needed
All 16 screens are embedded directly into the page (in `screens-data.js`), so
the demo runs the same whether you:
- double-click the HTML file to open it locally (file://), or
- host it on Vercel / any static host.

There are no cross-file iframe loads, so nothing shows up blank when opened
from your Downloads folder.

## Flow (16 screens)
Onboarding: welcome → phone → verify code → basic info → scan ID → face check → verified
Worker app: find jobs → my Passport → documents → availability
Applications: application sent → my applications → messages → message thread
Employer: shared candidate view

Tapping buttons inside the app moves the flow (and the navigator) forward;
you can also jump to any screen from the sidebar / picker.

## Deploy to Vercel
Static, no build step.
1. Drag this folder into vercel.com/new (or push to a Git repo and import).
2. Deploy. `index.html` is the web entry; `mobile.html` is the mobile entry.

CLI: `npm i -g vercel` then `vercel` inside this folder.

## Editing screens
The original per-screen HTML lives in `/screens`. If you change a screen,
regenerate the embedded bundle by re-running the small build step (or ask me
to rebuild `screens-data.js`).
