---
name: product-video
description: Makes a promo video for a product or feature (demo, offer ad, short for social) on top of the product's real screen, with HyperFrames. Use when asked for a "feature video", "launch video", "product demo", "offer video" or "a short for X/Instagram".
---

# Product video

A direction layer on top of the official `hyperframes` skill (HeyGen, Apache-2.0). That skill handles the render; this one says **which video to make**.

Prerequisite: the HyperFrames skills, bundled next to this one (or `npx skills add heygen-com/hyperframes --all` for the latest). Read the `hyperframes` skill before building any composition and follow its contract.

## 1. Pick the format before writing a script

- **Offer** (free, discount, trial): a one-page ad. Big logo at the open, the offer in giant type, one real section of the page per beat, a short proof of the product (6 to 8 s), and a close with CTA, URL and logo held for 3 s or more. 25 to 35 s.
- **Feature**: one short per feature, 10 to 20 s, a single continuous shot showing the action from start to result.
- **Full demo**: screen recording per act, with a title card between acts and zoom on the clicks. 3 to 5 min.

When torn between story and offer, it is an offer. Do not write a narrative storyline to sell an offer.

## 2. Show the real screen

- No wireframe, drawn mockup or abstract graphics standing in for the product. The video shows the actual page or screen; kinetic type only links one real screen to the next.
- Web page: `npx hyperframes capture <url> --json`, and look at the screenshots before deciding anything.
- Interaction (form, click, loading): record the real flow in the browser and log the time and position of every click in a JSON next to the clip. That is what makes automatic zoom and cuts possible later.
- Sensitive data, errors, promo banners and test accounts stay out of frame. Tell whoever asked for the video when any data is simulated.

## 3. Capture with resolution to spare

- Capture at 2x or 3x (deviceScaleFactor), PNG or JPEG 100.
- The ceiling rule: never enlarge the source past 1 source pixel per pixel of the final video. If the zoom asks for more, zoom less or re-record closer. Blur is almost always this.
- For the best finish, render in 4K and scale down to 1080p.

## 4. The music sets the timing

- Pick the track first. Free source: Openverse (`api.openverse.org/v1/audio/?q=...&license=cc0,by`). CC BY needs credit in the post; keep author, link and licence in a `CREDITS.txt`.
- Measure the BPM and the drop with `npx hyperframes beats`.
- Every shot lasts a whole number of beats. The strongest moment of the video (the offer, the result, the "sent") lands on the drop.
- A track with a weak intro: start from a stronger section.

## 5. Continuous camera, not teleport

- Between two points of focus on the same screen, the camera travels (`sine.inOut` or `power2.inOut` ease). A hard cut between nearby focuses feels stuck.
- A click lands on the beat by speeding up or slowing down the source, not by cutting.
- An abrupt state change in the interface becomes a short dissolve.
- Changing subject without a cut: a whip with horizontal blur, or a match (the same word on both screens).
- A touch of 3D (perspective, slight rotation, depth of field) makes it read as a product film; use it on wide shots, not on small text.
- Each video has its own choreography and ending. Do not repeat the same mould across a series.

## 6. Review before delivering

1. `npx hyperframes check --json` with no violations.
2. Contact sheet (one frame every 0.25 s) and check: text is legible, nothing is cropped, no blank or loading frame.
3. A title stays on screen for at least 2.2 s.
4. Watch it with sound: do the cuts and clicks hit the music?
5. Deliver the MP4 and state in one line the duration, the track used and the credit it requires.

## Pitfalls

- `scroll-behavior: smooth` on the page breaks the capture: force `auto` before the screenshot.
- Countdowns, carousels and spinners change between frames: freeze the page clock or keep them out of frame.
- An image with `loading=lazy` shows up empty: preload it before recording.
- Changed a cut? Re-render the whole video; splicing a section shifts the timeline.
- A heavy render on a busy machine drops frames: render alone, with few workers.
