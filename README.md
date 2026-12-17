# Windsor.ai for Paid Media plugin for Cursor

Create, change and report on ad campaigns in Google Ads, Meta Ads (Facebook and Instagram), TikTok Ads, LinkedIn Ads, Microsoft Ads (Bing), Amazon Ads and ChatGPT Ads from Cursor through [Windsor.ai](https://windsor.ai). The plugin connects only your ad accounts. Its skills, commands and agents cover paid media work: reporting, pacing, wasted spend, search terms and campaign changes.

For analytics, CRM, e-commerce and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/windsor-ai-cursor-plugin). The main plugin's server also reads and changes these seven ad platforms. Install one or the other: with both, the agent sees two copies of the same tools.

> The skills, commands and agents come from the [Claude Code version](https://github.com/windsor-ai/claude-windsor-paid-media-plugin) of this plugin, adapted for Cursor.

## What This Plugin Does

- **Report across ad platforms:** spend, impressions, clicks, CTR, conversions, CPA, ROAS and ACoS by account, campaign, ad set or ad group, ad, keyword and search term
- **Compare channels:** this period against the previous one, per platform and account, with each currency kept separate
- **Check pacing:** month-to-date spend against budget for every account, client or brand
- **Find wasted spend:** spend with no conversions, cost per conversion more than twice the account average, and non-converting search terms
- **Make changes:**
  - Google Ads: create Search, Display and Performance Max campaigns, ad groups, asset groups and responsive search ads; edit responsive search ads, keywords, negative keywords, budgets, bidding strategies, target CPA and ROAS, locations, languages, ad schedules and tracking templates; manage Customer Match lists, ad assets and conversion actions; upload image assets
  - Meta Ads: create campaigns, ad sets, image and video ads, lead forms, and website or lookalike audiences; duplicate ad sets; edit targeting, bids, ad copy and creative; set budgets and spend caps; boost posts; archive or delete
  - TikTok Ads: create campaigns, ad groups and ads from existing videos or TikTok posts; edit ad group targeting and bids and ad text, call to action, landing page and creative; set budgets
  - LinkedIn Ads: set campaign and campaign group budgets, schedules and targeting; create ads from existing posts
  - Microsoft Ads: create ad groups and responsive search ads; add or remove negative keywords; set daily budgets
  - Amazon Ads (Sponsored Products): set daily budgets, keyword and product target bids and placement adjustments; add keywords and negative keywords; pause or archive keywords and targets
  - ChatGPT Ads: set campaign spend limits
  - Every platform: pause or enable campaigns, and ad groups or ad sets where the platform supports it

Changes to budgets, bids, targets, targeting and ad schedules, and changes that turn on spend, come back from Windsor.ai as a preview that you approve before anything runs. New campaigns, ad sets, ad groups and ads on Google Ads, Meta Ads, TikTok Ads and Microsoft Ads are created paused, and new LinkedIn Ads creatives as drafts. Three exceptions: a new Google Ads asset group serves as soon as its campaign is enabled, a new Google Ads ad asset (sitelink, callout and so on) has no paused state, and new Amazon Ads keywords start enabled. The current write actions per platform are listed in the [Windsor.ai documentation](https://windsor.ai/documentation/mcp/write-actions/).

## Installation

Install **Windsor.ai for Paid Media** from the Cursor Marketplace, or add this repository as a plugin source in Cursor.

## Setup

1. Open Cursor Settings > Tools & MCP, find `windsor-paid-media` and click Connect.
2. Sign in with your Windsor.ai account in the browser window that opens (a free account works; sign-up happens in the same flow).
3. In chat, ask the agent to "get started" or run `/campaign-report`.

Never paste API keys or passwords into chat: ad accounts are connected through the link the plugin gives you.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/campaign-report` | Campaign performance for the last 30 days across every connected ad account |
| `/compare-channels` | Spend, conversions, cost per conversion and ROAS by platform, this period against the previous one |
| `/pacing` | Month-to-date spend against budget for every account, client or brand |
| `/wasted-spend` | Non-converting spend across all ad platforms, fixed after you approve |
| `/search-terms` | Google Ads search terms that spend without converting, added as negative keywords after you approve |
| `/optimization-review` | Review of every connected ad account ending in numbered proposals; it never applies changes and can run unattended |

## Skills

Cursor loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/paid-media-get-started` | Sign in, connect or reconnect ad accounts, first report |
| `/paid-media-insights` | Reports, rankings, comparisons and trends across ad platforms |
| `/paid-media-optimize` | Find and fix wasted ad spend, with approval |
| `/paid-media-manage` | Confirmed changes on any connected ad account |
| `/google-ads`, `/facebook-ads`, `/tiktok-ads`, `/linkedin-ads`, `/microsoft-ads`, `/amazon-ads`, `/chatgpt-ads` | Platform-specific fields, write actions and units |

## Agents

- **Paid Media Analyst** handles multi-step work for one business or client: diagnosing a drop in conversions or a rise in CPA, finding which campaigns drive results, and weekly reviews with recommended changes. It proposes changes; you confirm them in the main conversation.
- **Portfolio Analyst** runs the same review across many accounts at once (every client of an agency, or every brand or market of one business) and returns one row per entity with flags and proposed changes. Read-only: it never calls write tools.

## Supported Platforms

Google Ads · Meta Ads (Facebook and Instagram) · TikTok Ads · LinkedIn Ads · Microsoft Ads (Bing) · Amazon Ads (Sponsored Products, Sponsored Brands, Sponsored Display; changes on Sponsored Products only) · ChatGPT Ads

## Examples

```
> Compare CPA and ROAS across Meta Ads, Google Ads and TikTok Ads for last month

> Which Meta ad sets spent money in the last 14 days without a conversion? Pause them

> Show Google Ads search terms with spend and no conversions, and add the ones I approve as negatives

> Which of my clients will overspend this month?

> What is the ACoS of each Sponsored Products campaign over the last 30 days, using the 7-day sales window?

> Move 20% of the budget from my worst LinkedIn campaign to my best one

> Lower the Amazon bids on keywords with an ACoS above 40% over the last 30 days

> How did my ChatGPT Ads campaigns do last week by country?
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** open Cursor Settings > Tools & MCP, find `windsor-paid-media`, and reconnect.
- **A platform shows no accounts:** connect the account in Windsor.ai at [onboard.windsor.ai](https://onboard.windsor.ai), or ask the agent to "connect my Google Ads account" for a setup link.
- **A change is refused because write actions are off:** turn them on at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **A field is rejected:** field names differ by platform. Ask the agent to check them with `get_fields`.
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Cursor sends requests to Windsor.ai's paid media MCP server at `mcp.windsor.ai/paid_media/`, which reads data from, and makes approved changes on, the ad accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by the platforms it connects to.

## Links

- [Windsor.ai](https://windsor.ai)
- [Windsor.ai for Paid Media connector in the Claude directory](https://claude.ai/directory/windsor-ai-for-paid-media)
- [Write actions documentation](https://windsor.ai/documentation/mcp/write-actions/)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT
