<img src=".github/assets/banner.svg" alt="product-video: product videos on the real screen, cut on the beat" width="100%" />

<p align="center">
  <img alt="Claude Code skill" src="https://img.shields.io/badge/Claude%20Code-skill-d97757?style=flat-square" />
  <img alt="built on HyperFrames" src="https://img.shields.io/badge/built%20on-HyperFrames-3b82f6?style=flat-square" />
  <img alt="output MP4" src="https://img.shields.io/badge/output-MP4%201080p%20%2F%204K-22c55e?style=flat-square" />
</p>

<p align="center">
  A small skill that tells Claude Code <b>which video to make</b>: the format, the capture, the rhythm and the camera.<br />
  The render is done by the official <a href="https://github.com/heygen-com/hyperframes">HyperFrames</a> skills, bundled in this repo.
</p>

<p align="center">
  <a href="#-install"><b>Install</b></a> ·
  <a href="#-features"><b>Features</b></a> ·
  <a href="skills/product-video/SKILL.md"><b>Read the skill</b></a> ·
  <a href="https://github.com/sponsors/Andsu-dev"><b>☕ Sponsor</b></a>
</p>

<br />

<p align="center"><sub>Every clip on this page was made by Claude Code with this skill. Screens are real product UI with demo data.</sub></p>

## 🚀 Install

```bash
npx skills add Andsu-dev/video-de-produto-skill --all
```

That installs `product-video` plus the official HyperFrames skills it runs on, bundled here unmodified (Apache-2.0, [details](third_party/hyperframes/README.md)). Or copy everything in `skills/` into `~/.claude/skills/`.

Then ask Claude Code:

```text
make an offer video for https://your-landing-page.com
a 15 s short showing the "save as template" feature
build the full product demo from these screen recordings
```

## 🎬 Features

<table>
<tr>
<td width="45%">
<h3>The real screen, not a mockup</h3>
<p>The video is built on the actual product: real pages, real clicks, real states. Kinetic type only links one real screen to the next.</p>
</td>
<td><img src=".github/assets/features/real-screen.webp" alt="Customising a campaign board: menu, column picker and the saved layout, all on the real interface" width="100%" /></td>
</tr>
<tr>
<td width="45%">
<h3>A camera that travels</h3>
<p>One continuous shot per feature. The camera moves between points of focus instead of hard-cutting, with a touch of perspective and depth of field.</p>
</td>
<td><img src=".github/assets/features/continuous-camera.webp" alt="Continuous camera move over an approval dialog, from the AI check to the approved toast" width="100%" /></td>
</tr>
<tr>
<td width="45%">
<h3>Cuts and clicks on the beat</h3>
<p>The track is picked first. Every shot lasts a whole number of beats, clicks land on the beat by retiming the footage, and a subject change rides a whip or a match on the same word.</p>
</td>
<td><img src=".github/assets/features/match-cut.webp" alt="Saving a campaign as a template, then opening a new campaign from it, matched on the template name" width="100%" /></td>
</tr>
<tr>
<td width="45%">
<h3>Offer ads that sell the offer</h3>
<p>When the feature is an offer, the skill skips the storyline and builds a one-page ad: big logo, the number in giant type, short proof, CTA held at the end.</p>
</td>
<td><img src=".github/assets/features/offer-ad.webp" alt="Offer ad: a benchmark number counting down, the tagline and the closing card with logo, URL and price" width="100%" /></td>
</tr>
</table>

Also in the skill: three formats (offer ad, feature short, full demo), sharp zoom (capture at 2x or 3x, never past one source pixel per output pixel), free music from Openverse with a `CREDITS.txt`, a review loop with contact sheets, and the capture pitfalls we already hit. [Read the skill →](skills/product-video/SKILL.md)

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

<br />

<p align="center">
  made by <a href="https://x.com/andersonbrdev"><b>@andersonbrdev</b></a> · built on <a href="https://github.com/heygen-com/hyperframes">HyperFrames</a>
</p>
