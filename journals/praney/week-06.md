# Week 06 — Prepare API business rules and HTTP integration

**Member:** Praney  
**Course week:** 6  
**Reporting window:** 6–12 October 2026  
**Course checkpoint:** Progress Monitoring  
**Workstream:** Backend / API / integration

## Contribution summary

The supplied authentication module hashes passwords with Node.js `scrypt` using a random salt and compares derived values with `timingSafeEqual`. Session tokens are generated randomly; only their SHA-256 hashes are stored in the database. The session cookie is configured as `HttpOnly`, `SameSite=Strict`, scoped to `/`, and given a seven-day lifetime. Expired sessions are removed when a new session is created.

Registration validates the email and password shape and assigns the new account the `student` role. Demo login is guarded by an explicit demo-mode option and only accepts seeded demo identifiers. The source does not implement email ownership verification.

The database adapter uses a PostgreSQL connection pool and wraps write workflows in transactions with rollback on failure. The migration helper stores a checksum for the initial schema and refuses to silently accept a modified already-applied migration.

## Technical observations

The session token is not stored in plaintext in the database, and the request body does not supply the authenticated actor. Registration cannot self-select a privileged role. These are visible safeguards in the supplied code, not claims about a production deployment or an external security audit.

## Verification boundary

This summary is based on `auth.mjs`, `db.mjs` and `migrate.mjs`. It does not claim a fresh local database run or a successful deployment during this reporting window.
