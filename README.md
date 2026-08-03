# Django To-Do App

A CRUD web application built with Django, demonstrating the core **MVT (Model-View-Template)** architecture.

## Overview

A simple, focused to-do list manager that showcases Django fundamentals: class-based views, URL routing, ORM-backed models, and database migrations — a clean reference for Django's MVT pattern.

## Features

- Full CRUD (Create, Read, Update, Delete) operations for to-do items
- Django class-based views: `ListView`, `CreateView`, `UpdateView`, `DeleteView`
- Clean URL routing per view
- Django ORM models with migrations for structured data persistence
- SQLite-backed storage (no external DB setup required)

## Tech Stack

| Layer     | Technology                  |
|-----------|------------------------------|
| Backend   | Python, Django (MVT)         |
| Database  | SQLite                       |
| Frontend  | Django Templates, HTML       |
| Version Control | Git                    |

## Project Structure

```
Django_ToDo/
├── todo/               # Django app (models, views, urls)
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── templates/
├── manage.py
└── README.md
```
> Update the tree above to match your actual folder layout.

## Getting Started

### Prerequisites
- Python 3.10+

### Setup
```bash
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Visit `http://localhost:8000` to use the app.

## Usage

- **Create** a new task from the task list page
- **View** all tasks in a list
- **Update** an existing task's details or status
- **Delete** tasks you no longer need

## Author

**Makarand Bhosale**
[GitHub](https://github.com/makarandbhosale0) · [LinkedIn](https://www.linkedin.com/in/makarand-bhosale/)
