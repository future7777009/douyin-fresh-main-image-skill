---
name: douyin-fresh-main-image
description: Create Douyin ecommerce content-style fresh produce main images from product reference photos. Use when the user asks to analyze fresh produce references, search Douyin ecommerce/short-video-cover visual styles, reverse-engineer a six-module visual style system, generate one contentized main image per product reference, add a brand/logo anti-theft watermark, or produce Chinese Douyin shop high-conversion imagegen prompts.
---

# Douyin Fresh Main Image

## Overview

Turn fresh produce reference photos into Douyin ecommerce content-style main images. Use this with the `imagegen` skill when the user wants actual raster outputs.

This skill is not a Pinduoduo red/yellow promo-poster workflow. It keeps conversion clarity, but the visual language should feel like a high-click Douyin short-video cover: real scene, fresh action, clear hook, fewer stickers, and stronger lifestyle credibility.

The standard workflow is:

1. Inspect all provided product references and any logo/watermark reference.
2. If the user asks to browse or compare current ecommerce style, search the web for the product/category and cite useful sources in the written analysis.
3. Reverse-engineer the product-specific Douyin visual style system using the six fixed modules below.
4. Generate one 1:1 Douyin ecommerce main image per product reference unless the user asks otherwise.
5. Add the provided logo as a subtle anti-theft watermark when a logo image is provided.

## Input Roles

Label images explicitly before prompting image generation:

- Product reference: produce, packaging, scene, hand/action, freshness cues, and composition.
- Logo watermark reference: brand/logo image to add as a visible anti-theft mark.
- Style reference: optional Douyin/ecommerce cover examples whose content rhythm or layout should be borrowed but not copied.

Remove old platform watermarks, creator IDs, and unrelated source text. Do not add Douyin/TikTok logos or fake shop names.

## Six-Module Style System

When the user asks for a visual style system, output exactly these six modules, in this order:

1. **整体调性**  
   Define the Douyin content hook and purchase emotion. Bias toward "real-life freshness + short-video cover clickability + fast ecommerce trust". The image should feel like a paused frame from a good product video, not a static discount poster.

2. **画面质感**  
   Specify real produce texture and content action: hand holding, washing, cutting, pouring, opening, basket harvesting, breakfast table, or kitchen prep. Use glossy skin, water droplets, fruit stems, cut surface, and natural imperfection. Avoid plastic fruit and over-clean studio isolation.

3. **布光逻辑**  
   Use bright natural or clean kitchen/window light. Keep fruit highlights clear and faces/hands natural. Use gentle shadows for realism. Avoid heavy dark luxury lighting unless the product reference requires it.

4. **色彩体系**  
   Use product colors first. For colorful tomatoes, prioritize red, orange, yellow, green, deep purple/black, and fresh leaf green. Use Douyin-style clean white text blocks, fresh green labels, tomato red accents, and minimal black shadow for readability. Avoid full-screen Pinduoduo red/yellow dominance.

5. **字体规范**  
   Use bold rounded Chinese sans-serif. Keep text short and cover-like: one headline, one to two selling-point tags, one small trust line. Main title should be readable at phone thumbnail size; secondary text should feel like content tags, not dense specification copy.

6. **构图规范**  
   Use 1:1 square main image by default. Product should occupy about 60-70% of the canvas. Place headline top-left or upper third, selling-point tags near the product but not covering it, trust line near bottom, and watermark in a clean corner if provided. Keep breathing room.

## Douyin Produce Defaults

Default title/copy for colorful cherry tomatoes:

- Main headline: `七彩小番茄`
- Tag 1: `5-7色混搭`
- Tag 2: `一口爆汁`
- Trust badge: `现摘现发`
- Bottom small text: `酸甜多汁｜坏果包赔`

Adapt copy to the product if the user provides a different item. Keep the same copy structure:

- Product name
- One or two short sensory hooks
- One trust/action badge
- One small guarantee/flavor line

Use Chinese text only unless the user asks for another language.

## Generation Workflow

For each product reference:

1. Choose one Douyin content hook from the reference:
   - Hand-held/carrying: scale, real-life authenticity, "just got it" feeling.
   - Plate/table: snackable, breakfast, family sharing, ready to eat.
   - Washing/sink: clean, fresh,安心, immediate consumption.
   - Cutting/close-up: flavor proof, juice, texture, seed/flesh detail.
   - Basket/farm: origin harvest, 现摘现发, field-to-table story.
   - Package/unboxing: delivery trust, full weight, good arrival condition.
2. Convert the scene into a Douyin ecommerce cover, not a crowded promotion poster.
3. Use exact selected copy and specify typography placement.
4. Add the logo watermark only when provided:
   - Place lower-right by default.
   - Use about 45-65% opacity.
   - Add a thin white outline or soft shadow for readability.
   - Keep it smaller than selling points and avoid covering the produce.
5. Generate one image per product reference with `imagegen`.
6. If text is wrong, run one targeted edit that only fixes the text or watermark.

Use `references/prompt-templates.md` for reusable prompt skeletons and scene-specific patterns.

## Quality Checks

Before finalizing, check:

- It looks like a Douyin content cover, not a Pinduoduo poster.
- Product category is recognizable at thumbnail size.
- The main headline and tags are legible but not noisy.
- The scene is real and contentized; background is not pure solid color.
- Produce looks edible and natural, not plastic or over-smoothed.
- There are no old platform watermarks, creator IDs, fake brands, Douyin/TikTok logos, or misspelled Chinese.
- Any provided logo watermark is visible but not dominant.

## Reporting

When done, summarize:

- How many images were generated.
- Which content hook each image used.
- Whether a provided logo was used as an anti-theft watermark.
- Any source links used for current ecommerce/platform style research.
