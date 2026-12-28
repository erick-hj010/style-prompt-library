---
name: perchance-prompt-library
description: 风格提示词库技能。源头是主人 2026-12-28 从 perchance.org/text-to-image 扒下的原版预设库（references/perchance-original-prompt-library-zh.txt，原版保留不动）；本技能只在 GPT 号池上实测验证（主人令：只测试 GPT），把原版几十种风格砍掉不实用老旧的、留下实测风格准确的，配上号池词法（人物先写美、因果链、仰拍侧身回头、背景虚化衬托人物）。别人拿到本技能，照配方换主体描述即可生出各种风格准确的照片。给人物/场景选风格尾巴、写风格化提示词时用。
---

# 风格提示词库技能（GPT 实测版）

## 来源与原版

- 原版：`references/perchance-original-prompt-library-zh.txt`（Perchance 页面预设 + t2i-styles 风格库中文版，主人扒取）。**原版只读保留，不改不删**；本技能是它的实测精选改版。
- 验证口径（主人 2026-12-28 令）：只在 GPT 号池实测；技能效果 = 别人拿到能运用它生出各种风格准确的照片；不实用老旧风格去掉。

## 配方（换主体即可）

```
[主体一段写清：人物绝美+身材+表情+服装+姿势 / 或场景主体]
, [场景+角度+光线]
, [风格尾巴：下表挑一条，只叠一条]
```

词法五条（号池实测）：
1. 人物先写美：top-tier beauty 放前面；身材只写 large bust / slim waist / long slender legs，忌丰满类词（voluptuous/curvy 会写胖）。
2. 给模型讲故事：状态变化给因果链，不堆裸露/破损词。
3. 角度手法：低角度仰拍、人物占画面约 90%、侧身回头俯视、前景虚化框景、极浅景深。
4. 背景虚化衬托人物：背景压暗强虚化，人物锐化+轮廓光，否则人物不够突出细腻。
5. 词越堆脸越丑：主体写清，尾巴一条，砍 masterpiece 复读与画师名长串。GPT 不吃负面词，「不要 X」写进正文（no smiling, no text, no watermark）。

## 风格尾巴表（2026-12-28 GPT 号池同主体实测，8/8 出图）

实测主体：高冷女秘书玻璃中庭楼梯仰拍；对照图 `~/workspace/gpt-pool-test/2026-12-28_style-skill-test/contact.jpg`，逐张词在同目录 `*_prompt.txt`。

| 风格 | 尾巴（英文直接拼） | 实测判定 |
|---|---|---|
| 生活照片·真人感 | A casual real-life photograph of [主体]. It's a casual photo. Overall it's an actual real-life photograph, natural light, shallow depth of field | ★最真人。克制写法赢过堆 8K，写实首选 |
| 专业照片 | sharp focus, depth of field, HDR, professional lighting, taken with Canon EOS R5, 75mm lens | ★锐利干净，商业写真感 |
| 电影感 | cinematic shot, dynamic lighting, 75mm, Technicolor, Panavision, film still, cinematic color grading, depth of field | 暖调电影色，成立但幅度温和 |
| 赛博朋克 | cyberpunk aesthetic, glowing neon signage, wet rain-slicked reflections, futuristic metropolis, synthwave color palette | ★风格最准最强，场景被整体带走 |
| 绘画动漫 | painterly anime style, exquisite lighting and composition, detailed digital painting | ★半写实厚涂，2.5D 味准 |
| 奇幻肖像 | fantasy character art, digital painting, sharp focus, illustration, very detailed | 插画感成立，与绘画动漫接近，二选一 |
| 3D渲染 | 3d octane render, Unreal Engine 5, ray tracing, global illumination, subsurface scattering, studio showcase | 弱：GPT 仍出照片感，要真 3D 须加 figurine / CGI character / stylized 3D |
| 油画写实 | photorealistic oil painting, fine details, very detailed | 弱：几乎看不出油画，要油画须加 visible brushstrokes, oil on canvas, alla prima |

修正版尾巴（弱项加强，未实测，标注待验）：
- 真3D：`stylized 3D CGI character render, figurine-like, octane render, subsurface scattering, studio showcase, not a photograph`
- 真油画：`oil painting on canvas, visible expressive brushstrokes, alla prima, painterly texture, not a photograph`

## 已砍掉的原版风格（不实用/老旧，不进技能）

70年代浆糊杂志、复古漫画、法式漫画、丁丁漫画、中世纪手抄本、福瑞四件套、宝可梦两件套、迪士尼草图、概念草图、像素艺术、扁平插画、可爱插画/手办、年代照片变体、画师名长咒语（wlop/rutkowski/kuvshinov 串）。理由：受众不用、GPT 上风格不准或与保留项重复。原版文件里仍可查，需要时从原版抄出单独实测再决定是否加回。

## 使用说明（给拿到技能的人）

1. 先写主体：谁、长什么样、穿什么、什么姿势表情，一段写清，人物先写美。
2. 再写场景角度光线：在哪、怎么拍、光从哪来、背景虚不虚化。
3. 最后拼一条风格尾巴。想要真人选生活照片，想要风格化选赛博朋克/绘画动漫。
4. 英文词给主人看时配中文翻译；发帖词图必须一字不差，改过就贴实际出图词并明说。

## 实测记录

- 2026-12-28：同主体 8 风格 GPT 号池实测 8/8 出图（每风格 1 掷，单掷不包装成稳定概率）。判定见上表；3D 与油画弱，已给加强版尾巴待验。

## 扩充实测（2026-12-28 第二批，16/16 出图，风格全部准确）

对照图 `~/workspace/gpt-pool-test/2026-12-28_style-expand/contact.jpg`，逐张词同目录 `t*_prompt.txt`。每风格 1 掷。

| 风格 | 尾巴/写法 | 判定 |
|---|---|---|
| 二次元美女 | anime art, 4k, best quality | ★精致二次元，脸身材都顶 |
| 动漫剧照 | Anime screencap, [主体]. It's an anime screencap from a popular anime, remastered, extremely high quality, high production value | ★剧照感准 |
| 柔和动漫 | anime masterpiece with soft lighting, gentle intricate style, pixiv, garden of words style art | ★柔光清新，与剧照可分 |
| 吉卜力 | Studio Ghibli style artwork of [主体], film still, inspired by Hayao Miyazaki, film still from Spirited Away | ★一眼吉卜力 |
| 水彩 | watercolor, watercolor on textured paper, intricate details | ★水彩晕染成立 |
| 铅笔素描 | pencil sketch, graphite drawing, detailed shading, sketchbook paper texture | ★素描质感准 |
| 浮世绘 | traditional Japanese ukiyo-e woodblock print, flat color, elegant linework, Hokusai style | ★版画味十足 |
| 黏土动画 | clay animation style, stop motion claymation, handmade clay texture, miniature set | ★黏土质感准 |
| 像素艺术 | best pixel art, 16-bit pixel art, adventure game pixel art, masterful dithering | 成立，偏精细像素插画 |
| 扁平插画 | flat, 2D, vector art, made with adobe illustrator, behance competition winner, crisp lines | ★标准扁平风 |
| 纹身设计 | tattoo design, black ink linework, tattoo flash sheet on white background | ★线稿干净可直接用 |
| 游戏图标 | game art icon, centered on dark background, vibrant, mobile game asset | ★图标感准 |
| Logo | minimalist [主体] logo, flat style logo, vector, clean lines, white background | ★极简干净 |
| 奇幻地图 | fantasy world map, fantasy cartography, parchment, detailed illustrated map | ★地图要素齐全 |
| 概念艺术 | concept art, digital art, illustration, fine details, sharp, high resolution | ★场景概念图准 |
| 数字绘画 | breathtaking digital art, trending on artstation, high resolution, best quality | ★史诗感强 |

技能现共 24 种实测风格（首批 8 + 本批 16）。原版 68 种中其余为老旧/重复/小众（浆糊杂志、丁丁、中世纪手抄本、福瑞、宝可梦、图标变体等），不进技能，原版文件保留可查。
