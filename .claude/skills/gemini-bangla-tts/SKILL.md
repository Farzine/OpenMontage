---
name: gemini-bangla-tts
description: How to generate Bangla (Bangladesh) narration with Google Gemini TTS on this machine — models, auth quirk, quota budgeting, style prompt, batching, post-processing and Whisper verification. Use for any Gemini TTS work in MinuteMind projects.
---
# Gemini Bangla TTS (this machine)

## Access (verified 2026-12-06)
- The key is `GEMINI_API_KEY` in `.env`. It is in the new `AQ.` format and works only as a `?key=` query parameter. The `x-goog-api-key` header returns 401 `ACCESS_TOKEN_TYPE_UNSUPPORTED`, so the old `quota_probe.sh` scripts would report false failures.
- Models listed: `gemini-3.8-flash-tts` (default), `gemini-3.8-flash-lite-tts` (separate quota), `gemini-3.1-flash-tts-preview`, and the 2.5 preview TTS models.
- `GET v1beta/voices` (free, paginated) gives the prebuilt voice catalogue. No voice is bn-BD-native: the prebuilt voices are multilingual, and the language comes from the text plus the style prompt.
- The OpenMontage tool is `gemini_tts`. It has no `language_code` input; state bn-BD in the style prompt. Before Phase 3, check the current Gemini docs for a `languageCode` speech_config field.

## Quota
Free tier: about 10 TTS requests per day per model. A 429 means the quota is used up; it resets at midnight Pacific time (14:00 Bangladesh time).

Wrap every call in `timeout 180`: the SDK hangs on a 429. Plan the budget before calling: samples first (3–4 voices in 1–2 calls), then the narration in 4–5 paragraph batches.

## Voice
**Charon** was approved by the user for the শেয়ার বাজার সহজপাঠ series and the AI-2027 explainer (Dhaka accent, warm presenter). Shortlist to compare: Charon, Achird, Algieba, plus one more low male voice. Pick by listening; ASR scores only detect errors.

## Style prompt core
- "Standard Bangladeshi Bangla (bn-BD), Dhaka accent — not Kolkata."
- "Warm, confident technology documentary presenter explaining to ordinary viewers; conversational, medium pace, natural breaths."
- "Not a newsreader, not an advert."
- "Read ONLY the given text exactly; do not add or change words."
- "Pause about 1.2 s at paragraph breaks."

## Post-processing
1. Edge-trim silence below −45 dB.
2. Apply `atempo` only if needed, at most 1.08.
3. Fade 20/40 ms.
4. Convert to 48 kHz.
5. Loudness-normalize at the mix stage.

## Verification
Run Whisper large-v3 (bn) with `HF_HUB_OFFLINE=1` (otherwise it hangs), score each line against the script, and regenerate only the failing batch.

Word timestamps from Whisper drive the SRT. The SRT text is the approved script, never the ASR output.

Reuse the reference implementation: `projects/ai-2027-bangla/tools_local/gen_tts.py` and `asr_check.py`.
