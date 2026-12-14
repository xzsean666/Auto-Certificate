# AGENTS.md — Repository Rules for AI Agents

This repository provides **ngx-cert-manager** (`Auto-Certificate`), a modular Bash CLI/TUI toolkit for Nginx reverse proxies and Let's Encrypt / ACME certificates.

## Auto-Discovered Operational Skill
- For operating, deploying, rotating tokens, or troubleshooting Nginx/SSL with this tool, load the workspace skill at `.agents/skills/ngx-cert-manager/SKILL.md` (mirror in `docs/AI/SKILL.md`).

## Non-Negotiable Coding & Execution Rules
1. **Never commit secrets or generated credentials**: `config.env`, `.tokens/`, `*.token`, and `/etc/letsencrypt/cloudflare.ini` must never be committed or printed to public logs. Use `config.env.example` as the clean configuration template.
2. **Never invoke TUI interactively from an agent**: Always pass CLI subcommands (`site`, `cert`, `token`, `nginx`, `timer`, `diagnose`, `remote`) to `./ngx-cert-manager`.
3. **Preserve Bash safety conventions**: Keep `set -eo pipefail` in `ngx-cert-manager`, quote expansions properly, and keep changes compatible with `lib/*.sh` sourcing order and `config.env.example` fallback.
4. **Always verify before finishing**:
   - After code changes: run `make lint && bash tests/run_all.sh` (all 10 suites must pass).
   - After Nginx changes: run `sudo ngx-cert-manager nginx test`.
5. **Project AI tracking docs**: Engineering guidelines and architecture notes live in `docs/AI/AI_AGENT_PROMPT.md`, `docs/AI/ARCHITECTURE.md`, `docs/AI/GOAL.md`, `docs/AI/TASK_INDEX.md`, and `docs/AI/SESSION_STATE.md`.
