# USPolis Admin Wiki

Welcome! USPolis is split across two repositories:

- **[Backend](Backend)** — [USPolis-Admin-Backend](https://github.com/PCS-Poli-USP/USPolis-Admin-Backend), the FastAPI + SQLModel/PostgreSQL API
- **[Frontend](Frontend)** — [USPolis-Admin-Frontend](https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend), the React/Vite SPA

## Pages

- [Setup the environment](Setup-the-enviroment) — local dev setup for both repos
- [Backend](Backend) — backend architecture, route tiers, permissions, layering
- [Frontend](Frontend) — frontend architecture, routing, state, conventions
- [Database and Models](Database-and-Models) — full schema reference (tables, columns, relationships), split into [Buildings & Scheduling](Buildings-and-Scheduling), [Academic & Curriculum](Academic-and-Curriculum), [Users & Permissions](Users-and-Permissions), [Forum, Feedback & Ops](Forum-Feedback-and-Ops), and [Data Types](Data-Types)
- [Deploy](Deploy) — how each repo ships to production
- [Backup](Backup) — production database backup setup (pgBackrest/rclone/msmtp/cron)

Note: the frontend repo also ships its own end-user-facing docs site (Vitepress, deployed to `/docs` in production) covering how to *use* USPolis Admin. This wiki is for contributors working on the code itself.
