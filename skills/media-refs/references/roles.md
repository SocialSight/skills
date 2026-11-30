# Roles

`generate_video` takes `medias` as `[{ "media": "<media_id or finished job_id>", "role": "<role>" }]`.

| Role | What it is | In the prompt |
|---|---|---|
| `start_image` | First frame of the video | not cited |
| `end_image` | Last frame of the video | not cited |
| `middle_frame` | A keyframe between them, in order | |
| `image` | Reference still: identity, product, look | `@Image1`, `@Image2`, in the order of `medias` |
| `video` | Reference clip, or the clip a `task` edits or extends | `@Video1` |
| `audio` | Reference soundtrack or voice | `@Audio1` |

- Leave `role` out for a reference of the media's own kind: an image is `image`, a clip is `video`, a recording is `audio`. A frame always names its role.
- A role must fit the media: a frame or an image reference is an image.
- Not every model takes every role. With `model` left out, the server uses a default that takes what you sent, or refuses with the models that do. A model's roles and how many of each are in its `list_models` row (`medias`).

## Image generation

`generate_image` takes `medias` as `[{ "media": "..." }]`: reference images only, no role. Cite them as `@Image1`, `@Image2`, in order.

## Characters

One of the user's saved characters is not a media. Cite it as `@handle` in an image or video prompt and its identity is kept.
