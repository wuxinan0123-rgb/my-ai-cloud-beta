# MY AI V0.5.1 — Cloud Beta Candidate

MY AI is a personal AI secretary for one person at a time: personal memory, chat grounded in approved memories, a thinking profile, projects, tasks, daily briefing, reviewable learning proposals and permission/audit controls.

## V0.5.1: cloud beta hardening

- Security headers and no-store API responses are also applied to early 401/403 middleware responses.
- Authentication rate-limit bookkeeping is bounded under high-cardinality request keys.
- Expired sessions are cleaned during registration/login; failed tenant initialization rolls back the account record.
- Responsive UI copy now consistently identifies the cloud beta rather than the local prototype.
- Automated tests cover memory/task/project isolation, logout revocation and baseline security headers.

## V0.5: cloud beta foundation

- Email/password registration and login; password hashing uses PBKDF2-HMAC-SHA256.
- Random opaque sessions; only the SHA-256 digest is stored server-side. HttpOnly, SameSite=Lax cookies; Secure cookies enabled in production.
- Invite-only registration by default. Set `MYAI_INVITE_CODE` in the host's secret manager. Do not enable open registration for an invite-only beta.
- Per-user SQLite database files: every account's personal memories, messages, tasks, projects, profile and audit records live in a separate database file. Account/session registry is separate.
- Auth required for the app and all personal-data APIs; health check remains public.
- Basic auth rate limiting, same-origin checks for state-changing browser requests, and baseline security headers.
- Responsive web UI includes login/register screens and account logout.
- Dockerfile and Render blueprint include a persistent disk mount for account and user data.

## Deploy to Render

1. Put this project in a private Git repository and connect it to Render.
2. Create the service from `render.yaml`.
3. In Render environment variables, set a long random `MYAI_INVITE_CODE` and the model provider's `MODEL_API_KEY`. Keep both as secrets; never put them in frontend code or commit them.
4. Keep the persistent disk mounted at `/var/data`. Do not deploy multiple app instances with this SQLite-per-user beta build.
5. Confirm the public health endpoint returns `status=ok` and `version=0.5.1`, then register a test account and verify data isolation with a second account.
6. Configure a custom domain and confirm HTTPS before inviting users. `MYAI_COOKIE_SECURE=true` is required for production HTTPS.

The blueprint is a deployment template, not a completed deployment. A hosting account, repository connection, environment secrets and domain are still required.

## Run locally

Python 3.10+:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
# For local HTTP only, set MYAI_COOKIE_SECURE=false in .env.
# Set MYAI_INVITE_CODE to a private test code.
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

Open http://127.0.0.1:8000. Registration requires the invite code. Passwords must be at least 12 characters.

## Data and deployment constraints

- This is a single-instance, invite-only cloud beta candidate using SQLite files on a persistent disk. It is not a horizontally scalable multi-instance architecture.
- Backups, restore drills, monitoring/alerting, email verification, password reset, account deletion UI, admin console, abuse detection, and independent security review remain to be completed before a broad public launch.
- SQLite data files are not encrypted at rest by the application. Use encrypted provider disks/backups and restrict operator access.
- Do not store highly sensitive information in the beta. No independent penetration test has been completed.
- Model API credentials stay server-side. Without `MODEL_API_KEY`, chat falls back to a configuration notice and the non-AI briefing still works.
- AI-generated memory and profile changes remain review-first. The agent does not silently rewrite long-term memory or execute external actions.
- Do not add multiple Render instances to this SQLite build. Before scaling horizontally, migrate to PostgreSQL with explicit tenant IDs and transactional schema migrations.

## Main API routes

- `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`
- `GET /api/health` (public)
- Personal endpoints under `/api/` require a valid session.
- `GET /api/export` exports the current user's data.

The V0.4 feature set remains available after login. See the in-app sections for memory, projects, tasks, profile, growth feedback, and action audit.
