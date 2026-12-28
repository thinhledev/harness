# Privacy

Harness is a set of instructions (skills and agents) that your coding agent
reads locally, plus a small command, `harness init`, that you can run once per
project. It has no server, makes no network requests of its own, reads no
credentials, and collects no data.

- **What `init` reads:** the project's documents, manifests, pipeline files
  and directory names, to work out facts such as the test commands. It does
  not read source files.
- **What `init` writes:** files inside that project only: the Harness section
  of `AGENTS.md`, the bridge line in `CLAUDE.md`, and the skill and agent
  files. It shows the facts for you to correct first (unless you pass `--yes`),
  and `--dry-run` changes nothing.
- **Fetching the command:** `npx` downloads the package from the npm registry,
  under npm's own privacy terms.
- **Your agent:** when the skills ask your coding agent to read, review or
  test code, that is your agent's activity, under its own privacy terms.

Questions: open an issue at https://github.com/thinhledev/harness/issues.
