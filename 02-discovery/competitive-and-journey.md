# Competitive Analysis & Journey Map (Module 2)

> **Module 2 · Lab 2, ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md`, part of your submission.
> Do the lab in the **Module 2 · Lab 2 Guide** (linked from the Module 2 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** The Loyal Viewer Who Walks Away: a long-tenured, heavy viewer (14 years on StreamLine) who opens the app intending to watch something.
- **Goal, what is this user ultimately trying to achieve?:** To go from opening the app to watching something they'll actually enjoy, without the evening turning into a search.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** They scroll for about twenty minutes across 15,000 titles, find "nothing I actually want", close the app without watching anything, and put on a DVD instead (UXR-01).
- **External tools, the outside platforms or tools the user is forced to use:** Their own DVD collection (UXR-01). Where the pattern ends: a competitor's weekly email with two hand-picked films, after cancelling StreamLine (UXR-04).
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1) Opens StreamLine intending to watch something. 2) Scrolls for about 20 minutes across 15,000 titles. 3) Decides there's "nothing I actually want" and closes the app without watching. 4) Goes back to a DVD they own, most likely a film they already know (inferred). 5) End state: cancels and lets a competitor's weekly email choose two films for them (UXR-04).
- **Core frustration, the exact moment the process feels most “broken”:** The process breaks down at the twenty-minute mark: the viewer has paid the full cost of searching, still has nothing to watch, and closes the app. The workaround that follows can't bring anything new, so choosing ends up meaning giving up on discovery.
- **The evidence, a specific quote or behavior from the research that proves this:** "I open the app, scroll for like twenty minutes, and close it without watching anything. There's 15,000 titles but nothing I actually want. I ended up going back to a DVD." (UXR-01, a heavy viewer of 14 years). And where it ends: "I cancelled last year. It became a warehouse… A competitor emails me two hand-picked films a week and I watch both." (UXR-04, a lapsed subscriber)
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** [journey-map.md](journey-map.md) (full map, with a diagram GitHub renders) and the one-page visual, live at https://sophiagalatoula-sys.github.io/ProductFundamentals_SG/02-discovery/journey-map.html (source: [journey-map.html](journey-map.html); image version: journey-map.png)

## Slide summary
- **Scenario:** StreamLine Spotlight (B2C). Strategy: Restore & curate.
- **Persona:** The Loyal Viewer Who Walks Away. They want an evening that ends in a film they enjoy, not a search.
- **Today's workaround:** scroll about 20 minutes, give up, put on a DVD; in the end, cancel and let a competitor's two weekly picks decide.
- **Future-state journey:** 1) Arrive: Spotlight first → no 20-minute scroll. 2) Choose: a curator's short reason → a confident decision in minutes. 3) Watch: press play tonight → the session ends in a film, not a DVD. 4) Return: Spotlight refreshes → the curation habit stays in StreamLine.
- **Competitive edge:** 1) Discovery instead of retreat (new films, not the DVD shelf). 2) Curation without leaving (a competitor's hand-picked appeal, inside the catalogue they already pay for). 3) A reason, not just a title.

## What the evidence does and doesn't show
- The persona is a composite from the course's StreamLine sample data (12 user-research notes, 10 bug reports): anchored in UXR-01, with UXR-04 as where the pattern ends. Two interviews show the two ends of the path (giving up for an evening, then cancelling); nothing in the data shows that one leads to the other.
- The interviews give outcomes, not step-by-step processes. Steps 4 and 5 of the process are partly inferred and should be checked in follow-up interviews.
- Stage 3 of the journey only works if playback, My List sync and resume position are reliable (BUG-1042 High, BUG-1058 Critical, BUG-1061 High).
- The journey covers loyal viewers who are drifting. Viewers who have already cancelled need a separate win-back entry point.

