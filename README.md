# claude-toolkit

A [Claude Code](https://claude.com/claude-code) plugin **marketplace** bundling two complementary plugins: an opinionated multi-agent development pipeline and optional graphify knowledge-graph integration. Add the marketplace once, install either or both.

## Quick start

```
/plugin marketplace add FrancescoDonnarumma2005/claude-toolkit
/plugin install claude-agent-pipeline@claude-toolkit
/plugin install claude-graphify-skill@claude-toolkit
```

Refresh later with `/plugin marketplace update`.

## What's inside

| Plugin | Role | Install |
|--------|------|---------|
| [**claude-agent-pipeline**](https://github.com/FrancescoDonnarumma2005/claude-agent-pipeline) | Five-agent dev pipeline — context-manager → backend/frontend developers → test-writer → qa-engineer — with a `qa-gate` commit hook. | `/plugin install claude-agent-pipeline@claude-toolkit` |
| [**claude-graphify-skill**](https://github.com/FrancescoDonnarumma2005/claude-graphify-skill) | Per-project graphify setup: PreToolUse hooks (grep → graphify), git auto-rebuild, CLAUDE.md rules. | `/plugin install claude-graphify-skill@claude-toolkit` |

## Why a marketplace, not one merged plugin

The two are deliberately **separate, independently versioned** plugins:

- **Pipeline** is light and project-agnostic — orchestration only.
- **Graphify** is heavier and **mutates the project** (writes `CLAUDE.md`, `.git/hooks`, `settings.json`).

Merging would force every pipeline user to accept graphify's project mutations. The marketplace keeps them decoupled while making "pipeline + graphify together" a one-step install.

## How they fit together

The pipeline agents use graphify **only when a graph exists** (`graphify-out/graph.json`), falling back to Glob/Grep/Read otherwise:

| Agent | Graphify usage |
|-------|----------------|
| context-manager | orchestrator's `graphify query` summary + `GRAPH_REPORT.md` |
| backend-developer | `graphify query` / `explain` / `path` before reading source |
| frontend-developer | `graphify query` / `explain` before reading source |
| test-writer | `graphify affected` + `graphify query` to scope tests |
| qa-engineer | `graphify affected` per changed file for regression scope |

Install **graphify-skill** and run its setup once per project to light up that path; the pipeline works fine without it.

## License

MIT © FrancescoDonnarumma2005
