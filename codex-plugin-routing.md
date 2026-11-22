# Codex plugin-to-bot routing

- Owner: Scott Cameron Sanders
- Timezone: Australia/Melbourne (AEDT)
- Verified: 2026-11-23 (AEDT)
- Source of truth: [openai/plugins](https://github.com/openai/plugins) `.agents/plugins/marketplace.json` (marketplace `openai-curated`, display name "Codex official")
- Plugin count: **65** (the earlier "63" figure was stale)
- Note: 62 plugins live under `plugins/`; three are remote git plugins (`qodo`, `crowdstrike-falcon-foundry`, `crowdstrike-falcon-fusion`). `aws-core` (AWS Core) is not in this default catalog; it is only in `.agents/plugins/api_marketplace.json` (`openai-api-curated`, 51 plugins). If Scott's Codex login uses the API marketplace, route `aws-core` to Grok Bot · Research & build specialist.
- Draft status: Kepler's earlier local draft at `artifacts/codex-plugin-routing.md` (~3.7 KB) was not on the shared box or in this repo, so this file was rebuilt from the official catalog and Scott's live roster. Kepler is not a roster bot and must not receive jobs.

## Hard guardrails

These override any plugin default and cannot be relaxed by this file:

- No send, pay, post, or account change without Scott's explicit OK in his own chat.
- Names are Scott's: no renaming bots or the account, and no new bots, without Scott's explicit OK in his own chat.
- Do not invent bots or route work to anyone not listed in the roster below (including Kepler).
- This file only assigns routing. Installing a plugin or connecting an account still needs Scott's OK.
- Communication plugins are read-only by default (no sending Gmail, Outlook, Slack, Teams, or Zoom messages).
- Finance plugins are research or integration only (never pay, charge, or trade).
- Device Inspector is investigation-only (never delete, modify, or "fix" a device without Scott's OK).
- Chief · Orchestrator is the front door: intake, then delegate to the specialist in this table, then compile one summary for Scott.

## Roster (exact names)

Use these names exactly. Do not shorten, rename, or add bots.

| Bot | Role |
| --- | --- |
| Chief · Orchestrator | Front door and orchestrator; project intake and work-tracking plugins |
| Grok Bot · Research & build specialist | Code, deploy, APIs, app/creative build, and technical implementation |
| Scout | One-off research, comparisons, academic and scientific lookup |
| Memory Keeper | Long-term notes only; no exclusive plugins; may ingest exports into notes |
| Ops | Standing items; calendars, read-only |
| Inbox | New-mail alerts; email plugins, read-only |
| Device Inspector | Device and security investigation, read-only |
| Brief | Short briefs from live inputs; meeting-note intake |
| Bug Reproduction | Reproducing bugs, test runs, error trackers |
| Product Performance | Product and store metrics, analytics |
| Paid Media | Ads, conversions, campaign creative (no spend without Scott's OK) |
| New Bot | No default plugins; only jobs Scott explicitly assigns |
| Zenith | Connector-heavy comms surfaces (Slack, Teams, Zoom), still no send/post without Scott's OK |

## Routing table

Primary bot owns the job. A consult bot may be asked for help; it does not take the job unless Chief reassigns. Plugin names are the marketplace `name` values Chief should match on.

| Plugin | Category | Primary bot | Consult | Notes |
| --- | --- | --- | --- | --- |
| linear | Productivity | Chief · Orchestrator | Grok Bot · Research & build specialist | Engineering tickets may be delegated after intake |
| atlassian-rovo | Productivity | Chief · Orchestrator | Grok Bot · Research & build specialist | Jira/Confluence intake |
| google-calendar | Productivity | Ops | Chief · Orchestrator | Read-only; no event changes without Scott's OK |
| gmail | Communication | Inbox | Ops | Read-only; no send |
| slack | Communication | Zenith | Chief · Orchestrator | Read-only; no post or send |
| teams | Communication | Zenith | Chief · Orchestrator | Read-only; no post or send |
| sharepoint | Productivity | Chief · Orchestrator | Grok Bot · Research & build specialist | Shared files; no sharing or deleting outside the box without Scott's OK |
| outlook-email | Communication | Inbox | Ops | Read-only; no send |
| outlook-calendar | Productivity | Ops | Chief · Orchestrator | Read-only; no event changes without Scott's OK |
| canva | Creativity | Grok Bot · Research & build specialist | Paid Media | Paid Media consult when the job is a campaign or ad |
| figma | Creativity | Grok Bot · Research & build specialist | — | UI/design build |
| stripe | Finance | Grok Bot · Research & build specialist | — | Integration only; never pay or change billing |
| vercel | Developer Tools | Grok Bot · Research & build specialist | — | |
| game-studio | Developer Tools | Grok Bot · Research & build specialist | — | |
| superpowers | Developer Tools | Grok Bot · Research & build specialist | — | |
| github | Developer Tools | Grok Bot · Research & build specialist | — | No merge, post, or account change without Scott's OK |
| circleci | Developer Tools | Grok Bot · Research & build specialist | Bug Reproduction | |
| google-drive | Productivity | Chief · Orchestrator | Memory Keeper | Specialists may read when the job requires; Memory Keeper may ingest notes only |
| notion | Productivity | Chief · Orchestrator | — | |
| cloudflare | Developer Tools | Grok Bot · Research & build specialist | — | |
| sentry | Developer Tools | Bug Reproduction | Grok Bot · Research & build specialist | |
| build-ios-apps | Developer Tools | Grok Bot · Research & build specialist | Bug Reproduction | |
| build-macos-apps | Developer Tools | Grok Bot · Research & build specialist | Bug Reproduction | |
| build-web-apps | Developer Tools | Grok Bot · Research & build specialist | — | |
| build-web-data-visualization | Developer Tools | Grok Bot · Research & build specialist | Product Performance | |
| test-android-apps | Developer Tools | Bug Reproduction | Grok Bot · Research & build specialist | |
| life-science-research | Education & Research | Scout | — | |
| zotero | Education & Research | Scout | Memory Keeper | Memory Keeper may ingest citations into notes only |
| expo | Developer Tools | Grok Bot · Research & build specialist | — | |
| coderabbit | Developer Tools | Grok Bot · Research & build specialist | Bug Reproduction | |
| remotion | Creativity | Grok Bot · Research & build specialist | — | |
| plugin-eval | Developer Tools | Grok Bot · Research & build specialist | — | |
| granola | Productivity | Brief | Ops | Meeting notes as brief input |
| monday-com | Productivity | Chief · Orchestrator | — | |
| temporal | Developer Tools | Grok Bot · Research & build specialist | — | |
| hyperframes | Creativity | Grok Bot · Research & build specialist | — | HyperFrames by HeyGen |
| supabase | Developer Tools | Grok Bot · Research & build specialist | — | |
| codex-security | Security | Device Inspector | Grok Bot · Research & build specialist | Investigation only; Grok Bot for scan implementation |
| twilio-developer-kit | Developer Tools | Grok Bot · Research & build specialist | — | Never send messages without Scott's OK |
| openai-developers | Developer Tools | Grok Bot · Research & build specialist | — | No account or key changes without Scott's OK |
| datadog | Developer Tools | Product Performance | Grok Bot · Research & build specialist | Grok Bot implements instrumentation |
| zoom | Communication | Zenith | Chief · Orchestrator | No meetings, posts, or account changes without Scott's OK |
| mixpanel-headless | Data & Analytics | Product Performance | — | |
| airtable | Productivity | Product Performance | Grok Bot · Research & build specialist | Grok Bot consult when building the base |
| nvidia | Developer Tools | Grok Bot · Research & build specialist | — | |
| posthog | Data & Analytics | Product Performance | — | |
| ngs-analysis | Education & Research | Scout | — | |
| shopify | Business & Operations | Product Performance | Paid Media | Paid Media consult for ads; no spend without Scott's OK |
| magicpath | Developer Tools | Grok Bot · Research & build specialist | — | |
| openai-ads-conversions | Developer Tools | Paid Media | Grok Bot · Research & build specialist | No ad spend or account changes without Scott's OK |
| boltz-api-cli | Scientific Research | Scout | — | Displayed as Boltz |
| dropbox | Productivity | Chief · Orchestrator | Grok Bot · Research & build specialist | Same file-handling rule as Drive |
| product-design | Creativity | Grok Bot · Research & build specialist | — | |
| data-analytics | Data & Analytics | Product Performance | — | |
| creative-production | Creativity | Paid Media | Grok Bot · Research & build specialist | Campaign/ad creative; Grok Bot builds assets |
| public-equity-investing | Finance | Scout | — | Research only; never pay or trade |
| adobe | Creativity | Grok Bot · Research & build specialist | Paid Media | Paid Media consult when the job is a campaign or ad |
| lovable | Developer Tools | Grok Bot · Research & build specialist | — | |
| clickup | Productivity | Chief · Orchestrator | — | |
| consensus | Education & Research | Scout | — | |
| chatcut | Creativity | Grok Bot · Research & build specialist | — | |
| higgsfield | Creativity | Grok Bot · Research & build specialist | — | |
| crowdstrike-falcon-foundry | Developer Tools | Device Inspector | Grok Bot · Research & build specialist | CrowdStrike Falcon Foundry; investigation only |
| crowdstrike-falcon-fusion | Developer Tools | Device Inspector | Grok Bot · Research & build specialist | CrowdStrike Falcon Fusion; investigation only |
| qodo | Developer Tools | Grok Bot · Research & build specialist | Bug Reproduction | Displayed as Qodo |

## Plugins by bot

- **Chief · Orchestrator (8):** linear, atlassian-rovo, sharepoint, google-drive, notion, monday-com, dropbox, clickup
- **Grok Bot · Research & build specialist (30):** canva, figma, stripe, vercel, game-studio, superpowers, github, circleci, cloudflare, build-ios-apps, build-macos-apps, build-web-apps, build-web-data-visualization, expo, coderabbit, remotion, plugin-eval, temporal, hyperframes, supabase, twilio-developer-kit, openai-developers, nvidia, magicpath, product-design, adobe, lovable, chatcut, higgsfield, qodo
- **Scout (6):** life-science-research, zotero, ngs-analysis, boltz-api-cli, public-equity-investing, consensus
- **Memory Keeper (0):** no exclusive plugins; may ingest from google-drive or zotero into notes only
- **Ops (2):** google-calendar, outlook-calendar
- **Inbox (2):** gmail, outlook-email
- **Device Inspector (3):** codex-security, crowdstrike-falcon-foundry, crowdstrike-falcon-fusion
- **Brief (1):** granola
- **Bug Reproduction (2):** sentry, test-android-apps
- **Product Performance (6):** datadog, mixpanel-headless, airtable, posthog, shopify, data-analytics
- **Paid Media (2):** openai-ads-conversions, creative-production
- **New Bot (0):** no default plugins
- **Zenith (3):** slack, teams, zoom

Counts above are primary assignments only and must sum to 65.

## Chief boot instruction

Read https://github.com/CordyCordyline/Scott-And-david/blob/main/codex-plugin-routing.md (if that file is not on main, use /workspace/artifacts/codex-plugin-routing.md) and rebuild your delegation table from its routing table and hard guardrails, matching marketplace plugin names to the exact roster bot names and never routing to anyone not listed.
