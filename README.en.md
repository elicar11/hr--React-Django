# HR — Human Resources Management

[Documentation complète en français](README.md).

HR is a bilingual French and English HR web application built with React, Django REST, and PostgreSQL. It covers employee, organization, contract, attendance, leave, payroll demonstration, and administration workflows. **Payroll uses fictitious settings and must never be used for real payroll.**

## Stack

- Frontend: React 19.3.1, TypeScript ~6.0.3, Vite 8.3.4, Tailwind CSS 4.3.3, React Router 8.5.0, Axios, React Hook Form, Zod, TanStack Table, Recharts, lucide-react, Sonner, i18next.
- Backend: Django 5.2.18, DRF 3.18.3, SimpleJWT 5.5.1, django-filter, drf-spectacular, django-cors-headers, python-decouple.
- PostgreSQL via psycopg 3.3.6.

## Quick start (PowerShell)

Requires Node 20.19+ or 22.12+, Python 3.10+, and PostgreSQL. The repository contains `backend/requirements.txt`, but no `requirements/dev.txt` or `.env.example`. Create a PostgreSQL user/database (`hr_user`/`hr_db`), then:

```powershell
cd backend
py -3 -m venv env
env\Scripts\activate
python -m pip install -r requirements.txt
```

Create `backend/.env` with `DJANGO_SECRET_KEY=change-me`, `DJANGO_DEBUG=True`, `DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1`, `DATABASE_URL=postgresql://hr_user:change-me@localhost:5432/hr_db`, and `FRONTEND_URL=http://localhost:5173`, then:

```powershell
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

In another terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. See [README.md](README.md) for detailed setup, environment variables, API, permissions, and security.

## Roles

| Role | Summary |
|---|---|
| `ADMIN` | User administration, audit, HR staff operations. |
| `HR` | Employee, organization, contract, attendance, leave, and demo payroll workflows. |
| `EMPLOYEE` | Personal workspace and self-service resources subject to endpoint permissions. |

Permissions are enforced server-side. License: to be defined.
