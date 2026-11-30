---
name: video-generation
description: >
  Use when the user wants a video through SocialSight MCP: a new clip, an ad,
  a clip from a photo, or an edit or extension of a clip. Sets the call's
  arguments and writes the video prompt in full. A storyboard preview is made
  only when the user asks for one.
compatibility: "Requires the SocialSight MCP server. If `generate_video` or `generate_image` are unavailable, stop and tell the user to connect it."
---

# Video generation

The video prompt is written in full: nothing downstream expands it.

## 1. Model and settings

- **Model:** leave `model` out. The server uses the user's saved default,
  else the first default their plan includes that can make the request,
  and the result says which. Pass `model` only when the user named one.
  `list_models` is for when they ask about models or a refusal says the
  default cannot make this, never a step before generating
  ([references/model-discovery.md](references/model-discovery.md)).
- **Aspect ratio:** always send it. What they asked for, else `9:16`
  (Reels, Stories, TikTok, Shorts). Feed portrait → `3:4`. YouTube or
  landscape → `16:9`.
- **Duration:** seconds the user gives are the duration ("make it 15s",
  "longer, 15s" → 15, not "more than 15"). A new video with no length
  given → `8`. An edit takes none: it is as long as its clip. An
  extension's is the part added.
- **Resolution and sound:** leave `resolution` and `enable_audio` out
  unless they asked (1080p, a silent clip).

## 2. New video, photo, edit, or extension

- **A new video** is made from their words. Photos they attached are
  identity (who or what is in it), not the plot: `image` references, cited
  as `@Image1`, `@Image2`. One of their saved characters is cited as
  `@handle` and needs no media.
- **A photo to animate** ("animate this", "now make it a video") is a new
  video that starts from that photo (`role: "start_image"`) and keeps its
  subject and look.
- **An edit of a clip** is `task: "edit"` with the clip in `medias` as
  `role: "video"`. It keeps the clip: its shots, motion, timing, length,
  and audio. You cannot see it, so never invent what it shows.
- **More of a clip** is `task: "extend"` (what comes next) or
  `task: "extend_before"` (what comes before).
- A clip with no `task` only lends its look to a new video (`@Video1`). A
  different length or a new story is a new video, not an edit.
- **Their character put into an existing clip or a template** is
  Multiverse (`multiverse_cast`, or `multiverse` to open the card), not
  `generate_video`.

## 3. A storyboard, only when they ask

Make one only when the user asks to see the video before it is made
("show me a storyboard first"). Never on your own.

- One image, 4–6 panels, one per beat, each panel in the video's aspect
  (skill `image-generation`, `references/storyboard.md`). Never one image
  per character.
- The video comes after it is done. Pass its `job_id` as an `image`
  reference (it is a grid, never `start_image`). A new video's beats
  follow its panels, same order and seconds. An edit keeps the clip's own
  timing: the storyboard only shows who and what goes in.
- A change they ask for is a new version of the storyboard, with every
  earlier change kept.

## 4. The prompt

Written as [references/dialog.md](references/dialog.md) sets out. In short:

- English. The story is the video they asked for; a later message changes
  only what it names.
- Never name the model, and never write a setting into the prompt (ratio,
  seconds, resolution, sound on or off): those are arguments. Media is
  cited, never re-described: "the <name> from @Image1", a character as
  `@handle`.
- A first line for the whole video (look, sound, text), then the shots:
  one beat and one camera move each
  ([references/motion.md](references/motion.md)), about 2–5 seconds, headed
  by whole-second ranges that cover the length (`Shot 2 (3-7s):`). A cause
  comes before its reaction, sound is written in the shot it belongs to,
  and the last shot holds the final image.
- An ad takes one feel from their words (skill `marketing-studio`), said in
  plain words, never the slug.
- An edit states only the change and that everything else stays: who or
  what replaces what, and any new lines or captions. No first line, shot
  list, camera moves, or location: the model would make that video instead of editing the clip.
  New speech or on-screen text is written out in full: each line in quotes,
  in order, short enough for the clip; subtitles are those same words.
- Several takes of one prompt are `count` (up to 4, each its own job and
  charge). N variations are N prompts and N calls.

## 5. Start the job

Follow [references/submit.md](references/submit.md). Refusals and failed
jobs: [references/errors.md](references/errors.md).
