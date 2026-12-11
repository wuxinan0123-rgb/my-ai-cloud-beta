# MY AI Cloud Beta Release Checklist

## Before first invite
- [ ] Deploy from the reviewed private repository.
- [ ] Confirm the deployed build identifies itself as MY AI V0.5.1 and the health endpoint reports the expected version.
- [ ] Confirm persistent disk is mounted at `/var/data`.
- [ ] Set a high-entropy invite code and model API key in the hosting secret manager.
- [ ] Verify HTTPS and `MYAI_COOKIE_SECURE=true`.
- [ ] Test registration, login, logout, session expiry and wrong-password handling.
- [ ] Create two test accounts; verify that memories, chat, tasks, projects, exports and audit data do not cross accounts.
- [ ] Verify unauthenticated access to `/api/memories`, `/api/chat` and `/api/export` returns 401.
- [ ] Verify cross-origin state-changing requests are rejected.
- [ ] Verify backups and perform a restore drill.
- [ ] Review privacy notice, terms, retention and deletion process.

## Known V0.5 limitations
- Single service instance only; SQLite per-user files on persistent storage.
- No email verification, password reset, account deletion workflow or admin console.
- No application-level encryption for user database files.
- In-memory rate limits reset on restart and are not shared across instances.
- No independent security audit or penetration test.
- Model provider errors and quota limits need operational monitoring.

## Release decision
Do not invite external testers until all required checks above pass. Do not describe the product as generally available or production-hardened.
