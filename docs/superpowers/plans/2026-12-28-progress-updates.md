# Progress During Background Work Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add the approved "Progress during background work" section to `claude/AGENTS.md` and land it on `main` (dcltdw/agents#27).

**Architecture:** One new prose section, copied verbatim from the spec. `claude/AGENTS.md` goes live through the `~/.claude/dcltdw` symlink once the primary clone is pulled.

**Tech Stack:** Markdown, git, `gh`.

**Spec:** `docs/superpowers/specs/2026-12-28-progress-updates-design.md`

## Global Constraints

- Work in the existing worktree `~/Github/.worktrees/agents/docs/27-progress-updates`, branch `docs/27-progress-updates`. Confirm the branch before committing.
- Copy the rule text verbatim. It must not claim to prevent API timeouts.
- Change only `claude/AGENTS.md`. No plugin version bump: nothing under `claude/skills/**` changes.
- Never run `install.sh` from the worktree.
- Stamp the commit with a `Co-Authored-By:` trailer naming the model requested for the executing session.

## Review Focus

None beyond the checks below: this is fixed prose with no inputs.

---

### Task 1: Add the section

**Files:**
- Modify: `claude/AGENTS.md` (insert before `## Handing off to another model`)

- [ ] **Step 1: Run the check and see it fail**

From the worktree root:

```bash
python3 - <<'PY'
import re
spec = open("docs/superpowers/specs/2026-12-28-progress-updates-design.md").read()
part = spec.split("## The rule text", 1)[1].split("**Placement:**", 1)[0]
rule = "\n".join(l[2:] for l in part.splitlines() if l.startswith("> "))
doc = open("claude/AGENTS.md").read()
assert rule.startswith("## Progress during background work\n"), "rule not found in spec"
assert doc.count(rule) == 1, "rule text missing, altered or duplicated"
heads = re.findall(r"^## (.+)$", doc, re.M)
i = heads.index("Progress during background work")
assert heads[i-1] == "Subagent tiers in subagent-driven development", heads[i-1]
assert heads[i+1] == "Handing off to another model", heads[i+1]
print("OK")
PY
```

Expected: `AssertionError: rule text missing, altered or duplicated`

- [ ] **Step 2: Insert the section**

Directly before `## Handing off to another model`, with one blank line on each side:

```markdown
## Progress during background work
While subagents or long commands run, the controlling session posts a
one-line status when each task starts and finishes: what's running, what's
done, what's next. This is the controller's job, because a subagent's
interim text doesn't reach dcltdw.
```

- [ ] **Step 3: Run the Step 1 check again**

Expected: `OK`. Then run `git diff --stat`; expected: only `claude/AGENTS.md`, 6 insertions, 0 deletions.

- [ ] **Step 4: Commit**

```bash
git branch --show-current   # must print: docs/27-progress-updates
git add claude/AGENTS.md
git commit -m "AGENTS.md: post a status when background tasks start and finish (#27)"
```

Add the trailer from Global Constraints.

---

### Task 2: Open the PR, merge it and deploy

- [ ] **Step 1: Push and open the PR**

Push the branch, then use `dcltdw:opening-a-pr`. The body needs `Closes #27`.

- [ ] **Step 2: Merge**

Use `dcltdw:cleaning-up-after-pr-merge` before and after. dcltdw gave permission in chat on 2026-12-28 to merge this into `main` without waiting for a review. The `main` ruleset requires one approval, and the author can't approve their own PR, so a plain merge will be refused. Use the `--admin` bypass only if dcltdw's prompt to the executing session allows it; otherwise stop with the PR open and ask.

- [ ] **Step 3: Deploy and verify**

In the primary clone `/Users/dcltdw/Github/agents`, confirm it is on `main` with a clean tree, then `git pull --ff-only`. If it isn't, stop and report it, because another session may be using it.

Run: `grep -c '^## Progress during background work$' ~/.claude/dcltdw/AGENTS.md`
Expected: `1`

- [ ] **Step 4: Confirm the board**

Issue #27 is closed and its card on "Agent tooling" is Done.
