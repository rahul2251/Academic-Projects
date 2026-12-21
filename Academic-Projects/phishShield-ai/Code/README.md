# PhishShield AI — Local Setup

This academic application uses PHP, MySQL and the Google Gemini API. Use a localhost-only environment and fictional data for demonstrations.

## 1. Prepare XAMPP

- Copy the contents of the project's `Code/` directory into `C:/xampp/htdocs/phishshield-ai/`.
- Start Apache and MySQL. The supplied application expects MySQL on port 3307, so check your local database settings.
- Use PHP 8+ with MySQLi and cURL enabled.

## 2. Import the database

Open your local phpMyAdmin instance and import [database.sql](database.sql) into the `phishshield_db` database. The import includes demonstration accounts and content; treat these as local-only examples. Set new unique account passwords before using the application beyond a disposable test environment.

## 3. Configure credentials privately

Configure the following variables in the environment of your local PHP web server, not in the repository:

- `PHISHSHIELD_DB_PASSWORD`: your local MySQL password.
- `PHISHSHIELD_GEMINI_API_KEY`: your own Gemini API key.

The application reads them from the environment. If the database password is unset, the empty string is used, which is suitable only for a disposable local database explicitly configured that way. If the API key is unset, Gemini-assisted features cannot authenticate.

See the [private configuration guide](../../../SECURITY.md) for an example of local Apache configuration. Do not add actual values to PHP files, README files, screenshots, or commits.

## 4. Open the application

Visit `http://localhost/phishshield-ai/` through your local web server. Register a test user using fictitious details. The administrative interface is intended for local demonstration only.

## 5. Troubleshooting

- Confirm the MySQL database is running and listening on the configured port 3307.
- Ensure the schema has been imported and the credentials match the local database.
- Restart the local web server after changing environment variables.
- If AI responses fail, check that the configured key is valid and the model is available to your own API account. Avoid printing the key or sending confidential material.

See [the detailed guide](SETUP_GUIDE.md) and [project overview](../README.md).

The application has not been re-run as part of the credential cleanup. It is not production-ready.
