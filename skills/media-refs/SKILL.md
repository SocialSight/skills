---
name: media-refs
description: >
  Use when turning user attachments into SocialSight media before
  generate_image or generate_video. Use when the user pastes an image, video,
  or audio URL or a social post link; attaches a local file the runtime can
  upload; asks to reuse a previous generation as a reference, start frame, or
  end frame; supplies a product photo, face, or clip to condition a job; or
  when medias must be filled from a media_id or a finished job_id rather than
  a URL.
compatibility: "Requires the SocialSight MCP server. If `generate_video` or `generate_image` are unavailable, stop and tell the user to connect it."
---

# Media refs

An argument that takes a media takes a `media_id` or the `job_id` of a finished job. Never a URL, and never a file attached to the chat.

## Getting a media_id

- **A web URL, or a TikTok, Instagram, X or Facebook post** → `import_media` with `url`. It returns the `media_id`. A post still importing returns a `job_id` instead: read it with `get_job`.
- **A file the runtime holds and can PUT** → `upload_media` → PUT the bytes to `upload_url` with the returned `method` and `headers` → use the returned `media_id`. There is no confirm call.
- **Already in SocialSight** → its `media_id`, or the `job_id` of the job that made it. `list_media` finds earlier uploads and generations.
- **One of the user's characters** needs no media: cite it as `@handle` in the prompt (`list_characters` finds it by handle or name).

Remote MCP tools cannot read chat attachments. If the file is only in the chat and the runtime cannot upload it, say so.

## Passing it

Arguments are flat, with no `params` wrapper:

```json
{
  "prompt": "The woman from @Image1 walks in and sits at the desk.",
  "medias": [
    { "media": "<media_id>", "role": "start_image" },
    { "media": "<media_id or finished job_id>", "role": "image" }
  ]
}
```

- `generate_video`: each media is a frame (`start_image`, `end_image`, `middle_frame`) or a reference (`image`, `video`, `audio`). Leave `role` out for a reference of the media's own kind.
- `generate_image`: `medias` are reference images, each `{ "media": "..." }`. There is no role.
- The prompt cites references by position: `@Image1`, `@Image2` (the image references, in the order of `medias`), `@Video1`, `@Audio1`. A start or end frame is not cited.

## Folders

A folder is its name. Pass `folder` to a tool that makes, imports, or uploads media; a new name makes the folder. `move_media` files media that already exists and `list_folders` lists the names. Nothing is looked up or created first.

Load [references/upload-flows.md](references/upload-flows.md) for example calls and [references/roles.md](references/roles.md) for the roles.
