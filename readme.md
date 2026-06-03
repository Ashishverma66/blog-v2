# Growth Guru — Django Blog Platform

A full-featured blogging application built with Django. It provides a public-facing blog with categories, search, and comments, plus an authenticated dashboard for managing posts, categories, and users.

## Features

### Public site
- **Homepage** — Featured posts and latest published articles
- **Categories** — Browse posts filtered by category
- **Blog detail** — Read individual posts with featured images and comments
- **Search** — Full-text search across titles, descriptions, and body content
- **Authentication** — User registration, login, and logout
- **About & social links** — Configurable site content via the admin panel

### Author dashboard
- Overview with category and post counts
- **Categories** — Create, edit, and delete categories
- **Posts** — Create, edit, and delete blog posts (with image uploads and draft/published status)
- **Users** — Manage user accounts

### Django admin
- Manage categories, blogs, comments, about content, and social links
- Inline slug prepopulation and featured-post toggles for blogs

## Tech stack

| Layer | Technology |
|-------|------------|
| Backend | Django 4.x |
| Database | SQLite |
| Forms | django-crispy-forms + crispy-bootstrap4 |
| Images | Pillow |
| Frontend | Bootstrap 4, Font Awesome |

## Project structure

```
blogging/
├── blog_main/          # Project settings, root URLs, auth views
├── blogs/              # Blog, Category, Comment models and public views
├── assignments/        # About and SocialLink models
├── dashboards/         # Authenticated dashboard views and forms
├── templates/          # HTML templates (public + dashboard)
├── blog_main/static/   # CSS and static assets
├── media/              # Uploaded blog images (created at runtime)
├── manage.py
└── requirements.txt
```

## Getting started

### Prerequisites

- Python 3.10+
- pip

### Installation

1. **Clone the repository**

   ```bash
   git clone git@github.com:Ashishverma66/blog-v2.git
   cd blog-v2
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Run migrations**

   ```bash
   python manage.py migrate
   ```

5. **Create a superuser** (for Django admin and dashboard access)

   ```bash
   python manage.py createsuperuser
   ```

6. **Start the development server**

   ```bash
   python manage.py runserver
   ```

   Visit [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

## Usage

### Public URLs

| URL | Description |
|-----|-------------|
| `/` | Homepage |
| `/blogs/<slug>/` | Single blog post |
| `/category/<id>/` | Posts in a category |
| `/search/?keyword=...` | Search results |
| `/register/` | User registration |
| `/login/` | Login |
| `/logout/` | Logout |

### Dashboard URLs (login required)

| URL | Description |
|-----|-------------|
| `/dashboard/` | Dashboard overview |
| `/dashboard/categories/` | Manage categories |
| `/dashboard/posts/` | Manage blog posts |
| `/dashboard/users/` | Manage users |

### Django admin

Access the admin at `/admin/` using your superuser credentials. Use it to configure the About section, social links, and bulk-manage content.

## Data models

- **Category** — Blog categories with unique names
- **Blog** — Posts with title, slug, featured image, short description, body, status (Draft/Published), and featured flag
- **Comment** — User comments on published posts
- **About** — Single-instance about section (heading + description)
- **SocialLink** — Platform name and URL for footer/sidebar links

## Development notes

- Media files (blog images) are stored in `media/` and served in development via Django's static file helper.
- Categories and social links are injected into every template via context processors in `blogs/context_processors.py`.
- Blog slugs are auto-generated from the title and post ID when created or edited from the dashboard.

## License

This project is open source. See the repository for license details.
