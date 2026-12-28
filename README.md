# Noted: notes that stay in sync

A full-stack notes app. Write a note in one tab and it appears in every other tab and device you are signed in on, with no refresh.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-18-20232A?logo=react) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-4-000000?logo=express) ![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socketdotio) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white) ![Tests](https://img.shields.io/badge/tests-25-0d766e)

![Noted dashboard with coloured notes, search, dates and tags](docs/images/overview.webp)

## What it does

- Rich text notes with Work, Personal and Ideas tags and six colours
- Search, with filters by tag and date range
- Live updates across tabs and devices
- Import up to 100 notes at once, and export to JSON or Markdown
- Accounts, so each person sees only their own notes

## Engineering highlights

- **Layered backend.** Routes, controllers, services and repositories are separate, so each layer can be tested alone.
- **Live updates stay private.** A socket connects only with a valid JWT and joins a room for that one user.
- **Input is checked, then cleaned.** Zod validates each request, and note HTML is sanitised before it is stored.
- **Safe imports.** An import runs in one MySQL transaction and rolls back if any step fails.
- **Protected accounts.** Passwords are hashed with bcrypt, and sign-in attempts are rate limited.

```mermaid
flowchart LR
    A[React app] -- REST + JWT --> B[Routes and Zod checks]
    B --> C[Controller]
    C --> D[Service]
    D --> E[Repository]
    E --> F[(MySQL)]
    D -- note changed --> G[Socket.IO room for that user]
    G --> A
```

## Run it locally

You need Node.js and MySQL.

```bash
git clone https://github.com/MFarhan32/cohort-10-mern-17836-muhammad.git
cd cohort-10-mern-17836-muhammad
mysql -u root -p < database/schema.sql

# Backend: http://localhost:5000
cd backend
npm install
cp .env.example .env     # set DB_PASSWORD and a long JWT_SECRET
npm run dev

# Frontend, in a second terminal: http://localhost:3000
cd frontend
npm install
cp .env.example .env
npm start
```

## API

Every `/api/notes` route needs a signed-in user.

| Method | Route | What it does |
| --- | --- | --- |
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Sign in |
| GET | `/api/auth/me` | Current profile |
| POST | `/api/auth/logout` | Sign out |
| GET | `/api/notes` | List, search and filter notes |
| POST | `/api/notes` | Create a note |
| POST | `/api/notes/import` | Import several notes |
| GET, PUT, DELETE | `/api/notes/:id` | Read, update or delete a note |

## Tests

```bash
cd backend && npm test && npm run typecheck    # 17 tests
cd frontend && npm test                        # 8 tests
```

## Project structure

| Path | What is in it |
| --- | --- |
| `backend/src` | API, business rules, database access and sockets |
| `backend/tests` | Mocha, Chai and Sinon tests |
| `frontend/src` | Pages, components and API clients |
| `frontend/src/__tests__` | React Testing Library tests |
| `database/schema.sql` | Tables and indexes |

## Author

[Muhammad Farhan](https://github.com/MFarhan32), BS Computer Science, COMSATS University Islamabad, Lahore Campus. Built as my project in the 10PShine Cohort 10 MERN training, with changes reviewed through pull requests.
