# TikTomato Agent Skills

> Agent Skills for [TikTomato](https://tiktomato.com) — AI image & video generation platform with 20+ top models.

## Available Skills

| Skill | Description |
|-------|-------------|
| [tiktomato-image](./skills/tiktomato-image/) | Generate AI images and videos using 20+ models (GPT Image, FLUX.2 Pro, Seedream, Veo 3.1, and more) |

## Install in Claude Code

```bash
/plugin marketplace add tiktomato/skills
```

Or install directly:

```bash
/plugin install tiktomato-image@tiktomato-skills
```

## Setup

1. Get your free API token at https://tiktomato.com/dashboard/api-keys
2. Set the environment variable:

```bash
export TIKTOMATO_TOKEN=ak_your_token_here
```

3. Ask Claude to generate images:

> "Use TikTomato to generate a watercolor painting of a mountain landscape"

## Links

- [TikTomato](https://tiktomato.com) — AI image & video generation platform
- [API Documentation](https://tiktomato.com/llms.txt) — Full model catalog
- [ChatGPT GPT](https://chatgpt.com/g/g-69e097b77df08191b59880068041ab05-tiktomato-image-video-generator) — Use in ChatGPT
- [GitHub](https://github.com/tiktomato) — Open source projects

## License

Apache 2.0
