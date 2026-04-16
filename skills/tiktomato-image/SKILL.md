---
name: tiktomato-image
description: Generate AI images and videos using TikTomato's 20+ top models (GPT Image, FLUX.2 Pro, Seedream, Nano Banana PRO, Veo 3.1, and more). Supports text-to-image, image-to-image, background removal, upscaling, and video generation.
---

# TikTomato Image & Video Generator

Generate AI images and videos using 20+ top models through TikTomato's unified API.

## Setup

1. Get your free API token at: https://tiktomato.com/dashboard/api-keys
2. Set the environment variable:

```bash
export TIKTOMATO_TOKEN=ak_your_token_here
```

## How to Use

### Step 1: Check Available Models

Fetch the latest model catalog:

```bash
curl -s https://tiktomato.com/llms.txt
```

Or get detailed docs for a specific model:

```bash
curl -s https://tiktomato.com/llms/seedream@volcengine
```

### Step 2: Generate an Image

```bash
curl -X POST https://api.tiktomato.com/v2/generate/{modelId} \
  -H "Authorization: Bearer $TIKTOMATO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "your description here"}'
```

### Step 3: Poll for Results

```bash
curl https://api.tiktomato.com/v2/tasks/{task_id} \
  -H "Authorization: Bearer $TIKTOMATO_TOKEN"
```

Poll every 3 seconds until `status` is `completed`, then get image URLs from `result`.

## Model Selection Guide

| Need | Model | Model ID |
|------|-------|----------|
| Fast & affordable | TikTomato Image | `tiktomato-image@tk` |
| Best text rendering | GPT Image 1.5 | `gpt-image-15@ke` |
| Photorealistic | FLUX.2 Pro | `flux2-pro@ke` |
| Chinese aesthetics | Seedream | `seedream@volcengine` |
| Premium quality | Nano Banana PRO | `nano-banana-pro@ke` |
| Context-aware editing | FLUX Kontext | `flux-kontext@ke` |
| Video (text) | Veo 3.1 | `veo3-t2v@ke` |
| Video (image-to-video) | Kling 3.0 | `kling3@ke` |
| Background removal | BiRefNet | `birefnet@fal` |
| Image upscale | SeedVR2 | `seedvr2-upscale@fal` |

## Common Parameters

Most image models accept:

- `prompt` (string, required) — What to generate
- `aspect_ratio` — "1:1", "16:9", "9:16", "4:3", "3:4"
- `quality` — "low", "medium", "high"
- `input_urls` — Reference images for image-to-image

Each model may have additional parameters. Use `curl https://tiktomato.com/llms/{modelId}` to see the full parameter list.

## Examples

### Text to Image

```bash
curl -X POST https://api.tiktomato.com/v2/generate/nano-banana-pro@ke \
  -H "Authorization: Bearer $TIKTOMATO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "A cozy coffee shop interior, warm lighting, watercolor style",
    "aspect_ratio": "16:9",
    "quality": "high"
  }'
```

### Image to Image (Style Transfer)

```bash
curl -X POST https://api.tiktomato.com/v2/generate/gpt-image-15@ke \
  -H "Authorization: Bearer $TIKTOMATO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Transform into Studio Ghibli anime style",
    "input_urls": ["https://example.com/photo.jpg"],
    "quality": "high"
  }'
```

### Background Removal

```bash
curl -X POST https://api.tiktomato.com/v2/generate/birefnet@fal \
  -H "Authorization: Bearer $TIKTOMATO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "image_url": "https://example.com/photo.jpg",
    "output_format": "png"
  }'
```

### Video Generation

```bash
curl -X POST https://api.tiktomato.com/v2/generate/veo3-t2v@ke \
  -H "Authorization: Bearer $TIKTOMATO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "A cat playing with a ball of yarn, cinematic lighting",
    "duration": "5",
    "aspect_ratio": "16:9"
  }'
```

## Guidelines

- Always fetch `https://tiktomato.com/llms.txt` first to get the latest model list
- Use `https://tiktomato.com/llms/{modelId}` for detailed parameter docs
- Choose the cheapest model that meets the user's needs (TikTomato Image for simple requests)
- Enhance user's short prompts with details about lighting, style, and composition
- Poll task results every 3 seconds, timeout after 2 minutes
- Display image URLs directly to the user when completed
- If authentication fails (401), guide the user to https://tiktomato.com/dashboard/api-keys
