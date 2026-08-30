# Academic & Curriculum

Courses, curriculums and subjects — the academic-catalog side of the data model, mostly sourced from USP's Júpiter/Janus crawlers.

Part of the [Database and Models](Database-and-Models) reference. See also: [Buildings & Scheduling](Buildings-and-Scheduling) · [Users & Permissions](Users-and-Permissions) · [Forum, Feedback & Ops](Forum-Feedback-and-Ops) · [Data Types](Data-Types).

## Table of contents

- [Course](#course)
- [CourseOptions](#courseoptions)
- [Curriculum](#curriculum)
- [CurriculumSubject](#curriculumsubject)
- [Subject](#subject)
- [SubjectBuildingLink](#subjectbuildinglink)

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

A specific curriculum revision (grade/degree plan) of a `Course`, identified by USP's `codcur`/`codhab` codes; `AAC`/`AEX` are the required "complementary activities"/"extension activities" credit hours. A `User` may optionally be enrolled in a `Curriculum` (see [User](Users-and-Permissions#user)), and each `Curriculum` lists its subjects through `CurriculumSubject`. Deleting a `Curriculum` cascades to its `CurriculumSubject` rows.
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
