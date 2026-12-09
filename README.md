<img src=".github/assets/banner.svg" alt="product-video: product videos on the real screen, cut on the beat" width="100%" />

<p align="center">
  <img alt="Claude Code skill" src="https://img.shields.io/badge/Claude%20Code-skill-d97757?style=flat-square" />
  <img alt="built on HyperFrames" src="https://img.shields.io/badge/built%20on-HyperFrames-3b82f6?style=flat-square" />
  <img alt="output MP4" src="https://img.shields.io/badge/output-MP4%201080p%20%2F%204K-22c55e?style=flat-square" />
</p>

<p align="center">
  A small skill that tells Claude Code <b>which video to make</b>: the format, the capture, the rhythm and the camera.<br />
  The render is done by the official <a href="https://github.com/heygen-com/hyperframes">HyperFrames</a> skill.
</p>

<p align="center">
  <a href="#-install"><b>Install</b></a> ·
  <a href="#-what-you-get"><b>What you get</b></a> ·
  <a href="skills/product-video/SKILL.md"><b>Read the skill</b></a> ·
  <a href="https://github.com/sponsors/Andsu-dev"><b>☕ Sponsor</b></a>
</p>

<br />

<p align="center"><sub>Every clip on this page was made by Claude Code with this skill. Screens are real product UI with demo data.</sub></p>

## 🚀 Install

```bash
npx skills add heygen-com/hyperframes --all
npx skills add Andsu-dev/video-de-produto-skill
```

Or copy `skills/product-video` into `~/.claude/skills/`.

Then ask Claude Code:

```text
make an offer video for https://your-landing-page.com
a 15 s short showing the "save as template" feature
build the full product demo from these screen recordings
```

## ✨ What you get

### The real screen, not a mockup

The video is built on the actual product: real pages, real clicks, real states. Kinetic type only links one real screen to the next.

<p align="center">
  <img src=".github/assets/real-screen.webp" alt="Customising a campaign board: menu, column picker and the saved layout, all on the real interface" width="880" />
</p>

### A camera that travels

One continuous shot per feature. The camera moves between points of focus instead of hard-cutting, with a touch of perspective and depth of field.

<p align="center">
  <img src=".github/assets/continuous-camera.webp" alt="Continuous camera move over an approval dialog" width="880" />
</p>

### Cuts and clicks on the beat

The track is picked first. Every shot lasts a whole number of beats, clicks land on the beat by retiming the footage, and a subject change rides a whip or a match on the same word.

<p align="center">
  <img src=".github/assets/match-cut.webp" alt="Saving a campaign as a template, then opening a new campaign from it, matched on the template name" width="880" />
</p>

### Offer ads that sell the offer

When the feature is an offer, the skill skips the storyline and builds a one-page ad: big logo, the number in giant type, short proof, CTA held at the end.

<p align="center">
  <img src=".github/assets/offer-ad.webp" alt="Offer ad: a benchmark number counting down, the tagline and the closing card with logo, URL and price" width="880" />
</p>

### And the boring parts that make it sharp

| | |
| --- | --- |
| **Three formats** | Offer ad (25 to 35 s), feature short (10 to 20 s), full demo (3 to 5 min) |
| **Sharp zoom** | Capture at 2x or 3x and never enlarge past 1 source pixel per output pixel |
| **Free music** | Openverse tracks under CC0 or CC BY, with a `CREDITS.txt` |
| **Review loop** | `hyperframes check`, a contact sheet every 0.25 s, then a watch with sound |
| **Known pitfalls** | Smooth scroll, lazy images, countdowns and spinners that break a capture |

## 🧩 How it fits

```text
you: "make a short for feature X"
      │
      ▼
product-video   → format, capture plan, beat grid, camera choreography, review
      │
      ▼
hyperframes     → HTML compositions rendered frame by frame to MP4
```

## ☕ Sponsor

This skill is free and built by one person. If it saves you time, sponsoring on GitHub keeps more of these coming: [github.com/sponsors/Andsu-dev](https://github.com/sponsors/Andsu-dev).
