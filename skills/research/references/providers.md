# Choose a provider

Use the fallback order in [SKILL.md](../SKILL.md). This reference covers capabilities and constraints.

| Need | Provider or reference | Capabilities and constraints |
| --- | --- | --- |
| Ordinary web lookup, site/date filters, point-in-time search | [Keenable](keenable.md) | First choice while the configured free allowance remains; search plus page Markdown. This is a cost preference, not a quality ranking. |
| News/image verticals or a web coverage gap | [Kagi](kagi.md) | Subscriber search and explicit filters; Quick Answer is synthesis, not primary evidence. |
| Objective plus several related keyword queries | [Parallel](parallel.md) | One objective, repeatable queries, bounded excerpts, domain and freshness controls. Requires working credits. |
| Search with relevant passages or inline Markdown | [Context.dev](extraction.md#contextdev) | Search result content can be requested; `query-fanout` currently has no effect. |
| Search plus scrape, news/images, developer or paper indexes | [Firecrawl](extraction.md#firecrawl) | Combines discovery with extraction. The paper index is distinct from research-category web filtering. |
| Another web index, controlled query expansion, image/video discovery | [Octen](octen.md) | Focused search and explicit broad search; media needs beta entitlement. Installed MCP capabilities lag the HTTP contract. |
| Repository discovery / README inspection | [Gitquarry](github.md) | Repository filters and optional reranking. Exact API usage across repositories belongs to `gh search code`. |
| Reddit opinions, posts, comments or communities | [Reddit MCP](reddit.md) | Search engines can discover URLs; only `reddit-mcp-buddy` inspects Reddit content. |
| Known URLs / local files | [Extraction](extraction.md) | Provider-matched extraction, local parsers, raw readers and document conversion have different purposes. |
| Image/video search or transcripts | [Media](media.md) | Search results, captions and transcribed audio are distinct evidence. |
| Bounded entity discovery | [Entity discovery](entities.md) | FindAll returns entities, not pages; separate from narrative deep research. |
| Existing research run status or results | [Existing runs](deep-research.md#existing-runs) | Retrieve the supplied run; do not create a replacement job. |
| Requested or task-warranted deep research | [Starting deep research](deep-research.md#starting-deep-research) | Choose sustained investigation when the evidence work warrants it; honor scope, speed and spending limits. |

## Capability and access checks

Before the first unfamiliar call, inspect installed `--help` or the mounted MCP schema. Local source checkouts may lag the executable. Authentication presence is not proof of working access. An authenticated search does not prove image/video entitlement, deep-research access or remaining credit.

For high-impact claims, verify independent original sources. Multiple engines can return the same page.
