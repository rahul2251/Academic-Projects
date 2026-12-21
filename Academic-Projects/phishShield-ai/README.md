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
- [Screenshot gallery](#screenshots)

## Screenshots

![PhishShield AI home page with URL scanning, email scanning and chatbot features](Screenshots/home.webp)

### User dashboard

![Dashboard showing one safe, one suspicious and one phishing result across three sample scans](Screenshots/user-dashboard.webp)

### URL scanner

![URL scanner displaying a heuristic risk score of 15% and a connection error for the AI service](Screenshots/url-scanner.webp)

In this example, the app could not reach Gemini and used its built-in rules to score the URL. The “Safe” label reflects that limited check. It does not establish that the link is safe to open.

| Create an account | Sign in |
| --- | --- |
| ![Registration form with name, email and password fields](Screenshots/register.webp) | ![Sign-in form with a separate admin login link](Screenshots/login.webp) |

| User feedback | Admin analytics |
| --- | --- |
| ![Rating form, submission confirmation and feedback history](Screenshots/feedback.webp) | ![Monthly scan trend and distribution of scan results](Screenshots/admin-analytics.webp) |

### Domain management

![Admin blacklist with example domains, reasons for blocking and dates added](Screenshots/admin-blacklist.webp)

## Local setup

1. Prepare a local Apache/PHP/MySQL environment (such as XAMPP).
2. Copy the contents of `Code/` into a local web directory.
3. Import the supplied `database.sql` using a local MySQL management tool.
4. Set the private `PHISHSHIELD_DB_PASSWORD` environment variable. The existing setup uses MySQL port 3307; confirm it matches your local environment.
5. Set the private `PHISHSHIELD_GEMINI_API_KEY` environment variable for your own API access. See the [private configuration guide](../../SECURITY.md).
6. Run the application through the local server and create a test user. Replace any example credential defaults before use.

The existing setup guides are included for reference; validate them against the current files and your environment. The application has not been re-run as part of this documentation update.

## Responsible use

This is a defensive educational prototype. Use test or fictional inputs; do not submit confidential emails, credentials or private URLs to external AI services. Review third-party API privacy and usage terms. Never deploy the example application publicly without a security assessment and secure configuration.

[Back to portfolio](../../README.md)
