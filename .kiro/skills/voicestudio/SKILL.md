---
name: voicestudio
description: "Local speech studio workflow for Hindi/English narration and dubbing. Trigger: Voicestudio, local TTS, Hindi voice, Samay voice, dubbing, narration. Distinct from dialogue-and-audio (general dialogue craft)."
---

# Voicestudio

Source: HOOMANN Muse Skills Vault (https://gunpyr.github.io/web4bro-museskills/, unlocked 30 Dec 2026), adapted in own words for Shubham's pipeline. Vault prompt text was not displayed in page source (encrypted blob / copy-button only), so this is a functional adaptation, not a copy.

## When to use
Hindi voice is Samay only — no silent substitution; English edge-tts unless script route says otherwise.

## Workflow
1. Lock final script word count to 28s (~70 words) before TTS; numbers written as spoken.
2. Hindi: Samay via ElevenLabs/Cosmo route; if blocked (402/free-tier), report blocker, hold or get Shubham explicit exception — never swap voice silently.
3. Generate, check pronunciation of names/numbers/Hindi words, align captions to audio timestamps.
4. Mix VO foreground, SFX under, -14 to -16 LUFS typical, no clipping.

## Pipeline locks (all channels)
- Format: 28.000s, 1080x1920 vertical, payoff/mistake/danger in frame 1, reveal by ~2-3s, wrong-vs-right or one cause-effect, send-trigger caption naming who to send it to. Judge at 72h on retention/shares, not views alone.
- Channels/styles: Dusk English smooth pixel cross-section (AI free+educational, Cola-week override 31 Dec 2026-6 Jan 2027 exactly as Cola plan); Twilight cinematic miniature pixel survival; Dusk Hindi premium 3D Indian feature animation, same recurring character/home/world, Samay voice only (no silent swap), separate topics/scripts from English; Gears Inside IG / Midnight Mechanics YT same premium 3D mechanical SFX-only video, exploded/transparent where useful, essential label only.
- Cola week: research 30+ viral reels/niche, age-matched compare, Cola improvements/ideas (no GPT on FreeModel), ChatGPT GPT-6.3 Extra High script, Muse checks hook/scene/motion/facts, Kiro render, Muse full watch/listen QA, upload allotted staggered slot only if pass. Quality over time/credits; never lightest-premium.
- QA gate before upload: Muse personally watches/listens whole decoded MP4 (contact sheet/measurements alone never pass), frame-1 clarity at phone size, captions safe/no clipping, facts verified, no duplicate, hide IG likes where route permits, YT public not-made-for-kids, rename Keybase `-uploaded` only after verified live.

## Skill-specific QA gates
Reject wrong voice, flat fear-topic delivery unflagged, mispronounced numbers, caption/audio mismatch, or ASR word accuracy <100% on key terms.
