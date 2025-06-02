## Table of contents
<ol>
  <li><a href="#introduction">Introduction</a></li>
  <li><a href="#database-and-a-brief-history">Database and a brief history</a></li>
  <li><a href="#models-and-relationship">Models and Relationship</a>
  <details>
    <summary>List of models (27)</summary>
    <ol>
      <li type="1"><a href="#allocationlog">AllocationLog</a></li>
      <li type="1"><a href="#building">Building</a></li>
      <li type="1"><a href="#calendar">Calendar</a></li>
      <li type="1"><a href="#calendarholidaycategorylink">CalendarHolidayCategoryLink</a></li>
      <li type="1"><a href="#classcalendarlink">ClassCalendarLink</a></li>
      <li type="1"><a href="#class">Class</a></li>
      <li type="1"><a href="#classroom">Classroom</a></li>
      <li type="1"><a href="#classroomsolicitation">ClassroomSolicitation</a></li>
      <li type="1"><a href="#forum">Forum</a></li>
      <li type="1"><a href="#forumpostreactslink">ForumPostReactsLink</a></li>
      <li type="1"><a href="#forumpostreportlink">ForumPostReportLink</a></li>
      <li type="1"><a href="#groupclassroomlink">GroupClassroomLink</a></li>
      <li type="1"><a href="#group">Group</a></li>
      <li type="1"><a href="#groupuserlink">GroupUserLink</a></li>
      <li type="1"><a href="#holidaycategory">HolidayCategory</a></li>
      <li type="1"><a href="#holiday">Holiday</a></li>
      <li type="1"><a href="#institutionalevent">InstitutionalEvent</a></li>
      <li type="1"><a href="#intentionalconflict">IntentionalConflict</a></li>
      <li type="1"><a href="#mobilecomments">MobileComments</a></li>
      <li type="1"><a href="#mobileuser">MobileUser</a></li>
      <li type="1"><a href="#occurrence">Occurrence</a></li>
      <li type="1"><a href="#reservation">Reservation</a></li>
      <li type="1"><a href="#schedule">Schedule</a></li>
      <li type="1"><a href="#subjectbuildinglink">SubjectBuildingLink</a></li>
      <li type="1"><a href="#subject">Subject</a></li>
      <li type="1"><a href="#userbuildinglink">UserBuildingLink</a></li>
      <li type="1"><a href="#user">User</a></li>
    </ol>
   </details>
  </li>
</ol>

## Introduction

Here we find a documentation about how we use a database, what type of database and why, how is the data relationship on our project and other decisions made. Also we have a explanation of how we work, the rules and standards for migration etc. For ER diagrams we use [Lucid](https://lucid.app) to help us, again we uses [PostgreSQL](https://www.postgresql.org/) as our relational database.

## Database and a brief history

Initially the project used [MongoDB](https://www.mongodb.com/) as database,  MongoDB is a non-relational database oriented by documents, this approach works good until more requirements and features come, initially we are not interest on dealing with punctual reservations and only allocate intervals, the concept of recurrence doesn't exists and we work with events with start and end dates, also the concept of subject also not exists, everything is saved as a big event with all data used on allocation. As the time comes up we need to deal with the concept of occurrences and schedules, calendars, reservations, so we need to refactoring the way the data are related.

The data are deeply related and we are using a non-relational database, so we concludes that we need to change to a relational database and PostgreSQL was chosen, this change was a huge refactoring so we also changes the stack used on backend (a history of this migration can be read at [backend wiki page](https://github.com/PCS-Poli-USP/USPolis-Admin/wiki/Backend)).

## Models and Relationship

Here the USPolis Entity Relationship Diagram, below is a explanation of every model that we use, we describes the columns, constrains, unique constrains, index, triggers etc. We also explains project rules and their consequences.

***Click on the image to zoom**
[![USPolis Diagrams - USPolis ER Diagram](https://github.com/user-attachments/assets/f5cf29e0-9aae-4434-9439-ce18b474355b)](https://github.com/user-attachments/assets/f5cf29e0-9aae-4434-9439-ce18b474355b)

### AllocationLog

|  Column Name  |  Data Type | Nullable |       Unique       |     Foreign Key    |
|:-------------:|:----------:|:--------:|:------------------:|:------------------:|
|       id      |   SERIAL   |          | :white_check_mark: |                    |
|  modified_by  |   VARCHAR  |          |                    |                    |
|  modified_at  |  TIMESTAMP |          |                    |                    |
|     action    | ActionType |          |                    |                    |
| old_classroom |   VARCHAR  |          |                    |                    |
|  old_building |   VARCHAR  |          |                    |                    |
| new_classroom |   VARCHAR  |          |                    |                    |
|  new_building |   VARCHAR  |          |                    |                    |
|  schedule_id  |     INT    |          |                    | :white_check_mark: |


### Building

|  Column Name  | Data Type |      Nullable      |       Unique       |     Foreign Key    |
|:-------------:|:---------:|:------------------:|:------------------:|:------------------:|
|       id      |   SERIAL  |                    | :white_check_mark: |                    |
|      name     |  VARCHAR  |                    | :white_check_mark: |                    |
| created_by_id |    INT    | :white_check_mark: |                    | :white_check_mark: |
|   updated_at  | TIMESTAMP |                    |                    |                    |
| main_group_id |    INT    | :white_check_mark: | :white_check_mark: | :white_check_mark: |

### Calendar

|  Column Name  | Data Type | Nullable |       Unique       |     Foreign Key    |
|:-------------:|:---------:|:--------:|:------------------:|:------------------:|
|       id      |   SERIAL  |          | :white_check_mark: |                    |
|      name     |  VARCHAR  |          |                    |                    |
| created_by_id |    INT    |          |                    | :white_check_mark: |
|      year     |    INT    |          |                    |                    |

### CalendarHolidayCategoryLink

### ClassCalendarLink

### Class

|     Column Name    |    Data Type    | Nullable |       Unique       |     Foreign Key    |
|:------------------:|:---------------:|:--------:|:------------------:|:------------------:|
|         id         |      SERIAL     |          | :white_check_mark: |                    |
|     start_date     |       DATE      |          |                    |                    |
|      end_date      |       DATE      |          |                    |                    |
|        code        |     VARCHAR     |          |                    |                    |
|     professors     |  VARCHAR ARRAY  |          |                    |                    |
|        type        |    ClassType    |          |                    |                    |
|      vacancies     |       INT       |          |                    |                    |
| air_conditionating |       BOOL      |          |                    |                    |
|    accessibility   |       BOOL      |          |                    |                    |
| ignore_to_allocate |       BOOL      |          |                    |                    |
|   full_allocated   |       BOOL      |          |                    |                    |
|     updated_at     |    TIMESTAMP    |          |                    |                    |
|     subject_id     |       INT       |          |                    | :white_check_mark: |
|     audiovisual    | AudioVisualType |          |                    |                    |

### Classroom

|    Column Name   |    Data Type    | Nullable |       Unique       |     Foreign Key    |
|:----------------:|:---------------:|:--------:|:------------------:|:------------------:|
|        id        |      SERIAL     |          | :white_check_mark: |                    |
|       name       |     VARCHAR     |          |                    |                    |
|     capacity     |       INT       |          |                    |                    |
|       floor      |       INT       |          |                    |                    |
|   accessibility  |       BOOL      |          |                    |                    |
| air_conditioning |       BOOL      |          |                    |                    |
|    updated_at    |    TIMESTAMP    |          |                    |                    |
|   created_by_id  |       INT       |          |                    | :white_check_mark: |
|    building_id   |       INT       |          |                    | :white_check_mark: |
|    audiovisual   | AudioVisualType |          |                    |                    |

### ClassroomSolicitation

|     Column Name    |    Data Type    |      Nullable      |       Unique       | Foreign Key |
|:------------------:|:---------------:|:------------------:|:------------------:|:-----------:|
|         id         |      SERIAL     |                    | :white_check_mark: |             |
|    classroom_id    |       INT       | :white_check_mark: |                    | :white_check_mark: |
| required_classroom |       BOOL      |                    |                    |             |
|     building_id    |       INT       |                    |                    | :white_check_mark: |
|       user_id      |       INT       |                    |                    | :white_check_mark: |
|   reservation_id   |       INT       | :white_check_mark: |                    | :white_check_mark: |
|       reason       |     VARCHAR     | :white_check_mark: |                    |             |
|  reservation_title |     VARCHAR     |                    |                    |             |
|  reservation_type  | ReservationType |                    |                    |             |
|        dates       |    DATE ARRAY   |                    |                    |             |
|     start_time     |       TIME      | :white_check_mark: |                    |             |
|      end_time      |       TIME      | :white_check_mark: |                    |             |
|      capacity      |       INT       |                    |                    |             |
|      approved      |       BOOL      |                    |                    |             |
|       denied       |       BOOL      |                    |                    |             |
|       closed       |       BOOL      |                    |                    |             |
|      closed_by     |     VARCHAR     | :white_check_mark: |                    |             |
|     created_at     |    TIMESTAMP    |                    |                    |             |
|     updated_at     |    TIMESTAMP    |                    |                    |             |
|       deleted      |       BOOL      |                    |                    |             |
|     deleted_by     |     VARCHAR     | :white_check_mark: |                    |             |

### Forum

### ForumPostReactsLink

### ForumPostReportLink

### GroupClassroomLink

### Group

| Column Name | Data Type | Nullable |       Unique       |     Foreign Key    |
|:-----------:|:---------:|:--------:|:------------------:|:------------------:|
|      id     |   SERIAL  |          | :white_check_mark: |                    |
|     name    |  VARCHAR  |          |                    |                    |
|  updated_at | TIMESTAMP |          |                    |                    |
|  created_at | TIMESTAMP |          |                    |                    |
| building_id |    INT    |          |                    | :white_check_mark: |

### GroupUserLink

### HolidayCategory

|  Column Name  | Data Type | Nullable |       Unique       |     Foreign Key    |
|:-------------:|:---------:|:--------:|:------------------:|:------------------:|
|       id      |   SERIAL  |          | :white_check_mark: |                    |
|      name     |  VARCHAR  |          |                    |                    |
| created_by_id |    INT    |          |                    | :white_check_mark: |
|      year     |    INT    |          |                    |                    |

### Holiday

|  Column Name  | Data Type | Nullable |       Unique       |     Foreign Key    |
|:-------------:|:---------:|:--------:|:------------------:|:------------------:|
|       id      |   SERIAL  |          | :white_check_mark: |                    |
|      name     |  VARCHAR  |          |                    |                    |
|      date     |    DATE   |          |                    |                    |
|   updated_at  | TIMESTAMP |          |                    |                    |
|  category_id  |    INT    |          |                    | :white_check_mark: |
| created_by_id |    INT    |          |                    | :white_check_mark: |

### InstitutionalEvent

### IntentionalConflict

### MobileComments

### MobileUser

### Occurrence

### Reservation

### Schedule

### Subject

### UserBuildingLink

### User



