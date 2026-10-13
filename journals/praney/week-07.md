# Week 07 — Verify and package the first prototype

**Member:** Praney  
**Course week:** 7  
**Reporting window:** 13–19 October 2026  
**Course checkpoint:** Prototype (with Report Submission) – MST  
**Workstream:** Backend / API / integration

## Contribution summary

The service layer centralizes the campus dashboard and write actions. It covers profile updates, society follows, event creation and cancellation, attendee lookup, RSVP, candidate discovery, reciprocal connection requests, messaging, blocking and moderation reports. The service uses parameterized SQL values and database transactions for state-changing actions.

Event registration locks the event row before checking capacity. Society administrators can manage only their own society’s events. Discovery excludes the current user, users with a different intent, and blocked or already-processed profiles. A mutual match is stored using a canonical ordered user pair. A message is allowed only for a participant in an existing, unblocked match.

The ranking baseline uses Jaccard similarity over interests combined with common event attendance. The supplied formula weights interest similarity at 80% and common-event overlap at 20%, with the event contribution capped at three shared events.

## Prototype verification record

The supplied project README records 41 automated service/HTTP/database tests passing with PGlite’s PostgreSQL engine on 14 October 2026. It also records successful TypeScript checking and both standard and demo builds. The test sources cover migration idempotency, role restrictions, RSVP capacity, reciprocal matching, blocking, moderation visibility, session behavior and HTTP input handling.

The same verification note explicitly does not claim a native PostgreSQL 16 GitHub Actions run, Docker execution or a browser walkthrough. The workflow is configured to run against PostgreSQL 16, but configuration is not evidence of a completed workflow run.

## Outcome

The backend service, tests and prototype documentation are preserved as the supplied implementation snapshot. Verification statements are limited to the results recorded in that snapshot.
