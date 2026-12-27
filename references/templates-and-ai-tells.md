# English Post Templates & De-AI / Translationese Kill List

Reference library for `x-post-optimizer` (Step 3 format selection, Step 4 drafting, and Step 5 fallback/supplement alongside the `humanizer` skill).

---

## Part 1: 10 High-Performing English Skeletons (US/EU Voice)

### 1. `dumb-question` (Best for Replies)
- **When to use**: Standard industry advice clashes with observable numbers.
- **Skeleton**:
  - Lines 1–2: State 2 concrete facts about what everyone does or claims (one per line).
  - Turn: `Yet [contradictory number or behavior].`
  - Close: `If that's true, why [specific contradiction]?`

### 2. `i-calculated` (Best for Replies + Slack/DM Shares)
- **When to use**: Pricing, unit economics, token costs, throughput, or time math.
- **Skeleton**:
  - Line 1: Put the sharpest calculated number inside a crisp claim or question.
  - Middle: List 2–4 public inputs (one per line).
  - Estimate line: Clearly mark `By my math:` or `Rough estimate:`.
  - Close: `Did I miss [one concrete variable]?`

### 3. `stop-doing-x` (Best for Bookmarks + Shares)
- **When to use**: Concrete tiers, settings, or habits backed by numbers (skip if no numbers exist).
- **Skeleton**:
  - Line 1: Name who should stop doing what specific thing.
  - Middle: 3–4 short lines (`Skip`, `Use`, `Cap`, `Never`)—every single line carries a price, latency, score, or hard threshold.
  - Close: One edge-case question (`Where does the old default still win?`).

### 4. `two-scoreboards` (Best for Quote-Tweets)
- **When to use**: Everyone is arguing because they are measuring two different things.
- **Skeleton**:
  - Line 1: Call out that there is no single winner between A and B.
  - Scoreboard 1: Under metric X, A wins (`number`).
  - Scoreboard 2: Under metric Y, B wins (`number`).
  - Close: `Which scoreboard actually drives your bill / workflow?`

### 5. `decision-table` (Best for Dwell + Shares)
- **When to use**: Choosing cleanly between Tool/Model A and Tool/Model B.
- **Skeleton**:
  - Line 1: State the real dividing line in one sentence.
  - `Use A when:` 1–2 concrete conditions.
  - `Use B when:` 1–2 concrete conditions.
  - `Don't pick A just because:` expose one superficial reason.
  - Close: Ask for the edge case that breaks this split.

### 6. `before-after` (Best for Small-Account Credibility)
- **When to use**: Hands-on engineering, latency, cost, or workflow improvements.
- **Skeleton**:
  - Lines 1–2: Lead with the concrete delta (`Cut X from A to B on [real system]`).
  - Middle: The 2–3 exact changes that actually moved the needle.
  - Caveat: One honest sentence on what *didn't* improve or where it breaks.
  - Close: Ask peers if there's an even simpler way.

### 7. `mini-receipt` (Highest Off-Platform Copy-Link Potential)
- **When to use**: Clean benchmark runs, side-by-side pricing, or reproducible test logs.
- **Skeleton**:
  - Line 1: One-sentence finding + exact sample size/scope.
  - Middle: 3–5 ultra-clean comparison lines (`Item: metric A | metric B`).
  - Takeaway: One plain observation on the most surprising row.
  - Close: Specific verification question (+ put repo/raw data link in Self-Reply #1).

### 8. `quiet-correction` (Best for Riding Launches Without Looking Like Noise)
- **When to use**: A big launch or report drops and everyone conflates two claims.
- **Skeleton**:
  - Line 1: Name the exact two things people are mixing up.
  - What the source actually changed (1–2 verified facts).
  - What the source *did not* claim or prove.
  - The one real edge case worth watching (put full breakdown in self-reply).

### 9. `weekly-one-question` (Digest Without Boring Recap)
- **When to use**: Multiple small industry updates from the week.
- **Skeleton**:
  - Max 4 tight bullets, each carrying a concrete name + number.
  - End by tying them into one unresolved, debatable question—no generic wrap-up.

### 10. `quote-angle` & `value-reply`
- **`quote-angle`** (preferred for small-account reach): Never summarize the quoted post. Line 1 delivers the missing variable, counter-example, or your own number + 1 boundary condition + 1 sharp question.
- **`value-reply`**: Sentence 1 adds a specific number or edge case the OP omitted. Sentence 2 names where the OP is still right (non-combative, maximizes odds of an OP reply). Never write `Exactly`, `This!`, `100%`, or `Great post!`.

### 11. `sharp-edge` (Best for Quote-Tweets & High-Friction Debates)
- **When to use**: The draft touches an industry incentive clash, a polite consensus everyone repeats, or a tradeoff where smart practitioners split into two camps.
- **Skeleton**:
  - Line 1: Lead with the hard fact or tension directly—no hedging ("maybe", "some argue").
  - Turn: Name the uncomfortable incentive or blunt consequence everyone normally softens (still strictly grounded in the Fact Sheet).
  - Close: Force a clean either/or choice or challenge the reader's default stance (*"Which actually matters more: X or Y?"* / *"Tell me where that assumption fails."*).
- **Guardrail**: Sharp on ideas, institutions, and incentives; zero personal attacks, zero fabricated numbers, zero rage-bait slang.

---

## Part 2: Western AI-Slop & Translationese Kill List

Use alongside the global `humanizer` skill during Step 5. Every item below is a strong mute/scroll-past trigger for US and European X readers:

### A. LLM & LinkedIn-Bro Tells (Delete on Sight)
| Pattern | Examples to Kill | Native Human Fix |
|---|---|---|
| **False Not-X-but-Y** | `It's not just a tool, it's a paradigm shift.` / `Less noise, more signal.` | State Y directly. Keep a negative half only if correcting a real misconception. |
| **Dramatic one-line closers** | `Let that sink in.` / `Read that again.` / `That's the real win.` / `Ultimately, ...` | Cut the moral completely. End on the concrete fact or a sharp question. |
| **Staged run-ups** | `Here's the thing:` / `Let's dive in.` / `The part nobody talks about?` / `Hot take:` | Delete the announcement and start directly with the point. |
| **Empty deep-talk** | `At its core`, `what really matters`, `the architecture of`, `quietly reshaping` | Say literally what happened or changed. |
| **Stock AI adjectives/verbs** | `delve`, `landscape`, `robust`, `pivotal`, `game-changer`, `seamless`, `testament`, `underscore`, `tapestry`, `unlock` | Use plain Anglo-Saxon verbs (`cut`, `fixed`, `paid`, `tested`, `broke`, `changed`). |
| **Forced triads** | `faster, smarter, and more scalable` | Keep only the 1–2 traits backed by actual numbers in the Fact Sheet. |
| **Em-dash & bold-label spam** | `The API — rebuilt overnight — scales effortlessly — and cuts costs.` / `- **Speed:** Faster runs.` | Use normal commas/periods and clean plain-text lines. |
| **Strawman hedges** | `I'm not saying X doesn't matter, but...` / `Don't get me wrong...` | Delete the imaginary objection and state your tradeoff directly. |

### B. Non-Native / Literal Translation Tells (When Adapting From Chinese Notes)
| Literal Translationese | Why US/EU Readers Bounce | Idiomatic English Replacement |
|---|---|---|
| `With the rapid development of AI...` | Classic essay filler; instant scroll-past | Cut completely. Start with the model/tool and number. |
| `In today's era / Nowadays...` | Generic, detached textbook opener | Start with the specific workflow or change (`This week`, `On our last deploy`). |
| `As we all know...` | Sounds lecturing or filler-heavy | State the concrete baseline directly without announcing it. |
| `pain point` / `empower` / `closed loop` / `track (赛道)` | Corporate-translation buzzwords | `bottleneck` / `helps teams X` / `end-to-end` / `category` or `market` |
| `Actually, ...` / `To be honest, ...` at start | Weakens the hook | Delete and state the claim cleanly. |
| `Very worth trying` / `Strongly recommend` | Literal calque; feels unspecific | `Worth testing if you [specific use case]` or show the exact result. |
| `Let's take a look at...` | Slideshow narrator tone | Jump straight into Line 1 of the comparison. |
| `Welcome to discuss in the comments` | Translates as awkward engagement bait | Ask one specific, narrow question instead. |
