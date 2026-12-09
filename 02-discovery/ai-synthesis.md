# AI Synthesis, Product Health & Insights Summary (Module 2)

> **Module 2 · Lab 1.** Repo file `02-discovery/ai-synthesis.md`, part of your submission.
> Do the lab in the **Module 2 · Lab 1 Guide** (linked from the Module 2 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It is supporting work for your `competitive-and-journey.md`, which builds on it.

## Responses
- **Moment of misery / red flag #1 (e.g., "user gave up after 3 tries"):** UXR-01 · Priya, a 14-year heavy viewer, scrolls for about twenty minutes, closes the app without watching anything, and goes back to a DVD. 15,000 titles, "nothing I actually want". This is A2 in one sentence: the library isn't the problem, choosing is.
- **Moment of misery / red flag #2:** UXR-04 · Tom cancelled last year: "it became a warehouse". A competitor now emails him two hand-picked films a week, and he watches both. It's the only churn in the data, and it's the only place someone *acts* on curation rather than just asking for it (A1 + A3).
- **Moment of misery / red flag #3:** UXR-06 + BUG-1058 (Critical) · Ken saved a film on his phone, opened the TV app at home, and it was gone: "I never found it again." My List doesn't sync between mobile and TV: 340+ support tickets this quarter. A technical red flag against my framing: here the viewer *had* decided, and StreamLine lost the decision. Curation can't fix that.

- **Product Health & Insights Summary (the AI's output):** see the full output below.
- **Did the AI catch the specific moment of misery / pain point you found in Step 1?:** Yes, all three. Priya is the first bullet of its top theme ("Decision paralysis", which it rated Critical). Ken's sync failure is Critical with the 340+ tickets. Tom is cited in the executive summary as "at least one documented cancellation". The order is sensible too: it puts Discovery & Choice Overload first and says fixing stability "won't be enough".
- **Did it smooth over a critical frustration into a generic bullet point?:** Yes, Tom. His story is the only evidence of a paying customer lost to a curated competitor, and it's the one place curation shows up as *behaviour* (he watches both films). The summary flattens it to "a competitor's curated email" inside two bullets, and drops "I watch both". The emotional side also thins out: the focus group's anxiety becomes part of "decision paralysis", and Dana muting her whole TV five times in one session is a Medium.
- **Did the AI try to suggest features or a roadmap despite the constraints?:** No roadmap or recommendations section. But it leans that way in two places. "No human curation" is listed as a pain point: that's a solution (the one I'm proposing) written as a problem. And "fixing stability is necessary but won't be enough" is a prioritisation call, which the prompt left to the PM.
- **Logic leak / hallucination #1 (e.g., "AI suggested a new search bar feature, roadmap leak"):** It invents severity for interview-only themes. "Decision paralysis" is rated **Critical**, above the watchlist bug with 340+ tickets, on the strength of three quotes. It does mark these as "(assessed)", which is honest, but 12 sample notes can't tell us how often this happens. The severity is its judgement, not the data's.
- **Logic leak / hallucination #2:** It states things the data doesn't contain: "multi-device viewing is a core behaviour" and the Smart TV app is "the main viewing surface". Two notes mention switching devices and three bugs are TV-specific; nothing gives usage shares by device. It also says the issues are "already driving disengagement", a causal claim that 12 notes can suggest but not show.


### Executive Summary

The platform has real reliability gaps: playback failures on Smart TVs, a broken watchlist sync (340+ support tickets this quarter) and lost resume positions all interrupt viewing sessions. The research shows a bigger problem, though. Even when the product works as designed, users are overwhelmed by the catalogue, distrust the recommendations, and often leave without watching anything. Fixing stability is necessary but won't be enough: the product's main value promise, helping people find something worth watching, is currently not delivered, and this is already driving disengagement and at least one documented cancellation (UXR-04).

### Thematic Synthesis

#### 1. Discovery & Choice Overload

This is the most widespread theme in the research. Users describe the catalogue as a "warehouse" where more titles do not lead to better evenings. Too much choice produces long browsing sessions that end with nothing watched, fallback to familiar content, or a switch to other options (a DVD, a competitor's curated email). The issue is emotional as well as functional: older participants report anxiety, and several users explicitly ask for someone to "just tell me what's good tonight." Users also have no way to browse by mood or occasion, which is how many of them think about what to watch.

- **Decision paralysis.** Users browse for long periods and then leave without watching; linked directly to substitution and cancellation (UXR-01, UXR-04, UXR-12). **Critical** *(assessed)*
- **Discovery feels like effort, so users fall back on re-watching familiar titles.** This lowers engagement with the wider catalogue (UXR-03). **High** *(assessed)*
- **No way to browse by mood or occasion.** The home screen is dominated by "loud and new" content, which leaves quieter tastes unserved (UXR-09). **High** *(assessed)*
- **Search fails on descriptive queries.** Only exact-title matching works, so users who can describe what they want but can't name a title are stranded (UXR-07, BUG-1080). **Medium.** The interview evidence suggests the user impact may be higher than this severity implies.

#### 2. Algorithmic Curation & Trust

Users see the recommendation engine as narrow and self-serving. The "Because you watched" logic reduces a viewer to a single genre signal and returns near-duplicate titles from the same franchise. Beyond relevance, users question why the system recommends what it does: they believe it is built to keep them scrolling, not to help them find something good. Several users compare it unfavourably with human recommendations from friends, editorial curators, or a competitor's hand-picked selection.

- **Low-diversity, repetitive recommendations.** The "Because you watched" row over-indexes on franchise and genre (UXR-02, BUG-1091). **High**
- **Users distrust algorithmic intent.** They see recommendations as engagement-driven, not value-driven (UXR-10). **High** *(assessed)*
- **No human curation.** There is no "hidden gem" or editorial layer, and users name this as a reason they prefer competitors or offline alternatives (UXR-02, UXR-04, UXR-12). **High** *(assessed)*

#### 3. Platform Sync & Cross-Device Continuity

Multi-device viewing is a core behaviour (mobile on the go, tablet, TV at home), but the account state does not reliably follow the user between devices. The result is lost intent: titles saved on one device can't be found on another, and partially watched content restarts from the beginning. Users don't treat these as small annoyances. They report never finding the title again or never finishing it, so a sync failure ends the viewing intent entirely.

- **Watchlist ("My List") does not sync between mobile and TV.** 340+ support tickets this quarter (UXR-06, BUG-1058). **Critical**
- **Resume position is not saved across devices.** Titles restart at 0:00; this is the top driver of "couldn't finish" complaints (UXR-11, BUG-1061). **High**

#### 4. Technical Stability & Performance

Stability issues are concentrated on the Smart TV app, the main viewing surface. Buffering failures that return users to the home screen are reproducible and cause users to switch to other apps. Slow cold-start on older TVs adds friction before a session even begins, and shapes the impression that the app is "slow".

- **Playback drops to the home screen after about 60s of buffering** on Samsung Tizen 2021+ (repro 7/10). Users report switching to other apps (UXR-08, BUG-1042). **High**
- **Cold-start time on older TVs averages 11s,** so users perceive the app as slow to open (BUG-1110). **Medium**

#### 5. Playback Controls & Sensory Experience

Autoplay is meant to help discovery, but it gets in the way. Trailers play at full volume regardless of the user's last setting, and autoplay can't be turned off. Users are taking workarounds such as muting the whole TV, which shows a lack of user control over the browsing environment.

- **Autoplay trailers play at full volume, ignoring the user's last setting, and autoplay can't be disabled** (UXR-05, BUG-1077). **Medium**

---

**Minor Technical Debt (Low):** Subtitle timing drifts about 2s out of sync on titles over 90 minutes (BUG-1099, intermittent). Cover-art thumbnails fail to load on slow connections (BUG-1104). Finished titles stay in Continue Watching for up to 48h (BUG-1121).

