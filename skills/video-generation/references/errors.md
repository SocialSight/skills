# Errors

## A refused call

A call that is refused returns no `job_id`. Its result is
`{"error": {"code", "message", ...}}`: act on `code`, and use `message` for
what to tell the user.

| `code` | What to do |
|---|---|
| `INSUFFICIENT_CREDITS` | Not enough tokens. Keep the jobs already started, send no more, say which one did not start, and give `upgrade_url`. Do not retry the same paid call. |
| `PLAN_REQUIRED` | Their plan does not include the model they named. Say so, give `upgrade_url`, and offer a model their plan has. Do not switch unasked. |
| `CONTENT_MODERATION` | The prompt or a media was blocked. Say the generation was moderated and offer to change it. Do not send it again as it is. |
| `CONCURRENCY_LIMIT` | Their plan's running generations are full. Keep what started. Send the rest when a running job finishes (`get_job`); if you are not waiting, say which ones did not start and why. `upgrade_url`, when present, raises the limit. |
| `UNKNOWN_MODEL` | SocialSight has no such model. Say so and offer the closest in `allowed`. Never use another in its place unasked. |
| `INVALID_ARGUMENT` | `argument` names what is wrong and `allowed`, when present, what it takes. Fix that and call again; never send the same call twice. With no model named and `argument: "model"`, the default cannot make this: pass one from `allowed` and say which. |
| `MEDIA_NOT_READY` | The media is a job still running, or an upload whose bytes were not sent. Wait `poll_after_seconds` and call again. |
| `MEDIA_NOT_FOUND` | Not the user's media, nor a job that made any. Import it (skill `media-refs`) or find it with `list_media`. |
| `RATE_LIMITED`, `UPSTREAM_FAILURE` | Try once more after a short wait. If it fails again, say so and stop. |
| `AUTH_EXPIRED` | Ask the user to reconnect SocialSight. |
| `ACCOUNT_INACTIVE`, `FORBIDDEN` | Nothing to retry: tell the user what the message says. |
| `TOOL_SET_NOT_LISTED` | The tool is in a set this connection does not list (`tool_set`). Tell the user to add it to the MCP URL, as in `?tools=core,<set>`. |

## A job that failed

The job was started and then failed: `get_job` answers `status: "error"`
with `error.code` and `error.message`. Tell the user why. Do not start it
again unasked, and never the same way twice: change what the message names.

## Seedance and very wide or very tall stills

Seedance takes a reference, start, or end still only between 2:5 and 5:2
(a panorama is too wide). This is the still's own shape, not
`aspect_ratio`. When the video needs that still (the photo to animate, or
its only reference), ask for a crop closer to 9:16, 1:1, or 16:9.
Otherwise leave it out and say so. Never resend the same media as it is.
