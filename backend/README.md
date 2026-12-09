# Seven Circle Property API (Backend)

FastAPI backend for the **Seven Circle Property** real estate and plot booking platform. It provides RESTful APIs for authentication, KYC document management, project and plot inventory, booking pipelines, payment audit trails, channel partner management, notifications, and audit logs.

---

## Tech Stack

- **Framework:** FastAPI (`>=0.115.0`) + Uvicorn (`>=0.30.0`)
- **Database:** PostgreSQL with SQLAlchemy 2.0 (`asyncpg` / `psycopg2-binary`)
- **Migrations:** Alembic (`>=1.13.0`)
- **Validation & Settings:** Pydantic v2 & `pydantic-settings`
- **Authentication & Security:** JWT (`python-jose`), `passlib[bcrypt]`, `cryptography`

---

## Project Structure

```text
backend/
├── alembic/                  # Database migration scripts & environment
│   ├── versions/
│   ├── env.py
│   └── script.py.mako
├── app/
│   ├── api/
│   │   ├── deps.py
│   │   └── v1/
│   │       ├── endpoints/    # Route handlers (auth, plots, bookings, etc.)
│   │       ├── api.py        # V1 API router aggregation
│   │       └── deps.py       # V1 dependencies (DB session, auth, etc.)
│   ├── core/
│   │   ├── config.py         # Environment & application settings
│   │   ├── constants.py      # Shared constants
│   │   ├── database.py       # Async SQLAlchemy engine & session setup
│   │   ├── exceptions.py     # Custom exception handlers
│   │   ├── logging.py        # Logging configuration
│   │   └── security.py       # Password hashing & JWT utilities
│   ├── db/                   # Database base class, session, initialization
│   ├── integrations/         # External service integrations
│   ├── models/               # SQLAlchemy ORM models
│   ├── utils/                # Helpers (audit, currency, ID generator, pagination)
│   └── main.py               # FastAPI app entrypoint, lifespan & seeding
├── tests/                    # Unit, integration, and e2e tests
├── uploads/                  # Local file storage (e.g., KYC documents)
├── alembic.ini               # Alembic configuration
├── requirements.txt          # Python dependencies
├── schema.sql                # Reference SQL schema
└── seed.sql                  # Reference seed SQL
```

---

## Getting Started

### 1. Prerequisites

- Python 3.10+
- PostgreSQL (running locally or accessible via network)

### 2. Installation

```bash
cd scp-realestate/backend

# Create and activate a virtual environment
python -m venv venv
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# Linux / macOS:
# source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Environment Configuration

Create a `.env` file in `scp-realestate/backend/` (settings are loaded from `backend/.env` via `app/core/config.py`).

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PROJECT_NAME` | `Seven Circle Property API` | Application title |
| `API_V1_STR` | `/api/v1` | Base prefix for v1 API routes |
| `SECRET_KEY` | *(change in production)* | JWT signing key (min 32 chars) |
| `ALGORITHM` | `HS256` | JWT algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `1440` | Access token lifetime (24h) |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `30` | Refresh token lifetime |
| `POSTGRES_SERVER` | `localhost` | PostgreSQL host |
| `POSTGRES_PORT` | `5432` | PostgreSQL port |
| `POSTGRES_USER` | `postgres` | PostgreSQL username |
| `POSTGRES_PASSWORD` | `1234` | PostgreSQL password |
| `POSTGRES_DB` | `scp_realestate` | Target database name |
| `DB_SCHEMA` | `app` | PostgreSQL schema name |
| `BACKEND_CORS_ORIGINS` | `["http://localhost:5173","http://localhost:3000"]` | Allowed CORS origins |
| `UPLOAD_DIR` | `./uploads` | Directory for uploaded files |
| `STORAGE_PROVIDER` | `local` | Storage backend (`local`) |

### 4. Running the Server

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Or run directly:

```bash
python -m app.main
```

Once running:
- **API Base URL:** `http://localhost:8000/api/v1`
- **Swagger UI:** `http://localhost:8000/docs`
- **ReDoc:** `http://localhost:8000/redoc`
- **Health Check:** `GET http://localhost:8000/health`

---

## Database Initialization & Seeding

On startup, the FastAPI `lifespan` handler in `app/main.py` automatically:
1. Creates the PostgreSQL schema (`app` by default) and all SQLAlchemy tables if they do not exist.
2. Seeds default roles (`super_admin`, `channel_partner`, `user`, `employee`, `customer`).
3. Seeds default accounts if not present:
   - **Super Admin:** `admin@example.com` / `admin123`
   - **Employee:** `employee@example.com` / `employee123`
4. Seeds a default project and sample plots if not present.

For schema migrations with Alembic:

```bash
alembic upgrade head
```

---

## API Endpoints (`/api/v1`)

| Prefix | Tag | Description |
| :--- | :--- | :--- |
| `/auth` | Authentication & KYC | Login, token refresh, registration, and KYC flows |
| `/admin/channel-partners` | Admin Channel Partners | Manage channel partners / brokers |
| `/documents` | KYC Document Storage | Upload and retrieve KYC documents |
| `/customers` | Customers Management | Customer records and management |
| `/plots` | Plots Management | Plot inventory, pricing, and availability |
| `/projects` | Projects Master Plans | Real estate projects and master plans |
| `/bookings` | Bookings Pipeline | Plot booking lifecycle and status |
| `/payments` | Payments Audit Trail | Payment records and tracking |
| `/notifications` | Notifications & Broadcasts | User notifications and broadcasts |
| `/audit-logs` | Audit Trail & Logs | System activity and audit logs |
