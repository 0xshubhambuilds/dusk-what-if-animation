---
name: realistic-3d-code-scene
description: Cinematic realistic 3D environment scenes drawn in code (Three.js real-time preferred) for Dusk/Twilight/Midnight English shorts. Adapted in own words 26 Dec 2026 from krisuuu2/realistic-3d-prompt (MIT licence; attribution retained, prompt not copied verbatim). Rotating option inside existing 35s narrated / SFX-only workflow; never replaces it.
---
# Realistic 3D Code Scene (cinematic environment)
Use when topic benefits from a believable place — terrain, water, forest, shelter, machine in environment — rather than diagram/cutaway. Existing brand/niche/35s two-gap/hook/caption/QA rules win on conflict. Expressive semi-realistic human where relevant; environment must serve story beats, not become a tech demo.

## Ten-step realism checklist (adapted summary, MIT source credited above)
Apply only steps that serve the episode; log which used:
1. Displacement / heightfield terrain — ground has real relief, no flat plane.
2. Procedural textures — layered noise variation, roughness/bump variation, no uniform colour fills.
3. Alpha foliage — instanced leaf/grass cards with alpha cutout, varied scale/rotation/tint.
4. Instancing — repeated elements (trees, rocks, particles) via instanced meshes; count budgeted.
5. Soft shadows — PCF-soft or equivalent, shadow map sized to budget, contact grounding.
6. Subsurface scattering approximation — wrap/hemisphere tint for leaves, skin, wax, ice; cheap shader trick, not path-traced.
7. Planar reflection — water/glass/metal reflect scene where payoff needs it; resolution budgeted.
8. Animated normals — water/heat/flag surfaces move via normal perturbation, deterministic in t.
9. Volumetric fog / atmosphere — depth fog + light shafts approximation; mood + depth cue.
10. Emissive + bloom — selective glow (fire, lamps, screens), threshold high, never whole-frame neon.

## Screenshot-iterate loop (mandatory)
Build scene -> render stills at each beat (contact sheet) -> inspect like a viewer: silhouette read, horizon, focal point, text safe area, phone-size legibility -> adjust light/composition/materials -> re-shoot. Only then animate. Deterministic frame function of t (seeded randomness, no step physics) per code-motion-graphics skill.

## Render-time guardrail (permanent, 26 Dec 2026 zipper lesson)
- Three.js / WebGL real-time capture is the preferred route; frame cost is milliseconds, full episode renders in minutes.
- Blender Cycles CPU full-frame is PROHIBITED in scheduled batches unless benchmark proves all 6 batch videos finish in window + QA + 30-min buffer. Eevee/low-sample only with benchmark proof.
- Before full render: contact sheet + half-res benchmark, measure sec/frame, project batch of 6. Hard cap 45 min projected per video; abort/switch route early, report blocker, never substitute stock.
- Instance counts, shadow map size, reflection resolution and bloom passes are budget knobs: cut them before cutting story beats.
- Log route, steps used, benchmark sec/frame, projected vs actual in manifest.

## Brand mapping
- Twilight Facts (survival): strongest fit — snowstorm shelter, forest, river crossing, desert, cave; environment is the antagonist; POV + wide context.
- Dusk Facts (flagship): what-if landscapes — flooded city, two moons over terrain, dried ocean; absurd claim grounded in believable place.
- Midnight Mechanics: machine-in-environment only when setting explains function (dam, turbine field, lighthouse, excavator site); mechanism cutaway/simplified-build stays primary.
Rotation: log style per account/slot; no same style consecutive per account, not all six accounts same style per batch; one-variable tests vs pixel/paper-cut/3D-cutaway/code-motion controls; 24h/72h/7d age-matched comparison per account/platform.
