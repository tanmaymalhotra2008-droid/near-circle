# NearCircle

**Stay together. Explore freely. Find each other instantly.**

NearCircle is a proximity-first group coordination concept. This repository currently contains a responsive, interactive, single-page HTML prototype.

## Try the demo

Open the deployed demo: https://near-circle-doomers1.vercel.app/

## Run locally

Open `index.html` in a modern browser. No package installation or build step is required.

## What works in this prototype

- Interactive separation-distance controls
- Simulated member locations and movement
- Map and radar-style display modes
- Sample invite code and local copy action
- Local Find Me sound cue
- Demo safety, pause/resume and leave-circle controls
- Responsive layout for desktop and mobile screens

## Important limitations

This is a **simulation only**. It does not collect GPS data, synchronize between devices, create real user accounts or circles, send remote notifications, or provide live location tracking. Member names, positions and distances are fictional demo data. The invite code is a sample, not a real invitation.

## Deployment

The `main` branch is connected to Vercel. New commits to `main` trigger a new deployment automatically.

## Next engineering milestone

Build the production foundation: authentication, consent-based location permissions, secure circle membership, real-time location updates, session expiry, privacy controls, and platform-specific background-location handling. Validate location accuracy and battery impact on real iOS and Android devices before presenting proximity alerts as reliable.
