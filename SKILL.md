---
name: x-post-optimizer
description: >-
  Rewrite and audit English X/Twitter drafts for small accounts targeting US and European
  audiences to maximize replies, quote-tweets, off-platform shares, dwell time, and
  out-of-network reach, with a built-in de-AI pass via the humanizer skill. Use when
  optimizing a tweet or post, rewriting rough or non-native notes into idiomatic English X
  posts, splitting a long post into a thread, crafting a quote-tweet or high-value reply,
  riding a hot topic with original data, or auditing why a draft will not travel.
  用于优化英文推文、面向欧美受众重写X帖子、把中文/零散笔记转成地道英文推文、拆线程、引转热帖、去AI味润色。
license: MIT
metadata:
  version: "2.1.0"
  target_language: "en"
  target_audience: "US & European X/Twitter"
---

# X Post Optimizer — Small-Account Reach & Native English Polish

Turn rough notes, benchmarks, or flat drafts into high-signal English X (Twitter) posts built for **US and European audiences**—engineered to earn **replies, quote-tweets, off-platform link shares, and dwell time** without relying on a big follower count.

Core posture: **Never invent numbers. Never promise impressions. Never turn an analytical builder voice into hype-bro or LinkedIn-style AI slop. Never disguise a low-reach reply as an original breakout post.**

> Deep references (load on demand):
> - Algorithm weights, small-account mechanics & US/EU timing: [references/x-algorithm-playbook.md](./references/x-algorithm-playbook.md)
> - 10 English post skeletons, AI-slop & translationese kill list: [references/templates-and-ai-tells.md](./references/templates-and-ai-tells.md)
> - Worked before/after rewrites: [examples/before-after-examples.md](./examples/before-after-examples.md)

---

## Modes

If the user supplies a draft or notes without naming a mode, default to `optimize`.

| Mode | Trigger | Deliverable |
|---|---|---|
| `optimize` | Rewrite or improve a draft | Diagnosis + Main Post A + Structural Alternative B + Publish Notes |
| `thread` | Draft is too long / split into thread | Standalone Post 1 (above-the-fold hook) + 2–4 numbered self-replies |
| `from-notes` | Messy bullets, benchmark logs, or Chinese notes | One native English original post (+ optional self-reply for receipts/links) |
| `quote` | React to a viral post or announcement (Quote-Tweet) | Standalone high-leverage Quote-Tweet (gets its own feed distribution) |
| `reply` | Reply under an existing viral post | One high-delta reply (explicitly notes reply reach limits) |
| `hotspot` | Breaking news + user's own math, test, or critique | Data-led original take—never a news recap |
| `series` | Multiple posts from one topic/dataset | 3 distinct angles sharing one Fact Sheet, with spacing rules |
| `audit` | Diagnose only—do not rewrite yet | Failure diagnosis + 6-dimension score + concrete fix plan |

- Missing critical metrics become `[FILL: metric]`. Do not interrogate the user with a list of questions.
- Only ask for input if neither a draft nor notes were provided: *"Paste the draft, notes, or raw numbers you want to turn into an English X post."*

---

## Workflow (7 Steps)

### Step 1: Lock the Fact Sheet & Language Split

1. **Extract the immutable Fact Sheet** from the user's input: numbers, model/product names, prices, latencies, dates, benchmarks, comparisons, direct quotes, and conclusions.
   - **Zero fabrication**: No rewrite may add metrics, rankings, prices, dates, or quotes outside this Fact Sheet.
   - You may reorder, cut throat-clearing, sharpen contrasts, add structure, and ask a grounded question.
   - Keep estimates labeled as estimates (`by my math`, `roughly`, `in my tests`)—never upgrade speculation into verified fact.
2. **Language split**:
   - **Post copy**: Always natural, idiomatic **English** tailored to US & European readers (unless the user explicitly asks for another output language).
   - **If the input is in Chinese or non-native English**: Translate the *sharpness and insight*, never word-for-word phrasing. Strip literal translationese.
   - **Diagnosis & publishing notes**: Match the language the user is chatting in (e.g., Chinese chat + Chinese/English notes → Chinese diagnosis, native English post copy).
3. **Default assumptions** (unless the user specifies otherwise):
   - Format is an **original X post** (or `quote` tweet), not a retweet or low-effort reply.
   - Account has `< 50K` followers: no avatar prestige, no automatic social proof—reach depends entirely on early engagement velocity, dwell time, shareability, and avoiding negative feedback (`Not Interested` / `Mute`).
   - The reader is a cold stranger in New York, San Francisco, London, or Berlin who has never seen the author's previous post.

---

### Step 2: Diagnose Failure Modes (Max 3 Root Causes)

Tag up to 3 primary bottlenecks using the codes below (algorithm details in [references/x-algorithm-playbook.md](./references/x-algorithm-playbook.md)):

| Code | Symptom | Concrete Fix |
|---|---|---|
| `throat` | First 2 lines clear the throat ("Today I want to share...", "Some thoughts on...") | Move the sharpest number, tension, or contrarian claim to Line 1 |
| `buried-fold` | The real payoff sits past the ~260–280 char `Show more` fold | Put the hook and concrete entities inside Lines 1–3 above the fold |
| `outlink` | Main post drops an external URL, triggering off-platform reach throttling | Keep main post 100% zero-click native; move URL to Self-Reply #1 |
| `ai-slop` | Reads like LLM or LinkedIn-bro copy (`Not just X, but Y`, `Let that sink in`, forced triads) — triggers `Not Interested` / `Mute` | Run mandatory Step 5 (`humanizer` pass) |
| `translationese` | Literal non-native phrasing (`With the rapid development of`, `pain point`, `empower`, `closed loop`) | Rewrite directly in crisp Anglo-Saxon builder English |
| `hype-bro` | Inflated adjectives (`insane`, `revolutionary`, `game-changer`, `mind-blowing`) that Western tech readers mute on sight | Replace praise with understated, verifiable specifics |
| `no-ask` | Pure one-way broadcast with no clear entry point for replies | End with one narrow, falsifiable question or edge-case prompt |
| `too-safe` | Accurate and polite, but hedges both sides so nobody feels urged to push back or Quote-Tweet | Take one defensible side or surface the core incentive clash / unpopular tradeoff directly from the Fact Sheet |
| `no-share` | Accurate but has no "copy-link and drop into Slack/Discord" artifact | Compress into a 1-screen receipt, cost breakdown, or decision rule |
| `wall` | Dense prose block that fails a 2-second mobile scan | One claim per line, clean whitespace, or split into a `thread` |
| `recap` | Summarizes a launch, paper, or leaderboard everyone already saw | Isolate one overlooked detail and test it with your own math or use case |
| `insider` | Vague pronouns ("this", "it", "following up on my last post") | Name the exact tools, models, and baselines upfront |
| `fact-mush` | Public numbers, rumors, and author estimates blended together | Separate "Public numbers" from "My estimate / my test" |
| `burst` | Plans to fire multiple short tweets in the same hour (triggers author diversity dampening) | Consolidate into 1 strong original + self-replies for extra proof |
| `like-bait` | Engagement bait (`Like if you agree`, `Bookmark this!`, `Comment X for link`) | Delete completely—high mute/report risk |

Format each root cause on one tight line: `code — exact spot in draft — single edit to apply`.

---

### Step 3: Commit to One Structural Template

Pick **one** template that fits the facts already in the draft. Do not mash three frameworks together (full skeletons in [references/templates-and-ai-tells.md](./references/templates-and-ai-tells.md)):

| What is already in the draft | Template |
|---|---|
| Counter-intuitive contradiction between industry habit and reality | `dumb-question` |
| Pricing, latency, quotas, benchmarks, or unit-economics math | `i-calculated` or `stop-doing-x` |
| Two legitimate evaluation criteria pointing to opposite winners | `two-scoreboards` |
| Industry tension, incentive clash, or overrated default worth debating | `sharp-edge` |
| Choosing between Tool/Model A vs B | `decision-table` |
| Hands-on migration, optimization, or debugging result | `before-after` |
| Compact benchmark table, receipt, or cost breakdown worth pasting into Slack | `mini-receipt` |
| Viral launch or report where people conflate two separate claims | `quiet-correction` |
| Multi-item weekly roundup | `weekly-one-question` |
| Over ~900 characters or 12+ prose lines | `thread` (Post 1 still uses a hook template above) |
| Reacting to a hot post with fresh proof or a sharp boundary | `quote-angle` (preferred) or `value-reply` |

Leave missing slots as `[FILL: metric]`. Never pad missing facts with adjectives.

---

### Step 4: Draft for US & European Small-Account Distribution

1. **Win the first 280 characters (above the fold)**:
   - Lines 1–2 must work standalone and include concrete entity names (models, frameworks, products, dollar amounts, latencies) so X's out-of-network retrieval routes the post to the right interest cluster.
   - Delete every warm-up phrase (`Thread:`, `Here's what I learned:`, `Unpopular opinion:`, `I tested X so you don't have to:`).
2. **Write for Western builder/tech sensibilities**:
   - Prefer understated, concrete Anglo-Saxon verbs (`cut`, `dropped`, `broke`, `paid`, `shipped`) and natural contractions (`don't`, `it's`, `wasn't`, `here's`).
   - Understatement creates authority. Let the gap between two numbers carry the punch—never tell the reader "this is huge" or "let that sink in."
   - Use standard Western formatting (`$19/mo`, `400 ms`, `10x`, `1M tokens`) and globally legible references.
3. **Engineer dwell time & off-platform shares**:
   - One claim per line or short 1–2 sentence paragraphs. Avoid dramatic one-word-per-line broetry.
   - Strip external URLs from the main post and put them in **Self-Reply #1** so the main post stays zero-click native.
   - If the draft references real numbers, UI, or code, include a 1-line **Visual Receipt suggestion** in Publish Notes (e.g., clean terminal screenshot, pricing table crop, 15s native screen clip—never invent fake screenshots).
4. **Trigger high-value replies & quote-tweets (with controlled conflict)**:
   - Polite consensus earns passive likes (low weight) or silence. **Productive friction** earns replies and Quote-Tweets—the strongest out-of-network fuel for small accounts—when it stays grounded in the Fact Sheet.
   - Use **one** conflict lever when the topic supports real debate:
     - **Incentive clash**: Point out who profits, gets promoted, or keeps power under the current setup.
     - **Sacred-cow poke**: Push back on a popular narrative, default tool, or PR claim using one cold fact from the draft.
     - **Forced choice**: Frame an uncomfortable either/or tradeoff where smart practitioners genuinely disagree (e.g., *"inside the lab with leverage vs. outside the lab with zero veto"*).
     - **Blunt consequence**: Name the quiet downside polite summaries soften, without adding insults or speculation.
   - End with **one specific, low-friction, falsifiable question** or a mild provocation (e.g., *"Did I misread the cache pricing?"*, *"Where does this break past 50k RPS?"*, *"Which side are you actually betting on: A or B?"*).
   - Never end with `Thoughts?`, `Agree?`, `What do you think?`, or `Am I the only one?`.
   - **Guardrail (Productive Friction ≠ Rage-Bait)**: Challenge **claims, incentives, pricing, benchmarks, and institutional decisions**. Never attack named individuals personally, invent outrage, or exaggerate facts to bait anger (mutes/blocks kill reach).
5. **Zero spam & negative-signal hygiene**:
   - Default to **0 hashtags** and **0 decorative emojis** (unless the author's original style deliberately uses one).
   - Max **1 `@handle`**, only when the post is explicitly about or asking that account. Use `@grok` only for a concrete, verifiable public-fact check.
6. **Mode-specific shapes**:
   - `optimize`: Deliver **Main Post A** (sharp, balanced highest share + reply potential) and **Alternative B** (a genuinely different template/angle; **when the topic has natural controversy, make Alternative B the higher-friction `sharp-edge` take** that takes a clearer stance to spark debate and Quote-Tweets).
   - `thread`: Post 1 must stand alone if nobody clicks through; each self-reply adds exactly one new block of proof.
   - `quote`: Never summarize the quoted post; open directly with the missing variable, edge case, or your own number.
   - `reply`: Must add a new data point, correction, or boundary condition where the OP is still right. Explicitly note that replies have narrower reach than Quote-Tweets or originals.
   - `series`: 3 distinct hooks built on the same Fact Sheet; note to space them at least 12–24 hours apart.

---

### Step 5: Mandatory De-AI Pass via `humanizer` Skill

Before scoring any draft, run **every candidate post and self-reply** through a strict de-AI pass:

1. **Invoke `humanizer`**:
   - Check if the `humanizer` skill is available in your environment (e.g., `~/.gemini/config/skills/humanizer/SKILL.md` or the session's installed skills list) and read it if not already loaded.
   - If `humanizer` is not installed on the user's machine, apply the built-in English AI-Slop & Translationese checklist in [references/templates-and-ai-tells.md](./references/templates-and-ai-tells.md).
2. **Apply `humanizer` privately to all post copy**:
   - **Protect locked facts first**: Never alter numbers, direct quotes, entity names, dates, causal boundaries, or the strength of the author's conclusion.
   - **Kill LLM & LinkedIn-bro tells**: Remove `not just X, but Y` false contrasts, staged run-ups (`Here's the thing`, `Let's dive in`), moralizing one-line closers (`That's the real win`, `Let that sink in`), deep-sounding filler (`at its core`, `the architecture of`), stock AI words (`delve`, `landscape`, `quietly`, `robust`, `pivotal`, `game-changer`, `underscore`), forced triads, em-dash overuse (`— ... —`), and bold-label bullet spam (`- **Speed:** ...`).
   - **Kill non-native translationese**: Replace stiffness like `With the rapid development of`, `In today's era`, `As we all know`, `pain point`, `empower`, `very worth trying`, or awkward passive constructions with plain, natural spoken English.
   - **Read aloud test**: Would a real engineer, founder, or researcher in San Francisco or London actually type this on X? Preserve the author's dry humor, casual contractions, and sharp edge.
3. **Keep the pass silent**: Apply edits internally and output only the finished polished post (unless the user explicitly asks to see the before/after de-AI diff).

---

### Step 6: 6-Dimension Quality Gate (100 Points; Floor = 75)

Score **Main Post A** internally before delivering. If total `< 75`, any single dimension `< 10`, or any fact is fabricated, revise before replying:

| Dimension | Max | Full Marks | 0-Point Fail |
|---|---:|---|---|
| **Hook (Above the Fold)** | 20 | Lines 1–2 name concrete entities + stark contrast, number, or "stop doing X" | Throat-clearing, vague pronoun, or buried payoff |
| **Specificity** | 20 | 2+ locked numbers, names, or concrete boundaries from the Fact Sheet; zero fabrication | Adjectives without evidence (or any invented stat → auto 0) |
| **Scan & Dwell** | 15 | Clean line rhythm, zero-click native (links moved to reply), easy 2-second scan | Wall of text or raw external link in main post |
| **Reply & Share Pull** | 15 | Narrow, falsifiable closing question, defensible tension/tradeoff, or standalone Slack-worthy receipt/table | Dead-end statement, polite fence-sitting, or `Thoughts?` |
| **Stranger Test** | 15 | Hide the handle and a cold US/EU reader understands the exact debate in 3 seconds | Relies on prior post or unexplained insider jargon |
| **Native Human Voice** | 15 | Passed `humanizer`; idiomatic US/EU tone with zero AI tells or translationese | Noticeable LLM cadence, hype-bro filler, or Chinglish |

---

### Step 7: Output Format

Keep the response crisp and ready to paste:

1. **Diagnosis** (≤ 4 lines): Mode + Template + Top root causes (`code — spot — edit`) + 1-line Locked Fact Sheet.
2. **Main Post A**: One clean code block, ready to copy-paste (if links/extra proof exist, place **Self-Reply #1** directly below).
3. **Alternative(s)**: Structural Alternative B for `optimize`; 3 spaced angles for `series`; Post 1 + numbered self-replies for `thread`.
4. **Score**: One line with all 6 scores + total (confirming `humanizer` pass complete).
5. **Publish Playbook** (≤ 3 lines):
   - **First 30–60 min**: Reply back to early commenters to trigger back-and-forth thread boost.
   - **US/EU Timing & Assets**: Optimal overlap window (`8:00–11:00 AM ET` / `13:00–17:00 UTC`), external links in Self-Reply #1, optional 1-line visual receipt suggestion, and no burst-posting in the same hour.
   - **Placeholders**: List any `[FILL: ...]` items the user needs to plug in before hitting Post.

---

## Hard Rules

1. **Zero fabrication**: Never invent numbers, rankings, pricing, dates, quotes, or test runs outside the user's input.
2. **Facts vs. estimates**: Label every calculation or estimate explicitly; never present opinion as verified fact.
3. **No fake guarantees**: Never promise impressions, follower counts, or "the algorithm will push this."
4. **Original & Quote priority**: When the user wants reach, ship an original post or Quote-Tweet—not a low-reach reply.
5. **Concentrate momentum**: Put all strength into one main post; move links and secondary proof into self-replies.
6. **Stranger test**: Hide the username—the first two lines must still make complete sense to a cold US/EU reader.
7. **Productive conflict, zero personal attacks**: Challenge claims, incentives, benchmarks, pricing, and design choices sharply to invite debate—never attack individuals, fabricate outrage, or use cheap engagement bait.
8. **Mandatory `humanizer` gate**: Never ship copy that still carries LLM phrasing, LinkedIn-bro clichés, or literal translationese.
