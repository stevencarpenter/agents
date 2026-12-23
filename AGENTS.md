# agents

This repository is the public registry of agent definitions and shared rubrics. Each agent is a Claude-native subagent file at `agents/<name>/agent.md`. Each shared rubric is a skill at `skills/<name>/SKILL.md`. The `agent_registry` package validates both trees, inlines the rubrics that an agent names in its `skills:` field, and emits agent files for Claude Code, Codex, OpenCode, Copilot, and Cursor. `README.md` describes the source format, the isolated read-only contract, and `sync-manifest.toml`. Read it before you add or change an agent.

`CLAUDE.md` is a symlink to this file. Edit `AGENTS.md` only. `just check` and CI fail when the symlink is missing or wrong.

## Commands

    just check            # unit tests, validate, and emit every target into build/
    just test             # uv run python -m unittest discover -s tests
    just validate         # check agents/, skills/, and sync-manifest.toml
    just emit-claude      # also emit-codex, emit-opencode, emit-copilot, emit-cursor
    just routing-context  # print the session-start routing block from tools/routing/

CI also runs `uv run --project eval --locked --all-extras python eval/test_dependencies.py`. It is offline and does not call a model API.

`just check` and the eval dependency test each take about 25 seconds with a warm `uv` cache. In a fresh clone or worktree, `uv` creates `.venv` on the first run and needs network access to fetch Python, the root `dev` dependency group, and the `eval/` dependencies. The `justfile` runs recipes under `zsh`. Without `just` or `zsh`, run the steps in `.github/workflows/check.yml` directly.

The root project uses `uv` and has no runtime dependencies. `eval/` is a separate `uv` project. Each project pins its own Python in a `.python-version` file, and the two differ.

`just install` and `just install-<target>` write into live tool configuration: `~/.claude/agents`, `~/.codex/agents`, `~/.config/opencode/agents`, `~/.config/github-copilot`, and `~/.cursor/agents`. `dfm sync` runs the same installer from `~/projects/agents`. Run these only when the task says to. Tests that install or change fixtures use a temporary directory.

`eval/run_eval.py` calls a paid model API (Anthropic, Bedrock, or Vertex) and costs money. Do not run it unless the task says to. `eval/HANDOFF.md` has the setup.

`mining/mine_hippo.py` reads the owner's live Hippo database by default. Run it only with `--db` set to a fixture database, as `tests/test_mine_hippo.py` does.

PR descriptions include the "Public-content check" checklist from `.github/pull_request_template.md`, in addition to any other headings.

## Layout

- `agents/<name>/agent.md`: one agent per directory, YAML frontmatter and a prompt body.
- `skills/<name>/SKILL.md`: shared rubrics. Some have `evals/`, `scripts/`, or `bench/`. `skills/blind-review/` is a standalone skill with scripts.
- `schema/`: JSON schemas for agent and skill frontmatter.
- `agent_registry/`: `agents.py` (parse, validate, inline skills), `cli.py` (commands and the sync manifest), and one emitter module per target.
- `sync-manifest.toml`: on and off toggles for each agent and skill, and for the `session-routing` hook.
- `tools/routing/`: the routing block generator and `routing-overlay.md`, its hand-written rules. `tools/hooks/`: Claude Code hook scripts.
- `tests/`: the unittest suite. `tests/challenges/` holds agent challenge fixtures.
- `eval/`: MLflow A/B evaluation of rubric inlining. `mining/`: queries over `hippo.db`.

## Rules

- This repository is public. Keep credentials, tokens, customer details, employer-specific agents, and private infrastructure names out of it. The validator does not detect private names or customer details.
- Keep language agents general and reusable. A product agent can name a public repo layout and its gates. Private deployment details belong in the owner's encrypted local configuration.
- `build/` is ignored scratch output. Do not commit it.
- Do not add linters or type checkers because a language rubric mentions them. `just check` is the gate.
- When a new agent family overlaps an existing one, add a disambiguation rule to `tools/routing/routing-overlay.md`.
- If the checkout has a `.jj/` directory, use the `just jj-*` recipes (`just jj-help` lists them) and `skills/jj-guidelines/SKILL.md`.
