# Hospital Management System (HMS) Wiki

Welcome to the wiki for the **IIT Hospital Management System**, a Flask + SQLite web application for managing hospital operations, doctor availability, appointments and patient treatment records.

## At a glance

| | |
|---|---|
| **Backend** | Python, Flask 3.0.0, Werkzeug 3.0.1 |
| **Frontend** | Jinja2 templates, Bootstrap 5.3 (CDN), custom CSS |
| **Database** | SQLite (`hospital.db`, auto-created) |
| **Roles** | Admin, Doctor, Patient |
| **Entry point** | `app.py` (runs on port 5000) |

## Table of contents

1. [Getting Started](#getting-started)
2. [User Roles and Features](#user-roles-and-features)
3. [Appointment Workflow](#appointment-workflow)
4. [Architecture](#architecture)
5. [Database Schema](#database-schema)
6. [Routes Reference](#routes-reference)
7. [Project Structure](#project-structure)
8. [Security Notes](#security-notes)
9. [Development Guide](#development-guide)
10. [FAQ](#faq)

## Quick start

```bash
git clone https://github.com/Sharanyagh2023/IITHospitalManagementSystem.git
cd IITHospitalManagementSystem
pip install -r requirements.txt
python app.py
# open http://localhost:5000
```

Default admin: `admin` / `admin123` (change this before any real use).

---

## Getting Started

### Prerequisites

- Python 3.7 or higher
- pip
- A modern web browser (Bootstrap is loaded from a CDN, so internet access is needed for styling)

### Installation

```bash
git clone https://github.com/Sharanyagh2023/IITHospitalManagementSystem.git
cd IITHospitalManagementSystem

# optional but recommended
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

`requirements.txt` pins:

```
Flask==3.0.0
Werkzeug==3.0.1
```

### Running

```bash
python app.py
```

The app starts in debug mode on `0.0.0.0:5000`. Visit <http://localhost:5000>.

### First run and the database

On startup `app.py` checks whether `hospital.db` exists and contains a `users` table. If not, `init_db()` creates all tables and seeds one admin account. The repository also ships a sample `hospital.db`; delete it if you want a clean database.

### Default credentials

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |

Doctors are created by the admin. Patients self-register at `/register`.

### First-use walkthrough

1. Log in as **admin**.
2. Open **Departments** and add specializations (for example Cardiology, Neurology).
3. Open **Doctors** and add a doctor with a username, password and specialization.
4. Log in as that doctor and open **Availability** to set time slots for the next 7 days.
5. Register a new patient at `/register` and log in.
6. As the patient, search for the doctor, open the profile and book a slot.
7. As the doctor, open the appointment, record diagnosis and prescription to complete it.
8. As the patient, view the result under **History**.

### Resetting

Stop the server and delete `hospital.db`. It is recreated, with the default admin, on next launch.

---

## User Roles and Features

### Admin (hospital staff)

A single admin account is seeded on first run. Admins cannot be created through the UI.

- **Dashboard** - totals of active doctors, active patients and all appointments, plus the 10 most recent appointments.
- **Doctors** - add (creates a user and doctor profile), update (name, specialization, email, phone) and remove (soft delete).
- **Appointments** - read-only list of every appointment with patient, doctor, specialization, date, time and status.
- **Search** - find patients (name, ID, email, phone), doctors (name or specialization) or specializations (name or description).
- **Departments** - add, rename/update and delete specializations.

### Doctor

Created by the admin; the admin supplies the initial username and password.

- **Dashboard** - up to 20 upcoming `Booked` appointments and the list of patients the doctor has seen or is booked with.
- **Appointments** - full history with any recorded diagnosis, prescription and notes.
- **Treatment** - for a given appointment, complete it (diagnosis and prescription required, notes optional) or cancel it. Re-opening a completed appointment updates the existing treatment record.
- **Patient history** - all appointments between this doctor and a chosen patient, with treatment details.
- **Availability** - choose from eight hourly slots (09:00, 10:00, 11:00, 12:00, 14:00, 15:00, 16:00, 17:00) for each of the next 7 days. Saving replaces all of the doctor's existing availability.

### Patient

Self-registers at `/register`.

- **Dashboard** - department list, upcoming booked appointments and the 10 most recent past appointments.
- **Search doctors** - by specialization and/or free text (doctor or department name).
- **Doctor profile** - contact details, specialization description and available slots; booking form.
- **Book** - pick an available date and time slot.
- **Appointments** - all appointments with status; cancel those still `Booked`.
- **History** - completed appointments with diagnosis, prescription and notes.
- **Profile** - edit name, age, gender, address, email and phone (username is fixed).

### Permission matrix

| Capability | Admin | Doctor | Patient |
|---|:-:|:-:|:-:|
| Register account | - | - | Yes |
| Manage doctors | Yes | - | - |
| Manage departments | Yes | - | - |
| View all appointments | Yes | - | - |
| Set availability | - | Yes | - |
| Book appointment | - | - | Yes |
| Cancel appointment | - | Yes (own) | Yes (own, Booked only) |
| Record treatment | - | Yes (own) | - |
| View own treatment history | - | - | Yes |
| View patient history | - | Yes (own encounters) | - |

---

## Appointment Workflow

### Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Booked: Patient books an available slot
    Booked --> Completed: Doctor records diagnosis + prescription
    Booked --> Cancelled: Patient or doctor cancels
```

Status values (enforced by a CHECK constraint): `Booked`, `Completed`, `Cancelled`.

### 1. Doctor publishes availability

On `/doctor/availability` the doctor ticks hourly slots for the next 7 days. Submitting **deletes all existing availability rows for that doctor and re-inserts the selection**.

### 2. Patient books

`POST /patient/book-appointment` validates in order:

1. `doctor_id`, date and time are all present.
2. No existing appointment for the same doctor/date/time with status `Booked` ("This time slot is already booked").
3. A matching row exists in `availability` ("This time slot is not available").
4. Inserts the appointment with status `Booked`.

The database also has `UNIQUE(doctor_id, appointment_date, appointment_time)` as a last line of defense against double booking.

### 3. Doctor treats the patient

On `/doctor/treatment/<id>` the doctor submits `complete` with diagnosis and prescription (both required, whitespace trimmed) and optional notes. In one transaction the appointment becomes `Completed` and a `treatments` row is inserted (or updated if one exists).

### 4. Cancellation

- **Patient:** only their own appointments in `Booked` status.
- **Doctor:** the `cancel` action on the treatment page sets `Cancelled` on the doctor's own appointment.

### 5. Records

Completed appointments appear in the patient's **History** with diagnosis, prescription and notes, and in the doctor's per-patient history.

### Known behavior to be aware of

- Booking does not remove the slot from `availability`; the `Booked` status check prevents double booking.
- Because of the table-level unique constraint, re-booking a slot whose earlier appointment was `Cancelled` passes the application check but fails at the database, and the user sees an "Error booking appointment" message. Making the constraint partial (`WHERE status = 'Booked'`) or reusing the cancelled row would fix this.
- The availability form shows only upcoming dates, but past availability rows are not purged.

---

## Architecture

HMS is a classic server-rendered monolith: a single Flask module (`app.py`) holds configuration, database setup, helpers, authorization and all routes. Pages are rendered with Jinja2 templates.

```
Browser  ->  Flask routes (app.py)  ->  query_db / get_db  ->  SQLite (hospital.db)
   ^                 |
   +---- Jinja2 templates (templates/**) + Bootstrap 5
```

### Key components in `app.py`

| Component | Purpose |
|---|---|
| `init_db()` | Creates the 7 tables with `CREATE TABLE IF NOT EXISTS` and seeds the admin user if no admin exists. |
| Startup check | Runs `init_db()` if `hospital.db` is missing or has no `users` table. |
| `get_db()` | Opens a SQLite connection with `row_factory = sqlite3.Row`, so rows behave like dicts. |
| `query_db(query, args, one)` | Opens a connection, executes, fetches, commits and closes. Returns a list, or a single row if `one=True`. Used for both reads and writes. |
| `login_required(role=None)` | Decorator factory. Redirects to `/login` if there is no session, and to `/dashboard` if the session role does not match. |

### Authentication and sessions

- Passwords are hashed with Werkzeug `generate_password_hash` and checked with `check_password_hash`.
- On login, `session['user_id']`, `session['username']` and `session['role']` are set (Flask signed cookie session).
- `/dashboard` redirects to the role-specific dashboard.
- `/logout` clears the session.

### Authorization

Role-based access is enforced per route with `@login_required('admin' | 'doctor' | 'patient')`. Per-record ownership is enforced inside queries, for example:

- Doctor treatment page filters on `a.doctor_id = <current doctor>`.
- Patient cancel filters on `patient_id = <current patient>` and `status = 'Booked'`.

### Data access pattern

Raw parameterized SQL (`?` placeholders) is used throughout, no ORM. Multi-statement operations that must be atomic (registration, adding a doctor, recording treatment) use `get_db()` directly with one commit; single statements use `query_db`.

### Soft deletes

Doctors are never physically removed. "Delete" sets `doctors.is_active = 0`, and listing queries filter on `is_active = 1`. This preserves appointment history. Departments, in contrast, are hard-deleted.

### Frontend

- `templates/base.html` is the layout with the navbar, flash messages and Bootstrap 5.3 (jsDelivr CDN).
- Role-specific pages live in `templates/admin/`, `templates/doctor/` and `templates/patient/`.
- Flash categories `success` and `error` are used for feedback.
- Custom styling is in `static/css/style.css`.

---

## Database Schema

SQLite database file: `hospital.db` (path set by `app.config['DATABASE']`). Tables are created in `init_db()` in `app.py`.

### Entity relationships

```
users 1---1 doctors   >---1 departments
users 1---1 patients
patients 1---* appointments *---1 doctors
appointments 1---0..1 treatments
doctors 1---* availability
```

```mermaid
erDiagram
    users ||--o| doctors : "user_id"
    users ||--o| patients : "user_id"
    departments ||--o{ doctors : "specialization_id"
    patients ||--o{ appointments : "patient_id"
    doctors ||--o{ appointments : "doctor_id"
    appointments ||--o| treatments : "appointment_id"
    doctors ||--o{ availability : "doctor_id"
```

### Tables

#### `users`
Login accounts for all roles.

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | autoincrement |
| username | TEXT | UNIQUE, NOT NULL |
| password | TEXT | NOT NULL, Werkzeug hash |
| role | TEXT | NOT NULL, CHECK in (`admin`, `doctor`, `patient`) |
| email | TEXT | |
| phone | TEXT | |
| created_at | TIMESTAMP | default current time |

#### `departments`
Medical specializations.

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| name | TEXT | UNIQUE, NOT NULL |
| description | TEXT | |
| created_at | TIMESTAMP | |

#### `doctors`

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| user_id | INTEGER | FK -> users.id, NOT NULL |
| name | TEXT | NOT NULL |
| specialization_id | INTEGER | FK -> departments.id |
| is_active | INTEGER | default 1; 0 = removed |

#### `patients`

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| user_id | INTEGER | FK -> users.id, NOT NULL |
| name | TEXT | NOT NULL |
| age | INTEGER | |
| gender | TEXT | |
| address | TEXT | |
| is_active | INTEGER | default 1 |

#### `appointments`

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| patient_id | INTEGER | FK -> patients.id |
| doctor_id | INTEGER | FK -> doctors.id |
| appointment_date | DATE | `YYYY-MM-DD` |
| appointment_time | TIME | `HH:MM` |
| status | TEXT | default `Booked`; CHECK in (`Booked`, `Completed`, `Cancelled`) |
| created_at | TIMESTAMP | |

Constraint: `UNIQUE(doctor_id, appointment_date, appointment_time)`.

> Because the unique constraint ignores `status`, a cancelled appointment still occupies its slot at the database level. See [Appointment Workflow](#appointment-workflow) and [Security Notes](#security-notes).

#### `treatments`
One record per completed appointment.

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| appointment_id | INTEGER | FK -> appointments.id |
| diagnosis | TEXT | required by the app when completing |
| prescription | TEXT | required by the app when completing |
| notes | TEXT | optional |
| created_at | TIMESTAMP | |

#### `availability`
Slots a doctor offers.

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| doctor_id | INTEGER | FK -> doctors.id |
| available_date | DATE | |
| available_time | TIME | |

Constraint: `UNIQUE(doctor_id, available_date, available_time)`.

### Notes

- SQLite does not enforce foreign keys unless `PRAGMA foreign_keys = ON` is issued per connection. The app does not issue it, so referential integrity is enforced only by application logic.
- Deleting a department that doctors reference will leave `specialization_id` dangling; those doctors display with no specialization (the queries use `LEFT JOIN`).

---

## Routes Reference

All routes are defined in `app.py`. "Login" means any authenticated user; otherwise the required role is shown.

### Public / auth

| Route | Methods | Access | Description |
|---|---|---|---|
| `/` | GET | Public | Landing page; redirects to dashboard if logged in |
| `/login` | GET, POST | Public | Form fields: `username`, `password` |
| `/register` | GET, POST | Public | Patient registration: `username`, `password`, `email`, `phone`, `name`, `age`, `gender`, `address` |
| `/logout` | GET | Public | Clears session |
| `/dashboard` | GET | Login | Redirects to role dashboard |

### Admin

| Route | Methods | Description |
|---|---|---|
| `/admin/dashboard` | GET | Statistics and recent appointments |
| `/admin/doctors` | GET, POST | POST `action` = `add`, `update` or `delete` |
| `/admin/appointments` | GET | All appointments |
| `/admin/search` | GET, POST | POST `search_type` = `patient`, `doctor` or `specialization`, plus `query` |
| `/admin/departments` | GET, POST | POST `action` = `add`, `update` or `delete` |

### Doctor

| Route | Methods | Description |
|---|---|---|
| `/doctor/dashboard` | GET | Upcoming appointments and patients |
| `/doctor/appointments` | GET | All own appointments with treatments |
| `/doctor/treatment/<appointment_id>` | GET, POST | POST `action` = `complete` (needs `diagnosis`, `prescription`, optional `notes`) or `cancel` |
| `/doctor/patient-history/<patient_id>` | GET | History with this doctor |
| `/doctor/availability` | GET, POST | POST fields `time_YYYY-MM-DD` (multi-value) for each of 7 days |

### Patient

| Route | Methods | Description |
|---|---|---|
| `/patient/dashboard` | GET | Upcoming and recent appointments, departments |
| `/patient/profile` | GET, POST | View/update profile |
| `/patient/search-doctors` | GET, POST | Params `specialization_id`, `search` |
| `/patient/doctor-profile/<doctor_id>` | GET | Doctor details and availability |
| `/patient/book-appointment` | POST | Fields `doctor_id`, `appointment_date`, `appointment_time` |
| `/patient/appointments` | GET | All appointments |
| `/patient/cancel-appointment/<appointment_id>` | GET | Cancels a `Booked` appointment owned by the patient |
| `/patient/history` | GET | Completed appointments with treatment |

### Access control behavior

- No session: flash "Please login to access this page" and redirect to `/login`.
- Wrong role: flash "Access denied. Insufficient permissions." and redirect to `/dashboard`.

---

## Project Structure

```
IITHospitalManagementSystem/
├── app.py                              # Flask app: config, DB init, helpers, all routes
├── requirements.txt                    # Flask==3.0.0, Werkzeug==3.0.1
├── hospital.db                         # SQLite database (auto-created; sample committed)
├── Hospital_Management_System_Report.docx   # Project report
├── README.md
├── static/
│   └── css/style.css                   # Custom styles
└── templates/
    ├── base.html                       # Layout, navbar, flash messages, Bootstrap CDN
    ├── index.html                      # Landing page
    ├── login.html
    ├── register.html                   # Patient registration
    ├── admin/
    │   ├── dashboard.html
    │   ├── doctors.html
    │   ├── appointments.html
    │   ├── search.html
    │   └── departments.html
    ├── doctor/
    │   ├── dashboard.html
    │   ├── appointments.html
    │   ├── treatment.html
    │   ├── patient_history.html
    │   └── availability.html
    └── patient/
        ├── dashboard.html
        ├── profile.html
        ├── search_doctors.html
        ├── doctor_profile.html
        ├── appointments.html
        └── history.html
```

### Template to route map

| Template | Route function |
|---|---|
| `admin/dashboard.html` | `admin_dashboard` |
| `admin/doctors.html` | `admin_doctors` |
| `admin/appointments.html` | `admin_appointments` |
| `admin/search.html` | `admin_search` |
| `admin/departments.html` | `admin_departments` |
| `doctor/dashboard.html` | `doctor_dashboard` |
| `doctor/appointments.html` | `doctor_appointments` |
| `doctor/treatment.html` | `doctor_treatment` |
| `doctor/patient_history.html` | `doctor_patient_history` |
| `doctor/availability.html` | `doctor_availability` |
| `patient/dashboard.html` | `patient_dashboard` |
| `patient/profile.html` | `patient_profile` |
| `patient/search_doctors.html` | `patient_search_doctors` |
| `patient/doctor_profile.html` | `patient_doctor_profile` |
| `patient/appointments.html` | `patient_appointments` |
| `patient/history.html` | `patient_history` |

Note: the `__pycache__/` folder and `hospital.db` are committed; consider adding them to `.gitignore`.

---

## Security Notes

HMS is an educational project. The items below are known limitations that should be addressed before any real deployment, especially because the app stores health information.

### What is done well

- Passwords are stored hashed (Werkzeug).
- All SQL uses parameterized queries, which protects against SQL injection.
- Role checks are applied on every non-public route, with ownership filters on doctor and patient records.
- Jinja2 auto-escaping is on by default for `.html` templates.

### Hardening checklist

| Area | Issue | Recommendation |
|---|---|---|
| Secret key | `app.secret_key = 'secret-key'` is hard-coded and public in the repo | Load from an environment variable; rotate it |
| Default admin | `admin` / `admin123` is documented publicly | Force a password change on first login or read initial credentials from env |
| Debug mode | `app.run(debug=True, host='0.0.0.0')` exposes the Werkzeug debugger on all interfaces | Disable debug and use a production server (gunicorn/waitress) |
| CSRF | State-changing forms have no CSRF tokens | Add Flask-WTF `CSRFProtect` |
| Cancel via GET | `/patient/cancel-appointment/<id>` changes state on GET | Change to POST with CSRF token |
| Session cookies | Default cookie flags | Set `SESSION_COOKIE_HTTPONLY`, `SESSION_COOKIE_SECURE`, `SESSION_COOKIE_SAMESITE` |
| Brute force | No login rate limiting or lockout | Add Flask-Limiter |
| Input validation | Age, phone, email and passwords are unvalidated; no password policy | Validate server-side |
| Foreign keys | `PRAGMA foreign_keys` is not enabled | Enable it per connection in `get_db()` |
| Error leakage | Exceptions are flashed to users (`str(e)`) | Log server-side, show a generic message |
| Committed data | `hospital.db` (with real hashes/data) and `__pycache__` are in git | Remove from the repo and add to `.gitignore` |
| Missing profile | Routes do `query_db(...)['id']` and raise if the user has no doctor/patient row | Handle `None` gracefully |
| Data protection | Medical data is unencrypted at rest | Consider encryption and audit logging if used beyond coursework |
| Dependencies | Flask 3.0.0 / Werkzeug 3.0.1 are pinned and may have newer security releases | Review and upgrade |

---

## Development Guide

### Local setup

Follow [Getting Started](#getting-started), then run `python app.py`. Debug mode auto-reloads on code changes.

### Adding a new feature

1. **Schema** - add `CREATE TABLE IF NOT EXISTS ...` to `init_db()`. Existing databases are not migrated automatically because `init_db()` only runs when the DB or the `users` table is missing. Either delete `hospital.db` or run the new `CREATE`/`ALTER` manually.
2. **Route** - add a function in `app.py` decorated with `@app.route(...)` and `@login_required('<role>')`.
3. **Query** - use `query_db(sql, params, one=...)` for single statements, or `get_db()` for multi-statement transactions.
4. **Template** - create it under `templates/<role>/` extending `base.html`.
5. **Navigation** - link to it from the role's navbar in `base.html` or the relevant dashboard.

### Code conventions observed

- Raw SQL with `?` placeholders only; never string-format user input into SQL.
- Form actions are multiplexed through a hidden `action` field (`add` / `update` / `delete`).
- User feedback via `flash(message, 'success' | 'error')`.
- Dates stored as `YYYY-MM-DD`, times as `HH:MM`.
- Redirect after POST.

### Ideas for improvement

- Split `app.py` into blueprints (`auth`, `admin`, `doctor`, `patient`) and a `db.py`.
- Move configuration (secret key, DB path) to environment variables.
- Add automated tests with `pytest` and Flask's test client.
- Add pagination to appointment lists.
- Allow configurable time slots and longer availability windows.
- Email or SMS reminders.
- Admin ability to reset passwords and manage patients.
- Fix the cancelled-slot rebooking issue noted in [Appointment Workflow](#appointment-workflow).
- Address items in [Security Notes](#security-notes).

### Contributing

1. Fork the repository and create a feature branch.
2. Make focused changes and test the affected role flows manually.
3. Open a pull request describing what changed and why.

### License

Created for educational purposes (see the README).

---

## FAQ

**How do I log in as admin?**
Use `admin` / `admin123`. The account is seeded the first time the database is initialized.

**How do I create a doctor account?**
Log in as admin, open **Doctors**, and use the add form. Doctors cannot self-register.

**Can patients register themselves?**
Yes, at `/register`. Registration always creates a `patient` role.

**Why can't a patient see any slots for a doctor?**
The doctor must first set availability under **Availability**. Slots exist only for the next 7 days.

**Why do I get "This time slot is not available"?**
The date/time is not in the doctor's availability list. Choose a listed slot.

**Why does rebooking a cancelled slot fail?**
The database unique constraint on (doctor, date, time) still includes the cancelled row. See [Appointment Workflow](#appointment-workflow).

**What happens when a doctor is deleted?**
They are deactivated (`is_active = 0`) and hidden from lists, but their history is preserved. Their login account still exists.

**How do I reset everything?**
Stop the app, delete `hospital.db`, and start it again.

**Which port does it use?**
5000. Change it in the last line of `app.py`.

**Does it need internet access?**
Only for Bootstrap, which is loaded from the jsDelivr CDN.

**Where can I find the full project report?**
`Hospital_Management_System_Report.docx` in the repository root.

