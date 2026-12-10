# .github/

Repository templates and continuous integration workflows.

| Path | Purpose |
|---|---|
| [`ISSUE_TEMPLATE/user-story.md`](ISSUE_TEMPLATE/user-story.md) | Agile user story and fenced Gherkin acceptance-criteria template |
| [`pull_request_template.md`](pull_request_template.md) | Issue linkage (`Closes #N`), target SemVer, verification gates, and authorship check |
| [`workflows/ci.yml`](workflows/ci.yml) | Automated pull-request build, typecheck, and Vitest suite gate |
| [`workflows/pages.yml`](workflows/pages.yml) | Production Vite build and GitHub Pages deployment on push to `main` |
