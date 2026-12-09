# Future State Journey: StreamLine Spotlight

**Persona:** The Loyal Viewer Who Walks Away (built from UXR-01, with UXR-04 as the end state)
**Strategy:** Restore & curate. Restore brand authority and win back users by prioritising human-led curation over mass-market scale.
**Note:** This is a *designed* future state, not a research finding. Every stage traces back to a sourced pain point, but the stage behaviours and feelings are hypotheses to test.

*Produced with AI (Module 2 Lab 2, Step 3) from the course's StreamLine sample data (UXR = user-research note, BUG = bug report); reviewed by me.*

---

## Visual Timeline

```
FUTURE STATE JOURNEY: StreamLine Spotlight
Persona: The Loyal Viewer Who Walks Away

A designed one-page version is in [journey-map.html](journey-map.html) (open it in a browser).

```mermaid
flowchart LR
    subgraph TODAY["TODAY · the workaround"]
        direction LR
        T1["Opens app"] --> T2["Scrolls ~20 min"] --> T3["'Nothing I want'"] --> T4["Closes → DVD"]
        T4 -.->|end state| T5["Cancels; watches a competitor's<br/>2 weekly picks"]
    end

    subgraph SPOT["SPOTLIGHT · future state"]
        direction LR
        S1["<b>1 · ARRIVE</b><br/>Opens app; Spotlight first<br/><i>Feels: relief, small finite set</i><br/>Fixes: 20-minute scroll<br/>UXR-01, UXR-12"]
        S2["<b>2 · CHOOSE</b><br/>Reads curator's short reason<br/><i>Feels: confident, a human vouches</i><br/>Fixes: repetitive, genre-only recs<br/>UXR-02, BUG-1091"]
        S3["<b>3 · WATCH</b><br/>Presses play tonight<br/><i>Feels: settled, no urge to leave</i><br/>Fixes: 'nothing I want' exit to the DVD<br/>UXR-01"]
        S4["<b>4 · RETURN</b><br/>Returns when Spotlight refreshes<br/><i>Feels: anticipation, 'my place for film'</i><br/>Fixes: competitor's weekly curated email<br/>UXR-04"]
        S1 --> S2 --> S3 --> S4
        S4 -.->|refresh| S1
    end

    W["⚠ Depends on playback, sync and<br/>resume fixes (BUG-1042/1058/1061)"] -.- S3
    TODAY ==> SPOT

    classDef today fill:#f6e2de,stroke:#b84a3a,color:#1b1d26;
    classDef stage fill:#fbefd9,stroke:#e8a33d,color:#1b1d26;
    classDef warn fill:#fff7e6,stroke:#e8a33d,stroke-dasharray:4 3,color:#5c3d05;
    class T1,T2,T3,T4,T5 today;
    class S1,S2,S3,S4 stage;
    class W warn;
```

---


## The 4 Stages

### 1. Arrive: Spotlight greets her
- **User Action:** Opens the app → sees Spotlight first, not a 15,000-title grid.
- **Internal State:** Sees a small, finite set → feels relief instead of overwhelm.
- **Pain Point Addressed:** Removes the 20-minute scroll → choosing starts immediately (UXR-01, UXR-12).

### 2. Choose: Decide in minutes
- **User Action:** Reads each film's short curator reason → judges fit without guesswork.
- **Internal State:** A human vouches for the pick → confident, not second-guessing.
- **Pain Point Addressed:** Replaces franchise-repeat rows → picks feel chosen for a person (UXR-02, BUG-1091).

### 3. Watch: Press play, stay in
- **User Action:** Starts a Spotlight film tonight → the evening goes on watching, not searching.
- **Internal State:** Settled and engaged → no urge to reach for the DVD shelf.
- **Pain Point Addressed:** Closes the "nothing I want" exit → the session ends in a play (UXR-01).

### 4. Return: The habit comes home
- **User Action:** Comes back when Spotlight refreshes → new picks give a reason to return.
- **Internal State:** Anticipation builds → StreamLine becomes her place for film again.
- **Pain Point Addressed:** Replaces the competitor's weekly email → the curation habit stays in StreamLine (UXR-04).

---

## 3 Competitive Advantages over the Manual Workaround

1. **Discovery instead of retreat.** The DVD shelf only replays what she owns (UXR-01). Spotlight brings in films she hasn't seen.
2. **Curation without leaving.** She gets the competitor's appeal (a few hand-picked films, UXR-04) inside the 15,000-title catalogue she already pays for, with no second service.
3. **A reason, not just a title.** Each pick comes with a short reason to watch it, so she can decide in minutes. The DVD shelf and a plain title list offer no such guidance.

---

## Flags

- **Stage 3 depends on stability work.** If a Spotlight pick drops to the home screen while buffering (BUG-1042, High), restarts at 0:00 on another device (BUG-1061, High), or disappears from My List (BUG-1058, Critical), the stage fails. Curation alone won't get her to a finished film.
- **"Why now" claims.** "Engagement is plateauing," "churn is rising" and "curated rivals are gaining ground" don't appear in the interviews or bug reports. *My note: they come from the StreamLine project brief, which the AI didn't see. They still need figures (Module 3).*
- **This journey covers the first wave only (loyal viewers who are drifting).** The second wave, people like Tom who have already cancelled, would start from a win-back touchpoint outside the app, not from "opens the app." That needs its own Stage 1.
- **Open design decisions:** how often Spotlight refreshes, how many films it holds, and the "minutes" decision target are not yet defined or validated.
