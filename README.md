# x-post-optimizer

An open-source Agent Skill that turns raw drafts, engineering notes, and benchmarks into crisp English X (Twitter) posts built for **US and European audiences**—designed specifically for small accounts (`< 50K` followers) that rely on substance instead of avatar clout.

Works with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, and any agent supporting the `SKILL.md` convention.

---

## Why This Exists

Most "viral tweet" prompts turn thoughtful builders into LinkedIn-style hype accounts—packing posts with *"It's not just X, it's Y"*, *"Let that sink in"*, fake urgency, and invented stats. On US and European tech/builder X, that cadence gets muted on sight, and negative signals (`Not Interested`, `Mute`, `Report`) kill small-account distribution fast.

`x-post-optimizer` takes the opposite approach:

- **Fact-locked**: Extracts an explicit Fact Sheet from your input first. Never invents metrics, prices, rankings, dates, or quotes—missing numbers become `[FILL: metric]`.
- **Grounded in X's actual ranking signals**: Optimizes for high-leverage out-of-network actions (**off-platform copy-link shares**, **replies + author back-and-forth**, **quote-tweets**, and **dwell time**) rather than cheap likes.
- **Zero-click native**: Moves external URLs into Self-Reply #1 and guards the ~280-character `Show more` fold.
- **Built-in de-AI gate (`humanizer`)**: Automatically invokes the `humanizer` skill (when installed) plus a built-in Western AI-slop & translationese kill list so posts read like a real engineer or founder in San Francisco or London—even when drafted from Chinese or non-native notes.
- **6-dimension 100-point gate**: Scores every main post before delivery (floor: `75/100`; any fabricated number auto-fails).

---

## Modes

| Mode | When to Use | Output |
|---|---|---|
| `optimize` *(default)* | Rewrite or tighten an existing draft | Diagnosis + Main Post A + Structural Alternative B + Publish Playbook |
| `thread` | Draft is too long for one post | Standalone Post 1 + 2–4 numbered self-replies |
| `from-notes` | Messy bullets, logs, or Chinese notes | Idiomatic English original post (+ optional Self-Reply #1 for links/receipts) |
| `quote` | React to a viral post with fresh proof | High-leverage Quote-Tweet (gets independent feed reach) |
| `reply` | Comment under a hot post | High-delta reply (notes reply reach ceiling) |
| `hotspot` | Breaking news + your own math/test | Data-led angle—never a generic news recap |
| `series` | Stretch one dataset across multiple days | 3 distinct hooks sharing one Fact Sheet, spaced out |
| `audit` | Diagnose only before rewriting | Root-cause codes + 6-dimension score + fix plan |

---

## Repository Structure

```text
x-post-optimizer/
├── SKILL.md                               # Main agent workflow & scoring gate
├── references/
│   ├── x-algorithm-playbook.md            # Ranking weights, small-account cold start & US/EU timing
│   └── templates-and-ai-tells.md          # 10 English skeletons + AI-slop & translationese kill list
├── examples/
│   └── before-after-examples.md           # 3 complete worked rewrites (EN draft, ZH notes, Quote-Tweet)
├── README.md
└── LICENSE
```

---

## Installation

### 1. Antigravity (Global — Available Across All Workspaces)

Copy this repository into your global skills directory:

- **macOS / Linux**: `~/.gemini/config/skills/x-post-optimizer/`
- **Windows**: `%USERPROFILE%\.gemini\config\skills\x-post-optimizer\`

```bash
git clone https://github.com/Ambrose-Zhang/x-post-optimizer.git ~/.gemini/config/skills/x-post-optimizer
```

### 2. Claude Code / Cursor / Codex (Project or User Skills)

Clone into your agent's skills folder:

```bash
# User-level (Claude Code)
git clone https://github.com/Ambrose-Zhang/x-post-optimizer.git ~/.claude/skills/x-post-optimizer

# Or workspace-level (shared with a team)
git clone https://github.com/Ambrose-Zhang/x-post-optimizer.git .agents/skills/x-post-optimizer
```

### 3. Optional Companion Skill: `humanizer`

Step 5 automatically checks whether a global `humanizer` skill is installed (for example `~/.gemini/config/skills/humanizer/SKILL.md`). If present, it runs your finished copy through `humanizer` first; if not, it falls back cleanly to the built-in English AI-slop & translationese checklist in `references/templates-and-ai-tells.md`.

---

## Usage Examples

Just paste a draft or raw notes and prompt naturally (in English or Chinese):

- *"Use `x-post-optimizer` to rewrite this draft for US/EU tech Twitter: ..."*
- *"Turn these benchmark notes into an English X post (`from-notes`): ..."*
- *"Audit why this tweet flopped (`audit`): ..."*
- *"Write a quote-tweet angle (`quote`) for this post using my numbers: ..."*
- *"Split this breakdown into a tight thread (`thread`): ..."*

See [examples/before-after-examples.md](./examples/before-after-examples.md) for full outputs.

---

## License

MIT — see [LICENSE](./LICENSE).
