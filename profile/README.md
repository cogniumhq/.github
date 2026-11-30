# Cognium Labs

**Cognium Autonomous Loop for software modernization.**
Every change checked against your approved spec.

Cognium Autonomous Loop is in early access: [join the waitlist at cognium.net](https://cognium.net/#waitlist). The open-source checking engine runs today.

[![cognium.net](https://img.shields.io/badge/Cognium_Labs_Inc-cognium.net-0a0a0b?labelColor=6ee7b7&color=111111)](https://cognium.net)

---

## Run the checking engine now

### [cognium](https://github.com/cogniumhq/cognium-mcp): the open-source checking engine behind Cognium Autonomous Loop

[![npm](https://img.shields.io/npm/v/cognium.svg?label=cognium)](https://www.npmjs.com/package/cognium)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/cogniumhq/cognium-mcp/blob/main/LICENSE)

One command-line tool, built in [cognium-mcp](https://github.com/cogniumhq/cognium-mcp) beside the MCP server. Its core library, [circle-ir](https://github.com/cogniumhq/cognium-dev), lives in cognium-dev.

What it checks today:

- **Security findings** from deterministic, cross-file taint analysis (SAST): SQL injection, XSS, command injection, path traversal, SSRF and more
- **Quality passes and metrics**: null dereference, resource leaks, dead code, complexity, coupling, cohesion
- **SARIF 2.1.0 output** for GitHub and GitLab code scanning

```bash
npm install -g cognium
cognium scan ./src
```

Sample output (`cognium` 5.0.0, `--category security`, paths shortened):

```text
src/UserController.java
  [!!!] sql_injection (Critical) [CWE-89]
      Line 9: sql_injection vulnerability: tainted data flows from line 6 to line 9
      User input is used in SQL query without sanitization
      → Fix: Use PreparedStatement with parameterized queries instead of string concatenation
  [!] missing-x-frame-options (Medium) [CWE-1021]
      Line 1: HTTP handler does not set X-Frame-Options — vulnerable to clickjacking
```

**Limits**

- 8 languages: Java, JavaScript/TypeScript, Python, Go, Rust, Bash, HTML, and C# in preview.
- It is static analysis. It reads source code and does not run it, so it cannot see runtime configuration, deployed infrastructure, or flaws in business logic and authorization that leave no source-to-sink path.
- Dependencies are checked only against an OSV snapshot you download (`cognium deps snapshot`, the one command that uses the network); every other command runs offline.
- The base commands are MIT. Optional AI commands (`secrets`, `quality`, `generate-spec` and others) come from a separate module under the PolyForm Noncommercial licence: `npm install -g cognium circle-ir-ai`.

Figures, each with its engine version, configuration and run: [sast-benchmarks](https://github.com/cogniumhq/sast-benchmarks). They are product mode: the published engine on the whole benchmark, with nothing given in advance.

## Use it from your coding agent

```bash
npx -y @cognium/mcp-server
```

[cognium-mcp](https://github.com/cogniumhq/cognium-mcp) holds the MCP server for the checking engine and the cognium-dev plugin for Claude Code and Cursor:

- Claude Code: `/plugin marketplace add cogniumhq/cognium-mcp`, then `/plugin install cognium-dev@cognium`
- Cursor: import `https://github.com/cogniumhq/cognium-mcp` as a team marketplace

## Write the spec

### [specifica](https://github.com/cogniumhq/specifica): the open spec format

[![npm](https://img.shields.io/npm/v/@specifica/format.svg?label=@specifica/format)](https://www.npmjs.com/package/@specifica/format)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/cogniumhq/specifica/blob/main/LICENSE)

A `.specifica/` directory convention for writing software specs as markdown in any Git repo: `spec.md` (what), `design.md` (how), `tasks.md` (work). Tool-agnostic, and useful without any tool. See [specifica.org](https://specifica.org).

## Benchmarks we publish

| Repo | What it is |
|---|---|
| [sast-benchmarks](https://github.com/cogniumhq/sast-benchmarks) | SAST results for the checking engine, CodeQL, Semgrep and others: one dataset revision, one scorer, raw artifacts included |
| [a11y-benchmark](https://github.com/cogniumhq/a11y-benchmark) | Accessibility fixture corpus: pages with known WCAG 2.2 outcomes, for measuring scanner recall and false positives |
| [a11y-benchmark-results](https://github.com/cogniumhq/a11y-benchmark-results) | Reproducible, product-neutral result bundles for a11y-benchmark |

## Also from Cognium Labs

| Repo | What it is |
|---|---|
| [skillsregistry](https://github.com/cogniumhq/skillsregistry) | SkillsRegistry: find MCP servers and agent skills by what they do, with scan-coverage signals. Apache-2.0 SDK and self-hosted node; catalog at [skillsregistry.net](https://skillsregistry.net) |

## Contributing

Each repository has its own `CONTRIBUTING.md`. External contributions are
welcome and no CLA form is required — open an issue before starting
non-trivial work.

Found a vulnerability? **Do not open a public issue.** Report it privately to
[security@cognium.net](mailto:security@cognium.net); see the security policy in
the affected repository.

## Links

- [cognium.net](https://cognium.net) — Cognium Autonomous Loop
- [cognium.dev](https://cognium.dev) — docs for the open-source tools
- [specifica.org](https://specifica.org) — the open spec format
- [skillsregistry.net](https://skillsregistry.net) — catalog and product docs
- [hello@cognium.net](mailto:hello@cognium.net)

---

*Humans decide. Cognium Autonomous Loop modernizes.*

*[Cognium Labs Inc](https://cognium.net) · 2026*
