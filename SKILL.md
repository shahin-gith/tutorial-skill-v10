---
name: tutorial-skill-v10
description: Tutorial Skill V10 (MS series) — vertical problem→myth→numbered-causes→metaphor→data→fix tutorial explainer. Chapter pill + step-progress dots, heading only at top (≥92px), centre phone/icon diagram animated as a continuous PROCESS (bars drain/fill, objects accumulate, signal searches), hero %/number data beat, everyday metaphor visual for abstract mechanisms. LIGHT (lite) pastel background rotating per chapter with subtle dynamic motion, small AI tag one corner, NO subtitle below, NO brand text. Use for tech/daily-life "why does X happen / how to fix X" tutorials with 3–5 numbered causes. Distinct from Explanation Tutorial MS Skill V9 (chapter-card system explainer, no chapter pill/progress/numbered causes) and Motion Graphics MS V10 (map-route).
---

# Tutorial Skill V10 — Problem → Myth → Causes → Fix (Vertical)

> MS series. Technique derived from reference analysis
> `~/workspace/skill-reference-analysis/ref-1137030142726114-2026-12-19/ANALYSIS.md`
> (technique only, nothing copied; reference's dark background NOT adopted).
> Carries Shahin's approved V9 rules: no subtitle, no brand, small AI tag,
> heading only, lite background, process animation, bigger text.

## Quick start
- **Inputs:** problem topic, verified facts with source, approved Bengali
  script (hook/myth → 3–5 numbered causes → fix), voice, channel/page name.
- **Output:** 1080×1920 vertical MP4, 30 fps, Bengali voice, chapter pill +
  heading ≥92px at top, one centre process diagram at a time, step-progress
  dots, small "AI" tag in one corner. **No subtitle. No brand text.**
- **Run order:** topic → script approval → cause/metaphor/element list shown
  → render → motion-strip frame-check → show → upload only with permission.
- **Example:** `examples/tutorial-skill-v10-example-20s.mp4` (~21s,
  "ফোনের চার্জ দ্রুত শেষ হয় কেন?" — myth, 3 causes process-animated:
  brightness slider rises → battery bar drains; background apps wake CPU
  one by one; weak signal searching arcs loop; then fix: slider down,
  apps close, battery stabilises).

## When to use / direction
Use when the topic is a **felt problem with countable causes and a fix**:
phone slows / battery drains / internet slow / bill high / sleep poor.
The numbered-cause ladder + progress dots is the point — viewer waits for
cause 2, 3 and the fix. For "how a hidden system works" without a problem
ladder, use Explanation Tutorial MS Skill V9 instead. Map/route = Motion
Graphics MS V10; 3D machine/city = V11/V12; AI-tool lists = V3/V5.

## 1. Purpose & scope
Turns "why does this happen to me?" into a watchable tutorial: hook problem,
kill the common myth, walk numbered causes one by one with a metaphor and a
hero number each, end with a doable fix. Solves flat listicle cards where
causes appear as finished text and nothing visibly happens.
- **In scope:** tech/daily-life problem tutorials, 3–5 causes, vertical
  Reels/shorts and vertical big videos (20s–3min), Bengali first.
- **Out of scope:** system/history explainers (V9), maps (MS V10), 3D
  (V11/V12), presenter/listicle formats, horizontal (ask Shahin first),
  Islamic topics needing V1/V2 subtitle routing (channel rule wins),
  unverifiable health/money claims.

## 2. Fixed vs variable
| Fixed every run | Variable per topic |
|---|---|
| 1080×1920, 30 fps, vertical | Topic, causes, facts, hero numbers |
| Structure: problem hook → myth → numbered causes (one chapter each) → metaphor/data beat inside causes → fix → conclusion | Cause count 3–5, metaphor object per cause |
| **LIGHT (lite) background only**: cream #FFF6E8 → mint #E2F6EC → sky #E3F0FF → peach #FFE9DC rotating per chapter, smooth crossfade, never dark/saturated, never same colour twice running; subtle drifting soft shapes/dot grid/glow | Starting colour, exact lite shade |
| Top **chapter pill** (সমস্যা/মিথ • কারণ ১/৩ • সমাধান) + heading below it ≥92px Baloo Da 2, one accent word; heading is the only headline text | Pill/heading wording |
| **Step-progress dots** for the causes (filled = done, ring = current), small, below centre diagram | Dot count = cause count |
| **NO subtitle below, NO brand/page/kicker/source text**; small "AI" tag one corner (top-right default); source in caption only, never spoken | AI corner if Shahin asks |
| Centre diagram = **continuous PROCESS animation**, voice-matched one by one: show what comes from what (slider rises → energy flows → battery bar drains; app tiles wake CPU one by one; searching arcs expand/loop). Static finished card fade-in = defect. One subject focus at a time; previous flows/fades out | Diagram/metaphor per cause, code-drawn exact subject preferred |
| **Hero number** (%/MB/×/minutes) large in the data beat, counting/filling with the bar, Bengali numerals | Which number, verified only |
| Metaphor visual for abstract mechanism (table/basket/tank style), shown then crowded/drained to prove the point; never repeated across causes/videos | Metaphor choice |
| Visual = literal spoken subject every frame; no repeated visual; normal speed voice/motion; fade+rise ease-out, stagger on naming word | Timing per line |
| Soft copyright-free music low/half volume (none for Islamic); AI label + small "AI" text | Voice, track |
| Gates: topic → script → elements → render → show → upload permission | — |

Conflicts with a fixed element are raised with Shahin, never silently drifted.

## 3. Steps (each output feeds the next)
1. **Verify facts.** Every cause, number and fix from a trusted source;
   unverifiable = leave out and say so. Output: fact list + source (caption).
2. **Script the ladder.** Hook problem (≤10s) → myth line → causes numbered
   এক/দুই/তিন in voice, one idea each → fix → conclusion. Plain Bengali, no
   jargon. Mark the naming word triggering each process stage.
   **Gate: Shahin approves script.**
3. **Cause/metaphor/element list.** Per cause: diagram, metaphor object,
   hero number, process chain (subject → action → result). **Gate: approved.**
4. **Voice + timing.** Bengali TTS per line
   (`/opt/hatch/bin/tts speak --language bn`), measure durations,
   `silencedetect` check; chapter = voice + ~0.22s. Output: render timing.
5. **Build process animation.** Rotate lite pastel + subtle background
   motion; chapter pill + heading top; progress dots; AI tag corner.
   Animate every link continuously on its naming word — travel, fill/drain,
   accumulate one by one, search loop, close one by one, check drawing.
6. **Text.** Heading ≥92px; pill ≥40px; hero number ≥110px; diagram labels
   ≥36px, minimal. Fonts `~/workspace/fonts/` Baloo Da 2 / Noto Sans
   Bengali, Poppins for AI/numbers; measure text inside boxes; draw
   ✓/✕/icons with shapes (Bengali font tofu).
7. **Render + check.** PIL frames → FFmpeg 30 fps, crossfade chapters, mux
   voice + music low volume, loudnorm I=-16 TP=-1.5. Motion strip (fps=1
   tile) + one frame per chapter: process visibly advancing each second,
   subject = spoken line, dots correct, text in safe zone, colour rotated,
   no repeat visual, normal speed. Fix defects only, versioned filename.
8. **Show, upload only with permission.** Thumbnail made with video,
   uploaded after upload; AI label; short caption, hashtags at end, source
   small in caption; Google Trends SEO where channel rule applies.

## 4. Do's & Don'ts
**Do:** hook with the felt problem; bust myth early; number causes in voice
and pill; one cause fully process-animated before the next; metaphor +
hero number per cause where honest; end with a doable fix + conclusion.
**Don't:** dark/saturated background (reference look); subtitle or brand
text; static cause cards; all causes on screen together; invented
numbers/causes/fixes; repeated visual/metaphor; mismatched subject;
copy reference content/branding; slow voice; end-card; render/upload
without permission.

## 5. No guessing
- Reference unknowns: exact font/easing/voice/music unknown — defaults
  Baloo Da 2 / Noto Sans Bengali, ease-out, Bengali TTS, soft copyright-free
  music; assumptions marked where used.
- Unclear cause/number/fix → one concrete question to Shahin + proposed
  default; never invent a statistic to fill the hero-number beat (use a
  qualitative bar instead).
- Diagram not matching exact subject → redraw; never ship near-enough.
- Horizontal, realistic render, or music on Islamic topic → ask first.

## 6. Prompt template
```
Topic/problem: <why X happens> | Channel: <page> | Length: <target>
Verified facts (source): <causes, numbers, fix>
Heading (stays): <problem question>
Myth line: <common wrong belief, busted>
Cause 1: <line> | process: <subject → action → drains/fills result> | metaphor/hero: <>
Cause 2: <line> | process: <one-by-one accumulation → result> | metaphor/hero: <>
Cause 3: <line> | process: <search/loop → result> | metaphor/hero: <>
Fix: <line> | process: <reverse actions one by one → stable/check>
Style: Tutorial Skill V10 (MS series) — chapter pill + step-progress dots,
heading ≥92px top only, centre PROCESS animation voice-matched one by one,
hero number, rotating LIGHT pastel cream/mint/sky/peach, small AI tag,
NO subtitle, NO brand text.
Gates: script approval → elements → render → frame-check → show → upload permission.
```

## Checklist
- [ ] Facts/numbers/fix verified; hook ≤10s; myth busted; conclusion at end
- [ ] Script approved; causes numbered; naming-word triggers marked
- [ ] Elements/metaphors stated and approved before building
- [ ] Voice per line measured (silencedetect checked)
- [ ] Lite pastel rotates, never dark, subtle background motion
- [ ] Chapter pill + heading ≥92px; NO subtitle/brand; AI tag one corner
- [ ] Each cause a continuous process (what comes from what visible),
      one subject at a time, progress dots correct, hero number honest
- [ ] No repeated visual; literal subject match; normal speed
- [ ] Motion-strip + frame-check passed; shown; upload only with permission
