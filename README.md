# DecodeLabs | Project 3 — Database Integration

Part of the **DecodeLabs Internship Program (2026)** — Full Stack Development Track.

This repo will contain the database layer for the DecodeLabs Intern Portal.
Connects to the backend API to replace in-memory storage with persistent data.

> 🚧 Work in progress — coming in Project 3.

---

## What it will do

- Store users and project data in a real database
- Replace the in-memory arrays currently in `backend/server.js`
- Support full CRUD operations (Create, Read, Update, Delete)

---

## Planned tech

- SQLite (simple file-based database, good for local development)
- `better-sqlite3` or `sqlite3` npm package

---

## Planned files

```
database/
  schema.sql        Table definitions
  db.js             Database connection and query helpers
  package.json      Dependencies
```

---

*DecodeLabs Internship — 2026*
