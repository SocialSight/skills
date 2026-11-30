# Models and limits

`generate_video` with no `model` uses a default that can make the request,
and the result names it. Nothing is looked up first.

## When to call `list_models`

- The user asks what models there are, or which one suits something:
  `list_models(kind="video", query="20 second 1080p")`.
- The user named a model and you need what it takes:
  `list_models(model="Kling 4.0")`. A model is its id or its name.
- A refusal says the default cannot make this.

A name SocialSight does not have is refused with the closest ids
(`UNKNOWN_MODEL`). Say so and offer one; never use another model in its
place unasked. Do not copy model tables into prompts or notes: they drift.

## Reading a row

The answer is `columns`, one row per model, and a `legend`.

| Column | Meaning |
|---|---|
| `seconds` | `4-30` is every whole second from 4 to 30. `4,6,8` is those three only. |
| `sizes` | The resolutions it makes. |
| `aspect_ratios` | Exact strings. |
| `medias` | The roles it takes and the most of each: `image*10`. `!` marks one it requires. |
| `audio` | `on` or `off` is its default; `always` cannot be muted. |
| `plan` | Blank is every plan. |
| `tokens` | A typical price. `estimate_cost` prices an exact call. |
| `notes` | `task edit,extend` when it edits or extends a clip, and limits that come with a start or end frame. |

## A length or shape the model does not make

- **No model named:** send what the user asked for. The server uses a
  default that makes it, or refuses with the models that can.
- **A model named:** use the closest value it lists and say so in one
  line, with the timed beats rewritten to sum to it.

Never split one request into several clips to reach a length.
