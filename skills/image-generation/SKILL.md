---
name: image-generation
description: >
  Use when the user wants a still through SocialSight MCP: a new image, an
  edit of a photo, product or campaign photography, a character sheet, or
  a storyboard of a video they asked to preview (4–6 panels, one per beat).
  Sets the call's arguments and writes the image prompt in full.
compatibility: "Requires the SocialSight MCP server. If `generate_video` or `generate_image` are unavailable, stop and tell the user to connect it."
---

# Image generation

SocialSight does not enhance prompts on the backend. Write every prompt in
full.

## Model

- Leave `model` out. The server uses the user's saved default, else the
  first default their plan includes that can make the request, and the
  result says which. Pass `model` only when the user named one.
- `list_models(kind="image")` is for when they ask about models or a
  refusal says the default cannot make this, never a step before
  generating.
- `quality`: `2K` unless they asked sharper (`4K`). `aspect_ratio`: the
  shape they asked for, else leave it out.
- An animated GIF is `output_format: "gif"`.
- The prompt never names the model. Photos in `medias` are cited by
  position ("the <role> from @Image1", `@Image2`, in the order of
  `medias`), and one of their saved characters as `@handle`.

## Edit vs new

- **Edit** (a photo is the source): the prompt states only the change;
  everything else stays — people, product, framing, layout. Never describe
  what is already in the photo; the model sees it. The source is the first
  of `medias` (`@Image1`). A second image (a logo, a person to add) comes
  after it (`@Image2`), and the prompt says what to take from it.
- **New**: a full photographic prompt — lens, light, surface, atmosphere.
  Pick a treatment (studio, lifestyle, close-up with hands, moodboard, hero
  banner, editorial) from [references/modes.md](references/modes.md).
- Text on the image: quote the exact words, where they sit, how they look.

## A storyboard for a video

Only when the user asks to see a video before it is made (skill
`video-generation`): one image, 4–6 panels, one per beat of the video, in
order, each in the **video's** `aspect_ratio`. Template: [references/storyboard.md](references/storyboard.md).

- People, animals, products, and places are identical from panel to panel;
  an uploaded photo is "the <role> from @ImageN".
- An edit of a clip: the panels are the video they asked for, beat by beat.
  Image models take no video and you cannot see the clip: build them from
  what they said and the photos they attached.
- A change to the storyboard keeps every earlier change.

A **cast sheet** ([references/cast-sheet.md](references/cast-sheet.md)) is
only for an explicit ask for character / product sheets, never a video's
preview. To keep one person, mascot, or product the same across later
images and videos, save it as a character instead (`create_character`,
from 1 to 5 photos) and cite its `@handle`.

## Start the job

Several takes of one prompt are `count` (up to 4, each its own job and
charge). N different stills are N calls. Follow
`video-generation/references/submit.md`; refusals are in
`video-generation/references/errors.md`.
