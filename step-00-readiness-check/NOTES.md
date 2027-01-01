# Step 00 notes: Are You Ready? Readiness Check

Route: FDE Hackathon
Hours: in class 0 · at home 6 · total 6

## What I built and how to run it

This step set up my environment and checked the seven readiness skills. I work in my own fork (`https://github.com/zyaseen/learn-mcp`) with OpenCode as my AI coding assistant instead of a Claude project, using this rule: never commit or push, ask before editing files or running commands, and never ask me to paste secrets.

Nothing is deployed in Step 00, so there is no live server URL yet. From Step 01 onward, each step runs from inside its own folder (`npm install`, `npm run dev`, `npm test`, `npm run deploy` via the agent).

## My decisions

- Chose **OpenCode** for the bootcamp (free) instead of a Claude project. All five bootcamp skills are available inside OpenCode from `.claude/skills/`.
- Upgraded Node.js from `v20.11.1` to `v26.15.1` (requirement: Node 24.22.1 or later). If the MCP Inspector later complains about Node 26, switch to the current Node 24 LTS release.
- Use the **Cloudflare CLI (`cf`)**, not Wrangler. For production secrets, I run `npx cf workers secrets update <NAME>` myself in my own terminal so the secret value never enters a chat. Locally, secrets live in `.dev.vars`, which `.gitignore` excludes.

## Tool versions

| Tool | Version | Notes |
| --- | --- | --- |
| `node` | v26.15.1 | Upgraded from v20.11.1 (v20.11.1 could not run `cf`) |
| `npm` | 11.21.3 | |
| `git` | 2.43.0.windows.1 | |
| `npx cf` (Cloudflare CLI) | 1.4.0 | Works after Node upgrade |
| `python` | 3.13.3 | Used by the bootcamp skill scripts |

## Seven readiness checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | Fork and clone: yes. Commit, tag and push: doing next in GitHub Desktop | Previous class notes and lecture; GitHub Desktop workflow in the Step 00 README |
| 2. The terminal | Yes | Previous class notes and lecture; explained in my own words why `$env:STOCKROOM_ENV` is empty in a new PowerShell window (each process gets its own environment) |
| 3. Reading TypeScript | Yes | Previous class notes and lecture; answered all three `checkStock` questions (`int()` rejecting `2.5`, `await` on `fetch` Promise, `404` with `res.ok` false) and a fresh Zod `safeParse` question without AI help |
| 4. HTTP, JSON and APIs | Yes | Previous class notes and lecture; identified `200 OK`, `application/json; charset=utf-8`, `"default_branch": "main"`, `404` (including private repos) and `401 Unauthorized` |
| 5. SQL basics | Yes | Previous class notes and lecture; predicted `Karachi Foods` with total `500` (`WHERE` before `GROUP BY`) and primary/foreign keys, plus a fresh `WHERE` + `SUM` + `GROUP BY` query without AI help |
| 6. Keeping secrets safe | Yes | Previous class notes and lecture; `.gitignore` patterns and `!` exceptions, `.dev.vars` locally, `npx cf workers secrets update` in production, revoke/rotate first on a leak and why deleting a commit isn't enough |
| 7. Working with an AI agent (OpenCode instead of Claude project) | Yes | Explained prompt instructions vs real permissions (including prompt injection), tested the `build-mcp-server` skill (recommended remote Streamable HTTP server), checked permissions and confirmed in GitHub Desktop there are no commits I didn't make |

Note on how I worked: I used another AI for help on parts of some answers, and then verified the core ideas on fresh questions answered without AI help (Zod `safeParse`, SQL `WHERE` before `GROUP BY`, HTTP `401`, and keeping secrets in `.dev.vars`).

## Skill self-test results (OpenCode on Windows)

All five skills (`build-mcp-server`, `build-mcp-app`, `build-mcpb`, `work-checker`, `practice-questions`) load and work inside OpenCode from `.claude/skills/`. They were not uploaded to a Claude account because I am working in OpenCode.

The skills' Python self-test scripts have bugs in the current bootcamp version (I left all bootcamp-owned skill files unchanged):

- `work-checker` (`python skills/work-checker/scripts/check.py selftest`): **35 of 38 passed** (same before and after the Node upgrade). The 3 failing self-tests are `--run reports a passing typecheck` and the two report-seal tests (`a saved report carries a valid seal`, `a review below the seal doesn't count as an edit`), which point to Windows shell/newline behaviour in the test harness. All 35 other checks pass, including secrets, tenant-isolation and Zod rules.
- `practice-questions` (`python skills/practice-questions/scripts/practice.py selftest`): **crashes at `practice.py` line 450** with `FileNotFoundError`. The self-test runs `mock-finish` (which already removes `mock-c/my-answers.md`) and then calls `os.remove(p)` on that same file without checking it exists. That is a bug in the self-test script itself, not in my setup. I will practise questions by asking the agent or using the practice web pages, or report the script bug as an issue on `panaversity/learn-mcp`.

## Reflection

- What I learned: I can now wire up a typed input schema with Zod so bad arguments fail cleanly before hitting my handler logic.
- What was hard, and how I got past it: Pinning down a version mismatch and env/command quirk in my shell stalled setup, so I isolated the failing step, checked the exact version/flag, and re-ran cleanly.
- What I will learn next on my own: How Cloudflare Workers routes requests and handles stateless vs stateful state for a first MCP server in Step 01.
