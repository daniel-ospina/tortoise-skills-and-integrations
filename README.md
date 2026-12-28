# Tortoise Skills & Integrations

The official agent skills for working with [Tortoise](https://github.com/daniel-ospina/tortoise) — the epistemic graph engine. Install them into your AI agent's skills directory to let it read, write, and reason over your Tortoise graph.

## Skills

| Skill | Type | What it does |
|---|---|---|
| `how-to-use-tortoise` | passive | Read and write the graph — points, operators, relevance modifiers, NANDs, supersede, delete, annotate. Your agent loads it automatically when installed. |
| `tortoise-decide` | invoke | Make a decision with the graph — refine the decision, research options/criteria/findings, wire IMPL/NAND/relevance-modifier edges, rank options by EP confidence. |

### Optional skills

- [`optimization-loop`](skills/optimization-loop/SKILL.md) offers independent guidelines for improving products, processes and systems. It covers framing problems, comparing alternatives and recording what you learn in Tortoise. If your agent lacks a `research` skill, use its usual research tools.

## Install

Install the two core skills with one command (project-scoped for Claude Code / Codex / Cursor; personal for Pi):

```bash
curl -fsSL https://app.premiselabs.co/install-tortoise-skills.sh | bash -s -- --harness claude
```

Replace `claude` with `codex`, `cursor`, or `pi` for other agents. Re-running the installer updates the skills in place.

### Manual install

Clone this repo (or download the folders) and copy each skill into your agent's skills directory:

- **Claude Code:** `~/.claude/skills/` (personal) or `.claude/skills/` (project)
- **Codex:** `.agents/skills/` (project) — Codex's documented skill root; the same path the official installer writes
- **Cursor:** `.cursor/skills/` (project)
- **Pi:** `~/.pi/agent/skills/`

```bash
cp -r skills/how-to-use-tortoise ~/.claude/skills/
cp -r skills/tortoise-decide ~/.claude/skills/
# Optional
cp -r skills/optimization-loop ~/.claude/skills/
```

## Requirements

- A Tortoise account (signed in via OAuth 2.1 or an API key from [app.premiselabs.co](https://app.premiselabs.co)) — the skills talk to the Tortoise API and MCP server.
- The skills are plain `SKILL.md` files conforming to the [Agent Skills open standard](https://agentskills.my/specification/).

## Where to edit what

Tortoise consumer artifacts live in **two** repositories. Editing the wrong one
is a drift, not a fork: the copy served at `app.premiselabs.co` is **derived**,
and a fail-closed parity gate in the Tortoise repo keeps the two byte-identical.

| Artifact | Authored in | How it reaches a customer |
|---|---|---|
| the two core skills under `skills/` | **this repo** | mirrored byte-for-byte into [`daniel-ospina/tortoise`](https://github.com/daniel-ospina/tortoise) at `website/apps/dashboard/public/skills/` and served at `app.premiselabs.co/skills/<name>/SKILL.md`. The pin is `config/served-skills-upstream.yml` in that repo; `tools/served_skills_parity.py --sync` re-derives the mirror |
| `install-tortoise-skills.sh` | [`daniel-ospina/tortoise`](https://github.com/daniel-ospina/tortoise) → `website/apps/dashboard/public/install-tortoise-skills.sh` | install with the curl one-liner above |
| `tortoise-onboarding` | `daniel-ospina/tortoise` → `tortoise/onboarding/SKILL.md` | served at `app.premiselabs.co/skills/tortoise-onboarding/SKILL.md` as a one-time setup flow |

The optional `optimization-loop` skill is available by manual installation and is authored here. The one-command installer covers the two core skills.

**To change a core skill:** edit it here, then — in the Tortoise repo — run
`uv run python tools/served_skills_parity.py --sync` and commit the mirrored
skills together with the pin. A run that skips that step reds the parity gate
rather than serving the stale copy.

## License

[MIT](LICENSE) — free to use, modify, and redistribute. This repo is the public source of truth for the skills under `skills/`.
