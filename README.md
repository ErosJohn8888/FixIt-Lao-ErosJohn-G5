# FixIT Repair Management System

FixIT is a Django application for repair-shop staff to manage customers,
devices, repair requests, diagnoses, work performed, inventory, payments, and
device pickups.

## Deployment

- **Deployment URL:** Add the public HTTPS URL after deploying from `main`.
- **GitHub repository:** <https://github.com/ErosJohn8888/FixIt-Lao-ErosJohn-G5>
- **Hosting:** Render web service with Supabase PostgreSQL. The root
  `render.yaml` configures the service to deploy from `main`; Render requires
  the Supabase PostgreSQL connection URI as the `DATABASE_URL` secret when the
  Blueprint is created.
- **Test accounts:** Create a Staff account through public registration and a
  Manager account with `python manage.py createsuperuser` in the Render Shell.
  Record the actual login and test-only password here after creating them; do
  not use personal or reused passwords.

  | Role | Login email | Test-only password |
  | --- | --- | --- |
  | Staff | Pending deployment | Pending account creation |
  | Manager | Pending deployment | Pending account creation |

- **Sample data:** Sign in as Staff and add a customer, device, and repair.
  Record a diagnosis, repair work, a part, and a payment so the repair workflow
  can be demonstrated. Manager accounts can review all repairs and reports.

### Render deployment steps

1. Create a Supabase project and copy its PostgreSQL connection URI from
   **Connect**. Use a session-pooler URI if direct connections are unavailable.
   Keep the URI private.
2. Follow the repository PR flow: merge the current PD3 work into `develop`,
   then update `deploy/production-settings` against the updated `develop`
   (rebase if needed) and open a PR into `develop`. After review, open a PR
   from `develop` into `main`. In Render, create a Blueprint from this
   repository and use `render.yaml`; it deploys `main`, not a feature branch.
3. When prompted, enter the Supabase URI as `DATABASE_URL`. Render generates
   `DJANGO_SECRET_KEY`; the Blueprint sets production mode and `DEBUG=False`.
   Render's service hostname is added to `ALLOWED_HOSTS` and
   `CSRF_TRUSTED_ORIGINS` automatically.
   For a custom domain, also set `DJANGO_ALLOWED_HOSTS` to its hostname and
   `DJANGO_CSRF_TRUSTED_ORIGINS` to its full `https://` origin in Render.
4. Wait for the build to finish. It installs dependencies, runs
   `collectstatic`, and applies database migrations before starting Gunicorn.
   Open the assigned HTTPS URL, then create the test accounts and sample
   records described above.
5. Test login, the repair workflow, static files, and an invalid URL in a
   private/incognito window. Update the deployment URL and test-account table
   above with the actual values before submission.

## Core feature: repair workflow

Staff can register a repair, follow it from intake through diagnosis and work,
record parts and payments, and close it when the device is picked up. Staff can
view and change repairs they received; Managers can view and manage all repairs
and access repair/payment reports. Repair records are stored in the configured
database and linked to the staff member who received them.

Customers, devices, and parts are shared shop records that authenticated staff
use when managing repairs. The workflow validates required fields, unique
device serial numbers, non-negative costs, available part quantities, payment
balances, and the work/pickup prerequisites for advancing a repair.

## Requirements

- Python 3.12 or later
- PostgreSQL 15 or later for a shared/Supabase database (optional for local use)

## Local setup (PowerShell)

1. Create and activate a Python environment, then install dependencies:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

2. Start the server:

   ```powershell
   python manage.py runserver 127.0.0.1:8080
   ```

   With no database environment variables set, the app uses local SQLite in
   `db.sqlite3`. The `runserver` command applies pending migrations
   automatically before starting. Open <http://127.0.0.1:8080/>.

3. Register a Staff account through the sign-up page. To create a Manager
   account for local testing, create a superuser:

   ```powershell
   python manage.py createsuperuser
   ```

   Superusers have Manager access. A superuser can also promote another account
   to Manager in Django admin.

## Use Supabase/PostgreSQL

1. In Supabase, copy the PostgreSQL connection URI from the project's database
   connection settings. Do not use the REST URL or an anon/service-role API
   key. Use the session-pooler URI if direct connections are unavailable.
   Keep the database password private; URL-encode special characters in it.
2. In the PowerShell terminal where you will run Django, set the connection URI:

   ```powershell
   $env:DATABASE_URL = "paste-your-supabase-postgres-uri-here"
   ```

3. Run the server. Pending migrations are applied automatically:

   ```powershell
   python manage.py runserver 127.0.0.1:8080
   ```

   Environment variables are local to the current terminal. Set `DATABASE_URL`
   again in another terminal before running management commands such as
   `createsuperuser`.

## Standard account features

- Public Staff registration; Managers are assigned by an existing superuser.
- Email-and-password login and POST-only logout.
- Role-aware dashboard and Manager-only reports.
- Authenticated users can view and edit their own profile.

## Tests

Run the automated suite with the in-memory SQLite test database:

```powershell
python manage.py test --settings=campusconnect.test_settings
```

PostgreSQL-backed tests can be run with `python manage.py test` when
`DATABASE_URL` is configured and the database user can create test databases.
