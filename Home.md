An independently modernized fork of the RealWorld **Conduit** example app — a Medium-style publishing platform (CRUD, JWT auth, pagination) rebuilt one file at a time rather than copied over wholesale, with dependencies and patterns brought up to current latest along the way. Not affiliated with the RealWorld project or the original repo author.

This wiki is a set of short pointers, not a duplicate of the real documentation — each page states one thing worth knowing and links to the authoritative source (`todo.md`, the issue/PR that did the work) rather than repeating it. For the full picture, start with [`README.md`](https://github.com/Terrence721/conduit-full#readme) and [`todo.md`](https://github.com/Terrence721/conduit-full/blob/main/todo.md) in the main repo.

**Status:** full stack complete — backend and frontend both done, TypeScript throughout, 236/236 backend tests passing, 249/249 frontend tests passing, 0 open CodeQL alerts, and the whole app verified running end to end against a real Postgres database. Two DRY/SOLID audits are complete: the 2026-09-07 production-code audit (20/20 findings fixed) and a 2026-09-18 test-file audit (10 of 11 findings fixed, 1 reviewed and deliberately rejected) — see `todo.md` for exact status.

## Backend

- [Models and Migrations](./⭐-Models-and-Migrations) — 4 models, 4 migrations, and the FK bugs `sequelize.sync({ alter: true })` was quietly papering over
- [Helpers](./⭐-Helpers) — bcrypt, custom errors, JWT signing/verification
- [Middleware](./⭐-Middleware) — auth, error handling, rate limiting
- [Controllers](./⭐-Controllers) — articles, comments, favorites, profiles, users
- [Routes](./⭐-Routes) — the `.ts`-requiring-`.ts` interop rules this repo had to work out the hard way

## Frontend

Built one file at a time, TypeScript from file one — config/tooling, helpers, shared types, all 16 planned API service modules, both context files (`AuthContext`, `FeedContext`), all 32 components, all 12 route pages, and the app entry point (`App.tsx`/`main.tsx`) are all done. No dedicated wiki page yet; see [`todo.md`](https://github.com/Terrence721/conduit-full/blob/main/todo.md) for the current file-by-file record.

## Process

- [TypeScript Migration](./⭐-TypeScript-Migration) — the scope decision that got reversed once, then the full retrofit
- [Testing Strategy](./⭐-Testing-Strategy) — real in-memory SQLite over hand-stubbed mocks, revert-and-confirm on every fix
- [Security Hardening](./⭐-Security-Hardening) — all 17 CodeQL alerts closed

## Elsewhere

- [GitHub Project board](https://github.com/users/Terrence721/projects/4)
- [Portfolio hub](https://terrence721.github.io/) — listed as a 4th project card; see this repo's own [`portfolio.html`](https://terrence721.github.io/conduit-full/portfolio.html) for the full case study
