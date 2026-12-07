---
name: real-media-rights
description: Discovery, inspection and rights-tiering of authentic photos/footage for MinuteMind documentaries; media manifest schema; no-AI-visuals rule. Use when sourcing, downloading or auditing visuals.
---
# Real media discovery and rights (MinuteMind)

## Only real media
No AI-generated or AI-edited imagery of any kind: no generative fill, no AI upscaling that invents detail, no generated backgrounds.

Editorial graphics are allowed: type, arrows, labels, timelines, and simple vector diagrams built from sourced facts.

## Rights tiers (record one for every asset)
- **A: cleared.** Press or media-kit material offered for editorial reuse (state the terms URL); CC0 or public domain; CC BY with attribution (avoid BY-SA and NC for monetized use); a written permission on file.
- **B: probably OK, documented.** An official XPENG upload used for editorial commentary when no explicit licence was found. Record the reasoning in `licensing_records.md`. The final render needs the user's sign-off on the tier-B list.
- **C: reference only.** Third-party news footage (CGTN, Reuters, etc.) or unclear rights. Never put it in the render. Use it as a research or placeholder note.
- **X: excluded.** Watermarked, DRM, paywalled, or AI-generated.

## Discovery order
1. XPENG site and pressroom images and videos, and any media-kit downloads.
2. The official XPENG YouTube channels: XPENG_Global and the CN channel. Use the yt-dlp metadata first (`--skip-download --dump-json`); thumbnails and storyboards are acceptable for triage.
3. Wikimedia Commons (licence allowlist: CC0, PD, CC BY), checking for IRON photos from expos.
4. Licensed stock for general robotics and industry B-roll: Pexels and Pixabay (their licences), Unsplash.
5. Third-party news: tier C unless a licence is found.

## Inspection
Never describe a clip you have not looked at. Extract frames at 1 fps over the candidate range (`ffmpeg -ss A -to B -vf fps=1`) and view them. Record usable in/out timestamps, orientation, burned-in text, logos and watermarks.

## Manifest schema: `ASSETS_DOCS/media_manifest.csv`
`asset_id,type,local_path,source_url,platform,creator,publisher,pub_date,event_date,title,timecode_in,timecode_out,resolution,orientation,content_description,licence,rights_tier,attribution_text,restrictions,downloaded_on,sha256,used_in_scenes`

Use `asset_id` values of the form `V-001` (video), `P-001` (photo) and `M-001` (music).

## Download rules
Use `yt-dlp` only for public uploads with no DRM, and keep the `.info.json` beside the file. Never download from a login-walled or paywalled source.
