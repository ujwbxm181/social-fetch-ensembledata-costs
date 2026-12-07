# Social Fetch vs EnsembleData: which one is cheaper at 75,000 requests a month, what happens to unused credits, and what you change when you migrate (plan tables and real cost math)

EnsembleData sells a daily unit allowance starting at $100 a month for 1,500 units. Social Fetch sells credits that don't expire, starting at a $14 one-time pack, with standard lookups around $1.64 per 1,000 on its current rate card. The billing model matters more than either per-call number.

If your pipeline runs the same TikTok or Instagram job every day and you can fill a daily quota, EnsembleData's subscription math works, but only from a certain plan up. If your volume spikes, spreads across platforms, or touches LinkedIn and Facebook, prepaid credits usually come out cheaper because a quiet Tuesday doesn't cost you anything.

> **Quick verdict**
> - **Daily quota you can fill, one or two platforms, 5,000+ units a day used up:** EnsembleData Bronze at $200 a month works out to about $1.33 per 1,000 one-unit calls.
> - **Bursty volume, several platforms, or LinkedIn and Facebook in the same key:** Social Fetch credits at $1.64 per 1,000 standard lookups, unreduced by quiet days.
> - **Just checking whether either API returns the fields you need:** both have free tiers. Social Fetch gives 100 credits with no card; EnsembleData gives 50 units a day.
>
> 👉 [Check Social Fetch's current packs and plan prices](https://socialfetch.dev/r/cash20)

## The plans, with the date each price was checked

Social Fetch's own comparison page, last verified 21 November 2026, quotes "from $1.64 per 1,000" and no individual tiers. The tier numbers below come from its pricing page as transcribed by third parties on 6–8 November 2026 and from its own blog post dated 14 November 2026. Prices may have moved since; the structure has not.

| Social Fetch | Credits | Price | Billing | Seats | Get it |
| --- | --- | --- | --- | --- | --- |
| Starter pack | 1,000 | $14 ($14.00 per 1,000) | One-time, never expires | n/a | [See pack prices](https://socialfetch.dev/r/cash20) |
| Growth pack | 25,000 | $59 ($2.36 per 1,000) | One-time, never expires | n/a | [See pack prices](https://socialfetch.dev/r/cash20) |
| Scale pack | 230,000 | $379 ($1.65 per 1,000) | One-time, never expires | n/a | [See pack prices](https://socialfetch.dev/r/cash20) |
| Starter plan | 18,000/month | $29/month ($1.61 per 1,000) | Monthly, annual 10% off | 1 | [See plan prices](https://socialfetch.dev/r/cash20) |
| Growth plan | 50,000/month | $79/month ($1.58 per 1,000) | Monthly, annual 10% off | 5 | [See plan prices](https://socialfetch.dev/r/cash20) |
| Scale plan | 150,000/month | $225/month ($1.50 per 1,000) | Monthly, annual 10% off | 25 | [See plan prices](https://socialfetch.dev/r/cash20) |

Two things in that table get misread. First, "Scale" names two different products: the $379 entry is a one-time 230,000-credit pack, the $225 entry is a monthly plan with 150,000 credits. The 7 November transcription of the pricing page listed only the $29 Starter monthly plan and the packs, which is why some comparisons show $379 as the top tier. If you need the monthly Growth or Scale plan, confirm it on the page before you budget for it.

Second, credits expire differently by purchase type. Pack credits never expire. Monthly plan credits reset each period. Annual plans carry unused credits forward up to one month's allowance, and cost 10% less than paying monthly.

EnsembleData's page is simpler and shorter. Every price below is from its own pricing page, retrieved 9–13 November 2026.

| EnsembleData | Units per day | Price per month | Reset |
| --- | --- | --- | --- |
| Free trial | 50 | $0 | 00:00 UTC daily |
| Wood | 1,500 | $100 | 00:00 UTC daily |
| Bronze | 5,000 | $200 | 00:00 UTC daily |
| Silver | 11,000 | $400 | 00:00 UTC daily |
| Gold | 25,000 | $800 | 00:00 UTC daily |
| Platinum | 50,000 | $1,400 | 00:00 UTC daily |
| Diamond | custom | quote | 00:00 UTC daily |

The page lists no yearly billing and no refund policy. Payment runs through Stripe by card or bank transfer. Units are not a flat currency: a TikTok user info call costs 1 unit, Instagram user info costs 3, Instagram detailed info costs 10, a TikTok follower list costs 2 per 100 accounts.

## What a month actually costs

Take 75,000 lookups spread over a month, a common size for a mid-stage product.

Social Fetch bills roughly $124 one-time at $1.64 per 1,000, and whatever you don't use stays on the balance for next month. EnsembleData Bronze gives 5,000 units a day, 150,000 on paper, and charges $200 whether you use 75,000 or 5,000. That's $2.67 per 1,000 at your real volume, about $76 a month more than the prepaid route for the same work, and the extra 75,000 units you paid for are gone at midnight UTC every night.

Now the case where EnsembleData flips ahead. Its published prices work out to these effective rates if you fill every day of the month:

| Plan | Units per month at full use | Effective rate per 1,000 one-unit calls |
| --- | --- | --- |
| Wood ($100) | 45,000 | $2.22 |
| Bronze ($200) | 150,000 | $1.33 |
| Silver ($400) | 330,000 | $1.21 |
| Gold ($800) | 750,000 | $1.07 |
| Platinum ($1,400) | 1,500,000 | $0.93 |

Bronze and up undercut Social Fetch's $1.64 standard rate. Wood does not. The catch sits in the words "at full use": run at 50% of your daily allowance and every rate in that column doubles. A TikTok profile on Wood costs $2.22 per 1,000 when the quota is full and $7.41 per 1,000 at 30% utilization, which is roughly what a project tracking 400 creators a day on a 1,500-unit plan looks like.

Heavy endpoints widen the gap in both directions. A thousand detailed Instagram profiles cost 10,000 units on EnsembleData, two full days of Bronze. The same thousand on Social Fetch cost 1,000 credits if the call prices at 1 credit, or 5 credits each for LinkedIn profile URLs and 3 for Meta Ad Library searches, so read the per-endpoint credit cost rather than assuming one credit per call.

The burst scenario is the one that decides most purchases. You need 20,000 TikTok profiles in a single day, then nothing for three weeks. EnsembleData needs Gold at $800 a month because Bronze's 5,000-a-day ceiling fails the rest of the requests, and 6,000 requests in one day is a hard stop on a 5,000-unit plan. Social Fetch has no daily cap and no subscription floor: one 25,000-credit pack at $59 covers the 20,000 with 5,000 left over for next time.

Reverse it and the numbers reverse too. Run 20,000 profiles every day, 600,000 a month, and EnsembleData Gold at $800 is cheaper than buying 600,000 Social Fetch credits at $1.50–$1.65 per 1,000, which lands around $900–$990 a month. Sustained heavy daily volume is the only situation where the subscription model is genuinely the low-cost option.

👉 [Price a one-off pack for your own burst](https://socialfetch.dev/r/cash20)

## Daily reset versus credits that never expire

EnsembleData resets units at 00:00 UTC. Nothing rolls over. Spend the day's budget and the API returns error 495, "All daily units used", until the next reset. A backfill that needs three days of quota compressed into one afternoon is not possible on any plan below the size of your peak day.

Social Fetch has no daily cap. Credits sit on your balance until spent. Packs never expire, monthly plans reset each period, annual plans carry unused credits forward up to one month's allowance.

The trap both share: an answer of "this account doesn't exist" still costs money. Social Fetch returns HTTP 200 for not_found, private and restricted lookups and deducts the credit, because the request completed. EnsembleData's docs show a nonexistent username returning null for 1 unit and an empty hashtag returning zero posts for 1 unit. Neither charges for its own internal failures; Social Fetch also skips validation errors, `lookup_failed` and 503s. If you're sweeping a list of 50,000 handles scraped from a third party, expect 10–30% dead entries and budget the credits for them.

## Coverage and what comes back in the response

EnsembleData covers 8 platforms (TikTok, Instagram, YouTube, Threads, Reddit, Twitch, X, Snapchat) across 57 endpoints, with TikTok the deepest at around 20 operations. No LinkedIn. No Facebook.

Social Fetch's comparison page, verified 21 November 2026, states 87 platforms and 1,112 operations, including LinkedIn, the Facebook Ad Library, Spotify, transcripts and a web fetch endpoint. Three weeks earlier, third parties transcribing its homepage recorded 26 platforms and 278 endpoints, and two other vendors counted roughly 25. The most likely explanation is a change in what gets counted (web utilities, ad libraries, per-platform sub-operations), but since all four figures trace back to the same company within a month, treat endpoint totals as marketing numbers and confirm your specific endpoints in the docs.

The response shape is the difference that costs you engineering time. Social Fetch returns the same `{ data, meta }` envelope on every endpoint, with `meta.creditsCharged` showing what the call cost and `meta.requestId` giving support the reference you already have, plus a found or not-found status per response. EnsembleData returns platform-native JSON: TikTok's `aweme_info` structure, Meta's field names on Instagram. If your pipeline normalizes across networks, that mapping is yours to build and maintain.

Social Fetch also runs a hosted MCP server, an official TypeScript SDK, a playground, scheduled monitors with signed webhooks, and web fetch in markdown or HTML on the same key. EnsembleData publishes none of those on its homepage. On latency, no independent benchmark covers either vendor; the only third-party figure available is LurkAPI's 90-day average of about 3.2 seconds for Social Fetch, which is a competitor measuring a rival.

## Migrating: four things you change

1. **Base URL.** Every EnsembleData call has an equivalent. `/tt/user/info` becomes `GET /v1/tiktok/profiles/{handle}`; `/reddit/keyword/search` becomes `GET /v1/reddit/search`. Work through your endpoint list one at a time rather than rewriting the client in a single pass.
2. **Authentication.** Social Fetch reads the key from an `x-api-key` header, not a `token` query parameter. This is the change people forget, and it fails loudly on the first call.
3. **Response parsing.** Read fields from `data` instead of each platform's own JSON. Anything that parsed `aweme_info` directly needs a mapping layer.
4. **Parallel run.** Both APIs stay live for a week. Use the 100 free credits on Social Fetch to replay your last 100 production calls and diff the fields before you cancel the EnsembleData plan. If you save a card before your first purchase you get 250 more credits, so the comparison isn't limited to 100 calls.

👉 [Start with the 100 free credits and run both side by side](https://socialfetch.dev/r/cash20)

## When EnsembleData is the better buy, and who should skip both

EnsembleData is the right purchase in one shape: a fixed daily job, on TikTok or Instagram, large enough to fill Bronze or better, with no LinkedIn or Facebook in scope. At that shape you get $1.33 per 1,000 or less, no rate limits per its docs, and a bill you can predict to the dollar. The daily reset is a feature there, because you were going to spend the quota anyway.

Skip both if you need a few hundred profiles once. Social Fetch's $14 pack covers that and the credits keep. EnsembleData's cheapest paid plan is $100 a month with nothing to show for it after 30 days, and its 50 units a day trial (about 16 Instagram profiles, or 5 detailed ones) is sized for checking field coverage, not for running a job.

Skip EnsembleData specifically if your product needs LinkedIn people or company search, the Facebook Ad Library, or one schema across networks. Eight platforms without LinkedIn and Facebook rules it out before price comes into it.

## Before you order

Two things worth confirming on the page, because both change the effective rate.

**Does the credit type you're buying expire?** Packs don't, monthly plans reset each period, annual plans roll over up to one month. If your volume is uneven, buy the pack.

**How many of your lookups will come back empty?** Not-found and private results return a completed response on Social Fetch and still cost a credit; EnsembleData charges a unit for a null user too. Neither charges for its own internal errors, so the number to estimate is dead handles, not failed requests.

If you land on the prepaid side, buy the smallest pack that covers a normal month and let the leftovers carry. 👉 [See the current Social Fetch packs and free credit offer](https://socialfetch.dev/r/cash20)
