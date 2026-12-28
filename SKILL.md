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

## 中文填空模板（合并版，2026-12-28）

形式借鉴另一版 GPTfree 改写（中文自然语言模板 + 规避句），内容只保留本技能实测过的 24 种，尾巴以实测英文为准、中文模板与英文尾巴二选一或叠加。用法：把【画面描述】换成主体+场景，其余照抄。

通用模板：生成一张图片：【主体是谁、做什么动作、在什么场景】。整体采用[风格]，光影为[光线]，构图为[远景/中景/特写]。规避：不要出现[不想要的元素]、模糊、变形、水印。

| 风格 | 中文模板（填空即用） |
|---|---|
| 生活照片 | 生成一张随意的生活照片：【画面描述】。像真实生活中随手拍的，自然不摆拍，光线真实，不要精修感。规避：不要塑料感皮肤、不要影棚感 |
| 专业照片 | 生成一张专业写真：【画面描述】。锐利对焦，背景自然景深虚化，专业布光，像全画幅相机 75mm 镜头拍摄 |
| 电影感 | 生成一张电影剧照：【画面描述】。电影式戏剧光影，胶片颗粒与电影调色，宽银幕构图，有叙事感。规避：不要平淡光线、不要随手拍感 |
| 赛博朋克 | 生成一幅赛博朋克图像：【画面描述】。发光霓虹招牌，雨后湿地面反射，未来都市氛围，合成波霓虹色。规避：不要白天日光、不要暗淡色彩 |
| 绘画动漫 | 生成一幅绘画风动漫插画：【画面描述】。细腻绘画笔触，通透光影，色彩明亮柔和，构图精致 |
| 二次元美女 | 生成一幅精致二次元插画：【人物描述】。线稿干净，上色通透，人物绝美。规避：不要写实照片感、不要变形 |
| 动漫剧照 | 生成一张动漫剧照：【画面描述】。像热门动画的修复版剧照，画质极高，制作精良 |
| 柔和动漫 | 生成一幅柔光动漫插画：【画面描述】。柔和光线，细腻清新，像言叶之庭的画面质感 |
| 吉卜力 | 生成一幅吉卜力风格动画剧照：【画面描述】。手绘背景，温暖治愈，宫崎骏式田园与天空 |
| 奇幻肖像 | 生成一幅奇幻角色插画：【人物描述】。数字绘画，锐利对焦，细节丰富 |
| 水彩 | 生成一幅水彩画：【画面描述】。水彩在纹理纸上的晕染，色彩透明，留白自然 |
| 铅笔素描 | 生成一幅铅笔素描：【画面描述】。石墨排线，明暗细腻，速写本纸纹质感。规避：不要彩色 |
| 浮世绘 | 生成一幅浮世绘木刻版画：【画面描述】。平涂色块，线条优雅，葛饰北斋式构图与海浪云纹 |
| 黏土动画 | 生成一张黏土定格动画画面：【画面描述】。手工黏土质感，微缩场景，柔和影棚光 |
| 像素艺术 | 生成一幅 16-bit 像素画：【画面描述】。冒险游戏像素风，抖动渐变，配色精美 |
| 扁平插画 | 生成一幅扁平矢量插画：【画面描述】。色块干净，线条利落，像 Behance 获奖插画 |
| 纹身设计 | 生成一张纹身手稿：【图案描述】。黑色墨线，白底，线条细密，可直接转印。规避：不要彩色、不要背景 |
| 游戏图标 | 生成一个游戏图标：【主体】居中，深色背景，发光质感，手游道具图标风 |
| Logo | 生成一个极简 Logo：【主体】，扁平矢量，线条干净，白底，品牌标识感。规避：不要文字、不要渐变 |
| 奇幻地图 | 生成一幅奇幻世界地图：【地形要素】。羊皮纸质感，手绘山脉河流城堡海怪，制图风 |
| 概念艺术 | 生成一幅概念艺术图：【场景描述】。数字精细绘制，细节锐利，像世界级概念设定稿 |
| 数字绘画 | 生成一幅数字绘画：【画面描述】。史诗氛围，色彩丰富，细节清晰，专业完成稿 |
| 3D渲染（加强版） | 生成一张风格化 3D CGI 角色渲染：【画面描述】。手办质感，次表面散射，影棚展示。规避：不要照片感 |
| 油画（加强版） | 生成一幅布面油画：【画面描述】。直接画法，颜料笔触厚重可见，亚麻布纹理。规避：不要照片感 |

合并说明：另一版 68 条全保留含老旧风格且未实测，本技能只取其中文模板与规避句形式，风格与尾巴以实测为准。

## 补充实测（2026-12-29）

| 风格 | 英文尾巴 | 中文模板 |
|---|---|---|
| 国风水墨 | traditional Chinese ink wash painting, shuimo, black ink brushstrokes, rice paper texture, elegant negative space | 生成一幅国风水墨画：【画面描述】。笔墨淋漓，宣纸质感，留白写意 |
| 蒸汽朋克 | steampunk aesthetic, brass gears and clockwork, Victorian machinery, warm sepia tones | 生成一幅蒸汽朋克图像：【画面描述】。黄铜齿轮与发条机械，维多利亚工业风，暖棕色调 |

汉服美女 24 风格展示图里游戏图标/奇幻地图两格以此二风格替代（人物主体更完整）；图标/地图风格本身仍在 24 种内。技能现共 26 种实测风格。
