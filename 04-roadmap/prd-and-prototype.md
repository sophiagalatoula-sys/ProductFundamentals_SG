# PRD & Prototype Sprint (Module 4)

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md`, part of your submission.
> Do the lab in the **Module 4 · Lab 2 Guide** (linked from the Module 4 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It deepens the top feature from your `roadmap-prd-prototype.md`.

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** **A1 Spotlight Curated Rail, with A2's curator line inside.** For Wanderers on mobile, a hand-picked row replaces the Trending wall at the top of the homepage. Every card carries one curator-written "Why You'll Love This" line, always visible, so they can pick a film and press play instead of scrolling and giving up.
- **My finalized Must-Haves (after overriding the AI):**
  1. Only Wanderers see the rail. Power Users and everyone else keep today's homepage, which also protects the guardrail (Power User sessions per week, 4.8×).
  2. The rail replaces the Trending wall as the first homepage row. It isn't one more row further down.
  3. A fixed, hand-picked set of films, every title playable in the user's region.
  4. Each card shows poster, title and the curator's reason, always visible: no hover, no AI-written text.
  5. A simple config file (title ID, reason, character limit) supplies the list. Not a CMS.
  - **Launch gate (not a Must, but we don't ship without it):** a randomized Wanderer holdout that keeps the Trending wall, plus tracking for rail impression → card tap → play start and Power User sessions per week from day one. Without the holdout, the 22-point lower churn of Spotlight-exposed Wanderers stays a correlation.
  - **Metric:** the initiative goal stays "content searched then played" for Wanderers, 34% → 41%. Because the rail is a browse path, not search, the feature also gets its own leading metric, **Spotlight rail card → play**. Its baseline is unknown and will be measured against the holdout.
- **What I demoted from Must → Should/Won’t, and why:**
  - **One-tap playback → Should.** Sprint 1 reuses the existing title page and its Play button (card → title page → Play, two taps). Building direct playback from the card is new work for 2 engineers in 3 weeks, and the second tap is on a screen that already works.
  - **TV and web → Won't (now).** Sprint 1 is mobile only, the base the 34% figure was measured on.
  - **Moved out of Must by the rule** ("if removing it still lets a Wanderer pick a film and press play, it's not a Must"): fallback to the current homepage, hiding already-watched titles, a refresh schedule, runtime and genre on the card. All are Should. The holdout and tracking became a launch gate.



## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** **What happens when there is nothing safe to show.** A brief would say "show curated picks with a reason". The PRD states:
  - A card with no reason, or a reason over the limit, is hidden. Nothing is generated, completed or shortened to fill the gap.
  - A title not playable in the user's region is removed before the rail is drawn.
  - If too few titles are left, the rail disappears and the Trending homepage comes back. There is never an empty first row.
  - If the segment is unknown, the user is treated as a non-Wanderer, so Power Users never see the rail by mistake.

  Each of these protects either the one promise the card makes (a real reason from a person) or the guardrail.



## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):**
  1. **Two missing numbers decide who sees the feature.** The PRD leaves the reason character limit and the minimum rail size open, so the builder had to pick placeholders (90 characters, 3 titles). With those, Portugal fell below the minimum and every Wanderer there got the old Trending homepage. Germany and France got 4 titles, Greece 5. These values aren't details: they decide which markets get Spotlight at all. They need a curator capacity estimate before launch. **Updated in [prd.md](prd.md) v1.1:** rail size and character limit moved from "open item" to a new "Pre-build decisions" section, and a per-market coverage check was added.
  2. **The holdout has nothing to compare against.** The leading metric is rail card → play, but holdout users have no rail, so the PRD gives them no comparable event. To make the comparison work, the builder invented a `home_impression` event for the holdout. **Updated in [prd.md](prd.md) v1.1:** both groups now log `home_impression`, and they are compared on homepage impression → play start in the same session (Success Metrics, US3 AC4, FR8, Smart Behaviors, Evals).
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://sophiagalatoula-sys.github.io/ProductFundamentals_SG/04-roadmap/prototype.html · screenshot above (prototype.png).
  - Built by pasting the builder hook and the PRD into a fresh AI coding chat. It's one self-contained HTML file with no external libraries or APIs. Film titles and reasons are fictional sample data.
  - Tested flow:
    - Wanderer homepage: Spotlight in row 1, with no Trending row.
    - Tap a card: the title page repeats the reason.
    - Press Play: a simulated player starts, and `play_start` is logged with `taps_from_home=2`.
  - Tested rules:
    - The rail is hidden for the holdout, for Power Users and when the segment flag is missing.
    - An unplayable title, a missing reason, a missing ID and an over-limit reason are each skipped, never filled in.
    - An empty or broken config falls back to the Trending homepage.



