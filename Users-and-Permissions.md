# Users & Permissions

Users, the legacy Group-based access model, and the new Role/Permission system that's replacing it.

Part of the [Database and Models](Database-and-Models) reference. See also: [Buildings & Scheduling](Buildings-and-Scheduling) · [Academic & Curriculum](Academic-and-Curriculum) · [Forum, Feedback & Ops](Forum-Feedback-and-Ops) · [Data Types](Data-Types).

## Table of contents

- [Group](#group)
- [GroupClassroomLink](#groupclassroomlink)
- [GroupUserLink](#groupuserlink)
- [Role](#role)
- [UserRole](#userrole)
- [BuildingPermission](#buildingpermission)
- [ClassroomPermission](#classroompermission)
- [CoursePermission](#coursepermission)
- [User](#user)
- [UserBuildingLink](#userbuildinglink)
- [UserAbsence](#userabsence)
- [UserSchedule](#userschedule)
- [UserScheduleEntry](#userscheduleentry)
- [UserSession](#usersession)
- [MobileUser](#mobileuser)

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
        CHECK(end_date_gte_start_date) user_schedule_check_end_date_after_start_date "CheckConstraint"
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
        CHECK(absence_count_gte_0) user_schedule_check_absence_count_non_negative "CheckConstraint"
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
