---
name: darius-brief
description: "Task brief (notes/tasks/T-NNN.md): write one so the feature chat can finish without asking and the verifier can check it. Use whenever the orchestrator writes or rewrites a brief."
---

A brief is complete when a feature chat that has read nothing else can do the task, and a verifier can tell done from not done. Most re-verification rounds so far came from three gaps: edge cases nobody named, tests that already failed on HEAD, and docs left saying the old thing. This skill closes them before the work starts.

## Steps

1. Use the project's brief template if `notes/tasks/` has one; otherwise the template in the darius-orchestrator skill, section 3. Keep its headings and language; add the fields below inside the header, "What" and "Done means".
2. The orchestrator reads no code and runs no suite: send a Haiku subagent to look up the facts and run the project's test command on HEAD. It returns, in at most 20 lines, the files involved, the paths and symbols for "Where to start" (checked to exist), the current behaviour in five lines, and the names of the tests that already fail. Ask me only for intent, priorities and trade-offs.
3. Fill every field. A field that does not apply says "none" and why; never leave one out.
4. Split the task before writing it when one of these shows: Done means needs more than one kind of verification command, the task touches more than one core area, or it depends on an external API, a credential or a live system.
5. Show me the brief only if the task is in a core area, has Route `human`, or changes behaviour I would notice; otherwise write it and log the decision.

Done when every field below is filled and the subagent has run the verification command once on HEAD.

## Fields

In the header:
- **Route**: `agent` only when Done means is a runnable command, no decision is open, every blocker is done, the task is outside core areas, and it needs no secret, paid run or production access. Otherwise `human`, with the reason in a few words.
- **Blocked by**: the T-NNN tasks that must be done first, or "none". The orchestrator starts only unblocked tasks.
- **Order**: the task's Order from `PLAN.md`. Tasks with the same Order, disjoint "Files the task may change" and no dependency on each other may run in parallel.

In "What":
- **Goal**: the outcome I want, in one sentence, separate from the problem.
- **Current state**: what happens now, measured where possible (a count, an output, a failing case).
- **Where to start**: the files and symbols the chat opens first, each checked to exist on HEAD.
- **Context**: the ONE section of `docs/DECISIONS.md` to read; no more.
- **Constraints**: `Use:` existing helpers, patterns, libraries. `Never:` what must not change or be added. `May:` freedoms the chat would otherwise ask about.
- **Out of scope**: what looks related but is not this task, so the chat reports it instead of doing it.
- **Files the task may change**: a list; the feature chat stops and asks before touching any other file.
- Last line, when the project has a `CONTEXT.md`: "Use terms from CONTEXT.md. Prompt text or an env flag is not a hard control."

In "Done means":
- **Edge cases the tests must cover**: each one named (empty input, the boundary value, the case from the bug report, the false positive to avoid). Name each by shape with invented values, never a value from project data. For a parser or validator, also list the near-miss inputs that must be rejected (other separators or currencies, line breaks, labels inside words).
- **Known failing tests on HEAD**: names, or "none"; the verifier treats only new failures as regressions.
- **Docs that must change**: each file and what it must say afterwards (`docs/DECISIONS.md`, README, the project CLAUDE.md, any other doc the project keeps), or "none".
- **Exact verification command**: copy-pasteable, PowerShell syntax; run it as written with the PowerShell tool or `powershell.exe -NoProfile -Command`, never as a Bash rewrite.

## Keeping the brief short

- What stays at most 18 lines; long context goes behind a pointer.
- Re-verification rounds go below Verdict as "Round N" with only the delta, never a rewrite of earlier rounds.
