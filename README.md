# Breakpoint Paradise — Pool Club Management System

## Setup (One Time)

```bash
# 1. Install Django
pip install django

# 2. Run migrations
python manage.py runserver

# 3. Seed initial data (4 tables + 7 products)
python manage.py setup_initial_data

# 4. (Optional) Create admin account
python manage.py createsuperuser

# 5. Start the server
python run
```y 

## Open in browser
```
http://127.0.0.1:8000/
```

## Pages
- `/` — Dashboard
- `/tables/` — Live Tables (start/end sessions)
- `/history/` — Session History
- `/revenue/` — Revenue Analytics
- `/products/` — Product Management
- `/manage-tables/` — Table Configuration
- `/admin/` — Django Admin Panel

## Features
- Live timer updates every second
- Real-time pool charge calculation: (Minutes / 60) × Hourly Rate
- Add products to running sessions
- Mark sessions as paid
- Printable bill receipts
- Revenue charts (daily/monthly)
- Session history with search/filter

## Tech Stack
- Django (backend)
- Django Templates (frontend)
- Tailwind CSS via CDN
- Chart.js via CDN
- SQLite database
