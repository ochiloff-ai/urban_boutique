# Urban Boutique POS

A point of sale system for a small fashion boutique. It has a web store, an admin dashboard, a cashier terminal and two Windows desktop apps. All parts use **one PostgreSQL database**.

I first built it as my university project (Application Development module, 2025/26). Later I cleaned it up for my portfolio.

| Storefront | Admin dashboard | Cashier terminal |
|---|---|---|
| ![Storefront](docs/screenshots/storefront.jpg) | ![Admin](docs/screenshots/admin.jpg) | ![Cashier](docs/screenshots/cashier.jpg) |

## Features

- **Storefront**: product list, search, category filter, product page, customer sign up / sign in
- **Admin**: add products and variants (size, color), categories, staff users, sales reports, low stock warning (< 5)
- **Cashier**: search products, cart, checkout
- **Safe checkout**: the sale runs in one database transaction (all or nothing). The desktop cashier also locks stock rows with `SELECT ... FOR UPDATE`, so two cashiers can't sell the last item twice
- **Passwords** are hashed with PBKDF2 (100 000 iterations, random salt)
- **Roles**: Admin and Sales Staff, checked on the server (`SessionAuth` filter)
- Log file for logins, stock changes and rollbacks
- **71 xUnit tests** (EF Core InMemory database)
- Docker + Railway deploy config

## Tech

C#, .NET 10, ASP.NET Core Web API, Entity Framework Core, PostgreSQL (Npgsql), WPF, HTML / CSS / JavaScript, xUnit, Docker

## Project structure

| Folder | What it is |
|---|---|
| `UrbanBoutiqueWeb/` | Main app: REST API (controllers) + web pages in `wwwroot/` |
| `UrbanBoutiqueAdmin/` | Admin desktop app (WPF): inventory, staff, reports |
| `UrbanBoutiqueCashier/` | Cashier desktop app (WPF) |
| `BoutiqueUrbanPOS/` | Small landing page about the project |
| `UrbanBoutique.Tests/` | Unit and integration tests |
| `docs/` | Pseudo code, test plan, screenshots |

## How to run (local)

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download) and PostgreSQL 14+.

1. Create the database:
   ```sql
   CREATE DATABASE urban_boutique;
   ```
   Tables and demo data are created on the first run.

2. Set your Postgres password. The default connection string uses `postgres / 1`. Change it in `UrbanBoutiqueWeb/appsettings.json` (web) and `App.config` (desktop apps), or set the `DATABASE_URL` / `URBAN_BOUTIQUE_DB` environment variable.

3. Run the web app:
   ```bash
   dotnet run --project UrbanBoutiqueWeb
   ```
   Open http://localhost:5005. Admin login: `admin` / `admin123` (only for local demo, change it with `ADMIN_PASSWORD`).

4. Desktop apps (Windows only):
   ```bash
   dotnet run --project UrbanBoutiqueAdmin
   dotnet run --project UrbanBoutiqueCashier
   ```

Or open `UrbanBoutique.sln` in Visual Studio.

## Run tests

```bash
dotnet test
```

Manual test cases are in [docs/TestPlan.md](docs/TestPlan.md).

---

## Deploy to Railway

### 1 — Create a new Railway project

1. Go to https://railway.app → **New Project** → **Deploy from GitHub repo**
2. Choose this repository (`urban_boutique`)
3. **No configuration needed** — Railway auto-detects the root `Dockerfile` and `railway.json`, which build only the `UrbanBoutiqueWeb` project. Leave *Root Directory* empty.

> If Railway tries to use its *Railpack* auto-builder and misdetects the stack (e.g. "PHP" error), this is because the Dockerfile wasn't picked up. Make sure you pulled the latest commit — the repo root now has `Dockerfile` and `railway.json` that explicitly tell Railway to use Docker.

### 2 — Add a PostgreSQL service

1. In the project dashboard → **+ New** → **Database** → **Add PostgreSQL**
2. Railway automatically creates a `DATABASE_URL` variable on the Postgres service
3. Open your web service → **Variables** → **Add Reference** → select the Postgres service → pick `DATABASE_URL`

The app auto-parses `DATABASE_URL` (format: `postgresql://user:pass@host:port/db`) into a valid Npgsql connection string and enables `SSL Mode=Require`.

### 3 — Set admin credentials (recommended)

Add these variables on the web service so the default admin password isn't `admin123` in production:

| Variable | Value |
|---|---|
| `ADMIN_USERNAME` | *(e.g. `roman`)* |
| `ADMIN_PASSWORD` | *(a strong password)* |

On first deploy the app seeds this user. If a user with `ADMIN_USERNAME` already exists but has an old-format password hash, it's automatically re-hashed with PBKDF2.

### 4 — Deploy

Railway will build the Dockerfile, provision Postgres, run migrations (via `EnsureCreated`) and start the app. A healthcheck endpoint at `/healthz` verifies readiness.

Open the generated Railway URL — you should see the storefront. Admin panel lives at `/admin`, cashier terminal at `/cashier`.

---

## Environment variables reference

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `DATABASE_URL` | ✅ on Railway | — | PostgreSQL URI (auto-provided by Railway) |
| `PORT` | no | `8080` | HTTP port (auto-provided by Railway) |
| `ADMIN_USERNAME` | no | `admin` | Seeded admin username |
| `ADMIN_PASSWORD` | no | `admin123` | Seeded admin password |
| `APP_URL` | no | auto | Public site URL (e.g. `https://urban-boutique.up.railway.app`). Used by `/api/config` so the frontend knows its canonical origin |
| `RAILWAY_PUBLIC_DOMAIN` | no | — | Auto-set by Railway. Used as fallback for `APP_URL` when not explicitly provided |
| `ASPNETCORE_ENVIRONMENT` | no | `Production` | Set to `Development` to disable forced HTTPS cookies |

Runtime config is exposed at **`GET /api/config`** (returns `{"appUrl":"...", "environment":"Production"}`), so the frontend can reach the public URL without hard-coding it.

For local development you can still use `ConnectionStrings:DefaultConnection` in `appsettings.json` — `DATABASE_URL` takes precedence when present.

---

## Security notes

- Passwords are hashed with PBKDF2 (100 000 iterations, 16-byte per-user salt, SHA-256).
- API endpoints use session cookies (`HttpOnly`, `SameSite=Lax`, `Secure` in production).
- Admin endpoints are gated by a `SessionAuth(Role="Admin")` filter — client-side role checks are only for UX.
- The storefront's `/api/cashier/products` endpoint is intentionally public (catalog browsing).
- Checkout runs in a database transaction. The desktop cashier also uses row-level `FOR UPDATE` locks to prevent overselling (the web checkout does not lock rows yet).

---

## Routes

| URL | Audience |
|---|---|
| `/` | Public storefront |
| `/product.html?id=X` | Single product detail page |
| `/login` | Customer & staff sign-in / sign-up |
| `/admin` | Admin dashboard (redirects to admin login if not signed in) |
| `/admin-login.html` | Dedicated admin sign-in page |
| `/cashier` | Cashier terminal |
| `/healthz` | Health check (returns `{"status":"ok"}`) |

---

## Next ideas

- Lock stock rows in the web checkout too (now only the desktop cashier does it)
- Product photos
- Sales report export to CSV

## Author

Ochilov Ilyosjon, [github.com/ochiloff-ai](https://github.com/ochiloff-ai)
