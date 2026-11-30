# SocialSight Skills

[![Version](https://img.shields.io/badge/version-0.1.0-green.svg)](./VERSION)
[![Skills](https://img.shields.io/badge/skills-4-blueviolet.svg)](#skills)

Agent skills for image and video generation through the [SocialSight](https://socialsight.ai) MCP server. One set of `SKILL.md` files for Claude, a Google ADK agent, and any other client that speaks MCP. There is no CLI variant.

## Install

Requires the SocialSight MCP server. If `generate_video` or `generate_image` are unavailable, stop and tell the user to connect it.

Copy the four directories under `skills/` into the host skills path, or load them from this repo:

| Client | Path |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Cursor | `~/.cursor/skills/` |
| ADK / other | `~/.agents/skills/` or `load_skills_from_dir("skills")` |

```bash
cp -R skills/media-refs skills/video-generation skills/image-generation skills/marketing-studio ~/.claude/skills/
```

More options in [INSTALL.md](./INSTALL.md). Agent-driven install (paste into your agent): [INSTALL_FOR_AGENTS.md](./INSTALL_FOR_AGENTS.md).

## Skills

| Skill | Invoke | Description |
|---|---|---|
| [`media-refs`](./skills/media-refs) | `/socialsight:media-refs` | Turn URLs, social posts, local files, and finished jobs into media for `medias`, with the right role. |
| [`video-generation`](./skills/video-generation) | `/socialsight:video-generation` | Set the call's arguments and write the video prompt: a new clip, a photo to animate, an edit or an extension. A storyboard preview (4–6 panels) only when the user asks for one. |
| [`image-generation`](./skills/image-generation) | `/socialsight:image-generation` | Write a full image prompt — studio / lifestyle / editorial stills, edits, storyboards, and cast sheets. |
| [`marketing-studio`](./skills/marketing-studio) | `/socialsight:marketing-studio` | Pick the ad mode (UGC, tutorial, unboxing, review, showcase, TV spot, try-on, conceptual, explainer, app demo) before the prompts. |

They chain: import with `media-refs`, then the clip with `video-generation`. A storyboard (`image-generation`) comes first only when the user asks to see the video before it is made. The catalog is **not** duplicated here: a call with no `model` uses the right default, and `list_models` answers when the user asks about other models. The tools' own descriptions carry their arguments; the skills carry the workflow and the judgement.

### Image treatments

| Mode | What it's for |
|---|---|
| Studio product shot | Product on a controlled sweep / catalog background |
| Lifestyle scene | Product in a real environment |
| Close-up with hands | Tight crop with hands or partial face |
| Moodboard | Vertical pin, art-direction collage |
| Hero banner | Wide site / email / campaign header |
| Editorial | Fashion / magazine still |
| Storyboard | 4–6 panels, one per beat — the preview of a video, when the user asks for one |
| Cast sheet | Character / product sheet only when the user asks for one |

## Quick reference

| What you want | Skill | Note |
|---|---|---|
| Import a URL, a social post, or a local file | `media-refs` | A media is a `media_id` or a finished `job_id`, never a URL |
| Make a video | `video-generation` | Leave `model` out; send the aspect ratio and length. Storyboard first only on request |
| Edit or extend a clip | `video-generation` | `task`: `edit`, `extend`, or `extend_before`, with the clip as `role: "video"` |
| Studio / lifestyle / editorial still, storyboard, cast sheet | `image-generation` | Prompts are written in full — no backend enhancer |
| Ad feel (UGC, TV spot, explainer, …) | `marketing-studio` | Pick one mode from the user's words |
| Start a job, read its result, price a call | `video-generation/references/submit.md` | `get_job` for a result; `estimate_cost` only when the user asks the price, in tokens |
| A refused call or a failed job | `video-generation/references/errors.md` | Act on the error's `code` |
| Characters, voices, speech and music, Multiverse | no skill | The tools' descriptions are enough: `create_character`, `generate_audio`, `create_voice`, `multiverse_cast` |
