# Progress during background work — design

Date: 2026-12-28. Wording approved in chat by dcltdw 2026-12-28. Tracked as
dcltdw/agents#27.

## Problem

When a session hands work to a subagent or a long command, dcltdw sees
nothing until it finishes. In one run on 2026-12-28 the session was silent
for 11 minutes while a subagent worked normally. Working and stuck look the
same from outside.

## What this is not

The idea began as "give regular updates to avoid the API timeout". That
reason did not hold up, and the rule must not claim it:

- Claude Code's stream idle timers (5 minutes for parsed events, per
  https://code.claude.com/docs/en/network-config) run only inside an open
  request. An agent waiting on a subagent, a command or a person has no
  request open.
- Local transcripts showed 73 gaps of more than 5 minutes. The next request
  worked after 71 of them; the other two hit the 5-hour usage limit. All 27
  gaps of more than 15 minutes were followed by a working request.
- An agent whose own request has stalled can't post an update anyway.

Limit of this evidence: a dropped connection that was retried silently
might not show in the transcripts.

## The rule text

Normative; the implementation copies it verbatim:

> ## Progress during background work
> While subagents or long commands run, the controlling session posts a
> one-line status when each task starts and finishes: what's running, what's
> done, what's next. This is the controller's job, because a subagent's
> interim text doesn't reach dcltdw.

**Placement:** its own section, directly after "Subagent tiers in
subagent-driven development" and before "Handing off to another model". It
also covers long commands, so it doesn't belong inside the tiers section.

## Approaches

1. **Status at start and finish** (chosen). The session is already active at
   those moments, so it costs almost nothing. One long task can still go
   quiet.
2. **The same, plus an update at least every 5 minutes.** Closes that gap,
   but needs a timer, and each update is an extra turn that rereads the
   session's context.
3. **No rule.** Right only if the silence doesn't matter; dcltdw wants the
   updates.

The rule names the controller role rather than Sonnet, because the silence
comes from delegating, whichever model is running.

## Out of scope

- Timeout or retry settings: there is no recorded timeout to fix.
- Instructions to subagents: their interim text would not be seen.
- Skill edits, so no plugin version bump.

## Verification

- The plan carries a mechanical check that the text matches this spec
  verbatim and sits in the right place.
- Whether it works: in later sessions, each background task should have a
  status line at its start and its finish. If long silences inside a single
  task still bother dcltdw, revisit approach 2.
