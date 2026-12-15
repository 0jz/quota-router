# quota-router

Local CLI: shows remaining weekly quota per AI provider (`quota`) and routes tasks
from a queue file to the best provider (`route tasks.md`).
Providers: Claude Code, Codex, Gemini CLI, Mistral (Vibe CLI / API).

## Project map
- Language: Python 3.13, stdlib first. No deps until one is clearly needed.
- `config.example.json` — providers, weekly limits, reset day. Copy to `config.json` (gitignored).
- `tasks.example.md` — queue format.
- Planned: `quota_router/adapters/<provider>.py` (read usage), `quota_router/router.py`, `quota_router/cli.py`.
- Results log: `runs.jsonl` (gitignored).

## Reuse, don't rebuild
- CLI invocation: `proof-router/proof_router/providers.py` (sibling local repo) (`_call_codex_cli`, `_call_claude_cli`, `_call_generic_cli`). Copy the needed bits, don't import across repos.
- Claude usage: `~/claude-token-tracker` (Node, ~94 lines; hook writes `~/.claude/token-stats.json`). Port the reading logic.

## Known unknowns (resolve Thursday first)
- What Gemini CLI and Mistral Vibe write to disk. If nothing usable: count usage by wrapping the CLI (router does this anyway).
- Whether Mistral Vibe runs headless. If not: call Mistral API directly.
- Codex: `~/.codex/sessions`. Claude: `~/.claude/projects/*.jsonl`.

## Routing rules v0
- `hard` / multi-step -> Claude, fallback Codex
- `read-heavy` / whole-repo -> Gemini
- `bulk` / boilerplate / tests -> Mistral, fallback Codex
- `review` -> any provider that didn't write the code
- Tie-break: most remaining quota relative to time until reset.

## Plan (Thu 17 – Sun 20 Dec 2026), mornings
- [ ] Thu — Confirm each CLI's log location + headless flags. Finalise config + queue format. Claude adapter (port tracker). [Claude]
- [ ] Fri — Codex, Gemini, Mistral adapters; `quota` command; test on real logs. [Mistral writes, Codex reviews]
- [ ] Sat — Router v0: rules above, invoke CLI headless, log success/tokens/time to `runs.jsonl`. [Claude]
- [ ] Sun — Route 5–10 real tasks, fix breakage, update this file with next steps.

Done when: `quota` is accurate for all 4 providers and `route tasks.md` completes >=5 real tasks.

Later (not this week): Vercel dashboard, learned routing from `runs.jsonl`.

## Progress log
<!-- 2 lines per day: done / next -->
