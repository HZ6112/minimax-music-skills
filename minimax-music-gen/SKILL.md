---
name: minimax-music-gen
description: Use when generating music via MiniMax API. Triggers on "generate music", "make a song", "create music", "instrumental", "music cover", "cover song". Core API layer with 3 modes - vocal, cover, instrumental. Called directly or by minimax-music-play skill.
---

# MiniMax Music Generation (Core API Layer)

Core skill for music generation via MiniMax Music 2.5 API. Provides 3 modes: vocal, cover, instrumental.

## Mode Selection

```dot
digraph mode_select {
  rankdir=TB;
  start [label="What mode?" shape=diamond];
  vocal [label="Mode: vocal\n(with singing)"];
  cover [label="Mode: cover\n[PENDING API]"];
  instrumental [label="Mode: instrumental\n(no vocals)"];
  
  start -> vocal [label="has/wants lyrics"];
  start -> cover [label="has source audio\nwant new style/voice"];
  start -> instrumental [label="background music\npure melody"];
}
```

## Credentials

```python
import os
group_id = open(os.path.expanduser("~/.minimax_group_id")).read().strip()
api_key = open(os.path.expanduser("~/.minimax_api_key")).read().strip()
```

If files don't exist, use the `minimax-account-setup` skill.

## Common Settings

**Base URL:** `https://api.minimax.io` (overseas) or `https://api.minimaxi.com` (domestic)

**Headers (all endpoints):**
```
Content-Type: application/json
Authorization: Bearer {api_key}
```

**Audio settings (shared across modes):**

| Field | Values |
|-------|--------|
| `sample_rate` | 16000, 24000, 32000, **44100** |
| `bitrate` | 32000, 64000, 128000, **256000** |
| `format` | **mp3**, wav, pcm |

**Error codes (all endpoints):**

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1002 | Rate limit |
| 1004 | Auth failed |
| 1008 | Insufficient balance |
| 1026 | Sensitive content (lyrics) |
| 2013 | Invalid parameters |
| 2049 | Invalid API key |

---

## Mode 1: Vocal

Generate songs with singing. Lyrics can be user-provided, auto-generated via Lyrics API, or built-in optimizer.

### Step 1a: Lyrics Generation (Optional)

Only needed when user has no lyrics and wants them generated.

**Endpoint:** `POST {base_url}/v1/lyrics_generation?GroupId={group_id}`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `mode` | string | yes | `write_full_song` or `edit` |
| `prompt` | string | no | Theme/style, max 2000 chars |
| `lyrics` | string | no | Existing lyrics for `edit` mode, max 3500 chars |
| `title` | string | no | Song title (preserved in output) |

**Response:** `song_title`, `style_tags`, `lyrics` (with `[Verse]`, `[Chorus]`, `[Bridge]` tags)

```python
resp = requests.post(
    f"https://api.minimax.io/v1/lyrics_generation?GroupId={group_id}",
    headers=headers,
    json={"mode": "write_full_song", "prompt": "A summer romance song"},
    timeout=120,
)
result = resp.json()
lyrics = result["lyrics"]
```

### Step 1b: Music Generation

**Endpoint:** `POST {base_url}/v1/music_generation?GroupId={group_id}`

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `model` | string | yes | — | `music-2.5+` (recommended) or `music-2.5` |
| `prompt` | string | no | — | Style/mood, max 2000 chars |
| `lyrics` | string | conditional | — | Max 3500 chars. Required unless `lyrics_optimizer=true` |
| `lyrics_optimizer` | bool | no | false | Auto-generate lyrics from prompt |
| `audio_setting` | object | no | — | See Common Settings |

```python
resp = requests.post(
    f"https://api.minimax.io/v1/music_generation?GroupId={group_id}",
    headers=headers,
    json={
        "model": "music-2.5+",
        "prompt": "Upbeat pop, bright guitar",
        "lyrics": lyrics,
        "audio_setting": {"sample_rate": 44100, "bitrate": 256000, "format": "mp3"},
    },
    timeout=600,
)
```

### Vocal Quick Reference

| Scenario | lyrics | prompt | lyrics_optimizer |
|----------|--------|--------|------------------|
| User provides lyrics | user text | style desc | false |
| Lyrics API generates | API result | style desc | false |
| Built-in auto lyrics | omit | style desc | **true** |

---

## Mode 2: Cover [PENDING: waiting for cover API]

Re-create a song in a different style or with a different voice.

**Status:** API not yet available. This section will be updated when the cover API launches.

**Expected workflow:**
1. Upload source audio file
2. Specify target style/voice
3. Generate cover version

**Placeholder — do not call. Tell user:** "The Cover API is not yet available. This mode will be supported as soon as the API launches."

---

## Mode 3: Instrumental

Generate music without vocals. Only supported by `music-2.5+` model.

**Endpoint:** Same as vocal: `POST {base_url}/v1/music_generation?GroupId={group_id}`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | yes | Must be `music-2.5+` |
| `prompt` | string | yes | Style/mood description |
| `is_instrumental` | bool | yes | Must be `true` |
| `audio_setting` | object | no | See Common Settings |

```python
resp = requests.post(
    f"https://api.minimax.io/v1/music_generation?GroupId={group_id}",
    headers=headers,
    json={
        "model": "music-2.5+",
        "prompt": "Cinematic orchestral, epic battle scene",
        "is_instrumental": True,
        "audio_setting": {"sample_rate": 44100, "bitrate": 256000, "format": "mp3"},
    },
    timeout=600,
)
```

---

## Save and Play (All Modes)

Response `data.audio` is hex-encoded. Decode, save, open in system player:

```python
import subprocess, os
from datetime import datetime

audio_bytes = bytes.fromhex(result["data"]["audio"])
extra = result.get("extra_info", {})
duration_s = extra.get("music_duration", 0) / 1000

timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
output_path = os.path.expanduser(f"~/Desktop/music_{timestamp}.mp3")
with open(output_path, "wb") as f:
    f.write(audio_bytes)

# Auto-open in system player (pause/resume/scrub supported)
subprocess.Popen(["open", output_path])
```

## Important Notes

- Music generation takes 30-120s. Always use `timeout=600`.
- Lyrics API may also be slow (~60s). Use `timeout=120`.
- Lyrics support structural tags: `[Intro]`, `[Verse]`, `[Chorus]`, `[Pre-Chorus]`, `[Bridge]`, `[Outro]`.
- `is_instrumental` only works with `music-2.5+`.
- All endpoints need `GroupId` query parameter.
