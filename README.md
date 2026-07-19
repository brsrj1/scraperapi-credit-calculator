# The Complete Guide to ScraperAPI Credits: How Do Credits Work? How Many Credits Do You Need? Which Plan Fits Your Workload? (With Credit Multiplier Table and Plan Comparison)

If you've ever stared at a ScraperAPI dashboard watching your credit balance tumble faster than your actual request count, you already know the single most important thing about this service: a "credit" is not the same as a "request." The headline numbers on the pricing page — 100,000 credits, 1,000,000 credits, 5,000,000 credits — are real, but they only tell you the size of your monthly bucket. What you actually get out of that bucket depends on a multiplier system that most reviews barely explain.

This guide is built around one question that everyone searching for **ScraperAPI credits** is really asking: *how much scraping will I actually get for my money?* We'll walk through how credits are consumed, where they vanish fastest, how to estimate usage before you commit, and which of the current plans fits different workloads — with the full multiplier table and a complete plan lineup so you can do the math yourself.

---

## What ScraperAPI Credits Actually Are

ScraperAPI is a web scraping API that handles the unglamorous infrastructure work — proxy rotation across 40 million+ IPs in 50+ countries, headless browser rendering, CAPTCHA and anti-bot bypass, automatic retries — so you can send a single API call and get back clean HTML or parsed JSON. Every time you make a request through that API, you consume **API credits**. The number of credits you have available each month is defined by the plan you're subscribed to; the number of credits each request *costs* is defined by what you're scraping and which features you switch on.

The base rate is straightforward: a standard, unprotected page costs **1 credit**. That's the number ScraperAPI leads with on its pricing page, and for a lot of plain HTML targets — blogs, news sites, simple directories — it really is one credit per request. The moment your target gets harder, the math changes. Amazon costs 5 credits. Google and Bing cost 25. LinkedIn costs 30. Add JavaScript rendering, premium proxies, or anti-bot bypass, and the number climbs again — sometimes by a lot.

One genuinely fair detail worth flagging up front: ScraperAPI only bills you for **successful requests** (HTTP `200` and `404` responses). Failed scrapes don't burn your credits, so you're not paying for the service's own failures — only for data it actually delivered. The trade-off is that `404` responses *do* count as billable, and requests you cancel before the 70-second processing window also consume credits.

---

## The Credit Multiplier Table — The Part Everyone Misses

This is the section to bookmark. Before you toggle a single parameter, two things determine your cost: the **domain category** you're scraping, and the **feature flags** you enable. Both stack, and the stacking isn't always linear.

**Domain-based pricing (applied automatically):**

| Domain Category | Base Credits per Request | Examples |
| --- | --- | --- |
| Normal websites | 1 | Blogs, news sites, simple HTML |
| E-commerce | 5 | Amazon, eBay, Walmart |
| SERP (search engines) | 25 | Google, Bing (all subdomains) |
| Social media | 30 | LinkedIn |

**Anti-bot bypass (auto-detected, added on top):**

| Protection | Extra Credits |
| --- | --- |
| Cloudflare Bypass | +10 |
| Cloudflare Turnstile Bypass | +10 |
| Datadome Bypass | +10 |
| PerimeterX / Human Bypass | +10 |

**Parameter-based pricing (only when you explicitly enable them):**

| Parameter | Extra Credits | Notes |
| --- | --- | --- |
| `premium=true` | +10 | All plans |
| `render=true` (JS rendering) | +10 | All plans |
| `screenshot=true` | +10 | All plans |
| `ultra_premium=true` | +30 | Paid plans only |
| `premium=true` + `render=true` | **25 total** | Not +20 — combined cost is higher |
| `ultra_premium=true` + `render=true` | **75 total** | Not +40 — nearly double the sum |

That last row is the kicker. Combining `ultra_premium` with `render` doesn't add 30 + 10 = 40 credits; it costs 75. This non-linear stacking is documented but not prominent, and it's the single biggest reason users report credits vanishing faster than expected. The parameters that cost *zero* extra credits — `wait_for_selector`, `country_code`, `session_number`, `device_type`, `output_format`, `keep_headers`, `autoparse` — are worth memorizing; they let you customize requests without inflating cost.

Before you commit to a plan, run your real target URLs through ScraperAPI's **Domain Multiplier** tool in the dashboard, or hit the cost endpoint directly:


https://api.scraperapi.com/account/urlcost?api_key=API_KEY&url=https://www.wikipedia.org/&render=true


Every response also returns a `sa-credit-cost` header showing exactly what each request cost. There's no excuse for being surprised by your bill.

👉 [Estimate your real credit usage with the Domain Multiplier tool — start a free trial here](https://www.scraperapi.com/?fp_ref=coupons)

---

## ScraperAPI Plans and Pricing — Full Comparison Table

Here's the complete current lineup, pulled from the official pricing page, including the two new Growth-tier plans (Professional and Advanced) introduced to give high-volume teams a smoother path to scale without talking to sales. Every plan includes JS rendering, premium proxies, JSON auto-parsing, rotating proxy pools, custom headers, CAPTCHA/anti-bot bypass, custom sessions, automatic retries, unlimited bandwidth, and a 99.9% uptime guarantee — the difference between tiers is volume, concurrency, geotargeting scope, and pay-as-you-go overflow.

| Plan | Monthly Price | Annual Price (10% off) | API Credits / Month | Concurrent Threads | Geotargeting | Pay-As-You-Go | Purchase |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Free Trial** | $0 (7 days) | — | 5,000 (one-time) | 5 | No | No |  [Start free trial — no card needed](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Free Plan** | $0 | — | 1,000 / month | 5 | No | No |  [Sign up for the free plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only | No |  [Get the Hobby plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only | No |  [Get the Startup plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global (50+ countries) | No |  [Get the Business plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Scaling** *(Most Popular)* | $475/mo | $427.50/mo | 5,000,000 | 200 | Global | Yes |  [Get the Scaling plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Professional** *(Growth)* | $975/mo | $877.50/mo | 10,500,000 (+250K bonus, limited offer) | 300 | Global | Yes |  [Get the Professional plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Advanced** *(Growth)* | $1,975/mo | $1,777.50/mo | 21,500,000 (+500K bonus, limited offer) | 500 | Global | Yes |  [Get the Advanced plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22,000,000+ | 500+ | Global | Yes |  [Contact sales for Enterprise pricing](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

A few things worth flagging from this table that aren't obvious at a glance:

- **Geotargeting is gated by tier.** Hobby and Startup are limited to US & EU proxies only. Country-level targeting anywhere else in the world requires at least the Business plan.
- **Pay-As-You-Go overflow is only available from Scaling upward.** On Hobby, Startup, and Business, running out of credits mid-cycle means either upgrading to the next tier or waiting until renewal — there's no PAYG buffer.
- **Credits don't roll over.** Whatever you don't use resets at renewal, so size your plan to your actual monthly volume rather than overbuying "just in case."
- **Unlimited analytics history** kicks in starting at Business; Hobby and Startup are capped at 30 days of dashboard history.
- **The two new Growth plans** (Professional and Advanced) ship with limited-time bonus credit bundles (250K and 500K respectively) and are designed so teams needing more than 5M credits can upgrade instantly from the dashboard without a sales call.

👉 [Compare plans and lock in 10% off with annual billing](https://www.scraperapi.com/pricing/?fp_ref=coupons)

---

## Real Cost per Request — Running the Math

Headline pricing is meaningless without accounting for multipliers. The table below shows the **effective cost per 1,000 successful requests** at four common tiers, across five real-world scraping scenarios.

| Plan | Standard page (1 credit) | JS render (+10) | E-commerce / Amazon (5) | SERP / Google (25) | Ultra-premium + JS (75) |
| --- | --- | --- | --- | --- | --- |
| Hobby ($49) | $0.49 | $4.90 | $2.45 | $12.25 | $36.75 |
| Startup ($149) | $0.15 | $1.49 | $0.75 | $3.73 | $11.18 |
| Business ($299) | $0.10 | $1.00 | $0.50 | $2.49 | $7.48 |
| Scaling ($475) | $0.10 | $0.95 | $0.48 | $2.38 | $7.13 |

Read those numbers carefully, because they reframe the entire "which plan should I pick" question. A Hobby plan advertised as 100,000 credits delivers roughly **6,600 successful scrapes** on Amazon with rendering enabled (15 credits each), and only about **1,333 scrapes** on a hard ultra-premium target with rendering (75 credits each). The same 100,000 credits stretch to a full 100,000 scrapes on plain HTML. The gap between the sticker price and the real cost-per-scrape is what trips people up.

The corollary: higher tiers aren't just "more credits," they're a **lower effective cost per request**. Jumping from Hobby to Business drops your cost per 1,000 Amazon scrapes from $2.45 to $0.50 — a 5× improvement that often pays for itself well before you exhaust the larger credit pool.

---

## Where ScraperAPI Credits Go Furthest — and Where They Burn Fast

Independent benchmarking paints a sharply bimodal picture of where your credits buy you the most data.

**Where credits go furthest:**

- **E-commerce (Amazon, Walmart, Etsy).** ScraperAPI's structured data endpoints for Amazon return 18+ parsed fields — price, reviews, BSR, variants, images, seller info — at 5 credits per request, with success rates above 93–98% in third-party tests. For developer teams running high-volume Amazon monitoring, this is where the service genuinely earns its keep.
- **Real estate (Zillow).** Independent tests have clocked Zillow at close to 100% success on ScraperAPI, making it one of the most credit-efficient hard targets available.
- **Google SERPs.** The Google structured data endpoint returns organic results, ads, featured snippets, and People Also Ask at 25 credits per request — expensive per request, but reliable if SERP data is core to your workflow.
- **Plain HTML sites.** Any blog, news outlet, or simple directory costs just 1 credit. If 80% of your workload is this kind of target, even the Hobby plan covers a surprising amount of ground.

**Where credits burn fast or vanish entirely:**

- **Social media.** LinkedIn works (around 95% success in tests) but costs 30 credits per request — steep. Instagram, Twitter/X, and Booking.com have shown 0% success rates in independent benchmarking, meaning credits spent there are credits wasted.
- **Sites behind login walls.** ScraperAPI's terms explicitly forbid scraping data behind authentication, and it can't handle form-filling or 2FA. Don't spend credits trying.
- **Aggressive, frequently-changing anti-bot systems.** Performance varies; some protected targets trigger a 10-minute forced result cache, so time-sensitive data (live pricing, stock levels) may come back stale.
- **DataPipeline (no-code scheduled scraping).** The no-code DataPipeline feature uses a separate, higher credit schedule — a basic normal request costs 6 credits there versus 1 via the standard API. Useful, but budget for the multiplier.

The takeaway: ScraperAPI credits stretch furthest on e-commerce, real estate, SERPs, and plain HTML. They compress fast on social media and protected targets, and they're wasted on login-required or unsupported sites. Map your target list against the multiplier table before you pick a tier.

👉 [Test your real target sites with 5,000 free trial credits](https://www.scraperapi.com/?fp_ref=coupons)

---

## Six Practical Ways to Stop Wasting Credits

Most credit waste is preventable. These are the habits that separate users who size their plan correctly from users who upgrade in a panic three weeks in.

1. **Test before you commit.** Use the 1,000 free monthly credits (plus the 7-day trial's 5,000 credits) to run real requests against your actual target sites. Document which sites need `render=true`, which need `premium=true`, and which trigger anti-bot bypass credits. You can't estimate monthly cost without this data.

2. **Use the Domain Multiplier tool.** It's in the dashboard for a reason. Look up the credit cost for any URL before you start scraping at scale. The `sa-credit-cost` response header tells you exactly what each finished request cost.

3. **Disable premium features unless the target genuinely requires them.** ScraperAPI does *not* auto-enable `render`, `premium`, or `ultra_premium` — you have to set them explicitly. But domain-based pricing *is* automatic (Amazon is always 5, Google is always 25, LinkedIn is always 30), and anti-bot bypass credits are added when detected. Know which side of that line each request falls on.

4. **Combine parameters carefully.** Because `premium + render` costs 25 (not 20) and `ultra_premium + render` costs 75 (not 40), think about whether you really need both flags on every request. Sometimes splitting a job into "render-only" and "premium-only" batches is cheaper than running everything with both on.

5. **Watch for 404s.** ScraperAPI charges for both 200 and 404 responses. If you're scraping a list of URLs and a meaningful share return 404, those still cost credits. Filter your URL list where you can.

6. **Don't overbuy "just in case."** Credits don't roll over. A plan sized to your *actual* monthly volume is always cheaper than a larger plan you only occasionally max out. The exception is if you consistently hit the ceiling — in which case Scaling and above unlock pay-as-you-go overflow so you're never hard-capped mid-month.

---

## What Real Users Say About ScraperAPI Credits

Across the major review platforms, the picture is consistent: people like the service, and they like it less when the credit math surprises them.

| Platform | Rating | Reviews |
| --- | --- | --- |
| Trustpilot | 4.5 / 5 | ~42 |
| G2 | 4.4 / 5 | ~16 |
| Capterra | 4.6 / 5 | ~62 |

The praise clusters around three themes: clean documentation, genuinely simple integration (you can drop it into existing code as a proxy replacement in minutes), and responsive support. Capterra's sub-ratings put Ease of Use at 4.9/5 — about as high as it gets.

The complaints cluster around two themes. First, the credit multiplier system being less intuitive than the headline numbers suggest — the gap between "100,000 credits" and the actual number of successful scrapes you get on harder targets. Second, occasional reliability drops on sites with aggressive, frequently-changing anti-bot systems. Neither of these is a dealbreaker, but both are things you should walk in knowing.

The genuinely positive structural detail — that ScraperAPI only charges for successful requests — offsets a fair amount of the multiplier pain. You're not paying for the service's own failures, which is more than some competitors offer.

---

## How to Get Started — and the Cheapest Way In

The lowest-risk path into ScraperAPI is the same regardless of your eventual workload:

1. **Sign up for the free plan.** You get 1,000 API credits per month with 5 concurrent connections, no credit card required. This is enough to test the API against a handful of real targets.
2. **Activate the 7-day trial.** It bumps you to 5,000 credits — enough to actually stress-test your real scraping targets, not toy examples. Run the math on credit consumption during this week.
3. **Pick a plan based on observed usage, not aspiration.** If your trial week burned 8,000 credits at your real volume, a Hobby plan (100,000/mo) is comfortably enough. If you burned 25,000, you're already in Startup territory.
4. **Choose annual billing for 10% off.** The discount is applied automatically at checkout — no promo code needed. On the Hobby plan that's $44.10/mo instead of $49; on Scaling it's $427.50 instead of $475; on the new Advanced tier it's $1,777.50 instead of $1,975.
5. **Use the promotional signup route for whatever introductory offer is currently active.** The pricing page accessible through the affiliate link surfaces the latest deals and bundles — including the limited-time bonus credits on the new Professional and Advanced Growth plans.

ScraperAPI also offers a 7-day, no-questions-asked refund if you commit to a paid plan and it doesn't work out. Combined with the free trial, there's essentially no financial risk in testing the service against your real workload before deciding.

👉 [Start your free ScraperAPI trial — 5,000 credits, no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

---

## Which Plan Should You Actually Pick?

This is the question that matters more than the raw price tag, because the "right" plan depends entirely on what you're scraping and how often.

**Pick Free / Trial if** you're evaluating the service, prototyping an idea, or scraping fewer than a few hundred pages a month against plain HTML targets. This is genuinely free, no card required, and the 5,000 trial credits are enough to know whether the service works on your real targets.

**Pick Hobby ($49/mo) if** you're running a personal project, a small side hustle, or an early-stage prototype — competitor price monitoring on a handful of products, a few dozen pages a day, a hobby dataset. 100,000 credits covers a lot of ground on plain pages; just remember Amazon costs 5× and Google costs 25×.

**Pick Startup ($149/mo) if** you've outgrown casual scraping and need consistent volume — a small SaaS product, an agency running jobs for a handful of clients, a research project pulling a million requests a month. The jump to 50 concurrent threads is meaningful for parallel jobs, though you're still capped at US/EU geotargeting.

**Pick Business ($299/mo) if** you need global geotargeting (not just US/EU), unlimited analytics history, or you're running production-grade infrastructure other parts of your business depend on. This is the first tier where 100 concurrent threads starts to matter for larger parallel jobs.

**Pick Scaling ($475/mo) and above if** you're past the "which plan" question and into "how do we keep this predictable at high volume." These tiers unlock pay-as-you-go overflow billing so you're never hard-capped mid-month, plus priority support starting at Professional. The two new Growth plans — Professional (10.5M credits + 250K bonus) and Advanced (21.5M credits + 500K bonus) — exist precisely for teams that need more than 5M credits without a sales conversation.

**Pick Enterprise if** you need custom volume above 22M credits, custom concurrency, dedicated infrastructure, or a negotiated rate. Pricing is by quote.

---

## Frequently Asked Questions

**Does one API request always cost one credit?**
No. The base rate is 1 credit for a standard page, but the domain (Amazon = 5, Google = 25, LinkedIn = 30) and any parameters you add (rendering, premium proxies, ultra-premium) multiply that cost. Use the dashboard's Domain Multiplier to check before scraping at scale.

**What happens if I run out of credits mid-month?**
On Hobby, Startup, or Business, you can upgrade to the next tier or contact support about a custom arrangement. Scaling, Professional, Advanced, and Enterprise customers can keep scraping via pay-as-you-go at a fixed rate instead of being cut off.

**Can I cancel anytime?**
Yes — cancellation is available anytime from the dashboard or by contacting support, and you won't be charged again after cancelling.

**Is there a refund policy?**
ScraperAPI offers a 7-day, no-questions-asked refund if you're not satisfied with the service.

**Do unused credits roll over?**
No. Your credit balance resets at each renewal, so it's worth matching your plan size to your actual monthly usage rather than stockpiling.

**Is there a discount code?**
The cleanest discount is the automatic 10% off for choosing annual billing instead of monthly — applied at checkout, no code needed. For introductory offers and limited-time bonus credit bundles (currently active on the Professional and Advanced Growth plans), the promotional signup route surfaces whatever deals are live at the time.

**Does ScraperAPI work on sites that require login?**
No. ScraperAPI supports session persistence via the `session_number` parameter, but its terms explicitly forbid scraping data behind login walls. It can't handle form filling, 2FA, or complex auth flows.

---

## Bottom Line

If your scraping targets are mostly plain HTML pages without heavy anti-bot protection, even ScraperAPI's Hobby plan covers a lot of ground for $49/month, and the annual billing discount brings it to $44.10. The moment Amazon, Google, LinkedIn, or Cloudflare-protected sites enter the picture, the credit multiplier system stops being a footnote and starts being the single biggest factor in your real cost — run your numbers through the multiplier table above before you commit to a tier.

The cleanest way to find out which plan fits your actual workload is to test it: sign up for the free trial, point it at your real targets, watch your credit consumption in the dashboard, and only then decide. Five thousand trial credits against your actual scraping targets will tell you more in a week than any review can in an hour.

👉 [Start your free ScraperAPI trial and find the right plan for your workload](https://www.scraperapi.com/pricing/?fp_ref=coupons)
