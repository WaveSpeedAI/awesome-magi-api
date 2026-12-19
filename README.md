# Awesome Sand AI MAGI-2 API

Sand AI MAGI-2 video on WaveSpeedAI. Choose an endpoint, try a prompt and adapt the example to your own media.

[Playground and pricing](https://wavespeed.ai/magi-2-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-magi-api) · [API key](https://wavespeed.ai/accesskey) · [Python wrapper](https://github.com/WaveSpeedAI/magi-2-api) · [Prompt library](#prompt-library)

## Run it via API

Sign in with the [WaveSpeed CLI](https://github.com/WaveSpeedAI/wavespeed-cli). The last command submits a paid generation.

```bash
npm i -g @wavespeed/cli
wavespeed login
wavespeed run sand-ai/magi-2/text-to-video -p 'A potter presses a thumb into wet clay. Stay close as the rim rises. The wheel hums beneath the faint scrape of a wooden tool.'
```

For Python, install the [wrapper](https://github.com/WaveSpeedAI/magi-2-api) and set `WAVESPEED_API_KEY`. This example accepts a public image URL in `IMAGE_URL`.

```python
import os
import magi_2 as api

image = os.environ["IMAGE_URL"]
outputs = api.image_to_video(
    image=image,
    prompt='Begin with the uploaded photo of a sailboat. A gust fills the sail from the bottom up. Keep the shoreline level.',
)
print(outputs)
```

## REST API

To use HTTP directly, submit once with your API key. Copy the returned `data.id` into `ID`.

```bash
curl -fsS "https://api.wavespeed.ai/api/v3/sand-ai/magi-2/text-to-video" \
  -H "Authorization: Bearer $WAVESPEED_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "A potter presses a thumb into wet clay. Stay close as the rim rises. The wheel hums beneath the faint scrape of a wooden tool."}'
```

Poll the result URL every few seconds. Stop on `completed` and read `data.outputs`, or on `failed` and inspect `data.error`.

```bash
curl -fsS "https://api.wavespeed.ai/api/v3/predictions/$ID/result" \
  -H "Authorization: Bearer $WAVESPEED_API_KEY"
```

## Model Variants

Choose 4–30 whole seconds. For first and last frames use `image` and `last_image`. For multiple references pass lists named `images`, `videos` or `audios` and describe the role of each in your prompt.

### Sand AI MAGI-2

[text-to-video](https://wavespeed.ai/models/sand-ai/magi-2/text-to-video?utm_source=github&utm_medium=readme&utm_campaign=awesome-magi-api) · [image-to-video](https://wavespeed.ai/models/sand-ai/magi-2/image-to-video?utm_source=github&utm_medium=readme&utm_campaign=awesome-magi-api) · [reference-to-video](https://wavespeed.ai/models/sand-ai/magi-2/reference-to-video?utm_source=github&utm_medium=readme&utm_campaign=awesome-magi-api)

## Prompt Library

For prompts that mention media, attach the matching files in the playground. Replace any words in braces with your own.

### 1. Sound and action

> A potter presses a thumb into wet clay. Stay close as the rim rises. The wheel hums beneath the faint scrape of a wooden tool.

### 2. First frame

> Begin with the uploaded photo of a sailboat. A gust fills the sail from the bottom up. Keep the shoreline level.

### 3. Two keyframes

> Move from the supplied street view to the supplied close-up of the bakery window in one slow dolly. End with the lettering in focus.

### 4. Image references

> Use the first image for the bicycle and the second for the alley. Follow the bicycle past the lanterns. Keep the frame color and wheel size consistent.

### 5. Motion reference

> Match the camera arc of the video reference around the ceramic vase from the image. Keep the table fixed and preserve the chipped rim.

### 6. Audio reference

> Let the supplied rhythm set the tempo. A paper bird unfolds one wing on each beat, then glides away during the final sustained note.

## Related Model Guides

Part of the WaveSpeedAI **Awesome Model** series — one guide per frontier model, all runnable through one API:

- 🎬 [awesome-seedance-api](https://github.com/WaveSpeedAI/awesome-seedance-api) — ByteDance Seedance video
- 🌊 [awesome-wan-api](https://github.com/WaveSpeedAI/awesome-wan-api) — Alibaba Wan video
- ⚡ [awesome-minimax-h3-api](https://github.com/WaveSpeedAI/awesome-minimax-h3-api) — MiniMax Hailuo H3 video
- 🎞️ [awesome-kling-api](https://github.com/WaveSpeedAI/awesome-kling-api) — Kling video
- 🖼️ [awesome-seedream-api](https://github.com/WaveSpeedAI/awesome-seedream-api) — ByteDance Seedream image
- 🎨 [awesome-gpt-image-api](https://github.com/WaveSpeedAI/awesome-gpt-image-api) — OpenAI GPT Image
- 🍌 [awesome-nano-banana-api](https://github.com/WaveSpeedAI/awesome-nano-banana-api) — Google Nano Banana image
- [awesome-happywan-api](https://github.com/WaveSpeedAI/awesome-happywan-api) — Alibaba HappyWan and Prime video
- [awesome-muse-image-api](https://github.com/WaveSpeedAI/awesome-muse-image-api) — Meta Muse Image 2 generation and editing

## Contributing

Include the endpoint, prompt and input roles. Credit the original author and only share media you have permission to publish.

## License

[CC0 1.0](LICENSE) covers the text and prompts. Model outputs are subject to the applicable provider terms.
