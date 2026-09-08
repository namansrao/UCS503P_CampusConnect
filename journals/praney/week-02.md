# Week 02 — Prepare architecture and project scaffolding

**Member:** Praney  
**Course week:** 2  
**Reporting window:** 8–14 September 2026  
**Course checkpoint:** Group formation, Practise Project Pitch, Accommodate Outliers  
**Workstream:** Backend / API / integration

## Contribution summary

The supplied application scaffold identifies the main runtime and build tools: React and React DOM for the interface, Vite for development and builds, TypeScript for static checking, Node.js for the server, and PostgreSQL through the `pg` package. PGlite is included for the browser demonstration path.

The package scripts separate the development server, production build, demo build, API start, database migration, automated tests and TypeScript checking. The package declares Node.js 22.13 or newer. This keeps the server-backed app and the browser demo as distinct run modes rather than treating the local demo as a production database.

## Architecture observations

The scaffold supports a shared React client with a JSON API boundary. Database access is kept on the server for the PostgreSQL deployment; the browser demonstration uses PGlite as a local PostgreSQL-compatible engine. The server owns authenticated identity and role checks.

## Verification boundary

The packet contains the package manifest, lockfile and TypeScript/Vite configuration. The existence of build and test scripts is not itself a record that they were run during this week. Runtime and build results are summarized only where the supplied verification note records them.

## Outcome

The project scaffold and execution modes are documented in a form that can be reviewed and copied into the shared repository.
