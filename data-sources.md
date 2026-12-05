# Data sources for an AI Horse Race

Compiled 22 November 2026, America/New_York. No figure in the companion CSVs was invented. If a number could not be tied to a source URL and a date, it was left out.

The honest starting point: **there is no public feed that measures “active users” for every major assistant, on the same definition, at the same time.** A race that pretends otherwise is a cartoon of incomparable numbers. The prototype therefore changes metric by era, and labels the metric on the track.

## Recommendation

**Primary consistent feed for comparing today’s assistants:** Similarweb’s monthly generative-AI *website traffic share* among a fixed set of seven assistants (ChatGPT, Gemini, Claude, DeepSeek, Grok, Copilot, Perplexity). It is updated monthly, covers the same products in the same month, and is published. It is **not** active users. It counts modelled web visits, excludes most app and in-product use, and a visit is not a person.

**Fallback, and the only figures that are actually “active users”:** company-reported WAU or MAU, recorded as a step function on the announcement date (or the as-of date in a filing). These are the right units for Kong’s original idea, but they are irregular, self-reported, unaudited, and **not comparable across companies** (weekly vs monthly; app-only vs family-of-products vs in-app features). Claude and DeepSeek have no official people-count at all.

**For 2012–2022, before user counts exist:** Era 1a uses official or paper-reported ImageNet ILSVRC top-5 results. Era 1b uses Epoch AI’s public notable-models database for training compute (FLOP) and parameters. Those eras measure research progress, not adoption.

# Candidate feeds

## (a) Company-reported WAU / MAU (press, earnings, filings)

**What it is.** The closest thing to “active users”: a company says how many people used a product in a week or a month.

**Consistency.** Poor. OpenAI reports ChatGPT weekly users. Google reports Gemini *app* monthly users, and separately much larger figures for AI Overviews and AI Mode in Search. Meta’s last Meta AI figure is monthly users across WhatsApp, Instagram, Facebook and Messenger, and it is more than a year old. Microsoft’s 150 million is a *family of Copilots*, last given on 29 October 2025; in October 2026 it reported only growth rates. SpaceX’s 117 million Grok figure is monthly users of Grok features, including use inside X, as of 31 March 2026. Anthropic has not published a Claude people-count, including in its 2026 S-1. DeepSeek has not either. Perplexity’s last notable official usage line is queries, not people.

**Coverage.** Incomplete, and biased toward firms that want to announce a round number.

**Cadence.** Irregular. ChatGPT has a usable 2023–2026 announcement series. Others appear a few times a year, then go quiet.

**Cost and access.** Free when it is in a blog post, earnings transcript, or SEC filing. Not a downloadable, documented time series from the companies themselves.

**Verdict.** Use as the Era 2 race metric, with the metric type printed on every horse, and without interpolating between announcements. Do not rank a WAU against an MAU and call it a finish order.

Sources for the series are in `user-announcements.csv` and `latest-users.csv`.

## (b) Web traffic (Similarweb, Semrush, and the like)

**What it is.** Modelled desktop and mobile *website visits* (and sometimes unique visitors) to a named domain.

**Consistency.** Good *within one vendor, one month, one definition*. Similarweb’s October 2026 top-100 blog and its seven-assistant “Gen AI” share update are the best public, same-month cross-section found in this pass. Semrush is a different model; do not mix the two in one ranking.

**Coverage.** Only the public web. ChatGPT, Gemini, Claude and DeepSeek’s chat domain made Similarweb’s October 2026 top-100 visit table. Grok, Copilot, Perplexity and Meta AI did not appear there at the same printed precision; the seven-assistant *share* update still includes Grok, Copilot and Perplexity. Native apps, Gemini inside Android, Copilot inside Microsoft 365, Meta AI inside WhatsApp, and Grok inside X are mostly or entirely missing. Similarweb itself has said most AI sessions are in apps.

**Cadence.** Monthly, with a lag of about one to two weeks after month-end.

**Cost and access.** Category ranks and some blog tables are public. Full history and unique-visitor series usually sit behind a paid Similarweb or Semrush login. Third-party scrapers sometimes reprint visit counts for grok.com and others; those were not used as the consistent proxy here, because they are not Similarweb’s own published table.

**Verdict.** Best *consistent public proxy* for a same-month comparison. Still a proxy for visits, not users. Domain splits (DeepSeek’s two domains; Copilot’s two hostnames) will distort a naive scrape. See `latest-users.csv` for the October 2026 share and the top-100 visit figures.

## (c) App downloads and app MAU (Sensor Tower, data.ai, Appfigures, AICPB)

**What it is.** Panel estimates of mobile-app installs and monthly actives.

**Consistency.** Fair among apps in one report, poor as a picture of an assistant. Web use and in-product use are missed, so Gemini, Meta AI and Copilot look much smaller than the companies claim. Definitions and panels differ by vendor. Sensor Tower’s State of AI 2026 (via TechCrunch, 16 June 2026) put ChatGPT at over 1.1 billion monthly users, Gemini at 662 million, and Claude at 245 million as of May 2026 — useful, and clearly not official. AICPB’s June 2026 app-MAU list is another point-in-time estimate (ChatGPT 995.49 million app MAU, Gemini app 162.74 million, and so on) and should not be added to web visits.

**Cadence.** Often monthly, usually paid.

**Cost and access.** Flagship reports are sometimes summarised in the press. The underlying series is commercial.

**Verdict.** A valuable *mobile-app* check, not a primary “active users” feed, and not used as the race’s main axis in this prototype.

## (d) OpenRouter token-usage rankings

**What it is.** Tokens processed through the OpenRouter API, ranked per model, with public weekly, monthly and daily views. Usage through 21 November 2026 was on the public rankings page. A datasets API exists for daily top-50 totals but is gated by an OpenRouter API key.

**Consistency.** Good *for traffic on OpenRouter*, and timely (daily/weekly). It is not consistent as “active users,” or even as “tokens in the industry.” It is a developer-router slice, currently heavy with inexpensive or free models (DeepSeek V4.1 Flash led by a wide margin in the week through 21 November 2026). Tokenizers differ by provider, which OpenRouter itself warns about. Lab-level totals were not aggregated here because the public page shows top models, not a complete author roll-up, and an incomplete sum would mislead.

**Coverage.** API builders on OpenRouter, not consumer ChatGPT or the Gemini app.

**Cadence.** Continuous, with a public weekly view.

**Cost and access.** The rankings page is free. Historical bulk data needs an API key.

**Verdict.** Excellent consistent proxy for *open router / developer model usage*. Wrong primary feed for a consumer “active users” horse race. Worth a later toggle once a complete, dated lab aggregate can be sourced in one snapshot.

## (e) LMArena votes

**What it is.** Blind pairwise human preference, turned into a rating, with vote counts.

**Consistency.** Good as a *quality* leaderboard, on its own protocol, updated often.

**Coverage.** Models that are entered and receive enough votes. Not products, not users.

**Verdict.** Do not drive horse *position* with votes. Preference share is not adoption. Fine as a side annotation later, if each score is dated and linked.

## (f) Google Trends

**What it is.** Search interest, indexed, not a count of people.

**Consistency.** Poor for this job. “Gemini” is also a zodiac sign and a browser protocol; “Copilot” is GitHub and Microsoft 365; “Grok” and “Claude” are less messy but still not user counts. Interest can spike on news without a matching rise in use.

**Cadence and cost.** Weekly, free.

**Verdict.** A curiosity layer at best, not a race metric.

## (g) Other credible historic sources (used in the prototype)

**ImageNet ILSVRC results (2012–2017).** Official challenge tables on image-net.org, plus the original papers where the live results pages failed in this pass (HTTP 500 on some year pages). The metric is top-5 classification error on the 1,000-class ILSVRC task, inverted to accuracy for the race (higher and farther is better). Ensembles, extra training data, and single-model numbers are not the same thing; the CSV spells out which is which. ILSVRC 2016 is omitted until an official error can be retrieved. This is research performance, not users.

**Epoch AI notable-models database.** Public CSV at https://epoch.ai/data/notable_ai_models.csv (downloaded 22 November 2026). Parameters and training compute (FLOP), with a confidence tag (Confident / Likely / Speculative). Coverage is uneven; GPT-2’s compute is Speculative and is labelled that way on the page. This is a consistent *scale* metric for language-model milestones, not adoption.

**Official model-release announcements.** Lined up in `model-releases.csv` from company blogs. Used as timeline markers and as the cue for a short visual burst. The burst is not a measured speed or a change in the race metric.

# Switching, conversion, and overlap

Kong asked whether public data measures people leaving model A for model B. A little does. It is not a live feed, and it is easily over-read.

## What exists

**Recon Analytics, “Where AI Users Go When They Switch,” 12 October 2026** (https://www.reconanalytics.com/ai-tool-switching/). The most careful public switching study found in this pass.

- Survey: AI Pulse, consumer and prosumer, not enterprise contracts or API spend.
- Window: 13 weekly waves opening 26 June to 18 September 2026.
- Base: 31,569 AI users asked; 18% said they had changed their *primary* tool in the previous three months, about 6% a month (the monthly rate had stayed between 5% and 7% in every weekly wave since the question was added in December 2025).
- Multi-homing is the background: 62% had tried two or more tools; 52% named a second tool they use regularly; 29% named a third.
- About 90% of switchers who answered a follow-up still used the tool they “left” as their second or third. This is not carrier-style churn.
- Among 5,751 switchers who named both ends: ChatGPT took 40% and lost 33%, net about +8% of switchers (gained 2,325, gave up 1,871). Claude took 11% and lost 7%, net about +4% (633 and 376). Gemini took 24% and lost 22%, net about +3% (1,400 and 1,251). Net losses as a share of switchers: Alexa+ −4, Meta AI −3, Microsoft Copilot −2, DeepSeek, Grok and Perplexity about −1 each. Copilot gained 388 and gave up 496; Meta AI gained 150 and gave up 316.
- Exchange rates, June–September versus March–June 2026: Claude 1.7 then 1.5 gained per user lost; ChatGPT 1.2 then 1.4; Gemini 1.1 and 1.1.
- A full origin–destination matrix (how many ChatGPT users went to Claude versus Gemini, and so on) was not published, except two pairwise notes: of people who switched between ChatGPT and Gemini, 52% chose ChatGPT; between ChatGPT and Claude, 63% chose Claude. The page therefore shows net gained/lost, not invented arrows between every pair.
- IT decision makers are about a fifth of those asked and switch faster; they account for about three-quarters of ChatGPT’s net gain. The panel is US adults, quota-sampled, unweighted after fielding.

**Stack Overflow Developer Survey 2026** (https://survey.stackoverflow.co/2026/ai/data/ai-tool-switch). n = 13,144. In the past year, 33.7% had not switched AI tools for work; most of the rest had, with “better output quality” the largest single reason at 25.1% of all respondents. This is developers, one year, no from/to by product.

**Audience overlap, not switching.** Similarweb and others document multi-homing. A New Engen write-up of Similarweb US web unique visitors (September 2026) reported 123.6 million unique visitors across ChatGPT, Gemini, Claude, Perplexity and Grok, versus 165.4 million if the five audiences are added, or about 1.3 of the five per person; about 63% of Claude’s visitors also visited ChatGPT, about 50% of Gemini’s visitors also visited ChatGPT, and only 19% of ChatGPT’s visitors also visited Gemini (https://newengen.com/insights/consumer-ai-app-trends/). Overlap is shared use, not a conversion rate. Menlo Ventures / Morning Consult (July 2026, 5,067 US adults) reported US AI users averaging 3.0 general assistants, up from 2.2 a year earlier — again multi-homing.

**Sensor Tower, State of AI 2026** (via TechCrunch, 16 June 2026). Qualitative: users are “increasingly willing to switch”; a spike in ChatGPT uninstalls after OpenAI’s Department of Defense deal in February 2026. No full public switching matrix in the press summary.

**Smaller academic surveys** (for example arXiv:2603.25220) discuss switching but on samples too small to drive the page.

## What does not exist (or was not found as a public, dated series)

A continuous, product-by-product conversion feed. Public Sensor Tower or Appfigures “uninstall A, then install B” flows. A Similarweb audience-overlap time series with a documented methodology that can be refreshed automatically without a paid login. Official export/migration statistics from the labs.

## Verdict for the race

Switching is real, frequent at the *primary-tool* level (about 6% of AI users a month in Recon’s US panel), and mostly not a clean departure. Built-in assistants often stay in the rotation and still lose the primary slot. The prototype reports the Recon net flows and the two published pairwise notes, and it does not draw a complete “gained from / lost to” arrow diagram that the sources do not support. This is a snapshot of one survey window, not a weekly data feed.

# How the prototype uses the data

1. A year-month slider from September 2012 to November 2026, with play, pause and replay. Values are held from the last sourced event (a step). There is no interpolation.
2. The on-track metric changes with the era and is labelled in plain language.
3. Official model releases appear as markers. When the playhead passes a release, that lineage’s horse (if it is on the track) gets a short visual burst. The burst is not a measured acceleration and does not move the official position.
4. Assistants without an official people-count (Claude, DeepSeek, Perplexity, Llama as a model family) do not receive a user-count position in Era 2. Their releases still appear on the timeline.
5. Every on-page number is in the CSVs, with a source URL and a date.
