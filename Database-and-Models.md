# Database and Models

## Introduction

Here we find a documentation about how we use a database, what type of database and why, how is the data relationship on our project and other decisions made. Also we have a explanation of how we work, the rules and standards for migration etc. For ER diagrams we use [Lucid](https://lucid.app) to help us, again we uses [PostgreSQL](https://www.postgresql.org/) as our relational database.

## Database and a brief history

Initially the project used [MongoDB](https://www.mongodb.com/) as database,  MongoDB is a non-relational database oriented by documents, this approach works good until more requirements and features come, initially we are not interest on dealing with punctual reservations and only allocate intervals, the concept of recurrence doesn't exists and we work with events with start and end dates, also the concept of subject not exists, everything is saved as a big event with all data used on allocation. As the time comes up we need to deal with the concept of occurrences and schedules, calendars, reservations, so we need to refactoring the way the data are related.

The data are deeply related and we are using a non-relational database, so we concludes that we need to change to a relational database and PostgreSQL was choosen, this change was a huge refactoring so we also changes the stack used on backend (a history of this migration can be read at [backend wiki page](https://github.com/PCS-Poli-USP/USPolis-Admin/wiki/Backend)).

## Models and Relationship

Here the USPolis Entity Relationship Diagram, below is a explanation of every model that we use, we describes the columns, constrains, unique constrains, index, triggers etc. We also explains project rules and their consequences.

***Click on the image to zoom**
[![USPolis Diagrams - USPolis ER Diagram](https://github.com/user-attachments/assets/f5cf29e0-9aae-4434-9439-ce18b474355b)](https://github.com/user-attachments/assets/f5cf29e0-9aae-4434-9439-ce18b474355b)

The full model reference is split across the pages below (a single page with all ~50 models' diagrams turned out to be too much for GitHub's Mermaid renderer to render reliably, and wasn't very navigable anyway):

- **[Buildings & Scheduling](Buildings-and-Scheduling)** — buildings, classrooms, calendars, classes, events, exams, meetings, reservations, schedules and occurrences; the core allocation/booking domain.
- **[Academic & Curriculum](Academic-and-Curriculum)** — courses, curriculums and subjects; the academic-catalog side of the data, mostly sourced from USP's Júpiter/Janus crawlers.
- **[Users & Permissions](Users-and-Permissions)** — users, the legacy `Group`-based access model, and the new `Role`/`Permission` system replacing it.
- **[Forum, Feedback & Ops](Forum-Feedback-and-Ops)** — forum posts/comments, user feedback, bug reports, and operational logs.
- **[Data Types](Data-Types)** — shared enums used across the models above.

Each page is self-contained: a small table of contents, then one `### ModelName` section per table with its own (small, renders-fine) Mermaid `erDiagram` plus prose describing constraints and business rules. See [Backend](Backend) for the code-level layering (`server/models/database/`, repositories, etc.) these tables sit under.
