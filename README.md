# Blockbench AI Model Studio
**Live demo:** https://elsopwa.github.io/blockbench-ai-model-studio/


A prompt and a template become a cube model you can turn in the browser and download for Minecraft and Blockbench.

Without an API key, the page is a local keyword builder. `purple mini robot with hat` is a small purple robot with a hat. With the pet template, `橙色的胖猫，带翅膀` is a chubby orange cat with wings. The same words always build the same cubes, and the prompt stays on your machine.

With your own xAI key, **Build model** sends the prompt to Grok. Grok returns color, size, hat, wings, and the kind of object. This page turns those parameters into the same cube models. The key is not in this repo.

## Screenshots

![Desktop: purple mini robot with hat](docs/screenshots/desktop-robot.png)

![Desktop: 橙色的胖猫，带翅膀](docs/screenshots/desktop-cat.png)

![Phone: the same orange winged cat](docs/screenshots/mobile-cat.png)

## Run

Open `index.html`. There is no install and no build. The 3D view loads [Three.js](https://threejs.org/) from jsDelivr the first time.

If the browser blocks a `file://` page:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`. Choose robot, pet, furniture, or weapon, or press an example. **Build model** runs again when you press Enter. Changing the template rebuilds on the page and does not call Grok. Drag the preview to rotate it. Double-click to reset. Download the geometry JSON and the texture PNG. The texture on the page is zoomed; the PNG is the full atlas.

## Your xAI key

Paste a key from [console.x.ai](https://console.x.ai/) into **xAI API key**. The model name defaults to `grok-4.7`. **Build model** then calls `https://api.x.ai/v1/chat/completions` from the browser. xAI allows that cross-origin call, so this static page does not proxy the key.

The key is kept in `sessionStorage` for this tab only. A refresh keeps it. Closing the tab drops it. **Clear key** removes it immediately. It is not written to `localStorage`, the URL, or this repository.

If the key is missing, rejected, or the call fails, the page says so and shows the local keyword build instead. It does not invent a Grok result. Textures stay procedural. Grok Imagine is not used.

## Import

Downloads are `studio-<template>.geo.json` and `studio-<template>.png`. The JSON is Bedrock `minecraft:geometry`, format 1.12.0. The PNG is usually 256×256.

**Blockbench.** File → Open the JSON, or drop it on the window. In Textures, import the PNG and keep the size stored as `texture_width` / `texture_height`. Do not rescale it. If a cube is blank, apply that texture. Up and down faces use a negative `uv_size`, which is how Blockbench writes those faces. Blockbench also mirrors X while you edit and writes it back on export. That is normal for Bedrock files.

**Minecraft Bedrock.** The JSON is an entity geometry and the PNG is its texture. A resource pack still needs a client entity file that points at `geometry.studio_<template>`. This page does not write that file.

## Keywords

These apply when the key field is empty.

| | English | 中文 |
| --- | --- | --- |
| Small | mini, tiny, small, little | 迷你, 小, 小号 |
| Wide | fat, chubby, chonk, plump | 胖, 肥 |
| Hat | hat, cap, beanie | 帽, 帽子 |
| Wings | wing, wings | 翅膀, 翼 |

Colors: red 红, orange 橙/橘, yellow 黄, green 绿, cyan 青, blue 蓝, purple 紫, pink 粉, black 黑, white 白, gray 灰, brown 棕/褐, gold 金, silver 银. `橙色` is orange. `紫色` is purple. The first color word in the prompt wins.

Pet is a cat unless the prompt says dog or 狗. Furniture is a sofa unless it says chair, table, or bed (椅, 桌, 床). Weapon is a sword unless it says axe, bow, or spear (斧, 弓, 矛). Other words are ignored, and the template still builds.

With a key, Grok reads the whole prompt and picks the same kinds of parameters. The page still only builds those templates.

## Limits

- **Grok runs only with your key.** An empty key is a local keyword build. A failed call is labeled as a local keyword build.
- **The key stays in the tab.** This site has no backend. The browser sends the key only to `api.x.ai`.
- **JSON and PNG only.** There is no `.bbmodel` download.
- This is a parametric cube builder. Grok chooses parameters for that builder. It does not generate a free-form mesh or a texture.
