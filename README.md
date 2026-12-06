# Portfolio

Personal portfolio served by GitHub Pages at `https://shresht-y.github.io`. Project pages
show **live progress** pulled from private repositories (NetKnight, PAIOS, RootNote) without
publishing their source code.

## How it works

```
private project repos ──(read-only token)──► GitHub Action in this repo
                                               1. scripts/collect.mjs → site/data/generated/site.json
                                               2. upload site/ → GitHub Pages
```

The Action runs once a day (09:00 UTC), on manual dispatch, on pushes here and (optionally)
instantly when a project repository pings it.

**What leaves a private repository** — only this allowlist, enforced in `scripts/collect.mjs`:
task numbers, titles and statuses from `tasks/task-status.json`, task headings and `task` issues
(open/closed, milestone, labels); repository visibility and last push time; phase names;
ADR titles and statuses; the `STATUS.md` capability table (NetKnight); commit dates, short SHAs
and subject lines; language byte totals; latest CI conclusion. No file contents, diffs or
commit bodies. Commit subjects matching `commitFilter.exclude` in `config/projects.json`
are hidden; emails and local paths are redacted. **Every visible commit subject is public**,
so write them accordingly.

## Layout

| Path | Purpose | Edit by hand? |
|---|---|---|
| `site/data/profile.json` | Your name, bio, links, skills | **Yes — fill in the TODOs** |
| `config/projects.json` | Projects, descriptions, highlights, repos/branches to read | Yes |
| `site/index.html`, `site/project.html` | Page shells | Yes (UI) |
| `site/assets/style.css` | All styling; colours are tokens at the top | Yes (UI) |
| `site/assets/app.js` | Renders pages from the JSON | Yes (UI) |
| `site/assets/diagrams/*.svg` | Per-project architecture diagrams | Yes |
| `site/data/generated/` | Collector output — git-ignored, built in CI | No |
| `templates/notify-portfolio.yml` | Optional instant-update ping for project repos | Copy |

## Local preview

Needs Node 20+ and the project repositories checked out as siblings of this folder
(paths are `localPath` in `config/projects.json`). No `npm install` is needed — there are no
dependencies.

```text
node scripts/collect.mjs --local
node scripts/serve.mjs
```

Open http://127.0.0.1:4173/.

## One-time GitHub setup

1. **Create the repository** `shresht-y/shresht-y.github.io` (public), push this folder to `main`.
2. **Create a read-only token**: GitHub → Settings → Developer settings → Fine-grained tokens.
   - Repository access: *Only select repositories* → NetKnight, PAIOS, PAIOS-Front-End, RootNote.
   - Permissions: **Contents: Read-only**, **Actions: Read-only** (for CI status), **Issues: Read-only** (for
     RootNote's task board); Metadata is implied.
   - Set an expiry and a calendar reminder; when it expires the site stops updating (it keeps the last version).
3. **Store it**: this repo → Settings → Secrets and variables → Actions → New secret
   `PORTFOLIO_READ_TOKEN`.
4. **Enable Pages**: Settings → Pages → Source: **GitHub Actions**.
5. Actions tab → *Build and deploy portfolio* → **Run workflow**. The site appears at
   `https://shresht-y.github.io` within a minute or two.

### Optional: instant updates on push

`templates/notify-portfolio.yml` rebuilds the site on a push, when a `task` issue is opened,
closed, edited, relabelled or moved to another milestone, and when a phase milestone opens or
closes. Where it is installed (2026-12-06):

| Repository | Branches | State |
|---|---|---|
| RootNote | `main`, `develop`, `phase-3` | installed |
| praetorium | `develop` via PR #19 | waiting for merge; reaches `main` on the next release |
| wire-legion | `develop` via PR #9 | needs the `human-approved-guardrails` label, then merge |
| NetKnight, PAIOS | — | not installed |

To turn it on, for each repository:

1. Create one fine-grained token scoped to **only** `shresht-y.github.io` with
   **Contents: Read and write** (required to send `repository_dispatch`).
2. Add it to the project repo as secret `PORTFOLIO_DISPATCH_TOKEN`. Until then the workflow
   passes with a notice and sends nothing.
3. For a new repository, copy `templates/notify-portfolio.yml` to
   `.github/workflows/notify-portfolio.yml`. Push events use the copy on the branch pushed to;
   issue and milestone events use the one on the default branch.

Each run costs a few seconds of that repository's Actions minutes.

## How progress is calculated

- **Tasks** come from GitHub task issues (the standard from now on), from numbered task files in
  the repository, or both:
  - **Issues** (`progress.issues`): issues with the `task` label, titled `Task <id>: <title>`
    (`Task 031`, `Task 2f`), each in a milestone named `Phase <n> — <name>`. Closed = complete;
    open with a label in `activeLabels` (e.g. `legion:in-progress`) = in progress; otherwise the
    lowest open task is up next. Only issue numbers, titles, open/closed state, milestone titles,
    label names and update times are read.
  - **Task files** (`registry` + `taskPattern`, e.g. `tasks/phase-1/012-*.md`): status from the
    repo's `tasks/task-status.json` (a per-task `status`, otherwise `completed_through` / `next_task`).
- **Phases**: `progress.phases` lists the whole plan (number → name), so later phases appear before
  they have tasks. `completedPhases` marks phases finished before the project tracked tasks this way.
- **Phase bar**: tasks done out of tasks written so far in the phase being worked on. A phase that
  has started with no tasks written yet shows an empty bar saying so.
- **Roadmap track** (replaces the old "Overall" bar): one segment per phase, or per roadmap
  milestone when `milestoneForPhase` maps phases onto `roadmap`. Finished phases are full, the
  current one fills by its own task count, later ones are empty. It deliberately has no single
  percentage: phases differ in size and later ones aren't broken into tasks yet, so a percentage
  would claim precision the plan doesn't have.
- **Order**: projects are sorted by last activity — the newest of the latest commit on any
  branch, the last push, and the last change to a task issue.
- **Public/Private tag**: read from the repositories' visibility (`mixed` → "Partly public");
  `visibility` on a project overrides it.
- **Which branch**: with `"branch": "auto"`, every branch (minus `branchExclude`) is checked and
  the registry showing the most progress wins (highest `completed_through`, then newest commit).
  Starting a new phase branch needs no config change.
- **Commits**: `"branches": "all"` reads every branch except `branchExclude`; `label` sets the
  repository name shown on the site.
- **Board-only projects** (Praetorium, Wire Legion) need just `repo`, `phases`, `completedPhases`
  and `issues` under `progress`; no `registry` or `taskPattern`.
- **Repos that moved from task files to a board** (RootNote), all opt-in under `progress`:
  - `taskCommits`: a regex capturing the task number from commit subjects (`^Task\s+0*(\d+):`).
    A task with such a commit is complete, and branches without a registry can win "auto" by the
    highest task they have a commit for.
  - `issues` as above: task issues add tasks written after the move and settle open/closed for
    the rest. Private repositories need **Issues: Read-only** on the token; without it (or without
    `gh` in `--local` mode) the collector warns and falls back to task files and commits.
  - `sequential`: tasks finish strictly in order, so every task below the highest complete one is
    complete.

## Adding a project

Add an entry to `config/projects.json`. `progress` is optional; without it a project still
gets commits, activity and languages. `taskPattern` must capture `(phase)` and `(task number)`.
Add the repository to the read token's repository list (public repositories need no change:
the token reads them anyway). For an open-source project, `links` and `sourceNote` show a GitHub
link in place of the code-access notice, and `status` describes progress when there is no task
registry.

## Notes

- GitHub disables scheduled workflows in a repository with no activity for 60 days; a push
  here or a manual run re-enables them.
- Without a license file, the code in this repository is all rights reserved by default.
