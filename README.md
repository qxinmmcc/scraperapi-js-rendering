# ScraperAPI JavaScript Rendering Complete Guide: How Headless Chrome Scraping Works, Real Credit Costs, Concurrency Limits, and Which Plan Actually Fits Your Use Case (With Full Plan Comparison and Discount Codes)

You fire a request at a URL. You get back HTML. You parse it. Five years ago that was the whole job. Now you fire the same request at a React app, a Vue SPA, an Angular dashboard, or an e-commerce site whose product grid only paints after a XHR round-trip — and you get back a skeleton `<div id="root"></div>` with no real content inside. That empty div is why "scraperapi javascript rendering" has quietly become one of the most-searched scraping queries among developers in 2026. People aren't asking whether they need JS rendering. They're asking which tool does it without quietly doubling their bill.

This guide walks through how ScraperAPI handles JavaScript rendering end to end — what `render=true` actually does on the server, what the Rendering Instruction Set lets you orchestrate inside the headless browser, how the credit math stacks (and where it stacks non-linearly), what concurrency you can realistically push, which sites it actually wins on, and which plan ends up being the right fit once you do the real arithmetic. The plan table at the end covers every tier ScraperAPI currently sells — including the new Growth plans rolled out in May 2026 — and each row links out through the affiliate pricing page so you can verify the live numbers yourself.

## Why JavaScript-rendered pages are a different beast

A traditional HTML page is a single document the server hands you. A JavaScript-rendered page is a small application that downloads, executes, makes its own network calls, mutates the DOM, and only then has the data you actually want. From a scraping standpoint the difference isn't subtle — it's the difference between reading a book and watching a movie that hasn't finished filming yet.

The symptoms are predictable. Your scraper returns 200 OK but the body is empty. The selector you copied from DevTools doesn't exist in the response because it's added by a script that hasn't run. A price shows up in the browser but not in the raw HTML because it's hydrated from a backend API call that fires 800 milliseconds after `DOMContentLoaded`. Even pages that look static — a Wikipedia article, a blog post — sometimes lazy-load images or comments and need a moment of rendering before the data is complete.

This is the gap ScraperAPI's JavaScript rendering feature is built to fill. Instead of you spinning up Puppeteer, managing a browser pool, fending off Cloudflare, and rotating proxies yourself, ScraperAPI routes the request through a managed headless Chromium instance, lets the page run, waits for the meaningful content to settle, and returns the final rendered HTML to your script. One parameter turns it on. The hard part — and the part most reviews skim — is figuring out when to use it and what it costs.

## How ScraperAPI JavaScript rendering works under the hood

When you add `render=true` to a request, ScraperAPI doesn't just hand your URL to a vanilla headless Chrome and hope for the best. The request is routed through a Chromium instance on their infrastructure, the page's JavaScript is executed, and the response that comes back to you is the post-execution DOM — what you'd see if you right-clicked "View source" versus "Inspect element" in your own browser, except you get the latter.

There's a deliberate tradeoff baked into the design. By default the renderer does not wait for *everything* on the page to load. Tracking scripts, third-party ads, offscreen images — those are skipped because they slow the request without contributing to the data you're after. The renderer returns as soon as it judges the page to be in a usable state. This keeps latency down and success rates up, but it's also why you sometimes get a response that's missing a widget you expected: that widget was deferred past the renderer's patience threshold.

For those cases ScraperAPI exposes a free companion parameter, `wait_for_selector`, that tells the renderer to hold the page open until a specific CSS or XPath selector appears in the DOM. You can pair it with `render=true` and effectively say "render this page, then wait until `#product-grid` exists, then give me the HTML." Crucially, `wait_for_selector` on its own does nothing — it only fires when rendering is already enabled. This catches people off guard the first time.

The full headless rendering pipeline is available on every plan, including the free tier. That's worth underlining: you can test JavaScript rendering on a real target site with zero upfront cost before you commit to anything. Start there — [👉 claim your 5,000-credit trial and test a real URL](https://www.scraperapi.com/?fp_ref=coupons) — and only upgrade once you've measured what your specific workload actually costs in credits.

## Three ways to invoke `render=true` — and when to use each

ScraperAPI exposes JavaScript rendering through three different request paths, and the right choice depends on how your pipeline is shaped.

The **synchronous API endpoint** is the simplest. You send a GET to `https://api.scraperapi.com` with your API key, the target URL, and `render=true`, and you get the rendered HTML back in the same request. This is what most tutorials demonstrate because it's the path of least resistance for a prototype. A minimal Python call looks like this:

python
import requests

request_url = (
    'https://api.scraperapi.com?'
    'api_key=API_KEY'
    '&render=true'
    '&url=https://example.com/'
)
print(requests.get(request_url).text)


The synchronous path blocks until rendering finishes. For a single page that's fine. For a thousand pages in parallel, you'll want concurrency (more on that below) and you may outgrow synchronous entirely.

The **asynchronous endpoint** (`https://async.scraperapi.com/jobs`) takes a POST with a JSON payload and returns a job ID. You poll the job, retrieve the response when it's done, and move on. This is the right shape when rendering takes long enough that you don't want a single HTTP connection held open — typical for SPAs that need several seconds of network idle before their data is stable. The async path also scales better when you're firing tens of thousands of jobs a day.

The **proxy port mode** is the sneaky-powerful one. Instead of rewriting your code to call ScraperAPI, you point your existing HTTP client at `proxy-server.scraperapi.com:8001` with the username `scraperapi.render=true` and your API key as the password. Every request that flows through the proxy gets JS rendering applied transparently. This is the path that lets you bolt JS rendering onto a codebase that was never designed for it — a requests session, a Scrapy downloader, a curl one-liner — without touching request construction.

The same `render=true` flag works in all three. The difference is purely how the response is delivered, not what gets rendered.

## The Rendering Instruction Set — what you can do inside the browser

This is the feature that separates a JS renderer from a JS renderer. Most scraping APIs will load the page and hand you back HTML. ScraperAPI's **Rendering Instruction Set** lets you script the page itself — click, input, scroll, wait, loop — before the response is captured. You send the instruction set as a JSON-encoded `x-sapi-instruction_set` header alongside `render=true`, and the browser executes your instructions in order.

The supported instruction types cover the cases you'd actually need:

- **`click`** — fire a click on a selector (CSS, XPath, or text match). Useful for "Load more" buttons, expanding collapsed sections, switching tabs.
- **`input`** — type a value into a form field. Combined with `click` on the submit button, this is how you script a search query end-to-end.
- **`scroll`** — scroll the page vertically or horizontally, by pixel count, to the top/bottom, or to a specific selector. This is the workhorse for infinite-scroll feeds.
- **`wait`** — pause for a fixed number of seconds. Crude but sometimes necessary when a site has its own internal animation or debounce.
- **`wait_for_event`** — wait for a browser-level event: `domcontentloaded`, `load`, `navigation`, `networkidle`, or `stabilize`. `networkidle` is the modern choice for SPAs that fire XHRs after mount.
- **`wait_for_selector`** — block until a specific element appears. More reliable than `wait` because it advances the moment the element exists rather than after a fixed delay.
- **`loop`** — repeat a block of instructions N times. No nested loops, but a single level is enough for the classic "scroll to bottom, wait for content to load, repeat" pattern that drives infinite feeds.

The official guidance is to keep instruction sets short — three or four actions. Each extra click and wait adds latency, and the longer the page is held open, the higher the chance of a timeout. A practical example, lifted from ScraperAPI's own docs, scripts a search:

json
[
  {
    "type": "input",
    "selector": { "type": "css", "value": "#searchInput" },
    "value": "cowboy boots"
  },
  {
    "type": "click",
    "selector": {
      "type": "css",
      "value": "#search-form button[type=\"submit\"]"
    }
  },
  {
    "type": "wait_for_selector",
    "selector": { "type": "css", "value": "#content" }
  }
]


This is the kind of capability that turns "I can scrape this page" into "I can drive this page." For an e-commerce site that only loads product cards after you click a category, or a real estate portal that reveals listing details only after a state toggle, the instruction set is the difference between getting the data and getting nothing.

## The credit math — what JS rendering actually costs you

This is the section most reviews compress into a single sentence. It deserves more, because the way ScraperAPI bills for rendering is the single biggest source of unexpected spend.

The base unit is the API credit. The number of credits you have is determined by your plan; the number of credits a request consumes is determined by two things stacked together: the domain you're scraping, and the feature flags you've enabled.

Domain multipliers are applied automatically the moment ScraperAPI detects the target:

| Domain category | Base credits per request | Examples |
|---|---|---|
| Normal websites | 1 | Blogs, news, simple HTML |
| E-commerce | 5 | Amazon, eBay, Walmart |
| SERP (search engines) | 25 | Google, Bing |
| Social media | 30 | LinkedIn |

Anti-bot bypasses (Cloudflare, Cloudflare Turnstile, DataDome, PerimeterX/Human) add 10 credits each — also automatic, also non-optional when the protection is detected.

Feature flags are the part you control. Here's the full table for the parameters that matter for rendering workflows:

| Parameter combination | Extra credits per request |
|---|---|
| `render=true` (alone) | +10 |
| `premium=true` (alone) | +10 |
| `screenshot=true` (alone) | +10 |
| `ultra_premium=true` (alone, paid plans only) | +30 |
| `premium=true` + `render=true` | **+25** (not +20) |
| `ultra_premium=true` + `render=true` | **+75** (not +40) |

That last row is the one to memorize. Premium proxy plus JS rendering *should* cost 20 credits by simple addition. ScraperAPI charges 25. Ultra-premium plus JS rendering *should* cost 40. ScraperAPI charges 75 — nearly double. This is non-linear stacking, and it's the reason a Hobby plan advertised as "100,000 credits" can deliver as few as ~1,300 actual page loads when you're scraping hard targets with ultra-premium proxies and rendering on.

Free parameters — `wait_for_selector`, `country_code`, `session_number`, `device_type`, `output_format`, `keep_headers=true`, `autoparse=true` — add nothing. Use them liberally; they're the cheapest way to tune a request without inflating the bill.

One more wrinkle worth knowing: ScraperAPI's **DataPipeline** product, the no-code scheduled scraping feature, runs on a separate credit schedule where a basic normal request costs 6 credits instead of 1. If you set up a no-code pipeline expecting standard pricing, you'll burn through credits roughly six times faster than you'd predict from the API docs. This is documented, but the documentation is not in the same place as the main pricing page.

## Concurrency and burst limits — what you can actually push

Rendering is slower than a plain fetch, so concurrency matters more here than anywhere else. Each plan caps the number of concurrent threads you can run, and there's a separate burst limit specifically for rendered requests: **10 rendered requests can be started per second by default**, regardless of plan. If a single rendered request takes 25 seconds to complete and you sustain 10 starts per second, you'll have up to 250 rendered requests in flight at any moment. For higher burst capacity, Enterprise customers can negotiate a higher rate via support.

The plan-level concurrency caps are the more common bottleneck:

| Plan | Concurrent threads |
|---|---|
| Free | 5 |
| Hobby | 20 |
| Startup | 50 |
| Business | 100 |
| Scaling | 200 |
| Professional (Growth) | 300 |
| Advanced (Growth) | 500 |
| Enterprise | 200+ (custom) |

For a Hobby user scraping 100,000 credits a month with rendering on, 20 concurrent threads at ~10 second render times means you can chew through roughly 6,000 rendered requests an hour at the theoretical max — well within plan limits for most side projects. For a Startup user who's outgrown the trial, 50 threads is the threshold where you start hitting the burst cap before you hit the thread cap, which is the moment people start considering the asynchronous endpoint instead of synchronous.

## Where JS rendering helps — and where it doesn't

Independent benchmarks (Scrapeway, April 2026) paint a bimodal picture of ScraperAPI's reliability. The short version: it's strong where it's strong and useless where it's not, and rendering doesn't change that map — it just changes the cost per request on the sites that work.

| Target site | Success rate | Avg speed | Cost per 1K (Business plan, with render) |
|---|---|---|---|
| Zillow | 100% | 10.5s | ~$0.59 |
| Etsy | 99% | 4.8s | ~$5.00 |
| Amazon | 98% | 6.5s | ~$2.50 |
| LinkedIn | 95% | 17.8s | ~$15.00 |
| Walmart | 93% | 11.4s | ~$2.50 |
| Indeed | 90% | 15.8s | ~$5.00 |
| StockX | 84% | 3.9s | ~$5.00 |
| Realtor.com | 12% | 11.8s | ~$0.59 |
| Instagram | 0% | — | — |
| Booking.com | 0% | — | — |
| Twitter/X | 0% | — | — |

The pattern is clear: e-commerce, real estate, and SERP scraping are ScraperAPI's home turf. Job boards are workable. Social media is a dead zone — Instagram, Twitter/X, and Booking.com return zero successful responses in independent testing, and no amount of rendering or premium proxy upgrades changes that. LinkedIn works at 95% but at 30 base credits plus 10 for rendering, you're paying 40 credits per profile, which adds up fast at any scale.

A second caveat: ScraperAPI applies a **10-minute forced result cache on difficult targets**. If you're scraping time-sensitive data — pricing that updates hourly, stock levels, live inventory — you may receive a response that's up to 10 minutes stale. For most monitoring use cases that's fine. For arbitrage or real-time pricing comparison, it's a dealbreaker.

## ScraperAPI full plan comparison — Free through Enterprise

The plan lineup below reflects everything currently sold on ScraperAPI's pricing page, including the two **Growth plans introduced in May 2026** for teams that need more than 5 million credits a month without negotiating an Enterprise contract. Each plan includes the full feature set (proxy rotation, JS rendering, structured data endpoints, geotargeting where noted, automatic retries, CAPTCHA handling). The differences are volume, concurrency, geographic reach, and whether pay-as-you-go overflow is available when you exhaust your monthly credits.

| Plan | Monthly price | Annual (per month) | API credits / month | Concurrent threads | Geotargeting | PAYG overflow | Purchase |
|---|---|---|---|---|---|---|---|
| Free | $0 | — | 1,000 | 5 | No | No | [ Start free](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Hobby | $49 | $44.10 | 100,000 | 20 | US & EU only | No | [ Choose Hobby](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Startup | $149 | $134.10 | 1,000,000 | 50 | US & EU only | No | [ Choose Startup](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Business | $299 | $269.10 | 3,000,000 | 100 | Country-level (50+ countries) | No | [ Choose Business](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Scaling | $475 | $427.50 | 5,000,000 | 200 | Country-level | Yes | [ Choose Scaling](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Professional (Growth) | $975 | $877.50 | 10.5M (+250K bonus) | 300 | Country-level | Yes | [ Choose Professional](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Advanced (Growth) | $1,975 | $1,777.50 | 21.5M (+500K bonus) | 500 | Country-level | Yes | [ Choose Advanced](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Enterprise | Custom | Custom | 5M+ | 200+ | Country-level | Yes | [ Contact sales](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

A couple of distinctions worth pulling out:

- **Geotargeting past US/EU requires the Business plan ($299/mo).** If your targets geo-fence content — a Spanish retailer that only shows full inventory to Spanish IPs, a Japanese news site that gates archives by country — Hobby and Startup won't get you there no matter how many credits you buy.
- **Pay-as-you-go overflow only kicks in at Scaling ($475/mo) and above.** Below that, if you burn through your monthly credits mid-cycle, you're simply cut off until the next billing period. The only escape hatch is upgrading mid-month. This is the single biggest reason teams jump from Business to Scaling — not for the extra 2 million credits, but for the safety net.
- **Credits do not roll over.** Whatever you don't use by the end of the billing cycle is gone. There is no banked-credit accumulation.
- **Growth plan bonus credits are time-limited.** The Professional plan's 250K bonus and the Advanced plan's 500K bonus are flagged as limited offers in ScraperAPI's May 2026 release notes — treat them as a promotional sweetener, not a permanent entitlement.

If you want to lock in the affiliate pricing page and verify today's numbers, [👉 open ScraperAPI's pricing page here](https://www.scraperapi.com/pricing/?fp_ref=coupons) before the bonus-credit offer cycles out.

## Practical recommendations by use case

The right plan depends less on your monthly credit number than on the *shape* of your workload. A few patterns:

**Single-site scrape, low volume, occasional rendering.** A startup pulling 50,000 product pages a month from a single e-commerce site, with rendering on maybe 20% of requests, will land around 50,000 × (0.8 × 5 + 0.2 × 15) = 230,000 credits. Hobby's 100K is too small. Startup at 1M with 50 threads gives you headroom for retries and growth without forcing a mid-month upgrade.

**Heavy rendering, mid volume.** A research team scraping JS-heavy SPAs — dashboards, analytics platforms, maps — where every request needs `render=true` and many need `wait_for_selector`, plus occasional premium proxies for the harder targets. At 200,000 requests a month with an average of 20 credits per request, you're at 4M credits. Business ($299, 3M) is too tight. Scaling ($475, 5M) is the natural fit, and PAYG overflow means a spike won't kill your pipeline.

**High-volume SERP + e-commerce mix.** An SEO agency scraping 50K Google SERPs (25 credits each = 1.25M) plus 200K Amazon product pages (5 credits each = 1M) plus 50K rendered Amazon SERPs (10 credits each = 500K) lands at ~2.75M credits. Business works numerically, but the lack of PAYG overflow at that tier is risky if any of those targets ramp up. Scaling is the safer choice.

**Enterprise or near-enterprise.** Once you're past 5M credits a month, the new Growth plans exist precisely so you don't have to talk to sales. Professional ($975, 10.5M + 250K bonus) and Advanced ($1,975, 21.5M + 500K bonus) both include PAYG overflow and 300/500 threads respectively. Beyond Advanced, Enterprise is custom-priced and the right path if you need SLA terms, dedicated infrastructure, or burst-capacity negotiation.

**Just testing the water.** The free tier (1,000 credits/month, 5 concurrent) plus the 7-day trial with 5,000 credits is enough to test your specific target sites with `render=true` and measure real success rates and credit costs before you commit. There is no good reason to skip this step. [👉 Start with the free trial](https://www.scraperapi.com/?fp_ref=coupons) and run your real URLs through it first.

## What real users say — G2, Capterra, Trustpilot

Sentiment across the three main review platforms is consistently positive on ease of setup and support, consistently mixed on pricing transparency.

| Platform | Rating | Reviews |
|---|---|---|
| G2 | 4.4 / 5 | 16 |
| Capterra | 4.6 / 5 | 62 |
| Trustpilot | 4.5 / 5 | 43 |

Capterra sub-ratings: Ease of Use 4.9, Customer Service 4.6, Features 4.5, Value for Money 4.5. The "easy to set up, you can start scraping in minutes" sentiment shows up repeatedly. The negative cluster is dominated by two themes: the credit-multiplier surprise ("breakdown of credit costs can be confusing"), and reliability drops on harder targets ("becomes shaky for heavy-duty jobs"). One Reddit thread documents a user quoted at one price and billed at five times that rate after a domain multiplier was applied without upfront disclosure — an edge case, but a real one. The takeaway: ScraperAPI is well-regarded for what it does well, and the complaints concentrate where the documentation meets the bill.

## Tips to keep credit burn under control

A short list of habits that separate people who are happy with ScraperAPI from people who aren't:

1. **Use the Domain Multiplier tool before you scrape.** ScraperAPI's dashboard has a Domain Multiplier lookup that tells you the credit cost for any URL with any combination of parameters before you run a job. There's also an API endpoint at `https://api.scraperapi.com/account/urlcost` if you'd rather script it. Knowing the cost up front is the single highest-leverage thing you can do.
2. **Test success rates on the free tier first.** If a target returns 0% on the free tier, it'll return 0% on the Advanced plan. Paying more doesn't unlock sites that fail.
3. **Don't enable `render=true` unless you need it.** JS rendering adds 10 credits per request and increases latency and failure rate. If the data you want is in the raw HTML, leave it off.
4. **Don't combine `ultra_premium=true` with `render=true` lightly.** That's the 75-credit combo — the single most expensive request type ScraperAPI sells. Reserve it for the handful of targets where nothing else works.
5. **Set credit expenditure limits.** ScraperAPI supports per-account cost controls that cap daily or monthly spend. Use them. The dashboard also exposes a `sa-credit-cost` response header on every request that tells you exactly how many credits that specific call consumed — log it.
6. **Check the dashboard daily for the first month.** There are no proactive low-credit alerts. You have to look. Build the habit before credits become a budget problem.
7. **Prefer the asynchronous endpoint for sustained render-heavy workloads.** It scales more gracefully than synchronous and won't tie up your client connections during long renders.
8. **Keep instruction sets to 3–4 actions.** Each click, scroll, and wait compounds latency. Long instruction sets are the most common cause of render timeouts.

## Frequently asked questions

**Is JavaScript rendering available on the free plan?** Yes. `render=true` works on every plan including Free. You get 1,000 credits per month on the permanent free tier and 5,000 credits during the 7-day trial — enough to test rendering on a real target before paying anything.

**How much does JS rendering cost in credits?** 10 credits per request when used alone, 25 credits when combined with `premium=true`, 75 credits when combined with `ultra_premium=true`. Domain multipliers stack on top: a rendered Amazon request costs 5 (Amazon) + 10 (render) = 15 credits; a rendered LinkedIn request costs 30 + 10 = 40.

**Does ScraperAPI render every element on the page?** No. Tracking scripts, third-party ads, and offscreen images are skipped by default to keep latency down. If a widget you need is missing from the response, use `wait_for_selector` to hold the page open until that element exists.

**Can I click buttons, fill forms, and scroll with ScraperAPI?** Yes, via the Rendering Instruction Set. Send a JSON-encoded array of instructions in the `x-sapi-instruction_set` header along with `render=true`. Supported actions: `click`, `input`, `scroll`, `wait`, `wait_for_event`, `wait_for_selector`, `loop`.

**What's the burst limit for rendered requests?** 10 rendered requests can be started per second by default, on every plan. Enterprise customers can negotiate a higher burst rate through support.

**Does ScraperAPI cache rendered results?** Yes — there's a 10-minute forced cache on difficult targets. If you're scraping time-sensitive data (live pricing, stock levels), expect up to 10 minutes of staleness on protected sites.

**Can I scrape Instagram, Twitter/X, or Booking.com?** No. Independent benchmarks show 0% success rates on those targets. No plan tier or feature combination changes this.

**Can I scrape sites that require login?** No. ScraperAPI's terms of service explicitly forbid scraping behind login walls, and the API doesn't support form filling for authentication or 2FA. The `session_number` parameter maintains IP persistence across requests but doesn't handle auth.

**Which plans include pay-as-you-go overflow?** Scaling ($475/mo), Professional ($975/mo), Advanced ($1,975/mo), and Enterprise. Below Scaling, exhausted credits mean you're cut off until the next billing cycle.

## Final verdict

ScraperAPI's JavaScript rendering is a genuinely well-engineered feature for a specific kind of user: a developer building a scraping pipeline against well-supported targets (e-commerce, SERPs, real estate, job boards) at moderate-to-high volume. The `render=true` flag works on every plan. The Rendering Instruction Set is more powerful than what most competitors offer at the same price point. The credit-multiplier math is brutal if you don't understand it and entirely manageable if you do.

The two things to know before you sign up are the same two things every long-term ScraperAPI user eventually learns: the credit costs stack non-linearly when you combine premium proxies with rendering (75 credits for ultra-premium + render is the number to remember), and the success rate is sharply site-dependent (excellent on Amazon and Zillow, useless on Instagram and Booking.com). Neither is hidden — both are documented — but both are easy to miss if you skim.

If your targets are in the supported category and you're willing to spend an hour with the Domain Multiplier tool before you commit to a plan, ScraperAPI is one of the more cost-effective managed scraping APIs on the market. Start with the free trial, run your real URLs through it, measure the actual credit cost per successful response, and then pick the tier that fits the math rather than the tier that fits the marketing. [👉 Open ScraperAPI's pricing page](https://www.scraperapi.com/pricing/?fp_ref=coupons) to verify current plan numbers, or [👉 start the free trial directly](https://www.scraperapi.com/?fp_ref=coupons) if you'd rather test before you read another word.
