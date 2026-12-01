# TaskFlow API & Kanban Tracker

A full-stack RESTful task and workflow management application built with **Python**, **FastAPI**, **SQLAlchemy**, **JWT Authentication**, and a single-page **JavaScript Kanban UI**.

## Features
- **Authentication & Security:** User registration and login secured with `bcrypt` password hashing and stateless JWT Bearer tokens.
- **RESTful CRUD Endpoints:** Create, read, filter (by status and priority), update, and delete user-scoped tasks with Pydantic validation.
- **Relational Persistence:** Normalized one-to-many User-to-Task schema powered by SQLAlchemy ORM and SQLite.
- **Interactive UI & Docs:** Responsive 3-column Kanban board (`Todo`, `In Progress`, `Done`) plus auto-generated OpenAPI/Swagger docs at `/docs`.

## Tech Stack
- **Backend:** Python, FastAPI, Uvicorn, SQLAlchemy, PyJWT, Passlib
- **Database:** SQLite (compatible with MySQL/PostgreSQL)
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (Fetch API)

## Quick Start
```bash
pip install -r requirements.txt
uvicorn main:app --reload
