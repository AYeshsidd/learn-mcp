@'
# Step 00 - Readiness Check

## Tool Versions

| Tool | Version |
|---|---|
| Git | 2.56.0.windows.2 |
| Node.js | v24.21.0 (upgrade pending) |
| npm | 11.19.0 |
| Wrangler | 4.177.0 |

## Readiness Results

| Check | Passed? | What I read |
|---|---|---|
| 1. Git and GitHub | Yes | Fork, origin/upstream remotes, branches, commits, tags and Git CLI workflow. |
| 2. The terminal | Partial | Git, Node, npm and Wrangler verified. Node upgrade pending. |
| 3. Reading TypeScript | Yes | Zod validation, async/await, HTTP error handling. |
| 4. HTTP, JSON and APIs | Yes | GitHub API, HTTP 200, JSON headers and 404. |
| 5. SQL basics | Yes | WHERE, JOIN, GROUP BY, primary and foreign keys. |
| 6. Keeping secrets safe | Yes | .dev.vars, Git ignore, .dev.vars.example, production secrets and credential rotation. |
| 7. Working with Claude in a Claude project | Pending | Claude Desktop Code workspace unavailable; free alternative pending. |

## Reflection

- What I learned: How Git remotes, terminal tools, APIs, SQL and local/production secrets fit into a development workflow.
- What was difficult and how I solved it: Setting up the Git workflow and understanding secret protection. Verified ignored files using Git commands.
- What I will learn next on my own: MCP architecture, MCP servers, tools, resources and prompts.
'@ | Set-Content .\step-00-readiness-check\NOTES.md -Encoding utf8