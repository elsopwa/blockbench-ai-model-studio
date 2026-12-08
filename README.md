# Blockbench AI Model Studio

A prompt and a template become a cube model you can turn in the browser and download for Minecraft and Blockbench.

`purple mini robot with hat` is the default: a small purple robot with a hat. With the pet template, `橙色的胖猫，带翅膀` is a chubby orange cat with wings. The same words always build the same cubes. The prompt stays on your machine.

## Screenshots

![Desktop: purple mini robot with hat](docs/screenshots/desktop-robot.png)

![Desktop: 橙色的胖猫，带翅膀](docs/screenshots/desktop-cat.png)

![Phone: the same orange winged cat](docs/screenshots/mobile-cat.png)

## Run

Open `index.html`. There is no install and no build. The 3D view loads [Three.js](https://threejs.org/) from jsDelivr the first time. Building the model does not send the prompt anywhere.

If the browser blocks a `file://` page:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`. Choose robot, pet, furniture, or weapon, or press an example. **Build model** runs again when you switch template or press Enter. Drag the preview to rotate it. Double-click to reset. Download the geometry JSON and the texture PNG. The texture on the page is zoomed; the PNG is the full atlas.

## Import

Downloads are `studio-<template>.geo.json` and `studio-<template>.png`. The JSON is Bedrock `minecraft:geometry`, format 1.12.0. The PNG is usually 256×256.

**Blockbench.** File → Open the JSON, or drop it on the window. In Textures, import the PNG and keep the size stored as `texture_width` / `texture_height`. Do not rescale it. If a cube is blank, apply that texture. Up and down faces use a negative `uv_size`, which is how Blockbench writes those faces. Blockbench also mirrors X while you edit and writes it back on export. That is normal for Bedrock files.

**Minecraft Bedrock.** The JSON is an entity geometry and the PNG is its texture. A resource pack still needs a client entity file that points at `geometry.studio_<template>`. This page does not write that file.

## Keywords

| | English | 中文 |
| --- | --- | --- |
| Small | mini, tiny, small, little | 迷你, 小, 小号 |
| Wide | fat, chubby, chonk, plump | 胖, 肥 |
| Hat | hat, cap, beanie | 帽, 帽子 |
| Wings | wing, wings | 翅膀, 翼 |

Colors: red 红, orange 橙/橘, yellow 黄, green 绿, cyan 青, blue 蓝, purple 紫, pink 粉, black 黑, white 白, gray 灰, brown 棕/褐, gold 金, silver 银. `橙色` is orange. `紫色` is purple. The first color word in the prompt wins.

Pet is a cat unless the prompt says dog or 狗. Furniture is a sofa unless it says chair, table, or bed (椅, 桌, 床). Weapon is a sword unless it says axe, bow, or spear (斧, 弓, 矛). Other words are ignored, and the template still builds.

## Limits

- **Local and parametric only.** The page never calls Grok. These models are not Grok generations. The name says "AI"; the banner on the page says the API is not connected.
- **JSON and PNG only.** There is no `.bbmodel` download.
- This is a keyword builder, not a general 3D generator.

## Roadmap

Not in this build:

- Optional bring-your-own-key Grok. A key typed in the browser would turn a free-form prompt or reference image into model parameters, and Grok Imagine would suggest textures that stay on the UV atlas. The key would not be stored in the repo.
- `.bbmodel` export.
