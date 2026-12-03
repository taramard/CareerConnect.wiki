# Features

User stories are in [`Documentation/User_Stories.txt`](https://github.com/taramard/CareerConnect/blob/main/Documentation/User_Stories.txt). Each story is an issue titled `[US-xx]`, with its tasks and acceptance tests (`AT-xx.y`) as sub-issues.

## User management

| Feature | Story |
|---|---|
| Registration as a job seeker or recruiter; passwords hashed with scrypt | US-01 |
| Login and logout with JWT sessions, redirected by role | US-02 |
| Job seeker profile, photo and description | US-03 |
| Resume upload, replacement and management (PDF / DOCX) | US-04 |
| Recruiter / company profile | US-15 |

## Job search and applications

| Feature | Story |
|---|---|
| Search by keyword, location and category (keyword also matches related words) | US-06 |
| Job posting detail page | US-06 |
| Apply to a job with confirmation | US-07, US-12 |
| Track status: Applied, Under Review, Interview, Offered, Rejected | US-08, US-14 |
| Application history | US-08 |
| Save favourite jobs | US-09 |

## Recruiter features

| Feature | Story |
|---|---|
| Create, edit and archive job postings | US-05 |
| Review and filter applicants | US-13 |
| Change candidate status | US-13 |
| Browse candidates, keyword search in resumes, privacy toggle and contact requests | US-11 |
| Invite candidates to apply | [US-xx] |

## Notifications and analytics

| Feature | Story |
|---|---|
| In-app notifications and reminders | [US-xx] |
| Dashboards with application metrics | [US-xx] |

## AI features

| Feature | Story |
|---|---|
| AI resume feedback | US-10 |
| AI job recommendations | [US-xx] |

Details in [[AI Features]].
