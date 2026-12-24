# Meta Ads by Ryze AI

Find out what your Facebook and Instagram ads cost you and what to do next. Your AI assistant reads your Meta Ads account, or the files you give it, and tells you which ad sets waste money, which ads are worn out, why results dropped, which audiences may overlap and whether a test has a real winner. You get a short answer first, then the numbers behind it. The assistant can also pause ads or change a daily budget, after you approve the exact change.

Ryze AI is independent of Meta. Meta does not make, sponsor or endorse this plugin.

## What you can ask

- "Audit my Meta ads for the last 28 days. One purchase may cost up to 40 dollars."
- "Which Instagram ads are worn out, and which one should I replace first?"
- "My cost per lead went up last week. What happened?"
- "Do any of my ad sets reach the same people? Should I merge them?"
- "Did ad set A really beat ad set B, or is it luck?"

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `meta-ads-audit` | "Audit my Meta ads" | Problems ranked by the money they touch and up to three next steps |
| `meta-ads-creative-fatigue` | "Which ads are fatigued?" | Each ad compared with its own first weeks: tired, watch or healthy |
| `meta-ads-performance-drop` | "Why did my results fall?" | Whether the drop is real, which ad sets explain it and what to check first |
| `meta-ads-audience-overlap` | "Do my ad sets overlap?" | Likely pairs with the evidence, and options to merge, exclude or keep |
| `meta-ads-ab-test` | "Did my test win?" | Winner, no winner yet or not a clean test, and how many results are still needed |

## What you need

- **For live data:** a Ryze AI account with an active plan or trial, and a Meta ad account connected in Ryze AI.
- **For files:** CSV exports from Meta Ads Manager. Each skill names the columns it needs. No account or sign-in at Ryze AI is needed.

Some things are not in the live data: learning status, quality rankings, attribution settings and Meta's own audience overlap figure. The assistant asks you for a screenshot when one of them matters.

## How it connects

The plugin includes one remote server, `https://tools.get-ryze.ai/mcp`, run by Ryze AI. When you first use live data, your AI assistant asks you to sign in to Ryze AI and choose a workspace. You never paste a password or API key into the chat. The assistant then sends requests to the server, and the server reads from the accounts you connected in Ryze AI.

## What the server can do

All Ryze AI plugins share one server, so it has more tools than this plugin needs. Your assistant can see them once you sign in. They work only on platforms you connected.

- **Read:** campaigns, spend and results from Google Ads, Meta Ads, Microsoft Ads, TikTok Ads and LinkedIn Ads; ads in the public Meta Ad Library; Google Analytics 4 and Search Console reports; Google Drive files and sheets; Shopify products, content and order totals; WordPress posts and pages.
- **Change ads:** turn campaigns, ad groups or ad sets, ads and keywords on or off, change budgets and keyword bids, add keywords, create and edit Google search ads, upload images to Google Ads, and apply or dismiss Google Ads recommendations.
- **Spend money:** turning on a campaign or raising a budget spends money on your ad account. The server can also launch, change, pause and resume campaigns that Ryze AI manages for you, which spend your ad budget and carry a Ryze AI fee.
- **Publish and edit content:** publish WordPress drafts and edit live WordPress posts and pages, edit Shopify product descriptions and article texts, edit the search title and description of Shopify products, collections, pages and articles, and submit a sitemap to Search Console.
- **Edit Google Drive files:** create Google Sheets and Docs, and add or replace content in them.
- **Delete:** delete or archive campaigns, ad groups or ad sets, and ads on Meta, TikTok and LinkedIn, remove Google Ads and Microsoft Ads keywords, remove images and texts from Google Ads asset groups, move WordPress posts and pages to the trash, and delete sitemaps and scheduled reports. Some of these cannot be undone.
- **Send and schedule:** create scheduled tasks that Ryze AI runs on its own and emails the result, and send feedback to the Ryze AI team.
- **Change access:** create a one-time link that connects another platform to your workspace.

It has no tools that control a web browser.

## Stay in control

The skills tell the assistant to read first, show you every change with its old and new value, and wait for your yes. That is an instruction, not a technical lock. You can also:

- open the connector settings in your AI app and, where the app allows it, block the tools you do not want or require a confirmation before they run;
- connect only the platforms you need;
- work from files and not sign in at all.

## Privacy and support

The plugin itself has no scripts, no hooks and no tracking, and it stores nothing. With live data, Ryze AI handles your data under its [privacy policy](https://www.get-ryze.ai/privacy) and [terms](https://www.get-ryze.ai/terms-of-use). For help, go to https://help.get-ryze.ai/.

## License

MIT. See the LICENSE file.
