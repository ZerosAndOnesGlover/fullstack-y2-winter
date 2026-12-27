# FS 120 · Java for Backend Engineers

**Module:** FS 120 · Java for Backend Engineers **Break:** B2 · Winter Break 2, Year 2 (Sophomore), Weeks 0–2 **Dates:** Mon 20 Dec 2027 – Fri 7 Jan 2028 **Credits:** 3 **Prerequisites:** B1 (*Applied*), CSE PROG 102, PROG 201 **Source materials:** `0. FS 120 - Java for Backend Engineers`

The CSE degree teaches almost no Java, yet Java carries the next three years of the track: Spring (FS 130), Android (FS 131) and JavaFX (FS 160). So FS 120 teaches **the whole language**, in two parts:

- **Weeks 0–1:** the language, from the first `javac` to concurrency, with every difference from the C++ you know named. References aren't pointers, generics aren't templates, and `==` on strings doesn't do what you expect.
- **Week 2:** a backend **by hand**, with no framework: the JDK's HTTP server, Jackson and JDBC.

---

## Topics

| Week | Topic | Lectures |
|---|---|---|
| [0](week0/README.md) | The Language, From C++ to Java | L01 The Platform: From C++ to Java · L02 Types, Values and Operators · L03 Control Flow and Methods · L04 Strings and Arrays · L05 Classes and Objects · L06 Building and Testing: Gradle and JUnit · L07 Inheritance, Interfaces and Polymorphism · L08 Records, Enums, Sealed Types and Pattern Matching |
| [1](week1/README.md) | The Standard Library in Depth | L09 Exceptions · L10 Generics · L11 The Collections Framework · L12 Lambdas, `Optional` and Streams · L13 Packages, Nested Classes, Modules and Style · L14 Files, Time, Numbers and Text · L15 Concurrency on the JVM |
| [2](week2/README.md) | A Backend by Hand | L16 HTTP by Hand · L17 JSON with Jackson · L18 JDBC and PostgreSQL · L19 A Service: Wired, Logged and Shipped |

Each `weekN/` folder has its own README with that week's day-by-day schedule, its lectures and its answer sheets. Each also has a `practice/` folder for lecture try-its that is never submitted.

---

## Assessment

| Component | Weight | Items | Answer sheets |
|---|---|---|---|
| Tickets | 45% | T1 (Applied's domain in Java, 100 pts); T2 (Queries and reports with collections and streams, 100 pts); T3 (The applications API by hand, 100 pts); T4 (Wired, configured and shipped, 100 pts) | `week0/T1.md`, `week1/T2.md`, `week2/T3.md`, `week2/T4.md` |
| Code Review | 15% | CR T1 (PR for T1, 10 pts); CR T2 (PR for T2, 10 pts); CR T3 (PR for T3, 10 pts); CR T4 (PR for T4, 10 pts); CR Project (PR for the v0.1.0 release, 10 pts) | `week0/CR T1.md`, `week1/CR T2.md`, `week2/CR T3.md`, `week2/CR T4.md`, `week2/CR Project.md` |
| Checkpoint | 10% | Checkpoint (A small JSON service in plain Java, 90 minutes, 100 pts) | `week2/Checkpoint.md` |
| Module Project + Demo | 30% | Project (applied-java v0.1: interchangeable with Node, released, and a demo, 100 pts) | `week2/Project.md` |
| Labs | 0% | Lab 1 (Java warm-ups, 6 pts); Lab 2 (A bank statement and a link checker, 6 pts); Lab 3 (The guestbook in Java, 6 pts) | `week0/Lab 1.md`, `week1/Lab 2.md`, `week2/Lab 3.md` |

Weights follow TRACK POLICIES §4; the gradebook is `2. Gradebook/Year2 Sophomore/0 Winter/FS 120.md`. Labs are formative and checked off per ✅ CHECKPOINT.

---

## Repositories

| Repo | Holds |
|---|---|
| `applied-java` | T1–T4, Project |
| `fs120-checkpoint` | Checkpoint (the delivery is a pull request) |

Each is its own GitHub repo, cloned in `4. Submissions/Repos/`; issues and pull requests are opened there, and the answer sheet links to them. Labs and checkpoints are committed here unless listed above.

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
