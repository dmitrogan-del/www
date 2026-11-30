# CBT Journal

A Russian-language, mobile-first PWA for personal CBT practice.

## Features
- Structured CBT thought record (situation, automatic thought, belief, emotions, evidence, balanced alternative, outcome).
- Mood and anxiety check-ins.
- History and simple trends.
- Grounding exercise 5-4-3-2-1.
- Behavioral experiment worksheet.
- Introductory OCD/ERP reflection prompt with caution to work gradually and preferably with an ERP-trained clinician.
- Worry postponement note.
- JSON export and local deletion.
- Offline shell via service worker.

## Privacy
Entries are stored in the browser's localStorage on the device. There is no account, analytics, backend, or AI. Browser data clearing can erase entries; export backups regularly. This is a self-help tool, not diagnosis or treatment.

## Run
Serve this folder over HTTPS or localhost (service workers require a secure context). Open `index.html` for basic preview; PWA installation requires HTTPS.

## iPhone
Deploy this folder to an HTTPS static host, open the URL in Safari, tap Share → Add to Home Screen.
