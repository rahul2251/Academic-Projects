# Private configuration and credential safety

These are academic prototypes intended for local development. The tracked source no longer needs to contain a database password or an AI API key.

## Configuration variables

| Project | Private environment variable |
| --- | --- |
| GreenDream (BBA-CA) | `GREENDREAM_DB_PASSWORD` |
| GreenCycle (MCA Sem I) | `GREENCYCLE_DB_PASSWORD` |
| PhishShield AI | `PHISHSHIELD_DB_PASSWORD` |
| PhishShield AI integration | `PHISHSHIELD_GEMINI_API_KEY` |

Set the appropriate variable to the newly rotated password of the database used by your local installation. Database names, hosts, usernames and ports remain as in the existing applications. If a password is not configured, PHP passes an empty string to the local connection. Use this only for a disposable local database explicitly configured without a password; otherwise configure the variable before running the application.

If the Gemini API key is not configured, its AI-assisted requests will not authenticate. Use your own authorized key.

## Example for XAMPP / Apache

Configure these values in a local-only Apache configuration file outside the Git repository, accessible only to you (for example, a private server configuration include). Use the Apache `SetEnv` directive for the project(s) you run:

```apache
SetEnv GREENDREAM_DB_PASSWORD "YOUR_NEW_LOCAL_DB_PASSWORD"
SetEnv GREENCYCLE_DB_PASSWORD "YOUR_NEW_LOCAL_DB_PASSWORD"
SetEnv PHISHSHIELD_DB_PASSWORD "YOUR_NEW_LOCAL_DB_PASSWORD"
SetEnv PHISHSHIELD_GEMINI_API_KEY "YOUR_OWN_API_KEY"
```

The values above are placeholders. Replace only the ones you need in your private machine's configuration. Restart Apache. Never commit a file containing actual values; do not share a server configuration, diagnostic dump or screenshot that includes them. An unconfigured `.env` file is **not** automatically loaded by these applications.

## Previously committed credentials

Changing the current files does not remove earlier copies from Git history, forks or clones. Treat any previously committed real password as exposed. Change it at the database, then configure the replacement privately; revoke and regenerate any real API key that was previously committed. Do not reuse the old password elsewhere.

This repository may contain historical demonstration data, existing logs, report documents and demo account seeds. Do not import real personal data, use default/demo passwords beyond disposable local testing, or commit new application logs containing user data.

The credential cleanup is not a complete security audit. Do not deploy these academic prototypes publicly without additional security review, test coverage and secure deployment configuration.
