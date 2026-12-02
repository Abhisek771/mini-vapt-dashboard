# Mini VAPT – Vulnerability Assessment & Management Dashboard

A beginner-friendly cybersecurity portfolio project for documenting authorised vulnerability assessments, managing assets and findings, tracking remediation, and generating printable assessment summaries.

## Features
- Dashboard metrics and severity charts
- Asset management (create, edit, delete)
- Vulnerability finding management (create, edit, delete)
- Search and filter findings by severity and status
- Assessment summary with print / Save as PDF
- Security tools reference page
- Browser localStorage persistence
- JSON export of current assessment records
- Responsive dark cybersecurity interface

## Tech stack
- React + Vite
- Recharts
- Lucide React
- Plain CSS (easy to customise)

## Run locally
1. Install Node.js LTS.
2. Extract this project and open a terminal in its folder.
3. Run `npm install`
4. Run `npm run dev`
5. Open the local URL printed by Vite (normally http://localhost:5173).

For a production build, run `npm run build`.

## Data storage
This starter project stores records in the browser's localStorage. Data stays in that browser/device. There is no backend, login, or cloud sync. Use Export JSON to download a backup.

## Safety and scope
- This is a documentation and vulnerability-management dashboard, **not an automated vulnerability scanner**.
- It does not execute Nmap, Nikto, Metasploit, Hydra, John the Ripper, or other security tools.
- Included findings are fictional sample data and must not be presented as real assessment results.
- Only assess systems you own or have explicit permission to test.
- Do not store passwords, credentials, private keys, or sensitive production data.

## Suggested GitHub screenshots
Capture screenshots after running the app and add them under `screenshots/`: dashboard.png, assets.png, vulnerabilities.png, report.png.

## Future improvements
- Supabase authentication and database persistence
- CSV export
- CVSS calculator and references
- Evidence attachments with safe file handling
- Role-based access control and audit logging
