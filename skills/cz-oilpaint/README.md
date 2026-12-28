# CZ-oilpaint

**把日常照片画成一幅有阳光的油画。** 上传照片，说一句「用 CZ-oilpaint」。默认每张照片得到一张 **1:1 方图**，保留原来的视角、表情和物件位置。

**v1.0.0** · Codex / WorkBuddy 桌面端 · 需要支持原图的图片编辑功能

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

## 随包画风参考

[午睡的猫](references/sleeping-cat.jpg) 和 [冰茶与樱桃](references/iced-tea.jpg) 均为 AI 生成的画风参考。如果要自己选一张偏好的画法，可以在发图时指明「按午睡的猫那张的笔触来画」或「按冰茶那张的光影来画」。
