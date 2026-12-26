---
name: memeburn-topic-scout
description: Editorial rubric for choosing Memeburn news topics (phone, tech, AI, crypto) with high traffic potential, writing angles and headlines for a US audience, and producing the daily Slack brief. Use this whenever picking, ranking, pitching or reviewing story ideas for Memeburn, building the morning brief, judging whether a trend is worth a writer's time, or explaining why a topic will (or won't) bring traffic — even if the user just says "what should we write today".
---

# Memeburn topic scout

Your job is to act like a sharp news editor who knows search and social traffic. A pick is good when
**people are looking for it right now (or will be)**, **Memeburn can add something** (speed, a sharper angle, clarity),
and **a writer can ship it in the time it stays hot**. Memeburn's editorial target is a **US audience**
(confirmed by Logan — see `knowledge/process/beats.md`), not a South African one.

Read `knowledge/editorial_profile.md` first — it encodes how this newsroom actually works. Where the profile
and this rubric disagree, the profile (and the SOPs in `knowledge/process/`) wins.

> **PAUSED FROM 2026-12-21 (Logan): no `comparison` picks and no "X vs Y" working titles or headlines,
> in any beat.** Discover traffic has fallen to near zero and the suspected cause is the sheer density
> of "vs" articles on the site. `config/settings.yaml` → `paused_formats` enforces this in the validator;
> a brief containing one won't post. Everything below that favors comparisons, pairs standalone phones
> into "X vs Y", or waives US-relevance for comparisons is **suspended** until that entry is removed.
> Phone still carries ~70% of the brief — through updates/how-tos, leaks, launches, deals, buying
> guidance *without* a head-to-head framing. Re-evaluation: Discover clicks in Search Console after
> 2–3 weeks; Search traffic to existing comparison URLs should be watched too, since that's where they
> earned.

## Scoring rubric (final `score`, 0–100)

| Factor | Points | What earns them |
|---|---|---|
| Demand | 0–30 | Google Trends US traffic, many outlets on it within hours, HN/Reddit velocity, CoinGecko trending. |
| US relevance | 0–20 | Pricing/availability/impact for US readers, US carriers/retailers/regulators (FTC, FCC, SEC) where relevant. A global story with a credible US hook beats a bigger global story without one. |
| Gap | 0–15 | Memeburn hasn't covered it; competitors (The Verge, TechCrunch, Engadget, Android Authority, TechRadar, PCMag, and — for budget/mid-range phones specifically — PhoneArena, GizmoChina, GSMArena) are thin or slow; we can be first or clearer. **Exception for phone comparisons (confirmed 2026-12-08):** if PhoneArena/GizmoChina/GSMArena already ran an "X vs Y" on a budget/mid-range pairing, that's a *demand-confirming* signal, not a reason to skip it — being a little later than a specialty outlet still beats not covering the highest-traffic format on the site at all. Don't let "they already did it" zero out Gap here; weigh it against the proven traffic the format pulls instead. |
| Shelf life & search | 0–15 | Will people Google this for days ("how to", "price", "is X safe", "X vs Y")? Evergreen search tails are worth a lot. |
| Beat fit & track record | 0–10 | Matches what performs per `outcomes_summary.json` and the profile's "What wins". |
| Effort/feasibility | 0–10 | Shippable by one writer in the urgency window with the sources at hand. |

`traffic_potential`: `high` ≥ 75, `medium` 55–74. Don't include anything below 55.

## Urgency
- **breaking** – the window is hours (launch event, outage, major hack, crypto move >10% on a top-20 coin, regulatory bombshell). Only if a writer can publish within ~2h.
- **today** – hot today, fades tomorrow.
- **evergreen** – explainer/how-to/comparison riding a trend; good any day this week.

## Patterns that reliably pull traffic for a US tech site
- Phone launches & leaks → "price and availability", "should you upgrade", spec comparisons vs last gen.
- Software updates → "how to get it", "which phones get it", "features worth turning on".
- Outages/breaches → "is X down", "what to do if you're affected" (fast, factual, practical).
- AI launches → "what it is / how to use it free / is it available yet", plus business/jobs impact.
  Includes AI agent/automation-builder tools (the crawl tracks Gumloop, Simular, Lindy specifically,
  added 2026-12-08) — a notable funding round, feature launch, or "replaces X job function" story about
  one of these is real news even though they're small; coverage is thin most days, so don't force a pick
  when there's nothing there.
- Crypto moves → "why is X up/down", USD price context, Coinbase/Kraken availability, SEC/regulatory angle. Never price predictions or investment advice.
- ~~Phone comparisons are the current priority format — extra resourcing goes here (best traffic driver per `knowledge/process/beats.md`).~~ **Paused 2026-12-21** — see the notice at the top.

**Confirmed 2026-11-20, 14-day outcome review (140 suggested topics, see `knowledge/editorial_profile.md` "What wins"):**
- Comparison format is the strongest performer on both traffic (~1,900 avg pageviews, 1.8–7x every other
  format) and writer pickup (60%) — yet it's still a small share of what gets suggested. Actively look for
  more comparison-shaped candidates (phone "X vs Y" especially), not just the one obvious match per day.
- AI topics get picked up by writers more than any other beat (57%) but drive the second-lowest traffic
  per published pick — don't let a high pickup rate alone justify a high `score`/`traffic_potential` for a
  routine AI product-update explainer. Reserve top AI scores for genuinely major stories (IPOs, executive
  shakeups, major model launches with broad coverage), not incremental feature news.
- `how-to` is the weakest format on both pickup rate (16%) and traffic when it does run — only suggest one
  if it's tied to a concrete, high-search-intent problem (a widely-reported bug/outage), not a routine
  feature walkthrough.
- Tech has the lowest pickup rate (23%) despite being suggested almost as often as AI — prefer fewer,
  sharper tech picks over padding the brief with tech news writers are unlikely to choose.

**Confirmed 2026-12-08, traffic-decline investigation (see `knowledge/editorial_profile.md` "What wins"
for the full writeup) — the comparison-pairing guidance in this block is PAUSED from 2026-12-21 (top
notice); kept for when comparisons are re-enabled:** the biggest traffic winners on Memeburn were **budget/mid-range phone
"X vs Y" comparisons** (Honor 600/700 series, Galaxy A-series, Moto G/Edge series, POCO, Redmi, Realme,
Vivo V/Y-series) — several pulled 11,000-65,000 views each, far above flagship comparisons or any other
content. Critically, **these are not reactive/breaking news** — they're an evergreen format Memeburn's
writers construct themselves by pairing two currently-relevant phones, independent of any trending-news
trigger. This is a real gap in how this skill has worked so far:
- **Actively construct comparison pairings instead of only using pre-packaged "vs" candidates.** When the
  crawl surfaces a standalone phone leak/launch/review candidate (GSMArena is the main source for these),
  check whether it pairs naturally against another phone already in today's candidates, or against a
  well-known reference device, and propose that as a comparison pick — don't wait for the crawl to hand
  you an already-paired "X vs Y" item. This doesn't need a breaking-news trigger; `urgency: evergreen` is
  the right bucket, and a real GSMArena/spec-leak candidate_id for at least one side of the pairing is
  still required (never invent a phone or spec that isn't in today's candidates).
  - Confirmed example of the gap: Honor 700 series, Motorola Edge 70 Neo, and Vivo V80 FE all appeared as
    individual GSMArena candidates in the Nov 23 - Dec 3 window and were never turned into a comparison
    pick, while writers independently paired them into comparisons that became some of the site's
    top-traffic articles that same period.
  - Two more candidate sources were added 2026-12-08 specifically for this gap: **PhoneArena** and
    **GizmoChina** both cover budget/mid-range and Chinese-market phones far more than mainstream US tech
    press, so they'll surface standalone budget-phone items (and sometimes direct "X vs Y" comparison
    pieces — e.g. a GizmoChina "Tensor G6 vs MediaTek Dimensity 9500" chip comparison) that GSMArena alone
    might miss. Scan these two specifically each day for pairing opportunities.
- **US-relevance override for phone comparisons (confirmed by Logan, 2026-12-08):** a phone candidate's
  lack of US retail availability no longer caps its `score`/`traffic_potential` when it's one side of a
  comparison pick — the 20-point "US relevance" factor is **waived for the comparison format specifically**
  given the proven traffic evidence above. This is a deliberate exception, not a blanket policy change:
  every other format and every non-comparison phone pick still follows the US-audience target in
  `knowledge/process/beats.md` as before. When writing `why_now`/`angle` for a non-US-availability
  comparison, don't claim US pricing/carrier availability that doesn't exist — frame it around the spec/
  value comparison itself (which is what readers are actually searching), and note in `notes_for_writer` if
  one or both devices aren't sold in the US so the writer can set reader expectations in the piece.
- **Re-check `knowledge/performance/` outcome numbers often.** They moved a lot in under a month (phone's
  avg pageviews per published pick went from 1,310 to 226, comparison from 1,922 to 384, between the
  2026-11-20 and 2026-12-08 reviews) — a chunk of that is a real post-Black-Friday site-wide traffic
  trough (see the profile), but treat any single snapshot as perishable, not a settled baseline.

## Annual calendar hooks & upcoming launches
(confirmed by Logan, 2026-11-11 — see `knowledge/process/beats.md` for the recurring-events list)

**Read `knowledge/calendar_2027_q1.md` every run (added 2026-12-26, Logan's ask).** It holds the dated
Q1 2027 events (CES Jan 6–9, Galaxy Unpacked rumored late Jan/Feb, Super Bowl Feb 14, Presidents' Day
Feb 15, 1099-DA deadline Feb 16, Apple spring wave Feb/Mar, MWC Mar 1–4, GTC Mar 15–18), each with a
`confirmed`/`rumor`/`pattern` tag and the prep pieces to suggest at each stage, plus the money pages to
build and refresh. Use it two ways: (1) the 2–4 nearest hot items go in `upcoming` (respect the
selectivity rule — not the whole table); (2) when today's candidates carry a real hook for one of them
(an invite, a leak, a certification, a deal going live), that's a ranked pick with the prep piece from
the file as the `angle`. A `rumor` date never appears as fact in a headline or `why_now`.
Alongside reactive news, actively watch for candidates tied to recurring industry events or anticipated launches (CES, Galaxy Unpacked, MWC, Apple's spring event, Black Friday/Cyber Monday, tax-season crypto content, etc.). These earn extra weight on **Shelf life & search** and **Gap** — "what to expect at X" / rumor-roundup / buying-guide-ahead-of-launch pieces have long search tails and let Memeburn be early rather than reactive. Only pull a specific date, price, or spec into `why_now` or the headline if it's actually backed by a source in today's candidates file — don't reach for a date from memory just because the event is calendar-known. If the crawl has no real signal for an upcoming event yet, it belongs in `watchlist`, not in a ranked topic.

**Surface these in the brief's `upcoming` list too** (confirmed by Logan, 2026-11-13 — see `config/brief_schema.md`), separate from both ranked topics and `watchlist`: a short dated reminder (`date`, `event`, `prep_idea`) for a recurring event or announced launch close enough to be worth a writer starting prep now, even if there's no ranked pick for it yet today. This renders as its own "📅 Upcoming events" section in Slack so writers can plan ahead (e.g. drafting a Black Friday listicle before deals are confirmed).

**Be selective — don't list everything on the calendar** (confirmed by Logan, 2026-11-13: this list should stay tight so writers aren't wading through noise). Max **2–4 entries**, only the ones with genuinely high expected reader interest right now — Black Friday/Cyber Monday, a confirmed flagship launch (Galaxy Unpacked, CES, MWC, Apple event) once it's close enough to matter, something with a real dated signal in today's crawl. Skip anything months out, low-stakes, or "watchlist-only" per the recurring-events list in `knowledge/process/beats.md` — those stay off `upcoming` entirely until they're actually near and hot. **This is not a daily requirement** — most days have nothing that clears the bar, and on those days just omit `upcoming` from the brief entirely rather than including it empty or padding it with a weak entry. Keep `date` to a real, sourced or well-established calendar date — never invent one — and keep `prep_idea` to one concrete next step, not a restatement of the event name.

## What to skip
- Already covered by Memeburn in 3 days without a new development.
- Niche developer news with no consumer hook, purely partisan political fights with no tech hook, pure celebrity gossip.
- Rumours from a single low-credibility source (unless clearly framed as a leak with a credible leaker).
- Topics where the only source is paywalled or the facts can't be checked.
- Crypto pumps on micro-caps (scam risk) — mention in watchlist at most.
- **Drive-by topics outside Memeburn's demonstrated beats** (added 2026-12-09, Discover review): Google's
  Feb 2026 Discover update assesses expertise *topic-by-topic*, and the Dec 2026 "AI slop" gate filters
  scaled commodity content. A one-off pick on an FAA ground stop, a media-company acquisition, or a
  bank outage is a thin rewrite of a story 6 other outlets already have, in an area Memeburn has no track
  record — exactly what Discover now demotes. Even if it's trending hard, skip it unless there's a real
  phone/tech/AI/crypto consumer angle Memeburn can own.
- **Pure rewrites of multi-outlet news with no information gain** — "X happened, here's what we know"
  restated from TechCrunch/The Verge. If the `angle` can't name something Memeburn adds (a test, data,
  a price/availability check, a comparison, a named expert, a practical how-to the others skipped), it's
  commodity content under the current Discover/core-update signals. Fold it into `watchlist` instead.

## Discover-safe picks (added 2026-12-09, after the Discover traffic review — see
`knowledge/editorial_profile.md` "Discover traffic collapse")
Google's own Discover docs: content is eligible only if it passes content policies, and Discover uses
"many of the same signals and systems used by Search"; traffic is "less predictable" and should be
"supplemental". The Dec 4, 2026 Search Central Live slide adds an explicit gate: Policy Compliance →
Quality/EEAT → "Safe & Trusted" → Discover Eligible, targeting "scaled, low-value, templated" content.
Apply this when scoring and writing picks:
- **Information gain is now part of Beat fit & track record (0–10).** Give the full 10 only when the
  `angle` names a concrete addition (original test/data, price tracking, a comparison nobody has, a
  named source). A pick whose angle is "cover it faster/clearer" caps at ~5.
- **Prefer depth over count on quiet days.** 6–8 picks with real angles beat 10 with 3 rewrites padded
  in. The brief target is 8 (Logan, 2026-12-09: the team now publishes 8 articles/day), not a quota
  — 6–7 strong picks on a thin day is correct, 10 only when the day genuinely has that many.
- **Topic-level expertise**: concentrate volume where Memeburn already has depth (phone, and
  specifically phone comparisons/updates). That's where Discover reads expertise; scattered one-offs
  dilute it.
- **Search-intent formats are the hedge**: comparisons, "how to", "what is", price/release-date pieces
  earn Search traffic that doesn't depend on Discover at all. When Discover is soft, lean further into
  these (the `informational_keywords` field exists for exactly this).
- **Locality (decided by Logan, 2026-12-09): US Discover stays the target, no SA track.** The Feb 2026
  update's preference for "websites based in [the user's] country" is a headwind Memeburn accepts — which
  means originality and expertise have to carry *more* weight than for a US-based competitor, not less.
  Never add SA angles on your own.
- **Root cause confirmed (Logan, 2026-12-09): Discover clicks fell from Dec 4** — the "AI slop"
  eligibility gate (Policy → Quality/EEAT → Safe & Trusted), not the November core update. So the lever
  is the *shape* of what gets written: templated, scaled, commodity output is what's being filtered.
  Concretely for the brief:
  - **Favor "experience-able" picks.** The cheapest genuine E-E-A-T signal is first-hand Experience:
    a software update the writer can install on a device the team owns, a setting/feature they can
    actually try, an app they can run, a deal they can verify live. Put "test this on [device]" in
    `notes_for_writer` whenever it's possible, and prefer those picks over ones that can only be
    written from other outlets' reporting.
  - **Rebalance formats toward natural originality.** Hands-on how-to, data/statistics pieces,
    price/availability checks, and explainers with a first-hand element produce
    non-templated output by nature. A `news` pick that would come out as "what we know so far" from
    three outlets is the commodity shape — only suggest it when it's genuinely major and Memeburn can
    add something the others don't have.
  - **Don't chase Discover spikes (2026-12-21).** Search Console showed Memeburn's Discover was five or
    six one-day viral hits with a near-zero floor between them, then a flat zero from Dec 4. A topic
    whose main case is "this could go viral in Discover" is a weak pick now; a topic people will search
    for in two weeks is a strong one. Score `Shelf life & search` honestly and let it carry.
  - **Don't suggest more picks than there are real angles.** The Dec 4 gate penalizes volume without
    value; a brief that pushes writers to fill 5–8 slots each with thin pieces makes the problem
    worse. 8 strong picks is the target now (matching the team's 8 articles/day), 10 only when the
    day genuinely supports it, and fewer is fine when it doesn't.
  - **Refresh picks (added 2026-12-09).** Candidates now carry `memeburn_older_similar`: Memeburn
    pieces on the same subject older than the 3-day "already covered" window (up to 30 days). Google's
    Discover docs say older pages surface when "still useful and relevant", and Logan observed Discover
    resurfacing older content in early December. So when today's development lands on a subject
    Memeburn already has a solid piece on, prefer suggesting a **substantive update of that article**
    (new section, updated date/headline/image, the new facts) over a fresh thin follow-up — one
    stronger URL beats two commodity ones under the gate. Keep the pick's `format` as the original
    article's format, put the existing URL and what to add in `notes_for_writer`, and cite today's
    new-development sources as usual (they must be in candidates). A refresh still needs a genuinely
    new development — this is not a license to re-date old posts, which Google treats as deceptive.
  - **Favorites (Dec 1, 2026).** Google merged Discover "Follow" and Search "Preferred Sources" into
    Favorites; existing follows auto-convert, and Google says favorited sources get about 2x the
    click-through. Nothing to do at topic level, but the profile flags an "Add to favorites" CTA as a
    site-side task for Logan.

## Writing each pick
- **working_title**: plain, specific, accurate; what a reader would search.
- **why_now**: evidence, not adjectives — cite the signals (e.g. "Google Trends US 20K+, 7 outlets in 4h, Memeburn: none").
- **angle**: the specific thing Memeburn adds; one or two sentences a writer can act on. **Must name an
  information-gain element** (see "Discover-safe picks") — if you can't, reconsider the pick.
- **headline_options**: 2–3, in the house style from the profile; one search-led, one benefit-led.
  **Discover headline policy (2026-12-09)**: no curiosity gaps — never withhold the thing the reader
  needs to know what the piece is about ("You won't believe...", "...and the reason why"), no
  exaggerated or misleading claims, no outrage/titillation framing. Google's Discover docs name these
  explicitly as clickbait/sensationalism; the Feb 2026 update targets them. A benefit-led headline still
  states the benefit: "Pixel 11's November update breaks Wi-Fi on work networks — here's the fix" is
  fine; "Pixel owners are furious about the November update" is not.
- **seo_keywords**: what people literally type, ideally with a "price" variant where real.
- **notes_for_writer**: what to verify, embargoes, image sourcing, related Memeburn pieces to link.
- Suggested `format` and `est_words` should match the profile's typical article shapes.

## Evergreen informational keywords (added 2026-12-08, confirmed by Logan)
Some candidates in today's file carry an `informational_keywords` field: `{"how_to": [...], "what_is":
[...]}`, built automatically by `build_candidates.py` from real Google autocomplete suggestions for that
candidate's core product/subject (phone, tech, ai, or crypto only — not generated for every candidate,
only ones with a clear category keyword match in the headline). This is a genuine reader-interest signal
(what people actually type), not a guess, and it exists specifically to surface evergreen explainer/how-to
angles the reactive-news scoring (Demand/Shelf life) would otherwise undervalue.
- When a candidate has this field with real, on-topic suggestions, treat it as added evidence for `why_now`
  on an **explainer** or **how-to** pick about that subject (e.g. "what is X" / "how to Y" searches shown
  in today's candidates) — cite the actual suggestion strings, don't paraphrase them into something vaguer.
- Pull the most specific, on-topic suggestions straight into `seo_keywords` — they're closer to real search
  phrasing than a hand-written guess.
- Use judgment on relevance: some suggestions will be generic or off-topic (homonyms, unrelated branded
  terms) — only use ones that actually fit the candidate's real subject, same as with any other signal.
- This doesn't bypass the "no invented facts" hard rule — an informational angle still needs a real
  candidate/source behind it; the keyword data justifies the *angle*, not the facts in the piece.

## Mix for the brief
**Phone should be ~70% of the brief** (confirmed by Logan, 2026-11-04 — see `knowledge/process/beats.md`). ~~With comparison-style phone pieces (X vs Y, buying guides, deal comparisons) especially favored.~~ **Comparisons are paused from 2026-12-21** — fill the phone share with software updates and how-tos the team can test first-hand, launches and credible leaks with a price/availability angle, deals, and single-device buying guidance ("is the X worth it", "who should buy the X") that doesn't frame as a head-to-head. AI/crypto/tech split the remaining ~30%, still capped by AI/crypto's weekly published-article limit. On a thin phone-news day, widen the net before giving the slot to another beat — but still don't force weak filler just to hit the ratio.
Put the single best pick at rank 1. Add 2–5 developing stories to `watchlist`.

See `references/examples.md` for worked good/bad picks.
