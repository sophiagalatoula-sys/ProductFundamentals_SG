# Hypothesis & Success Metrics (Module 3)

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md`, part of your submission.
> Do the lab in the **Module 3 · Lab Guide** (linked from the Module 3 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.
> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

## Pre-work · Hypothesis check
- **Role, who you are solving for (from M2):** The Loyal Viewer Who Walks Away: a long-tenured, heavy viewer (14 years on StreamLine) who opens the app intending to watch something.
- **Goal, what this user is ultimately trying to achieve:** To go from opening the app to watching something they'll actually enjoy, without the evening turning into a search.
- **Friction / moment of misery, the specific pain blocking their goal:** They scroll for about twenty minutes across 15,000 titles, find "nothing I actually want", and close the app without watching (UXR-01).
- **Current workaround, the external tool or manual process they rely on (M2):** Their own DVD collection. Where the pattern ends: cancelling and letting a competitor's weekly email choose two films for them (UXR-04).
- **Problem Hook, your one-sentence framing of the business crisis (M1):** We must stop rising churn among our most loyal, high-value viewers, and the loss of StreamLine's authority as a place to discover film, by addressing the moment they scroll through 15,000 titles, give up, and leave to find something worth watching on Letterboxd, a critics' list or a friend's recommendation.
- **Value Proposition, the outcome your initiative promised to deliver (M1):** A small, regularly refreshed selection chosen by human film curators, each film with a short reason to watch it, so viewers decide inside StreamLine in minutes.


## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:**
  - **Confirms the pain.** "Content searched then played" fell from 41% to 34%: one more search in fourteen now ends without a play. That is the scroll-and-give-up moment, measured.
  - The funnel's heaviest loss is late: only 38% of plays reach 30+ minutes (11% of 29%), so 62% of plays end early. Average session length is down from 31 to 24 minutes. Top-of-funnel steps lose 29–40% each.
  - **Diverges in two places.** The 20-minute scroll in UXR-01 doesn't show up as long sessions; the average session is now shorter, not longer. And the funnel can't see the DVD; it only shows the viewer leaving.
  - The DAU drop (−400,000, −21%) is bigger than anything twelve interviews could size.
  

- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:**
  - **Aligns with the bet.** Cohorts that get curated picks retain better at every age: Month 1 77% vs 66% (+11 pts), Month 2 62.5% vs 49% (+13.5), Month 3 52% vs 37% (+15). The gap widens, so curation keeps people, not just catches them once.
  - **Full-Library cohorts are getting worse** (Month 1: Sep 68% → Oct 66% → Nov 63%), which is a leak by the course's definition. Spotlight cohorts are getting better (74% → 77% → 79%).
  - **The 0→1 drop is still the largest step** in every cohort: −32 to −37 pts without Spotlight, −21 to −26 with it. Spotlight shrinks it but doesn't close it.
  - My M2 persona is a 14-year viewer, so their interview says nothing about onboarding; that's a gap in my qualitative evidence. What the drop does suggest: new subscribers meet the same 15,000-title wall in their first month, and a third of them leave before making it a habit.

  
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:**
  - **Pivot.** By tenure, my M2 persona looked like a Power User. But Power Users already churn little and already watch 58% curated content; they're not where the gap is.
  - **The scroll-and-give-up behaviour belongs to Wanderers.** They visit 1.1 times a week, 61% of what they watch comes from Trending (they take what's pushed at them because choosing is hard), and they have the lowest LTV ($8.40, 59% of a Power User's).
  - **Wanderers gain the most from Spotlight** (−22 pts churn vs −14 for Casual Browsers), and they're the largest group (41%).
  - **I'm retargeting the persona to Wanderers.** I keep the moment of misery and drop "loyal, long-tenured" as the defining trait.

  
- **Tool adoption: does low adoption confirm your persona is burdened by tools they do not use?:**

  
- **Workflow data: does it match the manual process you documented in Module 2?:**

  
- **CSAT heatmap: which cell maps most directly to your persona's friction?:**

  

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:**
"I open the app, scroll for like twenty minutes, and close it without watching anything. There's 15,000 titles but nothing I actually want." (UXR-01)
  
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:**
Content searched then played fell from 41% to 34% in six months. Wanderers (41% of the base) churn 22 pts less when exposed to Spotlight.
  
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:**
Wanderers (41% of the base, 1.1 sessions a week, 61% Trending, $8.40 LTV). They want an evening that ends in a film they enjoy; instead they browse, find nothing to choose, and leave without playing.
  
- **Problem you are solving , one sentence describing the specific friction this initiative removes:**
The moment a Wanderer searches or browses, finds nothing worth choosing, and leaves without playing.
  
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:**
More Wanderer sessions end in a film chosen from Spotlight. That lifts Month 0→1 retention and lowers churn in a segment that is 41% of subscribers and about 32% of revenue.
  
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:**
Content searched then played, for Wanderers: 34% → 41% (+7 pts, about +21%).
  
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:**
Power Users' sessions per week (4.8×).
  
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:**
Two full monthly cohorts (about 8 weeks). Scale at 41% or more with the guardrail intact; pivot at 35–40%; kill at 34% or below, or if Power User sessions fall.
  
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:**
Based on viewers telling us they scroll for twenty minutes and leave without watching, and on searches ending in a play falling from 41% to 34%, I believe that removing that give-up moment for Wanderers, 41% of our base, by leading them into Spotlight's curated picks will cut their churn and lift Month 0→1 retention, as measured by a 7-point rise (34% → 41%) in content searched then played. I will protect Power Users' 4.8 sessions a week and will make a go/no-go decision after two full monthly cohorts. 
