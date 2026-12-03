# AI Features

Both features run in the Python service in `server/resume-api/` and call the Groq API with the model **`openai/gpt-oss-120b`**. The key is stored in `server/resume-api/.env` and never committed.

## 1. AI resume feedback (US-10)

**Problem it solves.** Job seekers often don't know how strong their resume is or what to change.

**How users reach it.** On the profile page, the *Get AI Feedback* section: choose a resume (PDF or DOCX, up to 5 MB) and submit.

**How it works.**
1. `POST /api/resume-feedback` receives the file.
2. `extract.py` extracts the text (pdfplumber for PDF, python-docx for DOCX).
3. `feedback.py` sends the text with a system prompt to the model, at temperature **0.3** for consistent answers.
4. The page shows strengths, gaps and suggested wording.

**Validation.** Acceptance tests in `server/tests/resume-feedback.test.js`:
- AT-10.1: a valid resume returns strengths, gaps and suggested wording within 30 seconds.
- Edge cases: no file, `.png`, old `.doc`, wrong field name, file over 5 MB (413), corrupt PDF or DOCX (clean 422, no crash), wrong HTTP method (405).
- AT-10.2: when the AI fails, the user sees a friendly message with no technical details, can retry, and gets feedback once the service is back.

Outputs were also reviewed by hand with sample resumes.

**Limitations.** Only PDF and DOCX; scanned (image-only) PDFs have little extractable text; the quality depends on the model, so the feedback is advice, not a judgement; resume text is sent to the AI provider.

## 2. AI job recommendations

**Problem it solves.** Finding relevant jobs among many postings takes time.

**How users reach it.** Recommended jobs on the job seeker's home page and jobs page, based on their saved job preferences and resume.

**How it works.**
1. `server/recommendations.js` collects the user's preferences, resume text and open jobs, and calls `POST /api/job-recommendations`.
2. `recommend.py` asks the model, at temperature **0.2**, to score each job and give a short reason.
3. The page shows the jobs ranked by score, with the reason.

**Validation.** Tests in `server/tests/job-recommendations-ai.test.js` and `job-recommendations.test.js`:
- Returns a score and a reason for the jobs sent.
- Refuses a request with no jobs, or with neither preferences nor a resume (400).
- AI down: friendly message, no technical details (502).

**Limitations.** Scores are the model's estimate, not a guarantee of fit; results depend on how complete the profile and preferences are; needs the AI service running.

## Use of AI during development

Each member records AI use in `AI_Log/<name>/` using the format in [`Documentation/AI_Usage_Convention.md`](https://github.com/taramard/CareerConnect/blob/main/Documentation/AI_Usage_Convention.md): task, purpose, prompt or link, what was suggested, how it was validated, and whether it was accepted, modified or rejected.
