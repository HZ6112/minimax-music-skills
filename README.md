# MiniMax Music Skills

Claude Code skills for music generation using the [MiniMax](https://platform.minimax.io) Music 2.5 API.

## Skills

### `minimax-music-gen` — Core API Layer
Music generation with 3 modes:
- **Vocal**: Songs with singing (auto-generates lyrics or uses provided lyrics)
- **Cover**: Re-create songs in different styles *(pending API)*
- **Instrumental**: Background music, soundtracks, beats

### `minimax-music-play` — Creative Workflows
Creative plays built on top of `minimax-music-gen`:
- **Prompt Crafter**: Guided prompt refinement for better music output
- **Code to Music**: Transform code repos into music based on code characteristics
- **Cover Templates**: Pre-built style templates for covers *(pending API)*
- **Personalized Playlist**: Generate playlists based on listening history

## Installation

```bash
# Copy skills to your Claude Code skills directory
cp -r minimax-music-gen ~/.claude/skills/
cp -r minimax-music-play ~/.claude/skills/
```

## Prerequisites

- MiniMax API credentials (`~/.minimax_api_key` and `~/.minimax_group_id`)
- Python with `requests` package
- macOS (for `open` command auto-play)

## Usage

Just ask Claude Code:
- "Generate a song about summer" → triggers `minimax-music-gen`
- "Turn this code into music" → triggers `minimax-music-play`
- "Create a playlist for studying" → triggers `minimax-music-play`
