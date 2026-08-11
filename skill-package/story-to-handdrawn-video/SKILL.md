---
name: story-to-handdrawn-video
description: Convert Chinese story copy or ordered local images into a silent hand-drawn Remotion story video. Supports a curated 5-style user-reference library: pastel chibi comic, naive watercolor childhood, yellow-accent ink sketch, daily routine doodle, and working women commute illustration. Use when the user asks to generate, import, restyle, preview, or render a hand-drawn story video, or wants to choose and compare hand-drawn visual styles.
---

# Story to Hand-drawn Video

Use the project renderer through this Skill's `scripts/run_story_video.py`. Set `STORY_VIDEO_PROJECT` when the project is not the current working directory. The wrapper must not rely on an author-specific absolute path.

## Workflow

1. Accept inline Chinese story text, a UTF-8 text file, or ordered local images.
2. Preserve the user's wording. For text input, keep one complete sentence as one beat by default and split only long compound sentences at natural narrative turns.
3. For uploaded composite pages, automatically crop the handwritten caption and illustration, then derive an aligned black-and-white plate locally.
4. In direct-cut mode, keep the order `text -> bw_full -> color`; reveal every stage with the renderer's current wipe behavior.
5. In page-flip mode, preserve the untouched uploaded master and show it statically before curling the page from the bottom-right corner. Do not add caption, black-and-white, or recoloring stages.
6. Keep all illustration marks inside the white safe border. Use contained framing and never `cover` cropping.
7. Produce a silent MP4. Voiceover and optional BGM are post-production tasks.
8. Report the scene count, duration, output path, and whether the result is plan-only, preview, or final.

## Style Library

The machine-readable source of truth is `<project>/references/handdrawn-style-library.json`. Use:

```bash
python3 scripts/run_story_video.py --list-styles
```

`--style` accepts the order number, id, Chinese name, English name, or any registered alias. The default style is `daily-routine-doodle`.

| # | Style id | Chinese name | Best fit |
|---:|---|---|---|
| 1 | `pastel-chibi-comic` | 软萌Q版淡彩漫画 | 轻喜剧、亲密关系、治愈小故事 |
| 2 | `naive-watercolor-childhood` | 稚拙水彩童趣 | 童年、儿童视角、动物陪伴 |
| 3 | `yellow-accent-ink-sketch` | 明黄点色墨线速写 | 清新日常、人物与宠物、青春 |
| 4 | `daily-routine-doodle` | 日常手账任务涂鸦 | 日常流程、生活记录、亲子 |
| 5 | `working-women-commute` | 都市通勤女性手绘 | 都市日常、通勤故事、职场女性 |

Each style may include a user-provided reference image. Treat references as drawing-language evidence only: line quality, material, proportions, palette, color rhythm, and white-space rhythm. Ignore depicted people, actions, props, text, labels, layouts, brands, posters, and signatures unless the user's story explicitly requests them.

Never blend two recipes unless the user explicitly requests a hybrid. Keep character identity, safe framing, narrative isolation, and text accuracy independent of style.

## Uploaded Images

Preview:

```bash
python3 scripts/run_story_video.py \
  --images /absolute/01.jpg /absolute/02.jpg \
  --title "故事标题" \
  --mode preview \
  --transition cut
```

Final direct-cut render:

```bash
python3 scripts/run_story_video.py \
  --images /absolute/01.jpg /absolute/02.jpg \
  --title "故事标题" \
  --mode full \
  --transition cut \
  --page-duration 4.4
```

Final page-flip render:

```bash
python3 scripts/run_story_video.py \
  --images /absolute/01.jpg /absolute/02.jpg \
  --title "故事标题" \
  --mode full \
  --transition page-flip \
  --transition-sec 0.7
```

Use `--layout auto|composite|full` to control how uploaded pages are interpreted.

## Story Text

Plan without generating images:

```bash
python3 scripts/run_story_video.py \
  --input /absolute/story.txt \
  --title "故事标题" \
  --style daily-routine-doodle \
  --mode plan
```

Use a different built-in style:

```bash
python3 scripts/run_story_video.py \
  --input /absolute/story.txt \
  --title "故事标题" \
  --style working-women-commute \
  --mode generate
```

Use `--generator codex` by default. Use `--generator api` only when the user explicitly selects the API fallback, authorizes any third-party endpoint use, and `OPENAI_API_KEY` is available. Use `--force` only when the user explicitly wants an existing generated batch replaced.

Default to `--text-mode font` so the user's Chinese wording remains exact. Use `--text-mode image2` only when the user explicitly prioritizes source-like handwritten captions and accepts that generated Chinese glyphs may need correction.

For time jumps, ambiguous pronouns, medical scenes, accessibility-sensitive scenes, or age-sensitive characters, provide a JSON visual plan keyed by two-digit scene id through `--visual-plan`.

## Output Contract

- Text-story final: `<project>/out/picture_silent.mp4`
- Text-story preview: `<project>/out/picture_silent-preview.mp4`
- Uploaded-image final: `<project>/out/uploaded_picture_silent.mp4`
- Uploaded-image preview: `<project>/out/uploaded_picture_silent-preview.mp4`
- Resolution: final 1080x1440; preview 720x960
- Codec/audio: H.264, silent

After changing the renderer or style library, run the deterministic style-list command and one plan-only smoke test. Do not spend image-generation credits solely for validation unless the user requests visual samples.
