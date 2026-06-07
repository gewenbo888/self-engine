# SELF ENGINE · 自我引擎 — Part Build Spec

You are building ONE part of an 18-part bilingual (English + 中文) interactive site called **Self Engine /
自我引擎**: a civilization-scale exploration of self-knowledge, identity, potential, and human
development. Tone: deep, beautiful, introspective, scientific, transformative — Apple elegance × Headspace
calm × DeepMind intelligence × museum storytelling. "A mirror for the human mind."

Each part lives in `_sections/partNN.html` and is concatenated into a scaffold. You write ONE `<section>`
plus ONE `<script>`. Output NOTHING else (no `<html>/<head>/<body>`, no markdown code fences).

## THE 18 PARTS (roman numerals = data-roman)

| NN | roman | EN title | 中文 | viz idea (one bespoke interactive canvas) |
|----|-------|----------|------|--------|
| 01 | I | Who Am I? | 我是谁？ | **Layers of Identity** — concentric/peelable layers: body→mind→personality→beliefs→roles→values; click a layer to isolate it |
| 02 | II | The Biological Self | 生物性的自我 | **Nature's Blueprint** — brain-systems / genes×environment×temperament interactive (sliders shift a developing trait) |
| 03 | III | The Psychological Self | 心理性的自我 | **Mental Architectures** — Big Five / cognitive-style explorer; drag trait sliders → a personality landscape morphs |
| 04 | IV | The Social Self | 社会性的自我 | **Constructed by Others** — relationship/influence network building a self node from family, culture, peers |
| 05 | V | Talents & Strengths | 天赋与优势 | **Strength Map** — interactive strength-mapping (rate domains → a radar/constellation of signature strengths) |
| 06 | VI | Intelligence | 智能 | **The Many Intelligences** — radar across logical/linguistic/spatial/emotional/social/creative; toggle profiles |
| 07 | VII | Values | 价值观 | **Values Constellation** — drag to rank values (freedom, achievement, family, knowledge, beauty, justice, compassion, exploration); see your operating system |
| 08 | VIII | Emotions | 情绪 | **Emotions as Information** — emotion wheel / valence-arousal field; click an emotion to see the signal it carries |
| 09 | IX | Motivation | 动机 | **Motivational Architectures** — intrinsic vs extrinsic, autonomy/mastery/purpose dials → a drive curve |
| 10 | X | Habits | 习惯 | **The Habit Loop** — cue→craving→response→reward simulator; show compounding of small actions over time |
| 11 | XI | Relationships | 关系 | **The Relational Self** — interactive relationship network; tune closeness/reciprocity → growth effects |
| 12 | XII | Purpose | 目的 | **Purpose Discovery** — overlapping circles (love / good-at / world-needs / meaning) → the converging zone |
| 13 | XIII | Career & Calling | 职业与志业 | **The Calling Intersection** — Talent × Passion × Contribution × Opportunity venn/field finder |
| 14 | XIV | Decision Making | 决策 | **Decision Simulator** — rationality vs intuition under uncertainty/risk; run choices, see outcomes distribution |
| 15 | XV | The Future Self | 未来的自我 | **Life Trajectories** — branching future-self simulation; choices bend divergent life paths |
| 16 | XVI | Self-Transformation | 自我蜕变 | **Self-Modifying System** — learning/adaptation/resilience loop; perturb the system, watch it re-stabilize & grow |
| 17 | XVII | The Philosophy of Self | 自我的哲学 | **The Observer** — does a permanent self exist? river-of-experience / no-self vs continuity visual toggle |
| 18 | XVIII | The Unified Model of Human Development | 人的发展统一模型 | **The Complete Map** — integrative model tying Biology+Psychology+Society+Values+Knowledge+Purpose+Action into one living diagram |

**Each part also doubles as a Self-Discovery tool where natural** (Part 03 = personality explorer, 05 =
strengths assessment, 07 = values mapping, 12 = purpose discovery, 14 = decision simulator, 15 =
future-self explorer, 18 = life-timeline/synthesis). For your part, make the interactive genuinely
exploratory — the user should learn something about themselves by adjusting it.

**AI Self Guide flavor:** where it fits (esp. Parts 01, 12, 15, 18) you may add a small "Reflective
Prompt" control — a button that surfaces an insightful, open-ended question (rotate through a hand-written
bilingual list). It must NEVER claim certainty; it only invites reflection. This is deterministic JS — NO
external API calls, NO fetch.

## SECTION HTML CONTRACT (copy this skeleton exactly, NN zero-padded, roman matching the table)

```
<section class="part" id="part-NN" data-part="N" data-roman="ROMAN" data-title-en="EN TITLE" data-title-cn="中文标题">

  <div class="part-head reveal">
    <div class="part-kicker"><span class="en">PART ROMAN · SHORT EN</span><span class="cn">第N部分 · 简短中文</span></div>
    <h2 class="part-title"><span class="en">EN TITLE</span><span class="cn">中文标题</span></h2>
    <p class="part-lead"><span class="en">One vivid framing sentence…</span><span class="cn">一句有力的引子……</span></p>
  </div>

  <div class="part-body reveal">
    <p><span class="en">…</span><span class="cn">…</span></p>
    <p><span class="en">…</span><span class="cn">…</span></p>
    <!-- 3 to 5 substantial bilingual paragraphs total -->
  </div>

  <div class="grid grid-3 reveal">
    <div class="card"><div class="ci">◷ LABEL</div><div class="ct"><span class="en">…</span><span class="cn">…</span></div>
      <div class="cb"><span class="en">…</span><span class="cn">…</span></div></div>
    <!-- 3–6 cards; or use <div class="stat"> with .sv/.sl/.sd for metrics -->
  </div>

  <div class="viz reveal">
    <div class="viz-head">
      <div class="viz-title"><span class="en">VIZ NAME</span><span class="cn">可视化名称</span></div>
      <div class="viz-hint"><span class="en">how to interact</span><span class="cn">交互说明</span></div>
    </div>
    <div class="viz-stage" style="height:420px;"><canvas id="pNN-canvas" style="width:100%;height:100%;display:block;"></canvas></div>
    <div class="viz-controls">
      <div class="field"><label><span class="en">Label</span><span class="cn">标签</span></label>
        <input class="range" type="range" id="pNN-slider" min="0" max="100" value="50"><span class="readout" id="pNN-out">50</span></div>
      <!-- buttons: <button class="chip" data-...>…</button> -->
    </div>
    <div class="viz-readout" id="pNN-readout"></div>
  </div>

  <div class="quote reveal">
    <blockquote><span class="en">"A resonant line…"</span><span class="cn">「一句有共鸣的话……」</span></blockquote>
    <span class="attr"><span class="en">— attribution (real thinker, paraphrase ok) </span><span class="cn">— 出处</span></span>
  </div>

</section>
<script>
(function(){ 'use strict';
  var cv=document.getElementById('pNN-canvas'); if(!cv) return;
  var ctx=cv.getContext('2d'); if(!ctx) return;
  var stage=cv.parentNode, W=0,H=0;
  var REDUCE = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  function resize(){ var r=stage.getBoundingClientRect(); cv.width=Math.max(2,r.width||600); cv.height=Math.max(2,r.height||420); W=cv.width; H=cv.height; }
  // ---- declare & initialize ALL data/state arrays HERE, before any draw() call ----
  function lang(){ return document.documentElement.getAttribute('data-lang')==='zh' ? 'zh':'en'; }
  function draw(){ if(!ctx) return; /* ... */ }
  resize();
  function loop(){ if(!ctx) return; draw(); if(!REDUCE) requestAnimationFrame(loop); }
  loop();
  window.addEventListener('resize', function(){ resize(); draw(); });
  // re-render on language change so canvas labels switch:
  new MutationObserver(function(){ draw(); }).observe(document.documentElement,{attributes:true,attributeFilter:['data-lang']});
})();
</script>
```

## HARD RULES (these prevent the bugs that have broken past launches)

1. **Bilingual everywhere.** EVERY human-readable string exists as `<span class="en">…</span><span class="cn">…</span>`. The toggle sets `data-lang` to **`en` or `zh`** on `<html>` — NEVER the value `cn`. Element CLASSES are `.en` and `.cn`. In canvas code choose labels with `lang()==='zh' ? '中文' : 'English'`. Chinese must read natively.
2. **Unique IDs.** Prefix EVERY id with `pNN-` (e.g. `p07-canvas`, `p07-slider`). No global/duplicate ids — parts are concatenated into one document.
3. **Canvas safety:**
   - Always `var ctx=cv.getContext('2d'); if(!ctx) return;` and re-check `if(!ctx) return;` at the top of `draw()` and inside any nested `requestAnimationFrame` callback.
   - Initialize ALL data arrays/state BEFORE `resize()`/`draw()` is first called (no var-hoist-undefined draws).
   - NEVER build colors with `someHex.replace('#','rgba(')`. Use explicit `'rgba(r,g,b,a)'` strings or this helper: `function rgba(r,g,b,a){return 'rgba('+r+','+g+','+b+','+a+')';}`. Never pass `NaN`/`undefined` to `addColorStop`, `arc`, gradients — clamp/guard numeric inputs.
   - No bare-number color literals like `col:107,213,255` — always full strings.
   - Honor `REDUCE`: if reduced-motion, draw ONE static frame and do not loop.
4. **Output only** the `<section>…</section>` then the `<script>…</script>`. No code fences, no surrounding HTML.
5. **Substance:** part-lead + 3–5 part-body paragraphs of real, thoughtful bilingual content; a card/stat grid; ONE genuinely interactive bespoke canvas viz with working controls + a live `viz-readout`; a quote. Aim ~450–800 EN words of prose + full Chinese.

## PALETTE (use these hexes in canvas; CSS classes already styled)

- bg `#070611` · ink `#ece9f7` · dim `rgba(236,233,247,.66)`
- **teal (primary insight)** `#5ad1c4` · **gold (meaning/warmth)** `#e8b765` · **violet (cognition)** `#9b8cff` · **rose (emotion)** `#ff8fb0` · **green (growth)** `#7fe0a8` · **amber (purpose)** `#ffb060`
- Lean on the accent that fits your part's theme; keep it calm, luminous, introspective — glowing nodes, soft gradients, flowing lines on near-black. Avoid harsh saturated fills.

Use shared classes only (already in scaffold CSS): part, part-head, part-kicker, part-title, part-lead,
part-body, grid/grid-2/grid-3/grid-4, card (.ci/.ct/.cb), stat (.sv/.sl/.sd), viz, viz-head, viz-title,
viz-hint, viz-stage, viz-controls, field, range, readout, viz-readout, btn, chip, quote, blockquote,
attr, tag, mono, muted. Do NOT add `<style>` blocks. Add `reveal` to top-level blocks for scroll-in.
