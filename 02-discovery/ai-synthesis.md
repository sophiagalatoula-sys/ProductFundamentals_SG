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


