# X (Twitter) Algorithm & US/EU Small-Account Playbook

Reference notes for `x-post-optimizer` grounded in X's open-sourced recommendation architecture (`xai-org/x-algorithm` — Phoenix Grok-based transformer ranker, Out-of-Network retrieval, and SimClusters) plus practical distribution patterns for English-language small accounts targeting US and European readers.

---

## 1. How Small Accounts Break Out of Network

1. **Two-stage discovery**:
   - **In-Network** surfaces your post to a small initial slice of followers.
   - **Out-of-Network** (Phoenix Retrieval + SimClusters) matches your post's topic embedding and early engagement graph to **non-followers who actively engage with the same niche**.
2. **No hardcoded "small account penalty"—only a cold-start test pool**:
   - Small accounts are not suppressed purely for having few followers. Instead, every post starts in a narrow test slice.
   - Early **engagement velocity** (first 30–60 minutes) and **action depth** decide whether the post graduates into wider For You distribution.
3. **48-hour hard decay**:
   - Most candidate posts age out of For You eligibility within 24–48 hours. Consistency (1–3 high-signal posts per day, spaced out) compounds account reputation without triggering spam dampening.

---

## 2. Action Weight Hierarchy (What Actually Moves Reach)

### Highest-Leverage Positive Signals
1. **Copy-Link & Off-Platform / DM Shares**: One of the strongest positive multipliers in the scoring model. Triggered when a post is a self-contained "receipt" someone immediately drops into Slack, Discord, iMessage, or WhatsApp (a clean cost calculation, mini benchmark comparison, architecture tradeoff, or unexpected bug report).
2. **Replies + Author Back-and-Forth**: Replies heavily outrank likes. When the author replies back to commenters within the first 30–60 minutes—especially generating multi-turn exchanges or mutual interactions—the thread gets a compounding boost.
3. **Quote-Tweets**: Strong, falsifiable claims with clear boundaries invite readers to Quote-Tweet with their own take ("True for B2B, breaks completely in consumer..."), injecting your post directly into someone else's follower graph.
4. **Dwell Time & `Show more` Expansion**: The transformer explicitly predicts reading time and post-click duration. Clean multi-line formatting and above-the-fold tension make readers stop scrolling and expand.
5. **Profile Click → Follow**: High-signal domain posts turn strangers into profile clicks and follows, lifting both the post and future account trust.

### Low-Leverage Signals (Do Not Optimize Primarily For These)
- **Likes**: Cheap, low relative weight. Posts that only earn passive agreement ("So true") stall quickly for small accounts.
- **Pure "Bookmark this!" tricks**: Bookmarks correlate with dwell time, but explicit bookmark-bait phrasing looks spammy to Western audiences and does not replace real replies or shares.

### Severe Negative Signals (Instant Reach Killers)
- **Report**, **Mute Account**, **Not Interested**, and **Block** carry massive negative weights (tens to hundreds of times stronger than a single Like).
- **Top 4 triggers that earn mutes from US/EU tech & builder audiences**:
  1. **Obvious AI slop & LinkedIn-bro cadence** ("It's not just X. It's Y.", "Let that sink in.", "Read that again.", forced 3-item lists).
  2. **Clickbait / empty hooks** that force a `Show more` click without delivering real numbers or specifics.
  3. **Engagement bait** (`Like if you agree`, `Drop a 🔥`, `Comment "SEND" and I'll DM you`).
  4. **Burst-posting** multiple standalone tweets inside the same hour (triggers author diversity dampening and annoys followers).

### Productive Friction vs. Rage-Bait (The Reply/Mute Line)
- **Too safe** (polite, hedged both sides) → earns silence or low-weight likes. Small accounts stall.
- **Productive friction** (sharp, fact-backed claim about incentives, tradeoffs, or uncomfortable consequences) → earns **multi-turn Replies and Quote-Tweets** from peers who want to push back, refine, or defend their side.
- **Cheap rage-bait** (personal insults, exaggerated facts, fake outrage) → earns **Mutes, Blocks, and Reports**, which tank distribution far harder than replies help it.

---

## 3. US & European Audience Execution Rules

1. **Hit the Transatlantic Peak Window**:
   - **Best single daily window**: **8:00 AM – 11:00 AM US Eastern (`13:00 – 17:00 UTC` / `14:00 – 18:00 CET`)**, Tuesday–Thursday (with Monday/Friday mornings close behind).
   - This single window catches **US East Coast morning coffee + Europe/UK afternoon**, followed naturally by **US West Coast (San Francisco/Seattle) waking up** while the post still has fresh velocity.
2. **Zero-Click Native Main Post (External Link Rule)**:
   - Putting an external URL directly in the main tweet suppresses baseline distribution (especially on non-Premium or small accounts).
   - Deliver the complete takeaway inside the main post; drop GitHub, blog, paper, or product links in **Self-Reply #1**.
3. **Above-the-Fold Discipline (~260–280 Characters)**:
   - X truncates long posts behind `Show more` after ~3–4 short lines.
   - Put the concrete entity names + sharpest contrast/number before the fold so strangers know *why* clicking `Show more` is worth 10 seconds.
4. **Understatement > Hype**:
   - US & European builder Twitter rewards dry precision, admitting limitations ("doesn't work when X"), and verifiable receipts. Exclamation marks, hype adjectives, and chest-beating trigger skepticism immediately.
5. **Clear Niche Entity Signals**:
   - Name the exact stack, model, tool, or metric (`Postgres`, `Cloudflare Workers`, `Claude`, `p99 latency`, `$/1M tokens`) so SimClusters routes your post to peers who actually care—not random general feeds that tap `Not Interested`.
6. **Pair With an Authentic Visual Receipt (Optional but High-ROI)**:
   - Small accounts lack face/brand recognition. A crisp raw screenshot (terminal benchmark, pricing calculator, diff, clean before/after chart, or 15s native video) stops the thumb far faster than generic AI stock art.
