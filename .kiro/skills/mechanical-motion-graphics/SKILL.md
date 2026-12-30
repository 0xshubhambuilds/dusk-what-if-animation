---
name: mechanical-motion-graphics
description: Produce professional 3D educational and mechanical explainer reels (vertical 1080x1920) using Three.js and Blender for 3D models, exploded-view, cross-section/cutaway, mechanical component movement, camera rotation/cinematic zoom, animated technical diagrams and labels, kinetic typography, Remotion composition and FFmpeg rendering. Activate automatically whenever the user requests 3D motion graphics, mechanical explainer, how-it-works inside a machine/tool, exploded view, cutaway, or engineering animation reels. Upgrades existing reel workflow without replacing it; original scenes/assets only.
---

# Mechanical Motion Graphics

Upgrade layer on top of existing Dusk Facts / What If reel workflow.
Preserve existing setup, settings, files, schedules, accounts. This skill
adds a 3D mechanical explainer capability; it does not rebuild anything.

Reference structure (original script/scenes always, never copy):
- Impact wrench DhTd-TxyJbV @knoxapex: internal mechanism cutaway,
  hammer/spring/anvil cycle, one mechanism, rattle payoff.
- Helicopter DhUottZBpqi, fortress Df2HiCsulqk, jungle shelter
  DhTWW4opYCj, apple tree DhU5nKevukO, desert compass DfPd5Y1sPna.

## Standing format (inherit, do not change)
- Vertical 1080x1920, 30fps, ~45s+ (short one-mechanism 25-40s ok)
- Brief 300-500ms opening delay, then premise "What if ...?" /
  "How does X actually work?"
- Word-by-word captions, highlighted keywords (kinetic typography)
- Strong voice: edge-tts en-US-AndrewNeural in Kiro; ElevenLabs only
  where key available, report credits. 0 ElevenLabs in Kiro.
- Caption ends with comment-driving question. Original assets only.
- Dusk Facts: store Keybase date folder, report title + Uploaded,
  credits/time, under-20 Kiro credits target, no posting on generation.

## Toolchain
1. Three.js (primary, code-drawn 3D in Remotion/browser):
   - @react-three/fiber + @react-three/drei in Remotion, or plain
     three rendered frame-by-frame headless.
   - Primitives first: Box/Cylinder/Torus/Lathe/Extrude/Tube for
     gears, shafts, pistons, springs (helix TubeGeometry), bolts.
   - Materials: MeshStandardMaterial metalness/roughness, env lighting,
     hemisphere + key directional + rim point light, shadows, ACES tone.
   - Cutaway: clippingPlanes (renderer.localClippingEnabled) or
     half-shell geometry; cross-section hatch plane + outline.
   - Exploded view: parts lerp along axis vectors with stagger easing,
     dashed leader lines to labels.
   - Mechanical motion: rotation ratios for gears (teeth counts),
     crank-slider piston math, cam profiles, spring compression,
     hammer/anvil impact cycle with dwell + snap.
2. Blender (when true model needed, headless):
   - `blender -b --python script.py` build primitives, bevel, materials,
     camera keyframes, render PNG sequence / Eevee for speed.
   - Export glTF (.glb) -> load in Three.js for reuse.
   - Not installed by default on Muse VM; check `which blender`,
     install only with user go-ahead, never block reel on it —
     Three.js primitives cover most mechanisms.
3. Remotion: composition, camera moves (interpolate/spring),
   labels/arrows (SVG overlay synced to 3D anchor projection),
   kinetic typography, captions, transitions (match cut, whip zoom,
   exploded-to-assembled morph).
4. FFmpeg: final encode H.264/AAC, loudnorm -14 LUFS, verify
   ffprobe duration/dimensions, frame contact sheet QA.

## Scene recipe (one mechanism per reel)
1. Hook (0-3s): whole tool/machine, slow orbit, premise text.
2. Problem: what it must do, force/torque/pressure visualised
   (arrows, glow, heat colour ramp).
3. Cutaway reveal: shell fades/clips away, camera pushes in.
4. Cycle step-by-step: each component moves, label + leader line,
   keyword highlighted in caption, sound tick/clunk per impact.
5. Exploded view: parts separate along axis, names appear, reassemble.
6. Weak point / twist: wear, failure, limit, common mistake.
7. Payoff test: full speed cycle, result, comment question.

## Camera & lighting
- Orbit 30-60deg over scene, never full spin unless mechanism rotates.
- Cinematic zoom: dolly + FOV narrow, easeInOut, hold on impact frame.
- Lighting: dusk key (warm), cool rim, soft shadow, subtle fog,
  emissive only for heat/energy. No flat grey CAD look.

## Labels & typography
- Technical labels: small caps, leader line dot on part, fade/slide in,
  max 2 labels on screen at once, never cover mechanism centre.
- Kinetic type: word-by-word captions bottom third, keyword in accent
  colour + scale pop on spoken stress. Safe margins for Reels UI.

## Credit / cost discipline
- Reuse templates: gear, piston, spring, exploded-axis, cutaway shell,
  label system are reusable components — copy, don't rewrite per reel.
- Fresh Kiro session per episode, one render, one batched QA,
  split retrieval ~5MB parts + SHA256 in ONE instruction.
- Target under 20 Kiro credits/video; report actual.

## QA before delivery
- ffprobe specs, contact sheet frames at hook/cutaway/exploded/payoff,
  captions readable, labels not clipped, audio levels, opening pause.
- Never claim fix without checking actual frames; new filename revisions.

## Free/open-source skills integrated (concepts, no code copied)
- what-if-animation, what_if_batch_generation (existing workflow)
- muse-animator, cinematic-direction, story-and-shots,
  dialogue-and-audio, assembly-and-delivery, video-qa,
  editing-existing-footage, model-adapters, video-production
- Libraries: three (MIT), @react-three/fiber/drei (MIT),
  Remotion, FFmpeg, Blender (GPL, headless scripting)

## Installed (25 Dec 2026)
- Blender 5.2.4 LTS: ~/workspace/tools/blender/blender-5.2.4-linux-x64/blender
- Headless: blender -b --python script.py ; Eevee/Workbench for speed, CPU only.
- Kiro: from next scheduled generation after 25 Dec 14:49 run, enhance motion per this skill (Three.js in Kiro repo; Blender models exported glTF where needed). Current generating video untouched.

## KeyFrame ideas integrated (25 Dec 2026, concepts only)
- Visual Bible: per-series character/palette/lighting sheet, prepend to every scene prompt/code, same seed/style tokens across scenes for continuity.
- Watchman pre-flight: verify ffmpeg, Kiro login, credits, Keybase before generation; fail fast, no partial spend.
- Director: script + visual bible in one pass, structured JSON scenes.
- Continuity: each scene references previous frame context.
- Auditor: validate MP4 >0, duration, dimensions, audio >0.5s, captions; retry specific step max 3, cleanup only after final valid.
- Granular status: report stage transitions, not vague progress.
