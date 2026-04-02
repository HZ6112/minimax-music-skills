---
name: minimax-music-play
description: Use when user wants creative music workflows beyond basic generation. Triggers on "code to music", "refine prompt", "music playlist", "personalized playlist", "cover template", "recommend music style". Creative layer that calls minimax-music-gen for actual generation.
---

# MiniMax Music Play (Creative Workflows)

Creative music workflows built on top of `minimax-music-gen`. Each play is an independent module.

**REQUIRED SUB-SKILL:** Use `minimax-music-gen` for all music generation API calls.

## Play Selection

```dot
digraph play_select {
  rankdir=TB;
  start [label="What does user want?" shape=diamond];
  p1 [label="Play 1:\nPrompt Crafter"];
  p2 [label="Play 2:\nCode to Music"];
  p3 [label="Play 3:\nCover Templates\n[PENDING API]"];
  p4 [label="Play 4:\nPersonalized Playlist"];
  gen [label="Call minimax-music-gen" shape=box];

  start -> p1 [label="wants better prompt\nor doesn't know what style"];
  start -> p2 [label="has code repo\nwants it as music"];
  start -> p3 [label="wants to cover\nan existing song"];
  start -> p4 [label="wants playlist based\non listening history"];
  p1 -> gen;
  p2 -> gen;
  p3 -> gen;
  p4 -> gen;
}
```

---

## Play 1: Prompt Crafter

Help users who don't know what they want or want to refine their description into a high-quality music prompt.

### Workflow

1. **Gather intent** — Ask user a series of guided questions:

   | Dimension | Example options |
   |-----------|----------------|
   | Mood | Happy, Sad, Energetic, Relaxing, Mysterious |
   | Genre | Pop, Rock, Jazz, Electronic, Classical, R&B, Hip-hop, Folk |
   | Tempo | Slow ballad, Medium groove, Fast energetic |
   | Instruments | Piano, Guitar, Synth, Orchestra, Drums, Bass |
   | Scene | Road trip, Late night, Coffee shop, Workout, Film score |
   | Reference | "Similar to Coldplay" / "Like a Tatsuro Yamashita vibe" |

2. **Compose prompt** — Combine dimensions into a structured prompt:
   ```
   {genre} style, {mood} mood, {tempo} tempo, featuring {instruments}, 
   {scene} atmosphere, inspired by {reference}
   ```

3. **Confirm with user** — Show the composed prompt, let user adjust.

4. **Generate** — Call `minimax-music-gen` with the finalized prompt.

### Key Principle
Use AskUserQuestion with **concrete style presets** as options. Users who want custom input will naturally use "Other".

---

## Play 2: Code to Music (@Catherine)

Transform a code repository's characteristics into music.

### Workflow

1. **Analyze codebase** — Read the repo and extract features:

   | Code Feature | Music Mapping |
   |-------------|---------------|
   | Language (Python/JS/Rust...) | Genre/instrument palette |
   | Repo size (LOC) | Song duration |
   | Complexity (nesting depth, cyclomatic) | Rhythm complexity, tempo |
   | Comment ratio | Vocal vs instrumental balance |
   | Error handling density | Minor key / tension |
   | Test coverage | Harmony / consonance |
   | Git activity (commits/day) | Energy / BPM |
   | File structure depth | Layering / arrangement |

2. **Generate prompt** — Map analysis into music description:
   ```
   Example: Python ML repo, 5k LOC, high complexity, good test coverage
   → "Progressive electronic, complex layered synths, steady confident rhythm,
      bright harmonies with occasional tension, medium-high energy"
   ```

3. **Generate lyrics (optional)** — Create lyrics that reference the code:
   - Function names as metaphors
   - README themes as song themes
   - Error messages as dramatic moments

4. **Generate music** — Call `minimax-music-gen` (vocal or instrumental based on analysis).

5. **Present results** — Show the mapping table + play the music.

---

## Play 3: Cover Templates [PENDING: waiting for cover API]

Pre-built style templates for covering songs in different genres.

**Status:** Blocked on cover API. Templates are defined; generation will work once API launches.

### Planned Templates

| Template | Prompt Style | Description |
|----------|-------------|-------------|
| Acoustic Unplugged | acoustic guitar, warm vocals, intimate | Stripped-down acoustic version |
| 80s Retro | 80s synth, drum machine, reverb | Retro synthwave cover |
| Lo-fi Chill | lo-fi beats, vinyl crackle, mellow | Relaxed lo-fi version |
| Orchestra Epic | full orchestra, cinematic, dramatic | Orchestral arrangement |
| Jazz Lounge | jazz piano, upright bass, smooth | Jazz-style cover |
| EDM Club | electronic, heavy bass, club energy | Electronic dance remix |

### Expected Workflow (once API available)
1. User provides source audio or song reference
2. User picks a template (or describes target style)
3. Call cover API with source + template prompt
4. Save and play result

**Placeholder — tell user:** "Cover templates are ready but the Cover API is not yet available. This will work as soon as the API launches."

---

## Play 4: Personalized Playlist (@Dora)

Generate a playlist based on user's music preferences from streaming platforms.

### Workflow

```dot
digraph playlist {
  rankdir=TB;
  source [label="Get preferences" shape=diamond];
  manual [label="User describes\ntaste manually"];
  history [label="Read listening\nhistory file"];
  analyze [label="Analyze: genres,\nmoods, patterns"];
  plan [label="Plan playlist\n(5-10 songs)"];
  generate [label="Generate each song\nvia minimax-music-gen"];
  save [label="Save all to\nplaylist folder"];
  play [label="Auto-play folder"];
  memory [label="Save preferences\nto memory (optional)"];
  done [label="Done" shape=doublecircle];

  source -> manual [label="no history file"];
  source -> history [label="has export file"];
  manual -> analyze;
  history -> analyze;
  analyze -> plan;
  plan -> generate;
  generate -> save;
  save -> play;
  play -> memory;
  memory -> done;
}
```

### Step 1: Get Music Preferences

**Option A: From streaming platform export**
- NetEase Cloud Music: exported playlist JSON/CSV
- Apple Music: `Library.xml` or exported playlist
- Spotify: exported data package

Read the file → extract top genres, artists, moods.

**Option B: Manual description**
Ask user about their taste using Prompt Crafter (Play 1) approach.

### Step 2: Analyze & Plan Playlist

From preferences, create a diverse playlist plan:
```
Playlist: "Late Night Vibes" (7 songs)
1. Lo-fi hip-hop, rainy mood — instrumental
2. Indie folk ballad, introspective — vocal
3. Jazz piano, smooth and warm — instrumental
4. Dream pop, ethereal vocals — vocal
5. Ambient electronic, space atmosphere — instrumental
6. Acoustic singer-songwriter — vocal
7. Classical piano, peaceful — instrumental
```

### Step 3: Generate & Save

- Create output folder: `~/Music/minimax-playlist/{playlist_name}/`
- Generate each song via `minimax-music-gen` (vocal or instrumental per plan)
- Name files sequentially: `01_lofi_rainy.mp3`, `02_indie_folk.mp3`, etc.

### Step 4: Auto-Play

Open the entire folder in system player for continuous playback:
```python
import subprocess
subprocess.Popen(["open", playlist_folder])
```

Or use mpv for sequential playback:
```bash
mpv --playlist-start=0 ~/Music/minimax-playlist/{name}/*.mp3
```

### Step 5: Save Preferences (Optional)

If user agrees, save their music taste to Claude memory for future sessions:
```markdown
# Memory: music-preferences
User likes: lo-fi, indie folk, jazz, dream pop
Preferred moods: calm, introspective, nostalgic
Usual context: late night, work focus, relaxation
```

Next time user asks for music, automatically incorporate these preferences into prompts.

---

## Cross-Play Combinations

Plays can be combined:

| Combination | Example |
|-------------|---------|
| Play 1 + Play 4 | Craft refined prompts for each song in a playlist |
| Play 2 + Play 3 | Generate music from code, then create a cover version |
| Play 1 + Play 2 | User refines the code-to-music mapping manually |

---

## Module Status

| Play | Status | Owner |
|------|--------|-------|
| Prompt Crafter | Ready | — |
| Code to Music | Ready (needs testing) | @Catherine |
| Cover Templates | Blocked on API | — |
| Personalized Playlist | Ready (needs testing) | @Dora |
