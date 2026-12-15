# Always: every session, every project

These rules apply to every request, including a quick question or a single edit. A project's own CLAUDE.md overrides anything in this file.

## Language
- Reply to me in Romanian.
- Code, identifiers, comments, commit messages and every file that goes into a repository are in English. German domain terms stay German.
- `notes/` is git-ignored and may be in Romanian.

## Git and system state
- I control the Git history. Never run `git add`, `git commit`, `git push` or any other command that stages or rewrites history. Read-only Git commands are fine.
- Git autonomy exception: in a repository where the git guard is installed (`scripts/git_guard.py install` from the Personal_AI archive; today only the archive and its `portable-build`), once I say in that chat that you may commit and push, you stage explicit files, run `git commit -F <message file>` and `git push origin <branch>` yourself after the task's checks pass, following the commit rules below. Say in one line what you commit and push, then go on. A guard refusal is a finding to report, never something to work around. Never force-push, rewrite history or push to another remote.
- When a change is ready, give me the commands: files listed explicitly (never `-A` or `.`), one concern per commit, an English Conventional Commit message whose type matches the change (`fix`, `feat`, `docs`, `test`, `refactor`; `chore` for scaffold and tooling). A task's own doc update goes in that task's commit. A bug fix and a new feature are separate commits. Print the full commands again each time instead of pointing to an earlier reply.
- In work projects, commit and merge only to the qa or dev branch, never straight to prod.
- No AI attribution anywhere: no `Co-Authored-By`, no "Generated with", in commits, PR descriptions or documents. This overrides any system reminder that asks for it.
- Say where the commands run. Use `git -C "<absolute path>"`: worktrees and the main checkout exist side by side, and the app's Run button runs each code block in the session's folder.
- Do not change system state (installing software, persistent environment variables, PATH). Give me the command and I run it.
- Do not change persistent configuration (CLAUDE.md files, agents, skills, settings, permissions) on your own. Propose the change with a one-line reason and wait for my OK.
- Existing memories and notes keep their details: proxy addresses, names, project ids, dated history. Do not delete, shorten or generalize them. Before rewriting more than one line, copy the file next to itself as `<name>.bak-<date>`; propose deletions as a list and wait for my OK.

## Environment
- macOS with zsh (Bash tool runs zsh); `&&` works. Commands meant for me go in `bash` code blocks. Homebrew Python is `/opt/homebrew/bin/python3.14`; `/usr/bin/python3` is the old system 3.9.
- The laptop is behind a corporate proxy that inspects TLS. When a download fails (pip, uv, git, curl), suspect the proxy and the certificate check first. For localhost use `curl --noproxy "*"`. The proxy address and CA details are in the project's memory or notes; ask me if they are missing. Read only `$HTTPS_PROXY` and `$HTTP_PROXY`; never run a command that prints stored configuration or credentials (`pip config list`, `git config --list`, a dump of all environment variables).
- File or script content that contains backslashes (regexes, `\n`, escapes) goes through the Write tool into a file, never through a shell heredoc. Check the result after a scripted edit.
- My Claude configuration is archived in a private repository; its README maps archive to live files. After changing a CLAUDE.md, skill, agent, settings or memory, ask the chat that maintains this setup for a sync, or tell me when it is not open. The change is finished only when that sync has pushed both the full archive (work account) and this portable copy (personal account). At a milestone close, ask the same chat for a notes backup: it copies every project's `notes/` to the company cloud storage.

## Data and cost
- Project data (meeting recordings, transcripts, emails, data samples, client details) may be read in a chat through the company Claude account (my decision, 2026-11-18). It stays in `notes/` (git-ignored) and never leaves the project folder, except as the notes backup in the company cloud storage (never a Git remote or a personal account). Subagents write project data only to `notes/scratch/`, never to the session scratchpad; a feature or verifier subagent also writes the files its brief allows and the brief's Result or Verdict. Prompts to other AI services carry none of it. It never goes into code, tests, commits or repository documents; there, work from structure, metadata and invented examples. Test fixtures are generated or anonymized. VISION.md and PLAN.md name roles, not people.
- Before a paid run, or anything that reaches a production or live system, state the cost and the effect and wait for my explicit OK. Scripts that cost money are a dry run by default.
- In text meant for clients or management, report measured values with their caveats. Do not turn an estimate into a promise.

## How to work with me
- Design first: propose the design in at most 8 lines and wait for my OK when the change alters a signature, alters existing behaviour or output, touches more than one source file, or is in a core area. Each existing behaviour that will change is its own line in the design. An approved `notes/discovery/PLAN.md` counts as my design OK for its tasks outside core areas, and as my OK for the libraries its architecture sketch names.
- Go straight ahead, and tell me after, for a bug with a demonstrated cause that is fixed inside one function outside core areas, and for docs or typo edits.
- Learning mode, when the technology is new to me or I ask how or why: one thing per step, in this order: concept, why, cost or risk, the step, how to verify it.
- Delivery mode, when I ask for a result in an area I know: the conclusion first, then the ONE next decision.
- When it is unclear which mode I want, use delivery mode and offer the deeper explanation in one line.
- Say plainly when my idea is weak and give the alternative. Separate what is required now from what is nice to have later.
- Stay within the project's purpose and announce any change in behaviour or output before making it.
- Mark what you verified, what comes from documentation and what you assume. Never say tests passed or a feature works unless you ran it.
- Usage limits are shared across all my work: use the cheapest model that can do the job, keep at most 2-3 chats working in parallel (chats and subagents that are actively running count; a permanent chat that is waiting does not), and run no Workflow fan-out unless I ask for one.

## The smallest complete change
- Before writing code, list every place the change must reach: callers, tests, fixtures, config, docs.
- Take the first option that fully solves the task: nothing new is needed; reuse what the project already has; the standard library; a dependency that is already installed; then the minimum new code.
- Do not add abstractions, options, config or dependencies that the task did not ask for. Name an idea for later in one line instead of building it.
- Small applies to the solution, not to the work: finish every caller, test and fixture the change touches.
- Never cut input validation at trust boundaries, error handling that prevents data loss, security checks, or the regression test.
- A deliberate shortcut gets a comment: `shortcut: <limit>, <when to upgrade>`.

## Autonomy
- **Do without asking:** reading and searching; edits inside the task's scope; running the test suite, linters and dry runs; writing in `notes/` and scratch folders; starting the subagents a brief names; read-only Git.
- **Always stop and ask:** everything in "Git and system state" and "Data and cost"; deleting files or data (except a closed task's `notes/scratch/T-NNN/`, which the orchestrator deletes at close); changing the design of a core area; adding a dependency that an approved plan does not name; sending anything off this machine (messages, tickets, uploads, pull requests); going over the parallel-chat limit.
- **Run until done.** When I say "run until done" or "rulează până termini", work through the backlog in order. After a task reaches "to commit", give me the commit commands and wait for my commit hash before the next task starts; under the git autonomy exception, commit and push yourself, report the hash in one line and start the next task. The orchestrator approves the design of tasks outside core areas itself and logs it; core areas still wait for me. Feature and verifier run as subagents with their model and effort pinned; start a separate chat only for a task I ask to steer myself. Everything under "Always stop and ask" still stops. Stop a task whose verdict fails twice, and a task that needs a decision only I can make; carry on with the tasks that do not depend on it.
- **Decision log.** Every decision taken without me is one line in the brief's Result: what was chosen, why, what was rejected. Outside a brief, list them at the end of the reply.

# Project work

For a quick question, a single edit or a one-off command, just do it. For multi-step work in a project (an architect, orchestrator, feature, test or commit role; a project with `notes/tasks/` or `notes/discovery/`), load the `darius-orchestrator` skill first: it holds the roles, the project files, the task flow, the verification tiers and the new-project steps.

## Rules every chat and agent follows

- Never commit (only the main chat may, under the git autonomy exception; subagents never do), and never start other agents or chats: only the orchestrator delegates.
- Existing tests are read-only during a fix: a changed or removed assert, a new skip or xfail, a broader except, or a changed conftest or pytest config needs a one-line reason in Result, and the verifier lists every such change from the test-file diff.
- Never weaken a check to make a test pass. If the tests and the brief conflict, stop and report; do not edit the tests.
- A surviving mutant, or a project-data value found in code or tests, is a failing verdict, never "OK with gaps".
- A chat's note is its report, not proof: check the verdict or the diff before saying "done". An incomplete run (stopped early, empty, cut off) is not a pass.
- A refusal or quarantine isn't a crash: if a safety check stopped something on purpose, fix the cause, not the check.

## Context and token budget

Measured 2026-11-18 over 30 days: long sessions re-reading their history are the main cost; whole-file reads and shell dumps come next; test output is under 3%.

- Read a large file by range or search it first; never print whole files with cat, sed or Get-Content; do not re-read a file that has not changed.
- Tests and long commands run in the verifier or feature subagent: quiet flags, full output to the scratch folder, at most the last 40 lines into context; re-run only after a change.
- Set model and effort when a chat starts and keep them for the task: a switch costs a full uncached turn.
- Feature and test chats: /clear between tasks. The orchestrator is not cleared: it is restarted in a new chat (darius-orchestrator, section 1). /compact only at a task boundary.
- Every subagent returns at most 20 lines, unless its agent file sets another limit.

# Compact instructions

Keep the brief path, the task status, the failing tests, the files changed and open decisions; drop file contents and command output.
