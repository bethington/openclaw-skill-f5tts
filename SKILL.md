---
name: f5tts
description: F5-TTS voice-cloning text-to-speech (TTS) running locally on the docker host (RTX 3060). Use when asked to generate speech audio from text and the priority is: (a) voice match to the user's preferred Captivating-Female narrator, OR (b) free at point of use (no API cost). API base: http://10.0.10.30:8770. Returns PCM-16 WAV @ 24 kHz. Coexists with whisper-asr on the same GPU; long audio (>10 min) may OOM when whisper is actively transcribing — fall back to OpenAI tts-1-hd or wait for whisper to idle. Sibling to the `vibevoice` skill (different engine, different voice catalog); pick `f5tts` for the cloned MiniMax narrator, `vibevoice` for the en-Carter_man / en-Frank_man / en-Alice_woman set.
---

# F5-TTS — local voice-cloning TTS

PyTorch F5-TTS server running in docker on the RTX 3060. Voice-cloned from the user's MiniMax `English_captivating_female1` 7-second sample, so generated audio matches the same warm-narrator vibe used in their existing research briefings. Free at point of use; ~5× realtime warm path on long-form narration; ~870 MB resident GPU footprint (model loaded once at server startup).

**Container:** `f5tts-server` on `ben@10.0.10.30`, image `f5tts-custom:latest`, restart policy `unless-stopped`.

## When to pick F5-TTS over alternatives

- **Pick `f5tts`** when the user wants the Captivating-Female narrator voice (the same one in their existing research syntheses), or when they explicitly want free local TTS, or when a cloud TTS engine has hit a daily cap.
- **Pick `vibevoice`** when the user names one of its voice IDs (`en-Carter_man`, `en-Frank_man`, `en-Alice_woman`, `en-Maya_woman`, `en-Mary_woman_bgm`).
- **Fall back to OpenAI tts-1-hd or MiniMax speech-2.8-hd** when F5-TTS is unreachable, OOM, or when the audio is >10 minutes and whisper-asr is actively transcribing.

## Endpoints

```http
POST http://10.0.10.30:8770/tts
GET  http://10.0.10.30:8770/health
GET  http://10.0.10.30:8770/
```

No authentication. LAN-only (not exposed via traefik).

## Generate Speech

```http
POST http://10.0.10.30:8770/tts
Content-Type: application/json

{
  "text": "Your narration here.",
  "speed": 1.0,
  "nfe_step": 16,
  "seed": null
}
```

**Required:** `text`.
**Common optional params:**

| Param | Default | Notes |
|---|---|---|
| `speed` | `1.0` | 0.5–2.0; 1.0 sounds natural for narration |
| `nfe_step` | `16` | Diffusion denoising steps. 16 is the sweet spot; 32 is slightly cleaner but 2× slower; 8 is faster but artifacts appear |
| `cfg_strength` | `2.0` | Classifier-free guidance; rarely needs tuning |
| `seed` | `null` | Set an int for reproducible output; null = random |
| `remove_silence` | `false` | Trim long silences in output |
| `ref_audio` | server default `/refs/captivating-female-ref.wav` | Override to clone a different voice — must be an absolute path inside the container or a docker-mounted volume |
| `ref_text` | server default | The transcript of `ref_audio`; must be supplied if you override `ref_audio` |

**Response:** `audio/wav` (PCM-16 mono, 24 kHz). The body is the raw WAV bytes — no base64, no envelope. Save directly to `.wav` and re-encode if needed (audiogen's pipeline goes WAV → ffmpeg → OGG/Opus 48 kbps mono for Telegram delivery).

**Response headers worth reading:**
- `X-Elapsed-Seconds` — pure inference time
- `X-Audio-Seconds` — duration of generated audio
- `X-Realtime-Ratio` — audio-seconds / elapsed-seconds (>1 = faster than realtime)
- `X-Sample-Rate` — always `24000`

## Health Check

```http
GET http://10.0.10.30:8770/health
```

Returns `{"status":"ok","gpu_free_mb":<int>,"gpu_used_mb":<int>}`. Probe before kicking off a long generation to make sure the GPU isn't saturated. If `gpu_free_mb` is below ~1500 and you're about to ask for >10 min of audio, prefer waiting (whisper-asr unloads after 60s idle per `MODEL_IDLE_TIMEOUT=60`) or fall back to OpenAI tts-1-hd.

## Example: short cloned-voice clip

```bash
curl -sS -X POST http://10.0.10.30:8770/tts \
  -H "Content-Type: application/json" \
  -d '{"text":"Hello — this is the cloned narrator voice running locally.","speed":1.0,"nfe_step":16}' \
  -o out.wav
```

## Performance & VRAM

- **Cold start (first request after container restart):** ~10s model load.
- **Warm path on RTX 3060, sharing VRAM with whisper-asr:**
  - Long-form narration: ~5–6× realtime
  - Short clips (<10 s): ~2× realtime (overhead-dominated)
- **Resident VRAM:** ~870 MB (model loaded; persistent).
- **Inference activations:** scale with audio length — short clips ~+200 MB, long briefings (20 min) ~+1.5 GB.

## Known coexistence rules with whisper-asr

The two GPU services share the 12 GB RTX 3060.

- **Both idle:** ~10.5 GB free (whisper unloaded, F5-TTS resident at 870 MB).
- **F5-TTS active, whisper idle:** ~9 GB free during inference.
- **F5-TTS active, whisper active (transcribing):** ~3 GB free — fine for short briefings, OOMs on >10-min audio (the 66-batch ViZDoom 20-min synthesis on 2026-04-27 hit this).
- **Recovery from OOM:** restart `f5tts-server` (`docker restart f5tts-server`) to drop accumulated activation buffers. Model reloads in ~10s.

## Audiogen integration (for context)

The user's `~/Notes/scripts/organizer/extractors/audiogen.py` already has F5-TTS wired in as a fallback engine. Set `AUDIOGEN_TTS_PRIMARY=local-f5tts` to make it primary. The existing fallback chain is `local-f5tts → minimax/speech-2.8-hd → openai/tts-1-hd`. For one-off TTS calls outside audiogen, use the `POST /tts` endpoint above directly.

## Source

- Dockerfile + server.py: `~/dev/f5tts-docker/`
- Reference audio (cloned voice): docker volume `f5tts-data`, file `/refs/captivating-female-ref.wav` + `.txt` transcript
- Memory note: `~/.claude/projects/-Users-ben/memory/reference_f5tts_server.md`
