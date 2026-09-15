# Week 03 — Prepare the technical elevator pitch

**Member:** Praney  
**Course week:** 3  
**Reporting window:** 15–20 September 2026  
**Course checkpoint:** Elevator Pitch  
**Workstream:** Backend / API / integration

## Technical overview

Campus Connect uses a Node.js JSON API to connect the React/TypeScript interface to PostgreSQL-backed application data. The server identifies the current user from an opaque cookie session. The API exposes health and authentication routes plus a campus dashboard and action endpoint.

The backend enforces role boundaries for student and society-administrator actions. Students can update their own profile, follow societies, RSVP to events and discover eligible students. A society administrator can manage only events belonging to the administrator’s own society. Moderator-only report resolution is kept separate from student access.

People discovery uses shared interests and common event attendance as an explainable ranking baseline. A single like does not create a connection: the backend creates a match only after reciprocal likes. Messaging is limited to members of an unblocked match.

## Technical decision

The API remains the authority for identity, permissions and transactional rules. The client can request an action, but it cannot appoint a different acting user by sending another user ID in the request body.

## Verification boundary

This is a concise explanation of the supplied API and implementation model. The reporting window ends on 20 September because the examination period begins on 21 September; no separate test run, presentation attendance or evaluator response is claimed here.

## Outcome

The backend elevator-pitch content is captured as an architecture and behavior summary, without claiming a recorded presentation result.
