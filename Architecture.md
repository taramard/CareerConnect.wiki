# Architecture

CareerConnect is split into a static frontend, a Node.js/Express backend with a SQLite database, and a small Python service for the AI features.

```
 Browser (public/ – HTML, CSS, JavaScript)
     │
     ├──►  Main server        server/server.js     :3000   (Express)
     │        ├─ auth, profiles, jobs, applications, dashboard,
     │        │  notifications, candidates, invitations, recommendations
     │        └─ SQLite database (better-sqlite3, server/schema.sql)
     │
     ├──►  Resume server      server/resume_b.js   :3001   (Express + Multer)
     │        └─ resume upload, replacement, text extraction (PDF / DOCX)
     │
     └──►  AI service         server/resume-api/app.py  :5001   (Flask)
              ├─ POST /api/resume-feedback
              ├─ POST /api/job-recommendations
              └─ Groq API  (model openai/gpt-oss-120b)
```

## Frontend – `public/`

- Plain HTML pages (`login.html`, `jobs.html`, `job.html`, `applications.html`, `seeker-dashboard.html`, `recruiter-dashboard.html`, `post-job.html`, `job-applicants.html`, `browse-candidates.html`, `notifications.html`, …).
- One script per page in `public/scripts/` that calls the backend with `fetch`.
- Shared styles in `public/css/` and a shared header loaded by `include_header.js`.

## Backend – `server/`

| File | Responsibility |
|---|---|
| `server.js` | Express app, signup and login, mounts all routers |
| `auth.js` | JSON Web Tokens: signing and verifying |
| `db.js`, `schema.sql`, `seed.js` | SQLite access, schema and sample data |
| `jobSearch.js` | Job postings: search, filter, create, edit, archive |
| `applications.js` | Applying, status tracking and history |
| `analytics.js` | Dashboard metrics |
| `notifications.js` | In-app notifications and reminders |
| `candidates.js`, `invitations.js` | Recruiter candidate search and invitations |
| `recommendations.js` | Calls the AI service for job recommendations |
| `resume_b.js`, `readResume.js`, `resumeText.js`, `pdfFallback.js` | Resume upload and text extraction |
| `profilePhoto.js` | Profile photos |

Passwords are hashed with `crypto.scrypt` and a random salt. Logged-in requests carry a JWT.

## Database

SQLite tables: `users`, `profiles`, `resumes`, `jobs`, `job_skills`, `applications`, `application_status_history`, `saved_jobs`, `notifications`, `invitations`, `job_preferences`.

## AI service – `server/resume-api/`

| File | Responsibility |
|---|---|
| `app.py` | Flask routes, 5 MB upload limit, error handling |
| `extract.py` | Text extraction from PDF (pdfplumber) and DOCX (python-docx) |
| `feedback.py` | Resume feedback prompt and call to Groq |
| `recommend.py` | Job recommendation prompt and call to Groq |

The API key is read from `server/resume-api/.env` (`GROQ_API_KEY`) and is never committed. See [[AI Features]].

## Tests and CI

- Tests live in `server/tests/` and run with Node's built-in test runner (`npm test`). Each test file uses its own in-memory database.
- `.github/workflows/ci.yml` runs on every push and pull request to `main`. See [[Team Workflow]].
