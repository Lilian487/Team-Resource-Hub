# Software Project Management Plan — Team Resource Hub

- **Course:** MCSP1433 Software Project Management & Configuration
- **Project code:** Project 01 (SPMP)
- **Date:** 3 December 2026

## Project Identification & Tool Links

| Item | Value |
| --- | --- |
| Project / System Title | Team Resource Hub — a curated catalogue of learning-resource links |
| Course | Software Project Management & Configuration (MCSP1433) |
| Group | Apex (5 members) |
| GitHub Repository URL | https://github.com/Lilian487/Team-Resource-Hub |
| Jira Board URL | https://smartcampus360g3.atlassian.net/jira/software/projects/TRH/boards/2 |
| Jira Backlog URL | https://smartcampus360g3.atlassian.net/jira/software/projects/TRH/boards/2/backlog |

## 1. Team Organization & Scrum Roles

| Student Name | Student ID | GitHub Handle | Scrum Role    | Technical Focus                                                                     |
| ------------ | ---------- | ------------- | ------------- | ----------------------------------------------------------------------------------- |
| LIU WEIXIN   | MCS261040 | @Baobaoshiniba  | Product Owner | Backlog ownership and priorities; system configuration, backup & role boundary (M5) |
| LI XINXIAN   | MCS261037  | @Lilian487    | Scrum Master  | Ceremonies and blockers; resource & category management, click statistics (M4)      |
| ZHOU SHUN    |  MCS261052 |  @zhoushun-mcs261052   | Developer     | Frontend / UI, theme, localisation, responsive layout (M2)                          |
| CHEN CANHUI  |  MCS261024  | @kotoumi86   | Developer     | Authentication and account security (M3)                                            |
| LI YUANHAO   |  MCS251082 |  @golden114514    | Developer     | Browsing, search and catalogue data (M1)                                            |

> Scrum note: in a five-person student team the Product Owner and Scrum Master also implement and test
> stories.

## 2. Project Overview & MVP Scope

### 2.1 Problem statement

Students collect useful links — course portals, tools, past papers, department notices — in chat
groups and personal browser bookmarks, where the same link is duplicated, silently dies and cannot be
searched. Nothing tells a student which links the class currently relies on, and nothing lets staff
retire an outdated one. Team Resource Hub is a small web catalogue in which an administrator curates
resource links by category while any student browses, searches and opens them in a consistent,
personalised interface.

### 2.2 Minimum Viable Product (MVP) scope

| In scope — core deliverables this semester | Out of scope — excluded to prevent scope creep |
| --- | --- |
| 1. Public catalogue of active resources grouped by administrator-defined categories, with keyword search (M1, TRH-6/7/8) | 1. Native iOS/Android application (responsive web only) |
| 2. Interface personalisation: light/dark theme, Chinese/English switch, responsive layout (M2, TRH-9/10/11) | 2. Automatic dead-link crawling or scheduled link validation |
| 3. Accounts: secure login/logout, self-registration, password change (M3, TRH-12/13/14) | 3. Third-party SSO (Google, Microsoft, university LDAP) — local accounts only |
| 4. Administration: resource and category maintenance, click statistics (M4, TRH-15/16/17) | 4. Multi-tenant hosting for other faculties, file uploads and attachments |
| 5. System configuration: site settings, backup-and-reset of link data, editor/owner role boundary (M5, TRH-18/19/20) | 5. Mobile push notifications and e-mail digests |

## 3. Software Configuration Management (SCM) Plan

### 3.1 Version control & branching strategy

The team follows a feature-branch workflow. Every branch other than `main` and `develop` is created
from `develop` and named after the Jira issue it serves.

| Branch | Purpose | Rules |
| --- | --- | --- |
| `main` | Production-ready releases | Protected: no direct pushes, pull request required, 1 approval, no force push, no deletion |
| `develop` | Integration branch for completed and reviewed features | Receives pull requests from `feature/*` and `bugfix/*`; merged into `main` only at a sprint baseline |
| `feature/[JIRA-KEY]-short-desc` | One user story | e.g. `feature/TRH-6-resource-browsing-skeleton` |
| `bugfix/[JIRA-KEY]-short-desc` | One defect found in testing | e.g. `bugfix/TRH-13-password-length-validation` |

Branch protection on `main` is enforced in GitHub (Settings → Branches → rule for `main`):
*Require a pull request before merging*, *Required approvals: 1*, *Do not allow bypassing the above
settings*, force pushes and deletions disabled.

### 3.2 Commit message & pull request policy

Commit message format: `[JIRA-KEY] <type>: <short description>`, where `<type>` is one of `feat`,
`fix`, `docs`, `test`, `refactor`, `chore`.

```
[TRH-6] feat: add resource browsing page skeleton
[TRH-6] docs: add project README and gitignore
[TRH-13] fix: reject passwords shorter than eight characters
```

Pull request rules:

1. The title starts with the Jira key and mirrors the commit style.
2. The description references the story (`Closes TRH-6`) and lists the acceptance criteria covered;
   `.github/pull_request_template.md` provides the checklist.
3. At least **1 peer approval** and zero unresolved conversations before merging; the author may not
   approve their own pull request.
4. Feature and bugfix branches merge into `develop`; `develop` merges into `main` only at a sprint
   baseline, so `main` always contains a reviewed, releasable state.

Because the Jira–GitHub integration is installed for the repository, every commit and pull request
carrying a `TRH-` key appears in the corresponding issue's Development panel.

## 4. Agile Execution & Sprint Roadmap

### 4.1 Scrum ceremonies schedule

| Ceremony | When | Duration | Channel |
| --- | --- | --- | --- |
| Sprint Planning | Monday 20:00 on the first day of each 2-week sprint | 45 min | Google Meet |
| Daily Stand-up | Weekdays 21:30 (written: yesterday / today / blockers) | 10 min | Team WhatsApp group |
| Sprint Review | Friday 20:00 of the second week (demo to the Product Owner) | 30 min | Google Meet |
| Sprint Retrospective | Immediately after the Review | 20 min | Google Meet |

Sprint length is fixed at **2 weeks**. Story points use the Fibonacci scale (1, 2, 3, 5, 8); no story
exceeds 8 points, and anything larger is split before planning.

### 4.2 Sprint release plan

| Sprint | Dates | Primary Sprint Goal | Target Epics / Modules | Stories (points) | Total |
| --- | --- | --- | --- | --- | --- |
| Sprint 1 | 14 – 27 Dec 2026 | Browsing and authentication foundation: catalogue, search, theme, login, link management | M1, M2, M3, M4 | TRH-6 (3), TRH-7 (5), TRH-9 (3), TRH-12 (8), TRH-15 (8) | 27 |
| Sprint 2 | 28 Dec 2026 – 10 Jan 2027 | Interface personalisation and admin resource management | M2, M3, M4 | TRH-10 (3), TRH-11 (5), TRH-13 (5), TRH-16 (5) | 18 |
| Sprint 3 | 11 – 24 Jan 2027 | Content localisation, self-registration, click analytics and site configuration | M1, M3, M4, M5 | TRH-8 (2), TRH-14 (5), TRH-17 (3), TRH-18 (5) | 15 |
| Sprint 4 | 25 Jan – 7 Feb 2027 | Demo, integration testing and project close-out | M5 | TRH-19 (3), TRH-20 (5) | 8 |

Total scope: 5 epics, 15 user stories, **68 story points** across four sprints (14 Dec 2026 – 7 Feb 2027).

### 4.3 Initial product backlog — Sprint 1 stories

| Jira ID | User story (As a… I want… so that…) | Key acceptance criteria | Points |
| --- | --- | --- | --- |
| TRH-6 | As a visitor, I want to browse active resources grouped by category so that I can find available links quickly. | • Only active resources are listed, grouped by category<br>• Categories follow the administrator's order<br>• An empty category is labelled instead of dropped | 3 |
| TRH-7 | As a visitor, I want to filter resources by keyword so that I can locate the target resource quickly. | • Keyword matches name or description, case-insensitively<br>• No match shows an explicit message<br>• Clearing the keyword restores the full list | 5 |
| TRH-9 | As a user, I want to toggle light and dark themes so that the interface suits my reading conditions. | • One control switches theme without reloading<br>• Theme applies to all main screens<br>• Choice is stored and restored at next login | 3 |
| TRH-12 | As a registered user, I want to log in and out securely so that administrative pages stay protected. | • Valid credentials create a session; invalid ones show an error<br>• Protected pages redirect unauthenticated visitors<br>• Logout destroys the session | 8 |
| TRH-15 | As an administrator, I want to manage resource links so that the catalogue stays accurate. | • Create, edit, deactivate and delete a link<br>• Required fields and URL format validated<br>• Changes appear in the public catalogue | 8 |

## 5. Definition of Done (DoD)

A user story is moved to **Done** in Jira only when all of the following hold:

- [ ] Code is implemented, peer-reviewed through a GitHub pull request, and merged into `develop`.
- [ ] Unit and integration tests are written and pass without errors.
- [ ] No critical or high-severity defect remains open for the story.
- [ ] Relevant documentation (README, API endpoints, setup notes) is updated.
- [ ] The Product Owner has verified the implementation against the acceptance criteria recorded in Jira.
- [ ] The story's commits and pull request are visible in the Jira issue Development panel.

## 6. Risk Management Matrix

| ID | Risk description | Likelihood | Impact | Mitigation strategy |
| --- | --- | --- | --- | --- |
| R1 | Team members are unfamiliar with the selected tech stack | High | Medium | Run a two-hour onboarding workshop before Sprint 1; pair programming on the first two stories; keep the stack minimal (HTML/CSS/JS plus a lightweight backend) |
| R2 | Merge conflicts from parallel edits on shared files | Medium | Medium | One feature branch per story; modularise the codebase early; pull from `develop` daily; keep pull requests small |
| R3 | Scope creep delays MVP completion before the final demo | Medium | High | Product Owner enforces MoSCoW priority and freezes scope at the start of Sprint 4; new ideas move to the backlog, not the current sprint |
| R4 | Single owner of the Jira site and the GitHub repository creates a permission bottleneck | Medium | High | Add every member as a repository collaborator and a Jira member; nominate a second repository admin and a second Jira administrator; record who owns which credential in the team log |
| R5 | Course workload and the examination period reduce velocity mid-semester | Medium | Medium | Plan at 80% capacity; unfinished stories return to the backlog at Sprint Review and are re-planned instead of being carried silently |

