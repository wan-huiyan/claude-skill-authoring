---
name: skill-trigger-eval-subprocess-blindness
description: |
  Diagnose 0% recall results from skill-creator's trigger evaluation loop
  (`run_loop.py` / `run_eval.py`). Use when: (1) every should-trigger query reports
  `rate=0/3 expected=True [FAIL]` while every should-not-trigger query passes,
  (2) precision is 100% but recall is 0% across 5+ iterations, (3) "ALWAYS use this
  skill" front-loaded descriptions still don't fire, (4) you're tempted to
  conclude the description is broken when it actually isn't. The test counts a
  miss as soon as Claude calls another tool before the skill, so skills for work
  that starts with looking around (e.g., "how many skills do I have") can score
  0% and still fire in real sessions. Do NOT rewrite the description in response
  to 0% recall — check how the test scored it first.
author: Claude Code
version: 1.0.1
date: 2026-04-16
---

# Skill Trigger Eval: 0% recall

This note is now kept in [publish-skill](https://github.com/wan-huiyan/publish-skill) 2.7.0 and later.

skill-creator's trigger test (`run_eval.py`, also used by `run_loop.py`) can report that a skill
never fires when the description is fine. Check the method before you rewrite the description.

## What the script counts as a hit

It adds your description as a temporary command named `<skill>-skill-<random id>` under the
project's `.claude/commands/`, runs `claude -p` from that project folder, and watches the **first**
tool call:

| First thing Claude does | Counted as |
|---|---|
| Calls the temporary skill (or reads its file) | triggered |
| Runs any other tool, such as Bash or Grep, even if it calls the skill next | not triggered |
| Reads some other file, or calls some other skill | not triggered |
| Calls your **installed** copy under its real name | not triggered |

So the detector gives up as soon as Claude calls another tool before the skill. A skill for work
Claude usually starts by looking around ("why is this failing?", "how many of X do I have?") can
score 0 on every positive query and still be used in real sessions.

Checked on 23 December 2026 with the skill-creator from `claude-plugins-official`, by giving its
`run_single_query` replayed tool calls from a stand-in `claude`: the temporary skill first counted
as triggered; Bash first, another Read first and the installed name did not. The script may have
changed since, so read it if your result matters.

## What to do

1. Signs: every positive query fails, every negative one passes, and rewording changes nothing.
2. Rename or move the installed copy of the skill while you test, so it cannot take the call.
3. Read a transcript of one failing query (`claude -p "<query>" --output-format stream-json
   --verbose`) and see which tool Claude used first and whether it reached the skill later.
4. Try the query in a normal session.
5. `claude plugin eval` runs eval cases against a plugin with a no-plugin baseline and grades what
   happened, not only the first tool call.
6. If the skill also fails to fire in real use, then change the description.
