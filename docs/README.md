# OctoAcme Project Management Docs

This folder contains OctoAcme's project management process documents. The content below provides a short summary of our core processes and direct links to each document in this repository's docs/ folder.

OctoAcme's project management approach centers on a lightweight, documented lifecycle that moves work from initiation through planning, execution, release, and continuous improvement. Projects start with a concise one‑pager that captures the problem, objectives, success metrics, stakeholders, and a high‑level timeline. Planning formalizes that intent into a prioritized backlog with clear acceptance criteria and a Definition of Done, a release plan and milestone map, and a simple risk register. Decision gates ensure success metrics, stakeholder alignment, and team availability before advancing from initiation to planning.

Work is organized around predictable team rhythms and a visible project board workflow. Teams run short daily standups, weekly delivery syncs, and demos at the end of each sprint or milestone; the project board typically uses Backlog → Ready → In Progress → In Review → QA → Done. The pull request process emphasizes small, reviewable changes (guideline: <= 400 lines), explicit acceptance criteria and issue links in PR descriptions, and automated CI checks (tests and linters) before requesting review; at least one approval is required to merge. Execution artifacts and checklists (branching conventions, CI configuration, demo scheduling, and weekly risk updates) ensure consistent delivery practices.

Roles and responsibilities are explicit: Product Managers define outcomes and success metrics and prioritize the backlog; Project Managers coordinate delivery, schedules, risks, and stakeholder communications; Developers implement features, tests, and documentation; and QA validates acceptance and helps maintain quality. Cross‑role collaboration is supported by templates and regular cadences—weekly PM + PdM syncs, twice‑weekly or daily team standups, and monthly stakeholder updates—plus escalation paths that move issues from team triage up to PM, Product Lead, and sponsor as needed.

Quality assurance is multi‑layered and integrated into the pipeline: unit tests for new logic, integration tests where applicable, end‑to‑end smoke tests for critical flows, security scans in CI, and manual QA when necessary. Releases follow a checklist (pre‑release acceptance criteria, passing CI/security scans, release notes, rollback plans and smoke tests) and an incident playbook for rollbacks and on‑call notifications. Retrospectives after sprints, releases, or incidents capture action items and feed continuous improvement back into the backlog so processes and runbooks evolve over time.

Quick links

- [Project Management Overview](octoacme-project-management-overview.md) — A concise introduction to how OctoAcme runs projects, roles, principles, and key artifacts.
- [Project Initiation Guide](octoacme-project-initiation.md) — Steps to validate and authorize work, one-pager template, and initiation checklist.
- [Project Planning](octoacme-project-planning.md) — How to turn initiatives into plans, backlog templates, estimation, and planning checklist.
- [Execution & Tracking](octoacme-execution-and-tracking.md) — Day-to-day execution guidance, workflows, QA, reporting, and blocker escalation.
- [Risk Management & Communication](octoacme-risks-and-communication.md) — Risk register format, communication templates, and escalation paths.
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — Deployment checklist, release types, rollback playbook, and release notes template.
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — Running retros, tracking action items, and culture for continuous improvement.
- [Roles & Personas](octoacme-roles-and-personas.md) — Role summaries and responsibilities used across the process docs.

How to propose updates

To add or update content in these process documents, use the "Add Content to Project Management Process Docs" issue template in .github/ISSUE_TEMPLATE/ (select the document to update or choose "<new document>" to add a new file). Provide a summary, rationale, and suggested content where possible. Example: open an issue using the template and reference this README and the specific document you want to change.
