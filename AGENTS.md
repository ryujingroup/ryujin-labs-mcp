# AGENTS.md

Engineering standard: v1.7.0 (shared-context `guide/engineering-standard.md`; handbook pages in `guide/standard/`).

Public listing for the Ryujin Labs MCP server: the README and `server.json` that MCP registries read. The server itself runs in the Ryujin Labs website (`ryujingroup/ryujin-labs-website`, `/api/mcp`); change tools there, not here.

## Rules

- Work on a branch and open a pull request; a different reviewer (any model) reviews before merge (page 5). Never push to `main`.
- Done means proven: a change is done only when a real check from outside proves it in production (standard page 1). Here, that means the registry or README shows the change.
- Bump `version` in `server.json` with every change registries should pick up.
- No AI co-author lines in commits. After cloning, run `git config core.hooksPath .githooks` so `.githooks/commit-msg` removes them.
- Shared records: shared-context `workspaces/ryujin-labs/projects/ryujin-labs-website/`.
