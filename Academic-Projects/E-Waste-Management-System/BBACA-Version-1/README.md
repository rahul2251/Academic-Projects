# GreenDream — Smart E-Waste Management System

**Original BBA-CA final-year project | Kaveri College of Arts, Science and Commerce | 2024–2025**

GreenDream is a PHP/MySQL web application prototype built to support the collection and resale of electronic waste. This is the original non-AI version of the project; the AI capability and separate collector workflow were introduced later during MCA.

## Features

- Customer registration and login, with a customer profile area.
- Product catalog and buying/order workflow for electronic items.
- E-waste selling requests with scheduled pickup dates.
- Administrator login and customer/product management.
- Administrative review of sell requests, including approval or rejection.
- Customer feedback and an administrative report interface.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | PHP |
| Database | MySQL (MySQLi) |
| Local environment | XAMPP / Apache + PHP + MySQL |

## Explore the project

- [Source code](Code/) — application pages, PHP scripts and assets
- [Academic project report (PDF)](Project_Report/E%20Waste%20Management%20Project%20Report%20.pdf)
- [Screenshot gallery](#screenshots)

## Screenshots

![GreenDream home page with customer registration and admin sign-in links](Screenshots/home.webp)

### Customer journey

| Registration | Address and profile |
| --- | --- |
| ![Contact and account fields on the registration form](Screenshots/registration.webp) | ![Second section of the form with address fields and submit button](Screenshots/registration-details.webp) |

| Customer login | Order confirmation |
| --- | --- |
| ![Customer sign-in form with a link to create an account](Screenshots/customer-login.webp) | ![Confirmation that the order was completed](Screenshots/order-confirmation.webp) |

### Administration

| Admin login | Admin dashboard |
| --- | --- |
| ![Administrator sign-in form](Screenshots/admin-login.webp) | ![Dashboard with customer, product, sale request, feedback and reporting options](Screenshots/admin-dashboard.webp) |

| Product management | Add a product |
| --- | --- |
| ![Controls to view, add, update and delete products](Screenshots/product-management.webp) | ![New product form with ID, name, price, stock and category](Screenshots/add-product.webp) |

| Product inventory | Customer details |
| --- | --- |
| ![Inventory table listing products by price, stock and category](Screenshots/inventory.webp) | ![Customer table with all record values hidden](Screenshots/customer-details.webp) |

Personal details and sign-in values are masked in these screenshots.

## Local setup notes

1. Install a local Apache/PHP/MySQL environment such as XAMPP.
2. Copy the contents of `Code/` into a dedicated local web directory.
3. Set the private `GREENDREAM_DB_PASSWORD` environment variable for the local PHP web server. See the [private configuration guide](../../../SECURITY.md). Do not put the password back into the PHP scripts.
4. Re-create or import the required database schema from an original database export or verified project documentation. The repository does not include a standalone SQL dump, so a complete database setup is not currently one-click.
5. Start the local web and database services and open `homepage.html` in the browser through the local server.

The source references customer registration, administrator login, products, orders, sell requests and feedback tables. Use fictional sample data for demonstration.

## Scope and limitations

This is an academic prototype, not a deployed recycling service. AI classification, collector-specific assignment and advanced CSV analytics belong to the later MCA version, not this original implementation. The application has not been re-run as part of this documentation update. Before any non-local deployment, perform a full security review and update the configuration.

## Next version

Explore [GreenCycle — AI-Enhanced E-Waste Management System](../MCA-Sem1-AI-Version/README.md).

[Back to project evolution](../README.md) · [Portfolio](../../../README.md)
