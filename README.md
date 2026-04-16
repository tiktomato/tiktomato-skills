# TikTomato Agent Skills

> Agent Skills for [TikTomato](https://tiktomato.com) — AI image & video generation with 20+ top models.

## Available Skills

| Skill | Description |
|-------|-------------|
| [tiktomato-image](./skills/tiktomato-image/) | Generate AI images and videos using GPT Image, FLUX.2 Pro, Seedream, Veo 3.1, and more |

## Quick Setup

### 1. Get Your API Token

Sign up at https://tiktomato.com and get your token at https://tiktomato.com/dashboard/api-keys

### 2. Install the Skill

Choose your platform:

#### Claude Code

**Option A: Plugin marketplace**
```bash
/plugin marketplace add tiktomato/tiktomato-skills
/plugin install tiktomato-image@tiktomato-skills
```

**Option B: Copy directly**
```bash
cp -r skills/tiktomato-image .claude/skills/
echo 'TIKTOMATO_TOKEN=ak_your_token_here' >> .env
```

#### Cursor

```bash
cp skills/tiktomato-image/SKILL.md .cursor/rules/tiktomato-image.md
export TIKTOMATO_TOKEN=ak_your_token_here
```

#### OpenAI Codex

```bash
cp skills/tiktomato-image/SKILL.md codex-instructions/tiktomato-image.md
```

Or use our ChatGPT GPT directly: [TikTomato GPT](https://chatgpt.com/g/g-69e097b77df08191b59880068041ab05-tiktomato-image-video-generator)

#### Windsurf

```bash
cp skills/tiktomato-image/SKILL.md .windsurf/rules/tiktomato-image.md
```

#### Cline

```bash
cp skills/tiktomato-image/SKILL.md .cline/instructions/tiktomato-image.md
```

#### Any Agent (Universal)

Simply copy the content of [`skills/tiktomato-image/SKILL.md`](./skills/tiktomato-image/SKILL.md) into your agent's custom instructions or system prompt. It works with any AI agent that can execute shell commands.

### 3. Start Using

Ask your AI agent:

> "Use TikTomato to generate a watercolor painting of a mountain landscape"

> "Generate a professional headshot using GPT Image 1.5"

> "Remove the background from this image using BiRefNet"

## Links

- [TikTomato](https://tiktomato.com) — AI image & video generation platform
- [API Docs](https://tiktomato.com/llms.txt) — Full model catalog
- [Prompts](https://tiktomato.com/prompts) — Curated prompts with preview images
- [ChatGPT GPT](https://chatgpt.com/g/g-69e097b77df08191b59880068041ab05-tiktomato-image-video-generator)
- [GitHub](https://github.com/tiktomato)

## License

Apache 2.0
