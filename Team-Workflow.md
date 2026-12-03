# Team Workflow

Full conventions: [`Documentation/Naming_Conventions.md`](https://github.com/taramard/CareerConnect/blob/main/Documentation/Naming_Conventions.md).

## Planning

- One **milestone per sprint** (Sprint 1–4); every issue is assigned to one.
- The **project board** tracks issues through To Do, In Progress, Review and Done.
- Meeting minutes and contribution logs for each sprint are in `Sprint_Deliverables/`.

## User stories, tasks and acceptance tests

| Item | Format | Example |
|---|---|---|
| User story issue | `[US-<n>] <title>` | `[US-03] Archive and restore a job posting` |
| Task sub-issue | `[US-<n>.<t>] <task>` | `[US-03] Build archive and restore endpoints` |
| Acceptance test sub-issue | `[US-<n>] AT-<n>.<t> <name>` | `[US-03] AT-03.1 Archive moves posting to the Archived list` |

Sprint and feature are tracked with **labels**, not in the ID, so a story keeps its ID if it moves sprint.

## Branches and commits

- `main` is always working and deployable.
- One short-lived branch per story or fix: `feature/US-<n>-<description>` or `fix/US-<n>-<description>`.
- Commit messages: `US-<n>: <what changed>`.

## Pull requests

1. Open a PR into `main` that links its issue.
2. Another team member reviews it; the author addresses the comments with follow-up commits.
3. CI must be green and the PR approved by someone other than the author before merging.

## Testing

- Tests are in `server/tests/<feature>.test.js` and run with `npm test`.
- Acceptance test IDs (`AT-xx.y`) are in the test names, so each test traces back to its story.
- Each test file uses its own in-memory SQLite database.
- How to add tests: [`Documentation/Unit-tests.txt`](https://github.com/taramard/CareerConnect/blob/main/Documentation/Unit-tests.txt).

## Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request to `main`:

1. Install dependencies (`npm ci`, Node 20)
2. **Static analysis with ESLint** – errors fail the build; the report is saved as the `eslint-report` artifact
3. Syntax-check every backend and frontend JavaScript file
4. Install the Python AI service dependencies
5. Run all tests (`npm test`)
6. Start the server and check it does not crash

Sprint 4 static analysis: 7 warnings found and resolved, 0 remaining. See [`Sprint_4_Static_Analysis_Report.md`](https://github.com/taramard/CareerConnect/blob/main/Sprint_Deliverables/Sprint_4/Sprint_4_Static_Analysis_Report.md).

## AI usage logging

Every AI-assisted task gets an entry in `AI_Log/<name>/` following [`AI_Usage_Convention.md`](https://github.com/taramard/CareerConnect/blob/main/Documentation/AI_Usage_Convention.md).
