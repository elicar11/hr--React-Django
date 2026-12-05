# HR — gestion des ressources humaines

[Read this documentation in English](README.en.md).

HR est une application web bilingue de gestion des ressources humaines, bâtie avec React, Django REST et PostgreSQL. Elle gère employés, organisation, contrats, présences, congés et administration selon les rôles. 

## Sommaire

- [Aperçu](#aperçu) · [Stack technique](#stack-technique) · [Architecture](#architecture) · [Prérequis](#prérequis) · [Installation](#installation-et-lancement-en-développement) · [Variables](#variables-denvironnement) · [Rôles](#rôles-et-permissions) · [API](#documentation-de-lapi) · [Scripts](#scripts-utiles) · [Langues](#internationalisation) · [Sécurité](#sécurité) · [Dépannage](#dépannage) · [Contribution](#conventions-de-contribution) · [Limites](#feuille-de-route-et-limites-connues) 

## Aperçu

Interface néo-brutaliste noir et blanc, sélecteur FR | EN. Modules : authentification, tableau de bord, employés (photos, historique, import/export CSV), départements et postes, contrats, présences (pointage, corrections, horaires, jours fériés), congés (types, soldes, demandes, calendrier), paie et bulletins de démonstration, utilisateurs, audit et espace employé.

> Projet réalisé dans le cadre du cours **Python**.

![Aperçu du site HR](docs/screenshots/landing_page.png)

## Stack technique

| Partie | Technologies / versions déclarées |
|---|---|
| Frontend | React 19.3.1, TypeScript ~6.0.3, Vite 8.3.4, Tailwind CSS 4.3.3, React Router 8.5.0, Axios 1.20.0, React Hook Form 7.90.0, Zod 4.6.7, TanStack Table 8.21.3, Recharts 3.10.1, lucide-react 1.61.0, Sonner 2.0.8, i18next 26.6.0 |
| Backend | Django 5.2.18, DRF 3.18.3, SimpleJWT 5.5.1, django-filter 26.2, drf-spectacular 0.30.0, django-cors-headers 4.9.0, python-decouple 3.8 |
| Base | PostgreSQL via psycopg 3.3.6 ; dj-database-url 3.1.2 |

Les versions frontend sont des plages de `frontend/package.json` ; les paquets backend sont épinglés dans `backend/requirements.txt`.

## Architecture

```text
.
├── frontend/                 # Interface React, Vite
│   ├── src/app/              # Routes
│   ├── src/modules/          # 13 modules
│   └── src/i18n/             # Français et anglais
└── backend/                  # Django REST (9 applications)
    ├── config/               # Paramètres, URLs, WSGI
    ├── apps/                 # Comptes, RH et fonctions communes
    ├── requirements.txt      # Dépendances épinglées
    └── manage.py             # Commandes Django
```

```mermaid
flowchart LR
    B[Navigateur] --> F[Frontend React / Vite]
    F -->|proxy /api en développement| A[Backend Django REST]
    A --> P[(PostgreSQL)]
```

Le proxy Vite relaie `/api` au backend tout en gardant une seule origine dans le navigateur ; le cookie de renouvellement HttpOnly, SameSite=Lax, reste ainsi utilisable.

## Prérequis

- Node.js 20.19+ ou 22.12+ (Vite 8 ; `package.json` ne déclare pas `engines`).
- Python 3.10+ (Django 5.2).
- PostgreSQL installé.

## Installation et lancement en développement

### PostgreSQL

Dans `psql` administrateur :

```sql
CREATE USER hr_user WITH PASSWORD 'change-me';
CREATE DATABASE hr_db OWNER hr_user;
```

### Backend

Depuis la racine :

```powershell
cd backend
py -3 -m venv env
env\Scripts\activate
```

Le dépôt n’a ni `requirements/dev.txt` ni `.env.example`. Il contient `requirements.txt` :

```powershell
python -m pip install -r requirements.txt
Set-Content .env 'DJANGO_SECRET_KEY=change-me'
Add-Content .env 'DJANGO_DEBUG=True'
Add-Content .env 'DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1'
Add-Content .env 'DATABASE_URL=postgresql://hr_user:change-me@localhost:5432/hr_db'
Add-Content .env 'FRONTEND_URL=http://localhost:5173'
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Remplacez la clé d’exemple par une valeur aléatoire avant tout usage partagé. Le serveur écoute sur `http://127.0.0.1:8000` ; `createsuperuser` attribue le rôle `ADMIN`.

### Frontend

Dans un autre terminal :

```powershell
cd frontend
npm install
npm run dev
```

Ouvrez `http://localhost:5173`. Le proxy `/api` cible `http://127.0.0.1:8000`.

Pour initialiser les données de paie fictives : `cd backend`, puis `python manage.py seed_demo_payroll`.

## Variables d’environnement

`.env.example` est absent. Cette table reprend les variables lues dans `backend/config/settings.py` ; les variables facultatives ont un défaut dans ce fichier.

| Variable | Rôle | Exemple | Obligatoire |
|---|---|---|---|
| `DJANGO_SECRET_KEY` | Clé Django | `change-me` | Oui |
| `DJANGO_DEBUG` | Mode debug | `True` | Non (False) |
| `DJANGO_ALLOWED_HOSTS` | Hôtes autorisés | `localhost,127.0.0.1` | Non |
| `DATABASE_URL` | Connexion PostgreSQL | `postgresql://hr_user:change-me@localhost:5432/hr_db` | Oui pour PostgreSQL |
| `TRUSTED_PROXY_COUNT` | Nombre de reverse proxies | `0` | Non |
| `CONTRACT_ALERT_DAYS` | Délai alerte contrat | `30` | Non |
| `ATTENDANCE_CORRECTION_WINDOW_DAYS` | Fenêtre de correction | `30` | Non |
| `CORS_ALLOWED_ORIGINS` | Origines CORS | `http://localhost:5173` | Non |
| `CSRF_TRUSTED_ORIGINS` | Origines CSRF | `http://localhost:5173` | Non |
| `FRONTEND_URL` | URL frontend/reset | `http://localhost:5173` | Non |
| `EMAIL_BACKEND` | Backend e-mail | `django.core.mail.backends.console.EmailBackend` | Non |
| `EMAIL_HOST`, `EMAIL_PORT` | SMTP | `localhost`, `587` | Non |
| `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` | Identifiants SMTP | `change-me` | Non |
| `EMAIL_USE_TLS` | TLS SMTP | `True` | Non |
| `DEFAULT_FROM_EMAIL` | Expéditeur | `RH <no-reply@localhost>` | Non |
| `LOG_LEVEL` | Niveau de journal | `INFO` | Non |
| `SECURE_SSL_REDIRECT` | Redirection HTTPS en production | `True` | Non |
| `SECURE_HSTS_SECONDS` | Durée HSTS | `31536000` | Non |

Le frontend n’a pas de variable d’environnement de configuration ; l’API utilise `/api`.

## Rôles et permissions

Les permissions effectives sont contrôlées côté serveur (`apps/accounts/permissions.py`).

| Rôle | Capacités constatées |
|---|---|
| `ADMIN` | Utilisateurs, audit et opérations RH réservées au personnel ; `createsuperuser` crée ce rôle. |
| `HR` | Gestion des employés, organisation, contrats, présences, congés et paie démo ; sans accès aux endpoints utilisateurs/audit réservés à ADMIN. |
| `EMPLOYEE` | Espace personnel et ressources autorisées par endpoint ; les permissions de lecture/écriture varient selon le ViewSet. |

Plusieurs endpoints autorisent la lecture à tout utilisateur actif et réservent les écritures à ADMIN/HR. Les routes utilisateurs sont ADMIN uniquement.

## Documentation de l’API

Les endpoints sont sous `/api/v1/` : `auth/`, `users/`, `employees/`, `departments/`, `positions/`, `contracts/`, `attendance/`, congés, paie, bulletins, audit et tableaux de bord. Les routeurs ajoutent les opérations déclarées par les ViewSets.

- Schéma OpenAPI : `http://127.0.0.1:8000/api/v1/schema/`
- Swagger : `http://127.0.0.1:8000/api/v1/docs/`
- Redoc non configuré.

Le gestionnaire DRF produit `{ error: { code, message, status, details } }`. Les erreurs 404/500 hors DRF sont aussi JSON.

## Scripts utiles

Dans `frontend/` : `npm run dev`, `npm run build`, `npm run typecheck`, `npm run lint`, `npm run preview` (scripts présents dans package.json).

Dans `backend/` : `python manage.py check`, `migrate`, `createsuperuser`, `runserver`.

Commandes trouvées sous `management/commands/` : `python manage.py seed_demo_payroll` (données fictives) et `python manage.py mark_missing_absences` (absences manquantes, planification quotidienne possible si nécessaire). `close_expired_contracts.py` est placé dans `apps/contracts/managements/commands/` ; Django attend `management/commands/`, donc ce fichier n’est pas détecté comme commande à cet emplacement.

## Internationalisation

Le français sert de clé source ; les traductions anglaises sont réparties dans `frontend/src/i18n/locales/en*.ts`, le dictionnaire français dans `fr.ts`. Le sélecteur FR | EN conserve le choix dans `localStorage` (`hr.language`), sinon prend la langue du navigateur et revient au français. Le mécanisme utilise i18next/react-i18next.

Pour ajouter une phrase, prendre le texte français comme clé et ajouter l’anglais au dictionnaire `en*.ts`. Pour ajouter une langue, créer son dictionnaire et étendre type, liste et initialisation dans `src/i18n/index.ts`, ainsi que le sélecteur.

## Sécurité

- JWT d’accès 15 minutes, refresh d’un jour avec rotation et révocation.
- Refresh dans un cookie HttpOnly, SameSite=Lax, limité au chemin auth ; Secure hors debug.
- Limites : login 5/min, refresh 10/min, demande reset 3/heure, confirmation 5/heure.
- Contrôles de rôle, authentification et compte actif côté serveur.
- Audit sans mots de passe ; journal technique doté d’un filtre de masquage des données sensibles.

## Dépannage

- Vite et Node ancien : installer Node 20.19+ ou 22.12+.
- `column … does not exist` : `python manage.py migrate` dans backend.
- 502/504 ou impossibilité de joindre le serveur : vérifier Django port 8000 et la cible du proxy Vite.
- Activation PowerShell refusée : utiliser la commande `Set-ExecutionPolicy` ci-dessus.
- `@hookform/resolvers` et `@tanstack/react-table` sont déclarés avec des plages de versions ; aucune raison de conflit ou épingle exacte n’est présente dans le dépôt.

## Conventions de contribution

Commits Conventional Commits en anglais ; code et commentaires en anglais ; interface française avec traduction anglaise. Avant commit, lancer `npm run typecheck`, `npm run lint` et `npm run build` depuis `frontend/`.


