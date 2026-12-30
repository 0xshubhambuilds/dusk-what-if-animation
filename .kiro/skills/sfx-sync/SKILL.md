---
name: sfx-sync
description: "Synchronize sound effects frame-accurately to on-screen action for mechanical ASMR and motion reels. Trigger: SFX sync, sound sync, ASMR sync, click sync, mechanical sound, Gears Inside, Midnight Mechanics, ratchet/zip-tie/pawl sound."
---

# SFX Sync

Source: HOOMANN Muse Skills Vault (https://gunpyr.github.io/web4bro-museskills/, unlocked 30 Dec 2026), adapted in own words for Shubham's pipeline. Vault prompt text was not displayed in page source (encrypted blob / copy-button only), so this is a functional adaptation, not a copy.

## When to use
Every moving/contacting part gets its own synced sound; silence is a defect.

## Workflow
1. List every motion/contact/settle event with frame/time from the render plan before audio work.
2. Assign a distinct soft genuine sound per event type (click, snap, slide, thunk, whir); vary pitch/velocity, never identical repeated thunks, no hiss/wind bed, no sharp/piercing transients (Cola-week door-closer line excepted only as Cola wrote it).
3. Place transients within ±1 frame of visual contact; opening sound immediate in frame 1-2; continuous motion = continuous audible coverage.
4. Mix foreground ASMR, target ~-18 LUFS (accept -20 to -16), true peak ≤-1 dBTP, zero clipping.
5. QA decoded final: full listen, audio-only pass, waveform/silence scan, slow-motion contact check, phone speaker + headphones, 3 loops.

## Pipeline locks (all channels)
- Format: 28.000s, 1080x1920 vertical, payoff/mistake/danger in frame 1, reveal by ~2-3s, wrong-vs-right or one cause-effect, send-trigger caption naming who to send it to. Judge at 72h on retention/shares, not views alone.
- Channels/styles: Dusk English smooth pixel cross-section (AI free+educational, Cola-week override 31 Dec 2026-6 Jan 2027 exactly as Cola plan); Twilight cinematic miniature pixel survival; Dusk Hindi premium 3D Indian feature animation, same recurring character/home/world, Samay voice only (no silent swap), separate topics/scripts from English; Gears Inside IG / Midnight Mechanics YT same premium 3D mechanical SFX-only video, exploded/transparent where useful, essential label only.
- Cola week: research 30+ viral reels/niche, age-matched compare, Cola improvements/ideas (no GPT on FreeModel), ChatGPT GPT-6.3 Extra High script, Muse checks hook/scene/motion/facts, Kiro render, Muse full watch/listen QA, upload allotted staggered slot only if pass. Quality over time/credits; never lightest-premium.
- QA gate before upload: Muse personally watches/listens whole decoded MP4 (contact sheet/measurements alone never pass), frame-1 clarity at phone size, captions safe/no clipping, facts verified, no duplicate, hide IG likes where route permits, YT public not-made-for-kids, rename Keybase `-uploaded` only after verified live.

## Skill-specific QA gates
Reject if: silence >0.5s during motion (target max 0.10s), coverage <90% (target ≥95%), <16 meaningful audible changes (target 20-32), any unexplained/missing critical sound, hiss/storm bed, or Muse has not listened to the whole video. Geneva-drive failure is the reference reject.
