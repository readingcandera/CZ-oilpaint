# CZ-oilpaint

**把日常照片画成一幅有阳光的油画。** 上传照片，说一句「用 CZ-oilpaint」。默认每张照片得到一张 **1:1 方图**，保留原来的视角、表情和物件位置。

**[下载 CZ-oilpaint v1.0.0 安装包](https://github.com/readingcandera/CZ-oilpaint/releases/download/v1.0.0/cz-oilpaint-v1.0.0.zip)**　·　[版本说明](https://github.com/readingcandera/CZ-oilpaint/releases/tag/v1.0.0)　·　[查看技能指令](./skills/cz-oilpaint/SKILL.md)

Codex 和 WorkBuddy 桌面端共用这一个包。请下载上方的安装包。GitHub 的「Code → Download ZIP」会打包整个仓库，不能直接当成单个技能上传。

| 午睡的猫 | 冰茶与樱桃 |
| :---: | :---: |
| ![暖白日光下，橘白猫蜷在蓝椅子上](./skills/cz-oilpaint/references/sleeping-cat.jpg) | ![玻璃杯折射出金色的光，樱桃落在蓝白条纹布上](./skills/cz-oilpaint/references/iced-tea.jpg) |
| 弧形短笔画出绒毛，蓝紫色树影落在墙上。 | 几笔亮白勾出杯沿，蓝色投影衬出茶的暖色。 |

两张图均由 AI 从文字生成，供技能参考画法。实际画面取自你上传的照片。

## 安装

### Codex

1. 解压 `cz-oilpaint-v1.0.0.zip`，找到直接包含 `SKILL.md` 的 `cz-oilpaint` 文件夹。
2. 把整个文件夹放到下表对应的位置。缺少父目录时可以新建。若已有同名技能，先备份旧版，只保留一份启用的同名技能。

| 系统 | 放好后应能找到这个文件 |
| --- | --- |
| macOS / Linux | `~/.agents/skills/cz-oilpaint/SKILL.md` |
| Windows | `%USERPROFILE%\.agents\skills\cz-oilpaint\SKILL.md` |

3. 开一个新对话，上传照片，输入 `用 $cz-oilpaint 把这张图画成方形油画`。若技能未出现，检查是否多套了一层文件夹，再重启 Codex。

也可以把 ZIP 交给有本地文件权限的 Codex，告诉它「检查这个压缩包里的文件，帮我把 cz-oilpaint 安装到我的个人技能目录。若已存在同名技能，先告诉我，不要覆盖。」

[Codex 本地技能目录与调用方式](https://developers.openai.com/codex/skills/)

### WorkBuddy 桌面端

1. 保留 ZIP 压缩包。打开「专家·技能·连接器」里的「技能」页。
2. 点「添加技能」→「上传技能」，选择 `cz-oilpaint-v1.0.0.zip`，在「已安装」中确认能找到 `cz-oilpaint`。
3. 新建任务，在输入框选择此技能，附上照片，发送「用 CZ-oilpaint」。

[WorkBuddy 官方上传说明](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) · [在任务中选择技能](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Task-Bar)

## 试一试

- **宠物**　用 CZ-oilpaint，保留它歪头的表情和耳朵上的小黑点。
- **静物**　用 CZ-oilpaint，画出阳光穿过杯子的颜色，杯底要完整。
- **一组照片**　用 CZ-oilpaint，每张单独画一张方图，整组光影和笔触保持一致。

## 有提示词却没出图？

请确认当前对话能把你上传的照片交给图片编辑或图生图工具。技能包提供画法和示范图，出图由你使用的平台完成。若当前工具只能处理文字，技能会提供针对照片的提示词。把提示词和原图一起交给支持图片编辑的工具即可。不同模型的细节表现可能不同。

## 使用说明

欢迎下载、安装并使用本技能处理有权使用的照片。技能包不含脚本、账号、密钥或模型权重。处理照片时请留意所选平台的图片处理方式及用量提示。

<details>
<summary>查看两张画风样图的生成提示词</summary>

使用内置 image_gen 分别生成，两张图均无输入图片。

### 午睡的猫

Generate an original square painting to be a STYLE SWATCH in an oil illustration skill. Edge-to-edge, no text. A simple luminous plein-air oil painting looking slightly down into a sunlit enclosed courtyard in early summer: a small ginger-and-cream cat asleep in a softly curved crescent on the seat of a rich French cornflower blue slatted wooden chair. Cat is a real cat with pale pink nose tucked into its white folded paws, eyes closed, an orange tail with just two darker rusty stripes wrapped around. The seat and cat fill the middle of the picture. Bold, hand-painted contour of the chair back near the top left, with space between its three slats. A limewashed white wall with a patch of blue shade meets pale warm stone ground, one reserved olive branch with dull blue-green leaves enters the upper right edge and casts a few softly broken dappled leaf shadows. A long angled blue shadow from the chair continues across the lower right. Only this intimate moment, no view beyond. 
Make it a very fresh, quiet modern post-impressionist oil study with slightly naïve simplified shapes, not polished, and lots of daylight. Big flat shapes of ivory and warm butter-white next to lavender and saturated azure-blue colored shadows. A light key overall; no black outlines. Opaque matte oil paint, laid by hand, built from distinct, economical, short, chunky, square-ended flat bristle strokes of neighboring hues sitting in overlapping patches. Vary scale and amount of paint. Strokes gently curve along the body of the cat with a few lighter adjacent scumbles suggesting fur, broader planar strokes along the chair with glimpses of turquoise underpaint and blush accents, bare quiet buttery planes on the wall. Lost and found edges. Visible bristle tracks where the loaded brush lifts. Painterly warmth and restraint, a little physical paint but no thick knife peaks, no automatic swirls, no uniform texture, no smooth gradients, no photographic or digital rendering. No text, signature, graphic, split panel, mockup or border. 1:1.

### 冰茶与樱桃

Create a brand new 1:1 square original oil painting for a sunny hand-painted illustration style reference. No lettering anywhere. A joyful, spare still life painted from life, from a slightly elevated angle, with the calm of a summer afternoon. A single plump, gently faceted clear tumbler half filled with translucent apricot iced tea and a thin round cross-section of a lemon inside, pale catching rim, set slightly right of center on a warm white painted outdoor table. Beside it, two red cherries connected by arching stems rest on a folded white and sky-blue broad striped cotton napkin in the lower left. A tiny glint of one cherry in the glass. No straw. Edges of table extend out of frame. The top third is just a cool bright blue plaster wall, no scenery. Sun from upper left creates a broad, clearly shaped cornflower-blue diagonal cast shadow to the lower right, with a tiny molten peach caustic in its middle. Strong graphic silhouette, natural asymmetry. Subtle speck of rose in the warm white. Color areas of powder blue, rich azure, butter white, gold and sparing saturated vermilion. 
Hand-painted contemporary plein air oil sketch. Big uncomplicated interlocking planes, a little flattened and naïve in perspective, with clusters of short opaque blocky, loose, gently broken strokes in neighboring colors to turn forms. Strokes change direction with surface: on the sides of the glass, curved around the ellipse and cherries, along the folded fabric. Broad calm brush sweeps on the plaster wall and cream table, small broken flecks of thick white carefully placed right where light strikes ice and glass. The overall paint is matte and tactile with the lift and drag of a flat brush. Paint transparency as a few mosaic-like facets of color. Irregular simplified edges formed by adjoining colors, no ink outlines. Make it full of light and air. Keep it sparse. No generic impasto swirls or repetitive texture overlays, glossy render, photorealism, photofilter, smooth blends, text, logos, border, signature, illustration of a painting, or extra objects. Single full-bleed square painting.

</details>
