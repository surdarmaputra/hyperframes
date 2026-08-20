# HyperFrames — Overview & YouTube Feasibility

> Snapshot: 2026-08-20 · repo `surdarmaputra/hyperframes` (fork of `heygen-com/hyperframes`)

---

## 1. What this project is

**Write HTML → render deterministic MP4.** Video-as-code framework, Apache-2.0, built by HeyGen, designed to be driven by AI coding agents.

```mermaid
flowchart LR
  A[HTML + CSS + media<br/>data-* timing attrs] --> B[Headless Chrome<br/>seek frame-by-frame]
  B --> C[FFmpeg<br/>encode + audio mix]
  C --> D[MP4 / WebM / MOV<br/>16:9 · 9:16 · 1:1]
  E[AI agent + 20 skills] -.writes.-> A
```

| Aspect          | Detail                                                                                |
| --------------- | ------------------------------------------------------------------------------------- |
| Authoring model | Plain HTML/CSS + `data-start` / `data-duration` / `data-track-index`, `class="clip"`  |
| Animation       | GSAP (default), CSS, Anime.js, WAAPI, Lottie, Three.js, TypeGPU — all seek-safe       |
| Rendering       | Local (Node 22+ & FFmpeg), Docker, AWS Lambda, GCP Cloud Run, or HeyGen managed cloud |
| Determinism     | No `Date.now()`, no unseeded random, no render-time fetch → same input = same video   |
| Positioning     | HTML-native alternative to Remotion (React-native)                                    |
| Surfaces        | CLI · Studio (browser editor) · Player web component · SDK · registry catalog         |

---

## 2. Statistics

| Metric                         | Value                                                                                                               | Source                           |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| Latest commit (this checkout)  | `f0e6373` · `fix(studio): capture the storyboard frame hero at full resolution (#3338)` · Miguel Ángel · 2026-08-19 | local git                        |
| GitHub stars                   | **~42k**                                                                                                            | shields.io / repo page, Aug 2026 |
| Forks / watchers / open issues | ~4.0k / 119 / 35                                                                                                    | repo page                        |
| npm `hyperframes` version      | **0.8.4**                                                                                                           | npm registry                     |
| npm downloads — last 7 days    | **211,943**                                                                                                         | npm API                          |
| npm downloads — last 30 days   | **904,193**                                                                                                         | npm API                          |
| License / runtime              | Apache-2.0 · Node ≥22 · FFmpeg                                                                                      | repo                             |
| Catalog size                   | 154 blocks · 220 components · 20 agent skills                                                                       | repo tree                        |

> ⚠️ One aggregator cached 33k stars; live badge reports 42k → use ~42k.

---

## 3. Capabilities

Format → **input → prompt → output → result**

| #   | Capability                                              | Input → Prompt → Output                                                                                                                                                                                    |
| --- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Product launch video** (`/product-launch-video`)      | website URL / script → "make a 45s launch video, 9:16" → MP4 30-90s → auto-captures the real site, builds scenes, VO, music                                                                                |
| 2   | **Faceless explainer** (`/faceless-explainer`)          | plain text/topic → "explain X in 60s" → MP4 → 100% LLM-invented visuals (typography, diagrams, data-viz), no stock footage                                                                                 |
| 3   | **PR → video** (`/pr-to-video`)                         | GitHub PR URL → "turn this PR into a changelog video" → MP4 → animated code diffs + narration                                                                                                              |
| 4   | **Captions on existing footage** (`/embedded-captions`) | your MP4 → "add kinetic captions, 9:16" → MP4 → transcribed verbatim rail + emphasis hits; footage untouched                                                                                               |
| 5   | **Talking-head recut** (`/talking-head-recut`)          | podcast/interview MP4 → "add lower-thirds + pull-quotes synced to transcript" → MP4 → graphic overlay layer on top of the clip                                                                             |
| 6   | **Motion graphics** (`/motion-graphics`)                | brief → "logo sting / stat count-up, 6s" → MP4 **or transparent WebM/MOV** → drop-in overlay for any NLE                                                                                                   |
| 7   | **Music → video** (`/music-to-video`)                   | audio track (+ images/clips) → "beat-synced promo" → MP4 → cuts land on the detected beat grid (`hyperframes beats`)                                                                                       |
| 8   | **Slideshow / deck** (`/slideshow`)                     | outline → "pitch deck with fragment reveals" → navigable HTML deck (not video)                                                                                                                             |
| 9   | **General / companion** (`/general-video`)              | anything else → freeform → MP4, any length                                                                                                                                                                 |
| 10  | **Media OS** (`/media-use`)                             | intent string → `resolve --type bgm\|sfx\|image\|icon\|logo\|voice\|video` → frozen local file + ledger → HeyGen catalog (10k tracks, 75k vectors), TTS voiceover, avatar video, bg-removal, transcription |
| 11  | **Audio mix** (`/hyperframes-audio`)                    | placed audio → "duck music under VO" → mixed render → EQ/compressor/limiter/reverb + automation envelopes                                                                                                  |
| 12  | **Registry install**                                    | `npx hyperframes add data-chart` → block/component wired into composition → 154 blocks incl. `yt-lower-third`, `yt-vertical-fill`, `yt-comment-card`                                                       |
| 13  | **Figma / Remotion import**                             | Figma file or Remotion JSX → port → HyperFrames HTML composition                                                                                                                                           |
| 14  | **Render & QA loop**                                    | composition → `lint` → `check` (headless gate: runtime errors, layout, WCAG contrast) → `preview` → `render`                                                                                               |
| 15  | **Templating / batch**                                  | one composition + `--variables` JSON → `render-batch` → N MP4s → automated content pipelines                                                                                                               |

---

## 4. Relevance to YouTube / Shorts

### 4.0 Verdict up front

✅ **Strong fit** for: faceless explainers, tech/dev channels, product & changelog videos, data-viz shorts, kinetic-caption repurposing, animated overlays.
❌ **Wrong tool** for: vlogs, cinematic B-roll generation, timeline-style editing of raw footage, anything where you want to drag clips in a GUI.

### 4.1 What it can produce — honestly

| Content type                                                       | Fit        | Notes                                                                                                |
| ------------------------------------------------------------------ | ---------- | ---------------------------------------------------------------------------------------------------- |
| Faceless explainer / listicle / "how it works"                     | 🟢 best    | Native workflow, VO + captions + motion, 30-90s sweet spot                                           |
| Tech / dev channel: PR walkthrough, changelog, release notes       | 🟢 best    | Unique differentiator, no competitor does this                                                       |
| Data-viz / chart-race / stat shorts                                | 🟢 best    | Registry blocks + deterministic animation                                                            |
| Product demo / site tour                                           | 🟢 strong  | Auto-captures the live site                                                                          |
| Caption/subtitle repurposing of your own footage                   | 🟢 strong  | Transcribe → styled kinetic rail                                                                     |
| Podcast clip → shorts with overlays                                | 🟡 good    | Overlays yes; but you pick the clip, it won't find the best moment for you (silence-cut helper only) |
| Music/lyric video                                                  | 🟡 good    | Beat-synced; visuals still authored, not generated                                                   |
| Talking-head main content                                          | 🟡 partial | Needs your footage or a HeyGen avatar clip (paid credits)                                            |
| Vlog / real-world B-roll / cinematic AI footage                    | 🔴 no      | Not a generative video model. Local LTX fallback is 512×320 toy-grade                                |
| Multi-track NLE editing (ripple, J/L cuts, color grading timeline) | 🔴 no      | Not an editor; it's a renderer                                                                       |

**Hard limitations:** ceiling ~3 min per workflow (longer only via `/general-video`); no GUI timeline-first editing; every visual is code, so "make it look like real life" = you must supply the footage; render time scales with frames (browser seek per frame, not realtime).

### 4.2 Can it generate animation?

**Yes — this is the core competency.** Seek-safe GSAP/CSS/Three.js/Lottie timelines, 154 prebuilt blocks, 220 components, shader transitions, a whole motion-doctrine skill set. Text, shapes, charts, UI mockups, 3D, particles, kinetic type → all animatable and deterministic.

### 4.3 Can it generate a real-person visual?

**Not natively — via HeyGen integration only.**

```mermaid
flowchart LR
  S[script text] --> H[heygen video create<br/>type: avatar]
  I[photo of a person] --> H2[heygen video create<br/>type: image → lip-sync]
  H --> M[presenter.mp4 as local asset]
  H2 --> M
  M --> C[HyperFrames composition<br/>+ scenes, captions, graphics]
  C --> R[final MP4]
```

- ✅ Script-driven avatar clip (HeyGen public avatars + starfish voices) → costs credits
- ✅ Image-to-video: animate any still photo of a person into a lip-synced talking clip
- ✅ `remove-background` → transparent presenter over designed scenes
- ❌ No native face/human generation inside HyperFrames itself
- ❌ Local LTX 2.3 fallback is low-res generic footage, not a presenter

### 4.4 Can it combine existing video + add ornaments/text?

**Yes — its second-strongest use case.** `<video class="clip">` is a first-class element; overlays composite on top.

| Ornament                                                   | Available                                        |
| ---------------------------------------------------------- | ------------------------------------------------ |
| Kinetic captions / subtitle rail                           | ✅ `/embedded-captions` + 20+ caption components |
| Lower-thirds, pull-quotes, data callouts, PiP, side panels | ✅ `/talking-head-recut`                         |
| Charts, maps, counters over footage                        | ✅ registry blocks                               |
| Transitions / shaders / VFX between clips                  | ✅ shader-transitions package                    |
| Transparent overlay export for your own NLE                | ✅ `render --format webm/mov`                    |
| Color grade / LUT / film treatments                        | ✅ `hyperframes media-treatment`                 |

### 4.5 Can it edit existing video?

**Partially — programmatic, not NLE.**

| Operation                                                                 | Support                                             |
| ------------------------------------------------------------------------- | --------------------------------------------------- |
| Trim / cut a slice                                                        | ✅ `data-start` + `data-duration`, or media-use cut |
| Reframe 16:9 → 9:16 crop                                                  | ✅                                                  |
| Stitch / montage multiple clips                                           | ✅ tracks + timeline attrs                          |
| Transcript-based ("text") editing                                         | ✅ transcribe → cut by words                        |
| Silence-cut / dead-air trim                                               | ✅ helper script                                    |
| Audio ducking, loudness normalize                                         | ✅                                                  |
| Drag-and-drop timeline UI                                                 | 🟡 Studio exists but is "available, evolving"       |
| Frame-accurate manual trimming by eye, keyframed color, masking rotoscope | ❌ use Resolve/Premiere                             |

### 4.6 How to produce a YouTube Short — steps

```mermaid
sequenceDiagram
  participant You
  participant Agent as AI agent (Claude Code)
  participant CLI as hyperframes CLI
  You->>Agent: npx hyperframes init short && install skills
  You->>Agent: "/hyperframes → 45s Short, 9:16, topic X, VO + captions"
  Agent->>Agent: pick workflow → plan beats → write HTML
  Agent->>CLI: media-use resolve (bgm / voice / images)
  Agent->>CLI: lint + check (structure, runtime, contrast)
  Agent->>CLI: preview (browser, live reload)
  You-->>Agent: revision notes
  Agent->>CLI: render --output short.mp4
  CLI-->>You: 1080x1920 MP4 → upload
```

Setup once:

```bash
npx hyperframes init my-short && cd my-short
npx hyperframes skills update          # core agent skills
npx hyperframes doctor                 # verify Node 22 + FFmpeg
```

### 4.7 Cost to produce

| Path                             | Price                                                                                     | Notes                                                           |
| -------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **Local render**                 | **$0**                                                                                    | Your CPU + FFmpeg. Only real cost = render time                 |
| Docker / self-host               | $0 + machine                                                                              | Same engine, containerized                                      |
| AWS Lambda / GCP Cloud Run       | your cloud bill                                                                           | Distributed render, no HeyGen involvement                       |
| **HeyGen managed cloud render**  | reported **$0.10/min @1080p30 → $0.30/min @4K60** ¹                                       | repo docs confirm 4K billed **1.5×**; 200 MB project upload cap |
| HeyGen TTS voice / catalog media | free allowance on signed-in account, then credits                                         | `hyperframes auth login`                                        |
| HeyGen avatar (real presenter)   | credits: Avatar III **3 cr/min**, Avatar IV/V **20 cr/min**                               | Free plan = 3 videos/mo                                         |
| HeyGen plans                     | Creator **$29/mo** (600 cr) · Pro **$49/mo** (1,000 cr) · Business **$149/mo** (1,500 cr) | extra credits ~$0.05 each                                       |
| Agent tokens (Claude/Codex)      | your LLM bill                                                                             | usually the dominant cost for a one-off                         |

¹ per-minute HyperFrames cloud rate comes from third-party pricing write-ups, not the repo docs — verify in your HeyGen dashboard before budgeting.

**Realistic per-Short cost:** `$0` if rendered locally with no avatar → **~$0.05–0.10** with HeyGen cloud render → **~$1–2** if it includes a 1-min Avatar IV presenter.

### 4.8 Short verdict

> **Use it as a motion-graphics + captions engine driven by an agent, not as a video editor or an AI footage generator.**
>
> - 🟢 Faceless explainers, dev/tech content, data shorts, repurposing your own clips with captions/overlays → excellent, near-zero marginal cost, fully scriptable/batchable.
> - 🟡 Talking-head content → possible, but the human comes from HeyGen credits or your camera.
> - 🔴 Anything needing real-world footage generation or hands-on timeline editing → wrong tool.
>
> **Biggest edge for a channel:** determinism + templating. One composition + a variables JSON → 50 on-brand Shorts in a batch render. That's a content pipeline, not a video editor.

---

## 5. Example showcase

**In this repo** (`registry/examples/`): `product-promo` · `startup-pitch` · `kinetic-type` · `nyt-graph` · `airbnb-deck` · `swiss-grid` · `vignelli` · `slideshow-demo` · `decision-tree` · `motion-blur` · `warm-grain` · `vscode-theme-visualizer`

**Official showcase** — <https://hyperframes.heygen.com/showcase> (many with source):

| Piece                             | What it proves                                  |
| --------------------------------- | ----------------------------------------------- |
| HeyGen × Stripe launch (4K)       | Broadcast-grade output, 100% HyperFrames        |
| SpaceX explainer                  | Data-viz + motion at scale                      |
| PR → video                        | GitHub PR rendered as a reveal                  |
| Music to video                    | Beat-synced cutting                             |
| VFX reel                          | Shaders and effects                             |
| Website → video                   | URL in, promo out                               |
| Figma → HyperFrames               | Design-to-motion pipeline                       |
| Srinika × Mercury (30.56s @25fps) | Avatar footage composited into a designed piece |
| THE OBLIST (38.58s @60fps)        | Frame-by-frame recreation fidelity              |

Also: [hyperframes.dev](https://www.hyperframes.dev/) playground (remixable community projects + `frame.md` design templates), [catalog](https://hyperframes.heygen.com/catalog/blocks/data-chart), [docs](https://hyperframes.heygen.com/introduction).

---

### Sources

GitHub repo & badges · npm registry API (`hyperframes` 0.8.4) · repo docs (`docs/deploy/cloud.mdx`, `docs/guides/avatar-presenter.mdx`, `docs/packages/cli.mdx`, `skills/media-use/`) · [HeyGen pricing](https://www.heygen.com/pricing) · [HeyGen API pricing breakdown](https://www.g2.com/articles/heygen-api-pricing) · [Arcade: HeyGen pricing 2026](https://www.arcade.software/post/heygen-pricing) · [HyperFrames showcase](https://hyperframes.heygen.com/showcase)
