## Oleksandr Kobtsev — Senior QA Engineer

**Manual, API & integration testing · AI-augmented QA · ISTQB CTFL**<br>
Batumi, Georgia — GMT+4, full EU overlap · Remote only · Ukrainian citizen

I own quality end-to-end for a travel marketplace: **50 tour-operator integrations, 100+ integration
modules, 8–11M monthly transitions to partner checkout**, shipped on a daily release cycle. I built the
QA function there from scratch — test strategy, bug-tracking rules, SLAs, hundreds of test cases — and
I manage a test engineer's work.

AI is part of my working pipeline, not a demo: Claude Code and Cursor daily, a multi-agent review
pipeline, and my own MCP servers for six production systems (Jira, Confluence, Kibana, ClickHouse,
SQL, Redis).

---

### Selected work

**[AI-assisted test automation](https://github.com/sashakobtsev21-stack/mynewplaywrightproject)** — Playwright + TypeScript · Anthropic API<br>
A working E2E/API suite with an engineered LLM layer on top: prompts kept as versioned files with
declared input/output contracts, zod-validated structured outputs with truncation recovery, BM25
retrieval grounding, retry with exponential backoff + jitter, an eval suite, and per-call cost and
latency traces. Secret-scanning gate in CI. **[Live Allure report →](https://sashakobtsev21-stack.github.io/mynewplaywrightproject/)**

**[QA portfolio — test documentation](https://github.com/sashakobtsev21-stack/qa-portfolio)** — strategy · plan · cases · checklists<br>
Test strategy, a feature test plan, 24 test cases each traced to the design technique that produced
it, checklists, and applied test-design techniques — written against a live public system rather than
an invented one, so every claim can be re-run. Includes **five real defects found while writing it**,
three of them High: an endpoint that hangs instead of validating, bookings accepted with check-in
dates in the past, and bookings accepted for rooms that do not exist.

**[Tour search comparison](https://github.com/sashakobtsev21-stack/sletatandtourvisor_search)** — Python · Playwright (async) · FastAPI · React<br>
One set of search parameters, five booking platforms queried in parallel through headless browsers,
results normalised and compared. Multi-user access with tariffs, multi-search across directions,
URL verification and a health-check gate that blocks a run when a platform's form structure breaks.
**474 automated tests** (412 pytest + 62 vitest, measured on a clean checkout) plus a
**658-case live test catalog** run from the admin dashboard.

**[Towerpolis](https://github.com/sashakobtsev21-stack/Towerpolis)** — Unity 6.3 · C#<br>
A 3D physics tower-stacker whose scoring, grading and economy live in a **Unity-free core library**, so
they are deterministic and unit-testable: **321 NUnit tests, green in CI**. Physics is deliberately kept
out of anything that must reproduce across devices.

---

### What I work with

| | |
|---|---|
| **Testing** | Functional, regression, integration, smoke, exploratory, usability · web + iOS/Android · cross-browser (BrowserStack) · test design techniques · SDLC/STLC |
| **API & integrations** | REST, Postman, Swagger · contract and negative testing · async scenarios and eventual consistency · 50 external providers, 100+ modules |
| **Data & debugging** | SQL (PostgreSQL, MSSQL, ClickHouse), Redis · Kibana/Elastic · Grafana dashboards · Chrome DevTools, Fiddler · JMeter |
| **Automation** | Playwright + TypeScript, pytest, Page Object, Allure · Git, GitHub Actions, GitLab CI |
| **AI in QA** | Claude Code, Cursor, multi-agent pipelines · prompt engineering · custom MCP servers · LLM evaluation |
| **Documentation** | Test plans, test cases, checklists, bug reports · Jira, Confluence, TestRail |

---

### Contact

[![Email](https://img.shields.io/badge/Email-sashakobtsev21%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:sashakobtsev21@gmail.com)
[![Telegram](https://img.shields.io/badge/Telegram-%40alexandrkobtsev-26A5E4?logo=telegram&logoColor=white)](https://t.me/alexandrkobtsev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/aleksandr-kobtsev-b43484248)


Languages: Ukrainian, Russian — native · English — B2 written, B1+ spoken
