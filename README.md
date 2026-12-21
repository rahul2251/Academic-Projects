# Academic Projects — Rahul Ramesh Nishad

A portfolio of academic software development and applied AI work completed during my BBA (Computer Applications) and Master of Computer Applications (MCA) studies in Pune, India.

The repository preserves the original undergraduate project, its AI-enhanced MCA successor, and a separate cybersecurity application.

## Project portfolio

| Project | Academic context | Focus |
| --- | --- | --- |
| [GreenDream — Smart E-Waste Management System](Academic-Projects/E-Waste-Management-System/BBACA-Version-1/README.md) | BBA-CA final year, Kaveri College (2024–2025) | E-waste buying/selling, pickup requests, customer and admin workflows |
| [GreenCycle — AI-Enhanced E-Waste Management System](Academic-Projects/E-Waste-Management-System/MCA-Sem1-AI-Version/README.md) | MCA Semester I, Sinhgad Institute of Management (2025–2026) | Role-based collection workflows, reporting and browser-based AI image classification |
| [PhishShield AI](Academic-Projects/phishShield-ai/README.md) | MCA Semester II, Sinhgad Institute of Management (2026) | AI-assisted URL/email assessment and cybersecurity awareness |

## Project evolution

[Original non-AI E-Waste project](Academic-Projects/E-Waste-Management-System/BBACA-Version-1/) → [AI-enhanced MCA version](Academic-Projects/E-Waste-Management-System/MCA-Sem1-AI-Version/)

The first project established the web and database foundation. The MCA version expanded the scope with collector workflows, PIN-code-based assignment, tracking, analytics and TensorFlow.js/MobileNet image classification. The two versions are maintained separately to reflect that progression.

## Technologies

- **Backend and data:** PHP, MySQL
- **Frontend:** HTML, CSS, JavaScript
- **Applied AI:** TensorFlow.js, MobileNet, Google Gemini API
- **Visualization:** Chart.js (where used)

## Repository organization

```text
Academic-Projects/
├── E-Waste-Management-System/
│   ├── BBACA-Version-1/
│   └── MCA-Sem1-AI-Version/
└── phishShield-ai/
```

Each project folder includes its source code, academic report and its own overview. See the individual guides for available setup instructions and current limitations.

## Development and demonstration notes

- These are academic prototypes intended for learning and local demonstration, not production services.
- PhishShield includes a SQL import; the e-waste versions do not currently include standalone SQL dumps.
- [View the GreenDream screenshots](Academic-Projects/E-Waste-Management-System/BBACA-Version-1/README.md#screenshots) for customer registration, order confirmation and inventory management.
- [View the GreenCycle screenshots](Academic-Projects/E-Waste-Management-System/MCA-Sem1-AI-Version/README.md#screenshots) for the AI scanner, pickup tracking, collector portal and admin dashboards.
- [View the PhishShield AI screenshots](Academic-Projects/phishShield-ai/README.md#screenshots) for the URL scanner, user dashboard and admin tools.
- Configure passwords and the Gemini API key in the private local web-server environment. See the [private configuration and credential-safety guide](SECURITY.md). Never commit passwords, personal data, real scan contents, or API keys. Use fictional data for demonstrations.

## Author

**Rahul Ramesh Nishad** — MCA student, Sinhgad Institute of Management (SPPU)

[GitHub](https://github.com/rahul2251) · [LinkedIn](https://www.linkedin.com/in/rahulnishad2003/)
