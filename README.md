# Hi, I'm Anjali Gupta 👋

**AI Engineering | Intelligent Automation | Developer Tooling | Open Source**

I build zero-dependency Python developer tools and contribute upstream fixes that make AI coding agents, MCP infrastructure, and CI pipelines more reliable and secure.

## 🎯 Focus Areas

- AI agent reliability, tool schema compatibility, and MCP configuration tooling
- Developer productivity, static CI guardrails, and configuration security
- Automated testing (`pytest`, `unittest`), AST static analysis, and GitHub Actions automation

## 🛠️ Featured Open-Source Projects

| Project | What it solves | Stack |
|---|---|---|
| [**toolschema-doctor**](https://github.com/anjalisrgi/toolschema-doctor) | Cross-provider JSON Schema linter, target normalizer (`OpenAI Strict`, `Gemini`, `Claude`, `MCP`), static Python `@tool` AST extractor, and token-budget auditor (SARIF 2.1.0 + GitHub Action) | Python 3.10+ · Zero deps |
| [**mcp-doctor**](https://github.com/anjalisrgi/mcp-doctor) | Security auditor, client config linter, and live JSON-RPC handshake/token-budget probe across Claude Code, Cursor, VS Code, Codex CLI, and Roo Code MCP configs | Python 3.10+ · Zero deps |
| [**envguard**](https://github.com/anjalisrgi/envguard) | Secret leak scanner, `.env` vs `.env.example` parity checker, and redacted example generator for CI & pre-commit | Python 3.10+ · Zero deps |

## 🤝 Open-Source Contributions

### Merged Upstream PRs (14 across 11 repositories)

| Repository | Contribution | PR(s) |
|---|---|---|
| **karthik1219/flakyguard** | Added multi-report parsing support, test hardening, and edge-case fixes | [#42](https://github.com/karthik1219/flakyguard/pull/42) · [#43](https://github.com/karthik1219/flakyguard/pull/43) · [#76](https://github.com/karthik1219/flakyguard/pull/76) |
| **finwitz/topo** | Bug fixes and feature improvements in upstream Python workflows | [#90](https://github.com/finwitz/topo/pull/90) · [#93](https://github.com/finwitz/topo/pull/93) |
| **esploro-group/carveout** | Automated verification of README Rule 144 worked example & `examples/` packs | [#78](https://github.com/esploro-group/carveout/pull/78) |
| **Aletheore/Aletheore** | Added Roo Code client support | [#1908](https://github.com/Aletheore/Aletheore/pull/1908) |
| **aakash1552005/rerunner** | Cassette recording / sanitization contribution | [#233](https://github.com/aakash1552005/rerunner/pull/233) |
| **Under-Research-Labs/CONTINUUM** | Added error-branch test coverage for MCP observation | [#2549](https://github.com/Under-Research-Labs/CONTINUUM/pull/2549) |
| **esploro-group/autoxgb** | Upstream fix merged | [#138](https://github.com/esploro-group/autoxgb/pull/138) |
| **brekkylab/backlot** | Upstream fix merged | [#1998](https://github.com/brekkylab/backlot/pull/1998) |
| **aiowapy/aiowapy** | Upstream fix merged | [#28](https://github.com/aiowapy/aiowapy/pull/28) |
| **Wareeday/rankmill** | Upstream fix merged | [#48](https://github.com/Wareeday/rankmill/pull/48) |
| **aaryanrwt/athena** | Upstream fix merged | [#36](https://github.com/aaryanrwt/athena/pull/36) |

### Open / Under Maintainer Review

- [`karthik1219/flakyguard#88`](https://github.com/karthik1219/flakyguard/pull/88) — Support gzipped XML reports (`.xml.gz`) *(4/4 CI checks green)*
- [`Xylos-Labs/agent-memory-mini#308`](https://github.com/Xylos-Labs/agent-memory-mini/pull/308) — Add `--json` single-line output to `tags` command
- [`aakash1552005/rerunner#251`](https://github.com/aakash1552005/rerunner/pull/251) — Custom regex sanitizer rules via `pyproject.toml` and `rerunner.toml` *(22/22 CI checks green)*
- [`adlerqa/wardeniq#347`](https://github.com/adlerqa/wardeniq/pull/347) — Halt hung worker heartbeats after silence timeout to unblock migrations
- [`repowise-dev/repowise#7634`](https://github.com/repowise-dev/repowise/pull/7634) — Upstream PR *(18/18 CI checks passed)*

## ⚙️ Technical Expertise

- **Languages:** Python (3.10–3.13)
- **AI Engineering:** MCP (Model Context Protocol), OpenAI / Anthropic / Gemini tool schemas, LLM reliability & agent tooling
- **DevSecOps & CI:** GitHub Actions, `pre-commit`, SARIF 2.1.0, secret scanning, config parity validation
- **Quality & Testing:** `pytest`, `unittest`, `ruff`, `mypy`, Python `ast` static analysis
