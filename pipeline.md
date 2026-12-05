# Pipeline Configuration

## Gates (in order)

Each gate runs an analyst + contrarian pair. On contrarian KILL, an advocate is invoked.
Add, remove, or reorder gates by editing this list. Each entry must match an agent name prefix in `.claude/agents/`.

1. market
2. product
3. finance
4. sales
5. legal

## Settings

- **Reshape budget:** 2
- **Model:** ideation uses claude-opus-5-5 (Haiku followed the ideation brief poorly: weak evidence, ignored the focus). The 20 gate and builder agents use claude-haiku-4-5-20251001.

## Founder economics

Passed verbatim to the ideation agent and to every gate agent (analyst, contrarian, advocate). Where it conflicts with an agent's own defaults (day rates, MRR floors, "no budget", SOM floors), this section wins.

- **Time is the cost, not a day rate.** Judge an idea by what it earns against the founder hours it keeps needing. Never price founder time at a freelance day rate.
- **The founder builds with Claude Code.** Manual effort estimates have run far too high: work estimated at two weeks has been done in a 30-minute session. Give build effort as focused founder hours with Claude, assume coding takes a small fraction of a manual estimate, and say separately what doesn't compress (research, spec or tax verification, testing with real users, content, approvals).
- **Low-touch income is the goal.** A few hours of build and setup followed by income with little or no ongoing involvement is a good outcome, even at tens to hundreds of € a month; several such projects can run in parallel. KILL only when the idea needs sustained, close to full-time involvement and doesn't pay for it (rough bar: under ~€30 per ongoing founder hour by month 12), or when it can't cover its own running and ad costs.
- **Support is fine** as long as the support hours stay worth the money (same per-hour bar).
- **Ads are allowed.** No fixed budget: a spend in proportion to the income it can bring, while CAC stays well under LTV. Paid acquisition is a valid channel, including for the first customers.
- **Slow channels are allowed.** Projects run in parallel, so SEO (6–12 months), marketplace ranking and other slow channels are fine when they need little ongoing effort. Don't kill for slowness alone.
- **Sales motion.** The founder is not good at sales: ideas whose customers come only through calls, demos, in-person or enterprise sales are a KILL, unless the revenue potential is high (several thousand € a month or more), in which case FLAG and say so.
- **Any business model**, including services, productised services and done-for-you work, when the money is worth the hours (same per-hour bar).
- **Competitors alone are not a kill.** Products that sell show that people pay. Kill on competition only when one of these holds, and say which:
  1. the whole need is already met, for the same buyer, free or for less (e.g. a free generator that produces the same document);
  2. our stated differentiator is already shipped by someone else and nothing else is left;
  3. new sellers in the channel don't get found: the newest listings sell close to nothing, or the whole market is too small to clear the per-hour bar.
  Otherwise, incumbents with sales plus a gap buyers complain about (in reviews or forums), or that are expensive or weak, are a reason to continue.

### Lessons from the 16-case backtest (2026-12)

Real past ideas with known outcomes, judged as if at launch. idea-swarm talked down 5 of 9 winners and got the failures right. These rules fix what it got wrong:

- **A cheap test beats a forecast.** When little money is at risk (roughly under €500) and a test answers the question within ~3 months, the answer is the test, not a KILL on a forecast: what to launch, a pass mark (a number), a period, a stop rule. Marketplace and creator outcomes are fat-tailed: most sellers sell little, a few sell a lot, so an average-newcomer base case says "no" every time. (Winners talked down: Vinted resale, Etsy AI PNGs, Etsy print-on-demand gifts, a €69.99 Notion template, plus a crowded-market app. Winners backed: TikTok jewellery and a coaching bootcamp, both as capped trials.)
- **Crowded with paying buyers is demand proof.** The question becomes: can we reach buyers for less than they pay, and with what edge in ranking or execution (search position, reviews, speed, catalogue width)?
- **Volume alone is not a strategy.** A marketplace volume test must include a niche choice and a step to copy what sells into neighbouring niches. (100 generic KDP books earned $288; Etsy winners went narrow, then cloned what sold.)
- **Stop rules count over a period and try one change first.** Don't stop on one launch: name the one channel or format change to try before stopping. (A bootcamp sold 4 of 12 seats at launch, moved to YouTube and evergreen enrolment, and made ~€70k in 9 months.)
- **Pre-sales from people who know the founder are not demand.** Count only buyers who didn't know the founder. (20 friendly pre-sales, then 5 stranger sales in a year.)
- **The founder's own story or community is a channel to test,** not zero because "no audience" is stated; a paid pre-sale tests it.
- **Check for channel conflict:** do the people who own the channel (influencers, the platform, partners) sell the same thing to the same buyers?
- **Size the upside from comparable real cases,** next to the desk base case. Desk forecasts were 10-50× too small for the winners.
- **Price above free alternatives is not a kill on its own.** Buyers paid €69.99 for a template in a sea of free ones.

## Presets

`/find-ideas <preset-name>` sends the preset's brief to the ideation agent instead of a one-line focus. A free-text focus (`/find-ideas "..."`) still works as before.

Add `--edge` to any run (`/find-ideas --edge`, `/find-ideas digital-products --edge`) to also give the ideation agent the founder's own background (`founder-edge.md`, local only, not in git) so it can use what the founder knows and belongs to. Without `--edge`, ideation ignores the founder's background on purpose, so it looks beyond what we would think of ourselves. Running the same preset both ways gives two different batches.

### digital-products

The setup that produced the MTD Landlord Ledger run (2026-10-16).

- **Searches:** 12
- **Brief:**

  > Focus: digital products that earn without the founder's ongoing time. Think templates, toolkits, spreadsheet/Notion/Airtable systems, printable or downloadable packs, info products, and small self-serve web tools (one-time purchase or cheap subscription) that a buyer finds, pays for and uses without ever talking to the founder. NOT B2B SaaS sold to businesses that needs onboarding, integrations, support or sales effort.
  >
  > Evidence bar for this run (stricter than usual): demand must be shown by money already changing hands for similar products, e.g. Etsy listings with visible sales/review counts, Gumroad/Lemon Squeezy creators posting revenue, template marketplace sales, Indie Hackers/Starter Story revenue reports, or search demand for a "template"/"tool" keyword. Vendor blogs and listicles do not count as demand. Each idea needs a specific gap in what currently sells (niche, language/country, format, quality), not just "cheaper".
  >
  > Judge size by the Founder economics: a niche product earning modest income with little ongoing work is a good outcome.
  >
  > Cover several distinct niches/audiences; EU (incl. French-speaking) markets are welcome but not required.
  >
  > Existing web tools count as competitors, not only marketplace listings: for any self-serve web tool, search Google for "[need] gratuit / générateur / calculateur" (or the English equivalent) and list the tools already there, free and paid, before claiming a gap. (Kit LMNP and the custody-calendar idea were both killed by web tools the marketplace search missed.)

### venue-first

Added after MTD Landlord Ledger (shuffled) and Kit LMNP (killed at finance), 2026-11-27. Both started from a tax niche and only then looked for a place to sell; the places found banned promotion, and free official tools covered the need.

- **Searches:** 12
- **Brief:**

  > Focus: start from the venue, not the niche. Each idea must begin with a specific place where buyers already ask, in writing, for help with a problem (a subreddit, forum, Facebook group, Discord, marketplace Q&A, Stack Exchange site), and only then propose the product. Start from the venues listed under "## Checked venues" below: their self-promotion rules have already been read, and Reddit, Facebook groups and Discord can't be read by you anyway. You may add a venue that isn't listed only if you can read its rules page yourself and quote it. Same product type as digital-products: templates, toolkits, downloadable packs, info products or small self-serve web tools that a buyer finds, pays for and uses without talking to the founder. No B2B SaaS needing onboarding or sales.
  >
  > Required for each idea, before anything else is judged:
  > 1. The venue's URL and its written rule on self-promotion, quoted, showing that linking to a paid product is allowed (a promo thread, a self-promotion day, a marketplace listing, or no ban). A venue that bans promotion does not count, however busy it is.
  > 2. A rough count of relevant asks per month in that venue, with 2–3 example post URLs from the last 90 days.
  > 3. Evidence that people pay: a paid product, listing or service at a stated price that has visible sales or reviews. Free downloads, upvotes and "I'd use this" comments do not count.
  >
  > Exclude tax, accounting and admin-filing templates where a free official tool or free spreadsheet already does the job (MTD, LMNP, micro-entrepreneur, particulier-employeur were all killed for this). If free tools exist in the niche, state the reason a buyer would still pay that the free tools don't give.
  >
  > Judge size by the Founder economics: modest income with little ongoing work is a good outcome. Cover several distinct venues and audiences; EU (incl. French-speaking) markets are welcome but not required.
  >
  > Existing web tools count as competitors, not only marketplace listings: for any self-serve web tool, search Google for "[need] gratuit / générateur / calculateur" (or the English equivalent) and list the tools already there, free and paid, before claiming a gap. (Kit LMNP and the custody-calendar idea were both killed by web tools the marketplace search missed.)

### marketplace-first

Added 2026-11-27 after the CodeCanyon pass, the first channel found where a new item sells without promotion.

- **Searches:** 12
- **Brief:**

  > Focus: start from a marketplace where selling is the point and sales are publicly visible (CodeCanyon/Envato, DriveThruRPG/DMsGuild bestseller badges, Etsy, Gumroad, itch.io, Creative Market, Notion/Obsidian/Figma/Shopify/WordPress plugin and template stores, app-store add-on ecosystems), then work back to the product. Add-on ecosystems for a product people already own (e.g. Perfex CRM modules on CodeCanyon) are especially good: buyers search for add-ons by name, so a new listing gets found.
  >
  > Required for each idea: (1) at least 3 comparable listings with URL, price and public sales/review/badge count, showing a spread (top seller and a typical recent one, not only the best case); (2) the gap those listings leave, from reviews or buyer requests; (3) how a new seller gets the first 20 buyers there (the marketplace's own search or new-release lists, bundles, a venue that allows promotion, ads), with evidence that it works for new sellers; (4) if free alternatives exist, why a buyer still pays.
  >
  > Note: marketplace pages often block automated fetching; say which numbers you could not read so the orchestrator can check them in a browser.
  >
  > Before assuming a new seller gets found, look at the newest listings in that marketplace (its "new" sort or API) and report their sales or install counts. A marketplace flooded with new listings that sell nothing does not count as a channel. (The Atlassian Forge idea was killed this way: ~700 new Cloud apps a month, median 0 installs.)

### subscription-service

The "online service with a monthly subscription" run.

- **Searches:** 12
- **Brief:**

  > Focus: online services paid by monthly or yearly subscription that keep running with little of the founder's time: hosted tools, data feeds, monitoring, alerts, small SaaS, membership or content subscriptions, productised services whose delivery is mostly automated. Each idea must show people already paying a recurring price for something similar (competitor pricing pages with visible customers, reviews, public revenue), and must say what keeps a subscriber paying month after month (why churn stays low).
  >
  > Judge size and effort by the Founder economics: recurring income that needs a few hours a month to run is a good outcome even if small. Paid acquisition is allowed when CAC stays well under LTV.
  >
  > Before claiming a gap, search Google for the exact product in the target country (e.g. "[data] leads uk", "[need] monitoring tool") and list the existing services, free and paid. Feeds built on free open data are easy to copy: the UK food-business feed and PrestaWatch ideas both had live competitors that one search found.

### price-gap

Added 2026-11-28 after the second sweep: its only survivor (Murder EVJF) sat between a cheap generic kit and an expensive made-to-order service.

- **Searches:** 12
- **Brief:**

  > Focus: find markets where buyers choose between a cheap generic do-it-yourself product (template, kit, printable, plugin, course) and an expensive made-to-order service (freelancer, agency, consultant, bespoke maker), with nothing automated in between. The product is the middle: a self-serve tool or generator that produces the tailored result at close to the generic price, which a buyer finds, pays for and uses without talking to the founder.
  >
  > Required for each idea: (1) the generic product, with URL, price and visible sales or reviews; (2) the made-to-order service, with URL and price, showing people pay it (reviews, order counts, Fiverr/Malt/ComeUp gigs with order numbers); (3) a search showing no automated middle option exists yet: search "[result] generator", "[result] personnalisé / custom / personalised" and the platform's app store, and name anything found; (4) the search terms buyers use and where they ask.
  >
  > Judge size by the Founder economics. Cover several countries and audiences, not only France and the UK.

