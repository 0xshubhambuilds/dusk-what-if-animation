---
name: code-motion-graphics
description: Deterministic code-drawn motion graphics for Dusk/Twilight/Midnight English shorts. Adapted in own words 26 Dec 2026 from awesomeclaude.ai free motion-graphics skill (no explicit licence stated on page/skill; do not redistribute verbatim). Rotating option inside existing 35s narrated / SFX-only workflow; never replaces it.
---
# Code Motion Graphics (deterministic frame function)
Use when episode style is Canvas/SVG/Three.js/Remotion code-drawn kinetic type, diagram, UI, chart, mechanism or abstract morph. Existing brand/niche/35s two-gap/hook/QA rules win on conflict.

## Numeric style spec (write before code)
Every style as checkable numbers, never adjectives alone:
- Medium in one clause; palette hex codes; colour logic (one signal colour per shot unless brand rule says otherwise)
- Easing cubic-bezier values (e.g. snap cubic-bezier(.7,0,.2,1)); stagger in frames (default groups 3f); morphs 18-30f; entrances/settle per retention skill
- Transition rule (wipe/match/shape-grow, fades only if style says); texture params (grain seed, misregister px); fps as style choice (12 paper, 24 twos drawn, 30 our default, 60 UI only if delivery allows)
- Safe margins: text middle 80% vertical, 5% minimum; read time ~0.3s/word, min 1s for a read
- Avoid list per episode: default no particle bursts/lens flare/neon glow/RGB split/glitch/bouncy-everything/decorative gradients/text repeating picture, unless topic/style explicitly needs it

## Storyboard first
Shot table before animation code: start/end, screen, viewer read, transition out. One read per slot; fast actions, slow meanings. Hook frame 0-1s, something happens every shot, payoff + loop seam (our loop rule supersedes hold-final-frame where they conflict). Beat-grid hits if music/SFX grid exists, not every beat.

## Deterministic build
- Scene draws any moment on request: window.renderAt(t) / Remotion useCurrentFrame equivalent; preview loop separate.
- Frame = pure function of t. No per-frame counters, unseeded Math.random, step-integrated physics, timer CSS transitions. Seed/hash all randomness; precompute or closed-form physics.
- await document.fonts.ready before frame 0; local/stable fonts, check fallback in contact sheet.
- Audio never recorded from browser; mux voice/SFX with ffmpeg for exact sync; BT.709 tag on encode.

## Review/render
Contact sheet 1 frame/sec or per beat BEFORE full render; inspect overlap/clipping/read-time/dead time/fallback font/phone-size/black frames. Then half-res draft, full forward+backward self-review around cuts (existing immersion QA), fix, final 1080x1920.
Reference renderer reviewed 26 Dec 2026 (awesomeclaude claude-video-render.mjs): playwright-core virtual clock + screenshot pipe to ffmpeg; no exfiltration seen, but accepts arbitrary URL input, overwrites output, ignores stdin backpressure, no BT.709 tags. Do not run blindly / do not install playwright-core without need; prefer existing Kiro/Remotion renderer. If ever used: local trusted scene only, reviewed copy, add colour tags + backpressure handling.
Report: MP4, storyboard as built, numeric style rules, two weakest moments + fix.

## DrillUp-inspired rotating substyles (26 Dec 2026, user supplied drillup.io/en/blog/claude-animation-examples; original adaptations only, never copy prompts/brands/footage)
Prompt skeleton for every substyle, in own words: goal (one viewer takeaway) -> timeline (beat table with reads) -> fixed look (numeric style spec) -> customise (brand palette/type/topic variables) -> final check (contact sheet + forward/backward QA). Precision of parts beats length: fewer, exact beats over filler.
1. **Launch-type kinetic** — big type, one idea, compressed: reference pieces run 15-20s; ours stays 35s narrated/SFX with the kinetic-type core in first ~15-20s then payoff/loop. One huge word/number per beat, type as actor (mask, scale, split, track), minimal supporting shapes. Best: Dusk IG/YT flagship number/absurd claims; Twilight danger stat; Midnight spec/rate reveal. Expressive human reaction cutaway optional, never buried under type.
2. **Motion-design UI/cards** — cards, numbers, screens, camera glide over a dense but ordered parts field: dashboard/panel grammar, counters, toggles, progress, map/screen zooms, one glide path revealing parts in story order. Density is staged: one focal card at a time, background parts dimmed. Best: Midnight IG/YT systems/tech; Dusk data/what-if scale; Twilight survival checklist/kit. SFX: card ticks, counter clicks, glide whoosh, muted-readable.
3. **3D single-camera explainer** — one continuous camera, narrator-led, motion follows the words: each spoken noun/verb triggers its object/action (fridge opens, toast pops, QR scans in reference; ours original objects). No cutaway montage; camera orbits/dollies through one scene, expressive semi-realistic human where relevant interacts with props. Best: Midnight mechanism/body/tech; Dusk everyday-object what-if; Twilight shelter/kit walkthrough POV. Sync gate: word onset = motion onset within ~3 frames, checked in self-review.
Rotation: log substyle per account/slot in manifest; avoid same substyle consecutive on same account and avoid all six accounts same substyle in one batch where alternatives fit; one-variable tests vs pixel/paper-cut/3D-cutaway/simplified-build/dark-studio controls.

## Render-time guardrail (26 Dec 2026, permanent)
- Seed failure: zipper SFX episode rendered Blender Cycles CPU at 49-116s/frame full-res, ~13h projection; dropped to 720p upscale, still >2h. Never repeat.
- Blender Cycles CPU full-frame rendering is PROHIBITED in scheduled batches unless a benchmark proves all 6 videos in the batch finish inside the batch window including QA plus a 30-minute buffer before posting.
- Prefer lightweight routes first: Remotion/code motion, 2D, lightweight 3D. Blender Eevee or low-sample Cycles only with benchmark proof.
- Hard cap: max 45 minutes projected render time per video.
- Before any full render: contact sheet + half-res benchmark first, measure sec/frame, project the full batch of 6. Abort/repair the route (switch to a lightweight route) if projection exceeds 45m/video or the batch cannot finish 30 minutes before its posting slot.
- Report the blocker early; never silently overrun; never substitute stock/reserved videos.
- Log route + benchmark sec/frame + projected vs actual minutes in the manifest so the daily content-agent can audit render times/routes/benchmarks, flag any Blender Cycles CPU scheduled use without benchmark proof, promote lightweight routes, and update recurring-flaws/style registry.
