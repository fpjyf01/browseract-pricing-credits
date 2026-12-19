# BrowserAct free trial: how many credits you actually get, what the 7-day paid trial covers, and which plan makes sense after (full pricing checked December 2026)

BrowserAct has a free trial in two layers: the permanent Free plan gives you **200 signup credits, 2 free Agent builds, and 2 simultaneous tasks** at $0, and eligible new users can additionally try a paid plan free for 7 days. That's the short answer. The longer answer matters more, because the free tier was recently cut — early September 2026 the signup allowance read 1,500 credits, and it now reads 200 — so knowing what those 200 credits can and can't do is the difference between a useful trial and a wasted one.

BrowserAct itself is a no-code web scraping and browser automation platform: you describe a task in plain language, an AI agent builds a reusable Bot, and you run it in the cloud or on your own machine.

> **Quick take:** most people should sign up on the Free plan, spend the 2 free Agent Builds testing their real target site, and only then decide. If it works for your site, Basic at **$29/month** (or **$23/month billed yearly**) covers 20,000 credits and 10 concurrent tasks. If you only ever run small jobs, the Free plan may be all you need.
> 👉 [Open the free plan and check your signup credits](https://www.browseract.com/pricing?fpr=li-b77c3d)

## Full plan comparison (official pricing, December 2026)

| Plan | Monthly | Yearly (per month) | Credits | Concurrent tasks & extras | Link |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | — | 200 on signup | 2 tasks, 5 free local browsers, community support | [Start free](https://www.browseract.com/pricing?fpr=li-b77c3d) |
| Basic | $29.00 | $23.00/mo, billed $276/yr | 20,000/mo | 10 tasks, 5 static proxies, 10 local browsers, unlimited MCP servers | [Check Basic pricing](https://www.browseract.com/pricing?fpr=li-b77c3d) |
| Essential | $70.00 | $56.00/mo, billed $672/yr | 50,000/mo | 20 tasks, 25 static proxies, 50 local browsers | [Check Essential pricing](https://www.browseract.com/pricing?fpr=li-b77c3d) |
| Advanced | $120.00 | $96.00/mo, billed $1,152/yr | 100,000/mo | 40 tasks, 50 static proxies, 100 local browsers | [Check Advanced pricing](https://www.browseract.com/pricing?fpr=li-b77c3d) |
| Custom | Contact sales | Contact sales | Custom credit packs | Scalable concurrency, hosted browser infrastructure, API/MCP/workflow integrations | [Talk to sales](https://www.browseract.com/pricing?fpr=li-b77c3d) |

Prices come from the official pricing page as of November–December 2026; confirm the exact amount on the checkout page before you pay. One note on how the tiers differ: the mid and top tiers buy you headroom, not a cheaper unit price. Essential's 50,000 credits at $70 is the same 3-credit workflow step as Basic's 20,000 at $29 — you're paying for more monthly volume and concurrency, and you should only pay for volume you'll actually use.

## What the 200 free credits actually buy you

Is 200 credits enough to judge the product? It depends entirely on which route you take.

**Workflow Bots** cost 3 credits per executed step (that rate dropped from 5 on September 20, 2026). At 3 credits a step, your 200 signup credits cover roughly **66 workflow steps**. That's enough to run a simple two- or three-step template a handful of times, and not much more.

**Agent builds** are where the free plan's real value sits. Building a simple Bot-Agent costs an estimated 300–500 credits; a complex one 800–1,500. You can't afford even one build from 200 credits, which is why the free plan pairs them with **2 free Agent Builds**. Use those two builds on the site you actually care about, not on a demo. BrowserAct's own template library (Amazon, Google Maps, LinkedIn, Reddit, YouTube, each with an estimated credit cost) can show you the mechanics cheaply, but your two builds should go to your real use case.

A third-party hands-on review from September 2026 recorded how this plays out, with the caveat that it ran on the older 1,500-credit allowance and current numbers may differ: a bot built from a plain-language prompt against a book-listing site cost 278 credits to build and about four minutes, then each run cost 21 and 27 credits (the same bot, the same pages, the same output — the cost varies between runs). At today's prices a run that size would be roughly three cents on Basic. The pattern worth taking from it: building is the expensive part, running is cheap, so a free trial that includes two builds is genuinely a trial of the expensive part.

One practical tip from that review: the agent made a silent design decision, hard-coding "the first 20 books" into the bot instead of exposing it as an input parameter. If you want a bot you can reuse, ask for the parameters explicitly in your build prompt.

👉 [Claim your 200 credits and 2 free Agent builds](https://www.browseract.com/pricing?fpr=li-b77c3d)

## The 7-day paid trial: who gets it

The official pricing FAQ states that "eligible new users can also try a paid plan free for 7 days." Two things to know:

- **Eligibility is not defined publicly.** The terms and billing conditions are confirmed at signup, so check them on the registration screen rather than assuming you qualify.
- The pricing page no longer lists separate trial credit amounts per plan. Whatever a trial includes, you'll see it at signup, not on the plan table.

Also worth flagging: the free signup allowance is reported inconsistently across the web. BrowserAct's own llms.txt file says 2,000 credits, and some deal sites still repeat that number. The vendor has confirmed in writing that the pricing page is the authoritative source, and the pricing page says 200. Trust 200 — and check what your account actually shows after you register.

👉 [Check current plan pricing with the 7-day trial](https://www.browseract.com/pricing?fpr=li-b77c3d)

## Costs that bite after the trial

These are the things the plan table doesn't show you:

- **The "free" cloud runtime is temporary.** The 24/7 cloud browser and the built-in dynamic proxy are currently "free for a limited time," per the official pricing page. That means a running cost that is zero today may show up later. If your budget depends on free proxy traffic, factor in that this could change.
- **Proxy traffic is expensive in credits.** On the Local CLI route, one gigabyte of dynamic proxy traffic costs 5,000 credits — a quarter of Basic's entire monthly pool. The local fingerprint browser add-on is 100 credits per browser. Local execution itself carries a $0 runtime fee, and you can connect your own third-party proxy to local browser profiles without spending BrowserAct credits at all, which is the cheapest path if you already have proxy infrastructure.
- **The per-credit math doesn't fully reconcile.** BrowserAct's llms.txt suggests a step costs about $0.0019, but at the Advanced tier's price per credit, a 3-credit step works out closer to $0.0029. The lower figure likely belongs to credit packs that aren't shown on the pricing page. In practice: don't budget from the marketing figure; budget from your plan's price divided by its credits.
- **Metering quirks.** In the same September 2026 review, the account-level balance and the task history list always matched, but the task detail panel showed "Credits used: 0" for a run the history list priced at 21 credits seconds later. If you audit your spending, trust the history list and the balance.

Two policy gaps to know before paying: BrowserAct publishes no public coupon codes (annual billing at 20% off and the free trial are the only advertised savings), and neither the pricing page nor its official documentation contains a published refund policy. Check the cancellation and refund terms shown at checkout before subscribing.

## Who should skip it

Some honest limits, based on verified reviews:

- **Proxy-heavy, large-scale scraping teams.** A quarter of Basic's monthly credits per gigabyte of proxy traffic makes this the wrong tool for bulk data collection behind rotating residential IPs. The same review pointed readers doing this toward proxy-provider solutions instead.
- **People who want a big ready-made store and developer control.** A SaaSPic review (November 2026) scored it 7.0/10 overall, noting it "needs less from you than Apify but offers less control and a smaller library."
- **The numbers are thin but consistent on the complaints.** G2 shows 4.5 from 13 reviews (read November 21, 2026; the vendor's own badge says 4.6). One reviewer, a CEO, called scraping setup for login-required pages cumbersome; another said price is the main drawback. Positive themes in third-party roundups: plain-language extraction of messy pages, no-code onboarding for people who previously used Python or Apify, and stable logged-in sessions that don't cross-contaminate.

## How it stacks against alternatives, for free access

If the free tier is your deciding factor, here's what competitors currently offer (information only):

- **Apify:** free plan includes $5 of usage per month; Starter is $19/month plus pay-as-you-go. Best if you want ready-made scrapers for specific sites.
- **Browse AI:** 50 credits per month free, point-and-click robots with monitoring; Personal is $19/month billed yearly, and paid plans carry a 60-day refund guarantee.
- **Axiom.ai:** Chrome extension that runs on your desktop with no concurrency limit; new accounts get 2 free hours of runtime with no card.
- **Octoparse:** 10 free local tasks; Standard at $83/month billed annually. ParseHub: 5 free public projects; Standard at $189/month.

None of these matches BrowserAct's free tier in one specific way: two free AI Agent builds against your real target site is a more meaningful test than a raw credit drip, if natural-language building is what you're evaluating.

## FAQ

**Is the BrowserAct free trial really free?** Yes. The Free plan is $0/month with 200 signup credits, 2 free Agent builds, 2 simultaneous tasks, 5 free local browsers and community support. The 7-day paid trial for eligible new users is also free, subject to terms confirmed at signup. Whether a credit card is required appears at the registration page; the pricing page doesn't state it either way.

**What happens when credits run out?** Per the official FAQ, the current automation step finishes before execution pauses; proxy connections pause when the balance reaches zero. Add credits or upgrade to continue.

## Which plan to pick

- **Just want to see if it works on your site:** Free plan. Spend the 2 Agent builds on your real target, ignore the templates for now.
- **Running a bot daily or a few times a week:** Basic at $29/month, or $23/month on annual billing ($276/year, saving $72 versus monthly). If you'll use it past three months, annual is the only discount that exists — there are no coupon codes.
- **Multiple sites, higher concurrency, scheduled monitoring across accounts:** Essential at $70/month ($56/month billed yearly) only if Basic's 20,000 credits are demonstrably too few; otherwise stay on Basic.
- **Proxy-heavy bulk scraping at scale:** this is the wrong tool; look at proxy-provider-based approaches instead.

Before you pay, do two things: confirm the refund and cancellation terms at checkout (none are published anywhere), and check the actual credit figure in your account right after registering, because the 200 / 1,500 / 2,000 discrepancy across sources is real and only your account view settles it.

👉 [Open BrowserAct's pricing page and start with the free plan](https://www.browseract.com/pricing?fpr=li-b77c3d)
