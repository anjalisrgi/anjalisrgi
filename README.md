# Anjali Gupta

**AI Quality Engineering · Python Automation · MCP Reliability**

I build static developer tools and CI/CD guardrails that help engineering teams catch broken AI tool contracts, MCP configuration bugs, and environment leaks before deployment.

[LinkedIn](https://www.linkedin.com/in/anjali-gupta-911018333/) · [Email](mailto:er.anjaliguptasrgi@gmail.com) · India

## Featured Projects

### [toolschema-doctor](https://github.com/anjalisrgi/toolschema-doctor)
Detect breaking changes in AI tool schemas across OpenAI Strict, Gemini, Claude, and MCP before release. Supports JSON Schema linting, cross-provider normalization, static Python `@tool` AST scanning, token-budget auditing, and contract diffing.

### [mcp-doctor](https://github.com/anjalisrgi/mcp-doctor)
Audit MCP client configurations across 8 AI coding tools before launching servers — flagging leaked credentials, unpinned packages, and machine-specific paths, with optional stdio JSON-RPC handshake probes and latency measurement.

### [envguard](https://github.com/anjalisrgi/envguard)
Validate `.env` files, detect potential credential exposure with masked output, check `.env.example` parity, and generate safe templates for local development and CI.

## Selected Open-Source Contributions

- **Streaming XML parsing ([flakyguard #76](https://github.com/karthik1219/flakyguard/pull/76)):** Replaced full-tree XML parsing with `ElementTree.iterparse()` streaming for JUnit and TestNG reports, adding regression fixtures covering 6,000 JUnit cases and 2,500 TestNG methods.
- **ML leakage detection ([autoxgb #138](https://github.com/esploro-group/autoxgb/pull/138)):** Implemented a `missingness_proxy` check that measures whether a feature's binary missingness indicator (`single_column_auc`) can predict a binary target, with unit tests for high, warning-level, and uncorrelated missingness.
- **MCP client & error-handling tests ([Aletheore #1908](https://github.com/Aletheore/Aletheore/pull/1908) · [CONTINUUM #2549](https://github.com/Under-Research-Labs/CONTINUUM/pull/2549)):** Added Roo Code configuration support to Aletheore's MCP installer and expanded error-handling regression tests for CONTINUUM MCP observation.
- **CLI & parser contributions ([carveout #78](https://github.com/esploro-group/carveout/pull/78) · [topo #90](https://github.com/finwitz/topo/pull/90)):** Added executable README policy regression tests in `carveout` and Laravel route discovery (`routes/web.php`, `routes/api.php`) in `topo`.

[View all merged external PRs](https://github.com/search?q=author%3Aanjalisrgi+is%3Apr+is%3Amerged+-user%3Aanjalisrgi+is%3Apublic&type=pullrequests) · [Live pending PRs](https://github.com/search?q=author%3Aanjalisrgi+is%3Apr+is%3Aopen+-user%3Aanjalisrgi+is%3Apublic&type=pullrequests)

## Technical Focus

Python · pytest · JSON Schema · MCP · GitHub Actions · Contract Testing · AI Tooling Reliability · DevSecOps
