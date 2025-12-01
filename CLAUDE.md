# CLAUDE.md - AI Assistant Guide for my-first-blog

This document provides comprehensive guidance for AI assistants working on this Django blog application.

## Project Overview

**Project Name:** my-first-blog
**Type:** Django Blog Application
**Django Version:** 2.0.13
**Python Version:** 3.11.14
**Database:** SQLite3
**Purpose:** A simple blog application with post management functionality

## Codebase Structure

```
my-first-blog/
├── blog/                      # Main blog application
│   ├── migrations/           # Database migrations
│   │   └── 0001_initial.py  # Initial Post model migration
│   ├── __init__.py
│   ├── admin.py             # Admin panel configuration
│   ├── apps.py              # App configuration
│   ├── models.py            # Data models (Post)
│   ├── tests.py             # Test suite (empty)
│   └── views.py             # View functions (empty)
│
├── mysite/                   # Project configuration
│   ├── __init__.py
│   ├── settings.py          # Django settings
│   ├── urls.py              # URL routing
│   └── wsgi.py              # WSGI configuration
│
├── sd/                       # Virtual environment / site-packages
│   └── Lib/site-packages/   # Django 2.0.13 installation
│
├── .gitignore               # Git ignore rules
├── manage.py                # Django management script
└── requirements.txt         # Python dependencies
```

## Technology Stack

### Core Technologies
- **Framework:** Django 2.0.13
- **Language:** Python 3.11.14
- **Database:** SQLite3 (development)
- **Time Zone:** America/Los_Angeles
- **Language:** English (en-us)

### Dependencies
```
Django~=2.0.6
```

## Database Models

### Post Model
**Location:** `blog/models.py:6-18`

```python
class Post(models.Model):
    author = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    text = models.TextField()
    created_date = models.DateTimeField(default=timezone.now)
    published_date = models.DateTimeField(blank=True, null=True)
```

**Fields:**
- `author` - ForeignKey to Django's built-in User model (CASCADE deletion)
- `title` - CharField with 200 character limit
- `text` - TextField for post content (unlimited length)
- `created_date` - DateTimeField, auto-set to current time
- `published_date` - DateTimeField, optional (null=True, blank=True)

**Methods:**
- `publish()` - Sets published_date to current time and saves
- `__str__()` - Returns the post title

## Configuration Details

### Settings (`mysite/settings.py`)

**Security Settings:**
- `SECRET_KEY`: Hardcoded (⚠️ SECURITY CONCERN - see below)
- `DEBUG = True` (⚠️ Should be False in production)
- `ALLOWED_HOSTS`: ['127.0.0.1', '.pythonanywhere.com']

**Installed Apps:**
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'blog',  # Custom blog app
]
```

**Database Configuration:**
- Engine: SQLite3
- Location: `db.sqlite3` in project root
- Note: File is gitignored

**Static Files:**
- `STATIC_URL = '/static/'`
- `STATIC_ROOT = os.path.join(BASE_DIR, 'static')`
- Note: /static directory is gitignored

### URL Configuration (`mysite/urls.py`)

Currently only includes admin panel:
```python
urlpatterns = [
    path('admin/', admin.site.urls),
]
```

## Git Configuration

### Ignored Files (`.gitignore`)
```
*.pyc
*~
__pycache__
myvenv
db.sqlite3
/static
.DS_Store
```

### Current Branch
- Active: `claude/claude-md-minssa0mor2c8mba-017NP7YEkNig3hRhixLz4r77`
- Latest commit: `98ff88c Blog, first commit`

## Development Workflows

### Common Django Commands

**Run Development Server:**
```bash
python manage.py runserver
```

**Create Migrations:**
```bash
python manage.py makemigrations
```

**Apply Migrations:**
```bash
python manage.py migrate
```

**Create Superuser:**
```bash
python manage.py createsuperuser
```

**Collect Static Files:**
```bash
python manage.py collectstatic
```

**Django Shell:**
```bash
python manage.py shell
```

### Testing
The test suite is currently empty (`blog/tests.py:1-3`). When adding tests:
- Use Django's TestCase class
- Test models, views, and forms
- Run tests with: `python manage.py test`

## Key Conventions for AI Assistants

### Code Style
1. **Follow Django conventions:**
   - Models in `models.py`
   - Views in `views.py`
   - URL patterns in `urls.py`
   - Admin configurations in `admin.py`

2. **Naming conventions:**
   - Classes: PascalCase (e.g., `Post`, `BlogView`)
   - Functions/methods: snake_case (e.g., `publish`, `get_queryset`)
   - Constants: UPPER_SNAKE_CASE (e.g., `MAX_UPLOAD_SIZE`)

3. **Import ordering:**
   - Standard library imports
   - Django imports
   - Third-party imports
   - Local application imports

### When Making Changes

1. **Always read files before editing** - Never propose changes to code you haven't examined

2. **Database changes require migrations:**
   - Modify `models.py`
   - Run `python manage.py makemigrations`
   - Review the generated migration
   - Run `python manage.py migrate`

3. **URL routing:**
   - Add URL patterns to `mysite/urls.py` or create `blog/urls.py` and include it
   - Use Django's `path()` function
   - Name your URL patterns for reverse lookups

4. **Templates:**
   - Should be created in `blog/templates/blog/` directory
   - Use Django template language
   - Extend base templates when appropriate

5. **Static files:**
   - Place in `blog/static/blog/` directory
   - CSS, JavaScript, images should be organized
   - Run `collectstatic` before deployment

### Current Development State

**Completed:**
- ✅ Project initialized
- ✅ Blog app created and registered
- ✅ Post model defined and migrated
- ✅ Admin panel configured for Post model

**Not Yet Implemented:**
- ❌ Views for displaying posts
- ❌ URL patterns for blog views
- ❌ Templates for rendering posts
- ❌ Forms for creating/editing posts
- ❌ Static files (CSS, JavaScript)
- ❌ Tests
- ❌ User authentication views
- ❌ Comments functionality
- ❌ Categories or tags

## Security Considerations

### Known Security Issues

1. **⚠️ SECRET_KEY is hardcoded** (`mysite/settings.py:23`)
   - Should be moved to environment variable
   - Never commit production SECRET_KEY to version control

2. **⚠️ DEBUG = True** (`mysite/settings.py:26`)
   - Must be set to False in production
   - Exposes sensitive information when True

3. **Recommendations for AI assistants:**
   - When modifying settings, suggest environment variable usage
   - Recommend using `python-decouple` or similar for configuration
   - Warn about security implications when DEBUG=True
   - Suggest proper secret key generation for production

### When Adding Features

**Always consider:**
- CSRF protection (enabled by default)
- SQL injection prevention (use Django ORM, not raw SQL)
- XSS protection (Django auto-escapes templates)
- Authentication and authorization
- Input validation
- File upload restrictions (if implementing uploads)

## Common Tasks for AI Assistants

### Adding a New View
1. Define view function in `blog/views.py`
2. Create URL pattern in `blog/urls.py` (or `mysite/urls.py`)
3. Create template in `blog/templates/blog/`
4. Test the view

### Adding a New Model Field
1. Add field to model in `blog/models.py`
2. Run `python manage.py makemigrations`
3. Review migration file
4. Run `python manage.py migrate`
5. Update admin.py if needed
6. Update any affected views/templates

### Creating a Template
1. Create directory: `blog/templates/blog/`
2. Create template file (e.g., `post_list.html`)
3. Use Django template syntax
4. Load static files with `{% load static %}`
5. Extend base templates with `{% extends "base.html" %}`

### Adding Static Files
1. Create directory: `blog/static/blog/`
2. Add CSS, JS, or images
3. Reference in templates: `{% static 'blog/style.css' %}`
4. Run `collectstatic` for production

## File References for Quick Access

**Key Files:**
- **Models:** `blog/models.py:6-18` (Post model)
- **Admin:** `blog/admin.py:1-4` (Post registration)
- **Settings:** `mysite/settings.py`
- **URLs:** `mysite/urls.py:19-21` (current URL patterns)
- **Management:** `manage.py:1-15`
- **Dependencies:** `requirements.txt:1`

**Important Settings:**
- Database config: `mysite/settings.py:77-82`
- Installed apps: `mysite/settings.py:33-41`
- Static files: `mysite/settings.py:121-122`
- Time zone: `mysite/settings.py:109`
- Allowed hosts: `mysite/settings.py:28`

## Git Workflow for AI Assistants

### Branch Management
- **Current working branch:** `claude/claude-md-minssa0mor2c8mba-017NP7YEkNig3hRhixLz4r77`
- Always develop on the designated Claude branch
- Never push to main/master without permission

### Commit Guidelines
1. Write clear, descriptive commit messages
2. Use conventional commit format when appropriate:
   - `feat:` for new features
   - `fix:` for bug fixes
   - `docs:` for documentation
   - `refactor:` for code refactoring
   - `test:` for adding tests
   - `chore:` for maintenance tasks

3. Commit related changes together
4. Don't commit sensitive data (secrets, passwords, API keys)

### Before Pushing
1. Ensure migrations are generated and included
2. Check that no sensitive files are committed
3. Verify .gitignore is working correctly
4. Test the code locally if possible

## Django Version Considerations

**Django 2.0.13 Specifics:**
- Uses `path()` instead of deprecated `url()` for URL patterns
- Requires `on_delete` parameter for ForeignKey fields
- Mobile-friendly admin interface
- Simplified URL routing syntax

**Upgrade Path:**
- Django 2.0 is end-of-life (released 2017, EOL 2019)
- Consider upgrading to Django 4.x or 5.x for security patches
- Check Django release notes for breaking changes

## Environment Setup for New Developers

```bash
# Clone repository
git clone <repository-url>
cd my-first-blog

# Create virtual environment
python -m venv myvenv

# Activate virtual environment
source myvenv/bin/activate  # On Windows: myvenv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Run development server
python manage.py runserver
```

## Additional Notes

- **Database:** SQLite3 is suitable for development but consider PostgreSQL/MySQL for production
- **Deployment:** Configured for PythonAnywhere deployment (see ALLOWED_HOSTS)
- **Virtual Environment:** The `sd/` directory appears to contain site-packages; ensure proper venv usage
- **Missing Features:** This is a minimal blog setup; many common blog features are not yet implemented

## Questions to Ask Users

When unclear about implementation details, consider asking:
1. Should templates use a specific CSS framework (Bootstrap, Tailwind, etc.)?
2. What authentication system is preferred (Django built-in, social auth, etc.)?
3. Should the blog support comments, categories, or tags?
4. Is there a specific deployment target (PythonAnywhere, Heroku, AWS, etc.)?
5. Are there specific security or compliance requirements?
6. Should we implement REST API endpoints (Django REST Framework)?

## Changelog

- **2025-12-01:** Initial CLAUDE.md created
  - Documented project structure and configuration
  - Added development workflows and conventions
  - Noted security considerations
  - Listed current implementation state

---

**Last Updated:** 2025-12-01
**Django Version:** 2.0.13
**Python Version:** 3.11.14
**Document Version:** 1.0.0
