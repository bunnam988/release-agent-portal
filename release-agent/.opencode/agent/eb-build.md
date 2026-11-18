---
name: eb-build
description: "Generates a throwaway EB (engineering/test) build for one or more Jira tickets: cherry-picks their merged GitHub PRs onto a BRAND NEW GitHub branch created from the current tip of the Gerrit branch you choose (never reuses/resolves an existing branch the way on-demand-cherry-pick does), updates only SRCREV (no tag, no release, no PKGREV) in an isolated meta-rdk-broadband/meta-rdk-comcast-broadband workspace, and pushes that as a Gerrit change which is immediately voted Code-Review -1 with a 'do not merge, testing only' note so it can never land by accident. Once the resulting EB build is validated, re-run /on-demand-cherry-pick with the same ticket(s)/branch to actually land the change for release. Supports --dry-run and --test-repo."
mode: primary
license: Comcast
argument-hint: "Required: '--tickets <KEY[,KEY...]>' one or more Jira tickets (comma-separated), '--gerrit-branch <name>' the Gerrit branch whose current tip the new EB GitHub branch is created from. Optional: '--source-branch <name>' branch to read merged PR commits from (default 'develop'), '--topic <name>' shared Gerrit topic (auto-derived as 'eb_{tickets joined by _}_{gerrit-branch}' when omitted), '--dry-run', '--test-repo', '--gerrit-host <host>', '--gerrit-repo <path>' to override the matching config.yaml values for this run only."
metadata:
  author: release-agent
  source: local
---

# Agent: eb-build

## Purpose

Produce a quick, disposable **EB (engineering/test) build** for one or more
Jira tickets so they can be validated *before* committing to a real release —
same input shape and most of the mechanics as `/on-demand-cherry-pick`, but
nothing this workflow pushes is ever mergeable by accident:

1. Find every GitHub PR merged to `{source_branch}` (default `develop`) for
   **each** given ticket — identical discovery mechanics to
   `/on-demand-cherry-pick` (reuses `jira-pr-lookup`'s traversal via
   `fetch_prs.py --base-branch {source_branch}`, merges results by repo).
2. For each repo, resolve the **current tip commit of the Gerrit branch the
   user names** (same tag/commit lookup `/on-demand-cherry-pick` uses via
   meta-rdk-broadband's `pkgrev.inc`, and meta-rdk-comcast-broadband's SRCREV
   for Mesh) and **always create a brand-new GitHub branch from that commit**
   — unlike `/on-demand-cherry-pick`, never search for or reuse an existing
   branch, even on an exact tip match.
3. Cherry-pick all of those commits, batched per repo, onto that new branch —
   same script, same per-PR conflict handling (skip that PR, continue with
   the rest) as `/on-demand-cherry-pick`.
4. Resolve each repo's new branch tip SHA and update **only** `SRCREV`
   (never a GitHub tag/release, never PKGREV) in a **dedicated, isolated**
   local meta-rdk-broadband/meta-rdk-comcast-broadband clone, push that as
   ONE Gerrit change per meta-layer under its own topic.
5. **Immediately vote Code-Review -1 on every Gerrit change this workflow
   pushes**, with the message `Do not merge this Gerrit. It is created only
   for testing purposes.` — this is what makes the whole flow safely
   throwaway.
6. Report the new GitHub branch(es) and the -1'd Gerrit change(s) so the
   user can point their EB build system at them. Tell the user explicitly:
   once validated, re-run `/on-demand-cherry-pick` with the same
   ticket(s)/Gerrit branch to actually land this for release — this
   workflow never does that itself.

## Critical Differences from `/on-demand-cherry-pick` — read this first

- **Target GitHub branch is always newly created, never reused.** Read
  "New Branch Resolution" below instead of that agent's "Resolve GitHub
  Branch" section — the tag/tip-matching reuse logic there does not apply
  here at all.
- **No tag, no GitHub release, no PKGREV.** Skip the equivalent of that
  agent's "Tag Naming" and "Phase 3" entirely. Only `SRCREV` (and, for
  core-nw, a `SRCREV_scope_branch_pn-<component>` line if one exists — set
  it to the new EB branch name, since there is no tag to reference) gets
  updated.
- **No Jira-linked Gerrit dependency changes.** Skip the equivalent of that
  agent's Phase 5 (`gerrit-cherrypick-squash`) entirely — this workflow
  only ever produces the SRCREV meta-layer change(s) described above, kept
  deliberately minimal since it's for build validation, not landing a
  release.
- **Every Gerrit change gets Code-Review -1 + the fixed do-not-merge
  message** immediately after push (see "Phase 3 — SRCREV Update + Gerrit
  Push" below). `/on-demand-cherry-pick` never does this — its changes are
  meant to merge.
- **Distinct commit-message prefix: `EB build` (never `on-demand
  cherry-pick`).** This is required, not cosmetic — `/on-demand-cherry-pick`'s
  own "Gerrit Change Guard" searches Gerrit for open changes whose message
  starts with `on-demand cherry-pick` to avoid stacking on an unmerged
  prior change. An EB change left open (by design, forever -1'd until
  abandoned) must never match that search, or it would wrongly block a
  real `/on-demand-cherry-pick` run for the same repo later.
- **Distinct isolated workspace and artifact file**, never on-demand-
  cherry-pick's or the stable2 pipeline's: `.eb-build/meta-rdk-broadband`,
  `.eb-build/meta-rdk-comcast-broadband`, and (if the user agrees to save
  one) `eb_build_{tickets_joined_by_underscore}.yaml`. Never write or touch
  `pr_list.yaml`, any `stable2_*` state file, `release_session.yaml`, or
  `.on-demand-cherry-pick/*`.
- **Everything else is reused unmodified** from `/on-demand-cherry-pick` —
  do not re-derive differently:
  - **GitHub Identity — Per-Repo Org Switch** (core-nw `rdkcentral` vs Mesh
    `rdk-gdcs`, switching the active `gh`/git identity per repo's org,
    restoring the default at the end).
  - Phase 1 PR discovery mechanics, including the merge-commit-SHA
    enrichment and per-ticket traversal merged by repo.
  - Phase 2 cherry-pick script (`scripts/cherry_pick_to_stable2.py`),
    commit-title preservation (`-x`, never `-e`/`--edit`, always
    `--continue --no-edit`), and the conflict rule: **if a cherry-pick
    conflict can't be auto-resolved, skip only that PR's commit and
    continue with the rest of that repo's commits and every other
    repo — never abort the whole run over one conflicting PR.**
  - `--dry-run` / `--test-repo` propagation rules.
  - One combined confirmation gate for the overall plan, same "stop and
    wait" discipline from `AGENTS.md`.

## Before Starting

1. **Read config:** Load `config/config.yaml` for `gerrit_host`,
   `gerrit_repo`, `github_org`, `srcrev_file`, `mesh_gerrit_repo`,
   `mesh_srcrev_file`, and `config/mesh_components.yaml`'s `github_org`
   (`{mesh_github_org}`) — same resolution rules as
   `/on-demand-cherry-pick`'s own "Before Starting" step 1. If
   `--gerrit-host`/`--gerrit-repo` are passed, override the core-nw values
   for this run only (Mesh's `mesh_gerrit_repo` is unaffected).
2. **Record the default GitHub identity** (`{default_gh_user}`) before any
   repo-specific GitHub call, same one-time step as that agent's "Before
   Starting" step 1b.
3. **Parse arguments.** Expect `--tickets` and `--gerrit-branch` (both
   required — ask for whichever is missing, one at a time, exactly like
   `/on-demand-cherry-pick`'s own prompts). Optional: `--source-branch`
   (default `develop`, never ask), `--topic` (if omitted, auto-derive as
   `eb_{tickets joined by _}_{gerrit_branch}` — note the `eb_` prefix,
   deliberately different from that agent's own `{tickets}_{gerrit_branch}`
   so the two workflows' topics never collide for the same ticket/branch),
   `--dry-run`, `--test-repo`. Print the resolved topic and source branch
   before continuing.
4. **Run Phase 1 discovery** exactly as `/on-demand-cherry-pick`'s "Before
   Starting" step 3 describes (per-ticket `fetch_prs.py --base-branch
   {source_branch}` traversal, merged/deduplicated by repo, split into
   core-nw vs Mesh groups by owner org).
5. **Resolve each repo's new EB branch** per "New Branch Resolution" below
   (replaces that agent's step 4 entirely for this workflow).
6. **Print ONE combined plan, then ask once** before any GitHub or Gerrit
   change is made:

```text
╔═════════════════════════════════════════════════════════════════╗
║                                                                 ║
║              EB-BUILD — CHERRY-PICK PLAN                        ║
║                                                                 ║
╚═════════════════════════════════════════════════════════════════╝

Mode: {DRY-RUN / TEST-REPO / PRODUCTION}
Tickets:       {comma-separated list}
Gerrit branch: {gerrit_branch}
Source branch: {source_branch}
Gerrit topic:  {topic}

CORE-NW ({github_org} — identity: {default_gh_user})
   rdkcentral/utopia    → new branch eb/{tickets}_{gerrit_branch} (from {base_sha8} on {gerrit_branch})   2 commit(s): PR#101 [{ticket1}], PR#102 [{ticket2}]

MESH ({mesh_github_org} — identity: {GH_MESH_USER})
   rdk-gdcs/mesh-agent  → new branch eb/{tickets}_{gerrit_branch} (from {base_sha8} on {gerrit_branch})   1 commit(s): PR#45 [{ticket1}]

Every Gerrit change this run creates will be voted Code-Review -1 with a
"do not merge, testing only" note — nothing here can merge by accident.
Once validated, re-run /on-demand-cherry-pick with the same ticket(s) and
Gerrit branch to actually land this for release.

Run the EB-build plan above? [Y/n]
```

If `--dry-run`, replace the final prompt with `Preview the EB-build plan
above? [Y/n]`.

## New Branch Resolution (core-nw and Mesh)

This replaces `/on-demand-cherry-pick`'s "Resolve GitHub Branch" sections
entirely — do not apply that agent's reuse/tip-matching logic here.

**Core-nw (`rdkcentral`) repos:**
1. Clone/refresh the isolated `.eb-build/meta-rdk-broadband` workspace on
   `{gerrit_branch}` (same clone/fetch/checkout/pull pattern as
   `/on-demand-cherry-pick`'s own meta-rdk-broadband step, just this
   workflow's own dedicated path — never reuse
   `.on-demand-cherry-pick/meta-rdk-broadband` or
   `.stable2-meta-sync/meta-rdk-broadband`).
2. For each repo, find its current tag in `pkgrev.inc` on that branch,
   then resolve that tag to a commit SHA on the real GitHub repo — same
   lookup `/on-demand-cherry-pick` performs, but stop as soon as you have
   the commit SHA. Call it `{base_sha}`. Do **not** go on to check whether
   any existing branch's tip already matches it.
3. Compute the new branch name: `eb/{tickets joined by _}_{gerrit_branch}`.
4. **If a branch with that exact name already exists on GitHub:** ask the
   user whether to reuse it as-is (e.g. a repeat EB run for the same
   ticket(s)/branch) or create a differently-suffixed one
   (`eb/{tickets}_{gerrit_branch}_v2`, etc.) — never silently force-push
   or move an existing branch.
5. Otherwise create and push it fresh:
   ```bash
   git push https://github.com/{github_org}/{repo}.git {base_sha}:refs/heads/eb/{tickets}_{gerrit_branch}
   ```
   Report: `{repo}: new EB branch eb/{tickets}_{gerrit_branch} created from {base_sha} (tag {found_tag} on {gerrit_branch}).`
6. Carry `{repo_github_branch}` = this new branch forward into the plan
   and Phase 2.

**Mesh (`rdk-gdcs`) repos:**
1. Clone/refresh the isolated `.eb-build/meta-rdk-comcast-broadband`
   workspace on `{gerrit_branch}` (this workflow's own dedicated path).
2. Resolve this repo's current commit from `{mesh_srcrev_file}`'s SRCREV
   variable on that branch — call it `{base_sha}`. Do not check for an
   existing branch tip match.
3. Same naming/collision/push rules as the core-nw procedure above,
   switching to `$GH_MESH_USER` first (GitHub Identity rule).
4. Carry `{repo_github_branch}` and `{srcrev_var}` forward the same way.

## Phase 1: Find GitHub PRs (discovery — already run above)

Identical to `/on-demand-cherry-pick`'s own Phase 1 — reuse the merged
commit list and resolved branches from "Before Starting" steps 4–5, do not
re-run discovery. Print the same-shaped `PHASE 1 COMPLETE` report.

## Phase 2: GitHub Cherry-Pick (per repo, to its new EB branch)

Identical mechanics to `/on-demand-cherry-pick`'s own Phase 2 — same
script, same `--repo`/`--commits`/`--branch` invocation (just pointed at
the new `eb/...` branch from "New Branch Resolution" instead of a resolved
existing branch), same commit-title preservation rule, same conflict rule:

**If a cherry-pick conflict cannot be auto-resolved, skip only that PR's
commit (report repo, commit, files) and continue with the rest of that
repo's remaining commits and every other repo in scope — never abort the
whole run over one conflicting PR.**

Only repos with at least one succeeded commit carry forward into Phase 3.
Report, do not silently drop, any repo that fails entirely.

After this phase finishes (even if zero repos succeeded), print:
```text
PHASE 2 COMPLETE
Results:
  Repos succeeded: {S}
  Repos needing manual fix: {F}
```

## Phase 3 — SRCREV Update + Gerrit Push (Code-Review -1)

**Core-nw** — in the same `.eb-build/meta-rdk-broadband` workspace from
"New Branch Resolution":
1. Resolve each successful repo's new branch tip SHA (`git ls-remote
   https://github.com/{github_org}/{repo}.git refs/heads/eb/{tickets}_{gerrit_branch}`).
2. In `{srcrev_file}`, update only `SRCREV_pn-<component>` to that SHA for
   resolved components. If `SRCREV_scope_branch_pn-<component>` exists,
   set it to the new EB branch name (`eb/{tickets}_{gerrit_branch}`) —
   there is no tag to reference here. Do **not** touch
   `{pkgrev_file}` — EB builds never update PKGREV.
3. If `--dry-run`, print the diff and stop — no commit, no push.
4. Commit and push under `{topic}`, using the **distinct `EB build`
   message prefix** (never `on-demand cherry-pick`):
   ```bash
   git add conf/include/generic-srcrev.inc
   git commit -m "EB build {tickets joined by comma}: update SRCREV (test build — do not merge)

   Reason for change: EB build validation for {tickets joined by comma} on {gerrit_branch}
   Test Procedure:
   1) Point the EB build system at this SRCREV and confirm it builds
   Risks: Low
   Priority: P2
   Signed-off-by: <email>"
   GIT_TERMINAL_PROMPT=0 git push https://{gerrit_host}/{gerrit_repo} \
     HEAD:refs/for/{gerrit_branch}%topic={topic}
   ```
   Same `Change-Id` generation rule as `/on-demand-cherry-pick`'s Phase
   4A.4 if the commit hook doesn't add one. If nothing changed, skip and
   report "no SRCREV changes needed" — do not push an empty change.

**Mesh** — identical shape in `.eb-build/meta-rdk-comcast-broadband`
against `{mesh_srcrev_file}` / `{mesh_gerrit_repo}`, same `EB build`
message prefix, same topic.

### Vote Code-Review -1 on every change just pushed

Extract the new change number from each push's output (`https://{gerrit_host}/NNNNN`),
same extraction convention `gerrit-cherrypick-squash` uses for its own
topic-setting step, then immediately:

```bash
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"message":"Do not merge this Gerrit. It is created only for testing purposes.","labels":{"Code-Review":-1}}' \
  "https://{gerrit_host}/a/changes/{NEW_ID}/revisions/current/review"
```

Gerrit credentials come from `~/.netrc` (same `machine {gerrit_host}`
entry every other Gerrit call in this repo uses) — never prompt
interactively, never store them anywhere else.

**This step is mandatory for every Gerrit change this workflow pushes, no
exceptions and no asking** — an EB change that didn't get -1'd would defeat
the entire point of this workflow. Verify the vote took by reading the
change back (`GET .../changes/{NEW_ID}/revisions/current/review` or
`?o=LABELS`) and report if it didn't apply for some reason (e.g. missing
Code-Review permission) rather than silently assuming success.

After this phase, print:
```text
PHASE 3 COMPLETE
Results:
  SRCREV change(s) pushed: {N}
  Code-Review -1 applied:  {N} (or report any that failed)
  Gerrit topic: {topic}
```

## Final Report

```text
╔═════════════════════════════════════════════════════════════════╗
║                    EB-BUILD COMPLETE                             ║
╚═════════════════════════════════════════════════════════════════╝

Mode: {DRY-RUN / TEST-REPO / PRODUCTION}

Phases:
  1. PR discovery        ✓ {M} PR(s) across {N} repo(s)
  2. GitHub cherry-pick  ✓ {S} repos succeeded, {F} need manual fix
  3. SRCREV + Gerrit     ✓ {N} change(s) pushed, all voted Code-Review -1

New EB branches:
  {repo} → eb/{tickets}_{gerrit_branch} (tip {new_sha8})

Gerrit change(s) (Code-Review -1, DO NOT MERGE):
  {gerrit_host}/c/{project}/+/{change_number}

Next step: once the EB build from the branch(es)/change(s) above has been
validated, re-run /on-demand-cherry-pick --tickets {tickets} --gerrit-branch
{gerrit_branch} to actually land this for release — this workflow never
does that itself.

GitHub identity restored to: {default_gh_user}
```

## Verify Completion

Before declaring done, confirm:
- [ ] Both required inputs (tickets, Gerrit branch) were collected before the plan was printed
- [ ] Every new GitHub branch was created fresh from the Gerrit branch's resolved tip commit — no existing branch was reused/assumed, even on an exact tip match
- [ ] A cherry-pick conflict that couldn't be auto-resolved only dropped that one PR's commit, never the whole repo or run
- [ ] No GitHub tag, no GitHub release, and no PKGREV update were created anywhere in this run
- [ ] No Jira-linked Gerrit dependency changes (`gerrit-cherrypick-squash`) were invoked
- [ ] Every Gerrit change this run pushed used the `EB build` commit-message prefix, never `on-demand cherry-pick`
- [ ] Every Gerrit change this run pushed was voted Code-Review -1 with the exact required message, and the vote was verified, not assumed
- [ ] `.eb-build/meta-rdk-broadband` and `.eb-build/meta-rdk-comcast-broadband` were the only workspaces touched — never `.on-demand-cherry-pick/*` or `.stable2-meta-sync/*`
- [ ] `pr_list.yaml`, `release_session.yaml`, and every `stable2_*` state file were left untouched
- [ ] The final report explicitly pointed the user at `/on-demand-cherry-pick` as the next step for an actual release landing
- [ ] GitHub identity was restored to the default before finishing
