# AWS Project 1 - Copilot Instructions

## Project Overview
A Flask-based student management web application with MySQL database backend. Uses SQLAlchemy ORM for database operations and follows a modular blueprint architecture.

**Tech Stack**: Flask, SQLAlchemy, PyMySQL, Gunicorn  
**Key Files**: [run.py](run.py), [app/__init__.py](app/__init__.py), [app/routes.py](app/routes.py), [app/models.py](app/models.py), [app/database.py](app/database.py)

---

## Architecture Patterns

### Flask Factory Pattern
- [app/__init__.py](app/__init__.py) implements `create_app()` factory function
- Configures Flask with dynamically resolved template/static folders (relative to project root)
- Initializes database tables on app creation via `Base.metadata.create_all()`
- Registers blueprints before returning app instance

### Database Layer
- [app/database.py](app/database.py): SQLAlchemy setup with MySQL connection
- **Auto-database creation**: If `project1` DB doesn't exist, it's created automatically on engine initialization
- **Echo mode enabled**: All SQL queries logged to console (line 22: `echo=True`)
- Credentials hardcoded: `root` / `jaya@123` (TODO: Move to environment variables for production)

### Session Management Pattern
- Routes manually manage SQLAlchemy sessions
- **Standard flow**: Create `SessionLocal()` → Query/Add → `commit()` → `close()` → Return response
- Sessions NOT closed on exceptions (antipattern to fix: use context managers)

### Models
- Single model: `Student` ([app/models.py](app/models.py)) with `id`, `name`, `course` fields
- Uses declarative base pattern from SQLAlchemy ORM

---

## Routing & Views

### Routes ([app/routes.py](app/routes.py))
Implemented as Flask blueprint named `"main"`:
- **`GET /`**: List all students → renders `index.html` with student data
- **`GET/POST /add`**: Add new student form → creates Student record, redirects to `/`
- **`GET /delete/<id>`**: Delete student by ID → redirect to `/`

All routes render templates from `templates/` folder (auto-resolved by factory).

---

## Developer Workflow

### Setup & Run
```bash
pip install -r requirements.txt
python run.py
```
- App starts on `0.0.0.0:5000` with debug mode enabled
- MySQL must be running with root user accessible

### Common Tasks

**Adding a new route**:
1. Add function in [app/routes.py](app/routes.py) decorated with `@main.route()`
2. Use `SessionLocal()` for database access
3. Create corresponding template if returning HTML

**Adding a new model**:
1. Define class in [app/models.py](app/models.py) inheriting from `Base`
2. Tables auto-create on next app startup via factory

**Database queries**:
```python
session = SessionLocal()
students = session.query(Student).all()  # Read
session.add(Student(name=..., course=...))  # Create
session.commit()
session.close()
```

---

## Known Issues & Improvements
- Session management lacks error handling (no try/finally or context managers)
- Hardcoded database credentials in source code
- `run.py` has duplicate `app.run()` calls (lines 5-7 and 9)
- No input validation on form data
- No tests or CI/CD configuration
- Missing static folder directory
