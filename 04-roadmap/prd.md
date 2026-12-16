**Spotlight Curated Rail: Simplified PRD**
Author: Me · Status: Draft v1.1 (updated after the prototype test) · Target: High-Fidelity Prototype

> **What changed in v1.1:** the prototype exposed two gaps. (1) Rail size and reason character limit were "open items", but they decide which markets see Spotlight at all, so they are now **pre-build decisions** (new section in 3. The Logistics). (2) The holdout had no event to compare against, so a **shared comparison event** (`home_impression` → `play_start`) is now defined for both groups (Success Metrics, US3, FR8, Smart Behaviors, Evals).

---

## 1. THE BIG PICTURE

**Vision**
When a Wanderer opens StreamLine, the first thing they see is a short, hand-picked row of films they can play right now, each with one reason to watch it, so the evening ends with a film instead of a closed app.

**Press Release**
*StreamLine launches Spotlight on the mobile homepage: a hand-picked row for viewers who can't find anything to watch.* Wanderers are 41% of StreamLine's subscribers. They come back about 1.1 times a week, and 61% of what they watch comes from Trending. Too often their evening goes the way one interviewee described it (UXR-01): "scroll for like twenty minutes, and close it without watching anything." Spotlight replaces the Trending wall in the top homepage row with films a human picked, all playable in the viewer's region, so the search for something to watch has a short, trusted starting point.

Every Spotlight card has one line from a curator: "Why You'll Love This". It's always on screen, so there's no hovering and no reading synopses. A Wanderer reads the line, taps the card and presses Play. No algorithm guesswork, no AI-written text, no dead ends.

**Success Metrics**
- **Primary (initiative):** content searched then played, for Wanderers: **34% to 41% (+7 pts)**, mobile base.
- **Feature leading metric:** Spotlight rail card to play. The baseline is unknown and will be measured against the holdout.
- **Holdout comparison (v1.1):** the holdout has no rail, so the two groups are compared on the same event pair: **homepage impression → play start in the same session** (`home_impression` → `play_start`), logged for every Wanderer in both groups. Rail card to play stays a check on the rail group only.
- **Lagging proof:** Wanderer Month 0 to 1 retention. That month has the largest retention drop.
- **Guardrail:** Power Users' sessions per week (**4.8x**) must not drop.

---

## 2. THE DETAILS

### User Stories

**US1: Pick something without scrolling**
As a Wanderer opening the app in the evening, I want a short hand-picked row at the top of my homepage, so that I don't have to scroll the Trending wall to find something worth watching.
- AC1: For a Wanderer (not in the holdout), Spotlight is the first homepage row and the Trending wall isn't shown.
- AC2: The rail shows only titles from the curated config, in config order.
- AC3: Every title on the rail is playable in the user's region.

**US2: Know why before I commit**
As a Wanderer deciding between films, I want one clear reason on each card, so that I can choose with confidence and not open synopsis after synopsis.
- AC1: Every card shows poster, title and the curator's reason, visible without tapping or hovering.
- AC2: The reason text matches the config entry word for word and stays within the character limit.
- AC3: A title with no reason in the config isn't shown.

**US3: Get to Play quickly**
As a Wanderer who has picked a film, I want to start it right away, so that tonight ends with a film I enjoy.
- AC1: Tapping a card opens the existing title page, and that page also shows the Spotlight reason.
- AC2: Pressing Play on the title page starts playback. That's two taps at most from the homepage.
- AC3: The events rail_impression, card_tap and play_start are logged with segment, holdout flag and title ID.
- AC4 (v1.1): home_impression is logged for every Wanderer session, in both the rail group and the holdout, so play rates can be compared like for like.

### Screens to Build (mobile only)

**Screen 1: Homepage, Wanderer view (entry point)**
- App header (logo, search icon)
- Spotlight rail as row 1: a heading that makes clear the row is hand-picked, not "Trending"
- Horizontally scrolling cards, each with poster, title and the curator reason (always visible, length capped)
- Existing homepage rows below, with no Trending wall above Spotlight
- Prototype-only segment switch: Wanderer / Wanderer-holdout / Power User. It stands in for targeting, since the prototype has no login.

**Screen 2: Spotlight title page (feature core: the decision)**
- Back control
- Hero poster, title, existing metadata
- Curator reason, repeated and labelled "Why You'll Love This"
- Primary Play button
- Existing title-page content. No new modules.

**Screen 3: Playback started (success/confirmation)**
- Player view with title, play/pause and progress
- A play_start event shown in a prototype debug strip (segment, holdout flag, title ID, source = Spotlight)

### Functional Requirements (from MUST HAVE and launch gates)
1. **FR1 Targeting:** the rail appears only when segment = Wanderer and holdout = false. Power Users and the holdout get 0 rail impressions.
2. **FR2 Placement:** for targeted Wanderers, Spotlight is homepage row 1 and the Trending wall isn't shown.
3. **FR3 Curated source:** 100% of rail titles come from the config file, in config order. No algorithmic titles are added.
4. **FR4 Region playability:** a title that isn't playable in the user's region is left out before the rail is drawn. 0 unplayable cards appear.
5. **FR5 Card content:** every card shows poster, title and reason. The reason is always visible and doesn't exceed the character limit (set before build: see Pre-build decisions).
6. **FR6 Config schema:** each entry is {title ID, reason, region availability}. An entry missing a title ID or reason is skipped.
7. **FR7 Flow:** card to title page to Play, two taps at most. One-tap playback is a SHOULD and isn't built in sprint 1.
8. **FR8 Instrumentation (launch gate):** rail_impression, card_tap and play_start are logged per Wanderer with the holdout flag. Power User sessions per week are tracked from day one. **(v1.1)** home_impression is logged for 100% of Wanderer sessions in both groups, giving the holdout the same home_impression → play_start pair as the rail group.

### Smart Behaviors

| Situation | Outcome |
|---|---|
| User is a Wanderer, not in holdout | Spotlight rail is row 1; the Trending wall is hidden |
| User is a Wanderer in the holdout | Current homepage with the Trending wall; no rail; home_impression and play_start logged (no rail_impression) for comparison |
| A market has fewer playable curated titles than the minimum rail size | Rail hidden for that market (Trending homepage); the market is listed in a pre-launch coverage check, not dropped silently |
| User is a Power User or other segment | Homepage unchanged; no rail |
| A config title isn't playable in the user's region | That card is left out; the rest are shown |
| A config entry has no reason, or the reason is over the limit | Card left out; nothing is generated or shortened to fill the gap |
| No valid titles remain after filtering | Rail hidden; the current homepage with the Trending wall is shown (no empty row) |
| Segment flag missing or unknown | Treated as non-Wanderer; current homepage shown |
| User taps a card | Title page opens with the reason repeated and Play as the main action |
| User presses Play | Playback starts; play_start logged with source = Spotlight |

### Technical Constraints (what not to build)
- No external APIs: titles, posters, reasons and region availability come from a local hardcoded array that copies the config file.
- No login and no accounts: segment and holdout are set with the prototype switch.
- State with useState only: no Redux, Context stores, databases or local storage.
- No real video streaming: Screen 3 is a simulated player.
- No CMS or admin screens: content is edited in the data file.
- Mobile layout only.

---

## 3. THE LOGISTICS

### Features Out (WON'T HAVE, now)
- TV and web versions (sprint 1 is mobile only, matching the 34% baseline)
- AI-generated reasons, and hover or expand-to-read reasons
- Personalised Spotlight Queue / algorithmic ranking (A5, NEXT)
- Spotlight Digest Email or push (A6, NEXT)
- Hidden Gem Badge (A3) and Advanced Filter Engine (A9), LATER
- Mood entry point (A4), curator profiles (A7), watch party (A8), offline download (A10), all CUT
- Any change to search or the recommendation algorithm
- Showing the rail to Power Users or non-Wanderers
- Thumbs or ratings on cards or reasons
- CMS or admin back office

### Edge Cases
- **Licensing gap:** a title becomes unplayable in a region after the config is written. It's filtered out when the rail is drawn, never shown and then blocked.
- **Thin rail:** filtering leaves very few titles. Below the minimum rail size (a pre-build decision), fall back to the current homepage. In the prototype, with a placeholder minimum of 3, the PT sample market fell back while GR (5), DE (4) and FR (4) got the rail.
- **Empty or broken config:** fall back to the current homepage with the Trending wall, never a blank row 1.
- **Stale rail:** a Wanderer has already seen every title. With no refresh cadence set yet (open item), this is a known risk, not handled in sprint 1.
- **Wrong segment:** a Power User is misclassified as a Wanderer. Default to non-Wanderer when unsure, because the guardrail matters more than reach.
- **Safety / hallucination guard:** reason text is shown only exactly as it appears in the config. The system never generates, completes, summarises or fills in a reason. A missing or over-length reason means the card is hidden, not filled in. The same applies to title metadata: only config or catalogue values are shown.

### Pre-build decisions (v1.1, from the prototype test)
These must be set before engineering starts. They are no longer open items, because they decide which markets get Spotlight.

| Decision | Prototype placeholder (not validated) | What it depends on | Done when |
|---|---|---|---|
| Minimum rail size before fallback | 3 titles | How many titles a curator can pick and write reasons for, per market, per refresh | A per-market coverage check shows which markets clear the minimum at launch |
| Reason character limit | 90 characters | What fits on a mobile card without truncation; curator writing time | Design confirms it on the smallest supported screen; config validation enforces it |

### Decision Log
1. **Curator-written reasons only, no AI text, no hover.** Protects trust (a made-up reason that doesn't match the film breaks the one promise the card makes) and keeps the feature within 2 engineers + 1 designer in 3 weeks.
2. **Two taps through the existing title page, not one-tap playback.** Reuses a screen that already works, keeps sprint 1 scope to the rail itself, and moves one-tap play to SHOULD. A config file instead of a CMS follows the same principle.

### Evals
1. **Content accuracy:** 100% of rendered cards have a reason identical to the config entry and within the limit; 0 unplayable titles appear across all test regions in the prototype data.
2. **Safety triggers:** 0 rail impressions for Power User and holdout segments across all switch combinations; 0 generated or filler reasons when entries are deleted or corrupted. Fallback to the current homepage happens every time. **(v1.1)** 100% of Wanderer sessions in both groups log home_impression.
3. **Time-on-task:** in moderated prototype tests with Wanderer participants, time from homepage to pressing Play is measured for the Spotlight homepage and for the current Trending wall. Target: Spotlight is faster. The size of the improvement isn't set, because we don't have a baseline yet.

### Open Items (still open; no numbers invented)
- Refresh cadence
- Who writes and maintains the reasons (no curator on the 2 + 1 team)
- Whether a segment flag is available on the homepage when it loads
- Language of the reason lines
- Leading-metric baseline (to be measured in the holdout)
