# GreenCycle — AI-Enhanced E-Waste Management System

**MCA Semester I mini-project | Sinhgad Institute of Management, SPPU | Academic year 2025–2026**

GreenCycle extends and reworks the original GreenDream BBA-CA e-waste system into a role-based collection-management prototype. It adds browser-side image classification with a pre-trained MobileNet model and expands pickup, collection and reporting workflows.

## Features

| Role | Workflow |
| --- | --- |
| User | Register, schedule pickups, view request status, manage profile and submit feedback |
| Collector | View nearby available requests, accept tasks and update collection status |
| Administrator | Manage users/collectors, review requests, assign eligible collectors by PIN code and export reports |

Additional functionality:

- PIN-code-aware collector assignment, with an active-workload limit.
- Pickup status tracking and dashboard summaries.
- CSV export for administrative reporting.
- Browser-based image classification using TensorFlow.js and MobileNet to assist item identification.
- Chart.js dashboard visualizations.

MobileNet is a pre-trained general-purpose model, not a trained or validated e-waste-specific classifier. Its predictions are assistive and may need manual correction. Dashboard forecast examples include illustrative data and should not be presented as validated predictive analytics.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | PHP / MySQLi |
| Database | MySQL |
| Image classification | TensorFlow.js, MobileNet |
| Visualization | Chart.js |

## Explore the project

- [Source code](Code/)
- [Academic project report (PDF)](Project_Report/E-Watste_Management_Project_%20Report.pdf)
- [Screenshot gallery](#screenshots)

## Screenshots

![AI scanner showing a laptop photo, the suggested label and the pickup scheduling form](Screenshots/ai-scanner.webp)

The scanner suggests an item label that the user can add to a pickup request. In this example, MobileNet labels the laptop photo “screen, CRT screen” with 35% confidence. Review the suggestion before confirming the pickup.

| Sign in | Track a pickup and leave feedback |
| --- | --- |
| ![GreenCycle login with credentials hidden](Screenshots/login.webp) | ![Accepted request and five-star feedback form](Screenshots/tracking-feedback.webp) |

| Collector’s completed jobs | Administrator’s pickup queue |
| --- | --- |
| ![Collector history showing two completed pickups](Screenshots/collector-history.webp) | ![Admin view with request statuses, assignments and CSV export](Screenshots/admin-pickups.webp) |

### Feedback and sentiment summary

![Admin dashboard summarizing three ratings and comments](Screenshots/admin-feedback.webp)

## Local setup notes

1. Install Apache/PHP/MySQL (for example, using XAMPP).
2. Copy the contents of `Code/` into a dedicated local web directory.
3. Set the private `GREENCYCLE_DB_PASSWORD` environment variable for the local PHP web server. See the [private configuration guide](../../../SECURITY.md). Do not put the password back into `db_connect.php`.
4. Create/import the required database schema from an original database export or verified project documentation. A standalone SQL dump is not currently included. The code uses user, pickup request and feedback data.
5. Start the local web/database services and open `index.html` through the local server. Register a test account according to the intended role workflow.
6. Internet access is needed for the external JavaScript libraries and pre-trained model referenced by the application.

The setup has not been re-run as part of this documentation update; verify the schema, dependencies and credentials in a local environment before demonstrating the application.

## Project progression

This build is the AI-enhanced MCA version of the earlier [GreenDream non-AI project](../BBACA-Version-1/README.md). It is an academic prototype; it is not a production service or a validated waste-classification product.

[Back to project evolution](../README.md) · [Portfolio](../../../README.md)
