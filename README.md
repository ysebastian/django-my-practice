# django-my-practice

## Installation

Follow these steps to set up the project on Windows (PowerShell):

1. Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Upgrade packaging tools and install dependencies:

```powershell
.\.venv\Scripts\python -m pip install --upgrade pip setuptools wheel
.\.venv\Scripts\python -m pip install -r requirements.txt
```

3. If `requirements.txt` doesn't exist yet, install Django and generate it:

```powershell
.\.venv\Scripts\python -m pip install Django
.\.venv\Scripts\python -m pip freeze > requirements.txt
```

4. Initialize the database and run the development server:

```powershell
cd project_blog
.\.venv\Scripts\python manage.py migrate
.\.venv\Scripts\python manage.py runserver
```

Notes:
- The project is scaffolded as `project_blog` inside the repository root.
- Default database is SQLite; change `DATABASES` in `project_blog/project_blog/settings.py` to use another DB.
