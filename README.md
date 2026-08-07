# AI News Video Pipeline

Automated sarcastic news-format short-form video generator. Given a news topic, produces a fully rendered MP4 with voiceover, captions, and branded visuals — ready to publish to YouTube Shorts / TikTok.

## Stack

- **Scripting:** Claude API — LLM scriptwriting with sarcastic news-anchor tone
- **Rendering:** Remotion — React-based programmatic video composition
- **Voice:** edge-tts — Microsoft neural voices
- **Video processing:** External ffmpeg (bundled ffmpeg crashes on Windows — exit 0xC0000005)
- **Runtime:** Node.js

## Architecture

```
News topic
    → Claude API (script generation)
    → Remotion (video render)
         ↑
    edge-tts (voiceover) + dynamic assets
    → MP4 output
```

## Usage

```bash
node make_episode.mjs "topic here"
```

## Key decisions

- External ffmpeg binary required — bundled Remotion ffmpeg crashes on Windows with exit code 0xC0000005
- Claude API system prompt tuned for sarcastic news-anchor voice, not generic summarisation
- Remotion chosen over canvas/ffmpeg-only for React component reuse and precise timing control

## Related

- [History Shorts Engine](https://github.com/NimishRangani/history-shorts-engine) — sister pipeline using Modal + FLUX
- [n8n Email Automation](https://github.com/NimishRangani/n8n-email-automation) — distribution automation