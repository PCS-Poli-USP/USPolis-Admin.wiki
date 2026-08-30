# Buildings & Scheduling

Buildings, classrooms, calendars, classes, events, exams, meetings, reservations, schedules and occurrences — the core allocation/booking domain.

Part of the [Database and Models](Database-and-Models) reference. See also: [Academic & Curriculum](Academic-and-Curriculum) · [Users & Permissions](Users-and-Permissions) · [Forum, Feedback & Ops](Forum-Feedback-and-Ops) · [Data Types](Data-Types).

## Table of contents

- [AllocationLog](#allocationlog)
- [Building](#building)
- [Calendar](#calendar)
- [CalendarHolidayCategoryLink](#calendarholidaycategorylink)
- [Class](#class)
- [ClassCalendarLink](#classcalendarlink)
- [Classroom](#classroom)
- [Event](#event)
- [Exam](#exam)
- [ExamClassLink](#examclasslink)
- [Holiday](#holiday)
- [HolidayCategory](#holidaycategory)
- [InstitutionalEvent](#institutionalevent)
- [IntentionalConflict](#intentionalconflict)
- [Meeting](#meeting)
- [Occurrence](#occurrence)
- [OccurrenceLabel](#occurrencelabel)
- [Reservation](#reservation)
- [Schedule](#schedule)
- [Solicitation](#solicitation)

### AllocationLog

```mermaid
---
title: USPolis - AllocationLog
---
erDiagram
    AllocationLog {
        int id PK	"Not Null [x]"
        string modified_by	"Not Null [x]"
        datetime modified_at	"Not Null [x]"
        ActionType	action	"Not Null [x]"
        string old_classroom	"Not Null [x]"
        string old_building	"Not Null [x]"
        string new_classrom	"Not Null [x]"
        string new_building	"Not Null [x]"
        int schedule_id FK	"Not Null [x]"
    }
    AllocationLog }o--|| Schedule : "Schedule allocation logs"
```
### Building

```mermaid
---
title: USPolis - Building
---
erDiagram
    Building {
        int id	PK "Not Null [x]"
        string name UK "Not Null [x]"
        int created_by_id	FK "Not Null [ ]"
        datetime updated_at "Not Null [x]"
        int main_group_id	FK "Not Null [ ]"
    }
    Building |o--o| Group : "Building main group"
    Building }o--o| User : "Building creator"
```
### Calendar

```mermaid
---
title: USPolis - Calendar
---
erDiagram
    Calendar {
        int id	PK	"Not Null [x]"
        string name	"Not Null [x]"
        int year	"Not Null [x]"
        int created_by_id FK	"Not Null [x]"
        UNIQUE(name-year) unique_calendar_name_for_year	"UniqueConstraint"
    }
    Calendar }o--|| User : "User calendars"
```
### CalendarHolidayCategoryLink

```mermaid
---
title: USPolis - CalendarHolidayCategoryLink
---
erDiagram
    CalendarHolidayCategoryLink {
        int calendar_id PK, FK	"Not Null [x]"
        int holiday_category_id PK, FK	"Not Null [x]"
    }
    HolidayCategory ||--o{ CalendarHolidayCategoryLink : "HolidayCategory calendars"
    Calendar ||--o{ CalendarHolidayCategoryLink : "Calendars categories"
```
### Class

```mermaid
---
title: USPolis - Class
---
erDiagram
    "Class" {
        int id PK	"Not Null [x]"
        int subject_id FK "Not Null [x]"
        string code	"Not Null [x]"
        string[] professors "Not Null [x]"
        date start_date	"Not Null [x]"
        date end_date	"Not Null [x]"
        int vacancies	"Not Null [x]"
        bool air_conditionating	"Not Null [x]"
        bool accessibility	"Not Null [x]"
        AudiovisualType audiovisual	"Not Null [x]"
        bool ignore_to_allocate	"Not Null [x]"
        bool full_allocated	"Not Null [x]"
        datetime updated_at	"Not Null [x]"
        UNIQUE(code-subject-id)	unique_class_code_for_subject	"UniqueConstraint"
    }
    "Class" }o--|| Subject : "Class subject"
```
### ClassCalendarLink

```mermaid
---
title: USPolis - ClassCalendarLink
---
erDiagram
    ClassCalendarLink {
        int calendar_id PK, FK	"Not Null [x]"
        int holiday_category_id PK, FK	"Not Null [x]"
    }
    Calendar ||--o{ ClassCalendarLink : "Calendar classes"
    "Class" ||--o{ ClassCalendarLink : "Class calendars"
```
### Classroom

```mermaid
---
title: USPolis - Classroom
---
erDiagram
    Classroom {
        int id PK	"Not Null [x]"
        int building_id FK	"Not Null [x]"
        string name		"Not Null [x]"
        int capacity		"Not Null [x]"
        int floor		"Not Null [x]"
        bool accessibility		"Not Null [x]"
        AudiovisualType audiovisual		"Not Null [x]"
        bool air_conditioning		"Not Null [x]"
        bool reservable		"Not Null [x]"
        bool remote		"Not Null [x]"
        string observation		"Not Null [x]"
        datetime updated_at		"Not Null [x]"
        int created_by_id FK		"Not Null [x]"
        UNIQUE(name-building) unique_classroom_name_for_building  "UniqueConstraint"
     }
    Building ||--o{ Classroom : "building classrooms"
    User ||--o{ Classroom : "User classrooms"
```
### Event

```mermaid
---
title: USPolis - Event
---
erDiagram
    Event {
        int id PK	"Not Null [x]"
        int reservation_id	FK	"Not Null [x]"
        EventType type	"Not Null [x]"
        string link	 "Not Null [ ]"
    }
    Event |o--|| Reservation : "Event specialization"
```
### Exam

```mermaid
---
title: USPolis - Exam
---
erDiagram
    Exam {
        int id PK	"Not Null [x]"
        int reservation_id	FK	"Not Null [x]"
        int subject_id	FK	"Not Null [x]"
    }
    Exam }o--|| Subject : "Exam subject"
    Exam |o--|| Reservation : "Exam specialization"
```
### ExamClassLink

```mermaid
---
title: USPolis - ExamClassLink
---
erDiagram
    ExamClassLink {
        int exam_id PK,FK	"Not Null [x]"
        int class_id PK,FK	"Not Null [x]"
    }
    Exam ||--o{ ExamClassLink : "Exam classes"
    "Class" ||--o{ ExamClassLink : "Class exams"
```
### Holiday

```mermaid
---
title: USPolis - Holiday
---
erDiagram
    Holiday {
        int id	PK	"Not Null [x]"
        string name	"Not Null [x]"
        date date	"Not Null [x]"
        int category_id	FK	"Not Null [x]"
        int created_by_id FK	"Not Null [x]"
        UNIQUE(date-category_id) unique_holiday_date_for_category	"UniqueConstraint"
    }
    Holiday }o--|| HolidayCategory : "Category holidays"
    Holiday }o--|| User : "User holidays"
```
### HolidayCategory

```mermaid
---
title: USPolis - HolidayCategory
---
erDiagram
    HolidayCategory {
        int id PK	"Not Null [x]"
        string name	"Not Null [x]"
        int year	"Not Null [x]"
        int created_by_id FK	"Not Null [x]"
        UNIQUE(name-year) unique_holiday_category_name_for_year	"UniqueConstraint"
    }
    HolidayCategory }o--|| Calendar : "Calendar categories"
    HolidayCategory }o--|| User : "User holidays categories"
```
### InstitutionalEvent

```mermaid
---
title: USPolis - InstitutionalEvent
---
erDiagram
    InstitutionalEvent {
        int id	PK	"Not Null [x]"
        string title "Not Null [x]"
        string description	"Not Null [x]"
        string category		"Not Null [x]"
        datetime	start	"Not Null [x]"
        datetime	end	"Not Null [x]"
        string*	location	"Not Null [ ]"
        string* building	"Not Null [ ]"
        string* classroom	"Not Null [ ]"
        string*	external_link	"Not Null [ ]"
        int likes	"Not Null [x]"
        datetime	created_at	"Not Null [x]"
    }
```
### IntentionalConflict

```mermaid
---
title: USPolis - IntentionalConflict
---
erDiagram
    IntentionalConflict {
        int id PK	"Not Null [x]"
        int first_occurrence_id	FK	"Not Null [x]"
        int second_occurrence_id FK	"Not Null [x]"
        UNIQUE(first-second-id) unique_occurrence_pair "UniqueConstraint"
    }
    IntentionalConflict }o--|| Occurrence : "Intentional Conflict"
    IntentionalConflict }o--|| Occurrence : "Intentional Conflict"
```
### Meeting

```mermaid
---
title: USPolis - Meeting
---
erDiagram
    Meeting {
        int id PK	"Not Null [x]"
        int reservation_id	FK	"Not Null [x]"
        string link	 "Not Null [ ]"
    }
    Meeting |o--|| Reservation : "Meeting specialization"
```
### Occurrence

```mermaid
---
title: USPolis - Occurrence
---
erDiagram
    Occurrence {
        int		id	PK	"Not Null [x]"
        time	start_time	"Not Null [x]"
        time	end_time	"Not Null [x]"
        date	date	"Not Null [x]"
        int*	classroom_id FK	"Not Null [ ]"
        int		schedule_id	FK	"Not Null [x]"
    }
    Occurrence }o--|| Schedule : "occurrence schedule"
    Occurrence }o--o| Classroom : "occurrence classroom"
```
### OccurrenceLabel

```mermaid
---
title: USPolis - OccurrenceLabel
---
erDiagram
    OccurrenceLabel {
        int	id	PK	"Not Null [x]"
        int	occurrence_id FK,UK	"Not Null [x]"
        string	label	"Not Null [x]"
    }
    OccurrenceLabel |o--|| Occurrence : "occurrence label"
```
### Reservation

```mermaid
---
title: USPolis - Reservation
---
erDiagram
    Reservation {
        int id PK	"Not Null [x]"
        string title	"Not Null [x]"
        ReservationType type	"Not Null [x]"
        string reason	"Not Null [ ]"
        datetime updated_at  "Not Null [x]"
        AudiovisualType audiovisual	"Not Null [x]"
        int created_by_id FK	"Not Null [x]"
        ReservationStatus status	"Not Null [x]"
    }
    User ||--o{ Reservation : "User reservations"
```
### Schedule

```mermaid
---
title: USPolis - Schedule
---
erDiagram
    Schedule {
        int id PK	"Not Null [x]"
        int* class_id FK	"Not Null [ ]"
        int* reservation_id FK	"Not Null [ ]"
        int* classroom_id	FK	"Not Null [ ]"
        date start_date	"Not Null [x]"
        date end_date	"Not Null [x]"
        time start_time	"Not Null [x]"
        time end_time	"Not Null [x]"
        WeekDay*	week_day	"Not Null [ ]"
        bool	allocated	"Not Null [x]"
        Recurrence	recurrence	"Not Null [x]"
        MonthWeek*	month_week	"Not Null [ ]"
        bool	all_day	"Not Null [x]"
    }
    Schedule }|--o| "Class" : "Class schedules"
    Schedule ||--o| Reservation : "Reservation schedule"
    Schedule }o--o| Classroom : "Schedule classroom"
```
### Solicitation

```mermaid
---
title: USPolis - Solicitation
---
erDiagram
    Solicitation {
        int id	PK	"Not Null [x]"
        int capacity	"Not Null [x]"
        bool required_classroom	"Not Null [x]"
        string closed_by	"Not Null [ ]"
        string deleted_by	"Not Null [ ]"
        datetime created_at	"Not Null [x]"
        datetime updated_at	"Not Null [x]"
        int solicited_classroom_id	FK	"Not Null [ ]"
        int building_id	FK	"Not Null [x]"
        int reservation_id	FK	"Not Null [x]"
        int user_id	FK	"Not Null [x]"
    }
    Solicitation }o--o| Classroom : "Solicited classroom"
    Solicitation }o--|| Building : "Building solicitations"
    Solicitation |o--|| Reservation : "Solicitation reservation"
    Solicitation }o--|| User : "User solicitations"
```
