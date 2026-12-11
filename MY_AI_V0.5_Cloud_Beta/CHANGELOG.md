# Changelog

## V0.5.0 — Cloud beta candidate
- Added invite-only account registration and email/password login.
- Added PBKDF2 password hashing and opaque server-side sessions.
- Isolated each user's personal data in a separate SQLite database file.
- Protected personal APIs and app access behind authentication.
- Added same-origin checks, auth rate limits, secure cookie configuration and baseline security headers.
- Added responsive login/register UI and logout control.
- Added Docker and Render deployment templates with persistent storage.
- Added cloud beta release checklist and privacy notice draft.
- Retained V0.4 memory, projects, tasks, thinking profile, growth proposals and action audit features.

## Known limitations
- Single instance only; no horizontal scaling.
- No email verification, password reset, self-service account deletion, admin console or app-level encryption.
- Backups, monitoring, budget controls and independent security review still need completion.


## V0.5.1 — Cloud beta hardening
- Apply baseline security headers and API no-store caching to authentication and middleware rejection responses.
- Bound in-memory authentication rate-limit state.
- Clean expired sessions on account registration/login and roll back user creation if tenant DB initialization fails.
- Correct frontend status copy for the cloud beta.
- Expand automated tenant-isolation and session/security-header tests.
