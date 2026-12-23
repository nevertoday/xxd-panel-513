<div align="center">

# XXD Panel 513｜Checkerboard Pop Collage

**Cuts out your subject onto a double-oval checkerboard on white, with flat doodles and sticker-style type.**

<a href="README.md">简体中文</a> · <strong>English</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 513 · 01 · Seaside girl in straw hat"><br><sub>01 · Seaside girl in straw hat</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 513 · 02 · Sunny stroll with colorful umbrella"><br><sub>02 · Sunny stroll with colorful umbrella</sub></td>
  </tr>
</table>

<p align="center"><sub>Top: the original photo. Bottom: the same photo in this style.</sub></p>

## What it is

A Skill for AI agents such as Claude Code and Codex. Give it a photo and it paints a finished PNG following the original Panel 513 prompt.

- **What it looks like:** The upper half keeps the photograph as it was taken, with its true photographic look, light and detail intact. The lower half turns into a pop collage on a pure-white ground: the photo's subject and surrounding objects are distilled, with the main subject cut out realistically over a subtle shadow and layered in front of a double-oval checkerboard backdrop, interleaved with hard-edged flat illustrations of nearby items, highlighter bars and an anthropomorphic doodle beside the title through crisp photo montage for clear figure-ground separation. Hues follow the photograph while locking into high-key, vivid value and chroma, contrasting a single bright accent and deep crisp black against the white ground in a luminous, breezy, playful and upbeat mood; built along a central axis with centred weight, graphics and white space balance evenly in the lower half, dense yet orderly, with clean margins on every side, nothing touching the edges and only a hairline margin at the bottom. Lettering can be set in any language (using simplified characters when Chinese is chosen) in the lively voice of streetwear stickers with no sentimental reflections: a stacked upper-left main title naming an object, action or place from the photo with an asterisk and highlight bar, counterweighted by small upper-right text for asymmetric balance, tiny curved English micro-text hugging the checkerboard arc, a dialogue line below paired with a curved arrow and colour block, and a bottom caption closed inside a thin hairline capsule frame.
- **Keywords:** Realistic cutout with subtle shadow · Double-oval checkerboard backdrop · Flat illustrations and character doodle · High-key single accent and crisp black · Highlighter bars and arrowed dialogue · Streetwear-sticker type and capsule caption
- **What you can make:** A top–bottom comparison (photo above, design below), a left–right comparison, the design alone, or a wallpaper set for phone, tablet, desktop and watch. Pick several at once, at any ratio or exact pixel size.
- **What it is not:** Not a filter and not a template: every image is redrawn from your photo, and each photo is its own job.

## Get started in three steps

**1. Install.** Works with Claude Code, Codex and other agents that support Skills:

```bash
npx skills add https://github.com/nevertoday/xxd-panel-513 --skill xxd-panel-513
```

Then restart your agent session. You can also `git clone` this repository and link the folder to `~/.claude/skills/xxd-panel-513` or `~/.codex/skills/xxd-panel-513`.

**2. Make sure your agent can generate images.** This Skill has no image model of its own; it uses your agent's image generation, preferably GPT Image 2.

- Codex works as is when its built-in image generation is on.
- Claude Code and other agents without built-in image generation need an OpenAI-compatible image API. It takes about five minutes: see [Setting up image generation](#setting-up-image-generation).

Not sure? Just try it. If images can't be generated, the Skill stops and tells you before doing any work.

**3. Send a photo and say one sentence:**

> Use xxd-panel-513 to turn this photo into a 3:4 top–bottom poster with an English title.

If your request is complete, it starts right away; anything you left out (layout, ratio, text) it asks about, usually in one or two questions. Results are PNGs in a new folder under `~/Desktop/xxd/xxd-panel-513/`.

## Which photos work best

**Works well**

- Still lifes and drinks with crisp shapes and props: a layered matcha latte with whisk, a mint alarm clock, a potted cactus, a berry waffle
- Expressive people and pets with vivid clothing or accessories: a winking portrait in red overalls, a dog in sunglasses and bandana, a sunlit windowsill cat
- Bright colour-block buildings, small cafés and sunny scenes: a geometric red facade with white clouds, a pink-and-green café, a palm beach with a wooden boat
- Well-lit photos with a clear dominant colour that translates cleanly into a high-key accent alongside flat doodles

**Not a good fit**

- Dark, moody or night photos meant to keep heavy shadows and muted tones, since the collage locks onto pure white and vivid high-key colour
- Soft, blurry frames where the main subject blends into the background or offers no nearby objects to turn into flat motifs
- Requests for an all-illustrated drawing without photographic realism, or for poetic reflections, since the subject stays a photo cutout and the copy avoids sentimentality
- Requests for edge-to-edge bleed, painterly soft gradients or cluttered multicolour grounds, since the layout keeps clear margins, hard-edged flat fills and a single bright accent with crisp black

## Samples

Each image below is a finished result this Skill made from one photo. The top–bottom and left–right sets use different photos.

### Top–bottom: photo above, design below

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 513 · 01 · Seaside girl in straw hat"><br><sub>01 · Seaside girl in straw hat</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 513 · 02 · Sunny stroll with colorful umbrella"><br><sub>02 · Sunny stroll with colorful umbrella</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 513 · 03 · Puppy running on the grass"><br><sub>03 · Puppy running on the grass</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 513 · 04 · Parrot on a green branch"><br><sub>04 · Parrot on a green branch</sub></td>
  </tr>
</table>

<details>
<summary>Show 12 more</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 513 · 05 · Succulents in colorful pots"><br><sub>05 · Succulents in colorful pots</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 513 · 06 · Pink and white tulips"><br><sub>06 · Pink and white tulips</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 513 · 07 · Red hibiscus with green leaves"><br><sub>07 · Red hibiscus with green leaves</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 513 · 08 · Waffle with fresh fruit"><br><sub>08 · Waffle with fresh fruit</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 513 · 09 · Plate of fresh watermelon slices"><br><sub>09 · Plate of fresh watermelon slices</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 513 · 10 · Pink frosted donut"><br><sub>10 · Pink frosted donut</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 513 · 11 · Garden watering can"><br><sub>11 · Garden watering can</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 513 · 12 · Pastel roller skates"><br><sub>12 · Pastel roller skates</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 513 · 13 · Sunlit glass greenhouse"><br><sub>13 · Sunlit glass greenhouse</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 513 · 14 · Colorful kayak on turquoise water"><br><sub>14 · Colorful kayak on turquoise water</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 513 · 15 · Fluffy clouds over green hills"><br><sub>15 · Fluffy clouds over green hills</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 513 · 16 · Colorful seashells on sunny beach"><br><sub>16 · Colorful seashells on sunny beach</sub></td>
  </tr>
</table>

</details>

### Left–right: photo left, design right

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 513 · 17 · Girl holding fresh flowers"><br><sub>17 · Girl holding fresh flowers</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 513 · 18 · Skateboarder on a sunny street"><br><sub>18 · Skateboarder on a sunny street</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 513 · 19 · Cute white bunny"><br><sub>19 · Cute white bunny</sub></td>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 513 · 20 · Red panda on a branch"><br><sub>20 · Red panda on a branch</sub></td>
  </tr>
</table>

<details>
<summary>Show 14 more</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 513 · 21 · Sunflowers in a ceramic vase"><br><sub>21 · Sunflowers in a ceramic vase</sub></td>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 513 · 22 · Yellow lemons on a branch"><br><sub>22 · Yellow lemons on a branch</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 513 · 23 · Orange-blue bird of paradise"><br><sub>23 · Orange-blue bird of paradise</sub></td>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 513 · 24 · Iced berry soda"><br><sub>24 · Iced berry soda</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 513 · 25 · Pastel ice cream cone"><br><sub>25 · Pastel ice cream cone</sub></td>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 513 · 26 · Stack of blueberry pancakes"><br><sub>26 · Stack of blueberry pancakes</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 513 · 27 · Colorful glazed ceramic teapot"><br><sub>27 · Colorful glazed ceramic teapot</sub></td>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 513 · 28 · Colorful balls of yarn"><br><sub>28 · Colorful balls of yarn</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 513 · 29 · Natural wood ukulele"><br><sub>29 · Natural wood ukulele</sub></td>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 513 · 30 · Flowering vine archway"><br><sub>30 · Flowering vine archway</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 513 · 31 · Colorful spiral staircase"><br><sub>31 · Colorful spiral staircase</sub></td>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 513 · 32 · Hot-air balloon in clear sky"><br><sub>32 · Hot-air balloon in clear sky</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 513 · 33 · Tall palms against blue sky"><br><sub>33 · Tall palms against blue sky</sub></td>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 513 · 34 · Waterfall in a sunlit valley"><br><sub>34 · Waterfall in a sunlit valley</sub></td>
  </tr>
</table>

</details>

## Just say it

No parameters to memorise. Say what you want:

| You want | Say |
|---|---|
| Top–bottom comparison | Make a 3:4 top–bottom comparison |
| Left–right comparison | Make a 16:9 left–right comparison, photo on the left |
| Design only | Just the design, no photo, 9:16 portrait |
| A wallpaper set | Make matching wallpapers for phone, tablet, desktop and watch |
| Several ratios | Make this one at 1:1, 3:4 and 16:9 |
| Your own text | Use the title “Let the wind pass through” exactly as written |
| No text | No text at all |
| Text language | Write the text in Japanese |
| A whole folder | Turn every photo in this folder into a top–bottom comparison |
| Same as last time | Use my settings from last time |

Prefer the command line? The flags map one to one:

```text
/xxd-panel-513 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale en-US
/xxd-panel-513 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-513 ./photos --mode left-right --size 16:9 --text prompt --locale ja-JP
```

All flags are listed under [Parameters](#parameters).

## FAQ

**Does the original photo have to appear?** No. Ask for “design only” or a wallpaper set and the whole canvas is design.

**Who writes the text?** By default the image model writes it from your photo; you only choose the language. Give your own words and they are used exactly; or ask for no text. Anything that looks factual (places, dates, numbers) comes only from you or from what is visible in the photo, never invented.

**What if I don't like the result?** Say “one more”. It redraws from the original photo instead of editing the last result, so every attempt is different.

**Do photos in a batch mix together?** No. Each photo is generated on its own and never borrows another photo's colours, text or layout. Settings are asked once for the whole batch.

**Where do my photos go?** Only to the image model your agent uses. The Skill uploads nothing elsewhere and never prints endpoints or keys.

**How does this relate to other Panels?** XXD Panels are a family of styles, one per number, fully independent; install only the ones you like. To have AI recommend a style for a photo, or compare several at once, use the catalog [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all).

## Original prompt

This style is defined entirely by Xiaoxiaodong's [original prompt](references/original-prompt/zh-CN.md) (in Chinese). The Skill only appends the layout, size and text settings you choose; it never summarises, translates or rewrites the prompt.

Reading translations (for reading only; never sent to the image model): [English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## Setting up image generation

You need an OpenAI-compatible API that serves `gpt-image-2` (or a compatible model) and its API key. This creates a separate config and leaves your Codex settings alone:

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # or your compatible endpoint
env_key = "XXD_IMAGE_API_KEY"
EOF

# add to ~/.zshrc or ~/.bashrc so your agent can read them
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=your-key' >> ~/.zshrc
```

Reopen your terminal and agent, then check once from this Skill's folder:

```bash
python3 scripts/configured_imagegen.py probe
```

`"ok":true` means it works. The check only reports readiness; it never prints the endpoint or key. If your Codex already generates images through a compatible API, skip this step.

## Parameters

| Flag | Values |
|---|---|
| `--mode` | `top-bottom` · `left-right` · `design-only` · `wallpaper-pack` (phone, tablet, desktop, watch); combine freely |
| `--size` | `auto` recommended · `source` match the photo · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · exact pixels such as `2160x3840`; combine freely |
| `--text` | `prompt` written from the photo · `exact` your words (with `--copy "…"`) · `none` no text |
| `--locale` | text language, e.g. `zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` a matching set · `independent` four separate designs |
| `--wallpaper-size` | device pixels, e.g. `phone=1440x3200,desktop=3840x2160` |
| `--out` | another output root (default `~/Desktop/xxd/xxd-panel-513/`) |
| `--prefs` | `last` reuse · `edit` start from last time · `new` choose again · `off` don't remember this time · `clear` forget |

- With every value given, nothing is asked; otherwise only the missing values are. Pass a folder instead of `photo.jpg` to batch.
- Combinations are generated one by one: 2 modes × 3 sizes = 6 images, each composed for its own canvas rather than cropped.
- Comparisons are exactly 50:50. Usually the model paints only the design half and a script places the untouched photo beside it, so the split is centred and the photo is unchanged.
- Files are named like `source-001-street-top-bottom-3x4-1152x1536.png`, all in one flat task folder.
- Only layout, size, text mode and language are remembered, never photos, copy or keys.

<!-- xxd-readme-ads:start -->
## About XXD

XXD is Xiaoxiaodong's abbreviated brand name. This project is created and maintained by [@xiaoxiaodong01](https://x.com/xiaoxiaodong01).

## Xiaoxiaodong multi-platform membership · CNY 699/year

> **Advertising disclosure:** The QR code, membership, and paid-service links below are XXD promotional information. Scanning or purchasing is entirely optional and does not affect access to this project.

One annual membership unlocks three benefits together: **Knowledge Planet + the XXD Member Prompt Library + membership for all General Skills**. They are included in one membership; no separate purchase is required.

<!-- xxd-panel-command-system:start -->

### How the Skills work together

| Level | Included | What it does |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | Detects available numbered Skills, recommends them by image, theme, or use, and organizes multi-style and batch tasks. |
| **Soldier** | `xxd-panel-NNN` | Each numbered Skill follows its own original brief and aesthetic to complete the specific task assigned by the General. |

<!-- xxd-panel-command-system:end -->

### What you receive

1. **One-to-one WeChat AI learning and project support**
   Add Xiaoxiaodong on WeChat via the QR code below to discuss AI learning, tools, and real projects one to one, with practical guidance and answers. Representative questions may be organized into member resources.
2. **A growing member prompt library**
   The [XXD Member Prompt Library](https://vip.xiaoxiaodong.ai/) currently contains about 140,000 prompts and keeps growing.
3. **All General Skills and usage support**
   One membership covers every General Skill, with usage guidance and Q&A when you need help.
4. **Priority for high-need requests**
   Frequently requested, high-need prompts and Skills are reviewed and developed first where appropriate.

### How to join

- [Activate membership on the member website](https://vip.xiaoxiaodong.ai/).
- Or scan the QR code below to add Xiaoxiaodong on WeChat for one-to-one activation support.

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="Contact Xiaoxiaodong" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## License

**Free for noncommercial use; commercial use needs separate permission.** This project (Skill, original prompts, scripts and documentation) is licensed under [PolyForm Noncommercial 1.0.0](LICENSE). The source is public, but it is not open source as the OSI defines it.

- **Free:** personal study and hobby work; making images from your own photos to keep or share on your personal accounts (not ads, sponsored posts or product promotion); noncommercial changes and redistribution with the LICENSE included.
- **Commercial use by individuals needs permission:** paid client work, ads and product promotion, small-batch merchandise, paid courses or communities. Usually granted, as the author confirms in writing.
- **Organisations must sign an agreement:** any commercial use by a company, studio, MCN or brand, internal use included, and any integration into an app, website, SaaS or API.
- **Not licensed:** reselling, renaming or repackaging the Skills, prompts or samples.
- The Xiaoxiaodong membership does not include a commercial licence. The original photos in the samples belong to their photographers and are shown for demonstration only.

To apply, add Xiaoxiaodong on WeChat and write "commercial licence". Full terms and the QR code: [Commercial licensing](COMMERCIAL.md).
