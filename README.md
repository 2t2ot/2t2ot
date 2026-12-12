# sableproof

Security researcher focused on **MCP / AI-agent security**, web application logic, and incomplete-fix analysis.
I hunt vulnerabilities in the tools agents use — MCP servers, connectors, and the trust boundaries between models and the outside world — and I prove every finding with a working PoC and a blocking control before reporting it.

🐛 Bugcrowd: [ashly2003](https://bugcrowd.com/h/ashly2003) · HackerOne: [ashly2003](https://hackerone.com/ashly2003)
📧 Contact: sssmus6@gmail.com

## Published security advisories

Only advisories that are **published** on GitHub with sableproof credited are listed here. Findings still in coordinated disclosure are added only after publication.

| Advisory | Project | Severity | Summary |
|---|---|---|---|
| [GHSA-g2gx-9q2c-f477](https://github.com/xyproto/algernon/security/advisories/GHSA-g2gx-9q2c-f477) | Algernon | **Critical 9.4** | Incomplete fix of CVE-2026-68548: backslash-separator sibling (`/\admin\…`) bypasses the `ToLower` prefix gate on Windows — unauthenticated protected-Lua execution / protected-content read. Fix shipped by the maintainer; re-tested clean. CVE assignment pending. |
| [GHSA-r3vr-69wr-qp8c](https://github.com/isaacgounton/sqlite-mcp-server/security/advisories/GHSA-r3vr-69wr-qp8c) | sqlite-mcp-server | **High 8.8** | Unauthenticated network access to the HTTP transport in the documented Docker setup, and `read_query` accepts WITH-prefixed writes. Fixed in v1.1.1; re-tested and confirmed. CVE assignment pending. |
| [GHSA-2cq4-33pv-6x8m](https://github.com/langchain4j/langchain4j/security/advisories/GHSA-2cq4-33pv-6x8m) | LangChain4j | **High 7.6** | Injection through metadata filter values in the Azure AI Search and Azure Cosmos DB NoSQL embedding stores on older release lines. Patched in the 1.11.15-beta19, 1.19.8-beta29 and 1.21.0-beta31 lines. CVE assignment pending. |
| [GHSA-vg7r-vc6j-j79p](https://github.com/langchain4j/langchain4j/security/advisories/GHSA-vg7r-vc6j-j79p) | LangChain4j | Medium 6.8 | Azure AI Search embedding store compares numbers in metadata filters as text. Patched in 1.19.8-beta29 and 1.25.0-beta35. CVE assignment pending. |
| [GHSA-j93f-6rqx-x7j7](https://github.com/langchain4j/langchain4j/security/advisories/GHSA-j93f-6rqx-x7j7) | LangChain4j | Medium 6.5 | Weaviate, Vespa and Couchbase embedding stores ignore the metadata filter in `search()`. Patched in 1.19.8-beta29 and 1.25.0-beta35. CVE assignment pending. |
| [GHSA-5qw9-qxg4-j436](https://github.com/pinepaper/mcp-server/security/advisories/GHSA-5qw9-qxg4-j436) | pinepaper mcp-server | Medium 6.1 | Server-side request forgery via unpinned browser capture proxy bypass and IPv6 transition address forms. CVE assignment pending. |
| [GHSA-5jxc-7cp4-pjfg](https://github.com/intlify/vue-i18n/security/advisories/GHSA-5jxc-7cp4-pjfg) | Vue I18n | Moderate 5.4 | `sanitizeTranslatedHtml` allows XSS in Firefox ESR 115 and older Firefox via `javascript:` URLs in `<object data>` and `data:` URLs in SVG `<use>`. Fixed in 11.4.27. CVE assignment pending. |

## What I work on

- **MCP & agent security** — unauthenticated MCP transports, tool-poisoning, prompt-injection-to-exfiltration chains, sandbox/validator escapes
- **Web app logic** — authorization matrices (IDOR/BAC), race conditions, cache poisoning, SSRF parser differentials
- **Incomplete-fix hunting** — sibling sweeps on patched sinks (original blocked + sibling breaching + positive control)

## Approach

Every report ships with: a reproducible PoC, a blocking control, a duplicate search, and evidence attached up front. Severity is argued from the weakest leg — floors stated honestly, Criticals earned by composition, never inflated.
