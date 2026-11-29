# Event Registration System

A Django backend for publishing events and letting signed-in users register for,
view, and cancel their event registrations. SQLite is used by default so the
project works locally without a separate database server.

## Setup

Requires Python 3.10 or later.

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open `http://127.0.0.1:8000/admin/` to create events. Mark events as published
to make them visible through the public API.

## API

All request and response bodies use JSON. Event times are returned in ISO 8601
format. Login uses Django's session cookie and CSRF protection. For browser
clients, first call `GET /api/auth/csrf/`, then send the returned CSRF token in
the `X-CSRFToken` header for `POST` requests. Keep cookies enabled.

| Method | Endpoint | Authentication | Description |
| --- | --- | --- | --- |
| GET | `/api/auth/csrf/` | No | Get a CSRF token for browser clients |
| POST | `/api/auth/register/` | No | Create an account with `{"username": "...", "password": "...", "email": "..."}` |
| POST | `/api/auth/login/` | No | Log in with `{"username": "...", "password": "..."}` |
| POST | `/api/auth/logout/` | Session | Log out |
| POST | `/api/auth/forgot-username/` | No | Email a username reminder using `{"email": "..."}` |
| GET/POST | `/accounts/password_reset/` | No | Request a password-reset email |
| GET/POST | `/accounts/reset/{uidb64}/{token}/` | No | Set a new password using the emailed link |
| GET | `/api/events/` | No | List published events |
| GET | `/api/events/{event_id}/` | No | Get a published event |
| GET | `/api/registrations/` | Session | List the signed-in user's registrations |
| POST | `/api/registrations/` | Session | Register using `{"event_id": 1}` |
| GET | `/api/registrations/{registration_id}/` | Session | View one of the user's registrations |
| DELETE | `/api/registrations/{registration_id}/` | Session | Cancel one of the user's registrations |

Only published events are returned. Registration is allowed before an event
starts while spaces remain. A user can have one registration per event; after
cancellation, the same registration can be reactivated if the event is still
open and has available capacity. Users can only view or cancel their own
registrations.

## Configuration

For deployment, set `DJANGO_SECRET_KEY` to a secure secret, set `DJANGO_DEBUG=0`,
and set `DJANGO_ALLOWED_HOSTS` to a comma-separated list of hostnames. To send
recovery emails over SMTP, configure these environment variables before starting
the server:

```powershell
$env:EMAIL_HOST = "smtp.example.com"
$env:EMAIL_PORT = "587"
$env:EMAIL_HOST_USER = "your-smtp-username"
$env:EMAIL_HOST_PASSWORD = "your-smtp-password"
$env:EMAIL_USE_TLS = "1"
$env:DEFAULT_FROM_EMAIL = "noreply@example.com"
```

Do not commit real SMTP credentials to source control. If `EMAIL_HOST` is not
set, Django prints recovery emails to the server terminal for local development.
The staff login at `/admin/login/` has Django's built-in password-reset link;
attendees can request a reset at `/accounts/password_reset/`. Username reminders
are available through the API endpoint above. Recovery endpoints use generic
responses so they do not reveal which email addresses have accounts.
