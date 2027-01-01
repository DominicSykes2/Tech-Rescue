# Tech Rescue

A responsive Progressive Web App (PWA) for personal and professional IT support.

## Features
- Windows, networking, Windows Server and Android support checklists
- IPv4 subnet calculator
- CMD and PowerShell command reference
- Common TCP/UDP port reference
- IT support ticket notes generator
- Technician learning path
- Offline caching after the first successful visit

## Run locally
Open `index.html` in a modern browser. PWA installation and service-worker offline support require HTTPS or localhost.

## Publish with GitHub Pages
1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select **main** and **/(root)**, then Save.
4. Wait for GitHub Pages to publish the site. The URL is usually `https://dominic sykes2.github.io/Tech-Rescue/` (remove the space: `https://dominicsykes2.github.io/Tech-Rescue/`).

## Install
- **Android:** open the published URL in Chrome, then use the browser menu and choose **Install app** or **Add to Home screen**.
- **Windows:** open the published URL in Edge or Chrome and use the install icon in the address bar, or the browser menu's **Install this site as an app** option.

## Limitations
Browser-based apps cannot perform privileged system diagnostics, directly ping arbitrary hosts, or change device settings. Use the included checklists and command references on the target device. Never store passwords or sensitive user data in ticket notes.

© Dominic Sykes. All rights reserved.