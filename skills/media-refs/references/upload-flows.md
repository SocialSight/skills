# Upload flows

Import or upload first. `medias` takes a `media_id` or a **finished** `job_id` only, never a URL.

## URL → media_id

`import_media`:

```json
{ "url": "https://example.com/product.jpg" }
```

Optional: `type` (`auto` | `image` | `video` | `audio`; leave it `auto` unless the user said), `file_name`, and `folder` (a folder's name).

A file link returns `media_id`. A TikTok, Instagram, X or Facebook post imports its video; one still importing returns a `job_id` and `poll_after_seconds` instead. Read that job with `get_job` until it is `completed`; its `job_id` is also accepted as the media once it is.

## Local file → media_id

Only when the agent or runtime can read the bytes and PUT them itself. Not for chat attachments the MCP server cannot read.

1. `upload_media`:

```json
{ "content_type": "image/png", "size_bytes": 184320, "file_name": "hero.png" }
```

Returns `media_id`, `upload_url`, `method`, `headers`, `expires_at`, `max_bytes`.

2. PUT the file bytes to `upload_url` with the returned `method` and every returned header, unchanged.

3. Pass the returned `media_id` wherever a media is taken. Nothing else is called: the first tool given the id confirms the upload. An id whose bytes were never sent is refused with `MEDIA_NOT_READY`.

## Existing media

`list_media` lists the user's uploads and generations, newest first:

```json
{ "kind": "image", "query": "sneaker" }
```

Optional filters: `kind` (`image` | `video` | `audio`), `source` (`uploaded` | `generated`), `folder` (its name), `query` (words from the prompt or file name), `media` (one media, with its whole prompt), `limit`, `page_token`.

Generated media carries `made_with`, the tool and arguments that made it. To make something again or vary it, change what the user asked for and call that tool.

Not for waiting on a job just started: `get_job` reads one.

## Reusing a generation

A **finished** `job_id` is valid wherever a media is taken. A job still running is refused with `MEDIA_NOT_READY` and `poll_after_seconds`: wait and call again.

## Continuing a clip

To carry a clip on, pass it to `generate_video` with `role: "video"` and `task: "extend"` (`extend_before` adds what comes before). Do not cut a frame out of it to start a new clip.
