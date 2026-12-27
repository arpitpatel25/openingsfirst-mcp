# OpeningsFirst MCP: job search from company career pages, for Claude, ChatGPT and any MCP client

[![Listed on MCP Collection](https://mcpcollection.com/badge/openingsfirst.svg)](https://mcpcollection.com/server/openingsfirst)

OpeningsFirst is a remote MCP server for job search in the United States, India and remote. It reads 150,000+
employers' own career sites (Workday, Greenhouse, Lever, SuccessFactors and 70+ other hiring systems) all day, from
US startups and large employers to Indian companies, so your AI sees jobs the day they're posted, often before they
reach LinkedIn, Indeed or Naukri. Recruiter and job-board reposts
are left out; every job links to the employer's page to apply.

- Server URL: `https://openingsfirst.com/mcp` (streamable HTTP, OAuth sign-in)
- Works in: Claude (claude.ai, Claude Desktop, Claude Code), ChatGPT (developer mode / apps), Codex, Cursor, or your own agent
- Free to try: one full application per account (from your résumé it shows your 3 best matching jobs; you pick one, and it tailors your résumé, prepares the company's form for you to check and submit, and writes the email to someone there). Then a 3-month membership: $29 every 3 months in the US and elsewhere, renewing until you cancel; ₹599 in India, paid once (nothing renews). Fair use: 60 calls a minute, 300 searches and 1,000 full job views a day, 25 jobs per answer. Pricing: https://openingsfirst.com/pricing

## What your AI can do with it
- Find new jobs for a role and place, from company career pages, with the posting date
- Show a company's open jobs and its official careers page
- Role market data: skills asked, years of experience, pay bands where stated, top hiring employers
- US visa sponsors by job and city, from public Department of Labor filings
- Remember your search (résumé, target roles, places), tailor your résumé to a job, prepare an application
- Find who to email about a job (the AI drafts it; you send it)
- Save a search and check it every day ("what's new for me?")

## Find jobs with Claude Code
Claude Code can run your job search from the terminal once it has a live source of jobs. No scraper to build:
1. Install the plugin: `/plugin install openingsfirst --marketplace arpitpatel25/openingsfirst-mcp`
   (or only the server: `claude mcp add --transport http openingsfirst https://openingsfirst.com/mcp`)
2. Type `/mcp`, pick openingsfirst, choose Authenticate and sign in.
3. `/openingsfirst:setup` with your résumé, roles and places.
4. `/openingsfirst:daily-hunt` for the new jobs that fit you, `/openingsfirst:tailor` for a résumé made for one of them,
   `/openingsfirst:email` for who to write to. You check and submit each application yourself.

To have it every morning, use `/openingsfirst:routine`, or a scheduled task in Claude: https://openingsfirst.com/guides/how-to-get-job-alerts-in-claude

## Claude plugin (connector + 20 job-search skills + 9 commands)
The `openingsfirst/` folder is a Claude plugin: the connector plus skills for finding jobs, tailoring your résumé,
applying, emailing the right person, follow-ups and interview prep.
- **Claude Code:** `/plugin install openingsfirst --marketplace arpitpatel25/openingsfirst-mcp`
- **Skills only (Claude Code, Cursor and other agents):** `npx skills add arpitpatel25/openingsfirst-mcp`, then connect the server as below
- **claude.ai / Claude Desktop:** Customize → Plugins → add marketplace `arpitpatel25/openingsfirst-mcp` → install OpeningsFirst

## How to connect a job board to Claude, ChatGPT or Claude Code
Pasting a job board's web address into a chat doesn't connect it; the AI needs an MCP server. This is one for jobs from
employers' own career pages: no API key and no coding, you sign in once.

**Claude (claude.ai / Desktop):** Customize → Connectors → Add → Add custom connector → `https://openingsfirst.com/mcp`
**Claude Code:** `claude mcp add --transport http openingsfirst https://openingsfirst.com/mcp`
**Codex:** add to `~/.codex/config.toml`:
```toml
[mcp_servers.openingsfirst]
url = "https://openingsfirst.com/mcp"
```
**Cursor:** `.cursor/mcp.json` → `{"mcpServers": {"openingsfirst": {"url": "https://openingsfirst.com/mcp"}}}`
**ChatGPT:** open https://chatgpt.com/plugins/plugin_asdk_app_6b055425a03c8191a068143cce9364a6 (or search "OpeningsFirst" in the ChatGPT apps directory) → Connect

Full steps with screenshots: https://openingsfirst.com/connect

## Get told when a company posts a new job
Say "watch Stripe" (any company). New jobs on that company's own careers site are kept for you, with one short daily
message on the days something is waiting. For a role instead of a company, set up email alerts by role, level and city:
new matches arrive at 8 am and 6 pm. Career pages are read every day, big employers every 3 hours.

## Try asking
- "Director of product jobs in New York posted this week"
- "Which companies are hiring backend engineers in Bengaluru right now?"
- "Data analyst jobs in Austin at companies that sponsor H-1B visas"
- "Tailor my résumé for this job and tell me who to email"

## Links
- Website: https://openingsfirst.com · How it works: https://openingsfirst.com/how-it-works
- For AI tools: https://openingsfirst.com/llms.txt · https://openingsfirst.com/ai-info
- Listed in the official MCP Registry: https://registry.modelcontextprotocol.io/v0/servers?search=com.openingsfirst/jobs

## Weekly job lists (free to read)
Jobs read from employers' own career pages, refreshed weekly in [lists/](lists/README.md):
- [US new grad and entry-level jobs at employers that file for H-1B visas](lists/us-new-grad-jobs-h1b-employers.md) (F-1 OPT, STEM OPT)
- [US internships and co-ops at employers that file for H-1B visas](lists/us-internships-h1b-employers.md)
- [US employers that file for H-1B visas and are hiring this week](lists/us-h1b-employers-hiring-this-week.md)
- [Fresher and entry-level jobs in India this week](lists/india-fresher-jobs.md)

## Guides (comparisons and how-tos)
- Best AI job search agents (ChatGPT, Claude and dedicated tools compared): https://openingsfirst.com/guides/best-ai-job-search-agents
- Best AI job search tools in the US: https://openingsfirst.com/guides/best-ai-job-search-tools-us · in India: https://openingsfirst.com/guides/best-ai-job-search-tools-india
- Best AI job search tools for executives: https://openingsfirst.com/guides/best-ai-job-search-tools-for-executives
- Best MCP servers for job search: https://openingsfirst.com/guides/best-mcp-servers-for-job-search
- Compared with other tools: [Dice](https://openingsfirst.com/guides/dice-alternatives) · [Jobright](https://openingsfirst.com/guides/jobright-alternatives) · [Simplify](https://openingsfirst.com/guides/simplify-alternatives) · [AIApply](https://openingsfirst.com/guides/aiapply-alternatives) · [JobCopilot](https://openingsfirst.com/guides/jobcopilot-alternatives) · [LazyApply](https://openingsfirst.com/guides/lazyapply-alternatives) · [Teal](https://openingsfirst.com/guides/teal-alternatives) · [Tsenta](https://openingsfirst.com/guides/tsenta-alternatives) · [ZipRecruiter](https://openingsfirst.com/guides/ziprecruiter-alternatives) · [Indeed and LinkedIn](https://openingsfirst.com/guides/alternatives-to-indeed-and-linkedin)
- ChatGPT job search plugin (apps) explained: https://openingsfirst.com/guides/chatgpt-job-search-plugin
- Automate your job search with ChatGPT or Claude: https://openingsfirst.com/guides/automate-your-job-search-with-chatgpt-or-claude
- Job search connector for Claude, step by step: https://openingsfirst.com/guides/claude-job-search-connectors
- Job alerts inside ChatGPT: https://openingsfirst.com/guides/how-to-get-job-alerts-in-chatgpt
- Tools that monitor company career pages: https://openingsfirst.com/guides/best-tools-to-monitor-company-career-pages
- AI agents that find new jobs every day: https://openingsfirst.com/guides/ai-agent-that-finds-new-jobs-every-day
- Using a ChatGPT Dot for a job search: https://openingsfirst.com/guides/chatgpt-dot-for-job-search
- Job alerts straight from company career pages: https://openingsfirst.com/guides/job-alerts-from-company-career-pages
- Job alert services for executives in the US: https://openingsfirst.com/guides/best-job-alert-services-for-executives-us · senior roles in India: https://openingsfirst.com/guides/best-job-alerts-for-senior-roles-india
- Find jobs that sponsor H-1B visas: https://openingsfirst.com/guides/find-jobs-that-sponsor-h1b-visas · sponsors by role: https://openingsfirst.com/visa-sponsors

## Listed on
- Glama: https://glama.ai/mcp/connectors/com.openingsfirst/jobs
- MCP Collection: https://mcpcollection.com/server/openingsfirst
- mcpservers.org: https://mcpservers.org/servers/openingsfirst-com-connect
- mcpHQ: https://mcphq.org/servers/openingsfirst/
- TensorBlock: https://tensorblock.co/mcp/servers/github-arpitpatel25-openingsfirst-mcp-1d0cb947
- skills.sh: https://skills.sh/arpitpatel25/openingsfirst-mcp
- awesome-mcp-list: https://github.com/MobinX/awesome-mcp-list
- awesome-mcp-servers: https://github.com/DhanushNehru/awesome-mcp-servers

This repository holds documentation only; the server is hosted. Issues and questions are welcome here.
