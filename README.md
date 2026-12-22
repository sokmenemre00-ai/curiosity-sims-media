# curiosity-sims-media

Media for the **Curiosity Sims** short-video channel: "which side wins / which fills first" simulation Shorts and Reels.
This repo only holds what a scheduler needs to post a video by URL. It is separate from every other channel's repo.

## Layout

```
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
| `status` | `ready`, `scheduled` or `published` |
| `scheduled_at` | ISO time once scheduled, else `null` |

The raw URLs only download without a token when the repository is public.

## Adding an episode

1. Make `episodes/<NNN>-<slug>/` with `video.mp4`, `cover.jpg` and `episode.json` (copy an existing one).
2. Add the episode to `episodes/index.json`.
3. Commit and push to `main`.
