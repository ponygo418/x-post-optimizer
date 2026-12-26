# Worked Before / After Examples

Three end-to-end demonstrations of `x-post-optimizer` (targeting English-speaking US/EU X audiences, including the `humanizer` de-AI pass).

---

## Example 1: Rough English Benchmark Draft → `optimize` (`i-calculated`)

### Raw Input
> Today I want to share some thoughts on LLM API pricing. Many developers default to the flagship model for everything because it scores 4% higher on benchmarks. I looked at our logs from last month: 78% of our 2.4M requests were simple JSON extraction and classification. Switching just those calls from a $15/1M output model to a $0.60/1M output model cut our monthly bill from $4,200 to $1,180 with zero drop in schema pass rate (99.3% vs 99.4%). Really makes you think about routing. Thoughts?

### Diagnosis
- Mode: `optimize` | Template: `i-calculated` | Root causes:
  - `throat` — Line 1 ("Today I want to share some thoughts...") wastes the above-the-fold hook.
  - `no-ask` — Ends with `Thoughts?`, giving readers nothing concrete to answer.
  - `ai-slop` — "Really makes you think about routing" is a weak moralizing closer.
- Locked Facts: 4% flagship benchmark gap; 2.4M monthly requests; 78% JSON extraction/classification; $15/1M vs $0.60/1M output; bill $4,200 → $1,180; schema pass rate 99.3% vs 99.4%.

### Main Post A
```text
We cut our LLM bill from $4,200/mo to $1,180/mo without touching quality.

Last month's logs across 2.4M requests:
- 78% were plain JSON extraction and classification
- Flagship model ($15/1M output): 99.4% schema pass rate
- Smaller model ($0.60/1M output): 99.3% schema pass rate

Paying 25x more for a 4% benchmark lead only made sense on the remaining 22%.

What's your routing threshold before you drop down to a smaller model?
```

### Alternative B (`stop-doing-x`)
```text
Stop defaulting every API call to a $15/1M flagship model.

Across 2.4M production requests last month, 78% of our traffic was simple JSON extraction and classification:
- Keep flagship ($15/1M output) for the hard 22%
- Route extraction/classification to a $0.60/1M model (99.3% vs 99.4% schema pass rate)
- Result: $4,200/mo → $1,180/mo

Are you routing by task type yet, or still running one model across the whole stack?
```

### Score
Hook 19/20 · Specificity 20/20 · Scan & Dwell 15/15 · Reply & Share Pull 14/15 · Stranger Test 15/15 · Native Human Voice 15/15 = **98/100** (`humanizer` pass complete).

### Publish Playbook
- **First 30–60 min**: Reply to developers sharing their own routing splits or eval setups—multi-turn engineering threads get strong Out-of-Network lift.
- **US/EU Timing & Asset**: Post around `9:00 AM ET` (`14:00 UTC`); attach a clean redacted screenshot of the `$4,200 → $1,180` billing chart as a visual receipt.

---

## Example 2: Chinese Developer Notes + External Link → `from-notes` (`before-after`)

### Raw Input
> 我们最近把视频配音功能从云端上传改成100%浏览器本地跑了（WebCodecs + FFmpeg.wasm兜底）。之前上传一个50MB的MP4经常要等20-40秒，还很多人担心隐私不敢传公司产品视频。现在本地打开不到0.5秒，导出的视频画质无损重封装，服务器带宽成本直接归零。缺点是老旧浏览器导出会慢一点。链接：https://example.com/studio

### Diagnosis
- Mode: `from-notes` | Template: `before-after` | Root causes:
  - `outlink` — External URL in the main draft would throttle reach; moved to Self-Reply #1.
  - `translationese` — Direct translation would sound stiff; rebuilt natively for US/EU builders.
  - `no-ask` — Needed one concrete engineering question to invite browser/media devs to reply.
- Locked Facts: Video dubbing moved to 100% browser-local; WebCodecs + FFmpeg.wasm fallback; 50MB MP4 upload wait 20–40s → <0.5s local open; lossless video remux; server bandwidth cost → $0; caveat: slower export on older browsers; URL `https://example.com/studio`.

### Main Post A
```text
We moved our video dubbing tool from cloud uploads to 100% in-browser processing.

What changed on a 50 MB MP4:
- Wait time before editing: 20–40s upload → under 0.5s local open
- Video quality: lossless remux via WebCodecs (FFmpeg.wasm fallback)
- Server video bandwidth bill: dropped to $0
- Privacy: users stopped hesitating to load unreleased product footage

The honest catch: export runs slower on older browsers without WebCodecs.

For anyone building media tools in the browser, where did WebCodecs bite you in production?
```

**Self-Reply #1 (keep main post zero-click native):**
```text
If you want to poke at the browser-local timeline yourself: https://example.com/studio
```

### Score
Hook 18/20 · Specificity 20/20 · Scan & Dwell 15/15 · Reply & Share Pull 14/15 · Stranger Test 15/15 · Native Human Voice 15/15 = **97/100** (`humanizer` pass complete).

### Publish Playbook
- **First 30–60 min**: Engage with web-media / FFmpeg devs comparing WebCodecs codec quirks across Safari vs Chrome.
- **US/EU Timing & Asset**: Post at `9:30 AM ET` (`14:30 UTC`) paired with a crisp 12-second native screen recording of the `< 0.5s` local file open.

---

## Example 3: Reacting to a Viral Post → `quote` (`quote-angle`)

### Raw Input
> Quote-tweeting a big account saying "Context windows are 1M tokens now so RAG is dead."
> My notes: We tested stuffing 350k tokens of internal docs vs hybrid search + 12k context on 60 support tickets. Latency jumped from 1.8s to 11.4s TTFT and cost per query went up 14x, while accuracy was basically tied (88% vs 86%). RAG isn't dead for latency-sensitive apps.

### Diagnosis
- Mode: `quote` | Template: `quote-angle` | Root causes:
  - `recap` — Avoid repeating "People say RAG is dead"; lead straight with the 60-ticket test delta.
  - `no-share` — Tightened into a crisp 3-line receipt easy to copy-link into engineering Slack.
- Locked Facts: 350k raw context vs hybrid search + 12k context; 60 support tickets; TTFT 1.8s → 11.4s; cost 14x higher; accuracy 88% vs 86%.

### Main Post A
```text
We tested this on 60 real support tickets: 350k-token full context vs. hybrid search + 12k context.

- Accuracy: 88% vs. 86% (nearly tied)
- Time to first token: 11.4s vs. 1.8s
- Cost per query: 14x higher

Long context wins for one-off offline analysis. For live user-facing apps, latency and unit cost still keep RAG alive.

At what TTFT do your users start bouncing?
```

### Score
Hook 19/20 · Specificity 20/20 · Scan & Dwell 15/15 · Reply & Share Pull 15/15 · Stranger Test 15/15 · Native Human Voice 15/15 = **99/100** (`humanizer` pass complete).
