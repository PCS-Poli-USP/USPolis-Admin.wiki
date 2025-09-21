## Table of contents
<ol>
  <li><a href="#introduction">Introduction</a></li>
  <li><a href="#database-and-a-brief-history">Database and a brief history</a></li>
  <li><a href="#models-and-relationship">Models and Relationship</a>
  <details>
    <summary>List of models (32)</summary>
    <ol>
      <li type="1"><a href="#allocationlog">AllocationLog</a></li>
      <li type="1"><a href="#building">Building</a></li>
      <li type="1"><a href="#calendar">Calendar</a></li>
      <li type="1"><a href="#calendarholidaycategorylink">CalendarHolidayCategoryLink</a></li>
      <li type="1"><a href="#class">Class</a></li>
      <li type="1"><a href="#classcalendarlink">ClassCalendarLink</a></li>
      <li type="1"><a href="#classroom">Classroom</a></li>
      <li type="1"><a href="#comment">Comment</a></li>
      <li type="1"><a href="#event">Event</a></li>
      <li type="1"><a href="#exam">Exam</a></li>
      <li type="1"><a href="#examclasslink">ExamClassLink</a></li>
      <li type="1"><a href="#forumpost">ForumPost</a></li>
      <li type="1"><a href="#forumpostreactslink">ForumPostReactsLink</a></li>
      <li type="1"><a href="#forumpostreportlink">ForumPostReportLink</a></li>
      <li type="1"><a href="#group">Group</a></li>
      <li type="1"><a href="#groupclassroomlink">GroupClassroomLink</a></li>
      <li type="1"><a href="#groupuserlink">GroupUserLink</a></li>
      <li type="1"><a href="#holiday">Holiday</a></li>
      <li type="1"><a href="#holidaycategory">HolidayCategory</a></li>
      <li type="1"><a href="#institutionalevent">InstitutionalEvent</a></li>
      <li type="1"><a href="#intentionalconflict">IntentionalConflict</a></li>
      <li type="1"><a href="#meeting">Meeting</a></li>
      <li type="1"><a href="#mobileuser">MobileUser</a></li>
      <li type="1"><a href="#occurrence">Occurrence</a></li>
      <li type="1"><a href="#occurrencelabel">OccurrenceLabel</a></li>
      <li type="1"><a href="#reservation">Reservation</a></li>
      <li type="1"><a href="#schedule">Schedule</a></li>
      <li type="1"><a href="#solicitation">Solicitation</a></li>
      <li type="1"><a href="#subject">Subject</a></li>
      <li type="1"><a href="#subjectbuildinglink">SubjectBuildingLink</a></li>
      <li type="1"><a href="#user">User</a></li>
      <li type="1"><a href="#userbuildinglink">UserBuildingLink</a></li>
    </ol>
   </details>
  </li>
  <li><a href="#data-types">Data Types</a>
      <details>
      <summary>List of data types (10)</summary>
      <ol>
        <li type="1"><a href="#actiontype">ActionType</a></li>
        <li type="1"><a href="#audiovisualtype">AudiovisualType</a></li>
        <li type="1"><a href="#classtype">ClassType</a></li>
        <li type="1"><a href="#eventtype">EventType</a></li>
        <li type="1"><a href="#monthweek">MonthWeek</a></li>
        <li type="1"><a href="#recurrence">Recurrence</a></li>
        <li type="1"><a href="#reservationstatus">ReservationStatus</a></li>
        <li type="1"><a href="#reservationtype">ReservationType</a></li>
        <li type="1"><a href="#subjectype">SubjectType</a></li>
        <li type="1"><a href="#weekday">WeekDay</a></li>
      </ol>
     </details>
  </li>
</ol>

## Introduction

Here we find a documentation about how we use a database, what type of database and why, how is the data relationship on our project and other decisions made. Also we have a explanation of how we work, the rules and standards for migration etc. For ER diagrams we use [Lucid](https://lucid.app) to help us, again we uses [PostgreSQL](https://www.postgresql.org/) as our relational database.

## Database and a brief history

Initially the project used [MongoDB](https://www.mongodb.com/) as database,  MongoDB is a non-relational database oriented by documents, this approach works good until more requirements and features come, initially we are not interest on dealing with punctual reservations and only allocate intervals, the concept of recurrence doesn't exists and we work with events with start and end dates, also the concept of subject not exists, everything is saved as a big event with all data used on allocation. As the time comes up we need to deal with the concept of occurrences and schedules, calendars, reservations, so we need to refactoring the way the data are related.

The data are deeply related and we are using a non-relational database, so we concludes that we need to change to a relational database and PostgreSQL was choosen, this change was a huge refactoring so we also changes the stack used on backend (a history of this migration can be read at [backend wiki page](https://github.com/PCS-Poli-USP/USPolis-Admin/wiki/Backend)).

## Models and Relationship

Here the USPolis Entity Relationship Diagram, below is a explanation of every model that we use, we describes the columns, constrains, unique constrains, index, triggers etc. We also explains project rules and their consequences.

***Click on the image to zoom**
[![USPolis Diagrams - USPolis ER Diagram](https://github.com/user-attachments/assets/f5cf29e0-9aae-4434-9439-ce18b474355b)](https://github.com/user-attachments/assets/f5cf29e0-9aae-4434-9439-ce18b474355b)

```mermaid
---
title: USPolis - Diagrama ER
---
erDiagram
    User {
        int id	PK	"Not Null [x]"
        string email UK	"Not Null [x]"
        bool is_admin  "Not Null [x]"
        string name  "Not Null [x]"
        datetime updated_at  "Not Null [x]"
        datetime last_visited  "Not Null [x]"
        bool receive_emails  "Not Null [x]"
        int created_by_id	FK "Not Null [ ]"
    }
    User o|--o{ User : "user creator"

    UserBuildingLink {
        int building_id PK, FK	"Not Null [x]"
        int user_id 	PK, FK	"Not Null [x]"
    }
    User ||--o{ UserBuildingLink : "User buildings"
    Building || --o{ UserBuildingLink : "Building users"


    Group {
        int id PK		"Not Null [x]"
        string name		"Not Null [x]"
        int building_id	FK		"Not Null [x]"
        datetime updated_at		"Not Null [x]"
        datetime created_at		"Not Null [x]"
        UNIQUE(building-id-name) unique_group_name_for_building "UniqueConstraint"
    }
    Group }o--|| Building : "Group building"


    GroupUserLink {
        int group_id	PK, FK	"Not Null [x]"
        int user_id		PK, FK	"Not Null [x]"
    }
    User o{--o{ GroupUserLink : "User groups"
    Group o{--o{ GroupUserLink : "Group users"


    Building {
        int id	PK "Not Null [x]"
        string name UK "Not Null [x]"
        int created_by_id	FK "Not Null [ ]"
        datetime updated_at "Not Null [x]"
        int main_group_id	FK "Not Null [ ]"
    }
    Building |o--o| Group : "Building main group"
    Building }o--o| User : "Building creator"


    Subject {
        int id PK	"Not Null [x]"
        string code UK	"Not Null [x]"
        string name		"Not Null [x]"
        string[] professors		"Not Null [x]"
        SubjectType type		"Not Null [x]"
        int class_credit		"Not Null [x]"
        int work_credit		"Not Null [x]"
    }


    SubjectBuildingLink {
        int building_id PK, FK	"Not Null [x]"
        int subject_id 	PK, FK	"Not Null [x]"
    }
    Subject ||--o{ SubjectBuildingLink : "subject buildings"
    Building || --o{ SubjectBuildingLink : "building subjects"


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

    GroupClassroomLink {
        int group_id	PK, FK
        int user_id		PK, FK
    }
    Classroom o{--o{ GroupClassroomLink : "Classroom groups"
    Group o{--o{ GroupClassroomLink : "Group classrooms"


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

    ClassCalendarLink {
        int calendar_id PK, FK	"Not Null [x]"
        int holiday_category_id PK, FK	"Not Null [x]"
    }
    Calendar ||--o{ ClassCalendarLink : "Calendar classes"
    "Class" ||--o{ ClassCalendarLink : "Class calendars"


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


    Exam {
        int id PK	"Not Null [x]"
        int reservation_id	FK	"Not Null [x]"
        int subject_id	FK	"Not Null [x]"
    }
    Exam }o--|| Subject : "Exam subject"
    Exam |o--|| Reservation : "Exam specialization"


    ExamClassLink {
        int exam_id PK,FK	"Not Null [x]"
        int class_id PK,FK	"Not Null [x]"
    }
    Exam ||--o{ ExamClassLink : "Exam classes"
    "Class" ||--o{ ExamClassLink : "Class exams"


    Event {
        int id PK	"Not Null [x]"
        int reservation_id	FK	"Not Null [x]"
        EventType type	"Not Null [x]"
        string link	 "Not Null [ ]"
    }
    Event |o--|| Reservation : "Event specialization"


    Meeting {
        int id PK	"Not Null [x]"
        int reservation_id	FK	"Not Null [x]"
        string link	 "Not Null [ ]"
    }
    Meeting |o--|| Reservation : "Meeting specialization"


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


    OccurrenceLabel {
        int	id	PK	"Not Null [x]"
        int	occurrence_id FK,UK	"Not Null [x]"
        string	label	"Not Null [x]"
    }
    OccurrenceLabel |o--|| Occurrence : "occurrence label"


    IntentionalConflict {
        int id PK	"Not Null [x]"
        int first_occurrence_id	FK	"Not Null [x]"
        int second_occurrence_id FK	"Not Null [x]"
        UNIQUE(first-second-id) unique_occurrence_pair "UniqueConstraint"
    }
    IntentionalConflict }o--|| Occurrence : "Intentional Conflict"
    IntentionalConflict }o--|| Occurrence : "Intentional Conflict"
    

    Calendar {
        int id	PK	"Not Null [x]"
        string name	"Not Null [x]"
        int year	"Not Null [x]"
        int created_by_id FK	"Not Null [x]"
        UNIQUE(name-year) unique_calendar_name_for_year	"UniqueConstraint"
    }
    Calendar }o--|| User : "User calendars"


    HolidayCategory {
        int id PK	"Not Null [x]"
        string name	"Not Null [x]"
        int year	"Not Null [x]"
        int created_by_id FK	"Not Null [x]"
        UNIQUE(name-year) unique_holiday_category_name_for_year	"UniqueConstraint"
    }
    HolidayCategory }o--|| Calendar : "Calendar categories"
    HolidayCategory }o--|| User : "User holidays categories"


    CalendarHolidayCategoryLink {
        int calendar_id PK, FK	"Not Null [x]"
        int holiday_category_id PK, FK	"Not Null [x]"
    }
    HolidayCategory ||--o{ CalendarHolidayCategoryLink : "HolidayCategory calendars"
    Calendar ||--o{ CalendarHolidayCategoryLink : "Calendars categories"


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


    MobileUser {
        int id	PK	"Not Null [x]"
        string sub	"Not Null [x]"
        string email	"Not Null [x]"
        string given_name	"Not Null [x]"
        string family_name	"Not Null [x]"
        string* picture_url "Not Null [ ]"
    }


    Comment {
        int id	PK	"Not Null [x]"
        string comment	"Not Null [x]"
        string* email "Not Null [ ]"
        int* created_by_id FK	"Not Null [ ]"
    }
    MobileUser ||--o{ Comment : "MobileUser comments"


    ForumPost {
        int id	PK	"Not Null [x]"
        int subject_id FK	"Not Null [x]"
        int* reply_of_post_id FK "Not Null [ ]"
        string* content "Not Null [ ]"
        datetime created_at "Not Null [x]"
        int report_count "Not Null [x]"
        int replies_count "Not Null [x]"
        int likes_count "Not Null [x]"
        int filter_tags "Not Null [x]"
    }


    ForumPostReactsLink {
        int forum_post_id	PK, FK	"Not Null [x]"
        int mobile_user_id PK, FK	"Not Null [x]"
        bool post_like "Not Null [x]"
    }
    ForumPost }o--o{ ForumPostReactsLink : "ForumPost mobile users likes"
    MobileUser }o--o{ ForumPostReactsLink : "MobileUser forum posts likes"


    ForumPostReportLink {
        int forum_post_id	PK, FK	"Not Null [x]"
        int mobile_user_id PK, FK	"Not Null [x]"
    }
    ForumPost }o--o{ ForumPostReportLink : "ForumPost mobile users reports"
    MobileUser }o--o{ ForumPostReportLink : "MobileUser forum posts reporteds"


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


### Comment

```mermaid
---
title: USPolis - Comment
---
erDiagram
    Comment {
        int id	PK	"Not Null [x]"
        string comment	"Not Null [x]"
        string* email "Not Null [ ]"
        int* created_by_id FK	"Not Null [ ]"
    }
    MobileUser ||--o{ Comment : "MobileUser comments"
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



### ForumPost

```mermaid
---
title: USPolis - ForumPost
---
erDiagram
    ForumPost {
        int id	PK	"Not Null [x]"
        int subject_id FK	"Not Null [x]"
        int* reply_of_post_id FK "Not Null [ ]"
        string* content "Not Null [ ]"
        datetime created_at "Not Null [x]"
        int report_count "Not Null [x]"
        int replies_count "Not Null [x]"
        int likes_count "Not Null [x]"
        int filter_tags "Not Null [x]"
    }
```

### ForumPostReactsLink

```mermaid
---
title: USPolis - ForumPostReactsLink
---
erDiagram
    ForumPostReactsLink {
        int forum_post_id	PK, FK	"Not Null [x]"
        int mobile_user_id PK, FK	"Not Null [x]"
        bool post_like "Not Null [x]"
    }
    ForumPost }o--o{ ForumPostReactsLink : "ForumPost mobile users likes"
    MobileUser }o--o{ ForumPostReactsLink : "MobileUser forum posts likes"
```

### ForumPostReportLink

```mermaid
---
title: USPolis - ForumPostReportLink
---
erDiagram
    ForumPostReportLink {
        int forum_post_id	PK, FK	"Not Null [x]"
        int mobile_user_id PK, FK	"Not Null [x]"
    }
    ForumPost }o--o{ ForumPostReportLink : "ForumPost mobile users reports"
    MobileUser }o--o{ ForumPostReportLink : "MobileUser forum posts reporteds"
```

### Group

```mermaid
---
title: USPolis - Group
---
erDiagram
    Group {
        int id PK		"Not Null [x]"
        string name		"Not Null [x]"
        int building_id	FK		"Not Null [x]"
        datetime updated_at		"Not Null [x]"
        datetime created_at		"Not Null [x]"
        UNIQUE(building-id-name) unique_group_name_for_building "UniqueConstraint"
    }
    Group }o--|| Building : "Group building"
```

### GroupClassroomLink

```mermaid
---
title: USPolis - GroupClassroomLink
---
erDiagram
    GroupClassroomLink {
        int group_id	PK, FK
        int user_id		PK, FK
    }
    Classroom o{--o{ GroupClassroomLink : "Classroom groups"
    Group o{--o{ GroupClassroomLink : "Group classrooms"
```

### GroupUserLink

```mermaid
---
title: USPolis - GroupUserLink
---
erDiagram
    GroupUserLink {
        int group_id	PK, FK	"Not Null [x]"
        int user_id		PK, FK	"Not Null [x]"
    }
    User o{--o{ GroupUserLink : "User groups"
    Group o{--o{ GroupUserLink : "Group users"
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


### MobileUser

```mermaid
---
title: USPolis - MobileUser
---
erDiagram
    MobileUser {
        int id	PK	"Not Null [x]"
        string sub	"Not Null [x]"
        string email	"Not Null [x]"
        string given_name	"Not Null [x]"
        string family_name	"Not Null [x]"
        string* picture_url "Not Null [ ]"
    }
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

### Subject

```mermaid
---
title: USPolis - Subject
---
erDiagram
    Subject {
        int id PK	"Not Null [x]"
        string code UK	"Not Null [x]"
        string name		"Not Null [x]"
        string[] professors		"Not Null [x]"
        SubjectType type		"Not Null [x]"
        int class_credit		"Not Null [x]"
        int work_credit		"Not Null [x]"
    }
```

### SubjectBuildingLink

```mermaid
---
title: USPolis - SubjectBuildingLink
---
erDiagram
    SubjectBuildingLink {
        int building_id PK, FK	"Not Null [x]"
        int subject_id 	PK, FK	"Not Null [x]"
    }
    Subject ||--o{ SubjectBuildingLink : "subject buildings"
    Building || --o{ SubjectBuildingLink : "building subjects"
```

### User

```mermaid
---
title: USPolis - Subject
---
erDiagram
    Subject {
        int id PK	"Not Null [x]"
        string code UK	"Not Null [x]"
        string name		"Not Null [x]"
        string[] professors		"Not Null [x]"
        SubjectType type		"Not Null [x]"
        int class_credit		"Not Null [x]"
        int work_credit		"Not Null [x]"
    }
```

### UserBuildingLink
```mermaid
---
title: USPolis - UserBuildingLink
---
erDiagram
    UserBuildingLink {
        int building_id PK, FK	"Not Null [x]"
        int user_id 	PK, FK	"Not Null [x]"
    }
    User ||--o{ UserBuildingLink : "User buildings"
    Building || --o{ UserBuildingLink : "Building users"
```

## Data Types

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



