---
name: concat-video-editor
description: Edit videos with Concat (open-source CapCut alternative) via its headless MCP server — multi-track timeline, titles, effects/transitions, auto-captions, export. Use for assembling/trimming reels and clips when timeline editing is better than raw ffmpeg.
---

# Concat Video Editor

Installed 2026-12-24: Concat v0.2.14 (github.com/jub0t/Concat), checksum-verified AppImage at
`~/workspace/tools/concat/Concat-0.2.14-x86_64.AppImage`, extracted binary at
`~/workspace/tools/concat/squashfs-root/usr/bin/concat`.

## How to use (headless MCP over stdio)

Run: `~/workspace/tools/concat/squashfs-root/usr/bin/concat --mcp headless`
Speak MCP JSON-RPC (initialize, then tools/call). Key tools: concat_version, project_list,
project_create (location, name, video frame/rate), project_open, timeline_read, edit_apply
(batch = one undoable step), edit_undo, project_save, preview_frame, export_start, export_wait.

Workflow: project_create/open -> timeline_read for lane/clip/media ids -> edit_apply ->
project_save -> export_start -> export_wait. Times/durations are timeline seconds;
keyframe positions and title sizes/offsets are fractions 0-1.

## Standing export spec for Shubham's reels
1080x1920, 30fps, H.264, ~10-12 Mbps, AAC (Instagram-matched, minimal recompression).
Watermark: tiny "Cozmo" bottom-right. Caption top line: comment favourite emoji for links (Fame).

Note: GUI window mode does not work on this VM (no display); headless MCP verified working.
AI models (captions/TTS/cutout) download once from Settings in GUI builds; check availability
via concat_version capabilities before promising those features headlessly.
