# Comprehensive Project Completion Plan for AUCA Project Mimic

## 1. Current State Assessment

### What's Working:

-   Django project setup with accounts app
-   Frontend templates: login.html, signup.html, forgot_password.html,
    dashboard.html
-   Session-based demo authentication (in-memory credentials)
-   Static files organized (CSS, images)
-   Basic URL routing and views

### What's Missing/Needs Work:

-   No proper database models (currently no models.py implementation)
-   Authentication uses demo dict, not Django's User model
-   No real data persistence for courses, grades, finances,
    announcements
-   No file/image upload handling
-   ML/AI solution not implemented
-   Several placeholder links (#) in dashboard
-   Frontend could be polished further

------------------------------------------------------------------------

## 2. Team Members & Roles

| # | Member | Phone | Team | Primary Focus |
|---|--------|-------|------|----------------|
| 1 | Victoire (Lead) | +250-79-44-12-876 | Team 0 | Architecture, code reviews, deployment, integration |
| 2 | Umutoni Gisele | +250 780 919 720 | Team 1 | Authentication, user profiles, password reset |
| 3 | Bosco | +250 791 906 031 | Team 1 | Authentication, user profiles, password reset |
| 4 | Hirwa Roy | +250 788 426 996 | Team 2 | Database models, migrations, API structure |
| 5 | Clement | +250 791 761 076 | Team 2 | Database models, migrations, API structure |
| 6 | Anduru | +254 790 877 089 | Team 3 | Frontend (dashboard, responsive UI, base templates) |
| 7 | Praise Mutijima | +250 782 802 631 | Team 3 | Frontend (dashboard, responsive UI, base templates) |
| 8 | Josiane | +250 793 330 328 | Team 4 | Courses, enrollments, timetable |
| 9 | Diane Auca | +250 783 829 899 | Team 4 | Courses, enrollments, timetable |
| 10 | Deborah | +250 791 319 715 | Team 5 | ML/AI evaluation module, assessments |
| 11 | Valentin | +250 793 037 644 | Team 5 | ML/AI evaluation module, assessments |

------------------------------------------------------------------------

------------------------------------------------------------------------

## 3. Backend Architecture & Project Structure (MVC in Django)

Django follows MVT (Model-View-Template):

-   Model = models.py\
-   View = views.py\
-   Template = HTML

### Recommended App Structure

    auca_project_mimic/
    ├── manage.py
    ├── requirements.txt
    ├── .env.example
    ├── .gitignore
    ├── auca_project_mimic/
    ├── apps/
    ├── static/
    ├── media/
    ├── templates/
    ├── ml_models/
    ├── utils/
    └── docs/

------------------------------------------------------------------------

## 4. Database Models Design

Use PostgreSQL in production, SQLite for development.

### Example: Custom User Model

``` python
from django.contrib.auth.models import AbstractUser
from django.db import models

class User(AbstractUser):
    ROLE_CHOICES = (
        ('student', 'Student'),
        ('staff', 'Staff'),
        ('lecturer', 'Lecturer'),
        ('admin', 'Admin'),
    )
    role = models.CharField(max_length=20, choices=ROLE_CHOICES, default='student')
    student_id = models.CharField(max_length=20, unique=True, blank=True, null=True)
    staff_id = models.CharField(max_length=20, unique=True, blank=True, null=True)
    phone = models.CharField(max_length=15, blank=True)
    profile_picture = models.ImageField(upload_to='profiles/', blank=True, null=True)
```

------------------------------------------------------------------------

## 5. Frontend Tasks & Improvements

### High Priority

-   Base template
-   Profile page
-   Assignment submission
-   Grading interface

### Medium Priority

-   Courses pages
-   Payment history
-   Transcript

------------------------------------------------------------------------

## 6. Image/File Storage with Cloudinary

### Installation

    pip install cloudinary django-cloudinary-storage

### Settings

``` python
DEFAULT_FILE_STORAGE = 'cloudinary_storage.storage.MediaCloudinaryStorage'
```

------------------------------------------------------------------------

## 7. ML/AI Solution

### Approach:

-   Sentence Transformers (semantic similarity)
-   Cosine similarity scoring

### Example:

``` python
similarity = util.cos_sim(embeddings[0], embeddings[1]).item()
```

------------------------------------------------------------------------

## 8. Workflow & Timeline (6 Weeks)

-   Week 1: Models & setup
-   Week 2: Authentication
-   Week 3: Courses
-   Week 4: Assessments + AI
-   Week 5: Finance & Grades
-   Week 6: Testing & Deployment

------------------------------------------------------------------------

## 9. Deployment

### Recommended:

-   Render
-   PythonAnywhere

### Commands:

    pip install -r requirements.txt
    python manage.py collectstatic --noinput
    gunicorn auca_project_mimic.wsgi

------------------------------------------------------------------------

## 10. Improvements

### Security:

-   HTTPS
-   Secure cookies

### Performance:

-   Caching
-   Query optimization

### UX:

-   Search
-   Pagination
-   Notifications

------------------------------------------------------------------------

## 11. Final Checklist

-   Custom User model ✔
-   Authentication ✔
-   AI evaluation ✔
-   Deployment ✔

------------------------------------------------------------------------
