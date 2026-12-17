# IRO Webapp

A Django-based website for **Island Rescue Organization (IRO)**, built to present the organization's mission and support animal welfare activities such as adoption, donations, volunteering, and public education.

## Overview

This project is a content-driven web application for an animal rescue organization. It includes public-facing pages for visitors and a management area for maintaining site content and rescue-related information.

Based on the current codebase, the site includes:

- **Home page** with configurable hero, About Us, vision/mission/goal, and statistics sections
- **Adoption** listing for adoptable rescues with search and animal-type filtering
- **Adoption process** information page
- **Shelters** page showcasing shelter locations/centers
- **Donations** page and **in-kind donations** wishlist
- **Volunteer** page
- **News & Articles** with category filtering, featured posts, and detail pages
- **Educational Resources** with category filtering, featured posts, and detail pages
- **FAQs** page with search
- **About Us** and **Contact Us** pages
- **Management/dashboard** routes for internal content administration
- **Media uploads** for images used across site content

## Tech Stack

- **Backend:** Django 5.1.4
- **Database:** PostgreSQL (configured in `IRO_Webapp/settings.py`)
- **Rich text editor:** django-ckeditor-5
- **Static files:** WhiteNoise
- **Image handling:** Pillow
- **Deployment config:** Vercel (`vercel.json`)

## Project Structure

Main Django apps in this repository:

- `home/` – landing page
- `about_us/` – about page
- `contact_us/` – contact page
- `donate_page/` – donation and in-kind donation pages
- `adoption/` – adoptable animals listing
- `adoption_process/` – adoption process information
- `shelters_page/` – shelter information
- `news_artic/` – news/articles listing and detail views
- `educ_reso/` – educational resources listing and detail views
- `faqs_page/` – FAQs listing/search
- `volunteer/` – volunteer page
- `content_page/` – additional content page
- `management/` – admin/management views and content models used by the site
- `IRO_Webapp/` – project settings, root URLs, WSGI/ASGI config

Other notable directories:

- `templates/` – shared/global templates
- `static/` – source static assets
- `staticfiles/` – collected static files
- `media/` – uploaded media files

## URL Overview

Key routes configured in `IRO_Webapp/urls.py`:

- `/` – home
- `/about_us/` – about page
- `/contact_us/` – contact page
- `/donate/` – donation page
- `/adoption/` – adoptable rescues
- `/adoption-process/` – adoption process
- `/shelters/` – shelters
- `/news&articles/` – news and articles
- `/educational-resources/` – educational resources
- `/iro-faqs/` – FAQs
- `/volunteer/` – volunteer page
- `/management/` – management/dashboard area
- `/admin/` – Django admin

## Local Development Setup

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd IRO_Webapp
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment/settings

Before running the project, review `IRO_Webapp/settings.py`:

- `SECRET_KEY` is currently hardcoded
- `DEBUG` is set to `True`
- Database credentials are currently hardcoded in settings
- PostgreSQL is configured for both debug and non-debug modes

For safer local/production use, move secrets and database configuration to environment variables.

### 5. Apply migrations

```bash
python manage.py migrate
```

### 6. Create an admin user (optional)

```bash
python manage.py createsuperuser
```

### 7. Run the development server

```bash
python manage.py runserver
```

Then open:

- `http://127.0.0.1:8000/` – public site
- `http://127.0.0.1:8000/admin/` – Django admin
- `http://127.0.0.1:8000/management/` – management area

## Static and Media Files

- Static URL: `/static/`
- Media URL: `/media/`
- Uploaded files are stored in `media/`
- Collected static files are stored in `staticfiles/`

If needed, collect static assets with:

```bash
python manage.py collectstatic
```

## Notes

- The repository includes `db.sqlite3`, but the active Django settings are configured for PostgreSQL.
- Some homepage content is dynamic and depends on records in the database (hero/about/stats content).
- A `vercel.json` file is included for Vercel deployment configuration.
- This README is based on the current project structure and codebase behavior.
