# Roadmap, PRD & Prototype (Module 4)

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md`, part of your submission.
> Do the lab in the **Module 4 · Lab 1 Guide** (linked from the Module 4 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Lab 2 PRD sprint lands in `prd-and-prototype.md`.)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** Wanderers: 41% of the subscriber base, the lowest LTV ($8.40/month), 1.1 sessions a week, viewing mix 18% Curated / 61% Trending. They want an evening that ends in a film they enjoy.
- **Primary success metric (M3), your leading indicator:** Content searched then played, for Wanderers: from 34% to 41% (+7 pts). The lagging proof is Month 0→1 retention.
- **Moment of misery (M2), the specific friction blocking the goal:** They browse or search, find nothing worth choosing, and close the app without playing: "I open the app, scroll for like twenty minutes, and close it without watching anything. There's 15,000 titles but nothing I actually want." (UXR-01)
- **Guardrail metric (M3), what must not drop or break:** Power Users' sessions per week (4.8×).


## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):**
  - **A1 Spotlight Curated Rail:** it puts hand-picked films where Wanderers currently meet a Trending wall. It's the mechanism my M3 hypothesis bets on: lead them into Spotlight's curated picks.
  - **A2 "Why You'll Love This":** a reason to pick, at the moment they can't commit. It echoes my M1 value proposition ("a short reason to watch").


## Audit, override & decide
**Final scores** (the AI baseline came from a fresh LLM chat using the course's "Senior PM" prompt; Value = expected lift on searched-then-played, Effort = estimate, not yet sized by engineering. Quadrants follow the Roadmap Builder's rule: Value ≥ 4 = high, Effort ≤ 2 = low.)

| # | Feature | AI V/E | Final V/E | Quadrant | Lane | Rationale |
|---|---|---|---|---|---|---|
| A1 | Spotlight Curated Rail | 4 / 2 | 4 / 2 | Quick Win | **Now** | Replaces the Trending wall with a short, trusted set; Spotlight-exposed Wanderers churn 22 pts less. |
| A2 | "Why You'll Love This" reasons | 4 / 3 | 4 / **2** | Quick Win | **Now** | Descoped to curator-written lines on the A1 rail, always visible (no hover). |
| A6 | Spotlight Digest Email | 2 / 2 | **3** / 2 | Fill-In | **Next** | A Fill-In on score, placed in Next on evidence: UXR-04 watches both of a competitor's two emailed picks a week, and it targets the Month 0→1 leak. |
| A5 | Personalized Spotlight Queue | 4 / 5 | 4 / 5 | Major Project | **Next** | High value, but it needs an ML pipeline and Wanderers give little taste data (cold start). |
| A4 | Mood-Based Entry Point | 3 / 4 | 3 / 4 | Time Sinker | **Cut** | Adds another choice for people overwhelmed by choice; needs mood-tagging; a login step risks the guardrail. |
| A3 | Hidden Gem Badge | 2 / 1 | 2 / 1 | Fill-In | **Later** | Labels a title without giving a reason to pick it. |
| A9 | Advanced Filter Engine | 2 / 2 | 2 / 2 | Fill-In | **Later** | Helps people who already know what they want (mostly Power Users). |
| A7 | Curator Profiles | 2 / 4 | 2 / 4 | Time Sinker | **Cut** | Following asks for commitment from once-a-week visitors; A1 already carries curators' taste. |
| A8 | Watch Party (Spotlight) | 1 / 5 | 1 / 5 | Time Sinker | **Cut** | A Sales request unrelated to a solo viewer who can't choose; months of sync and chat work. |
| A10 | Offline Download | 1 / 5 | 1 / 5 | Time Sinker | **Cut** | A Sales request unrelated to the moment of misery; DRM and licensing cost. |

- **Where did you override the AI? (feature + old vs. new score + why):**
  - **A6 Spotlight Digest Email, Value 2 → 3, and lane Later → Next.** By the Builder's rule it stays a Fill-In (Value 3 isn't "high"), so the override changes its place on the roadmap, not its quadrant. The AI dismissed it because it happens outside the app. But the only behavioural proof of curation in my research is an email: a lapsed subscriber watches both of a competitor's two hand-picked films every week (UXR-04). M3 also shows Month 0→1 is the biggest retention leak, and Wanderers open the app only 1.1 times a week, so a trigger that brings them back matters. With curator-chosen picks it doesn't depend on A5.
  - **A2 "Why You'll Love This", Effort 3 → 2 (Major Project → Quick Win).** The AI was costing AI-written reasons on hover. I descoped it to one curator-written line per film on the A1 rail, always visible. That matches my M1 value proposition (human curators, a short reason), removes the risk of an AI inventing reasons, and works on TV and mobile, where there's no hover.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** No. It was already ruthless: Watch Party (A8) and Offline Download (A10), both from Sales, were scored Time Sinkers. The Engineering request, Advanced Filters (A9), was scored a Fill-In. None of the 12 interviews asks for group viewing, offline viewing or filters, so I kept those scores.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes, the Digest Email (A6). The cohort heatmap shows Month 0→1 is the single largest drop for every cohort (−32 to −37 pts without Spotlight). Wanderers come only 1.1 times a week, so most evenings there is no in-app moment for Spotlight to act on. An outside nudge with curated picks reaches them in between, and UXR-04 shows that pattern works.


## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:**
  - **A1 Spotlight Curated Rail:** shown to Wanderers on the homepage, in place of the Trending wall.
  - **A2 "Why You'll Love This":** a curator-written reason on every rail card.
  - Together they are the MVP of the moment of misery: a short set of films, each with a reason, at the point of choosing.
- **What I cut, and the “no” I’m protecting the scope from:**
  - Cut: A4 Mood-Based Entry Point, A7 Curator Profiles, A8 Watch Party, A10 Offline Download.
  - The "no" protects the sprint from Sales asks (group viewing, offline) that don't touch a solo viewer who can't choose, from social features that ask once-a-week visitors to commit, and from a mood picker that adds one more choice for people already overwhelmed by choice.
- **Prototype/roadmap screenshot link (paste into your deliverables):** roadmap.png (above). Clickable version: https://sophiagalatoula-sys.github.io/ProductFundamentals_SG/04-roadmap/roadmap.html. Both were generated with the course's "generate my roadmap" prompt in a fresh LLM chat, from the finalized table above.

  ## Open issues
- **The metric doesn't fully match the Now lane.** The primary metric is *searched* then played, but A1 serves people who *browse*. Either Spotlight picks also appear in search (for example, when a search finds nothing worth playing), or add browse-to-play as a second signal. Decide this when scoping A1 in Lab 2.
- **Guardrail:** show the rail to Wanderers, or below Continue Watching for everyone, so Power Users' 4.8 sessions a week aren't disturbed.
- **Scores are estimates.** Value is a reading of the research anchors, not measured impact. Effort hasn't been sized with engineering.
- **Curation capacity is assumed.** A1, A2 and A6 all need curators to pick films and write reasons every week; no source says StreamLine has them.


