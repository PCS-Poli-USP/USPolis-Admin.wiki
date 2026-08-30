# Forum, Feedback & Ops

Forum posts/comments, user feedback, bug reports, and operational logs (API access/incident logs).

Part of the [Database and Models](Database-and-Models) reference. See also: [Buildings & Scheduling](Buildings-and-Scheduling) · [Academic & Curriculum](Academic-and-Curriculum) · [Users & Permissions](Users-and-Permissions) · [Data Types](Data-Types).

## Table of contents

- [Comment](#comment)
- [ForumPost](#forumpost)
- [ForumPostReactsLink](#forumpostreactslink)
- [ForumPostReportLink](#forumpostreportlink)
- [Feedback](#feedback)
- [BugReport](#bugreport)
- [BugReportEvidence](#bugreportevidence)
- [ApiAccessLog](#apiaccesslog)
- [ApiIncidentReport](#apiincidentreport)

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
