---
name: style-prompt-library
description: 用户要给人物、场景、图标或地图选择画风、写或改 GPT 生图提示词时使用。提供 26 种风格的中文填空和英文写法，输出可复制的提示词，不自动调用生图服务。
---

# 风格提示词库

## 从一句描述到第一次出图

1. 确定主体和用途。人物可写动作、表情、服装，场景可写时间、地点、光线。图标和 Logo 用简短名词，地图写地形分布。缺少关键主体时先询问。
2. 选下表一行，**中文、英文任选一种**。中文把唯一的 `【画面描述】` 换成具体内容，不要填入“生成一张……”等指令。英文把一处 `[主体]` 换成英文描述。表中已为原来的短尾巴补上插入位置，整句型直接替换，前后都不用再拼主体。
3. 交付一条填好的提示词。英文另附中文释义，分开放置。要求排除的元素可写进正文，例如“画面不含文字或水印”。人物特写可用浅景深，地图和图标则优先轮廓清晰。
4. 在支持图像生成的 GPT 对话中选择创建图片，粘贴填好的**单条**提示词并发送。检查主体、构图和风格标志。若水彩缺少晕染，保留主体，只加强纸纹和湿画法再试。记录实际发送的版本。

**水彩示例**（写法演示，未实测）

中文可直接用

> 生成一幅水彩画：晨光下，一艘红色小船停在芦苇旁，远处是薄雾。水彩在纹理纸上的晕染，色彩透明，留白自然

英文可直接用

> A red boat moored beside reeds in morning light, distant mist, watercolor, watercolor on textured paper, intricate details

## 26 种风格对照

前 8 行和随后 16 行来自 2026-12-28 的两批 GPT 试用记录，各风格一次，分别记录 8/8、16/16 出图。首批主体为玻璃中庭楼梯上的女秘书，低角度拍摄。出图数不代表风格命中率。原图和逐张输入未随附，英文沿用记录，中文为便于使用的改写，均无法在此独立复核效果。最后两行是补充写法，原标注日期为 2026-12-29，晚于本次核对日期，暂列待核。

| 风格 | 中文填空 | 英文填空 | 记录 |
|---|---|---|---|
| 生活照片·真人感 | 生成一张随意的生活照片：【画面描述】。像真实生活中随手拍的，自然不摆拍，光线真实，不要精修感。规避：不要塑料感皮肤、不要影棚感 | A casual real-life photograph of [主体]. It's a casual photo. Overall it's an actual real-life photograph, natural light, shallow depth of field | 首批 |
| 专业照片 | 生成一张专业写真：【画面描述】。锐利对焦，背景自然景深虚化，专业布光，像全画幅相机 75mm 镜头拍摄 | [主体], sharp focus, depth of field, HDR, professional lighting, taken with Canon EOS R5, 75mm lens | 首批 |
| 电影感 | 生成一张电影剧照：【画面描述】。电影式戏剧光影，胶片颗粒与电影调色，宽银幕构图，有叙事感。规避：不要平淡光线、不要随手拍感 | [主体], cinematic shot, dynamic lighting, 75mm, Technicolor, Panavision, film still, cinematic color grading, depth of field | 首批 |
| 赛博朋克 | 生成一幅赛博朋克图像：【画面描述】。发光霓虹招牌，雨后湿地面反射，未来都市氛围，合成波霓虹色。规避：不要白天日光、不要暗淡色彩 | [主体], cyberpunk aesthetic, glowing neon signage, wet rain-slicked reflections, futuristic metropolis, synthwave color palette | 首批 |
| 绘画动漫 | 生成一幅绘画风动漫插画：【画面描述】。细腻绘画笔触，通透光影，色彩明亮柔和，构图精致 | [主体], painterly anime style, exquisite lighting and composition, detailed digital painting | 首批 |
| 奇幻肖像 | 生成一幅奇幻角色插画：【画面描述】。数字绘画，锐利对焦，细节丰富 | [主体], fantasy character art, digital painting, sharp focus, illustration, very detailed | 首批 |
| 3D渲染 | 生成一张 3D 渲染图：【画面描述】。Octane 渲染质感，虚幻引擎 5 风格，光线追踪，全局光照，次表面散射，影棚展示 | [主体], 3d octane render, Unreal Engine 5, ray tracing, global illumination, subsurface scattering, studio showcase | 首批，偏照片 |
| 油画写实 | 生成一幅写实油画：【画面描述】。照片级写实效果，细节精细丰富 | [主体], photorealistic oil painting, fine details, very detailed | 首批，偏照片 |
| 二次元美女 | 生成一幅精致二次元插画：【画面描述】。线稿干净，上色通透，人物绝美。规避：不要写实照片感、不要变形 | [主体], anime art, 4k, best quality | 第二批 |
| 动漫剧照 | 生成一张动漫剧照：【画面描述】。像热门动画的修复版剧照，画质极高，制作精良 | Anime screencap, [主体]. It's an anime screencap from a popular anime, remastered, extremely high quality, high production value | 第二批 |
| 柔和动漫 | 生成一幅柔光动漫插画：【画面描述】。柔和光线，细腻清新，像言叶之庭的画面质感 | [主体], anime masterpiece with soft lighting, gentle intricate style, pixiv, garden of words style art | 第二批 |
| 吉卜力 | 生成一幅吉卜力风格动画剧照：【画面描述】。手绘背景，温暖治愈，宫崎骏式田园与天空 | Studio Ghibli style artwork of [主体], film still, inspired by Hayao Miyazaki, film still from Spirited Away | 第二批 |
| 水彩 | 生成一幅水彩画：【画面描述】。水彩在纹理纸上的晕染，色彩透明，留白自然 | [主体], watercolor, watercolor on textured paper, intricate details | 第二批 |
| 铅笔素描 | 生成一幅铅笔素描：【画面描述】。石墨排线，明暗细腻，速写本纸纹质感。规避：不要彩色 | [主体], pencil sketch, graphite drawing, detailed shading, sketchbook paper texture | 第二批 |
| 浮世绘 | 生成一幅浮世绘木刻版画：【画面描述】。平涂色块，线条优雅，葛饰北斋式构图与海浪云纹 | [主体], traditional Japanese ukiyo-e woodblock print, flat color, elegant linework, Hokusai style | 第二批 |
| 黏土动画 | 生成一张黏土定格动画画面：【画面描述】。手工黏土质感，微缩场景，柔和影棚光 | [主体], clay animation style, stop motion claymation, handmade clay texture, miniature set | 第二批 |
| 像素艺术 | 生成一幅 16-bit 像素画：【画面描述】。冒险游戏像素风，抖动渐变，配色精美 | [主体], best pixel art, 16-bit pixel art, adventure game pixel art, masterful dithering | 第二批 |
| 扁平插画 | 生成一幅扁平矢量插画：【画面描述】。色块干净，线条利落，像 Behance 获奖插画 | [主体], flat, 2D, vector art, made with adobe illustrator, behance competition winner, crisp lines | 第二批 |
| 纹身设计 | 生成一张纹身手稿：【画面描述】。黑色墨线，白底，线条细密，供构图参考。规避：不要彩色、不要背景图案 | [主体], tattoo design, black ink linework, tattoo flash sheet on white background | 第二批 |
| 游戏图标 | 生成一个游戏图标：【画面描述】居中，深色背景，发光质感，手游道具图标风 | [主体], game art icon, centered on dark background, vibrant, mobile game asset | 第二批 |
| Logo | 生成一个极简 Logo：【画面描述】，扁平矢量，线条干净，白底，品牌标识感。规避：不要文字、不要渐变 | minimalist [主体] logo, flat style logo, vector, clean lines, white background | 第二批 |
| 奇幻地图 | 生成一幅奇幻世界地图：【画面描述】。羊皮纸质感，手绘山脉河流城堡海怪，制图风 | [主体], fantasy world map, fantasy cartography, parchment, detailed illustrated map | 第二批 |
| 概念艺术 | 生成一幅概念艺术图：【画面描述】。数字精细绘制，细节锐利，像世界级概念设定稿 | [主体], concept art, digital art, illustration, fine details, sharp, high resolution | 第二批 |
| 数字绘画 | 生成一幅数字绘画：【画面描述】。史诗氛围，色彩丰富，细节清晰，专业完成稿 | [主体], breathtaking digital art, trending on artstation, high resolution, best quality | 第二批 |
| 国风水墨 | 生成一幅国风水墨画：【画面描述】。笔墨淋漓，宣纸质感，留白写意 | [主体], traditional Chinese ink wash painting, shuimo, black ink brushstrokes, rice paper texture, elegant negative space | 待核 |
| 蒸汽朋克 | 生成一幅蒸汽朋克图像：【画面描述】。黄铜齿轮与发条机械，维多利亚工业风，暖棕色调 | [主体], steampunk aesthetic, brass gears and clockwork, Victorian machinery, warm sepia tones | 待核 |

### 按效果选词

- 原试用记录里，生活照片偏自然，专业照片偏锐利，电影感的暖色调变化较轻。想突出人物，可写侧身回望、低角度仰拍、背景虚化与轮廓光。动作或状态有变化时把原因写清楚，例如“刚从雨里进门，发梢还在滴水”。
- 想连环境一起改变，可试赛博朋克。绘画动漫和奇幻肖像在首批记录中效果接近，选一条即可。第二批像素艺术偏精细插画，若需固定像素尺寸，须另行检查成图。
- 生活照片英文版沿用记录中的重复强调句，只需填一次主体。偏好短句可直接用中文版本。

## 两个可选替换版本（未实测，不另计风格）

首批 3D 和油画的媒介感偏弱。若想突出材质，用下面对应版本替换整行中的一种写法。

- **3D渲染** 中文用 `生成一张风格化 3D CGI 角色渲染图：【画面描述】。手办质感，次表面散射，影棚展示，避免照片感。`
  英文用 `[主体], stylized 3D CGI character render, figurine-like, octane render, subsurface scattering, studio showcase, not a photograph`
- **油画写实** 中文用 `生成一幅布面油画：【画面描述】。直接画法，颜料笔触厚重可见，亚麻布纹理，避免照片感。`
  英文用 `[主体], oil painting on canvas, visible expressive brushstrokes, alla prima, painterly texture, not a photograph`

镜头、软件、作品名和获奖字样仅作视觉提示。生成图不证明使用了相应器材、软件或获得过奖项，也不保证输出可编辑矢量文件。纹身稿需由专业人士复核。

## 出处与许可

- 随附[原版中英对照](references/perchance-original-prompt-library-zh.txt)按原样保留。按文件自述，来自 [Perchance 文生图页面](https://perchance.org/text-to-image) 和依赖 [t2i-framework-plugin-v2](https://perchance.org/t2i-framework-plugin-v2)、[t2i-styles](https://perchance.org/t2i-styles)，中文由 AI 翻译。第一部分 7 个页面选项含“无风格”，第二部分 61 条，共 68 条记录，存在重叠。上表是精选与补充改写，无逐字对应关系。中文填空形式据旧版说明亦参考 GPTfree 改写，未附可核验链接。
- 查原文可按中英文标题搜索，取对应 prompt 字段。方括号表达式属于原站模板，不能直接在 GPT 中执行。部分原文拼接了其他预设，例如“吉卜力风格”末尾混入搪瓷招牌，应截去无关段落。原站 negative 字段也无需整段复制。
- **许可未核实**。随附材料未给出上述预设、翻译或改写的明确再分发许可。公开可读不等于授权转载。再分发或商用前请核对来源条款，必要时取得许可。
