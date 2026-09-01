# Week 01 — Define the backend boundary and MVP scope

**Member:** Praney  
**Course week:** 1  
**Reporting window:** 1–7 September 2026  
**Course checkpoint:** Introduction and Pleasantries  
**Workstream:** Backend / API / integration

## Contribution summary

The backend workstream covers the Node.js JSON API, authentication and sessions, server-side business rules, discovery ranking, API integration, automated tests, setup/CI and report assembly. It is separated from Adeshwar’s frontend work and Naman’s PostgreSQL schema and data work.

The prepared implementation uses a React/TypeScript client with a Node.js API and PostgreSQL persistence. The server derives the acting user from the authenticated session rather than trusting a user ID supplied in a request body. Society-head actions are scoped to the administrator’s own society, and connection/chat actions depend on reciprocal consent.

## Scope boundaries

The prepared baseline covers account access, profile and society interactions, event operations, people discovery, mutual connections, messaging, blocking and moderation reports. Email ownership verification, OTP, WebSocket messaging, push notifications and deployment-scale evaluation are not represented as implemented capabilities in the supplied source.

## Verification boundary

This entry records the backend allocation and the scope visible in the supplied project packet. It does not claim an individual commit, pull request, meeting, or runtime test for this reporting window. The source implementation snapshot is documented separately in the packet and is not treated as proof of historical activity on each reporting date.

## Outcome

The backend responsibilities and the MVP boundary are stated consistently with the project’s supplied architecture and API artifacts.
