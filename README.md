# curiosity-sims-media

Media for the **Curiosity Sims** short-video channel: "which side wins / which fills first" simulation Shorts and Reels.
This repo only holds what a scheduler needs to post a video by URL. It is separate from every other channel's repo.

**Before making any video, read [RULES.md](RULES.md)** (hook, retention and open-loop rules plus a 24-item checklist). Session instructions are in [CLAUDE.md](CLAUDE.md).

## Layout

```
RULES.md                      # video design rules + per-video checklist
CLAUDE.md                     # instructions for every video-producing session
templates/episode.json        # starting point for a new episode
episodes/
  index.json                  # list of all episodes and their status
  <NNN>-<slug>/
    video.mp4                 # 1080x1920 vertical video, h264 + aac
    cover.jpg                 # 1080x1920 cover / thumbnail
    episode.json              # title, description, URLs, metadata
```

## episode.json

| field | meaning |
|---|---|
| `episode`, `slug` | episode number and folder name |
| `title` | post title (YouTube Shorts title, max 100 chars) |
| `description` | post description / caption, hashtags included |
| `hashtags` | hashtags as a list |
| `video_url`, `cover_url` | raw.githubusercontent.com links the scheduler downloads |
| `language` | language of title and description |
| `on_screen_language` | language of the text inside the video |
| `needs_english_remake` | `true` while the video's on-screen text is not yet English |
| `format` | width, height, fps, duration, codec |
| `ai_generated`, `made_for_kids` | platform flags |
| `mechanic` | core mechanic, used to keep variety (RULES.md rule 44) |
| `arc` | setup, rise, twist, climax, payoff with timestamps |
| `rules_check` | result of the RULES.md checklist; must be all passed before publishing |
| `status` | `draft`, `ready`, `scheduled` or `published` |
| `scheduled_at` | ISO time once scheduled, else `null` |

The raw URLs only download without a token when the repository is public.

## Adding an episode

1. Design the video by RULES.md.
2. Make `episodes/<NNN>-<slug>/` with `video.mp4`, `cover.jpg` and `episode.json` (start from `templates/episode.json`) and fill `rules_check`.
3. Add the episode to `episodes/index.json`.
4. Commit and push to `main`.
