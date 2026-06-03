# STORYBOARD — STUDIO PERSO 소개 영상

**Format:** 1920×1080 (landscape)
**Total duration:** 22.0 seconds, 5 beats (timings mapped to `transcript.json`)
**Audio:** Kokoro Korean TTS narration + subtle ambient underscore + minimal SFX
**VO direction:** Korean female, calm confident newscaster register — slight smile in the voice, never hard-sell. Pauses between sentences are deliberate.
**Style basis:** `DESIGN.md` — pure-black void canvas, white display type, single violet (`#624AFF`) accent per scene, glossy product imagery floats on the void.

**Rhythm pattern:** `silence → REVEAL → BUILD → flow → resolve`
- Beat 1 strips the frame (negative space).
- Beat 2 is the cinematic title reveal — the peak moment.
- Beat 3 builds with stats + cascading portraits.
- Beat 4 flows through the editing experience.
- Beat 5 resolves on the brand.

**Global guardrails:**
- Background stays `#0E0F11` for every beat. Add radial violet glow at low opacity (12–25%) only where the eye needs to travel.
- Violet `#624AFF` appears at most once per beat as a focal element.
- Every beat must have ambient motion in at least one decorative element (drifting glow, breathing portrait, slow tick of a counter).
- 60-80% of asset budget must come from `capture/assets/`.

---

## Asset Audit

| Asset                                       | Type             | Assign to Beat | Role                                                               |
| ------------------------------------------- | ---------------- | -------------- | ------------------------------------------------------------------ |
| `r9rcnqe5gtszytnhasfgaqngq.png`             | Hero laptop      | Beat 2, Beat 5 | The "site in use" hero shot — laptop showing the Korea editor      |
| `3k6xs0dts3tma4zinodaxybtpe.png`            | AI human (floral)| Beat 3         | AI human in floral background — featured portrait                  |
| `e8vfdupgb89nzztnx3sfuorpy.png`             | AI human (violet)| Beat 3         | AI human against blue/violet waves — drift in from right           |
| `krtduasu9jkccaxje9y1n28.png`               | AI human (rendering)| Beat 4      | White-suit AI human with "Rendering" violet pill — proof of editing|
| `fuvrte4oocffhaqo4mvkpsryga.png`            | Template card    | Beat 4         | Vertical "Beijing" template card in template strip                 |
| `gpa1d5zsptt63k9e65zra7fw.png`              | AI human portrait| Beat 3         | Supporting AI human portrait — cascade                             |
| `xoitdwajoblb5xbko8rvgqsn2do.png`           | AI human portrait| Beat 3         | Supporting AI human portrait — cascade                             |
| `mug2xu82iv1lfokh3ob1z0balb0.png`           | AI human portrait| Beat 3         | Supporting AI human portrait — cascade                             |
| `nuscyy0agrv84kf9hm5y1j5fhsw.png`           | Template card    | Beat 4         | Template card variant                                              |
| `1iu4nfjyb5oeygxmlkdlc6rz4hw.png`           | Template card    | Beat 4         | Template card variant                                              |
| Hero text typography (no asset)             | Type             | Beat 1, Beat 2 | Korean display type, Google Sans Flex 100–140px                    |
| Other portraits & misc PNGs                 | Various          | SKIP           | Not load-bearing; keep frame uncluttered                           |

Asset utilization: 9 of ~40 visual assets (≈22%) — the rest are duplicates / decorative thumbnails. Hero asset appears in opening and closing beats. The studio violet `#624AFF` glow runs through all 5 beats as the connective accent.

---

## BEAT 1 — STRIPPED (0.00s → 2.70s, duration 2.70s)

**VO cue:** "촬영도, 성우도, 장비도 필요 없습니다."

**Concept:** We open in a film-set workspace, but it's already empty. Three cinematic icons — a camera, a microphone, a tripod/lighting rig — float in the void at roughly chest height. As the narrator names each one, that object dissolves in a quick violet pulse and a fast "snap" wipe. By the end of the sentence, the frame is bare except for a single thin violet horizon line and a soft glow. The viewer FEELS the absence — there's nothing left to do, and yet something will come.

**Mood:** Strip-down, negative-space minimalism. Think Apple's "less is more" keynote opener. Patient. Quiet authority.

**Visual elements (8):**
1. BG — pure `#0E0F11` with very low (8%) radial violet glow centered slightly below frame middle.
2. Decorative grain — animated low-opacity noise overlay, drifting at 3px/s.
3. Camera icon (large SVG, 220×220px) center-left at y=540, soft inner stroke white.
4. Microphone icon center, similar size.
5. Tripod / equipment icon center-right.
6. Three small Korean caption labels under each icon — `촬영`, `성우`, `장비` — Google Sans Flex 400, 28px, white 70%.
7. Thin violet horizon line, 1920×2px at y=900, opacity 0.4, scaling in from center.
8. Subtle bottom-right registration mark "01 / 05" in monospace, white 30%, 18px.

**Animation choreography:**
- Icons CASCADE in at 0.2s/0.5s/0.8s, `y: 30 → 0, opacity: 0 → 1, scale: 0.92 → 1`, 0.6s power3.out (vary eases — power2 / expo / power3).
- At 1.8s a violet shockwave PULSES outward from the camera icon (`scale: 1 → 1.5, opacity 0.6 → 0`), camera fades out simultaneously. Caption `촬영` strikes through with a 1px violet rule scaling from 0 → 100%.
- 2.6s — same on microphone (`성우`).
- 3.4s — same on tripod (`장비`).
- Horizon line draws in 0.8s from center outward (`scaleX: 0 → 1`, transform-origin center), power2.inOut, holds.
- Registration mark fades in by 4.5s.

**Depth layers:**
- BG: void + grain + radial glow.
- MG: icons + captions.
- FG: horizon line + registration mark.

**Transition OUT:** Violet light leak grows from the horizon line, blooms upward across the frame in 0.4s, expo.in — hands off to Beat 2's title reveal. Blur ramp 0 → 12px on the outgoing scene over the last 0.3s.

**SFX:** Faint room-tone hush. Three soft analog "tk" clicks on each strikethrough (subtle, not loud). On the violet bloom: a low warm woosh.

---

## BEAT 2 — THE TITLE (2.70s → 6.30s, duration 3.60s)

**VO cue:** "스튜디오 퍼소. 글로벌 최초, 한국인 AI 휴먼 특화 영상 제작 플랫폼."

**Concept:** The violet bloom from Beat 1 resolves into the hero laptop product shot floating right of center. As it settles, the brand wordmark and the Korean tagline assemble themselves on the left — a cinematic title card built around the real product. Premium, confident, "this is the thing." This is the beat the whole video centers on.

**Mood:** Apple keynote title slide meets a luxury Korean film opening. Authority. Stillness around the type. The product is the star.

**Visual elements (10):**
1. BG — `#0E0F11`, with one large violet radial glow (40% opacity at center) behind the laptop, gently breathing (scale 1 → 1.02 → 1 over 4s).
2. Laptop hero image (`capture/assets/r9rcnqe5gtszytnhasfgaqngq.png`) positioned at right 55-95% of frame, 880px wide, slight 6° y-rotation, drop-shadow `0 30px 80px rgba(98,74,255,0.25)`.
3. `STUDIO PERSO` wordmark top-left, Google Sans Flex 800, 56px, white, letter-spacing -0.02em.
4. Eyebrow "Perso AI Studio" — Inter 400, 22px, white 60%, all-caps tracking 0.18em, below the wordmark.
5. Korean headline left-aligned, 3 lines, Google Sans Flex 700, 96px, white, line-height 1.05: "글로벌 최초," / "한국인 AI 휴먼" / "영상 제작 플랫폼".
6. Word "AI 휴먼" highlighted with a violet underline (1px-thick `#624AFF`, draws in).
7. Thin white rule beneath the headline, 380px wide.
8. Decorative violet dot at the end of the rule.
9. Registration mark bottom-right "02 / 05".
10. Subtle animated film-grain overlay (carried over from Beat 1 for continuity).

**Animation choreography:**
- Laptop image FLOATS in from `x: 80, opacity: 0, scale: 0.96` to its anchor, 1.2s expo.out, starts at 0s of the beat.
- Wordmark TYPES on letter-by-letter (or staggered `.from` per letter span) over 0.5s starting 0.3s.
- Eyebrow fades up 0.4s after wordmark.
- Headline lines CASCADE in: line 1 at 1.4s, line 2 at 1.8s, line 3 at 2.2s — `y: 40 → 0, opacity 0 → 1, 0.6s power3.out`.
- "AI 휴먼" violet underline DRAWS in at 3.2s — `scaleX: 0 → 1`, 0.5s expo.out, origin left.
- Thin white rule scales in at 3.5s.
- Violet dot POPS at 3.9s — `scale 0 → 1.2 → 1`, back.out(2).
- Whole composition holds still from 4.2s → 6s. The radial glow keeps breathing.

**Depth layers:**
- BG: void + breathing violet glow + grain.
- MG: laptop product image.
- FG: type stack + rule + dot + registration.

**Transition OUT:** Cinematic zoom — laptop pushes 1 → 1.06 with blur 0 → 8px, type fades to 0 over 0.4s power2.in. Hands off to Beat 3 with matching scale-from velocity.

**SFX:** Soft warm pad swells under the wordmark. A single low-frequency "thmm" hit lands the moment line 1 of the headline appears. The pad sustains under the rest of the beat.

---

## BEAT 3 — THE NUMBERS (6.30s → 11.40s, duration 5.10s)

**VO cue:** "6000개 이상의 다국어 음성과, 100개가 넘는 AI 휴먼 중 원하는 모델을 고르고, 스크립트만 입력하면, 4K 영상이 완성됩니다."

**Concept:** The proof moment. Big numbers count up while a row of AI human portraits cascades in from the right edge like a casting board. The numbers feel earned because the portraits are real, photographic, and varied. This beat is where the viewer thinks "oh — this is actually built out."

**Mood:** Editorial confidence. The casting agency wall. Newsroom data card energy. Numbers feel grounded by the human faces beside them.

**Visual elements (10):**
1. BG: void + faint violet glow drifting from bottom-left to center over the duration.
2. Left side: stacked metric cards (two of them).
   - Top card: large counter `6,000+` — Google Sans Flex 800, 140px, white. Label below "다국어 음성" — Inter Display 600, 24px, white 70%.
   - Bottom card: `100+` — same scale. Label "AI 휴먼" white 70%.
3. Right side: 3 AI human portraits in vertical-rounded-rectangle frames (~280×380 each, border-radius 18px), cascading at slight angles (±4°), arranged like a casting card stack.
   - Portrait 1: `capture/assets/e8vfdupgb89nzztnx3sfuorpy.png` (violet/blue waves bg).
   - Portrait 2: `capture/assets/3k6xs0dts3tma4zinodaxybtpe.png` (floral bg).
   - Portrait 3: `capture/assets/gpa1d5zsptt63k9e65zra7fw.png` (clean studio bg).
4. Decorative violet line connecting the metrics to the portraits, with two small "•" terminators.
5. Tiny "● LIVE" pill top-left, Inter 600 14px, white on `#262626`, red `#FF4649` dot pulsing.
6. Audio-waveform decoration above the "6,000+" — 24 small bars of varying heights, pulsing in a deterministic sine pattern.
7. Bottom: a thin horizontal rule full-width at y=960, white 12%.
8. Registration mark bottom-right "03 / 05".
9. Subtle violet glow halo behind each portrait (16px blur, 30% opacity).
10. Background grain overlay.

**Animation choreography:**
- Counters COUNT UP: 0 → 6000 over 1.6s with custom easeOutCirc; 0 → 100 over 1.4s starting at 0.3s. Both use `font-variant-numeric: tabular-nums` so digits don't jitter.
- Labels fade up 0.5s after each counter lands.
- Portraits SLIDE in from the right edge in a stagger — first at 1.0s, second at 1.4s, third at 1.8s. Each: `x: 320 → 0, opacity 0 → 1, rotate: starting random ±6° → settle, 0.8s power3.out`.
- Waveform bars ANIMATE continuously: each bar `scaleY` cycles between 0.3 and 1.0 with a seeded sine phase per index.
- Violet connecting line DRAWS in at 2.4s with a thin SVG `pathLength` animation, 0.6s power2.inOut.
- "LIVE" pill pulses every 1.2s.

**Depth layers:**
- BG: void + drifting glow + grain.
- MG: metric cards + portrait stack.
- FG: violet rule + LIVE pill + waveform + registration.

**Transition OUT:** Velocity-matched upward — entire beat lifts `y: -120, blur: 0 → 20px, opacity: 1 → 0.4` over 0.35s power2.in. Hands off to Beat 4 entering from below.

**SFX:** Soft tick on each digit increment (very low). Whoosh on each portrait slide-in. Pad continues sustained underneath.

---

## BEAT 4 — THE EDITOR (11.40s → 16.00s, duration 4.60s)

**VO cue:** "파워포인트를 올리면 장면이 자동으로 구성되고, 백 개가 넘는 템플릿으로 처음부터 완성도 있게 시작할 수 있습니다."

**Concept:** Now we show HOW. A stylized "editor" view: a PPT slide on the left morphs into a video scene on the right, while a horizontal strip of template cards scrolls in from below. The white-suit AI human with a violet "Rendering" pill anchors the right side — proof that the editor produces real, polished output. The viewer should feel: "this is just point-and-click."

**Mood:** Editor demo. Clean, mechanical, satisfying. The kind of UI motion that makes Figma reels feel premium.

**Visual elements (10):**
1. BG: void + a very subtle horizontal scanline pattern (CSS gradient, 2% opacity).
2. Left half: a stylized PPT slide rendered with CSS — a thin grey card, a title bar "Q4 Strategy", three placeholder text rows.
3. Middle arrow / morph zone: a chevron + a thin animated dashed line traveling left → right.
4. Right half: the rendering AI human shot (`capture/assets/krtduasu9jkccaxje9y1n28.png`) cropped to 480×640, positioned at center-right, with the actual violet "Rendering" pill visible on the image.
5. Bottom strip: 4 template cards from the captured asset library — vertical phone aspect 220×400 each, border-radius 24px, slight overlap, slight rotations:
   - `capture/assets/fuvrte4oocffhaqo4mvkpsryga.png` (Beijing)
   - `capture/assets/nuscyy0agrv84kf9hm5y1j5fhsw.png`
   - `capture/assets/1iu4nfjyb5oeygxmlkdlc6rz4hw.png`
   - `capture/assets/xoitdwajoblb5xbko8rvgqsn2do.png`
6. Label above strip: "100+ Templates" — Inter Display 600, 28px, white 80%.
7. Label between PPT and AI human: "Auto-scene" — Inter 500, 18px, white 50%, with a tiny `→` arrow.
8. Decorative violet "•" markers at the start and end of the template strip.
9. Thin progress bar above the strip showing template scroll position, white 20%.
10. Registration mark bottom-right "04 / 05".

**Animation choreography:**
- PPT slide POPS in from `scale: 0.92 → 1, opacity 0 → 1` at 0s, 0.5s back.out(1.7).
- The three placeholder rows DRAW in left → right with a 80ms stagger.
- Dashed line travels left → right over 0.8s, then chevron PULSES once.
- AI human image SLIDES in from `x: 60 → 0, opacity 0 → 1, scale 0.96 → 1` at 1.0s, 0.7s expo.out.
- Violet "Rendering" pill (already embedded in the PNG) gets a fresh CSS pulsing halo behind it — `box-shadow: 0 0 0px → 0 0 32px rgba(98,74,255,0.6)`, loops every 1.6s.
- Template cards CASCADE in from `y: 80, opacity 0` with 140ms stagger starting at 1.8s, each 0.6s power3.out. Cards rotate to their final tilts (-3°, +2°, -4°, +3°).
- "100+ Templates" label slides up at 1.5s.
- Template strip drifts horizontally at 8px/s continuous (very slow), creating perpetual ambient motion.

**Depth layers:**
- BG: void + scanline texture.
- MG: PPT card + AI human + template strip.
- FG: labels + chevron + progress bar + registration.

**Transition OUT:** Blur-through — entire beat blurs to 14px and fades to 30% over 0.4s power2.in, hands off cleanly to Beat 5.

**SFX:** Soft "click" on the PPT slide pop-in. A satisfying "swhp" on each template cascade card. The pad continues, slightly brighter.

---

## BEAT 5 — RESOLVE (16.00s → 22.00s, duration 6.00s)

**VO cue:** "스튜디오 퍼소. 지금, 당신의 화면 안에서 영상이 시작됩니다."

**Concept:** Brand close. The hero laptop returns at full center, smaller than Beat 2, surrounded by negative space. The wordmark settles top-center, the closing tagline lands beneath. A subtle violet "Contact Us ↗" pill appears, then everything holds still for the last second. The pad resolves on a final chord.

**Mood:** Resolution. Camera-back-from-orbit. The frame is empty, the brand is the only thing left.

**Visual elements (9):**
1. BG: void + violet radial glow at low intensity, pulsing once on the final chord.
2. Hero laptop image (`r9rcnqe5gtszytnhasfgaqngq.png`) centered at 60% scale, ~720px wide.
3. `STUDIO PERSO` wordmark, top-center, Google Sans Flex 800, 64px.
4. Closing tagline beneath laptop: "당신의 화면 안에서, 영상이 시작됩니다." — Inter Display 400, 32px, white 80%.
5. Violet "Contact Us ↗" pill, Inter 600, 22px, padding 18×44px, border-radius 999px, background `#624AFF`, white text.
6. Faint URL "studio.perso.ai" — Inter 400, 16px, white 35%, monospace tracking.
7. Tiny copyright line bottom-left "© Perso AI", white 25%, 14px.
8. Subtle grain overlay.
9. Registration mark bottom-right "05 / 05".

**Animation choreography:**
- Laptop crossfades and scales in from Beat 4's blur: `scale 0.94 → 1, blur 14 → 0, opacity 0 → 1`, 0.8s expo.out.
- Wordmark fades in at 0.4s with `y: -16 → 0`.
- Tagline fades in at 1.0s with `y: 16 → 0`, 0.6s power2.out.
- Contact Us pill pops at 1.6s with `scale 0.9 → 1, opacity 0 → 1`, back.out(1.6). Hover-style violet glow pulses once.
- URL fades in at 2.0s.
- From 2.5s onward, the laptop has a very slow scale breathe (1 → 1.015 → 1 over 4s). The radial glow brightens at 4.0s (the final chord), then settles.
- Final 1.5s holds completely still.

**Depth layers:**
- BG: void + radial glow (pulsing on the chord).
- MG: hero laptop.
- FG: type stack + pill + URL + registration.

**Transition OUT:** None — this is the end. The composition holds for the final beat and then the timeline ends.

**SFX:** Sustained pad resolves into a clean final chord on the violet glow pulse. A soft, almost imperceptible "shhh" of room-tone fades to silence in the last 0.5s.

---

## Production Architecture

```
videos/perso-ai-studio/
├── index.html                    root — VO + beat orchestration
├── DESIGN.md                     brand cheat sheet (Step 2)
├── SCRIPT.md                     narration text (Step 3)
├── STORYBOARD.md                 THIS FILE — creative north star
├── narration.wav                 Kokoro Korean TTS audio (Step 5)
├── transcript.json               word-level timestamps (Step 5)
├── capture/                      captured website data (Step 1)
│   ├── screenshots/
│   ├── assets/
│   └── extracted/
└── compositions/
    ├── beat-1-stripped.html
    ├── beat-2-title.html
    ├── beat-3-numbers.html
    ├── beat-4-editor.html
    └── beat-5-resolve.html
```
