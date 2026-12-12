# Credits

Each skill here is original text written by IIMAGINE. It was built from the open-source skills below (all MIT unless stated), with the additions listed. The text of a source skill is not copied; overlap is checked before a skill is published.

### Google Ads account setup and goals

Built from:

- [google-ads-strategy by adkit](https://github.com/adkit/ads-skills/blob/main/skills/google-ads-strategy/SKILL.md) (MIT)
- [53-tracking-setup-global by minhnv0807](https://github.com/minhnv0807/ai-business-skills/blob/master/skills/en/53-tracking-setup-global/SKILL.md) (MIT)

What IIMAGINE added:

- Turns the owner's price and margin into a target cost per success before any campaign exists, with the arithmetic shown
- Chooses which conversion actions are primary for each kind of account (store, lead generation, local service) so bidding learns from the right signal
- Checks that the daily budget can produce enough conversions for the bid strategy and routes to a simpler start when it cannot
- Sets access by Google's access levels, so the agent that reads reports never holds edit rights it does not need

### Google Ads responsive search ads

Built from:

- [ad-copy-generation by itallstartedwithaidea](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/ad-copy-generation/SKILL.md) (MIT)
- [google-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/google-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Counts every headline, description and path with a table and rewrites any line over the limit, instead of trusting the model's eye
- Builds a proof list of every claim, price and promise for the owner to confirm, and checks each against the landing page and Google's claims, trademark and editorial rules
- Treats Ad Strength as feedback, not a goal, with Google's own statement that it is not used in the auction, and pins only for a stated reason with 2 or 3 assets per pinned slot
- Ends with a one-change test plan that hands off to the experiments skill, and a success check against the ad group's own previous 30 days

### Google Ads API usage (read-only)

Built from:

- [google-ads by jdrhyne](https://github.com/jdrhyne/agent-skills/blob/main/skills/google-ads/SKILL.md) (MIT)
- [google-ads by aAAaqwq](https://github.com/aAAaqwq/AGI-Super-Team/blob/main/skills/google-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Limits the plan to read-only calls (the Reporting permissible use) and lists the services an agent must never call
- Counts the daily operations a plan will use against the access level's limit, in a table the agent copies
- Gives a fixed safe query list with the date rules that keep reports fair (complete days, conversion delay left out)
- Sends uploads to the Data Manager API, as Google now advises, and not through this Skill

### Google Ads assets and extensions

Built from:

- [account-diagnostic by fourteenwm](https://github.com/fourteenwm/ppc-ai-skills/blob/main/account-diagnostic/SKILL.md) (MIT)
- [google-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/google-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Counts characters for every sitelink and callout in a table the agent copies, so no asset is written over Google's limit
- Chooses the level (account, campaign, ad group) for each asset type and warns that a more specific asset stops a higher-level one from serving
- Matches structured snippet headers to values, because a mismatch is the most likely cause of disapproval
- Asks which claims the owner can prove, and puts every price, rating or guarantee on a proof list before it goes in an asset

### Google Ads audience signals

Built from:

- [audience-targeting by itallstartedwithaidea](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/audience-targeting/SKILL.md) (MIT)

What IIMAGINE added:

- Checks every list against Google's current size minimum before planning around it
- Chooses observe, target or exclude for each audience by campaign type and bid strategy, because lists do nothing under manual bidding
- Asks for the owner's permission to use customer data and the consent rules for users in the European Economic Area before any upload plan
- Puts customers who just bought on an exclusion list so acquisition spend is not wasted on them

### Google Ads bidding strategy

Built from:

- [google-ads by thatrebeccarae](https://github.com/thatrebeccarae/claude-marketing/blob/main/skills/google-ads/SKILL.md) (MIT)
- [google-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/google-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Chooses the strategy with a written decision table based on conversions in the last 30 complete days (leaving out days still filling in), instead of one unsourced threshold or none
- Sets each target from the campaign's own delay-adjusted results with a table the agent fills in, and moves targets in named small steps
- Covers the August 2026 rule for budget-limited Target CPA and Target ROAS campaigns, data exclusions and seasonality adjustments, which the sources leave out
- Ends every recommendation with a 14-day watch list, a stop rule and a revisit date, measured against the campaign's own previous results

### Google Ads budget pacing

Built from:

- [google-ads-budget-pacing by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/google-ads/google-ads-budget-pacing/SKILL.md) (MIT)
- [budget-recommendation-calculator by fourteenwm](https://github.com/fourteenwm/ppc-ai-skills/blob/main/budget-recommendation-calculator/SKILL.md) (MIT)
- [google-ads-monitor by cognyai](https://github.com/cognyai/claude-code-marketing-skills/blob/main/skills/google-ads-monitor/SKILL.md) (MIT)

What IIMAGINE added:

- Uses Google's real spending limits to cap every projection and recommendation, with a projection table the agent fills in line by line
- Gives budget advice by bid strategy, including Google's target bidding change for budget-limited Target CPA and Target ROAS campaigns and Google's warning about lost impression share under Maximize conversions
- Covers the pacing of ad schedules that switch off whole days, campaign total budgets and shared budgets, which the sources ignore
- Checks efficiency on conversion-delay-adjusted numbers before any raise, and gives a stop rule with a way back

### Google Ads campaign structure

Built from:

- [google-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/google-ads/SKILL.md) (MIT)
- [ads-google by BenAIOS](https://github.com/BenAIOS/benai-skills/blob/develop/plugins/ads/skills/ads-google/SKILL.md) (MIT)

What IIMAGINE added:

- Gives one rule for every split (a new campaign only when a campaign-level setting must differ), instead of naming conventions and fixed keyword counts
- Checks that each planned campaign gets enough conversions to bid well, with a worked consolidation example and a named starting value
- Explains how Google picks between Search keywords and Performance Max for the same search, so the two do not compete by accident
- Plans a staged move for a live account, because Google warns that reorganizing an account loses the data it has built up

### Google Ads conversion tracking setup

Built from:

- [google-ads-conversion-tracking-audit by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/google-ads/google-ads-conversion-tracking-audit/SKILL.md) (MIT)
- [conversion-tracking-health by fourteenwm](https://github.com/fourteenwm/ppc-ai-skills/blob/main/conversion-tracking-health/SKILL.md) (MIT)
- [conversion-tracking by itallstartedwithaidea](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/conversion-tracking/SKILL.md) (MIT)

What IIMAGINE added:

- Starts from what a result is worth to the business and builds a value ladder (sale, qualified lead, lead) with a worked lead-value calculation, instead of auditing tags first
- Uses Google's current settings rules (primary versus secondary, Every versus One, windows of 1 to 90 days, data-driven or last click) and flags the move of lead uploads to the Data Manager API
- Reconciles Google's count with the owner's own records using a named gap, and explains which direction of gap points to duplicates and which to missing tags
- Covers consent mode for EEA, UK and Swiss visitors and enhanced conversions, which the sources skip or treat as code snippets

### Google Ads Display and remarketing

Built from:

- [google-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/google-ads/SKILL.md) (MIT)
- [google-ads by hyperfx-ai](https://github.com/hyperfx-ai/marketing-skills/blob/main/skills/google-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Starts with a worth-it check: Display only after Search and tracking are healthy, because it rarely wins the first sale
- Treats optimized targeting as a hint-follower and says what it does to the signals the owner set
- Finds placements to exclude with a spend rule shown in a table (spend at or above a multiple of the target with no conversion)
- Judges remarketing against its own audience size and an unfair-comparison warning, because the people in a list were already warm

### Google Ads experiments and A/B tests

Built from:

- [ads-incrementality-check by boringmarketer](https://github.com/boringmarketer/boring-marketing-skills/blob/main/skills/ads-incrementality-check/SKILL.md) (MIT)
- [ad-copy-generation by itallstartedwithaidea](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/ad-copy-generation/SKILL.md) (MIT)

What IIMAGINE added:

- Decides whether a real experiment can reach a readable result from the campaign's own conversions per week, with a table, and falls back to a labelled before-and-after comparison when it cannot
- Explains how to read Google's experiment results (the range at the chosen confidence level and the asterisk for significance) instead of an impressions rule
- Writes the decision rule before the test starts and forbids changes to either arm while it runs
- Covers Google's three routes (custom experiments, ad variations, campaign-type experiments) and hands each result to the skill that owns the change

### Google Ads keyword research

Built from:

- [keyword-research by itallstartedwithaidea](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/keyword-research/SKILL.md) (MIT)
- [google-ads by adkit](https://github.com/adkit/ads-skills/blob/main/skills/google-ads/SKILL.md) (MIT)
- [semantic-core by Pupok462](https://github.com/Pupok462/open-geo/blob/main/.cursor/skills/semantic-core/SKILL.md) (MIT)

What IIMAGINE added:

- Labels intent by reading each keyword and checking the live results page, not by matching signal words (which misreads "cost" in "costume" and "vs" in "canvas")
- Adds an affordability check from the owner's target and conversion rate (break-even cost per click) and sizes how many themes the daily budget can feed, with a worked example
- Reads Keyword Planner numbers the way Google defines them (12-month averages for the exact keyword and its close variants, forecasts from the last 7 to 10 days) and never invents a volume
- Asks for the inputs the sources skip (what is not sold, places served, the customer's own words, landing pages, budget and target) and hands match types and negatives to their own skill

### Google Ads landing page match

Built from:

- [landing-experience-checker by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/ad/orchestrate/landing-experience-checker/SKILL.md) (Apache-2.0)
- [ad-creative-builder by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/ad/orchestrate/ad-creative-builder/SKILL.md) (Apache-2.0)

What IIMAGINE added:

- Scores message match with a fixed five-line checklist the agent copies, with one question per line and a yes or no answer
- Separates a page problem from a traffic problem by comparing the page's conversion rate across keywords before blaming the page
- Checks Google's destination rules (display URL domain, working page, original content) before any design advice
- Ranks at most three fixes by expected effect and effort, and refuses to recommend a redesign when the match is already good

### Google Ads match types and negatives

Built from:

- [add-account-negative-keywords by fourteenwm](https://github.com/fourteenwm/ppc-ai-skills/blob/main/add-account-negative-keywords/SKILL.md) (MIT)
- [keyword-research by itallstartedwithaidea](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/keyword-research/SKILL.md) (MIT)
- [google-ads by adkit](https://github.com/adkit/ads-skills/blob/main/skills/google-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Decides match type from the bid strategy, the state of tracking and the campaign's conversion volume, with one rule per case, instead of fixed volume and conversion-rate cut-offs
- Recommends testing broad match with Google's broad match experiment (an even split of traffic and budget) and states a stop rule, because public tests show both large gains and large losses
- Builds launch negative lists from the offer before any data exists, tests each against the keywords, and places each list at the right level within Google's limits
- Covers brand inclusions and exclusions, the AI Max upgrade of brand inclusions, and Performance Max negatives, which the sources leave out

### Google Ads performance diagnosis

Built from:

- [investigation-methodology by fourteenwm](https://github.com/fourteenwm/ppc-ai-skills/blob/main/investigation-methodology/SKILL.md) (MIT)
- [google-ads-monitor by cognyai](https://github.com/cognyai/claude-code-marketing-skills/blob/main/skills/google-ads-monitor/SKILL.md) (MIT)
- [google-ads-audit by cognyai](https://github.com/cognyai/claude-code-marketing-skills/blob/main/skill-pipeline/google-ads-audit/SKILL.md) (MIT)

What IIMAGINE added:

- Splits a change in cost per conversion into the percentage change of cost per click and of conversion rate, in a table the agent copies, so the search for causes starts in the right place
- Sets numeric bars the sources leave open (a real move is `big_move` 20%; fewer than `min_conversions` 30 per period means low confidence) and handles conversion delay before any verdict
- Starts from Google's own ten reasons for performance swings plus Google's target bidding change, and uses Google's Explanations where available
- When tracking broke, recommends Google's data exclusions with Google's own rules (apply quickly, cover at least 90% of affected clicks, do not remove them later), for the owner's approval

### Google Ads Performance Max asset groups

Built from:

- [pmax-audit by cognyai](https://github.com/cognyai/claude-code-marketing-skills/blob/main/skills/pmax-audit/SKILL.md) (MIT)
- [pmax-builder by fourteenwm](https://github.com/fourteenwm/ppc-ai-skills/blob/main/pmax-builder/SKILL.md) (MIT)

What IIMAGINE added:

- Splits asset groups by one buying theme each and checks that each group has its own landing page and its own message
- Counts every asset against Google's required and recommended numbers in a table the agent copies, and flags a group that would serve with only the minimum
- Counts characters for each headline, long headline and description, including the rule for one headline of 15 characters or fewer
- Puts every price, rating and guarantee on a proof list before it goes into an asset

### Google Ads Performance Max review

Built from:

- [google-ads-performance-max-analysis by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/google-ads/google-ads-performance-max-analysis/SKILL.md) (MIT)
- [pmax-audit by cognyai](https://github.com/cognyai/claude-code-marketing-skills/blob/main/skills/pmax-audit/SKILL.md) (MIT)

What IIMAGINE added:

- Leaves a campaign alone while it is inside the settle period after a change, and drops the conversion-delay days before comparing
- Ranks asset groups by share of spend against share of conversions, in a table the agent copies
- Separates brand from non-brand results before judging, because brand traffic can make Performance Max look better than it is
- Says plainly that the reports are observational and cannot prove overlap with Search, and recommends a campaign versus Performance Max experiment for that

### Google Ads Performance Max setup

Built from:

- [pmax-builder by fourteenwm](https://github.com/fourteenwm/ppc-ai-skills/blob/main/pmax-builder/SKILL.md) (MIT)
- [pmax-audit by cognyai](https://github.com/cognyai/claude-code-marketing-skills/blob/main/skills/pmax-audit/SKILL.md) (MIT)

What IIMAGINE added:

- Starts with a fit check, so an account with broken tracking or too few conversions is sent to Search first instead of into a campaign that cannot learn
- Turns the daily budget and target into expected conversions a month with the arithmetic shown, before any bid strategy is chosen
- Sets each control (final URL expansion, brand exclusions, negatives, search themes) by a stated rule instead of leaving the default on
- States that Search keywords with an identical exact match come first, and gives no unverified rule for Standard Shopping overlap

### Google Ads policy and disapprovals

Built from:

- [ad-policy-check by gooseworks-ai](https://github.com/gooseworks-ai/goose-skills/blob/main/skills/marketing/ad-policy-check/SKILL.md) (MIT)

What IIMAGINE added:

- Sorts each problem by where the cause sits (ad text, asset, landing page, account) so the right person fixes the right thing
- Counts the spend at risk from disapproved ads, so fixes are ordered by money, with the arithmetic shown
- Plans appeals inside Google's limits (at most 3 per ad, at least 24 hours apart) and uses an honest edit to force a new review, not repeated appeals
- Refuses to advise any way around a policy, and names the circumvention rule

### Google Ads Quality Score and ad rank

Built from:

- [google-ads-keyword-and-quality-score-analysis by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/google-ads/google-ads-keyword-and-quality-score-analysis/SKILL.md) (MIT)
- [quality-score-optimization by itallstartedwithaidea](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/quality-score-optimization/SKILL.md) (MIT)

What IIMAGINE added:

- Treats Quality Score as a diagnostic, never a goal, and weights every weak part by the money spent on the keyword
- Sends each weak part to the Skill that owns the fix (ad text, structure, landing page, bidding) so one decision has one owner
- Separates lost impression share to rank from lost impression share to budget, which have different fixes
- Refuses to claim savings from a Quality Score change, because Google does not publish that link

### Google Ads scaling plan

Built from:

- [google-ads-wasted-spend-and-scaling by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/google-ads/google-ads-wasted-spend-and-scaling/SKILL.md) (MIT)

What IIMAGINE added:

- Qualifies a campaign for scaling with four checks (tracking, efficiency, budget limit, business capacity) before any money moves
- Fixes a maximum step size and a settle period between steps, and writes the go-back rule before the first step
- Orders the levers (budget first, then targets by small steps, then new campaigns) and uses Google's target bidding change for budget-limited campaigns
- Stops when the owner's stock, cash or delivery limit is reached, even if the numbers still look good

### Google Ads scripts and automation

Built from:

- [google-ads by jdrhyne](https://github.com/jdrhyne/agent-skills/blob/main/skills/google-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Separates read-only scripts (report, link check) from scripts and rules that change the account, and recommends only the first kind without approval
- Plans the preview, authorization and run steps in order, so nothing runs before the owner has seen the preview
- Warns that a script cancelled after 30 minutes still keeps the changes it already made
- Maps each routine check to a Skill that already does it with approval, so automation does not replace a decision

### Google Ads search terms review

Built from:

- [negative-keyword-sweep by markifact](https://github.com/markifact/markifact-mcp/blob/main/plugins/antigravity/markifact/skills/negative-keyword-sweep/SKILL.md) (MIT)
- [paid-vs-organic-search-overlap by coupler-io](https://github.com/coupler-io/skills/blob/main/seo-and-geo/paid-vs-organic-search-overlap/SKILL.md) (MIT)
- [google-ads-audit by cognyai](https://github.com/cognyai/claude-code-marketing-skills/blob/main/skill-pipeline/google-ads-audit/SKILL.md) (MIT)

What IIMAGINE added:

- Sets the waste threshold from the chance that a good search term shows no conversion by luck (37% at 1 target cost per conversion, 14% at 2, 5% at 3) instead of a fixed dollar figure
- Tests every proposed negative against the active keywords and the converting terms, using Google's real matching rules (negatives do not cover plurals or synonyms; a broad negative needs every word)
- Places each negative at the right level within Google's current limits and covers Performance Max and AI Max
- Reports the share of spend hidden by Google's privacy threshold, so the review never claims to cover spend it cannot see

### Google Ads Shopping feed and campaigns

Built from:

- [shopping-ads by itallstartedwithaidea](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/shopping-ads/SKILL.md) (MIT)
- [product-feed-optimizer by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/ad/research/product-feed-optimizer/SKILL.md) (Apache-2.0)

What IIMAGINE added:

- Measures the share of products that are disapproved or limited, with the arithmetic shown, and ranks fixes by the revenue they unblock
- Treats a missing or wrong GTIN differently from a private-label product that has none, because a wrong value disapproves the product
- Compares feed price and availability with the landing page before blaming a campaign
- Plans the campaign split by margin or stock with custom labels, and checks value bidding against Google's conversion minimum

### Google Ads weekly review

Built from:

- [ppc-analytics by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/ppc-analytics/SKILL.md) (MIT)

What IIMAGINE added:

- Scores conversions only on the latest week that is past the account's conversion delay, and shows the newest week as an early look, so delay never reads as a drop
- Reviews last week's decisions first and checks Google's conversions against the owner's own records before any decision
- Calls each other skill by a written rule with a named threshold, so one review never tries to do every job
- Allows "nothing needs doing this week" and caps decisions at 3, each with a number, an owner and a check date

### Google Ads YouTube ads

Built from:

- [ads-youtube by AgriciDaniel](https://github.com/AgriciDaniel/claude-ads/blob/main/plugins/paid-ads/skills/ads-youtube/SKILL.md) (MIT)
- [youtube-ads by kostja94](https://github.com/kostja94/marketing-skills/blob/main/skills/paid-ads/platforms/youtube-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Chooses the campaign goal and subtype from the owner's own success event, and says which formats each subtype allows, so the video and the format are never mismatched
- Writes the brief around the first 5 seconds, because a viewer can skip a skippable ad after 5 seconds
- Reads results with cost per view, view rate and cost per conversion in tables, and labels view-based conversions as lower confidence
- Plans exclusions and a settle period, and refuses to judge a video campaign on clicks alone

### Diagnose a Google Ads drop

Built from:

- [investigation-methodology by fourteenwm](https://github.com/fourteenwm/ppc-ai-skills/blob/main/investigation-methodology/SKILL.md) (MIT)

What IIMAGINE added:

- Checks tracking and a fair comparison before blaming a campaign
- Offers a test only when the account has enough conversions to read one
- Schedules a check after the fix and compares it with the account's own history

### New Google Ads Search campaign

Built from:

- [google-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/google-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Stops before launch if tracking is not healthy, so the first spend is never wasted
- Chooses the bid strategy before launch from the conversions the account really has
- Plans the first check after launch, so the first search terms are reviewed in time

### New Performance Max or Shopping campaign

Built from:

- [pmax-builder by fourteenwm](https://github.com/fourteenwm/ppc-ai-skills/blob/main/pmax-builder/SKILL.md) (MIT)
- [shopping-ads by itallstartedwithaidea](https://github.com/itallstartedwithaidea/agent-skills/blob/main/skills/google-ads/shopping-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Stops before launch if tracking is not healthy, so the learning period is never wasted on wrong data
- Fixes a feed with a high disapproval share before any budget is committed to it
- Sets the review date and the settle period when the campaign starts, so nobody judges it inside the learning period

### Plan Google Ads

Built from:

- [google-ads-strategy by adkit](https://github.com/adkit/ads-skills/blob/main/skills/google-ads-strategy/SKILL.md) (MIT)

What IIMAGINE added:

- Fixes the order (goal, tracking, structure, keywords, bidding) so nothing is planned on numbers that cannot be counted
- Stops at a failed tracking check before any structure or keyword work
- Ends with one approval and dated checks, so the plan is judged only after the settle period

### Set up Google Ads tracking

Built from:

- [53-tracking-setup-global by minhnv0807](https://github.com/minhnv0807/ai-business-skills/blob/master/skills/en/53-tracking-setup-global/SKILL.md) (MIT)

What IIMAGINE added:

- Separates the plan, the person's work on the website and the check, so nothing is trusted before it is verified
- Waits a dated period before reading numbers and then compares Google with the owner's own records
- Reviews the bid target only after the data is clean, because a changed conversion goal puts Smart Bidding back into learning

### Weekly Google Ads review

Built from:

- [ppc-analytics by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/ppc-analytics/SKILL.md) (MIT)

What IIMAGINE added:

- Runs a check only when its rule fires, so a good week costs little
- Records last week's approved decisions so the next review can judge them
- Leaves campaigns alone while a bid strategy or target change is still settling
