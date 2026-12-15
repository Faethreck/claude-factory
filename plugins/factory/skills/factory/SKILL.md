---
name: factory
description: >-
  Use the factory when the user says "use the factory", "run this through the
  factory", "/factory", "new feature with review" or "/factory approve". It
  takes one feature or code change end to end: a spec, a builder working in an
  isolated branch, four independent reviewers (security, ux, ui, code) and an
  approver, and it ends in a pull request ready for a human to merge.
  "/factory approve" resumes a cycle that stopped at ESCALATE. Do not use it for
  one-line fixes or for changes on servers.
---

# Factory

A feature goes in, a pull request comes out with the verdict of four
independent reviewers and the evidence behind it. **The factory never merges
and never deploys.** A human always merges.

You, the session running this skill, are the **orchestrator**. You coordinate,
pass artifacts between roles and report. You do not write the spec, you do not
write code, you do not review and you do not approve.

## The flow

```
feature -> SPEC -> BUILDER (isolated worktree)
        -> 4 REVIEWERS IN PARALLEL: security, ux, ui, code
        -> wait for all four
        -> any CHANGES?  yes -> resume BUILDER (max. 2 correction rounds)
                         no  -> APPROVER -> APPROVE | ESCALATE
```

| Role | Suggested model | Receives | Template |
|---|---|---|---|
| spec-writer | strongest available (e.g. `opus`) | the feature + read access to the repo | `prompts/spec-writer.md` |
| builder | fast coding model (e.g. `sonnet`) | the spec (and, in later rounds, the findings) | `prompts/builder.md` |
| security, ux, ui, code | fast coding model | ONLY the spec and the diff | `prompts/reviewers.md` |
| approver | strongest available | spec, diff, 4 verdicts, CI evidence | `prompts/approver.md` |

Every `Agent` call sets `model` explicitly. Each role's prompt is built by
reading its template and filling the `{{placeholders}}`; never improvise it.

## Rules that are not negotiable

1. **No merge, no deploy, no servers.** Every change goes through a pull request
   to the base branch. APPROVE means "PR ready for the human", nothing more.
2. **One worktree per builder before anything is changed.** Install
   dependencies for real inside the worktree; never symlink `node_modules` or
   equivalent from the main checkout.
3. **Whoever produces the change does not check it.** Reviewers never receive
   the builder's reasoning or summary. Only the spec and
   `git diff origin/<base>...<branch>`. If you paste the builder's summary into a
   reviewer prompt, the cycle is void.
4. **Security always runs**, even when the change looks like UI only.
5. **A test nobody saw fail proves nothing.** The builder shows its new tests
   red before the fix, or red under a mutation that breaks them.
6. **The type checker and the test suite decide**, not editor diagnostics. **The
   PR's CI must be green** (`gh pr checks`) before APPROVE.
7. **Before every push**: `gh pr view <n> --json state`. If it is already
   MERGED, do not push (the commit would be stranded).
8. **Migrations**: if the diff carries a database migration, the approver
   returns ESCALATE unless a rehearsal on a copy of production data is
   documented in the PR.
9. **Never print secrets.** Never read a secret from a screenshot. If a browser
   is needed, run it headless.
10. **At most 2 correction rounds.** The initial build does not count: it is the
    initial build plus up to 2 corrections. If after the second correction any
    reviewer still says CHANGES, ESCALATE. There is no third. If after the
    second correction all four PASS, go on to the approver as usual.
11. Write everything shown to the human in the language they use.

## Step by step

**Conventions.** `<slug>` = the feature in lowercase with hyphens, max. 40
characters (add `-2` if it collides with an existing folder). `<base>` = the
branch pull requests go to: ask once if the repo has both `develop` and `main`,
otherwise use the default branch. Cycle state lives in
`<worktree>/.factory/<slug>/` (spec.md, state.md, builder.md with the builder's
evidence). **`.factory/` is never committed**: add it to
`.git/info/exclude` so it does not show up in the diff the reviewers see.
Commit and PR messages follow the language and conventions of the repo.

**0. Entry.** If the argument is `approve`, go to "Resume" (if there is no
`.factory/*/state.md`, tell the human there is no stopped cycle and ask what they
want; never treat it as approval of something else). Otherwise note the
feature and the repo, and confirm the repo is clean and `<base>` is up to date
(`git fetch`, without changing the main working tree). If the repo is missing
or the feature is ambiguous, ask once before starting.

**1. Spec.** Agent with `prompts/spec-writer.md`. It returns a spec with
numbered, checkable acceptance criteria. Save it to `.factory/<slug>/spec.md`
inside the worktree from step 2 (or a scratch folder if it does not exist yet).
If the spec has "open questions" that change the scope, stop and ask the human.

**2. Builder (round 1).** Create the worktree and the branch (`factory/<slug>`)
from `origin/<base>`. Agent with `prompts/builder.md`, working ONLY inside the
worktree. It opens a **draft** PR to `<base>` and returns: branch, PR number,
red-before-green tests, type check, test suite and build output.

**3. Four reviewers, in parallel.** ONE message with FOUR `Agent` calls
(security, ux, ui, code) using `prompts/reviewers.md`. Each one gets the spec
and the output of `git fetch && git diff origin/<base>...<branch>`, written as
files in `.factory/<slug>/review/`. Nothing else. **Wait for all four** before
deciding; never act on three.

Each answers in the verdict format (below). If a reviewer returns something
without `PASS`/`CHANGES`, or a `PASS` without "LOOKED AT", ask it again once; if
it is still wrong, ESCALATE with the reason "reviewer without a valid verdict"
(it is not a finding for the builder). If the diff does not fit in a prompt, do
not trim it: ESCALATE and ask to split the feature.

**4. Round decision.**

- Any `CHANGES` and fewer than 2 correction rounds used: resume the **same
  builder** (`SendMessage` to its id; if that is not possible, a new one with the
  template and the findings) passing ONLY the findings with file:line. Then
  repeat step 3 with all four reviewers (the fix may have broken what was fine).
  In round N each reviewer receives only its own previous verdict and does not
  reopen settled points without a new scenario.
- Any `CHANGES` after 2 correction rounds: ESCALATE without the approver.
- All four `PASS`: step 5.

**5. Approver.** First you gather the evidence: `gh pr checks <n>` (CI), the
type check re-run in the worktree, whether the diff touches migrations, and the
red and green output of the new tests exactly as the builder delivered it
(literal copy of `.factory/<slug>/builder.md`, not your summary). If CI is
pending, wait with `gh pr checks --watch`; if it is red, that is a finding for
the builder and counts as a correction round. Agent with `prompts/approver.md`:
spec, diff, the four full verdicts and that evidence. It returns `APPROVE` or
`ESCALATE` with a reason.

**6. Close.**

- **APPROVE**: mark the PR ready (`gh pr ready <n>`) with a description that
  carries each reviewer's verdict (what they looked at), the evidence (red to
  green tests, type check, CI) and the rounds used. Tell the human, briefly:
  "PR #n is ready for you, I did not merge it". Done. Do not merge even if `gh`
  would let you.
- **ESCALATE**: stop. Leave the PR as draft, tell the human what to decide (one
  concrete question, the options and your recommendation) and write the state to
  `.factory/<slug>/state.md` (round, verdicts, reason).

## Resume: `/factory approve`

Only exists after an ESCALATE. Read `.factory/<slug>/state.md` (if there are
several, ask which one). The human has decided what was asked; the answer goes
into the spec as a new line ("Human decision, date: ..."). Then:

- If the reason was a product or accepted-risk decision: repeat only step 5 with
  the decision included (reviewers are not repeated if the diff did not change).
- If the rounds ran out: the human explicitly authorizes ONE extra round. Builder
  with their guidance, repeat steps 3 and 5. If it fails again, ESCALATE again.
- If it was a migration: the human brings the rehearsal on a copy of production,
  or authorizes it by naming it ("I accept migrating without a rehearsal"). A
  generic approval does not cover what cannot be undone.

`/factory approve` **does not merge**. It ends like APPROVE: PR ready, and the
merge belongs to the human.

## Verdict format (reviewers and approver)

First line, exact: `VERDICT: PASS` or `VERDICT: CHANGES` (the approver:
`APPROVE` or `ESCALATE`). Then:

```
LOOKED AT: <which files and behaviours I checked; required on PASS too>
FINDINGS:
1. <file:line> | <concrete scenario that fails> | <why it matters>
```

A finding without `file:line` and a scenario is not a finding; drop it as
opinion. A `PASS` without `LOOKED AT` does not count.

## Red flags

| If you think... | Reality |
|---|---|
| "It is a UI change, security is overkill" | Security always runs. |
| "I will pass the builder's summary to the reviewer to save time" | That turns them into one. Only spec and diff. |
| "Three reviewers are in, the fourth is always fine" | Wait for all four. |
| "One more round and it is done" | Two at most. Then ESCALATE. |
| "All PASS and CI green, I will merge" | The merge belongs to the human. |
| "CI is pending but it will pass" | No green `gh pr checks`, no APPROVE. |
| "I will symlink dependencies to go faster" | Install them in the worktree. |

Breaking the letter of these rules is breaking their spirit.

## Lessons from real runs

1. The orchestrator reproduces the red once, with the base branch files plus the
   PR's tests, and restores. Do it when no reviewer is reading the worktree.
2. If the red is a missing import, create the module as a stub and show the red
   through an assertion.
3. In the last correction round a doubt is not promoted to a finding. It goes to
   the PR as "follow-up". Pre-existing issues go to their own section of the PR,
   not to the builder.
4. Always diff against `origin/<base>` after `git fetch`, never the local branch.
5. No acceptance criterion may require deploying or touching a live environment.
   Human checks are listed separately as "post-merge verification".
6. Every regex over third-party text gets an adversarial test with a time limit.
7. Before a `SendMessage` to a subagent, confirm its id is still alive.
8. Whatever is decided to go into the PR is written into the live PR body at that
   moment, before launching the approver, and checked with `gh pr view --json body`.
