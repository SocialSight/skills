# Submit

## Call shape

Arguments are flat, with no `params` wrapper. An argument the tool does not
have is refused by name.

```json
{
  "prompt": "...",
  "aspect_ratio": "9:16",
  "duration": 8,
  "medias": [{ "media": "<media_id or finished job_id>", "role": "start_image" }]
}
```

An edit of a clip:

```json
{
  "prompt": "Make her jacket red. Everything else stays as it is.",
  "task": "edit",
  "medias": [{ "media": "<the clip>", "role": "video" }]
}
```

Media is a `media_id` or a finished job's `job_id`, never a URL: import
first (skill `media-refs`). `folder` is optional on every tool that makes
media: a folder's name, made on first use.

## Start every call, then report

Each job is its own `generate_*` call and returns its `job_id` at once.
Tokens are checked on that call: do not price it first.

1. Start the planned calls (N variations = N calls).
2. Stop at the first `INSUFFICIENT_CREDITS`: keep the jobs already started,
   send no more, say which one did not start, and give `upgrade_url`.
3. Report the `job_id` of each call that started, and the model the result
   names.

## The result

- Where the host shows the SocialSight widget, the result appears there
  when it is ready: report the `job_id`s and end the turn.
- Otherwise, or when you need the result yourself, call `get_job` every
  `poll_after_seconds` until `status` is `completed` (its `results` carry
  `media_id` and `url`) or `error`.
- A failed job is not retried unasked: tell the user why it failed.

## When they asked for a storyboard first

Start the storyboard (`generate_image`) and report its `job_id`. Make the
video once that job is complete, with the `job_id` in `medias` as
`role: "image"`. Without that ask, start the video directly.

## When they ask what it costs

`estimate_cost` prices a call without starting it. It is for that
question, not a step before generating:

```json
{ "tool": "generate_video", "arguments": { "aspect_ratio": "9:16", "duration": 8 } }
```

Prices and balances are in tokens. `get_balance` says what the user has.
