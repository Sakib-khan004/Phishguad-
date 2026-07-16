# 🛡️ PhishGuard — AI-Inspired Phishing Email Detector

A Flask web app that analyzes pasted emails or `.eml` files and predicts **Safe / Suspicious / Phishing** with a full reasoned risk report.

## Features implemented

- **Two input modes**: paste email (From/Subject/Body) or upload a real `.eml` file
- **Email parsing** via Python's built-in `email` module (headers, body, attachments)
- **URL extraction & analysis**: HTTP vs HTTPS, raw IP hosts, long/obfuscated URLs, shorteners, excessive subdomains, suspicious characters, brand lookalikes (`amaz0n`, `micr0soft`, etc.)
- **Domain analysis**: lightweight domain/suffix parsing (no external dependency needed)
- **SPF / DKIM / DMARC**: reads `Authentication-Results` / `Received-SPF` headers already present in the `.eml` (this is the correct way to check — see note below)
- **Attachment detection**: flags dangerous extensions (`.exe .bat .vbs .scr .js .ps1 .jar .cmd .msi`)
- **Keyword & urgency detection**: "verify", "suspended", "OTP", "act now", "final warning", etc.
- **HTML risk scan**: `<form>`, `<iframe>`, `onclick=`, `javascript:`, hidden elements
- **Sender-domain impersonation check**
- **Scoring engine** → weighted 0–100 risk score → Safe (<30) / Suspicious (30–59) / Phishing (60+)
- **Dashboard**: total scans, safe/suspicious/phishing counts, top sender domains chart, verdict doughnut chart, recent scans table — backed by SQLite
- **Full JSON report** stored per-scan and retrievable via `/api/scan/<id>`

## Why WHOIS / live DNS SPF checks aren't included

Doing real WHOIS lookups or live DNS-based SPF/DKIM checks requires outbound network access at analysis time. Since this environment doesn't have that, PhishGuard instead reads the `Authentication-Results` and `Received-SPF` headers that a real receiving mail server already stamped onto the `.eml` file — which is actually the standard, correct way to check SPF/DKIM/DMARC for an email you're inspecting after the fact (a receiving server's result is authoritative; re-deriving it after delivery is not). If you paste raw text instead of uploading a real `.eml`, these headers won't exist, so the app will honestly report them as "unknown" and flag "No Authentication Headers" as a mild risk signal rather than faking a result.

If you want live WHOIS / DNS SPF-record checks added, install `python-whois` and `dnspython` in an environment with internet access and the analyzer can be extended (`analyze_domain_age()` in `analyzer.py` is already stubbed for this).

## Tech Stack

- Backend: Python + Flask
- Email parsing: `email` (stdlib)
- Database: SQLite
- Charts: Chart.js (dashboard)
- Frontend: plain HTML/CSS/JS (no build step)

## Run it

```bash
pip install flask
python app.py
```

Then open `http://localhost:5000` for the analyzer, and `http://localhost:5000/dashboard` for the dashboard.

## Project structure

```
phishguard/
├── app.py            # Flask routes + SQLite storage
├── analyzer.py        # Full detection pipeline / scoring engine
├── templates/
│   ├── index.html      # Paste / upload UI + result report
│   └── dashboard.html    # Stats dashboard with charts
└── phishguard.db       # created automatically on first run
```

## API

- `POST /api/analyze` — body: JSON `{sender, subject, body}` OR multipart `eml_file`
- `GET /api/stats` — dashboard aggregate stats
- `GET /api/scan/<id>` — full stored report for one past scan

## Extending it (bonus features from the spec)

- **VirusTotal / Google Safe Browsing**: add an API call inside `analyze_urls()` in `analyzer.py`, gated behind an API key env var
- **QR code detection**: use `pyzbar` + `Pillow` on image attachments, extract embedded URL, feed into `analyze_urls()`
- **PDF report export**: use `reportlab` or `weasyprint` to render the JSON report as a downloadable PDF (add a `/api/scan/<id>/pdf` route)
# Phishguad-
