# douyin-fresh-main-image

Codex skill for creating Douyin ecommerce content-style fresh produce main images from product reference photos.

## What It Does

This skill helps Codex:

- Analyze fresh produce reference images.
- Search comparable Douyin ecommerce and short-video-cover styles when requested.
- Reverse-engineer a six-module Douyin visual style system.
- Generate one 1:1 contentized ecommerce main image per product reference.
- Add a brand/logo anti-theft watermark when a logo is provided.
- Produce Chinese Douyin shop high-conversion image-generation prompts.

## Design Direction

This is not a crowded Pinduoduo-style promo poster workflow. It keeps ecommerce conversion clarity, but the image should feel like a high-click Douyin short-video cover:

- real scene
- natural hand/action
- fresh produce texture
- short hook copy
- fewer stickers
- content credibility first

## Install

Clone this repository into your Codex skills folder:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/YOUR_GITHUB_USERNAME/douyin-fresh-main-image-skill.git ~/.codex/skills/douyin-fresh-main-image
```

Restart Codex, then invoke it with:

```text
[$douyin-fresh-main-image](~/.codex/skills/douyin-fresh-main-image/SKILL.md)
```

Example prompt:

```text
[$douyin-fresh-main-image](~/.codex/skills/douyin-fresh-main-image/SKILL.md)
根据这些番茄参考图，联网搜索同类抖音电商内容化主图风格，输出六大模块视觉体系，并每张参考图生成一张抖音电商主图。
```

## Files

- `SKILL.md`: Main workflow and triggering instructions.
- `references/prompt-templates.md`: Reusable image-generation prompt templates.
- `agents/openai.yaml`: Codex UI metadata.
