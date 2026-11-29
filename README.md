# What is the VendorsApp?

It is an application for distribution companies so that they can connect their stock, vendors, clients, and generate orders with only one click, and being sure that the order comes with available product. In Costa Rica this process is really manual, and there are usually many problems with the orders, due to the fact that most of the vendors ask for unavailable products.

**Live URL:** https://abefelerieu2024ui.z1.web.core.windows.net

The services scale to zero, so if nobody used the app for a while, the first request can take up to a minute. The UI shows that the service is starting, and you try again. 

## Feature domains:

- **auth:** We have a login, which the users are already defined, because this should not be a public page. The login is in the sales service, and returns a signed token, that both services verify.
- **catalog:** The posibility to search by code and description and find the product you want, and shows the stock of active products with available stock. `services/catalog` is its own service, and has its own database.
- **sales:** Vendor can see the details of the order before generating it, and generates an order and relates the product, order, client, and vendor all in one. `services/sales` is its own service, and has its own database. When an order is confirmed, sales calls catalog over HTTP request to reserve stock.


The UI is a static page (`ui/`) that calls both services. The full description of the system is in `system.yaml`, and the API of each service in `services/<name>/openapi.yaml`.

To use the project you should have a github account to clone the repository, Docker Desktop and python 3.12 installed in your computer.

## Steps to use the application:

### 1. Clone the repository using:

```bash
git clone https://github.com/Toby2200/SDAD-VendorsApp.git
```

cd `SDAD-VendorsApp`

### 2. Create the .env file
 
Copy the example and change every value. Use strong passwords (upper case, lower case, numbers and symbols) and a long random `TOKEN_SECRET`. The `.env` is in `.gitignore`, so it is never committed.
 
```bash
copy .env.example .env
```
 
(Mac: `cp .env.example .env`)
 
### 3. Run everything with Docker Compose
 
```bash
docker compose up -d --build
```
 
This starts:
- `db`: SQL Server 2022, on port **14330** of your computer (so it does not clash with a local SQL Server on 1433).
- `db-init`: runs `db/init.sql` once. It creates `catalog_db` and `sales_db`, and one user per service that can only open its own database.
- `catalog` on http://localhost:8001 and `sales` on http://localhost:8002. When they start, each one applies its pending migrations and, if the tables are empty, generates the mock data.
- `ui` (nginx) on http://localhost:8080
### 4. Browse the url:
 
http://localhost:8080
 
To check the services: http://localhost:8001/health and http://localhost:8002/health should return `{"db":"ok","status":"ok","version":"local"}`.
 
To stop: `docker compose down`. The data stays in the `mssql-data` volume. To reset the data from the database: `docker compose down -v`.
 
To see what happens when one service is down: `docker compose stop catalog`. The login and the clients still work, the catalog page says that the catalog is not available, and confirming an order returns 503 without saving anything. `docker compose start catalog` to bring it back.
 
### 5. Run only one service
 
With Docker, only the database and one service:
 
```bash
docker compose up -d --build db db-init catalog
```
 
Or with python, against the database of compose. Create a virtual environment inside the service folder:
 
**Windows (Command Prompt):**
 
```bat
cd services\catalog
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
set DATABASE_URL=mssql://catalog_user:<CATALOG_DB_PASSWORD of your .env>@localhost:14330/catalog_db
set TOKEN_SECRET=<TOKEN_SECRET of your .env>
python app.py
```
 
**Mac (BASH):**
 
```bash
cd services/catalog
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
DATABASE_URL="mssql://catalog_user:<CATALOG_DB_PASSWORD>@localhost:14330/catalog_db" TOKEN_SECRET="<TOKEN_SECRET>" python app.py
```
 
Catalog runs on http://localhost:8001. For sales, use `services/sales`, `sales_user`, `sales_db`, and it runs on port 8002. Sales also uses `CATALOG_URL` (default `http://127.0.0.1:8001`); if catalog is not running, the checkout returns 503 and the rest works.
 

### Environment Variables:
| Variable | Service | Default | Description |
|---|---|---|---|
| `PORT` | both | 8001 / 8002 (the Docker image uses 8000) | Port the service listens on |
| `DATABASE_URL` | both | **secret, no default** | `mssql://user:password@host:port/database` |
| `TOKEN_SECRET` | both | **secret, no default** | Key to sign and verify the login tokens (the same in both) |
| `TOKEN_MAX_AGE_S` | both | 28800 | Seconds a token is valid (8 hours) |
| `ALLOWED_ORIGIN` | both | `http://localhost:8080` | The only origin allowed by CORS (the UI) |
| `APP_VERSION` | both | `dev` | Returned by `/health`; the pipeline puts the commit SHA |
| `DB_CONNECT_RETRIES` | both | 5 (10 on Azure) | Connection attempts, because the database may be waking up |
| `DB_RETRY_DELAY_S` | both | 3 | Base wait between attempts, it grows each attempt |
| `FLASK_DEBUG` | both | 0 | 1 = debug mode (only with `python app.py`) |
| `CATALOG_URL` | sales | `http://127.0.0.1:8001` | URL of catalog |
| `CATALOG_TIMEOUT_S` | sales | 2 (10 on Azure) | Seconds sales waits for catalog |

## The users or vendors are:

**Vendor 1:**
- email: `andres@test.com`
- password: `123456`

**Vendor 2:**
- email: `maria@test.com`
- password: `abcdef`

**Vendor 3 incative should not be able to enter:**
- email: `carlos@test.com`
- password: `password123`

## Tests and coverage

Now the tests run against a real SQL Server, the same as in Azure, and not using SQLite anymore. Before each test the tables are emptied and the mock data is inserted again, so results are the same. **They delete the data of the database you use**, so use the local one, never Azure.

With `docker compose up -d` running:
 
**Catalog:**
 
```bat
cd services\catalog
set DATABASE_URL=mssql://catalog_user:<CATALOG_DB_PASSWORD>@localhost:14330/catalog_db
set TOKEN_SECRET=test
python -m pytest -v --cov=database --cov=auth --cov=catalog --cov-report=term-missing
```
 
**Sales:**
 
```bat
cd services\sales
set DATABASE_URL=mssql://sales_user:<SALES_DB_PASSWORD>@localhost:14330/sales_db
set TOKEN_SECRET=test
python -m pytest -v --cov=database --cov=auth --cov=sales --cov-report=term-missing
```
 
Add `--cov-report=html` and open `htmlcov\index.html` to see which lines are not tested. The CI fails if the coverage of a service is under 70%.
 
In sales there is also a cross-seam test (`tests/test_cross_seam.py`). It starts a fake catalog as a real HTTP server, and checks that the token is forwarded, that no stock gives 409, that a slow or stopped catalog gives 503, and that the stock is released if saving the order fails.
 
For the lint: `pip install ruff==0.8.4` and `ruff check .` from the root of the repository.

## How the deployment works
 
There are two workflows in `.github/workflows/`:
 
- **`ci.yml`** runs on every push to a branch and every pull request: ruff, the tests of each service against a temporary SQL Server with coverage of at least 70%, the Docker build of both images, the validation of both `openapi.yaml`, and `system.yaml` against `system.schema.json`.
- **`cd.yml`** runs on every merge to `main`:
  1. Runs all the CI. If something fails, nothing is deployed.
  2. Builds both images and pushes them to GHCR: `ghcr.io/toby2200/sdad-vendorsapp-<service>:<commit sha>`.
  3. Logs in to Azure with OIDC (a managed identity, there is no Azure password in GitHub).
  4. Updates each Container App to the new image and puts the SHA in `APP_VERSION`. When the service starts, it applies its pending migrations.
  5. Calls `/health` of both services for up to about 6 minutes, until they answer `ok` with the new SHA. If not, the run fails.
  6. Writes `ui/js/config.js` with the Azure URLs and uploads `ui/` to the storage static website.
After the first setup, nothing is changed by hand in the portal. To deploy, I open a pull request and merge it to `main`.
 
## How to reproduce the first Azure setup
 
This is done only once, in **Azure Cloud Shell (Bash)**. All the commands are in **`infra/azure-setup.sh`**. It has no passwords: they are generated in the session and saved only as GitHub secrets.
 
1. **Subscription and region:** `az account set --subscription "Azure for Students"`, and choose a region allowed by the policy (`az policy assignment list`). I used `germanywestcentral`.
2. **Log in to GitHub CLI** (`gh auth login`), to save the secrets and variables.
3. **Register the providers** (`Microsoft.App`, `Microsoft.OperationalInsights`, `Microsoft.Sql`, `Microsoft.Storage`, `Microsoft.ManagedIdentity`) and **create the resource group** `rg-abefeler-ieu2024`.
4. **Storage for the UI:** storage account `abefelerieu2024ui` (Standard_LRS, TLS 1.2) with **static website** on (`index.html`). Its URL is the public URL and the `ALLOWED_ORIGIN` of both services.
5. **Azure SQL:** server `abefeler-ieu2024-sql` (TLS 1.2), firewall rule "Allow Azure services", and two **serverless** databases, `abefeler-ieu2024-catalog-db` and `abefeler-ieu2024-sales-db` (General Purpose, Gen5, 0.5 to 1 vCore, local backups, free offer with AutoPause). Then, with a temporary firewall rule for the Cloud Shell IP, create one user per database (`catalog_user`, `sales_user`) with only `db_ddladmin`, `db_datareader` and `db_datawriter`, delete the temporary rule, and save the passwords with `gh secret set CATALOG_DB_PASSWORD` and `SALES_DB_PASSWORD`.
6. **Container Apps:** generate `TOKEN_SECRET` (`gh secret set`), create the environment `abefeler-ieu2024-env` and both apps with a placeholder image, external ingress on port 8000, **min replicas 0 / max 1**, 0.25 vCPU / 0.5 GB. `DATABASE_URL` and `TOKEN_SECRET` are Container App secrets, and the rest are environment variables (sales also gets `CATALOG_URL` and `CATALOG_TIMEOUT_S=10`).
7. **Identity for the pipeline:** managed identity `abefeler-ieu2024-github` with **Contributor only on the resource group** and **Storage Blob Data Contributor** on the UI storage, and **federated credentials** that only trust GitHub tokens from the `main` branch of this repository.
8. **GitHub secrets and variables:** secrets `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` (plus the three passwords); variables `PREFIX`, `RESOURCE_GROUP`, `UI_STORAGE`, `CATALOG_URL`, `SALES_URL`.
9. **Reader** role on the resource group for the professors, and `gh auth logout`.
10. Merge to `main`: the first CD run deploys the real images. The GHCR packages are created private, so make both **public** once (GitHub → Packages → Package settings → Change visibility) and re-run the failed job.

## Project structure:

```
SDAD-VendorsApp/
├── README.md               # HERE
├── services/
│   ├── catalog/            # Domain: products, search, reserve and release stock
│   │   ├── app.py          # Entry point: migrations, seed, blueprint, /health, CORS
│   │   ├── catalog/        # routes and service
│   │   ├── auth/           # token verification (login_required)
│   │   ├── database/       # SQL Server connection, migration runner and seed data
│   │   ├── migrations/     # 001_create_products.sql
│   │   ├── tests/          # pytest tests + conftest.py
│   │   ├── Dockerfile
│   │   └── openapi.yaml
│   └── sales/              # Domain: login, clients, cart, checkout / orders
│       ├── app.py
│       ├── sales/          # routes, service and catalog_client (HTTP calls to catalog)
│       ├── auth/           # login and tokens
│       ├── database/
│       ├── migrations/     # 001_create_tables.sql, 002_add_active_to_clients.sql
│       ├── tests/
│       ├── Dockerfile
│       └── openapi.yaml
├── ui/                     # Static HTML + JS + CSS (js/config.js has the URLs of the services)
├── db/init.sql             # Only local: creates the two databases and users in compose
├── infra/azure-setup.sh    # First Azure setup (Cloud Shell)
├── .github/workflows/      # ci.yml and cd.yml
├── docker-compose.yml
├── system.yaml             # Description of the system (services, env vars, calls, Azure)
├── system.schema.json      # Schema given by the professor
├── ADR.md                  # Architecture Decision Records
└── AI_USAGE.md             # AI usage log
```

## Security incident log

- **2026-11-19 – Local database passwords committed.** Commits fe50520 and eac6161 contained the
  default passwords of the *local Docker* SQL Server users (`catalog_user`, `sales_user`) as fallback
  values in `database.py`. They were never used in Azure. **Action:** removed from the code in
  762736e (the password now comes only from the environment, with no default), rotated the local
  passwords in `.env`, and recreated the local database. Azure uses different passwords, stored only
  as GitHub Actions secrets.
  - **2026-11-17 – Default TOKEN_SECRET in code.** Commits 4b8834e and 7de00a8 had `dev-token-secret`
  as a fallback value in `auth/tokens.py`. It was only a local development default and was never used
  in Azure. **Action:** removed in 78f706c (2026-11-20); `TOKEN_SECRET` now has no default and the
  service does not start without it. The local value in `.env` is different, and Azure uses a random
  value generated in Cloud Shell and stored only as a GitHub secret, so the old value protects nothing.
- **Assignment 1 – Default Flask SECRET_KEY.** `dev-secret-key` was the default `SECRET_KEY` for the
  session cookie since b3ed5c0 (2026-09-29). The Assignment 1 monolith was never deployed. **Action:**
  removed from the code in d408fc4 (2026-11-18) when sessions were replaced by signed tokens; the
  current services do not use `SECRET_KEY`.
- **Demo users (not a leak).** The vendor emails and passwords in this README and in the seed data are
  intentionally public mock accounts so the app can be tested. They are not real users and do not
  give access to anything outside the app