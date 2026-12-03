# Team Resource Hub

Course project for **MCSP1433 Software Project Management & Configuration — Project 01 (SPMP)**, group **Apex**.

Team Resource Hub is a small web catalogue where students browse, search and manage curated
learning-resource links by category. The backlog, sprints and acceptance criteria live in Jira;
this repository holds the source code and the configuration-management assets.

| Item | Link |
| --- | --- |
| Jira board | https://smartcampus360g3.atlassian.net/jira/software/projects/TRH/boards/2 |
| Jira backlog | https://smartcampus360g3.atlassian.net/jira/software/projects/TRH/boards/2/backlog |
| SPMP document | [SPMP.md](SPMP.md) in this repository |

## Team

| Member | Student ID | GitHub handle | Scrum role |
| --- | --- | --- | --- |
| LIU WEIXIN | MCS261040 | @Baobaoshiniba | Product Owner |
| LI XINXIAN | MCS261037 | @Lilian487 | Scrum Master |
| ZHOU SHUN | MCS261052 | @zhoushun-mcs261052 | Developer |
| CHEN CANHUI | MCS261024 | @kotoumi86 | Developer |
| LI YUANHAO | MCS251082 | @golden114514 | Developer |

Module ownership (M1–M5) and the Scrum roles are recorded in [SPMP.md](SPMP.md), section 1.

## Branch model

We follow a feature-branch workflow:

| Branch | Purpose | Rules |
| --- | --- | --- |
| `main` | Production-ready releases | Protected: pull request only, 1 approval, no force push, no deletion |
| `develop` | Integration of reviewed features | Receives pull requests from `feature/*` and `bugfix/*` |
| `feature/[JIRA-KEY]-short-desc` | One user story, branched from `develop` | e.g. `feature/TRH-6-resource-browsing` |
| `bugfix/[JIRA-KEY]-short-desc` | One defect, branched from `develop` | e.g. `bugfix/TRH-13-password-validation` |

## Commit messages

Format: `[JIRA-KEY] <type>: <short description>`

```
[TRH-6] feat: add resource browsing page skeleton
[TRH-9] fix: keep theme choice after reload
[TRH-16] docs: document category management rules
```

Allowed types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`. Every commit references the Jira
issue it serves so that Jira links the commit to the work item.

## Pull request rules

1. Title starts with the Jira key, e.g. `[TRH-6] feat: add resource browsing page skeleton`.
2. The description references the story (`Closes TRH-6`) and lists the acceptance criteria covered.
3. At least **1 peer approval** and no unresolved conversations before merging.
4. Feature and bugfix branches merge into `develop`; `develop` merges into `main` only at a sprint
   release. Direct pushes to `main` are blocked by branch protection.

## Local workflow

```bash
git clone https://github.com/Lilian487/Team-Resource-Hub.git
git checkout develop

# start a story
git checkout -b feature/TRH-6-resource-browsing
# ... work ...
git commit -m "[TRH-6] feat: add resource browsing page skeleton"
git push -u origin feature/TRH-6-resource-browsing
```

Then open a pull request into `develop` and request a review from a teammate.

## Repository layout

```
.
├── README.md                      # this file
├── SPMP.md                        # software project management plan
├── .gitignore
├── .github/pull_request_template.md
└── src/index.html                 # static skeleton of the resource catalogue (TRH-6)
```

`src/index.html` is a static skeleton only: it lays out the category list and the search box that
TRH-6 and TRH-7 will turn into working features.

## Definition of Done

A story is done when: the code is peer-reviewed and merged into `develop` via pull request, tests
pass, no critical or high defects remain, documentation is updated, and the Product Owner has
checked the acceptance criteria. The full DoD and the risk matrix are in [SPMP.md](SPMP.md).
