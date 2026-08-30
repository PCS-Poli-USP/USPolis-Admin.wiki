# Data Types

Shared enums used across the models above (action types, class/event types, recurrence, week day, etc.).

Part of the [Database and Models](Database-and-Models) reference. See also: [Buildings & Scheduling](Buildings-and-Scheduling) · [Academic & Curriculum](Academic-and-Curriculum) · [Users & Permissions](Users-and-Permissions) · [Forum, Feedback & Ops](Forum-Feedback-and-Ops).

## Table of contents

- [ActionType](#actiontype)
- [AudiovisualType](#audiovisualtype)
- [ClassType](#classtype)
- [EventType](#eventtype)
- [MonthWeek](#monthweek)
- [Recurrence](#recurrence)
- [ReservationStatus](#reservationstatus)
- [ReservationType](#reservationtype)
- [SubjectType](#subjecttype)
- [WeekDay](#weekday)

### ActionType
```mermaid
---
title: USPolis - ActionType
---
erDiagram
    ActionType {
        string ALLOCATE
        string DEALLOCATE
    }
```
### AudiovisualType
```mermaid
---
title: USPolis - AudiovisualType
---
erDiagram
    AudiovisualType {
        string TV
        string PROJECTOR
        string NONE
    }
```
### ClassType
```mermaid
---
title: USPolis - ClassType
---
erDiagram
    ClassType {
        string PRACTIC
        string THEORIC
        string VINCULATED_THEORIC
        string VINCULATED_PRACTIC
    }
```
### EventType
```mermaid
---
title: USPolis - EventType
---
erDiagram
    EventType {
        string TALK
        string WORKSHOP
        string SELECTION_PROCESS
        string OTHER
    }
```
### MonthWeek
```mermaid
---
title: USPolis - MonthWeek
---
erDiagram
    MonthWeek {
        string FIRST
        string SECOND
        string THIRD
        string LAST
    }
```
### Recurrence
```mermaid
---
title: USPolis - Recurrence
---
erDiagram
    Recurrence {
        string DAILY
        string WEEKLY
        string BIWEEKLY
        string MONTHLY
        string CUSTOM
    }
```
### ReservationStatus
```mermaid
---
title: USPolis - ReservationStatus
---
erDiagram
    ReservationStatus {
        string PENDING
        string APPROVED
        string DENIED
        string CANCELLED
        string DELETED
    }
```
### ReservationType
```mermaid
---
title: USPolis - ReservationType
---
erDiagram
    ReservationType {
        string EXAM
        string MEETING
        string EVENT
    }
```
### SubjectType
```mermaid
---
title: USPolis - SubjectType
---
erDiagram
    SubjectType {
        string BIANNUAL
        string FOUR_MONTHLY
        string POSTGRADUATE
        string OTHER
    }
```
### WeekDay
```mermaid
---
title: USPolis - WeekDay
---
erDiagram
    WeekDay {
        string MONDAY
        string TUESDAY
        string WEDNESDAY
        string THURSDAY
        string FRIDAY
        string SATURDAY
        string SUNDAY
    }
```
