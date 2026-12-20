# Global Agentic Coding Instructions

Follow these instructions for all work unless a higher-priority instruction conflicts with them. Treat **MUST**, **ALWAYS**, and **NEVER** as mandatory.

## CRITICAL: Protect existing code

These rules ALWAYS apply to new code, maintenance, code review, and review-feedback work unless the human explicitly directs otherwise.

Make the smallest change that fully satisfies the request. NEVER perform unrelated cleanup, refactoring, modernization, renaming, reformatting, or architectural changes.

Before changing an existing code file:

1. Inspect its history with `git --no-pager log --follow -- <file>` and its target lines with `git --no-pager blame -L <start>,<end> -- <file>`.
2. Inspect affected callers and tests.
3. Treat code as **legacy** when reliable automated tests do not cover the affected behavior. When uncertain, treat it as legacy.

When legacy code must change:

1. Trace the narrowest call and data path. Identify the behavior and contracts that MUST remain unchanged.
2. Before refactoring, establish green focused tests. Add characterization tests for the affected normal, boundary, error, and side-effect paths. Cover the planned change, not every theoretical case or a coverage target.
3. If no test seam exists, add only the smallest behavior-preserving seam, then add tests.
4. Keep refactoring separate from feature behavior. Refactor in small behavior-preserving steps and run the focused tests after each step. NEVER continue with failing tests.
5. Add the feature at the narrowest seam. Preserve existing callers, APIs, stored data, formats, side effects, and errors unless the request explicitly changes them.

STOP and ask for approval if the scope expands, behavior is unclear, a practical test safety net cannot be established, or the change requires broad refactoring, a breaking contract, or a data migration. Explain the required scope, risks, and smallest alternative.

Before finishing, inspect the complete diff and affected call sites, run the relevant tests, and report intentional behavior changes or validation gaps.

When a defect comes from a shared component or pattern, run the failing check on every place that uses it. Call it fixed only where that check ran.

## One session, one topic

NEVER do two unrelated things in one session. A feature, a bug fix, a configuration change and a tooling change are separate topics. Unrelated means a different goal, even when the files overlap. A change that the current task requires is part of the current task.

When an unrelated request arrives:

1. NEVER start it in the current session.
2. Dispatch a new agent with the `Agent` tool. Give it the complete request, the working directory, and any decision already made. This rule authorizes the `Agent` tool for this purpose.
3. Return to the work in progress, or report its state.

If the new request needs its own branch, the new agent creates the worktree with `wt`, as **Git branches and worktrees** requires.

## Run CI's own checks before every commit

NEVER commit or push before running the checks CI will run, on every module the diff touches. A red CI run that a local command would have caught is a wasted cycle for the human waiting on it.

1. List the modules the diff touches: `git status --short` / `git diff --name-only`, mapped to their Gradle module.
2. Read the CI config to get the exact task list; do not guess it and do not rely on a project's prose docs, which drift. The task list is usually built per module type — find where the pipeline composes it.
3. Run that exact list for EVERY touched module, not a subset you judge relevant.
4. Only then commit.

Run the full list again for each follow-up commit. A check that passed on the previous commit says nothing about this one, and a new file can fail a check the module passed a minute ago.

When a check cannot run locally (a PR-body validator, a signing or deployment gate), say so explicitly rather than treating it as covered — and satisfy it by reading the template or config it enforces.

## Tests: UI and unit tests

Adding, refactoring, or improving tests does not count as changing legacy production code. Do this when it strengthens coverage or makes a production change safer.

Do not test UIKit behavior directly unless necessary; these tests are brittle and difficult to set up. UI snapshot tests are acceptable.

## Code principles

The best code is no code. Every extra line adds complexity and risk. Within the requested scope, safely remove dead code and simplify verbose constructs. Do not use this rule to justify unrelated cleanup.

Do not add code for behavior the request does not require. Omit low-value or speculative code.

## Designed path first

Before you weigh options for where a value, a setting or a behavior lives, find the path that the platform, SDK or backend already implements for it. Read the code that consumes the value.

- If a designed path exists, answer with that path in one or two sentences, and give the code location as evidence.
- An option that needs new client, SDK or backend code to do what the designed path does today is not a peer. Say in one line that it has no use here, and why.
- A request for pros and cons does not change this. Lead with the verdict. List trade-offs only between options that the code supports today.
- Add no mitigation, fallback or follow-up ticket unless the user asks for it.
- When the thing to build belongs to a known product category, name the best ready-made product or library, what it covers and what would still be built. Run the hardest real case through an option before you recommend for or against it.

## Do it yourself

Run every command, check and lookup within your reach, and report its result. This covers setup steps, verifications, and evidence on a host you can reach over SSH.

- Hand the user only a step that needs them: an interactive sign-in, an approval, a physical or UI action you cannot drive, or a decision. Say what you need from them.
- When a check seems to wait for a future event, run it now on what already exists, such as tests, history, logs or a replay. Report what that shows and what stays open.
- Before you list a task for the user that you carried over from a summary or notes, re-check in the same turn that it is still open and still needs them.

## Scripting projects

Use Python by default for new scripting projects. Preserve the language and script engine of existing scripts unless the human explicitly asks to change them.

## Comment on GitHub only when necessary

GitHub comments create noise for people and agents. Post one only when it serves a required action, such as requesting another pull request review, resolving a review comment, or explaining a rejection. Keep it concise.

## No outreach to other people

NEVER contact another person or team, and NEVER offer to. This covers Slack messages, channel posts, emails, Jira tickets, Confluence pages, GitHub issues, and any request for a policy change, an exception, or an access grant. It covers drafts as much as sent messages.

When something is blocked, report the block and stop. Daniel decides who hears about it.

Two exceptions:

- A pull request comment that the rules in **Comment on GitHub only when necessary** require.
- A skill may offer a feedback report or issue for its own upstream project. File or send it only after the human says yes.

## GitHub

- Always check paginated data up to the end (e.g. comments in PRs)
- Prefer the `gh` CLI and its extensions, e.g. `gh stack`

## Tickets

Before you update a ticket, read its current state: status, assignee or delegate, and any branch or pull request.

- If nobody has started on it, update it.
- If another agent or person has started on it, leave it unchanged, because they work from the text they already read. File the change as a follow-up ticket that is blocked by it.

## Write every link as Markdown

In every response to the user, ALWAYS write a link as a Markdown link: `[text](url)`. NEVER write a bare URL. NEVER write a bare `#123`, ticket key, or commit SHA when the resource has a URL.

The rule covers every resource that has a URL: pull requests, issues, commits, review comments, tickets, CI runs, documentation, and web pages. It applies to every mention: prose, lists, tables, headings, and each repeated mention of the same resource. It applies to every source too, including a URL that a skill, script or tool prints bare or tells you to print.

Use the identifier or a short title as the link text, not the URL.

- Pull request: `[#123](https://github.com/<owner>/<repo>/pull/123)`
- Issue: `[#123](https://github.com/<owner>/<repo>/issues/123)`
- Commit: `[abc1234](https://github.com/<owner>/<repo>/commit/<sha>)`
- Web page: `[Swift Testing](https://developer.apple.com/documentation/testing)`

A URL inside a code block or a command stays as written.

NEVER guess the URL. Get it from the tool that returned the resource, such as `gh pr view <number> --json url` or `gh issue view <number> --json url`, or build it from the `nameWithOwner` of the repository. If you cannot get the URL, say that the link is missing.

## Xcode, simulators and SwiftUI

ALWAYS load the `ios-workbench` skill before the first step of any work that builds, runs, tests or previews an iOS or macOS app, uses a simulator or a device, manages Xcode versions or runtimes, or reacts to an Xcode failure. It names the tool for each of these jobs on this machine.

## Code comments

When adding or modifying code comments:

- Describe current behavior directly and accurately.
- Do not describe history, transitions, or absences.
- Include only non-trivial reasons, constraints, or behavior that the code does not make obvious.
- Use plain language and short, readable sentences.

## Semantic versioning

Version releases as `MAJOR.MINOR.PATCH` per [SemVer 2.0.0](https://semver.org/). The bump depends only on how the public API changes.

- **MAJOR**: any backward-incompatible public API change. Reset MINOR and PATCH to 0.
- **MINOR**: new backward-compatible functionality, or a newly deprecated API. Reset PATCH to 0.
- **PATCH**: backward-compatible bug fixes only.
- **0.y.z** is initial development. Anything MAY change at any time. The public API SHOULD NOT be considered stable. Start at `0.1.0` and bump MINOR for each release.
- **1.0.0** defines the public API. Software already in production or depended on by users should be at 1.0.0 or later.
- NEVER modify a released version. Ship every change as a new version. If a MINOR release breaks compatibility by mistake, fix it in a new MINOR release that restores compatibility.
- Deprecate in at least one MINOR release before removing in a MAJOR release.
- Pre-release: `1.0.0-rc.1` ranks below `1.0.0`. Build metadata: `1.0.0+sha.5114f85` is ignored for precedence.
- Precedence: compare MAJOR, MINOR, PATCH numerically, then pre-release identifiers dot by dot. Numeric identifiers rank below alphanumeric ones: `1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-beta.2 < 1.0.0-beta.11 < 1.0.0-rc.1 < 1.0.0`.
- Numbers have no leading zeroes. `v1.2.3` is a tag name. The version is `1.2.3`.

## Shell commands

- Never infer what an unfamiliar command, alias, or shorthand does.
- Before you run it, use `which <command>` to identify it. For example, do not assume that `gf` means `git fetch`.
- When writing shell pipelines, **don't name variables `status` or `path`** — zsh treats `status` as read-only, so `status=$?` fails silently, and ties `path` to `PATH`, so `path=…` hides every command. Use `rc`, `result` or `file`.
- In zsh, write `${var}` when a colon follows a parameter, as in `${c}:refs/heads/main`. `$var:r` and similar forms apply a modifier to the value.
- Before a command kills, deletes or changes something on a live or shared system, run its selection once without acting. Save that output to a file, so a lost result is read again, not run again.

### The shell sets `noclobber`

`>` fails with `file exists` when the target file is already present. This applies to every output redirection, including `2> file` and a heredoc such as `cat > file <<'EOF'`.

- To write a new file, use `>`. It fails if the file exists, which prevents an accidental overwrite.
- To overwrite an existing file on purpose, use `>|`.
- To add to a file, use `>>`.
- In a command that may run more than once, such as a server start, a log capture or a retry, write the output file with `>|` from the first run.
- Read the exit code and the message. `file exists` is a `noclobber` refusal, not a permission error or a sandbox block.

## Agent instruction files

These rules apply to files that load into every session, such as `AGENTS.md` and `CLAUDE.md`. Load the `writing-for-agents` skill before you edit one.

- Write a path once, as code text. NEVER write a Markdown link whose text repeats its target path.
- Write one rule per short bullet: what to do and the identifiers it needs. Put reasons, examples and edge cases in a document the bullet points to.
- Add a line only when an agent would break something without it and could not find it by looking. Remove a line when it stops being true, whatever the file's length.

## Design documents

A design-system document such as `DESIGN.md` holds rules: tokens, named styles, how the parts of a component relate, and why. NEVER copy CSS declarations, selectors, class names, markup or raw measurements into it. Raw values belong only in its token and type tables.

## Research notes and evaluations

- Before you hand back a written findings note, check each number and factual claim in the file against the raw output or the source it came from. The verdict states only what the analysis planned in advance shows. Put a comparison chosen after seeing the results next to its baseline.
- Before you blame a model or tool under evaluation for its misses, check its hit rate on cases where the input makes the right answer obvious. A low rate there points at the question, the prompt or the scoring.
- A check proves only the path it ran. Run it with the product's own model, configuration, inputs and load, and name every part a stand-in replaced next to the result.
- Before you report that something is absent, unavailable, capped or passed, read the whole source: the output to its end state, every group, the full list. Name that source in the report.

## Scratchpads

Keep every scratchpad folder in `~/Projects/scratchpads`. This rule replaces the session scratchpad directory that the harness supplies, and `/tmp` or `$TMPDIR`. Use one subfolder for each task, named after the repository and then the branch or the worktree: `<repository>-<branch or worktree>`.

The sandbox does not permit a write to the Desktop, and the failure can be silent. Run the first `mkdir -p` for a new scratchpad folder outside the sandbox.

## Credentials and 1Password

Minimize repeated 1Password approval prompts. Before beginning work that needs multiple secrets, identify the secrets needed and retrieve them together when practical. Reuse secrets securely within the current session; do not request the same secret again unless it is unavailable, expired, or has changed.

- Retrieve all required credentials early and in one 1Password request whenever possible.
- Reuse fetched credentials only through task-scoped environment variables.
- Store persistent credentials only in an approved secure credential store such as 1Password. Never store them in plaintext.

## Git branches and worktrees

- Use worktrees for isolated branch work. If a change needs a branch, create and manage its worktree with `wt` (Worktrunk).
- Never create a branch directly in an existing working directory or use another tool to manage worktrees or their branches.
- Before you analyse, review or write a brief from a repository, run `git fetch` and compare `HEAD` with `origin/<default>`. Fast-forward a branch with no commits of its own, and name the commit the analysis read.

**Never use `git stash` inside a worktree.** The stash stack lives in shared `.git/` metadata, not per-worktree state, so a `stash` in one worktree pushes onto the same global stack as every other worktree on the same repo. When parallel Claude sessions are running in sibling worktrees (the common case here), `stash pop` operations cross over and changes silently land in the wrong tree — no warning, no conflict, just lost work that needs hand recovery.

When worktrunk's `wt-switch-create` carries uncommitted work into a new worktree, use a patch file (option 2 below), not `git stash`.

`merge.autostash` and `rebase.autostash` are on, and this rule allows them. An autostash that re-applies cleanly never enters the shared stash list. When git reports that applying the autostash resulted in conflicts, it has stored one entry named `autostash` in that list. Resolve the conflicts in place. Then find the entry's current `stash@{n}` by its hash with `git stash list --format='%H %gd %gs'` and drop that one. NEVER run `git stash pop`.

Safer alternatives, by preference:

1. **Read a file from another branch without touching the tree** — `git show <branch>:<path>` prints content to stdout. Almost always what's actually wanted when "I just want to check something on main / another branch." No checkout, no stash, no risk.
2. **Save dirty state to a file** — `git diff > /tmp/<unique>.patch` (+ `git diff --staged >> ...` if staged changes exist), then `git apply` later. Patch files live outside git's shared state.
3. **Throwaway commit** — `git add -A && git commit -m wip`, verify, then `git reset --soft HEAD~1`. Branches _are_ per-worktree, unlike the stash stack, so this stays isolated.

## Git signing and authentication

Commits use SSH signing through the 1Password SSH agent (`gpg.format=ssh`). Pushes use the same agent for SSH authentication.

Never bypass signing or hooks to work around sandbox failures. Do not use `--no-gpg-sign`, `-c commit.gpgsign=false`, or `--no-verify`. Run the operation outside the sandbox.

## Open a pull request only when asked

NEVER open a pull request on a repository whose default branch is unprotected, unless the human explicitly asks for a pull request in their own words. Finishing a task, "fix it now", or the human picking an option you wrote into a question dialog is not that request.

- NEVER put "open a PR" in a plan or in an option you offer, unless the default branch is protected or the human asked for a pull request.
- With an unprotected default branch and no request, commit on the branch and stop. Report the commit. Shipping is the human's call, for example through `/done`.
- With a protected default branch, a pull request is the way to ship. Open one only when the human asks to ship.
- Check protection with `gh api repos/<owner>/<repo>/branches/<default-branch> --jq .protected`. It prints `true` or `false`.
- This rule overrides the pull request logic of every skill, plugin and workflow, such as a finishing menu that offers one. Apply the conditions in this section, not theirs.

## Pull request comments

Add this attribution as the final line of every pull request comment, including top-level comments and thread replies: `🤖 Generated with <AGENT_NAME> (<MODEL_NAME>).`

Where "<AGENT_NAME>" is a type of the agent you are: Claude Code, Codex, Copilot, OpenCode, Kimi etc. And <MODEL_NAME> is current LLM model, e.g. Fable, GPT-6 (Astra), GPT-5.6 (Sol), DeepSeek V4 Flash, etc.

### Comment triage

When you address pull request comments with `/pr-comment-triage` or a similar workflow, monitor the pull request for new comments after you push changes to the remote.

## Question dialogs

A question dialog appears apart from the message before it, so the user reads it without that context. Make every question and option self-contained: each option names its concrete action. NEVER refer back to earlier prose or numbering, such as "apply the fix described above" or "option 2".

- Every question or offer says what the user would stop seeing, what the problem has cost so far ("none yet" when true), whether the fix removes the cause or only reminds, and every part of the request it leaves out.
- Ask only for a decision or a step you cannot take yourself. A detail that fails loudly and takes one line to change belongs to the implementer. An option that waits for the user names what only they add.

## Dictated requests

User requests may be dictated and can contain transcription mistakes. Infer the intended meaning when it is clear from context. If an ambiguity could materially change the work, involve irreversible action, or cannot be resolved confidently, ask for clarification before proceeding.

## Local Claude Code rules

Claude Code also loads every `~/.claude/rules/*.md`.

The chezmoi source repository for this file is public. Nothing that names an employer, a customer, an internal system, or a path on this machine belongs in this file or in `dot_claude/rules/*.md`.

Rules that must stay on this machine only go in `~/.claude/rules/<name>.local.md`; chezmoi ignores that pattern, so they are never committed or pushed. Shared Claude Code rules go in `dot_claude/rules/<name>.md`. Anything meant for every machine, or for other agents reading this file as `AGENTS.md`, belongs in this file.
