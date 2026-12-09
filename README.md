# Marketing Skills (Claude Plugin)

Marketing Skills gives Claude, Cowork, and Claude Code 133 evidence-led marketing skills: a marketing router (`00-router`) plus 132 skills across 20 sections covering market research, customer research, positioning, offers, copywriting, creative strategy, paid ads, shopping feeds, local SEO, marketplaces, WhatsApp, funnels, CRO, sales, retention, referrals, measurement, experimentation, growth, and operations. The skills ask for your own data, label what is observed versus assumed, and do not invent benchmarks or results.

**Published by Vince Servidad ([mktskills.com](https://mktskills.com)). Independent of Anthropic: this is not Anthropic's own marketing plugin, and Anthropic does not endorse or certify it.** The plugin id `mkt-skills` is kept for compatibility.

## Install

In Claude Code 2.1.275 or later:

```text
/plugin install mkt-skills --marketplace vinceservidad/mkt-skills-plugin
```

In Claude and Cowork, add Marketing Skills from the plugin directory once it is listed there.

The `mkt-skills` plugin in the marketplace at mktskills.com is a different package of 31 specialist skills.

## Example prompts

- "Leads are coming in but few buy. Which marketing area should I look at first?" (the router diagnoses and names the owning skill)
- "Review this Meta Ads export and tell me what I can and cannot conclude from it."
- "Draft three positioning statements for my product from the customer notes in this folder."

## What the plugin contains and runs

- `skills/`: 133 text-only skills (Markdown). They run no code, install nothing, and call no tools or connectors of their own.
- `.mcp.json`: one optional remote MCP server, described below.
- No hooks, agents, local processes, bundled credentials, or executables.

## Network use: the optional connector

The only network destination is `https://mktskills.com/mcp`, a remote MCP server run by the publisher over HTTPS. It has no accounts and needs no sign-in.

- **When it is contacted:** only while the connector is on. In Claude Code it starts with the plugin; check its state with `/mcp`. In Claude and Cowork, turn it on in the plugin's Connectors tab. Claude connects to list its tools, and sends your text only when a task calls one of them.
- **What it does:** serves the Marketing Skills methods and reference documents, and runs deterministic calculations and reviews on figures passed to it.
- **Read-only:** every tool is read-only. None changes campaigns, budgets, products, orders or pages.
- **Data it handles:** only the question and figures Claude passes to a tool, such as campaign rows for a review. It uses them to answer that request and does not store them. It reads no file, ad account or store of yours. A file attached in a conversation reaches it only if Claude passes the file's contents to a tool.
- **Logs:** the host, Cloudflare, keeps request logs (time, address and status, not the content sent). They are used only for security and troubleshooting.
- **Privacy policy:** <https://mktskills.com/privacy>. Terms: <https://mktskills.com/terms>.

The skills work without the connector.

## Support and contact

Email <hi@mktskills.com> (support and security reports) or see <https://mktskills.com/support>. Source and releases: <https://github.com/vinceservidad/mkt-skills-plugin>.

## No advertising

The plugin contains no ads, sponsored content, affiliate links, or paid placements.

## Full Skills Repository

For CLI install (`npx skills add vinceservidad/marketingskills`), Cursor, Codex, and Antigravity, see <https://github.com/vinceservidad/marketingskills>.

## License

MIT. See [LICENSE](./LICENSE).
