# 2t2ot

Security researcher focused on **MCP / AI-agent security**, web application logic, and incomplete-fix analysis.
I hunt vulnerabilities in the tools agents use — MCP servers, connectors, and the trust boundaries between models and the outside world — and I prove every finding with a working PoC and a blocking control before reporting it.

🐛 Bugcrowd: [ashly2003](https://bugcrowd.com/h/ashly2003) · HackerOne: [ashly2003](https://hackerone.com/ashly2003)
📧 Contact: sssmus6@gmail.com

## Published security advisories

| Advisory | Project | Severity | Summary |
|---|---|---|---|
| [GHSA-r3vr-69wr-qp8c](https://github.com/isaacgounton/sqlite-mcp-server/security/advisories/GHSA-r3vr-69wr-qp8c) | sqlite-mcp-server | **High 8.8** | Unauthenticated network access to the HTTP transport in the documented Docker setup, and `read_query` accepts WITH-prefixed writes. Fixed in v1.1.1; re-tested and confirmed. CVE assignment pending. |

More advisories are in coordinated disclosure and will be listed here as they publish.

## What I work on

- **MCP & agent security** — unauthenticated MCP transports, tool-poisoning, prompt-injection-to-exfiltration chains, sandbox/validator escapes
- **Web app logic** — authorization matrices (IDOR/BAC), race conditions, cache poisoning, SSRF parser differentials
- **Incomplete-fix hunting** — sibling sweeps on patched sinks (original blocked + sibling breaching + positive control)

## Approach

Every report ships with: a reproducible PoC, a blocking control, a duplicate search, and evidence attached up front. Severity is argued from the weakest leg — floors stated honestly, Criticals earned by composition, never inflated.
