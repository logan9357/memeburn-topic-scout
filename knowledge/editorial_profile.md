# Memeburn editorial profile

_Built 2026-11-13 via `/learn-process`, from 1,041 posts published in the last 90 days (WP REST API,
`data/memeburn/archive.json`), `knowledge/stats.json`, `data/history/outcomes_summary.json`, and every file
in `knowledge/process/`. This replaces the placeholder that was here before — there is no prior real
profile to diff against, so everything below is new. WebFetch of live memeburn.com article pages returned
HTTP 403 (blocked for automated fetches), so claims below about full article bodies are inferred from
WP API metadata (openings, word/H2/image counts, outbound domains) rather than confirmed by reading a
rendered page — flagged again under Open questions._

## Beats & mix
- WordPress categories don't map 1:1 onto this project's four beats. "News" is a near-universal parent tag
  (813/1,041 posts, 78%), almost always paired with a more specific category.
- **phone** has no dedicated WP category — phone content is split across **Tech** (evergreen comparisons/
  buying guides, 77/141 sampled phone "vs"/deal titles) and **News + Tech News** (reactive phone news,
  46/141) and occasionally **AI News** when the phone story is AI-feature-led (15/141).
- **tech** ≈ Tech News (415 posts) + Tech (164 posts, evergreen/long-form).
- **ai** ≈ AI News (254 posts) + AI (36 posts, evergreen/long-form, much longer pieces — see Article shape).
- **crypto** ≈ Crypto News (138 posts) + Crypto (21 posts, evergreen/long-form).
- Pickup rate by beat over the last 14 days of suggested topics (`data/history/outcomes_summary.json`):
  **phone 33%** (19/58 published), **ai 29%** (8/28), **crypto 14%** (1/7), **tech 9%** (1/11). Phone and AI
  are what actually gets chosen; tech and crypto get suggested plenty but rarely picked up.

## Production workflow (from `knowledge/process/workflow.md`, confirmed 2026-11-02 interview; updated 2026-11-13)
- **Ideas**: the Topic Scout morning brief is the primary idea source, **8 topics/day** since 2026-12-09
  (up to 10 on a strong day; was ~10 from 2026-11-13, 16 before that); `config/settings.yaml`
  and `beats.md` have been updated to match. Every brief actually produced so far landed at 8–10 topics,
  which is correct, not a shortfall.
- **Assignment**: Logan reviews via Slack. **Confirmed 2026-11-13: the outline-approval step (writer
  sends Logan an outline before writing starts) is no longer happening day-to-day** — the current flow is
  simply posting the ranked brief to Slack and Huy/Duy self-selecting what fits their day.
- **Capacity**: **8 articles/day for the team** (~4 each for Huy and Duy) since 2026-12-09, any beat —
  cut from 5–8 each after the Discover review. AI News + Crypto News combined are
  capped at 5 published articles/week team-wide — consistent with crypto's and (to a lesser extent) ai's
  lower publish counts despite steady suggestion volume.
- **Editing**: Logan is the sole editor, approving both outline and final draft. 15-part per-piece
  checklist (SEO title, meta description, excerpt, TL;DR, glossary, FAQ, etc.) — see workflow.md for the
  full list; not repeated here since that file is the ground truth.
- **Publishing**: automated once approved — not a writer/editor concern day-to-day.
- **Measuring**: GA4 + Google Search Console, watching pageviews/traffic source/time on page — but no
  export has been dropped into `knowledge/performance/` yet (see Open questions).

## Writers & beats
- Two bylines dominate: **Vincee Cole** (450 posts, 43%) and **Marko Nguyen** (417 posts, 40%) — together
  83% of all output, spread across every beat (News, Tech News, AI News, Crypto News, Tech).
- Smaller/secondary bylines write mostly the evergreen, non-"News" categories: **Temaz Tra** and
  **Jennie Pham** concentrate in AI News; **Michael Sacchitello**, **Mabel Kenneth**, **Josephine Abiodun**,
  **Archana Shivkumar** write mostly Tech/AI/Crypto (the longer-form, evergreen track).
  **Staff Reporter**/**Norris** handle "Partnered" (sponsored) content, a separate track.
- **Confirmed 2026-11-13**: Vincee Cole and Marko Nguyen are Huy's and Duy's actual publishing bylines
  (exact pairing — which name is Huy vs. Duy — still unconfirmed). Since both writers cover all four
  beats equally (per beats.md), there's no beat-specific writer to tag, so `config/settings.yaml`'s
  `writers:` map is intentionally left empty rather than guessing a pairing.

## What wins
**Updated 2026-11-20 with a full 14-day outcome review** (140 suggested topics across Nov 6–19, matched
against real GA4 traffic from `knowledge/performance/ga4_28d_2026-10-23_to_2026-11-19.csv`, 405 articles).
This is a much larger sample than the first GA4 pass on 2026-11-13 (which had phone n≈22) — treat these
numbers as solid, not just directional.
- **By beat — suggested / published / pickup rate / avg pageviews**: phone 62/26/**42%**/**1,310**; ai
  37/21/**57%**/286; tech 26/6/23%/325; crypto 15/6/40%/104.
  - Phone still drives far more traffic per published pick than any other beat (**4–12x**), confirming the
    existing ~70% mix target is directionally right.
  - **AI has the highest pickup rate (57%) but near-bottom traffic (286)** — writers reach for AI topics
    readily (they're often fast, newsy explainers) but they don't pull proportionate readers. Don't read
    "writers keep choosing AI" as "AI is working" — on this data it mostly isn't, outside breaking/major
    stories (Anthropic IPO, Jensen Huang, Nvidia earnings). Reserve high `traffic_potential`/high `score`
    AI picks for genuinely major news, not routine AI product-update explainers.
  - **Tech has the lowest pickup rate (23%)** despite being suggested almost as often as AI — writers
    skip most tech suggestions. Suggest fewer, more clearly "shippable" tech picks rather than padding
    the brief with marginal tech news nobody ends up writing.
- **By format — suggested / published / pickup rate / avg pageviews**: comparison 10/6/**60%**/**1,922**;
  news 59/26/44%/1,078; explainer 40/18/45%/413; listicle 7/5/**71%**/263; review-roundup 5/1/20%/970
  (n=1, noisy); **how-to 19/3/16%/305 — worst on both axes**, lowest pickup rate AND unremarkable traffic
  when it does run.
  - Comparison is confirmed as the best format on both traffic (1,922 avg, ~1.8–7x other formats) and
    pickup (60%) — yet it's still only ~7% of suggested topics (10/140). There's room to suggest
    meaningfully more comparison-shaped phone picks (spec battles, "X vs Y", buying-guide comparisons)
    than the brief currently does.
  - Deprioritize `how-to` relative to other formats unless a how-to pick is tied to a very concrete,
    high-search-intent fix (a widely-reported bug/outage), not a routine feature walkthrough.
- **Concrete examples from this window**: top published picks were Samsung Galaxy XCover 7 Pro One UI 9
  rollout (phone/news, 6,385 views), Motorola Signature 27 vs Galaxy S25+ (phone/comparison, 4,324), and
  Google Pixel Tag vs AirTag (phone/comparison, 2,234) — all phone, two of three comparisons.
- **Black Friday deal content remains validated**: deal-roundup picks (iPhone, Apple Watch, tablets,
  Samsung phones, AI gadgets, Ray-Ban Meta) each pulled real views in this window — confirms `beats.md`'s
  "annual calendar hooks" entry for Black Friday.
- **Caveat**: category/format buckets still have uneven sample sizes (crypto and tech on the low end,
  comparison/listicle/review-roundup under 10 suggestions each) — keep refreshing this from
  `knowledge/performance/` (see its README for the live GA4 sheet) rather than treating these as final.

### 2026-12-08: traffic-decline investigation
Logan reported site traffic "declining a lot" and asked for analysis + possible mix changes. Pulled the
site-wide daily overview (`Tổng quan theo ngày` tab) and a fresh 28-day article export
(`knowledge/performance/ga4_28d_2026-11-09_to_2026-12-07.csv`, 486 articles). Two distinct findings:

1. **Most of the decline is a real, largely seasonal trough, not an editorial failure.** Site-wide daily
   pageviews: ~15,400/day average Nov 1-10 (baseline) → a huge viral/Black-Friday-prep spike of
   38,000-52,700/day Nov 13-18 → a second elevated plateau of 27,000-28,600/day Nov 23-26 (Black Friday
   run-up) → crashes to 9,000-17,000/day Nov 27-Dec 3 (Black Friday/Cyber Monday itself and the immediate
   after-dip) → settles at just 6,900-10,900/day Dec 4-7, **below even the Nov 1-10 baseline**. Comparison
   format and phone-category deal content drove the Nov peaks; once Black Friday/Cyber Monday season ends,
   that demand genuinely evaporates — this pattern is normal for a deal-comparison-heavy site, not a sign
   the brief's picks got worse.
2. **A real, fixable gap: the site's actual #1 traffic driver right now is budget/mid-range phone "X vs Y"
   comparisons, and the brief isn't generating them.** Top of the new 28-day list is almost entirely
   comparisons involving Honor 600/700 series, Galaxy A-series, Moto G/Edge series, POCO, Redmi, Realme,
   Vivo V/Y-series — e.g. Honor 600 Pro vs Pixel 11 Pro (65,181 views), Honor 700 vs Vivo V80 (41,293),
   Galaxy A27 5G vs Motorola Edge 70 Neo (28,603), Xiaomi 18 Pro vs POCO F8 Pro (27,401), POCO C85 vs
   Realme C100i (24,621). Rerunning `track_outcomes.py` on this window shows our own suggested-and-matched
   phone picks topped out at **384 pageviews** (iPhone 18 Pro Max vs Pixel 11 Pro XL) — nowhere near those
   numbers. Checked the raw candidates files for the exact winning phones: **Honor 700 series, Motorola
   Edge 70 Neo, and Vivo V80 FE all appeared as standalone GSMArena candidates** in `data/candidates/`
   during this window (Nov 23, 24, 30, Dec 3) but were never turned into a comparison pick — the crawl
   surfaces these phones individually; nobody paired them. Meanwhile Memeburn's writers evidently construct
   these pairings themselves, independent of any news trigger, which is exactly why they outperform
   everything reactive-news-driven in the brief.
   - This is now written into the skill rubric: actively construct comparison pairings from standalone
     phone candidates each day rather than waiting for a pre-packaged "vs" candidate.
   - **Open tension, needs Logan's call, not decided unilaterally here**: most of the winning devices
     (Honor, POCO, Realme, mid/low-tier Redmi) aren't sold in the US. The current rubric's "US relevance"
     scoring factor would push these down even though they're the proven top traffic driver. Either the
     real audience for phone-comparison content is more global than the stated US-audience target assumes,
     or there's a deliberate tradeoff to make. See Open Questions below.

**By category/format, this same 14-day window (Nov 24-Dec 7, 137 suggested, 25 published)** — much lower
than the 2026-11-20 pass, partly because topics suggested in the last few days haven't had time to be
written yet (publish-lag bias), partly a real drop: phone 79 suggested/11 published/**14% pickup**/avg
**226** pageviews (down hard from 42%/1,310 on 2026-11-20); ai 24/9/38%/132; crypto 14/3/21%/178; tech
20/2/10%/72. By format: comparison 14/3/21%/384 (down from 1,922); news 62/15/24%/127; explainer 52/5/10%/
221; listicle 6/2/33%/217. Treat the *pickup-rate* drop with caution (recency bias), but the *pageviews*
drop for matched articles is real and consistent with the site-wide seasonal trough above.

### 2026-12-09: Discover traffic collapse — what Google changed and what it means for Memeburn
Logan reported the drop is specifically **Google Discover** traffic (not visible in the GA4 sheet, which
doesn't split Discover out — confirm the exact drop date in Search Console's Discover report; it decides
which of the three changes below is the main cause). Research summary, sources at the end:

**Three Google changes in 2026 that each map onto Memeburn's content profile:**
1. **February 2026 Discover core update (Feb 5–27)** — Google's first Discover-only update. Stated goals
   (John Mueller, official blog): "showing users more locally relevant content from websites based in
   their country", "reducing sensational content and clickbait", "showing more in-depth, original, and
   timely content from websites with expertise in a given area", with expertise judged "on a
   topic-by-topic basis". Google acknowledged (via Search Engine Land) it "may reduce traffic for non-U.S.
   websites that publish news for a U.S. audience." **Memeburn is a South African site targeting US
   readers — the exact profile Google said would lose.** This is structural, not fixable by topic choice.
2. **November 2026 core update (Nov 10–24, visible ~Nov 13)** — Barry Adams: "Discover seems to have
   been impacted more than Search." Glenn Gabe's case studies: losers were scaled commodity content,
   AI-scored text, templated "FAQ" blocks, and the "Mt. AI" pattern (surge then crash); winners fixed UX,
   removed aggressive ads, had human-written content with interactive/multimedia. Memeburn's timeline
   fits: viral spike Nov 13–18 (38–52K/day), then a slide to below the Nov 1–10 baseline by Dec 4–7.
3. **Dec 4, 2026 — Discover "AI slop" eligibility gate** (Search Central Live Zurich slide, reported by
   SEJ/SERoundtable): Discover is now "aligned to Search signals that precisely target AI slop". Pipeline:
   Policy Compliance → Quality/EEAT → "Safe & Trusted" → Discover Eligible; a further image-quality branch
   where small thumbnails lower CTR. Example cards flagged: misleading content, low-value templated pages,
   generated product images. Framed as scaled low-value output, not AI authorship per se.

**Why Memeburn is exposed (from this profile's own data):**
- Volume/template: 11.6 posts/day, two writers at 5–8 articles/day each, a rigid 15-part structure
  (TL;DR, glossary, 5-question FAQ, conclusion-verdict) on every piece — the "templated, scaled" pattern
  the gate targets, regardless of whether a human wrote it.
- Comparisons without original testing: the SOP requires saying "not tested" when there's no hands-on;
  most comparisons are spec-sheet vs spec-sheet with heavy amzn.to links (353 in 90 days). Several 2026
  core-update analyses list "comparison/review sites without original testing" and "low information
  gain" among losers. (Note: these pieces earn via *Search* intent — "X vs Y" — not Discover, so they're
  the most insulated content Memeburn has; the fix is adding information gain, not dropping them.)
- Drive-by reactive picks: the brief has suggested FAA ground stops, media acquisitions, bank outages —
  thin rewrites of multi-outlet stories outside Memeburn's demonstrated expertise. Under topic-by-topic
  expertise scoring these actively dilute the beats where Memeburn is strong.
- Industry context: Chartbeat puts Discover referrals to publishers at −34% YoY; Reuters Institute −29%
  in the US. YouTube, X, Threads, People.com, CBS top US Discover (DiscoverSnoop, Nov 2026). Some of
  the drop is the whole category shrinking.

**What unaffected/recovering publishers have in common:** original reporting and hard news (The Times:
Discover up a third YoY on "original reporting, serious news"); concentrated topic expertise; human-
written, named-expert content; good page experience and no aggressive ads; large hero images
(≥1,200 px, 16:9, `max-image-preview:large`); locally relevant for their home market.

**Applied to the brief (now in the skill):** information gain required in every `angle`; drive-by
off-beat picks and pure rewrites skipped; Discover headline policy (no curiosity gaps/exaggeration);
depth over count; concentrate on phone where Memeburn's expertise reads; lean on Search-intent formats
(comparisons, how-to/what-is from `informational_keywords`) as the Discover hedge.

**Logan's answers (2026-12-09):**
- **Discover clicks fell from Dec 4** → the AI-slop eligibility gate is the main cause, not the November
  core update and not the February locality change. The fix is the shape of the output (templated,
  scaled, commodity), not timing or geography.
- **Stay on US Discover, no SA track.** The locality headwind is accepted; Memeburn has to out-compete
  US-based sites on originality and demonstrated expertise instead. The brief now favors
  "experience-able" picks (things writers can install/try/verify first-hand), formats that produce
  non-templated output by nature, and fewer picks when real angles are thin — see the skill's
  "Discover-safe picks".

**Three co-factors Logan raised (2026-12-09), checked:**
- **Favorites — confirmed.** Google announced Dec 1 that Favorites replaces Preferred Sources (Search)
  and Follow (Discover); existing follows auto-convert, and Google reports ~2x click-through from
  favorited sources but no guaranteed placement. If a meaningful share of Memeburn's Discover traffic
  came via the "Following" tab, the consolidation could have shifted it right in the Dec 1–4 window.
  Site-side action: make sure Memeburn has Google's "Add to favorites" link/button (older
  "Preferred Sources" buttons must be re-worded) and promote it — the cheapest Discover lever left.
- **Older content resurfacing — not confirmed as a December change.** No reporting found of a
  systematic shift; Google's docs only say older pages can surface when "still useful and relevant",
  and a Google paper (SDF, Aug 2026) describes actively *removing* stale stories. Treated as a
  personalized/occasional effect — but it points at a real lever: substantive refreshes of strong
  existing Memeburn articles can win Discover slots. The brief now suggests "refresh" picks when a new
  development lands on a subject Memeburn covered in the last 30 days (`memeburn_older_similar` in
  candidates; CI now fetches 30 days of Memeburn posts instead of 7).
- **December core update — CORRECTION 2026-12-21: it was running.** On Dec 16 Google's dashboard
  entry gave the actual release date as **Dec 2** ("may take up to 3 weeks", so through ~Dec 23), i.e.
  it started 14 days before Google said so, and the Dec 8–9 spam update ran inside it. The Dec 8
  "not started" reports were wrong. So the Dec 4 collapse sits inside the core update's first days,
  the same week as the Discover AI-slop gate slide — most likely the core update applying Discover's
  new quality/eligibility classification to the site.

**Volume — decided (Logan, 2026-12-09): 8 articles/day for the team**, down from 10–16. The brief now
targets 8 picks (`topics_per_brief: 8`), 10 only on a genuinely strong day.

**2026-12-21 (Logan): comparisons paused.** Discover traffic is now near zero (down from "sharply
reduced" on Dec 8) and Logan's hypothesis is the density of "vs" content — plausible under the Dec 4
gate, which filters scaled, templated output: the 28-day export showed the top 20 articles were 18
head-to-heads built on the same scaffold. Actions: `paused_formats: [comparison]` in
`config/settings.yaml`; `post_slack.py --validate` rejects the format and any "vs"/"versus"
working_title or headline; the skill's comparison-pairing and US-relevance-waiver guidance is marked
suspended; the phone ~70% share is filled with updates/how-tos, launches, leaks, deals and single-device
buying guidance instead. **Trade-off to watch**: comparisons earned mainly via Search intent, not
Discover — the GA4 sheet (Organic Search column) and Search Console should be checked in 2–3 weeks for
(a) whether Discover recovers and (b) how much Search traffic the pause costs. The `memeburn_older_similar`
refresh mechanism still applies to existing comparison URLs — updating a strong old head-to-head with
new facts is allowed; writing a new one is not.

### 2026-12-21: what the Search Console Discover chart shows (3 months, Sep 20 – Dec 20)
Logan shared the GSC Discover performance chart. Reading it:
- **Binary cutoff, not a slide.** Clicks and impressions go to a flat zero from ~Dec 4–5 and stay there
  through Dec 20 (~17 days). Impressions at zero means Discover stopped *serving* the site, not that
  readers stopped clicking — clicks and impressions overlap the whole period, so CTR never broke. That
  shape is an eligibility/classification threshold (the Dec 4 slide's "Safe & Trusted → Discover
  Eligible" gate), not a ranking demotion, which would taper. Kling Digital's analysis of the Nov 2026
  collapses draws the same cliff-vs-taper distinction (as a hypothesis — Google hasn't confirmed one).
- **Discover was never a floor, it was spikes.** Peaks of ~110K clicks/day (Oct 9–10, Oct 18–19, ~3.5M
  impressions), ~80K (Oct 4), ~60K (Oct 25–26), then ~45–50K (Nov 15, 19, 24) — with troughs of
  5–15K between them even in October. Those spikes line up with the viral budget-phone head-to-heads
  in the GA4 exports. A channel made of 5–6 one-day hits is exactly the kind that disappears when a
  classifier changes.
- **Discover was most of the site.** GA4 showed 52.7K total pageviews on Nov 18 while GSC shows
  ~45–50K Discover clicks on the adjacent days — Discover was plausibly 60–90% of all traffic. The
  earlier research threshold applies: above ~60% Discover share is a single point of failure, and it
  failed. Barry Adams (Dec 3, "Discover Zero"): treat Discover as bonus traffic, plan as if it doesn't
  exist, build loyalty (Favorites, newsletters, app).
- **Not alone.** Nov–Dec 2026 reports (Search Central Help Community, Reddit, Search Engine
  Roundtable) show news, food and lifestyle publishers in several countries going from 25K–200K
  daily Discover clicks to near zero within 24–48 hours. Some saw Discover return in week two; one had
  a partial rebound then relapsed; "many aren't back to where they were". Google's Discover trust &
  safety manager's only public line: publishers "need to adapt". No official recovery path exists.

**Remediation — in priority order**
1. *Diagnose in Search Console (Logan — can't be done from here):* (a) **Security & Manual Actions** —
   if there's a Discover content-policy action, that's the one case with a formal reconsideration path;
   (b) **Discover → Pages, dates Nov 20–Dec 4** — which URLs got the last impressions; if it's the "vs"
   pages, the density hypothesis is confirmed; (c) **Indexing → Pages** — did indexed count drop
   around Dec 2–4 (Discover needs indexed pages); (d) **Countries** — was Discover traffic US, or
   SA/India/elsewhere (decides where recovery is realistic under the Feb locality rule); (e) **Google
   News performance** — if Google News still serves the site, this isn't a policy ban, it's the
   Discover quality classifier; (f) export Discover → Pages (16 months available) into
   `knowledge/performance/` so outcomes can carry Discover clicks per URL.
2. *Site-level signals (a site-level gate needs site-level fixes):* done — volume 8/day, comparisons
   paused, information-gain required. Still needed — de-template (FAQ/glossary optional), author pages
   with real bios/photos/expertise and linked bylines, visible About/editorial-policy pages, ad density
   review, images ≥1,200 px 16:9 with `max-image-preview:large`, and **pruning**: consolidate the
   dozens of near-identical head-to-heads into fewer, deeper, updated ones (noindex or merge the thin
   ones). Pruning templated inventory is the fastest way to change what the classifier sees of the
   site as a whole; it's also where the spikes came from, so it's the hardest call.
3. *Distribution:* "Add to favorites" CTA; newsletter; keep Google News eligibility healthy.
4. *Expectations:* recovery, where reported, took weeks and was partial; US Discover is also
   structurally shrinking (YouTube, X, AI cards). The target is a stable Discover floor plus a Search
   base, not the 100K spike days. The brief already leans Search-durable; it must not drift back to
   chasing Discover virality.

**Still open:**
- Comparison pause exit criteria: what Discover level, and by when, re-enables comparisons — and whether
  they come back at a lower cadence (e.g. 1–2/day, each with first-hand testing) rather than as the
  default phone format.
- Template: the mandatory 15-part structure (TL;DR, glossary, 5-question FAQ on every piece) is the
  other half of the "scaled, templated" signature the Dec 4 gate filters. Lower volume helps; identical
  scaffolding on every article still reads as a template. Whether the FAQ/glossary blocks can become
  optional is a production decision the brief can't make.
- Technical check: confirm `max-image-preview:large` and ≥1,200 px 16:9 og:images site-wide, and
  review ad density — can't verify (memeburn.com blocks automated fetches).

Sources: Google Discover core update (developers.google.com/search/blog/2026/02/discover-core-update);
Google "Get on Discover" docs (developers.google.com/search/docs/appearance/google-discover); SEJ
"Google brings Search AI-slop signals to Discover" (Dec 4, 2026); SERoundtable Dec 7 recap; Barry
Adams, SEO for Journalism (Nov 30, 2026); Glenn Gabe, GSQi Nov 2026 core update case studies; Search
Engine Land, Feb 2026 Discover update complete; Chartbeat network report (Dec 7, 2026); DiscoverSnoop US
(Nov 2026); Rank Math Nov 2026 winners/losers.

## Angle playbook
- Every sampled headline/opening is USD- and US-carrier-framed with zero rand/ZA framing anywhere in the
  90-day sample (e.g. "$899", "Android Auto", "US carriers", "T-Mobile's Un-Carrier Pledge") — strongly
  confirms `beats.md`'s US-audience override is already how Memeburn actually writes, not just a stated
  intention.
- Headlines lead with the **quantified verdict**, not a neutral description: "Samsung Wins 4 of 7 Rounds,"
  "25% More Battery," "Is the Upgrade Worth It?," "$300 More." The comparison isn't just named — it's
  already scored in the headline.
- Openings are verdict-first, inverted-pyramid: state the conclusion in sentence one, then the date/source
  in sentence two. E.g. "The Chinese Xiaomi 18 Pro is worth its roughly $320 premium over the POCO F8 Pro
  only if cameras are your priority, because..." — the reader gets the answer before the background.
- This is the strongest, most consistent, most evidence-backed pattern in the whole archive — any
  `headline_options` and `angle` text Claude writes for phone-comparison picks should mirror it: name the
  two things being compared, and resolve the comparison with a number or a conditional ("worth it if...")
  rather than leaving it open.

## Headline style
- Median headline length: **71 characters**.
- Pattern frequency (90 days): straight-news (469), colon/split "X: Y" (399), price/launch (191),
  comparison (140), question (133), number/listicle (48), how-to (18), sa-localised (6 — essentially
  extinct, confirming the US-audience shift is real and not just a recent announcement).
- Colon/split is common beyond comparisons too: "ColorOS 17 on OnePlus 15: 3 Changes That Matter Before
  You Update."

## Article shape
- **This varies a lot by track, more than a single blended median suggests.** Overall median is 1,442
  words (p25 1,221, p75 1,735), but:
  - "...News" categories (reactive: News/Tech News/AI News/Crypto News) run **1,268–1,430 words median**
    — matches workflow.md's stated 1,100–1,600 body target closely.
  - "Tech"/"AI"/"Crypto" (no "News" suffix — the evergreen/comparison/listicle track) run far longer:
    **2,166–3,164 words mean**. The written SOP's 1,100–1,600 target undershoots what evergreen pieces
    actually run.
  - "X vs Y" comparison-titled posts: median **1,608 words**. "Best X" listicles: median **2,741 words**.
  - **Confirmed 2026-11-13**: comparison/listicle picks in the daily brief should carry an `est_words` of
    roughly **1,600–2,800**, not the ~450–800 used so far. Reactive news-format picks stay closer to
    workflow.md's 1,100–1,600.
- avg_h2 **7.3**, avg_images **5.1** per post.
- Top outbound domains: **amzn.to (353) + link.amazon (48)** — by far the most-linked destination across
  the whole archive, well ahead of any single news outlet, pointing to heavy affiliate/shopping-link use
  especially in deal/buying-guide content. Next: x.com (123, likely tweet embeds/official statements),
  **gsmarena.com (94)** and notebookcheck.net (41) as the dominant phone-spec primary sources, then
  official company sources (apple.com 37, openai.com 30, anthropic.com 25, samsung.com/news.samsung.com 38
  combined, blog.google 22) — consistent with workflow.md's "primary sources first" sourcing rule.
  Tech press (techcrunch.com 30, androidauthority.com 26, macrumors.com 28) and business/finance press
  (reuters.com 22, cnbc.com 22, finance.yahoo.com 26) both show up meaningfully, as the SOP's source
  hierarchy predicts.

## Publishing rhythm
- **Weekday**: fairly even across all 7 days (Thu 164 down to Tue 140) — this is effectively a 7-day/week
  operation, weekends (Sat 152, Sun 149) nearly as active as weekdays.
- **Hour of day**, converted from the raw SAST data to the writers' actual **GMT+7**: clear peaks around
  **9am** (92 posts), **1pm** (79), **5pm** (68), **8–9pm** (81/71), with a smaller cluster around 1am
  (58) — publishing happens in multiple waves through the day, not one single morning batch. The 9am
  GMT+7 peak lines up neatly with the brief landing at 7am and the 8am workday start.
- **Practical implication**: a `breaking` pick doesn't have to clear in the first hour of the workday to
  still be useful — there's real publishing activity through the afternoon and evening too.

## Resolved 2026-11-13 (confirmed by Logan)
- `topics_per_brief` → ~10/day, matching workflow.md and actual output (not the old 16 target).
- The outline-approval step is gone; posting the ranked brief to Slack for self-selection is the current
  flow.
- Vincee Cole / Marko Nguyen = Huy / Duy's actual bylines (exact pairing still unconfirmed, but doesn't
  block anything since both cover all beats equally).
- Comparison/listicle picks should carry `est_words` ~1,600–2,800, not ~450–800.
- The weekly GA4 sheet is a **live, standing source**, not a one-off snapshot — Logan updates it
  in place and won't re-share a new link each week. See `knowledge/performance/README.md` for the
  URL and the refresh steps (pull "Bài viết – 7 ngày" tab → CSV → rerun `track_outcomes.py`).

## Resolved 2026-12-08 (confirmed by Logan)
- US-relevance scoring is waived for phone **comparison** picks specifically, given the proven traffic from
  budget/mid-range pairings that often aren't sold in the US. Every other format/pick still follows the
  US-audience target.
- Added **PhoneArena** and **GizmoChina** to the daily crawl (`config/sources.yaml`) as a standing,
  automatic step — not a one-off — specifically to surface more budget/mid-range phone candidates for
  comparison pairing, run every day before the editorial pass like every other source.
- Claude should actively construct comparison pairings from standalone phone candidates (see skill's
  "Patterns that reliably pull traffic" section) rather than only using pre-packaged "vs" items.

## Open questions (still need Logan to confirm)
1. Which byline is Huy and which is Duy, specifically — Vincee Cole or Marko Nguyen? (Low priority: no
   beat-specific tagging depends on it since both cover every beat equally.)
2. `memeburn.com` returns HTTP 403 to automated WebFetch, so this profile couldn't verify inline
   source-crediting phrasing, CTA/related-article box patterns, or exact affiliate-link placement by
   reading a live page — only inferred from WP API metadata. If you want these confirmed, either paste in
   2–3 full article texts, or point to another access route.
3. "News" is applied to 78% of all posts as what looks like a default/parent tag alongside a more specific
   category — does it carry any independent editorial meaning Claude should weight, or is it purely
   structural?
4. ~~The proven #1 traffic driver right now is budget/mid-range phone comparisons... should phone
   comparisons be allowed to score well on a device with no US availability?~~ **Resolved 2026-12-08:**
   Logan confirmed yes — US-relevance is waived for the comparison format specifically, chasing the proven
   traffic. See `knowledge/process/beats.md`'s "Audience note" exception and the skill's rubric update.
5. ~~Search Console: on which date did Discover clicks fall?~~ **Resolved 2026-12-09: from Dec 4** —
   the AI-slop eligibility gate, not the November core update.
6. ~~Locality: accept the US-Discover loss or add an SA track?~~ **Resolved 2026-12-09: stay on US
   Discover, no SA track.** Locality headwind accepted; originality/expertise must carry.
7. ~~Volume: is 5–8 articles/writer/day negotiable?~~ **Resolved 2026-12-09: 8 articles/day for the
   team.** Still open: the mandatory 15-part template on every piece — can the FAQ/glossary blocks
   become optional so articles stop sharing identical scaffolding?
