# Hi, I'm Anjali Gupta 👋

**AI Engineering | Intelligent Automation | Developer Tooling | Open Source**

I build zero-dependency Python developer tools and contribute upstream fixes that make AI coding agents, MCP infrastructure, JSON tool schemas, and CI pipelines more reliable and secure.

## 🎯 Focus Areas

- AI agent reliability, cross-provider tool schema compatibility, and MCP configuration tooling
- Developer productivity, static CI guardrails, and configuration security
- Automated testing (`pytest`, `unittest`), AST static analysis, and GitHub Actions automation

## 🛠️ Featured Open-Source Projects

| Project | What it solves | Stack |
|---|---|---|
| [**toolschema-doctor**](https://github.com/anjalisrgi/toolschema-doctor) | Cross-provider JSON Schema linter (`OpenAI Strict`, `Gemini`, `Claude`, `MCP`), target normalizer, static Python `@tool` AST extractor, and token-budget auditor (SARIF 2.1.0 + GitHub Action) | Python 3.10+ · Zero deps |
| [**mcp-doctor**](https://github.com/anjalisrgi/mcp-doctor) | Security auditor, client config linter, and live JSON-RPC handshake/token-budget probe across Claude Code, Cursor, VS Code, Codex CLI, and Roo Code MCP configs | Python 3.10+ · Zero deps |
| [**envguard**](https://github.com/anjalisrgi/envguard) | Secret leak scanner, `.env` vs `.env.example` parity checker, multiline dotenv validator, and redacted example generator for CI & pre-commit | Python 3.10+ · Zero deps |

## 🤝 Open-Source Contributions

### Merged Upstream PRs (14 across 11 repositories)

| Repository | Technical Contribution | PR(s) |
|---|---|---|
| **karthik1219/flakyguard** | Added `--sort duration` ordering, `--min-fails` threshold filtering, and streaming JUnit/TestNG XML parsing via `iterparse` | [#42](https://github.com/karthik1219/flakyguard/pull/42) · [#43](https://github.com/karthik1219/flakyguard/pull/43) · [#76](https://github.com/karthik1219/flakyguard/pull/76) |
| **finwitz/topo** | Added Laravel `routes/web.php` & `routes/api.php` discovery and fixed trailing slash normalization on prefixed routes | [#90](https://github.com/finwitz/topo/pull/90) · [#93](https://github.com/finwitz/topo/pull/93) |
| **Aletheore/Aletheore** | Added `roo` (Roo Code) target support to the MCP client configuration installer | [#1908](https://github.com/Aletheore/Aletheore/pull/1908) |
| **esploro-group/carveout** | Added automated CLI tests verifying the README Rule 144 worked example and `examples/` policy packs | [#78](https://github.com/esploro-group/carveout/pull/78) |
| **aakash1552005/rerunner** | Fixed package version consistency by deriving `__version__` from installed metadata and `pyproject.toml` | [#233](https://github.com/aakash1552005/rerunner/pull/233) |
| **Under-Research-Labs/CONTINUUM** | Added error-branch and cleanup test coverage for `mcp/observation.py` | [#2549](https://github.com/Under-Research-Labs/CONTINUUM/pull/2549) |
| **esploro-group/autoxgb** | Added missingness-proxy feature leakage detection across train/validation splits | [#138](https://github.com/esploro-group/autoxgb/pull/138) |
| **brekkylab/backlot** | Restricted Google Drive `files.list` `'me'` owner handling and enforced HTTP 400 validation on empty owner values | [#1998](https://github.com/brekkylab/backlot/pull/1998) |
| **aiowapy/aiowapy** | Prevented orphaned reactions when deleting chat messages in store operations | [#28](https://github.com/aiowapy/aiowapy/pull/28) |
| **aaryanrwt/athena** | Enforced fail-closed SHA-256 freshness verification on stale context slices | [#36](https://github.com/aaryanrwt/athena/pull/36) |
| **Wareeday/rankmill** | Improved CLI feedback when search queries match no documents | [#48](https://github.com/Wareeday/rankmill/pull/48) |

### Open / Under Maintainer Review (6 PRs)

- [`esploro-group/regulog#100`](https://github.com/esploro-group/regulog/pull/100) — Restrict `ClientProfileModel.risk_tolerance` to `Literal["low", "medium", "high"]` with OpenAPI enum schema
- [`karthik1219/flakyguard#88`](https://github.com/karthik1219/flakyguard/pull/88) — Support gzipped JUnit and TestNG XML reports (`.xml.gz`)
- [`Xylos-Labs/agent-memory-mini#308`](https://github.com/Xylos-Labs/agent-memory-mini/pull/308) — Add `--json` single-line output option to `tags` command
- [`aakash1552005/rerunner#251`](https://github.com/aakash1552005/rerunner/pull/251) — Support custom regex sanitizer rules via `pyproject.toml` and `rerunner.toml`
- [`adlerqa/wardeniq#347`](https://github.com/adlerqa/wardeniq/pull/347) — Halt hung worker heartbeats after configurable silence timeout to unblock migrations
- [`repowise-dev/repowise#7634`](https://github.com/repowise-dev/repowise/pull/7634) — Name attention item kinds explicitly in the changes checklist report line

## ⚙️ Technical Expertise

- **Languages:** Python (3.10–3.13)
- **AI Engineering:** MCP (Model Context Protocol), OpenAI / Anthropic / Gemini tool schemas, LLM reliability & agent tooling
- **DevSecOps & CI:** GitHub Actions, `pre-commit`, SARIF 2.1.0, secret scanning, config parity validation
- **Quality & Testing:** `pytest`, `unittest`, `ruff`, `mypy`, Python `ast` static analysis
