# Week 08 — Assemble the improvement plan

**Member:** Praney  
**Course week:** 8  
**Reporting window:** 20–26 October 2026  
**Course checkpoint:** Improvement Plan – CE  
**Workstream:** Backend / API / integration

## Improvement-plan summary

The backend improvement plan focuses on risks visible in the supplied implementation rather than adding unsupported completion claims. The first priority is account ownership: registration currently creates a student account but does not verify that the registrant controls the email address. The second is controlled privileged-account onboarding: the public registration path correctly assigns only the student role, so society-admin and moderator access must remain an explicitly managed process.

The third priority is production separation. Demo account switching is guarded by demo mode, and the browser demo uses local PGlite storage; the documentation distinguishes that mode from the server-backed PostgreSQL application. The fourth priority is integration confidence: the repository contains a PostgreSQL 16 CI workflow, while the available verification note records PGlite tests and does not report a completed CI/Docker/browser run.

## Technical outcome

The improvement plan records four bounded themes: email ownership, privileged account provisioning, separation of demo and server modes, and reproducible integration verification. These are documented as design priorities, not as changes already implemented.

## Verification boundary

No new code diff or external review result is included in the supplied Week 8 material. The record therefore describes the improvement plan and known limits only.
