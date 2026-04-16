# TikTomato Agent Skills

> Agent Skills for [TikTomato](https://tiktomato.com) — AI image & video generation with 20+ top models.

Supports **Claude Code**, **Cursor**, **Codex**, **Windsurf**, **Cline**, and [40+ more agents](https://github.com/vercel-labs/skills#available-agents).

## Available Skills

| Skill | Description |
|-------|-------------|
| [tiktomato-image](./skills/tiktomato-image/) | Generate AI images and videos using GPT Image, FLUX.2 Pro, Seedream, Veo 3.1, and more |

## Install

### One Command (Recommended)

```bash
npx skills add tiktomato/tiktomato-skills
```

This auto-detects your agent (Claude Code, Cursor, Codex, etc.) and installs to the correct directory.

```bash
# Install to a specific agent
npx skills add tiktomato/tiktomato-skills -a claude-code

# Install globally (available across all projects)
npx skills add tiktomato/tiktomato-skills -g

# List available skills first
npx skills add tiktomato/tiktomato-skills --list
```

### Manual Install

If you prefer, copy the skill file directly:

```bash
# Claude Code
cp skills/tiktomato-image/SKILL.md .claude/skills/tiktomato-image.md

# Cursor
cp skills/tiktomato-image/SKILL.md .cursor/rules/tiktomato-image.md

# Windsurf
cp skills/tiktomato-image/SKILL.md .windsurf/rules/tiktomato-image.md

# Cline
cp skills/tiktomato-image/SKILL.md .cline/instructions/tiktomato-image.md

# Any agent — paste SKILL.md content into your agent's instructions
```

## Setup

1. Get your API token at https://tiktomato.com/dashboard/api-keys
2. Set the environment variable:

```bash
export TIKTOMATO_TOKEN=ak_your_token_here
```

3. Ask your AI agent:

> "Use TikTomato to generate a watercolor painting of a mountain landscape"

> "Generate a professional headshot using GPT Image 1.5"

> "Remove the background from this image"

## Links

- [TikTomato](https://tiktomato.com) — AI image & video generation platform
- [API Docs](https://tiktomato.com/llms.txt) — Full model catalog
- [Prompts](https://tiktomato.com/prompts) — Curated prompts with preview images
- [ChatGPT GPT](https://chatgpt.com/g/g-69e097b77df08191b59880068041ab05-tiktomato-image-video-generator)
- [GitHub](https://github.com/tiktomato)

## License

Apache 2.0
