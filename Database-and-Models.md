## Table of contents
<ol>
  <li><a href="#introduction">Introduction</a></li>
  <li><a href="#database-and-a-brief-history">Database and a brief history</a></li>
  <li><a href="#models-and-relationship">Models and Relationship</a>
  <details>
    <summary>List of models (50)</summary>
    <ol>
      <li type="1"><a href="#allocationlog">AllocationLog</a></li>
      <li type="1"><a href="#apiaccesslog">ApiAccessLog</a></li>
      <li type="1"><a href="#apiincidentreport">ApiIncidentReport</a></li>
      <li type="1"><a href="#bugreport">BugReport</a></li>
      <li type="1"><a href="#bugreportevidence">BugReportEvidence</a></li>
      <li type="1"><a href="#building">Building</a></li>
      <li type="1"><a href="#buildingpermission">BuildingPermission</a></li>
      <li type="1"><a href="#calendar">Calendar</a></li>
      <li type="1"><a href="#calendarholidaycategorylink">CalendarHolidayCategoryLink</a></li>
      <li type="1"><a href="#class">Class</a></li>
      <li type="1"><a href="#classcalendarlink">ClassCalendarLink</a></li>
      <li type="1"><a href="#classroom">Classroom</a></li>
      <li type="1"><a href="#classroompermission">ClassroomPermission</a></li>
      <li type="1"><a href="#comment">Comment</a></li>
      <li type="1"><a href="#course">Course</a></li>
      <li type="1"><a href="#courseoptions">CourseOptions</a></li>
      <li type="1"><a href="#coursepermission">CoursePermission</a></li>
      <li type="1"><a href="#curriculum">Curriculum</a></li>
      <li type="1"><a href="#curriculumsubject">CurriculumSubject</a></li>
      <li type="1"><a href="#event">Event</a></li>
      <li type="1"><a href="#exam">Exam</a></li>
      <li type="1"><a href="#examclasslink">ExamClassLink</a></li>
      <li type="1"><a href="#feedback">Feedback</a></li>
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
      <li type="1"><a href="#role">Role</a></li>
      <li type="1"><a href="#schedule">Schedule</a></li>
      <li type="1"><a href="#solicitation">Solicitation</a></li>
      <li type="1"><a href="#subject">Subject</a></li>
      <li type="1"><a href="#subjectbuildinglink">SubjectBuildingLink</a></li>
      <li type="1"><a href="#user">User</a></li>
      <li type="1"><a href="#userabsence">UserAbsence</a></li>
      <li type="1"><a href="#userbuildinglink">UserBuildingLink</a></li>
      <li type="1"><a href="#userrole">UserRole</a></li>
      <li type="1"><a href="#userschedule">UserSchedule</a></li>
      <li type="1"><a href="#userscheduleentry">UserScheduleEntry</a></li>
      <li type="1"><a href="#usersession">UserSession</a></li>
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

### ApiAccessLog

```mermaid
---
title: USPolis - ApiAccessLog
---
erDiagram
    ApiAccessLog {
        int id PK	"Not Null [x]"
        APISecurityLevel security_level	"Not Null [x]"
        string endpoint	"Not Null [x]"
        string method	"Not Null [x]"
        int status_code	"Not Null [x]"
        datetime timestamp	"Not Null [x]"
        string* ip_address	"Not Null [ ]"
        string* user_agent	"Not Null [ ]"
        int* response_time_ms	"Not Null [ ]"
        string[] tags	"Not Null [x]"
        int* user_id	FK	"Not Null [ ]"
        string* detail	"Not Null [ ]"
        string* request_body	"Not Null [ ]"
    }
    ApiAccessLog }o--o| User : "User api access logs"
```

Records every API request that passes through the security/logging middleware, tagged with an `APISecurityLevel`. `user_id` is nullable because unauthenticated/public requests are logged too. `ApiIncidentReport` rows are created from suspicious `ApiAccessLog` entries.

### ApiIncidentReport

```mermaid
---
title: USPolis - ApiIncidentReport
---
erDiagram
    ApiIncidentReport {
        int id PK	"Not Null [x]"
        IncidentReportLevel level	"Not Null [x]"
        IncidentReportStatus status	"Not Null [x]"
        string description	"Not Null [x]"
        int access_log_id	FK	"Not Null [x]"
        datetime created_at	"Not Null [x]"
        datetime* resolved_at	"Not Null [ ]"
    }
    ApiIncidentReport }o--|| ApiAccessLog : "AccessLog incident reports"
```

An incident opened against a specific `ApiAccessLog` entry (e.g. a suspicious or abusive request), tracked through `IncidentReportStatus` (defaults to `OPEN`) until it is resolved.

### BugReport

```mermaid
---
title: USPolis - BugReport
---
erDiagram
    BugReport {
        int id PK	"Not Null [x]"
        int user_id	FK	"Not Null [x]"
        BugPriority priority	"Not Null [x]"
        BugType type	"Not Null [x]"
        BugStatus status	"Not Null [x]"
        string description	"Not Null [x]"
        datetime created_at	"Not Null [x]"
        datetime* resolved_at	"Not Null [ ]"
    }
    BugReport }o--|| User : "User bug reports"
```

A bug report filed by a `User`, with `evidences` (screenshots/attachments) held in the related `BugReportEvidence` rows.

### BugReportEvidence

```mermaid
---
title: USPolis - BugReportEvidence
---
erDiagram
    BugReportEvidence {
        int id PK	"Not Null [x]"
        int report_id	FK	"Not Null [x]"
        bytes data	"Not Null [x]"
        string mime_type	"Not Null [x]"
    }
    BugReportEvidence }o--|| BugReport : "BugReport evidences"
```

Stores the raw evidence bytes (e.g. an image) attached to a `BugReport`, along with its `mime_type`.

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

### BuildingPermission

```mermaid
---
title: USPolis - BuildingPermission
---
erDiagram
    BuildingPermission {
        int id PK	"Not Null [x]"
        int role_id	FK	"Not Null [x]"
        datetime granted_at	"Not Null [x]"
        int granted_by_id	FK	"Not Null [x]"
        int* building_id	FK	"Not Null [ ]"
        BuildingAction[] actions	"Not Null [x]"
        UNIQUE(building_id-role_id) unique_permission_per_building_role "UniqueConstraint"
    }
    BuildingPermission }o--|| Role : "Role building permissions"
    BuildingPermission }o--o| Building : "Building permissions"
    BuildingPermission }o--|| User : "Permission granter"
```

Grants a `Role` a set of `BuildingAction`s (e.g. manage classrooms, manage groups) on a `Building`. Extends the common [BasePermission](#role) shape (`role_id`, `granted_at`, `granted_by_id`) — see the [Role](#role) section for the full explanation of how the new permission system is structured.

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

### ClassroomPermission

```mermaid
---
title: USPolis - ClassroomPermission
---
erDiagram
    ClassroomPermission {
        int id PK	"Not Null [x]"
        int role_id	FK	"Not Null [x]"
        datetime granted_at	"Not Null [x]"
        int granted_by_id	FK	"Not Null [x]"
        int* classroom_id	FK	"Not Null [ ]"
        ClassroomAction[] actions	"Not Null [x]"
        UNIQUE(classroom_id-role_id) unique_permission_per_classroom_role "UniqueConstraint"
    }
    ClassroomPermission }o--|| Role : "Role classroom permissions"
    ClassroomPermission }o--o| Classroom : "Classroom permissions"
    ClassroomPermission }o--|| User : "Permission granter"
```

Grants a `Role` a set of `ClassroomAction`s on a `Classroom`. Same `BasePermission` shape as [BuildingPermission](#buildingpermission) — see [Role](#role) for the full explanation of the permission system.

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

### Course

```mermaid
---
title: USPolis - Course
---
erDiagram
    Course {
        int id PK	"Not Null [x]"
        string name UK	"Not Null [x]"
        int minimal_duration	"Not Null [x]"
        int ideal_duration	"Not Null [x]"
        int maximal_duration	"Not Null [x]"
        datetime created_at	"Not Null [x]"
        int created_by_id	FK	"Not Null [x]"
        datetime updated_at	"Not Null [x]"
        int updated_by_id	FK	"Not Null [x]"
        CoursePeriodType period	"Not Null [x]"
    }
    Course }o--|| User : "Course creator"
    Course }o--|| User : "Course updater"
```

A USP course (e.g. an engineering major), with `minimal_duration`/`ideal_duration`/`maximal_duration` expressed in semesters/periods. A `Course` has one or more `Curriculum` revisions over time (deleting a `Course` cascades to its `Curriculum`s).

### CourseOptions

```mermaid
---
title: USPolis - CourseOptions
---
erDiagram
    CourseOptions {
        int codcur PK	"Not Null [x]"
        int codhab PK	"Not Null [x]"
        string name	"Not Null [x]"
    }
```

A lookup table of `(codcur, codhab)` course-option codes to their display `name`, mirroring USP's Júpiter/Janus course numbering. It is not a `BaseModel` subclass (no surrogate `id`, no timestamps) and declares no foreign keys — `codcur`/`codhab` are not enforced as a database FK to `Curriculum`, even though `Curriculum` stores the same two codes.

### CoursePermission

```mermaid
---
title: USPolis - CoursePermission
---
erDiagram
    CoursePermission {
        int id PK	"Not Null [x]"
        int role_id	FK	"Not Null [x]"
        datetime granted_at	"Not Null [x]"
        int granted_by_id	FK	"Not Null [x]"
        int* course_id	FK	"Not Null [ ]"
        CourseAction[] actions	"Not Null [x]"
        UNIQUE(course_id-role_id) unique_permission_per_course_role "UniqueConstraint"
    }
    CoursePermission }o--|| Role : "Role course permissions"
    CoursePermission }o--o| Course : "Course permissions"
    CoursePermission }o--|| User : "Permission granter"
```

Grants a `Role` a set of `CourseAction`s on a `Course`. Same `BasePermission` shape as [BuildingPermission](#buildingpermission)/[ClassroomPermission](#classroompermission) — see [Role](#role) for the full explanation of the permission system.

### Curriculum

```mermaid
---
title: USPolis - Curriculum
---
erDiagram
    Curriculum {
        int id PK	"Not Null [x]"
        int course_id	FK	"Not Null [x]"
        int codcur	"Not Null [x]"
        int codhab	"Not Null [x]"
        int AAC	"Not Null [x]"
        int AEX	"Not Null [x]"
        datetime created_at	"Not Null [x]"
        int created_by_id	FK	"Not Null [x]"
        datetime updated_at	"Not Null [x]"
        int updated_by_id	FK	"Not Null [x]"
        string description	"Not Null [x]"
        UNIQUE(codcur-codhab) uq_curriculum_codcur_codhab "UniqueConstraint"
        UNIQUE(course_id-description) uq_curriculum_course_description "UniqueConstraint"
    }
    Curriculum }o--|| Course : "Course curriculums"
    Curriculum }o--|| User : "Curriculum creator"
    Curriculum }o--|| User : "Curriculum updater"
```

A specific curriculum revision (grade/degree plan) of a `Course`, identified by USP's `codcur`/`codhab` codes; `AAC`/`AEX` are the required "complementary activities"/"extension activities" credit hours. A `User` may optionally be enrolled in a `Curriculum` (see [User](#user)), and each `Curriculum` lists its subjects through `CurriculumSubject`. Deleting a `Curriculum` cascades to its `CurriculumSubject` rows.

### CurriculumSubject

```mermaid
---
title: USPolis - CurriculumSubject
---
erDiagram
    CurriculumSubject {
        int id PK	"Not Null [x]"
        int curriculum_id	FK	"Not Null [x]"
        int subject_id	FK	"Not Null [x]"
        CurriculumSubjectType type	"Not Null [x]"
        CurriculumSubjectCategory category	"Not Null [x]"
        int period	"Not Null [x]"
        UNIQUE(curriculum_id-subject_id) unique_subject_for_curriculum "UniqueConstraint"
    }
    CurriculumSubject }o--|| Curriculum : "Curriculum subjects"
    CurriculumSubject }o--|| Subject : "Subject curriculum entries"
```

Associates a `Subject` with a `Curriculum`, classifying it (`type`, `category`) and recording the ideal `period` (semester) in which it should be taken. Deleting a `Subject` or `Curriculum` cascades to its `CurriculumSubject` rows.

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

### Feedback

```mermaid
---
title: USPolis - Feedback
---
erDiagram
    Feedback {
        int id PK	"Not Null [x]"
        int user_id	FK	"Not Null [x]"
        string title	"Not Null [x]"
        string message	"Not Null [x]"
        datetime created_at	"Not Null [x]"
    }
    Feedback }o--|| User : "User feedbacks"
```

Free-form product feedback submitted by a `User`. Deleting a `User` cascades to (deletes) their `Feedback` rows.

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

> **Legacy note:** `Group` is the original building-scoped access-control model and is still fully functional in production. It is being superseded by the new `Role`/`Permission` system (see [Role](#role)), but dropping `Group` entirely is a deferred, not-yet-started future migration phase.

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

> **Legacy note:** part of the legacy `Group` access-control model (see [Group](#group)) being phased out in favor of `Role`/`Permission` (see [ClassroomPermission](#classroompermission)); removing it is a deferred, not-yet-started future migration phase.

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

> **Legacy note:** part of the legacy `Group` access-control model (see [Group](#group)) being phased out in favor of `Role`/`Permission` (see [UserRole](#userrole)); removing it is a deferred, not-yet-started future migration phase.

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

### Role

```mermaid
---
title: USPolis - Role
---
erDiagram
    Role {
        int id PK	"Not Null [x]"
        string name	"Not Null [x]"
        string description	"Not Null [x]"
        Resource[] resources	"Not Null [x]"
        datetime created_at	"Not Null [x]"
        datetime updated_at	"Not Null [x]"
    }
    Role ||--o{ BuildingPermission : "Role building permissions"
    Role ||--o{ ClassroomPermission : "Role classroom permissions"
    Role ||--o{ CoursePermission : "Role course permissions"
    Role o{--o{ UserRole : "Role assignments"
```

`Role` is the core of the new fine-grained permission system that is gradually replacing the legacy `Group` model (see the legacy notes on [Group](#group)/[GroupUserLink](#groupuserlink)/[GroupClassroomLink](#groupclassroomlink)). A `Role` names the `Resource`s (e.g. `BUILDING`, `CLASSROOM`, `COURSE`) it can act on, and the actual allowed actions per concrete resource instance are stored in one of the three permission tables: [BuildingPermission](#buildingpermission), [ClassroomPermission](#classroompermission) and [CoursePermission](#coursepermission). Each of those tables shares a common base shape (`BasePermission`, not a table itself — it is not mounted as a standalone entity, so it has no section of its own): `role_id` (required FK to `Role`), `granted_at` and `granted_by_id` (the `User` who granted it), plus a resource-specific nullable FK (`building_id`/`classroom_id`/`course_id`) and an array of resource-specific actions.

Note: unlike the coarser design described elsewhere for this permission system, the current `BasePermission`/`Role` implementation does **not** have a `user_id` column or a CheckConstraint requiring exactly one of `user_id`/`role_id` — permissions are only ever granted to a `Role` (`role_id` is required and not nullable), and a `User` gains permissions indirectly by being assigned one or more `Role`s through `UserRole` (see [UserRole](#userrole)).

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
title: USPolis - User
---
erDiagram
    User {
        int id PK	"Not Null [x]"
        string email UK	"Not Null [x]"
        bool is_admin	"Not Null [x]"
        string name	"Not Null [x]"
        datetime updated_at	"Not Null [x]"
        datetime last_visited	"Not Null [x]"
        bool receive_emails	"Not Null [x]"
        string* picture_url	"Not Null [ ]"
        int* curriculum_id	FK	"Not Null [ ]"
        bool active	"Not Null [x]"
        int* created_by_id	FK	"Not Null [ ]"
        int* current_schedule_id	FK	"Not Null [ ]"
    }
    User o|--o{ User : "user creator"
    User }o--o| Curriculum : "User curriculum"
    User }o--o| UserSchedule : "User current schedule"
```

`curriculum_id` and `current_schedule_id` were added as part of the academic-tracking and user-scheduling features: a `User` can optionally be enrolled in a `Curriculum` and can optionally point at one of their own `UserSchedule` rows as the "current" one. Fine-grained authorization for a `User` is now resolved through `roles` (see [Role](#role) / [UserRole](#userrole)), which is layered on top of the legacy `groups` (see [Group](#group)) membership that is still active in production.

### UserAbsence

```mermaid
---
title: USPolis - UserAbsence
---
erDiagram
    UserAbsence {
        int id PK	"Not Null [x]"
        int user_schedule_id	FK	"Not Null [x]"
        int schedule_id	FK	"Not Null [x]"
        date absence_date	"Not Null [x]"
        string note	"Not Null [x]"
        datetime updated_at	"Not Null [x]"
        datetime created_at	"Not Null [x]"
        UNIQUE(user_schedule_id-schedule_id-absence_date) user_absence_unique_entry_date "UniqueConstraint"
    }
    UserAbsence }o--|| UserScheduleEntry : "UserScheduleEntry absences"
```

Records a single absence (`absence_date`, optional `note`) against a `UserScheduleEntry`. `user_schedule_id`/`schedule_id` are not independent FKs to `UserSchedule`/`Schedule`: they form one composite `ForeignKeyConstraint` (`fk_userabsence_entry`, `ON DELETE CASCADE`) that together reference `UserScheduleEntry`'s composite primary key.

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

### UserRole

```mermaid
---
title: USPolis - UserRole
---
erDiagram
    UserRole {
        int id PK	"Not Null [x]"
        int user_id	FK	"Not Null [x]"
        int role_id	FK	"Not Null [x]"
        int granted_by_id	FK	"Not Null [x]"
        datetime granted_at	"Not Null [x]"
        UNIQUE(user_id-role_id) unique_user_role "UniqueConstraint"
    }
    User o{--o{ UserRole : "User roles"
    Role o{--o{ UserRole : "Role assignments"
    UserRole }o--|| User : "UserRole granter"
```

The join table assigning a `Role` to a `User`. Unlike the legacy `GroupUserLink` (a pure composite-PK link table), `UserRole` has its own surrogate `id` plus a `UniqueConstraint` on `(user_id, role_id)`, and additionally records who granted the assignment (`granted_by_id`) and `granted_at`.

### UserSchedule

```mermaid
---
title: USPolis - UserSchedule
---
erDiagram
    UserSchedule {
        int id PK	"Not Null [x]"
        int user_id	FK	"Not Null [x]"
        date start_date	"Not Null [x]"
        date end_date	"Not Null [x]"
        datetime updated_at	"Not Null [x]"
        datetime created_at	"Not Null [x]"
        CHECK(end_date>=start_date) user_schedule_check_end_date_after_start_date "CheckConstraint"
    }
    UserSchedule }o--|| User : "User schedules"
```

A dated schedule "period" for a `User` (e.g. a semester's worth of classes), bounded by `start_date`/`end_date`. A `User` may point at one of their own `UserSchedule` rows via `current_schedule_id` (see [User](#user)). Each `UserSchedule` is made up of `UserScheduleEntry` rows (deleting the `UserSchedule` cascades to its entries).

### UserScheduleEntry

```mermaid
---
title: USPolis - UserScheduleEntry
---
erDiagram
    UserScheduleEntry {
        int user_schedule_id PK, FK	"Not Null [x]"
        int schedule_id PK, FK	"Not Null [x]"
        int absence_count	"Not Null [x]"
        datetime updated_at	"Not Null [x]"
        datetime created_at	"Not Null [x]"
        CHECK(absence_count>=0) user_schedule_check_absence_count_non_negative "CheckConstraint"
    }
    UserScheduleEntry }o--|| UserSchedule : "UserSchedule entries"
    UserScheduleEntry }o--|| Schedule : "Schedule user entries"
    UserScheduleEntry ||--o{ UserAbsence : "UserScheduleEntry absences"
```

Links a `UserSchedule` to one of the `Schedule`s it includes, with a composite primary key `(user_schedule_id, schedule_id)` — this model has no surrogate `id` (it does not extend `BaseModel`). `absence_count` is a running tally, and individual absence dates are recorded in the related `UserAbsence` rows.

### UserSession

```mermaid
---
title: USPolis - UserSession
---
erDiagram
    UserSession {
        string id PK	"Not Null [x]"
        int user_id	FK	"Not Null [x]"
        string user_agent	"Not Null [x]"
        string ip_address	"Not Null [x]"
        datetime expires_at	"Not Null [x]"
        datetime created_at	"Not Null [x]"
    }
    UserSession }o--|| User : "User sessions"
```

Backs the cookie-based session authentication path (see `server/repositories/user_session_repository.py`). Unlike most models, its primary key is a random hex string (`uuid4().hex`) rather than an auto-incrementing integer, and it does not extend `BaseModel`.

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



