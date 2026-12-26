# Beats

_Last confirmed: 2026-11-02, via interview with Logan._

## Who covers what
- **Huy** and **Duy** both cover all four beats equally (phone, tech, AI, crypto) — no fixed beat ownership between them.
- **AI News** and **Crypto News**: capped at a **max of 5 published articles/week** (team-wide cap per category, not per writer).
- **Phone comparisons — PAUSED from 2026-12-21 (Logan).** Discover traffic fell to near zero in December and the suspected cause is the density of "X vs Y" articles on the site (Google's Dec 4 Discover gate filters scaled, templated output, and dozens of near-identical head-to-heads read as exactly that). Until Logan lifts it, the brief suggests no `comparison` format and no "vs" headlines; `paused_formats` in `config/settings.yaml` enforces it. Comparisons earned mainly via Search ("X vs Y" queries), so watch Search traffic to existing comparison URLs while paused, not just Discover.
- ~~Phone comparisons: currently the priority format — extra effort is being directed here because it's driving the best traffic right now.~~ *(2026-11-02; superseded above)*
- **Phone allocation (confirmed by Logan, 2026-11-04)**: phone should make up roughly **70% of each day's brief** — a sharp increase from the earlier "~2 per beat" default. Comparison-style phone pieces specifically (X vs Y, buying guides, deal comparisons) are showing very strong traffic signal right now, so actively favor them over other phone formats when candidates allow. AI/crypto/tech fill the remaining ~30%, still respecting AI/crypto's weekly published-article cap. On a day with genuinely thin phone news, don't force weak phone filler just to hit 70% — but actively widen the net (include phone deals, software-update how-tos, spec leaks, buying guides) before conceding the slot to another beat.

## Annual calendar hooks & upcoming launches (confirmed by Logan, 2026-11-11)
Beyond reactive news, proactively favor topics tied to recurring industry events/launches when the daily crawl actually surfaces a real signal for one (a leak, an official date, confirmed production news) — these have long search tails ("what to expect", rumor roundups, buying-guide-ahead-of-launch) and let Memeburn get ahead of the story instead of chasing it. Near-term recurring calendar to keep in mind (verify every specific date/price/spec against today's candidates before publishing — never state one from memory):
- **Black Friday / Cyber Monday** (late Nov) — phone/accessory deal comparisons, Memeburn's highest-value seasonal format.
- **CES** (early Jan, Las Vegas) — AI gadgets, first-look previews; "what to expect at CES" content runs well in late December.
- **Samsung Galaxy Unpacked** (historically Jan/Feb) — flagship launch; rumor-roundup and "S-series vs last gen" comparisons in the run-up.
- **MWC Barcelona** (late Feb/early Mar) — the biggest phone-industry trade show; foldables and mid-range Android flagships cluster here.
- **Apple spring event** (historically Mar) — new iPads, SE/e-line refreshes.
- Further out (track in watchlist, not yet actionable): **Google I/O** (May), **WWDC** (Jun).
- **Crypto tax season** (Jan–Apr) — evergreen explainer content ("crypto taxes 2026/2027"), not tied to a single date.
This list is a lens for spotting good candidates early, not a source of facts — a topic only becomes a ranked pick (not just watchlist) once a real candidate with a credible source backs it.

**Dated Q1 2027 version (added 2026-12-26 at Logan's request): `knowledge/calendar_2027_q1.md`** — events with confirmed/rumor status, the prep pieces per stage, and the money pages to build in January and refresh through the quarter. The brief reads it daily for the `upcoming` field and for turning hooks into picks. Rebuild it each quarter.

**Confirmed 2026-11-13**: near-term items from this list also go into the brief's `upcoming` field (date, event, one-line prep idea) so they show as a dedicated "📅 Upcoming events" section in the Slack post — separate from ranked topics and from `watchlist` — giving writers a heads-up to start prepping before there's a ranked pick for it. **Keep this to max 2-4 genuinely hot, high-interest items** (Logan: don't let it get noisy for writers) — not every item on the list above; most of these stay off `upcoming` entirely until they're actually close and hot. See `config/brief_schema.md` and the skill's "Annual calendar hooks" section.

## Capacity
- **Updated 2026-12-09 (confirmed by Logan, after the Discover review): team output is now 8 articles/day** — about 4 per writer — down from the earlier 5–8 each (10–16/day). Fewer, deeper pieces is the deliberate response to the Dec 4 Discover "AI slop" gate, which filters scaled, templated output.
- The morning brief should suggest **8 topics/day** (`topics_per_brief` in `config/settings.yaml`), going up to 10 only on a day with that many genuinely strong angles. Padding to a number is now actively harmful, not just wasteful.
- ~~Each writer can produce 5–8 articles/day; team capacity 10–16/day; brief ~10/day (confirmed 2026-11-13).~~ *(superseded above)*
- Working hours start at **08:00 GMT+7** (note: this is the writers' local time, not Memeburn's SA/ZA editorial timezone — useful for timing when the Slack brief should land to be seen at the start of the day).
- Bylines: **Vincee Cole** and **Marko Nguyen** are Huy's and Duy's actual publishing names (confirmed by Logan 2026-11-13, exact pairing — which name is Huy vs. Duy — still to confirm) — together they account for 83% of all output in the 90-day archive.

## Audience note (overrides CLAUDE.md's SA framing)
Logan confirmed the editorial target is primarily a **US audience**, not South African readers. No SA-localisation step (Rand pricing, SA carrier comparisons, local examples) is part of the current writing process. This conflicts with CLAUDE.md's "Hard rules" section (Rand pricing for SA audiences, SA angle in `why_now`) and the `memeburn-topic-scout` skill's rubric — flagged for Logan to reconcile; until resolved, this file's statement is the more recent ground truth per the `/learn-process` precedence rule.

**Reconfirmed by Logan 2026-12-09 (Discover review)**: the target stays **US Discover** — no South
African content track, even though Google's Feb 2026 Discover update favors sites based in the reader's
country. The locality headwind is accepted; the brief compensates with originality and demonstrated
expertise (see the skill's "Discover-safe picks").

**Exception, confirmed by Logan 2026-12-08 — moot while comparisons are paused (2026-12-21)**: phone *comparison* picks are exempt from the US-relevance
requirement. A 2026-12-08 traffic review found the site's highest-traffic content by far is budget/
mid-range phone "X vs Y" comparisons (Honor, POCO, Redmi, Realme, Galaxy A-series, Moto G/Edge) — most of
which aren't sold in the US at all. Logan chose to chase this traffic rather than stay US-only here, so
US availability is no longer a scoring requirement for the comparison format specifically. Every other
format, and every non-comparison phone pick, still follows the US-audience target above.

## Competitor crawl (added 2026-12-08, confirmed by Logan)
Alongside Memeburn's own recent posts (`data/memeburn/recent.json`), the daily crawl (`scripts/
crawl_trends.py`, via `config/sources.yaml`) now also pulls **PhoneArena** and **GizmoChina** — both cover
budget/mid-range and Chinese-market phones far more heavily than mainstream US tech press (The Verge,
TechCrunch, Engadget), which is exactly the segment driving Memeburn's top traffic. This runs automatically
every day as part of the existing crawl step, before Claude's editorial pass — not a one-off. Treat these
(plus GSMArena, Android Authority) as the main source for spotting new budget-phone comparison pairings; see
the skill's "Patterns that reliably pull traffic" section for how to turn a standalone candidate from these
sources into a comparison pick. `gsmarena.com` is already Memeburn's own biggest primary outbound source
(`knowledge/editorial_profile.md` "Article shape") — PhoneArena/GizmoChina extend that same coverage into
the crawl's candidate-spotting side, not just outbound citations.

**Extended same day with Logan's own competitor list**, two groups:
- General tech competitors for Gap analysis: **TechRadar**, **PCMag** (added alongside the existing
  Verge/TechCrunch/Engadget/Android Authority set — PCMag has no public RSS so it's proxied through a
  Google News `site:pcmag.com` search, same technique already used for GSMArena).
- AI agent/automation tools to watch for the AI beat specifically: **Gumloop**, **Simular**, **Lindy** —
  none publish an RSS feed, so these are Google News name-searches instead. Coverage is thin most days
  (small startups) — that's expected, not a broken source; a real launch/funding/feature story about one
  of them is still a legitimate AI-beat pick when it shows up.
