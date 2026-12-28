# repo-ready

[![CI](https://github.com/AtiaAbk/repo-ready/actions/workflows/ci.yml/badge.svg)](https://github.com/AtiaAbk/repo-ready/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen.svg)](pyproject.toml)

A **zero-dependency Python CLI** that audits any GitHub repository for **AI agent config & MCP security** (`AGENTS.md`, `CLAUDE.md`, `SKILL.md`, `.cursorrules`, `mcp.json`), **open-source readiness**, and **basic secret hygiene** — with a score (`0–100`), grade (`A+` to `F`), and actionable checklist.

---

## Why `repo-ready`?

Developers copy `SKILL.md`, `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, and `mcp.json` files from GitHub every day — often without noticing hidden prompt-injection instructions, risky `curl | bash` commands, unpinned `npx` runners, or hardcoded API keys. On top of standard open-source health checks, `repo-ready` audits those AI agent files in under a second with zero external dependencies.

## Features


- **AI Agent & MCP Security Scanner (`--agent-only`):** scans `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `SKILL.md`, `.cursorrules`, `.cursor/rules/`, `.claude/commands/`, `.agents/skills/`, and `mcp.json` for:
  - Zero-width / bidirectional hidden Unicode characters
  - Suspicious imperative instructions inside HTML comments (`<!-- ... -->`)
  - Prompt-injection & data-exfiltration phrases
  - Risky shell commands (`curl | bash`, `base64 -d | sh`, `eval $(...)`)
  - Unpinned `npx` MCP runners and hardcoded secret env vars
- **100% Python standard library** — runs anywhere with Python 3.10+.
- **3 output formats:** `text`, `json`, and `markdown` (great for PR comments!).
- **CI-ready:** use `--fail-under SCORE` to fail a workflow when hygiene drops.
- **Secret hygiene:** flags risky filenames (`.env`, `id_rsa`, `credentials.json`) and common secret patterns (AWS keys, GitHub tokens, OpenAI keys, Slack tokens, private key headers).

## Quickstart

```bash
git clone https://github.com/AtiaAbk/repo-ready.git
cd repo-ready
pip install -e .

# Full open-source + AI agent security audit
repo-ready .

# Scan only AI agent instruction files & MCP configs
repo-ready . --agent-only

# Output Markdown (great for PR comments)
repo-ready /path/to/your-repo --format markdown

# Fail in CI if score is below 80
repo-ready . --fail-under 80

# Or run without installing
PYTHONPATH=src python3 -m repo_ready .
```

## Example Output

```text
repo-ready audit: /path/to/repo-ready
Score: 100/100  (Grade: A+)
------------------------------------------------------------
[PASS] README                       10/10  Found README.md.
[PASS] License                      15/15  Found LICENSE.
[PASS] Contributing guide           10/10  Found CONTRIBUTING.md.
[PASS] Code of conduct               5/5   Found CODE_OF_CONDUCT.md.
[PASS] Security policy               5/5   Found SECURITY.md.
[PASS] GitHub issue & PR templates  10/10  Found issue and pull request templates.
[PASS] CI workflow                  10/10  Found 1 GitHub Actions workflow(s).
[PASS] Test suite                   10/10  Found a test directory.
[PASS] .gitignore                    5/5   Found .gitignore.
[PASS] Secret & risky file scan     10/10  No risky filenames or common secret patterns detected.
[PASS] AI agent & MCP safety        10/10  No AI agent instruction or MCP config files found.
```

## What It Checks

| Check | Points | Category |
| :--- | :---: | :--- |
| `README.md` (present & non-trivial) | 10 | docs |
| `LICENSE` | 15 | community |
| `CONTRIBUTING.md` | 10 | community |
| `CODE_OF_CONDUCT.md` | 5 | community |
| `SECURITY.md` | 5 | security |
| Issue & PR templates (`.github/`) | 10 | community |
| GitHub Actions CI workflow | 10 | quality |
| Test directory (`tests/`, `test/`, etc.) | 10 | quality |
| `.gitignore` | 5 | quality |
| Secret & risky file scan | 10 | security |
| AI agent & MCP config safety scan | 10 | ai-security |

## Contributing

Contributions are very welcome! Check out the [good first issues](https://github.com/AtiaAbk/repo-ready/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22) and read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

[MIT](LICENSE) — created by [Atia Oishe (@AtiaAbk)](https://github.com/AtiaAbk).
