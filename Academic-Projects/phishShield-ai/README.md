# PhishShield AI

**MCA Semester II academic project | Sinhgad Institute of Management, SPPU | 2026**

PhishShield AI is a PHP/MySQL cybersecurity-awareness prototype that helps users assess potentially suspicious URLs and email content. It combines application-side scanning workflows with Google Gemini-assisted analysis and educational guidance.

## Features

- URL and email assessment with risk-related results.
- Scan history, reports and user feedback.
- AI-assisted cybersecurity chatbot for awareness and guidance.
- User and administrator workflows.
- Administrative analytics, scan review, allow/block lists and activity logs.
- Dashboard visualizations using Chart.js.

Results are advisory, not guarantees. The application should not be used as a replacement for trusted security controls or professional incident-response guidance.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Backend | PHP |
| Database | MySQL |
| AI integration | Google Gemini API |
| Visualization | Chart.js |

## Repository contents

```text
phishShield-ai/
├── Code/             PHP application, SQL schema and setup guides
├── Project_Report/   Academic project report
└── Screenshots/      Media folder
```

- [Application source](Code/)
- [Database schema and sample data](Code/database.sql)
- [Existing setup overview](Code/README.md) and [detailed setup guide](Code/SETUP_GUIDE.md)
- [Academic project report (PDF)](Project_Report/PhishShield%20Project%20report.pdf)
- [Media folder](Screenshots/) — currently contains an icon; add real application captures when available

## Local setup

1. Prepare a local Apache/PHP/MySQL environment (such as XAMPP).
2. Copy the contents of `Code/` into a local web directory.
3. Import the supplied `database.sql` using a local MySQL management tool.
4. Update the application database configuration for your own local database settings. The original setup guide documents a non-default MySQL port; ensure it matches your environment.
5. Configure your own Gemini API access privately. Keep credentials out of version control and use a local-only configuration or environment variables.
6. Run the application through the local server and create a test user. Replace any example credential defaults before use.

The existing setup guides are included for reference; validate them against the current files and your environment. The application has not been re-run as part of this documentation update.

## Responsible use

This is a defensive educational prototype. Use test or fictional inputs; do not submit confidential emails, credentials or private URLs to external AI services. Review third-party API privacy and usage terms. Never deploy the example application publicly without a security assessment and secure configuration.

[Back to portfolio](../../README.md)
