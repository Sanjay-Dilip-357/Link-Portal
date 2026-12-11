# 🔗 OneLink — All Important Links in One Place

> A professional link directory portal built with Django and PostgreSQL.  
> Organize, discover, and access important government, information, and service links from one central place.

![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat-square&logo=python)
![Django](https://img.shields.io/badge/Django-4.2-green?style=flat-square&logo=django)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue?style=flat-square&logo=postgresql)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-purple?style=flat-square&logo=bootstrap)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Local Development Setup](#-local-development-setup)
- [Database Setup](#-database-setup)
- [Environment Variables](#-environment-variables)
- [Running the Project](#-running-the-project)
- [Admin Portal](#-admin-portal)
- [Deployment](#-deployment)
- [URL Structure](#-url-structure)
- [How It Works](#-how-it-works)
- [CSV Import/Export](#-csv-importexport)
- [PWA Support](#-pwa-support)
- [Troubleshooting](#-troubleshooting)
- [Roadmap](#-roadmap)
- [License](#-license)

---

## 🌐 Overview

**OneLink** is a full-stack web application that serves as a centralized directory of important links, including government portals, information services, utility websites, and other useful resources.

The platform makes it easy for users to discover, organize, and access essential online resources from one place.

### User Features

- Browse and search links by category, tag, or keyword.
- Bookmark favorite links using session-based storage.
- Rate useful links.
- Report broken or inappropriate links.
- Discover popular links.
- View recently added links.
- Install the website as a Progressive Web App (PWA).

### Admin Features

- Add, edit, and delete categories and links.
- Organize links using multiple tags.
- Pin featured links.
- Import links using CSV files.
- Export directory data.
- Monitor click analytics.
- Manage user reports and feedback.

---

## ✨ Features

| Feature | Description |
|---|---|
| Link Directory | Centralized collection of useful links |
| Categories | Organize links into categories |
| Tags | Add multiple tags to links |
| Search | Search links by keywords |
| Bookmarks | Save favorite links |
| Ratings | Allow users to rate links |
| Reports | Report broken or inappropriate links |
| Analytics | Track link clicks |
| Featured Links | Highlight important resources |
| CSV Import | Bulk import links |
| CSV Export | Export directory data |
| PWA | Installable web application |
| SEO | SEO-friendly service pages and sitemap |

---

## 💻 Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Backend programming language |
| Django 4.2 | Web framework |
| PostgreSQL 16 | Production database |
| SQLite | Local development database |
| Bootstrap 5.3 | Frontend framework |
| HTML5 / CSS3 | User interface |
| JavaScript | Interactive functionality |
| Gunicorn | Production application server |
| WhiteNoise | Static file serving |
| Render | Application hosting |
| Railway | PostgreSQL hosting |
| Git & GitHub | Version control |

---

## 📁 Project Structure

```text
OneLink/
│
├── core/
│   ├── migrations/
│   ├── management/
│   │   └── commands/
│   │       └── check_links.py
│   ├── templates/
│   ├── static/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   └── apps.py
│
├── linkportal/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── staticfiles/
├── venv/
│
├── manage.py
├── requirements.txt
├── build.sh
├── .gitignore
├── .env
├── README.md
└── db.sqlite3
```

*Note: This is a representative structure. Adjust it to match your actual repository.*

---

## ⚙️ Local Development Setup

### Prerequisites

Make sure you have installed:

- Python 3.11 or later.
- Git.
- VS Code (recommended).
- A terminal or command prompt.

### Step 1 — Clone the Repository

```bash
git clone https://github.com/yourusername/OneLink.git

cd OneLink
```

### Step 2 — Create a Virtual Environment

```bash
python -m venv venv
```

**Windows:**

```bash
venv\Scripts\activate
```

**Mac/Linux:**

```bash
source venv/bin/activate
```

After activation, you should see `(venv)` in your terminal.

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4 — Configure the Local Database

For local development, OneLink uses SQLite by default.

Make sure `DATABASE_URL` is not set.

**Windows CMD:**

```cmd
set DATABASE_URL=
```

**PowerShell:**

```powershell
Remove-Item Env:DATABASE_URL -ErrorAction SilentlyContinue
```

**Mac/Linux:**

```bash
unset DATABASE_URL
```

Run database migrations:

```bash
python manage.py makemigrations core
python manage.py migrate
```

This creates the local SQLite database file (`db.sqlite3`).

### Step 5 — Create an Admin User

```bash
python manage.py createsuperuser
```

Enter your:

- Username
- Email address
- Password

### Step 6 — Start the Development Server

```bash
python manage.py runserver
```

### Step 7 — Open the Application

| Section | URL |
|---|---|
| Public Website | http://127.0.0.1:8000/ |
| Admin Portal | http://127.0.0.1:8000/secret-admin-portal/ |
| Django Admin | http://127.0.0.1:8000/django-admin/ |

---

## 🗃️ Database Setup

### Local Development — SQLite

SQLite is the default database for local development.

No additional database installation is required.

When `DATABASE_URL` is not configured, Django automatically uses:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}
```

### Production — PostgreSQL

OneLink uses PostgreSQL for production hosting.

The database can be hosted on Railway.

**Setup Instructions:**

1. Create an account at [Railway](https://railway.app/).
2. Create a new project.
3. Add a PostgreSQL database.
4. Open the database settings.
5. Copy the PostgreSQL connection URL.
6. Configure it as the `DATABASE_URL` environment variable in Render.

Example:

```env
DATABASE_URL=postgresql://postgres:password@host:port/railway
```

### How Django Chooses the Database

The application selects the database based on the `DATABASE_URL` environment variable.

```python
DATABASE_URL = os.environ.get("DATABASE_URL")

if DATABASE_URL:
    # Production: PostgreSQL
    DATABASES = {
        "default": dj_database_url.config(
            default=DATABASE_URL,
            conn_max_age=600,
        )
    }
else:
    # Local development: SQLite
    DATABASES = {
        "default": {
            "ENGINE": "django.db.backends.sqlite3",
            "NAME": BASE_DIR / "db.sqlite3",
        }
    }
```

---

## 🔐 Environment Variables

### Local Development

No `.env` file is required for basic local development when SQLite is used.

To connect to PostgreSQL locally, configure the following variables:

```env
DATABASE_URL=postgresql://postgres:password@host:port/railway

DJANGO_DEBUG=True

DJANGO_SECRET_KEY=your-local-secret-key
```

### Production Environment Variables

Configure the following variables in the Render dashboard.

| Variable | Description | Example |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection URL | Railway PostgreSQL URL |
| `DJANGO_SECRET_KEY` | Django secret key | Generated secure key |
| `DJANGO_DEBUG` | Debug mode | `False` |
| `DJANGO_ALLOWED_HOSTS` | Allowed domains | `.onrender.com,link-portal.onrender.com` |
| `PYTHON_VERSION` | Python version | `3.11.0` |
| `DJANGO_SUPERUSER_USERNAME` | Admin username | `admin` |
| `DJANGO_SUPERUSER_EMAIL` | Admin email | `admin@example.com` |
| `DJANGO_SUPERUSER_PASSWORD` | Admin password | Secure password |

**Important:** Never commit production credentials, secret keys, or database URLs to GitHub.

### Generate a Django Secret Key

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

---

## ▶️ Running the Project

### Daily Development Commands

**1. Activate the virtual environment**

Windows:

```bash
venv\Scripts\activate
```

Mac/Linux:

```bash
source venv/bin/activate
```

**2. Make sure SQLite is being used**

```bash
# Windows CMD
set DATABASE_URL=

# Mac/Linux
unset DATABASE_URL
```

**3. Start the development server**

```bash
python manage.py runserver
```

**4. Open the website**

```text
http://127.0.0.1:8000/
```

**5. Stop the server**

Press `CTRL + C`.

### Database Commands

```bash
# Create migrations after model changes
python manage.py makemigrations core

# Apply migrations
python manage.py migrate

# Check migration status
python manage.py showmigrations

# Create admin user
python manage.py createsuperuser
```

### Useful Utility Commands

```bash
# Check for broken links
python manage.py check_links

# Export database backup
python manage.py dumpdata core --indent 2 > backup.json

# Restore database backup
python manage.py loaddata backup.json

# Open Django shell
python manage.py shell

# Check project configuration
python manage.py check

# Collect static files
python manage.py collectstatic --noinput
```

---

## 🔑 Admin Portal

The OneLink Admin Portal provides a dedicated interface for managing the directory.

### Access Information

**Admin Portal URL:**

```text
http://127.0.0.1:8000/secret-admin-portal/
```

**Login:** Use your Django superuser credentials.

### Admin Capabilities

- Manage categories.
- Add, edit, and delete links.
- Manage tags.
- Pin featured links.
- Import links through CSV files.
- Export directory data.
- Monitor link click statistics.
- Review user reports.
- Manage user feedback.

> Note: A hidden URL is not a security feature by itself. Always protect the admin portal using authentication, permissions, HTTPS, and secure credentials.

---

## 🚀 Deployment

OneLink uses the following deployment architecture:

### Deployment Architecture

```text
                GitHub Repository
                       |
                       |
                  Git Push
                       |
                       ▼
                 Render.com
                 Web Hosting
                       |
              ┌────────┼────────┐
              |        |        |
           Django   Gunicorn WhiteNoise
              |
              |
              ▼
          Railway.app
          PostgreSQL
          Database
```

### Step 1 — Push the Project to GitHub

Initialize Git:

```bash
git init
```

Add project files:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Initial commit"
```

Connect your GitHub repository:

```bash
git remote add origin https://github.com/yourusername/OneLink.git
```

Set the main branch:

```bash
git branch -M main
```

Push the project:

```bash
git push -u origin main
```

### Step 2 — Create Railway PostgreSQL Database

1. Visit [Railway](https://railway.app/).
2. Log in using GitHub.
3. Create a new project.
4. Add a PostgreSQL database.
5. Copy the public PostgreSQL connection URL.

Example:

```text
postgresql://postgres:password@host:port/railway
```

### Step 3 — Deploy on Render

1. Visit [Render](https://render.com/).
2. Select **New → Web Service**.
3. Connect your GitHub repository.
4. Configure the service:

| Setting | Value |
|---|---|
| Name | `link-portal` |
| Branch | `main` |
| Runtime | Python 3 |
| Build Command | `./build.sh` |
| Start Command | `gunicorn linkportal.wsgi:application` |

5. Add the production environment variables.
6. Click **Create Web Service**.
7. Wait for the deployment to complete.

### Step 4 — Create the Production Admin User

**Option A — Automatic Creation**

Configure these environment variables in Render:

```env
DJANGO_SUPERUSER_USERNAME=admin
DJANGO_SUPERUSER_EMAIL=admin@example.com
DJANGO_SUPERUSER_PASSWORD=your-secure-password
```

This requires the `build.sh` script to contain working superuser creation logic.

**Option B — Render Shell**

Open the Render Shell and execute:

```bash
python manage.py createsuperuser
```

### Step 5 — Access the Live Website

| Section | URL |
|---|---|
| Public Website | https://link-portal.onrender.com/ |
| Admin Portal | https://link-portal.onrender.com/secret-admin-portal/ |

*Note: Replace these example URLs with your actual deployed domain.*

### Build Script — `build.sh`

The build script installs dependencies, collects static files, applies database migrations, and optionally creates an initial admin user.

```bash
#!/usr/bin/env bash

set -o errexit

# Install dependencies
pip install -r requirements.txt

# Collect static files
python manage.py collectstatic --noinput

# Apply database migrations
python manage.py migrate

# Create initial admin user if configured
python manage.py createsuperuser --noinput || true
```

**Important:** The final command above requires a custom management command or another mechanism that handles environment-based superuser creation. Django's standard `createsuperuser --noinput` requires the necessary environment variables to be handled by your project. Avoid silently ignoring unrelated errors in production.

Make the script executable on Linux:

```bash
chmod +x build.sh
```

---

## 🌐 URL Structure

### Public URLs

| URL | Description |
|---|---|
| `/` | Homepage |
| `/go/<id>/` | Track link click and redirect |
| `/service/<slug>/` | SEO-friendly service page |
| `/category/<slug>/` | Category filter page |
| `/sitemap.xml` | XML sitemap |

### API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/api/suggest/?q=` | GET | Search auto-suggestions |
| `/api/bookmark/<id>/` | POST | Toggle bookmark |
| `/api/rate/<id>/` | POST | Rate a link |
| `/api/report/<id>/` | POST | Submit a report |
| `/api/feedback/` | POST | Submit feedback |
| `/api/bookmarks/` | GET | Retrieve bookmarks |

### Admin URLs

| URL | Description |
|---|---|
| `/secret-admin-portal/` | Admin login |
| `/secret-admin-portal/dashboard/` | Admin dashboard |
| `/secret-admin-portal/logout/` | Admin logout |
| `/secret-admin-portal/export-csv/` | Export CSV |
| `/django-admin/` | Django built-in admin |

---

## ⚙️ How It Works

### Application Workflow

```text
              User Visits Website
                      |
                      ▼
                 Home Page
                      |
                      ▼
             Browse / Search Links
                      |
                      ▼
              Select a Category
                      |
                      ▼
               View Link Details
                      |
             ┌────────┴────────┐
             |                 |
             ▼                 ▼
          Bookmark          Open Link
             |                 |
             ▼                 ▼
         Save Favorite     Track Click
                               |
                               ▼
                         Redirect User
```

### Admin Workflow

```text
             Admin Login
                  |
                  ▼
             Dashboard
                  |
        ┌─────────┼──────────┐
        |         |          |
        ▼         ▼          ▼
     Manage    Import     Analytics
     Links      CSV
        |
        ▼
    Update Directory
```

---

## 📊 CSV Import/Export

OneLink supports bulk data management through CSV files.

### CSV Import

Administrators can import multiple links using CSV files instead of adding them individually.

Typical workflow:

1. Prepare a CSV file.
2. Include the required link and category fields.
3. Open the admin portal.
4. Upload the CSV file.
5. Validate and import the records.

### CSV Export

Administrators can export directory information for backup or external processing.

Example command:

```bash
python manage.py dumpdata core --indent 2 > backup.json
```

*Note: This command creates a JSON backup, not a CSV export. CSV export is available through the admin export endpoint if implemented.*

---

## 📱 PWA Support

OneLink supports Progressive Web App functionality.

PWA features may include:

- Installable website.
- App-like browsing experience.
- Web app manifest.
- Custom application icons.
- Service worker.
- Offline caching (if configured).

Users can install OneLink on supported mobile devices and desktop browsers.

---

## 🛠️ Troubleshooting

### 1. Database Connection Error

**Problem:** Unable to connect to PostgreSQL.

**Solution:**

- Verify `DATABASE_URL`.
- Check PostgreSQL credentials.
- Confirm that the database is accessible.
- Run migrations again.

```bash
python manage.py migrate
```

### 2. Module Not Found Error

**Problem:** Python cannot find an installed package.

**Solution:**

```bash
pip install -r requirements.txt
```

### 3. Static Files Not Loading

**Problem:** CSS and JavaScript files are missing.

**Solution:**

```bash
python manage.py collectstatic --noinput
```

Also verify WhiteNoise configuration.

### 4. Admin Login Not Working

**Problem:** Unable to access the admin portal.

**Solution:**

```bash
python manage.py createsuperuser
```

Verify that the admin account has the required permissions.

### 5. Migration Error

**Problem:** Database migrations are not applied.

**Solution:**

```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Port Already in Use

**Problem:** Port 8000 is already occupied.

**Solution:**

```bash
python manage.py runserver 8001
```

---

## 🗺️ Roadmap

Potential future improvements for OneLink:

- [ ] Advanced search and filtering.
- [ ] User registration and authentication.
- [ ] Cloud-based bookmarks.
- [ ] Improved link analytics dashboard.
- [ ] QR code generation for links.
- [ ] Dark mode.
- [ ] Multi-language support.
- [ ] API documentation.
- [ ] Automated broken-link monitoring.
- [ ] Improved mobile experience.
- [ ] User-submitted link suggestions.

---

## 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project according to the terms of the MIT License.

---

## 👨‍💻 Author

**OneLink — All Important Links in One Place**

Built with ❤️ using Python, Django, PostgreSQL, and Bootstrap.

---

⭐ If you find this project useful, consider giving it a star on GitHub!
