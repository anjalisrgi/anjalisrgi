# Hi, I'm Anjali Gupta 👋

**AI & Quality Automation Engineer · Python · Agentic AI · MCP · LLM Reliability & DevSecOps**

I build static developer tooling and contribute upstream fixes focused on **AI agent reliability, cross-provider tool schema governance, automated testing, and CI/CD quality gates**.

## 🛠️ AI Agent & DevSecOps Quality Suite

Three modular, zero-dependency Python CLI/library tools engineered as pre-flight CI guardrails:

| Project | Problem Solved & Differentiator | Key Capabilities |
|---|---|---|
| [**toolschema-doctor**](https://github.com/anjalisrgi/toolschema-doctor) | Cross-provider AI tool schemas break silently across model APIs | **Lint (`TSD001`–`TSD012`), normalize, AST-scan `@tool` code, budget context tokens, and detect breaking schema regressions (`diff` `TSD101`–`TSD109`)** across OpenAI Strict, Gemini, Claude, and MCP (`SARIF`, GitHub Action) |
| [**mcp-doctor**](https://github.com/anjalisrgi/mcp-doctor) | Shared MCP configs leak secrets, break IDE keys, or bloat prompts | Audits 8 AI client formats statically, detects exposed tokens/unpinned servers, and probes stdio handshakes for stdout framing errors, latency (`latency_ms`), and token footprint |
| [**envguard**](https://github.com/anjalisrgi/envguard) | `.env` misconfigurations & accidental key commits break builds | Combines dotenv syntax & multiline parsing, placeholder-aware secret masking, `.env` vs `.env.example` parity diffing, and safe template generation |

## 📐 Engineering Case Studies

### 1. Streaming XML Parser & Memory Optimization — [`karthik1219/flakyguard#76`](https://github.com/karthik1219/flakyguard/pull/76)
- **Problem:** JUnit and TestNG XML report parsers built a full in-memory DOM via `ElementTree.parse()`, allocating unnecessary memory on multi-thousand-test CI XML artifacts.
- **Solution:** Refactored both parsers to streaming `ElementTree.iterparse()` with immediate `elem.clear()` cleanup while preserving backward-compatible output, plus follow-up test hardening for large 6,000-case JUnit and 2,500-method TestNG suites.
- **Measured Outcome (Python 3.12 `tracemalloc`, 6,000 synthetic `<testcase>` XML):** Peak traced XML memory dropped from **`3,281.3 KiB` (`ET.parse`) -> `1,203.6 KiB` (`parse_junit_xml`)** (~63% lower peak allocation).

### 2. Cross-Provider Schema Regression Gate (`diff`) — [`toolschema-doctor v0.2.0`](https://github.com/anjalisrgi/toolschema-doctor)
- **Problem:** Changing a parameter from optional to `required`, narrowing `string | null` -> `string`, or dropping an enum value breaks downstream agent tool calls even when syntax remains valid JSON Schema.
- **Solution:** Implemented recursive `$ref`-aware contract diffing (`diff_tools` / `toolschema-doctor diff`) catching breaking changes (`TSD101`–`TSD105`), provider compatibility regressions (`TSD106`), and token growth (`TSD107`), auditing 100 synthetic schemas in `7.66 ms` and diffing 100 schemas in `28.26 ms`.

### 3. ML Feature Leakage & MCP Reliability Governance — [`autoxgb#138`](https://github.com/esploro-group/autoxgb/pull/138) · [`Aletheore#1908`](https://github.com/Aletheore/Aletheore/pull/1908)
- Added `missingness_proxy` detection in `autoxgb` to flag features whose nullness systematically diverges across splits.
- Added `roo` (Roo Code) target integration to `Aletheore`'s MCP client installer and expanded error-handling/cleanup regression tests for MCP observation in [`CONTINUUM#2549`](https://github.com/Under-Research-Labs/CONTINUUM/pull/2549).

## 🤝 Selected Upstream Open-Source Contributions

| Repository | Engineering Impact | PR |
|---|---|---|
| **karthik1219/flakyguard** | Streaming XML `iterparse`, `--min-fails` filtering, `--sort duration` | [#76](https://github.com/karthik1219/flakyguard/pull/76) · [#43](https://github.com/karthik1219/flakyguard/pull/43) · [#42](https://github.com/karthik1219/flakyguard/pull/42) |
| **esploro-group/autoxgb** | Automated `missingness_proxy` feature leakage detection | [#138](https://github.com/esploro-group/autoxgb/pull/138) |
| **Aletheore/Aletheore** | Added Roo Code client support to MCP configuration installer | [#1908](https://github.com/Aletheore/Aletheore/pull/1908) |
| **finwitz/topo** | Laravel `routes/web.php` & `routes/api.php` discovery and route path normalization | [#90](https://github.com/finwitz/topo/pull/90) · [#93](https://github.com/finwitz/topo/pull/93) |
| **esploro-group/carveout** | CLI regression tests verifying README worked policy example & bundled packs | [#78](https://github.com/esploro-group/carveout/pull/78) |

🔍 **Live Contribution Trackers:** [All Merged External PRs](https://github.com/search?q=author%3Aanjalisrgi+is%3Apr+is%3Amerged+-user%3Aanjalisrgi+is%3Apublic&type=pullrequests) · [Live Pending External PRs](https://github.com/search?q=author%3Aanjalisrgi+is%3Apr+is%3Aopen+-user%3Aanjalisrgi+is%3Apublic&type=pullrequests)

## ⚙️ Core Technical Stack

- **Languages & Tooling:** Python (3.10–3.13), JSON Schema, Python `ast`, TOML, REST / FastAPI / Pydantic
- **AI & Agent Reliability:** MCP (Model Context Protocol), OpenAI Strict / Gemini / Claude tool contracts, contract regression testing
- **Testing & CI/CD:** `pytest`, `unittest`, `ruff`, `mypy`, GitHub Actions, `pre-commit`, SARIF 2.1.0, DevSecOps guardrails

## 📫 Connect

- **LinkedIn:** [linkedin.com/in/anjali-gupta-911018333](https://www.linkedin.com/in/anjali-gupta-911018333/)
- **Email:** [er.anjaliguptasrgi@gmail.com](mailto:er.anjaliguptasrgi@gmail.com)
- **Location:** India
