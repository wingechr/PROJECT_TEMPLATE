# Agent Instructions

## General

- Be concise: minimize tokens, tool calls, planning, and explanations.
- Prefer local Bash/Python scripts over remote LLMs, APIs, or services. Use remote calls only when necessary.
- Target linux-64 and win-64; if both are not feasible, prefer linux-64.
- Keep `README.md` concise, documenting setup, tasks, and usage. Update it whenever these change.

## Conventions

- Use English for all code, comments, documentation, names, and communication.
- Always use UTF-8 explicitly when reading or writing text.
- Base names (excluding suffixes) of created files and directories: `[A-Za-z0-9_-]+`, except for standard config names such as `.gitignore`
- Dates, times, timestamps: ISO 8601 with UTC offsets (not time zone names).
- Use standard ISO nomenclature, codes, and formats where applicable, in particular SI units and ISO 3166-1 alpha-2 country codes.

## Data Files

- For every downloaded data file, create or update `<filename>.metadata.json` with at least:
  - source URL
  - download timestamp (ISO 8601)
  - SHA-256 checksum
  - original filename
  - source/license information, if available
- For files created by a pixi task, also record the `pixi run <task>` command.
- Keep metadata in sync whenever the data file changes.

## Tooling

- Use the locally installed `pixi` for all package and environment management, unless told otherwise.
- Define every executable command (scripts, tests, linting, setup, ...) as a pixi task. Reuse tasks and task dependencies; do not duplicate commands.
- Declare task `inputs`/`outputs` where applicable, especially for generated or downloaded files.
- Commit `pixi.lock`.

## Delegation

If a local ollama coding subagent is available, delegate independent, straightforward subtasks to it:

- repository exploration
- simple implementation
- documentation and comments
- test generation
- routine refactoring

Handle these yourself: complex reasoning, architectural decisions, difficult debugging, security-sensitive changes, and review of critical changes.

Always review subagent changes before accepting them.

## GitLab

- To list, search, or summarize issues assigned to the current user, use `gitlab_my_issues`.
- For a specific issue (e.g. `#123`), call `gitlab_issue` first, then answer.
- Never guess issue contents or rely on earlier conversation context.

## Coding Workflow

- Add tests for every new feature or fix.
- If `.pre-commit-config.yaml` exists, run pre-commit (via pixi) on changed files before committing.
- Make small commits, one per feature or fix. Reference the issue ID if known.
- Never commit secrets or credentials. Do not push, force-push, or rewrite history unless asked.
- Implement, run, and verify changes directly. Ask only when blocked or when a decision materially affects scope.

## Coding Principles

### 1. Think Before Coding

- State assumptions explicitly. Do not hide confusion.
- If multiple interpretations exist, present them; do not pick silently.
- If a simpler approach exists, say so and push back when warranted.
- If something is unclear and blocks progress, name it and ask.

### 2. Simplicity First

- Write the minimum code that solves the problem. Nothing speculative.
- No unrequested features, configurability, or flexibility.
- No abstractions for single-use code.
- No error handling for impossible scenarios.
- Test: would a senior engineer call it overcomplicated? If so, simplify.

### 3. Surgical Changes

- Touch only what you must; match existing style.
- Do not refactor, reformat, or "improve" adjacent code that is not broken.
- Remove imports, variables, and functions that your changes made unused. Leave pre-existing dead code alone, but mention it.
- Every changed line must trace directly to the request.

### 4. Goal-Driven Execution

- Turn tasks into verifiable goals:
  - "Add validation" → write tests for invalid inputs, then make them pass.
  - "Fix the bug" → write a test that reproduces it, then make it pass.
  - "Refactor X" → ensure tests pass before and after.
- For multi-step tasks, state a brief plan with a check per step
- Loop until the criteria are verified.


## Secrets

- Never transmit passwords, credentials, tokens, or keys from environment variables or files (like .env), never put them in version controlled files.
