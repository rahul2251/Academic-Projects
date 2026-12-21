# PhishShield AI — XAMPP Setup Guide

## Step 1: Start XAMPP Services

1. Open **XAMPP Control Panel**
2. Click **Start** next to **Apache**
3. Click **Start** next to **MySQL**
4. Both should show green "Running" status

---

## Step 2: Copy Project Files

1. Copy the entire `phishshield-ai/` folder to:
   ```
   C:\xampp\htdocs\phishshield-ai\
   ```
2. Final path should be: `C:\xampp\htdocs\phishshield-ai\index.php`

---

## Step 3: Import the Database

1. Open your browser and go to: `http://localhost/phpmyadmin`
2. Click **"New"** in the left sidebar to create a database
3. Name it: `phishshield_db` → Click **Create**
4. Click on `phishshield_db` in the sidebar
5. Click the **Import** tab at the top
6. Click **Choose File** → Select `phishshield-ai/database.sql`
7. Scroll down and click **Import**
8. You should see "Import has been successfully finished"

---

## Step 4: Configure the Database Privately

The application uses `phishshield_db` on the local database server (original setup port 3307).

Set `PHISHSHIELD_DB_PASSWORD` in the private environment of the local PHP web server. The PHP configuration reads the value from that environment. If unset, the password is an empty string; use this only for a disposable local database that is explicitly configured without a password.

Do not write actual database credentials into PHP source files or documentation.

---

## Step 5: Set Your Gemini API Key Privately

Set `PHISHSHIELD_GEMINI_API_KEY` in your private local PHP web-server environment. Get your own key from https://aistudio.google.com/.

See the [private configuration guide](../../../SECURITY.md) for a local Apache example. Restart Apache after changes. Do not commit your key or show it in screenshots or diagnostics.

---

## Step 6: Run the Project

Open your browser and visit:
```
http://localhost/phishshield-ai/
```

---

## Test Accounts

Use fictional details to register a new user. The SQL setup includes demonstration accounts; replace their example passwords before any use beyond a disposable localhost-only test. Never use demo accounts on a public deployment.

---

## Project Structure Overview

```
phishshield-ai/
├── index.php              ← Landing page
├── login.php              ← User login
├── register.php           ← User registration
├── logout.php             ← Logout
├── chatbot.php            ← AI chatbot (requires login)
├── features.php           ← Features page
├── about.php              ← About page
├── contact.php            ← Contact page
├── forgot-password.php    ← Password reset
├── database.sql           ← Import this in phpMyAdmin
├── .htaccess              ← Apache config
│
├── config/
│   ├── db.php             ← Database connection
│   ├── config.php         ← Site settings + private Gemini environment variable
│   ├── gemini.php         ← Gemini API functions
│   └── auth.php           ← Session auth helpers
│
├── includes/
│   ├── header.php         ← HTML <head> + CSS
│   ├── footer.php         ← Footer + JS
│   ├── navbar.php         ← Top navigation bar
│   ├── sidebar.php        ← User dashboard sidebar
│   ├── alerts.php         ← Flash message alerts
│   └── functions.php      ← Utility functions
│
├── assets/
│   ├── css/
│   │   ├── style.css      ← Main cybersecurity theme
│   │   ├── dashboard.css  ← Dashboard styles
│   │   └── admin.css      ← Admin panel styles
│   ├── js/
│   │   ├── main.js        ← General JS
│   │   ├── charts.js      ← Chart.js helpers
│   │   ├── scanner.js     ← Scanner animations
│   │   └── chatbot.js     ← Chatbot UI (backup)
│   ├── images/            ← Place logo/images here
│   └── uploads/profile/   ← User avatar uploads
│
├── user/
│   ├── dashboard.php      ← User analytics dashboard
│   ├── url-scanner.php    ← URL phishing scanner
│   ├── email-scanner.php  ← Email analysis
│   ├── history.php        ← Scan history
│   ├── reports.php        ← Download reports
│   ├── feedback.php       ← Submit feedback
│   ├── profile.php        ← Edit profile
│   └── settings.php       ← Change password
│
├── admin/
│   ├── login.php          ← Admin login
│   ├── logout.php         ← Admin logout
│   ├── dashboard.php      ← Admin overview
│   ├── users.php          ← Manage users
│   ├── user-edit.php      ← Edit individual user
│   ├── scans-url.php      ← All URL scans
│   ├── scans-email.php    ← All email scans
│   ├── blacklist.php      ← Domain blacklist
│   ├── whitelist.php      ← Domain whitelist
│   ├── feedback.php       ← User feedback inbox
│   ├── analytics.php      ← Charts & analytics
│   ├── logs.php           ← Activity logs
│   └── settings.php       ← Admin settings
│
└── api/
    ├── scan-url.php       ← AJAX URL scan endpoint
    ├── scan-email.php     ← AJAX email scan endpoint
    ├── chatbot.php        ← AI chatbot API
    └── stats.php          ← Dashboard stats + CSV/PDF export
```

---

## Editing the UI

### Change Colors
Edit `assets/css/style.css` — look for the `:root` block at the top:
```css
:root {
    --ps-accent:  #e94560;   /* Red accent color */
    --ps-cyan:    #16c79a;   /* Green/safe color */
    --ps-dark:    #0d0d1a;   /* Dark background */
    --ps-card:    #16213e;   /* Card background */
}
```

### Add New Pages
1. Create `yourpage.php` in root or `user/`
2. Include config/auth/functions at the top
3. Include header, navbar/sidebar, footer

### Modify Detection Logic
Edit `includes/functions.php`:
- `calculate_url_risk()` for URL scanning
- `calculate_email_risk()` for email scanning

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Blank page | Enable error display in config.php temporarily |
| DB connection error | Check the private database environment variable and confirm MySQL is running |
| AI not working | Set the private PHISHSHIELD_GEMINI_API_KEY environment variable |
| Images not loading | Check that `assets/uploads/profile/` folder exists and is writable |
| Login fails | Make sure database.sql was imported correctly |
| 404 errors | Ensure mod_rewrite is enabled in XAMPP |

---

## Requirements

- XAMPP with PHP 8.0+
- Apache with mod_rewrite enabled
- MySQL 5.7+ or MariaDB
- cURL enabled in PHP (for Gemini API)
- Internet connection (for Gemini API + CDN assets)
