# Prompt Templates

Use these as compact prompt skeletons for `imagegen`. Replace bracketed fields and keep exact Chinese copy when required.

## Universal Main-Image Prompt

```text
Use case: ads-marketing
Asset type: Douyin ecommerce content-style fresh produce main image, square 1:1
Input images: Product reference image is [role/scene]. Logo reference image is [optional anti-theft brand watermark].
Primary request: Generate one finished Douyin ecommerce content-style main image for [product name] based on the product reference.
Scene/backdrop: [real content scene], no pure solid background.
Subject: [fresh produce details], abundant but natural quantity, realistic texture, visible freshness cues, [hand/action/cut/wash/harvest detail].
Style/medium: photorealistic commercial fresh produce poster, Douyin ecommerce short-video-cover style, contentized, clean, fresh, story-like, phone-screen readable.
Composition/framing: square 1:1, product occupies 60-70% of the image. Main headline in upper-left or upper third, one to two clean selling-point tags near product, small trust line near bottom, breathing room, no crowded promo layout.
Lighting/mood: bright natural/window/kitchen light, appetizing highlights, trustworthy and lively.
Color palette: product colors as hero; natural scene colors; clean white text blocks, fresh green labels, tomato red accents, subtle dark shadow for readability.
Text (verbatim, Chinese only): Main headline "[headline]". Tag 1 "[tag 1]". Tag 2 "[tag 2]". Badge "[badge]". Small bottom text "[bottom text]".
Logo watermark: If a logo reference is provided, add it as a small anti-theft watermark in the lower-right corner. Remove background/glow if needed, keep Chinese wordmark, semi-transparent 45-65%, thin white outline or soft shadow. Do not include unrelated English text.
Typography: bold rounded Chinese sans-serif, short cover-like copy, clear hierarchy, comfortable line spacing.
Constraints: no Douyin/TikTok logo, no platform logos, no old watermarks, no fake brand names, no excessive promo stickers, no extra tiny text, no misspelled Chinese, no pure-color background, no plastic-looking produce.
```

## Scene Hooks

### Hand-Held / Carrying

Use for product references showing a hand, handle, basket, bucket, or scale comparison.

Core emotion: real, just picked/received, abundant, trustworthy.

Useful additions: transparent bucket, hand motion, one cut fruit in foreground, blurred kitchen or garden background.

### Plate / Table

Use for references showing a plate, bowl, breakfast table, cutting board, or snack scene.

Core emotion: ready-to-eat, family snack, daily freshness.

Useful additions: breakfast drink, salad bowl, soft table textile, a few scattered pieces, one cut fruit.

### Washing / Sink

Use for references showing water, hands washing produce, kitchen sinks, or draining baskets.

Core emotion: clean, fresh,安心, wash-and-eat.

Useful additions: faucet stream, water droplets, cream basket, label such as `洗净即食` when appropriate.

### Cutting / Texture Close-Up

Use for references showing cut surfaces, fruit flesh, juice, seeds, or macro product texture.

Core emotion: flavor proof, juicy, crisp/sweet/sandy texture.

Useful additions: cut half in front, juice bead, shallow depth of field, tag such as `一口爆汁`.

### Basket / Farm

Use for references showing baskets, vines, farms, orchards, greenhouses, or fresh-picked produce.

Core emotion: origin story, 现摘现发, field-to-table.

Useful additions: woven basket, greenhouse blur, fruit vines, hand holding basket, badge such as `现摘现发`.

### Package / Unboxing

Use for references showing cartons, protective packaging, full weight, shipping, or opened parcels.

Core emotion: delivery trust, full weight, intact arrival, after-sales guarantee.

Useful additions: open carton, foam net, scale/weight cue, trust line such as `坏果包赔`.

## Copy Library

Colorful cherry tomatoes:

```text
七彩小番茄
5-7色混搭
一口爆汁
现摘现发
酸甜多汁｜坏果包赔
```

Generic produce pattern:

```text
[产品名]
[规格/品种/颜色卖点]
[核心口感或动作卖点]
[发货/产地/新鲜承诺]
[口感/售后/物流保障]
```
