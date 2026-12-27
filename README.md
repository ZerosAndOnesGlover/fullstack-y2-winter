# Year 2 · Winter Break · Submissions

**Student:** Adebayo Glover **Track:** Full-Stack Engineer (Web, Mobile, and Desktop), Year 2 (Sophomore) **Break:** B2 · Winter Break 2: Mon 20 Dec 2027 – Fri 7 Jan 2028 · 13 days · 78 hours **Repository:** `fullstack-y2-winter`

This repository holds everything submitted for B2 that does not need a repo of its own: one answer sheet per graded or checked item, and the code written for each lab and checkpoint. Ticket and project code lives in its own repos (see **Repositories**).

---

## Modules

| Folder | Module | Weeks | Dates | Sheets |
|---|---|---|---|---|
| [`0. FS 120/`](0.%20FS%20120/README.md) | Java for Backend Engineers | `week0/` – `week2/` | Mon 20 Dec 2027 – Fri 7 Jan 2028 | 14 |

Each module folder has a README listing its topics week by week, and each `weekN/` folder has one listing that week's schedule and answer sheets. FS 120 has `week0/` to `week2/`.

Every `weekN/` also has a `practice/` folder for lecture try-its and experiments. It is ignored by Git and never submitted, so anything meant for grading goes in `weekN/` itself.

---

## Repositories

| Repo | Holds |
|---|---|
| `applied-java` | FS 120: T1–T4, Project |
| `fs120-checkpoint` | FS 120: Checkpoint (the delivery is a pull request) |

These are separate GitHub repos, cloned side by side in `4. Submissions/Repos/`. A repo that carries on across modules collects each module's tickets and project as further pull requests.

---

## How each assessment is submitted

1. Ticket and project work follows the loop in TRACK POLICIES §5 in its own repo: a GitHub issue, a branch, a pull request, review, then a squash merge.
2. Lab and checkpoint code goes in the week folder (`labN/`, `checkpoint/`) unless the brief names a repo of its own.
3. The answer sheet's links are filled in (issue, pull request, deploy URL where the item is deployed, demo recording for projects), its checklist is ticked, and its frontmatter is set to `status: submitted`.
4. The sheet and any lab or checkpoint code are committed to `fullstack-y2-winter` and pushed.
5. After grading, the sheet's `score:` is filled in and its status set to `graded`; `python3 tools/gpa.py --sync --write`, run from `7. Track Registry/`, copies the score into the gradebook.

---

## What is ignored

- `.gitignore` at the repo root applies to every module: dependencies (`node_modules/`), build output (`dist/`, `build/`, `out/`, `target/`, `.gradle/`, `*.class`, `*.apk`, `*.aab`), editor and OS files (`.idea/`, `local.properties`, `.DS_Store`) and secrets (`.env`, `.env.*`; a `.env.example` is still committed).
- The rule `practice/` ignores every week's practice folder, so lecture try-its and experiments stay local. Anything meant for grading goes in `weekN/` itself.
- A folder that is a Git repository of its own (a Git exercise, a sandbox clone) is never committed here: it lives under `practice/` or is listed in `.gitignore` by the brief that creates it.

---

## Key dates

| Date | |
|---|---|
| Mon 20 Dec | FS 120 begins |
| Fri 24 Dec | Christmas Day, observed (no classes) |
| Fri 31 Dec | New Year's Day, observed (no classes) |
| Thu 6 Jan | FS 120 Checkpoint 09:00–10:30 |
| Fri 7 Jan | FS 120 ends: Project PR, `v0.1.0`, demo |
