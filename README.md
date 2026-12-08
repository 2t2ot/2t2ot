# 2t2ot

Security researcher focused on **MCP / AI-agent security**, web application logic, and incomplete-fix analysis.
I hunt vulnerabilities in the tools agents use — MCP servers, connectors, and the trust boundaries between models and the outside world — and I prove every finding with a working PoC and a blocking control before reporting it.

🐛 Bugcrowd: [ashly2003](https://bugcrowd.com/h/ashly2003) · HackerOne: [ashly2003](https://hackerone.com/ashly2003)
📧 Contact: sssmus6@gmail.com

## Published security advisories

| Advisory | Project | Severity | Summary |
|---|---|---|---|
| [GHSA-r3vr-69wr-qp8c](https://github.com/isaacgounton/sqlite-mcp-server/security/advisories/GHSA-r3vr-69wr-qp8c) | sqlite-mcp-server | **High 8.8** | Unauthenticated network access to the HTTP transport in the documented Docker setup, and `read_query` accepts WITH-prefixed writes. Fixed in v1.1.1; re-tested and confirmed. CVE assignment pending. |
| [GHSA-g2gx-9q2c-f477](https://github.com/xyproto/algernon/security/advisories/GHSA-g2gx-9q2c-f477) | Algernon | **Critical 9.4** | Incomplete fix of CVE-2026-68548: backslash-separator sibling (`/\admin\…`) bypasses the `ToLower` prefix gate on Windows — unauthenticated protected-Lua execution / protected-content read. Fix shipped by the maintainer; re-tested clean. CVE assignment pending. |
| [GHSA-5jxc-7cp4-pjfg](https://github.com/intlify/vue-i18n/security/advisories/GHSA-5jxc-7cp4-pjfg) | Vue I18n | Moderate 5.4 | `sanitizeTranslatedHtml` allows XSS in Firefox ESR 115 and older Firefox via `javascript:` URLs in `<object data>` and `data:` URLs in SVG `<use>`. Fixed in 11.4.27. CVE assignment pending. |

## Advisories in coordinated disclosure (reporter credit accepted)

| Advisory | Project | Severity | Summary |
|---|---|---|---|
| [GHSA-j93f-6rqx-x7j7](https://github.com/langchain4j/langchain4j/security/advisories/GHSA-j93f-6rqx-x7j7) | LangChain4j | Moderate 6.5 | Weaviate, Vespa and Couchbase embedding stores silently ignore `EmbeddingSearchRequest.filter()` — cross-tenant read through `search()` on 1.24.1/main. Accepted by the maintainers; publication with the fix release. |
| [GHSA-vg7r-vc6j-j79p](https://github.com/langchain4j/langchain4j/security/advisories/GHSA-vg7r-vc6j-j79p) | LangChain4j | Moderate 6.5 | Azure AI Search store evaluates numeric ordering filters lexically — `clearance > 10` admits clearance 2 and 9. |
| [GHSA-8582-8qjm-5355](https://github.com/MervinPraison/PraisonAI/security/advisories/GHSA-8582-8qjm-5355) | PraisonAI | **Critical 9.6** | MCP/agent security finding (details embargoed until publication). |
| [GHSA-p92q-ff48-3gj3](https://github.com/modelcontextprotocol/python-sdk/security/advisories/GHSA-p92q-ff48-3gj3) | Python MCP SDK | **Critical 9.8** | MCP transport security finding (details embargoed until publication). |
| [GHSA-ff2v-jvrf-3c64](https://github.com/crewAIInc/crewAI/security/advisories/GHSA-ff2v-jvrf-3c64) | CrewAI | **Critical 9.6** | Agent-framework security finding (details embargoed until publication). |

More advisories are in coordinated disclosure and will be listed here as they publish.

## What I work on

- **MCP & agent security** — unauthenticated MCP transports, tool-poisoning, prompt-injection-to-exfiltration chains, sandbox/validator escapes
- **Web app logic** — authorization matrices (IDOR/BAC), race conditions, cache poisoning, SSRF parser differentials
- **Incomplete-fix hunting** — sibling sweeps on patched sinks (original blocked + sibling breaching + positive control)

## Approach

Every report ships with: a reproducible PoC, a blocking control, a duplicate search, and evidence attached up front. Severity is argued from the weakest leg — floors stated honestly, Criticals earned by composition, never inflated.
