# Library Management System (LMS) — Phase 1 Capstone

Full-stack web application for managing books, borrowers, and borrow/return
workflows. Built as the Phase 1 capstone for **AFDE Jan26** (Sharath).

> **Repository:** `AFDE_Jan26_Sharath_LMS`

## Project Information

A centralized digital platform that replaces manual notebooks and spreadsheets
for tracking library inventory and borrower activity. Phase 1 covers the
foundational full-stack application: REST API, persistent storage, CRUD,
search, and a responsive React UI. The architecture is intentionally modular so
later phases can layer analytics dashboards, recommendation systems, semantic
search, and authentication on top without restructuring.

### Features implemented

- Book management — add, view, edit, delete with ISBN validation
- Borrower management — add, view, edit, delete with email/phone validation
- Borrow workflow — issues a transaction, flips book to *Borrowed*
- Return workflow — closes the transaction, flips book to *Available*
- Multi-field search — keyword (any field) or specific filters on title, author, category, availability
- Dashboard with live statistics — totals, available vs. borrowed, by category, recent activity
- Structured 422 validation responses and 409 conflict responses (active-loan deletes, historical-ledger deletes, double-borrow, double-return)
- Borrowing-history preservation — books and borrowers cannot be hard-deleted once they have any transaction on file
- Auto-generated OpenAPI docs at `/docs` and `/redoc`

## Technology Stack

| Layer            | Technology                                  |
|------------------|---------------------------------------------|
| Frontend         | React 18, Vite, React Router, Axios, plain CSS |
| Backend          | FastAPI, Pydantic v2, SQLAlchemy            |
| Database         | SQLite (Phase 1)                            |
| API Testing      | Postman, Python `smoke_test.py`             |
| Version Control  | Git + GitHub                                |

## Repository Structure

```
AFDE_Jan26_Sharath_LMS/
├── backend/
│   ├── __init__.py
│   ├── main.py              # FastAPI app, CORS, exception handlers
│   ├── db.py                # SQLAlchemy engine + get_db (NOT database.py)
│   ├── models.py            # ORM models
│   ├── schemas.py           # Pydantic v2 schemas (Create / Update / Response)
│   ├── crud.py              # Data-access helpers
│   ├── smoke_test.py        # End-to-end API check
│   └── routers/
│       ├── books.py
│       ├── borrowers.py
│       ├── transactions.py
│       └── search.py
├── frontend/
│   ├── src/
│   │   ├── App.jsx          # Routes + nav
│   │   ├── main.jsx
│   │   ├── api.js           # Axios instance
│   │   ├── styles.css
│   │   ├── components/      # AvailabilityBadge, Alert, BookForm, BorrowerForm
│   │   ├── pages/           # Dashboard, Books, Borrowers, BorrowReturn, SearchPage
│   │   └── services/        # books, borrowers, transactions, search
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── .env.example
├── database/
│   └── schema.sql           # CREATE TABLE + indexes + seed data
├── docs/
│   ├── API.md               # Endpoint reference + curl examples
│   ├── LMS.postman_collection.json
│   ├── SCREENSHOTS.md
│   └── COMMIT_PLAN.md
├── screenshots/             # Captured UI + Postman screenshots go here
├── start_backend.ps1
├── start_frontend.ps1
├── requirements.txt
├── .gitignore
└── README.md
```

## Setup Instructions (Windows / PowerShell)

> Tested with **Python 3.14** and **Node 22.x** on Windows 11. `cmd.exe` is not
> required — everything runs through PowerShell.

### 1. Clone

```powershell
git clone <repo-url> AFDE_Jan26_Sharath_LMS
cd AFDE_Jan26_Sharath_LMS
```

### 2. Backend

```powershell
py -m pip install -r requirements.txt
py -m uvicorn backend.main:app --reload
```

The API will be available at **http://localhost:8000** with interactive docs
at **http://localhost:8000/docs**. The first run auto-creates `library.db`
in the project root and the seed inserts from `database/schema.sql` are
optional (the app works on an empty DB). To preload seed data:

```powershell
# SQLite must be installed locally; the bundled DB file works as well.
sqlite3 library.db ".read database/schema.sql"
```

### 3. Frontend

In a second PowerShell window:

```powershell
npm config set script-shell "powershell.exe"   # one-time, cmd is disabled
cd frontend
npm install
npm run dev
```

The UI will open at **http://localhost:5173**. Set `VITE_API_URL` in
`frontend/.env` if the backend runs anywhere other than
`http://localhost:8000`.

### 4. Smoke test

With the backend running:

```powershell
py backend\smoke_test.py
```

The script makes ~35 API calls covering every endpoint and exits non-zero on
any failure.

### 5. Helper scripts

`start_backend.ps1` and `start_frontend.ps1` in the project root wrap the
commands above for convenience.

## API Details

Full reference with curl examples lives in [`docs/API.md`](docs/API.md). Short
summary:

| Method | Endpoint                  | Purpose                                           |
|--------|---------------------------|---------------------------------------------------|
| GET    | `/books`                  | List books                                        |
| GET    | `/books/{id}`             | Retrieve one book                                 |
| POST   | `/books`                  | Create a book                                     |
| PUT    | `/books/{id}`             | Update a book                                     |
| DELETE | `/books/{id}`             | Delete a book (409 if active loan or any history) |
| GET    | `/books/stats`            | Total / available / borrowed / by category        |
| GET    | `/borrowers`              | List borrowers                                    |
| POST   | `/borrowers`              | Create borrower                                   |
| PUT    | `/borrowers/{id}`         | Update borrower                                   |
| DELETE | `/borrowers/{id}`         | Delete borrower (409 if active loan or any history) |
| POST   | `/borrow`                 | Borrow a book                                     |
| POST   | `/return`                 | Return a book                                     |
| GET    | `/transactions`           | List transactions (`?active_only=true` supported) |
| GET    | `/transactions/recent`    | Latest N transactions (default 5)                 |
| GET    | `/transactions/stats`     | Total / active / returned counts                  |
| GET    | `/search`                 | Search books by `q`, `title`, `author`, `category`, `available` |

Postman collection: [`docs/LMS.postman_collection.json`](docs/LMS.postman_collection.json).

### Example request/response

```bash
# Borrow a book
curl -X POST http://localhost:8000/borrow \
  -H "Content-Type: application/json" \
  -d '{"book_id": 1, "borrower_id": 2}'

# Response (201)
{
  "transaction_id": 4,
  "book_id": 1,
  "borrower_id": 2,
  "borrow_date": "2026-05-16T10:30:00",
  "return_date": null,
  "book_title": "Clean Code",
  "borrower_name": "Ananya Rao"
}
```

### Error model

All 422 responses share the same flat shape so the frontend can render them
identically:

```json
{
  "detail": "Validation failed",
  "errors": [
    { "field": "category", "message": "category must be one of: ['Biography','Children',...]" }
  ]
}
```

## Database

`database/schema.sql` contains the authoritative DDL plus seed rows (10
books, 4 borrowers, 3 transactions including one open loan). SQLAlchemy
also calls `Base.metadata.create_all` at startup so the API runs even
without the seed file.

Schema summary:

- **books**(book_id PK, title, author, category, isbn UNIQUE, availability_status)
- **borrowers**(borrower_id PK, borrower_name, email UNIQUE, phone)
- **transactions**(transaction_id PK, book_id FK, borrower_id FK, borrow_date, return_date)

Indexes: title, author, category on books; name on borrowers; book_id,
borrower_id, return_date on transactions.

## Screenshots

See [`docs/SCREENSHOTS.md`](docs/SCREENSHOTS.md) for the capture checklist.
Place captured images under `screenshots/`.

## Commit Plan

The 3-day commit cadence is in [`docs/COMMIT_PLAN.md`](docs/COMMIT_PLAN.md).
Daily meaningful commits are required by the rubric — no last-day bulk
uploads.

## Evaluation Coverage

| Criterion              | Weight | Where it's covered                                        |
|------------------------|--------|-----------------------------------------------------------|
| Frontend Development   | 20%    | `frontend/` — Vite + React Router, 5 pages, forms, validation |
| Backend API Development| 25%    | `backend/` — FastAPI, Pydantic v2, layered routers, CORS  |
| Database Integration   | 15%    | `database/schema.sql`, SQLAlchemy models + relationships  |
| CRUD Functionality     | 15%    | Full CRUD on books + borrowers; borrow/return ledger      |
| Search Functionality   | 10%    | `/search` with `q`, `title`, `author`, `category`, `available` |
| Code Quality & Structure | 10%  | Modular packages, schema/CRUD/router separation, comments |
| Documentation          | 5%     | `README.md`, `docs/API.md`, Postman, screenshots guide    |

## Future-Phase Hooks

- **Authentication** — `borrower` table is the natural user pivot; add a hashed `password` column + JWT middleware.
- **Analytics** — `transactions` already records both timestamps and can power lent-per-day / popular-category dashboards.
- **Semantic search** — swap `/search` for a vector-store backed handler (the route signature is stable).
- **AI recommendations** — borrower → category affinity is one join away.

## License

For educational use as part of the AFDE capstone program.
