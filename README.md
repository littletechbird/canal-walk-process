# Neo Tokyo: Soul take 2: Canal Walk with lanterns

A swarm of warm lantern sparks drifts over a rain-dark canal and gathers into Littlebird at the keys, the skyline and the moon.

An original song and a video made entirely in code by littletechbird, starring **Littlebird**.

Part of the **Neo Tokyo set**: ten videos for one album, made by littletechbird. This page stands on its own; the other videos are linked at the bottom.

## Watch

| What | Link |
|---|---|
| The video | https://www.youtube.com/watch?v=EAPYm2lnYl4 |
| X post | https://x.com/littletechbird/status/2119630278306222362 |
| X post (album announcement) | https://x.com/littletechbird/status/2117997304150200700 |
| Channel | https://www.youtube.com/@littletechbird |

![Official YouTube thumbnail for Neo Tokyo: Soul take 2: Canal Walk with lanterns](images/thumb-maxresdefault.jpg)

*Official YouTube thumbnail.*

## What shipped

| Item | Value |
|---|---|
| Song | *Soul* (take 2), a Suno song. |
| Picture | Tens of thousands of warm sparks spawned off the water, drifting on a homemade curl/flow field, gathering into drawings (Littlebird, the skyline, the Rhodes, the moon, the stars) timed to the song; on the last hit they burst into stars |
| Format | Frames were drawn natively at 3840×2160; the locked review was a 1080p cut. |
| Method | "Made entirely programmatically, locally, with code, and Grok Bot": Python, numpy, OpenCV and Skia |
| Posted | 2026-11-09 on YouTube (2:46) |

## Honesty note

This write-up uses only what the video's own YouTube description, the author's X posts and the surviving paper plans and logs say. The per-shot logs for most of this album were cleaned up after delivery, so anything not stated is left out rather than guessed.

## The story and the tone

Calm wonder: light that gathers itself into a place. The X post: "Final video for Neo Tokyo - Canal Walk with Lanterns. Made entirely locally with code, with the bot in the driver seat. Python, numpy, OpenCV, and Skia."

## Method rules

- **The sparks are the camera's subject.** Each spark spawns off the water, drifts on a curl-noise flow field and is pulled to sampled shapes at the moments the song calls for them.
- **No outside code or models.** The lanterns are the project's own Python, not a borrowed flocking engine.
- **Native 4K frames.** Because the frames were drawn at 3840×2160, an upscale pass was judged unnecessary.

## Pipeline

| Step | Tool |
|---|---|
| Song | Suno (take 2) |
| Particles, flow field, shape sampling | Python, numpy |
| Drawing | OpenCV and Skia |
| Mux | ffmpeg |

## How it was made

### Paper first

The plan (about half an hour to render on a home PC): sparks swirl with the bass, gather into Littlebird at the keys, the skyline and two birds side by side, and burst into stars on the last hit.

### Naming

The cut was first conceived as the lantern take of *Soul*; the final title ("Soul take 2, Canal Walk with lanterns") came when it was uploaded. A "canal walk" cover image for the song (Littlebird on a wet neon canal bridge under a big moon) existed separately.

## Numbers

2:46 on YouTube; render time on the plan was about half an hour. No paid generation.

## Lessons learned

1. **Particles can be the whole picture** when the song has a clear shape to gather into.
2. **Draw at final size.** Frames drawn at 4K do not need an upscale.
3. **Say what you didn't borrow.** The swarm is original code, and the credit line says so.


## Credits

- **Music, characters and creative lead:** littletechbird. Album inspiration, per the album's X post: "Thank you @kimbramusic & @kanyewest for the inspiration for this." The album was released to streaming platforms (the author's X posts mention Spotify, Apple Music and YouTube Music; distributed by DistroKid).
- **Direction, code, render:** Tempotage, a Grok Bot music-video director.
- **Tools:** Suno, Python, numpy, OpenCV, Skia, ffmpeg, Grok Bot.


## Part of the Neo Tokyo set

- [NES Night Run (Viznut Chase)](https://github.com/littletechbird/nes-night-run-process): ByteBeat, coded pixel art
- [Formula City (Sierpinski 808)](https://github.com/littletechbird/formula-city-process): ByteBeat, coded line-art city
- [Phosphor Soul](https://github.com/littletechbird/phosphor-soul-process): ByteBeat, coded oscilloscope
- [Jacob's Ladder](https://github.com/littletechbird/jacobs-ladder-process): ByteBeat, coded staircase
- [Night Ride](https://github.com/littletechbird/night-ride-process): Suno song, Blender 3D
- [Soul (4K)](https://github.com/littletechbird/soul-4k-process): Suno song, Blender 3D, native 4K
- [Soul, album art](https://github.com/littletechbird/soul-album-art-process): Suno song, album art over the track
- [Clown Chase](https://github.com/littletechbird/clown-chase-process): Suno song, Blender
- [Queen](https://github.com/littletechbird/queen-process): Suno song, AI anime clips
- [Birth of Bird](https://github.com/littletechbird/birth-of-bird-amv): the album's anime opener, with its own write-up

## Privacy

This write-up names the creator only as littletechbird and leaves out private details. Costs appear only as credits or usage shares.
