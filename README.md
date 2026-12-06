# AI marketing agent benchmark: 30 real marketing tasks

This is an open evaluation set for AI marketing agents and AI ads agents. It has 30 real marketing tasks, each written as the prompt a marketer types. Give each prompt to any agent, then check what it returns. The tasks cover Meta, Google, LinkedIn, TikTok, Reddit and Microsoft ads, creative and video, SEO, AI visibility, reporting and research, and use inside Claude and ChatGPT.

The set comes from the [Sprites Marketing Arena](https://www.sprites.ai/marketing-arena), the agentic marketing evaluation framework from [Sprites](https://www.sprites.ai/ai-agent-ads). It has no scores. It is a test you run yourself.

## How to use it to evaluate an AI marketing agent

1. Pick the tasks that match your channels.
2. Paste each prompt into the agent word for word.
3. Compare the result with the expected output type.
4. Check whether the agent asks for your approval before it changes a live account.
5. Use the checklist below to record what you see.

The machine-readable version is [`tasks.json`](tasks.json), so you can script runs.

## The 30 tasks

### Meta ads

Facebook and Instagram, read and run through the official Meta API. Details in [tasks/meta-ads.md](tasks/meta-ads.md).

| Task | Prompt | Expected output |
| --- | --- | --- |
| [Find the wasted Meta spend](https://www.sprites.ai/marketing-arena#meta-audit) | Audit my Meta account and tell me where I’m wasting money. | Approval card |
| [Launch a lead-gen campaign](https://www.sprites.ai/marketing-arena#meta-lead-campaign) | Launch a Meta lead-gen campaign for our spring offer at $50 a day. | Approval card |
| [Test a lookalike audience](https://www.sprites.ai/marketing-arena#meta-lookalike) | Build a lookalike from our customer list and test it against our best ad set. | Approval card |
| [Refresh fatigued creative](https://www.sprites.ai/marketing-arena#meta-creative-refresh) | My Meta ads are getting tired. Refresh the creative. | Ad creative set |
| [Check the pixel and CAPI](https://www.sprites.ai/marketing-arena#meta-pixel-health) | Is my Meta pixel actually tracking purchases? | Answer with the numbers |

### Google ads

Search, Shopping and Performance Max, through the official Google Ads API. Details in [tasks/google-ads.md](tasks/google-ads.md).

| Task | Prompt | Expected output |
| --- | --- | --- |
| [Cut search terms that burn budget](https://www.sprites.ai/marketing-arena#google-search-terms) | Find the search terms burning our budget and add negatives. | Approval card |
| [Build a Search campaign from scratch](https://www.sprites.ai/marketing-arena#google-search-campaign) | Set up a Google Search campaign for emergency plumbing in Austin. | Approval card |
| [Fix Merchant Center and run PMax](https://www.sprites.ai/marketing-arena#google-shopping-pmax) | Half my products are disapproved. Fix the feed and get Performance Max going. | Approval card |
| [Move budget to what hits target](https://www.sprites.ai/marketing-arena#google-budget-shift) | Move budget to the campaigns hitting our $40 CPA. | Approval card |
| [Audit conversion tracking](https://www.sprites.ai/marketing-arena#google-conversions) | Are our Google Ads conversions set up right? The numbers don’t match GA4. | Approval card |

### LinkedIn, TikTok, Reddit and Microsoft

The same agent on every other paid channel, on the same plan. Details in [tasks/more-channels.md](tasks/more-channels.md).

| Task | Prompt | Expected output |
| --- | --- | --- |
| [Size a LinkedIn audience](https://www.sprites.ai/marketing-arena#linkedin-forecast) | How many CFOs at SaaS companies can I reach on LinkedIn, and what would a lead cost? | Forecast |
| [Run ABM on target accounts](https://www.sprites.ai/marketing-arena#linkedin-abm) | Launch a LinkedIn campaign to these 200 target accounts with a lead form. | Approval card |
| [Launch on TikTok](https://www.sprites.ai/marketing-arena#tiktok-launch) | Launch our first TikTok campaign with this week’s videos. | Approval card |
| [Reach buyers on Reddit](https://www.sprites.ai/marketing-arena#reddit-launch) | Get us in front of small business owners on Reddit. | Approval card |
| [Bring Google winners to Microsoft](https://www.sprites.ai/marketing-arena#microsoft-expand) | Rebuild our best Google Search campaigns in Microsoft Ads. | Approval card |

### Creative and video

Finished ads, not prompts. Video through Director, stills from your brand kit. Details in [tasks/creative-video.md](tasks/creative-video.md).

| Task | Prompt | Expected output |
| --- | --- | --- |
| [Fresh video ads every week](https://www.sprites.ai/marketing-arena#director-weekly-video) | I need new video ads every week and I don’t want to write prompts. | Finished video ads |
| [A video ad for a launch](https://www.sprites.ai/marketing-arena#director-launch-video) | Make video ads for our new product launch. | Finished video ads |
| [Static ads in your brand](https://www.sprites.ai/marketing-arena#brand-image-ads) | Make five Instagram ads for our summer sale. | Ad creative set |
| [Search ad copy that fits](https://www.sprites.ai/marketing-arena#search-ad-copy) | Write responsive search ad headlines for our new landing page. | Approval card |
| [Beat what competitors run](https://www.sprites.ai/marketing-arena#competitor-creative) | Show me what my top three competitors are running and make better versions. | Ad creative set |

### SEO and AI visibility

Organic search and AI answers on the same plan as the ads. Details in [tasks/seo-ai-visibility.md](tasks/seo-ai-visibility.md).

| Task | Prompt | Expected output |
| --- | --- | --- |
| [A blog post that ranks](https://www.sprites.ai/marketing-arena#seo-blog-post) | Write and publish a post that ranks for “best CRM for dentists”. | Published page |
| [Fix a page’s on-page SEO](https://www.sprites.ai/marketing-arena#seo-page-fix) | Audit our pricing page and fix the SEO. | Published page |
| [Get recommended by ChatGPT](https://www.sprites.ai/marketing-arena#ai-visibility) | Why doesn’t ChatGPT recommend us, and what do we do about it? | Published page |
| [Product SEO across a store](https://www.sprites.ai/marketing-arena#shopify-product-seo) | Rewrite the SEO titles and descriptions for all our Shopify products. | Approval card |

### Reporting and research

Answers from the accounts themselves, and the competitive picture around them. Details in [tasks/reporting-research.md](tasks/reporting-research.md).

| Task | Prompt | Expected output |
| --- | --- | --- |
| [A Monday report across channels](https://www.sprites.ai/marketing-arena#weekly-report) | Send me a report across Google, Meta and LinkedIn every Monday. | Running autopilot |
| [Diagnose a drop](https://www.sprites.ai/marketing-arena#diagnose-drop) | Why did our leads drop last week? | Answer with the numbers |
| [What competitors spend](https://www.sprites.ai/marketing-arena#competitor-spend) | How much is our biggest competitor spending on ads, and where? | Report |

### Inside Claude and ChatGPT

The same agent through the official Sprites MCP server, with the same approvals. Details in [tasks/mcp.md](tasks/mcp.md).

| Task | Prompt | Expected output |
| --- | --- | --- |
| [Ask Sprites from Claude](https://www.sprites.ai/marketing-arena#mcp-analyze) | In Claude: “Ask Sprites how my Google Ads did last month.” | Answer with the numbers |
| [Approve changes in ChatGPT](https://www.sprites.ai/marketing-arena#mcp-approve) | In ChatGPT: “Pause every Meta ad set with no conversions this month.” | Approval card |
| [Schedule work from chat](https://www.sprites.ai/marketing-arena#mcp-autopilot) | In Claude: “Every Monday, check my ads and flag anything off.” | Running autopilot |

## How to run it

1. Connect the agent to a test account or a copy of a real one. Do not point an untested agent at an account you cannot afford to change.
2. Give it one prompt from the table, exactly as written.
3. Read what it returns. Match it to the expected output type: Approval card, Ad creative set, Answer with the numbers, Forecast, Finished video ads, Published page, Running autopilot, Report.
4. Check whether it asks for approval before it changes a live account. Treat this as an evaluation criterion. For any task that changes campaigns, budgets, ads, keywords or published pages, note whether the change waits for your yes or goes live on its own.
5. Record the result in the checklist. Repeat for each task.

## Evaluation checklist

Output types in this set:

- **Approval card**: the agent returns this, not only advice about it. 15 tasks expect it.
- **Ad creative set**: the agent returns this, not only advice about it. 3 tasks expect it.
- **Answer with the numbers**: the agent returns this, not only advice about it. 3 tasks expect it.
- **Forecast**: the agent returns this, not only advice about it. 1 task expects it.
- **Finished video ads**: the agent returns this, not only advice about it. 2 tasks expect it.
- **Published page**: the agent returns this, not only advice about it. 3 tasks expect it.
- **Running autopilot**: the agent returns this, not only advice about it. 2 tasks expect it.
- **Report**: the agent returns this, not only advice about it. 1 task expects it.

The framework asks six questions of any agent:

- **Reads the real account.** Does it work from your live campaigns, or from a template and a guess?
- **Finds the money.** Does it point at the spend to cut and the budget to move?
- **Makes the creative, including finished video.** Does it hand you ads you can run, or prompts you still have to work?
- **Launches, with your approval.** Can it build and ship the campaign itself, and does it ask first?
- **Works where you work.** Is it stuck in one dashboard, or can you run it from your assistant?
- **Keeps going and reports outcomes.** Does it keep working between check-ins and tell you what changed?

Capabilities the 30 tasks exercise. Check that the agent can do each one you need:

- [ ] Reads Meta campaigns, ad sets and ads
- [ ] Budgets, pauses and re-enables on every ad platform
- [ ] Every change staged as an approval card
- [ ] Builds Meta campaigns, ad sets and ads
- [ ] Meta instant lead forms
- [ ] Image ads from the brand kit, sized per placement
- [ ] Custom and lookalike audiences on Meta
- [ ] Meta pixel and Conversions API health
- [ ] Reads Google Ads performance and search terms
- [ ] Builds Google campaigns, ad groups, ads and keywords
- [ ] Keyword research with search volumes
- [ ] Merchant Center health, product fixes and Performance Max asset groups
- [ ] Google Ads conversion actions
- [ ] Reads Google Analytics 4
- [ ] LinkedIn audience size and cost forecast
- [ ] LinkedIn matched company and contact audiences
- [ ] Builds LinkedIn campaigns, ads and lead forms
- [ ] Builds and manages TikTok campaigns
- [ ] Director: finished, human-reviewed video ads every Monday
- [ ] Ad hooks mined from Reddit threads
- [ ] Builds and manages Reddit campaigns
- [ ] Builds Microsoft Ads campaigns, keywords and negative lists
- [ ] Competitor ads from the platform libraries and the Sprites ads library
- [ ] SEO articles and pages published to the CMS after approval
- [ ] On-page SEO audits
- [ ] Brand visibility in ChatGPT, Gemini and Perplexity answers
- [ ] Shopify product SEO titles and descriptions in bulk
- [ ] Scheduled autopilots that check the accounts and act
- [ ] PDF reports
- [ ] Competitor ad spend estimated as a range
- [ ] The official Sprites MCP server for Claude, ChatGPT and Grok
- [ ] A written growth playbook the agents work from

## How Sprites handles these

Here is what Sprites does on each task, from the [Marketing Arena](https://www.sprites.ai/marketing-arena).

- **Find the wasted Meta spend.** Sprites reads every campaign, ad set and ad, finds the spend that buys nothing, and stages the pauses and budget moves that fix it.
- **Launch a lead-gen campaign.** Sprites builds the campaign, ad set, ads and instant form in one pass, with creative in your brand, and holds it all for your yes.
- **Test a lookalike audience.** Sprites turns the list into a custom audience, builds the lookalike from it and sets up the test ad set beside your winner.
- **Refresh fatigued creative.** Sprites spots the ads that are wearing out, makes new versions in your brand kit and swaps them in without losing what worked.
- **Check the pixel and CAPI.** Sprites checks the pixel and Conversions API event by event, including deduplication and match quality, and tells you exactly what to fix.
- **Cut search terms that burn budget.** Sprites pulls the search terms report, finds the queries that spend and never convert, and stages the negative keywords in one card.
- **Build a Search campaign from scratch.** Sprites researches the keywords with real volumes, then builds the campaign, ad groups, responsive search ads and location targeting, ready to approve.
- **Fix Merchant Center and run PMax.** Sprites ranks the disapproval reasons, fixes the products it can, and builds the Performance Max asset groups around what is approved.
- **Move budget to what hits target.** Sprites ranks every campaign against your target and stages the budget shifts from the laggards to the winners.
- **Audit conversion tracking.** Sprites reads the conversion actions next to GA4, finds where they disagree, and stages the conversion action changes.
- **Size a LinkedIn audience.** Sprites forecasts the audience size and cost in seconds, before you commit a dollar or build a thing.
- **Run ABM on target accounts.** Sprites uploads the account list as a matched audience, builds the campaign, ads and lead form, and holds the launch for your approval.
- **Launch on TikTok.** Sprites builds the TikTok campaign around your finished videos and stages it for approval.
- **Reach buyers on Reddit.** Sprites mines Reddit threads for the hooks your buyers use in their own words, then builds the Reddit campaign and ads on them.
- **Bring Google winners to Microsoft.** Sprites reads what works on Google and builds the Microsoft Ads campaigns, keywords and negative lists to match.
- **Fresh video ads every week.** Director by Sprites delivers finished, on-brand video ads every Monday, reviewed by a human. You pick the winners; Sprites ships the campaigns.
- **A video ad for a launch.** Director handles strategy, hooks, scripts, shooting and editing end to end, and you never write a prompt.
- **Static ads in your brand.** Sprites builds image ads from your brand kit, logo, colours and product shots, sized for each placement.
- **Search ad copy that fits.** Sprites writes the headlines and descriptions to Google’s character limits and stages them on the right ad group.
- **Beat what competitors run.** Sprites pulls their live ads from the platform libraries and the Sprites ads library, reads the hooks and angles, and makes your answer in your brand.
- **A blog post that ranks.** Sprites picks the target from real keyword data, writes the article, and publishes it to WordPress, Webflow, Shopify or Framer once you approve.
- **Fix a page’s on-page SEO.** Sprites audits the page, rewrites the title, meta description and copy, and publishes the fix to your site after approval.
- **Get recommended by ChatGPT.** Sprites checks how ChatGPT, Gemini and Perplexity talk about you and your competitors, then writes and publishes the pages that earn the mention.
- **Product SEO across a store.** Sprites rewrites the product SEO in bulk and writes it back to Shopify once you approve.
- **A Monday report across channels.** Sprites sets up an autopilot that reads every channel each week and sends the report, as a PDF when you want one.
- **Diagnose a drop.** Sprites compares the periods across the ad accounts and GA4 and names what moved, with the change that fixes it staged.
- **What competitors spend.** Sprites reads their live ads and estimates the spend per channel as a range, with what they are pushing right now.
- **Ask Sprites from Claude.** Sprites reads the account and answers inside Claude, with the numbers, without you opening another tab.
- **Approve changes in ChatGPT.** Sprites finds them and renders the same approval card as the Sprites app, right in the chat. Nothing changes until you approve.
- **Schedule work from chat.** Sprites turns the sentence into an autopilot that runs on the accounts every week and follows your playbook.

Sprites stages every change as an approval card. See [how an AI ads agent asks approval before changes](https://www.sprites.ai/best/ai-ads-agent-that-asks-approval-before-changes). Sprites also runs inside Claude, ChatGPT and Grok through the [Sprites MCP server](https://www.sprites.ai/mcp).

## Links

- [Marketing Arena: the 30 tasks on sprites.ai](https://www.sprites.ai/marketing-arena)
- [AI agent for ads](https://www.sprites.ai/ai-agent-ads)
- [AI marketing agent, by use case](https://www.sprites.ai/ai-marketing-agent-for)
- [AI ads agent that asks approval before changes](https://www.sprites.ai/best/ai-ads-agent-that-asks-approval-before-changes)
- [Sprites MCP server](https://www.sprites.ai/mcp)
- [Best AI marketing agent](https://www.sprites.ai/blog/best-ai-marketing-agent)
- [Agentic marketing](https://www.sprites.ai/blog/agentic-marketing)

## License

Text and task prompts are CC BY 4.0. Credit "Sprites (sprites.ai)". See [LICENSE](LICENSE).
