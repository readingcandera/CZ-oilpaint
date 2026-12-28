# CZ-oilpaint

**Turn everyday photos into expressive oil paintings with luminous colors, soft light, and rich brushwork.** A skill for Codex and WorkBuddy.

Attach a photo and ask for CZ-oilpaint. Each photo becomes a separate **1:1 painting** that preserves the original scene, expressions, and point of view.

**[Download the skill ZIP](https://github.com/readingcandera/CZ-oilpaint/releases/latest/download/cz-oilpaint.zip)** · [Release notes](https://github.com/readingcandera/CZ-oilpaint/releases/latest) · [Skill instructions](./skills/cz-oilpaint/SKILL.md)

| Sleeping Cat | Iced Tea and Cherries |
| :---: | :---: |
| ![An orange and white cat asleep in the sun on a blue chair](./skills/cz-oilpaint/references/sleeping-cat.jpg) | ![Sunlight shining through iced tea beside two cherries on striped linen](./skills/cz-oilpaint/references/iced-tea.jpg) |
| Short, curved strokes follow the fur. Soft violet shadows fall across the wall. | Broken highlights trace the glass. Warm amber light spills into the blue shadow. |

These two AI-generated studies show how the brushwork follows each form. The light and surroundings in your photo determine the color of the shadows.

Use the **skill ZIP** linked above for both apps. GitHub's **Code → Download ZIP** includes the entire repository and extra folders.

## Install

### Codex

1. Extract the ZIP. Find the `cz-oilpaint` folder that contains `SKILL.md` directly inside it.
2. Copy that whole folder to the location for your system. Create the parent folders if needed. If you already have a copy, back it up outside the skills directory before replacing it.
3. Start a new chat, attach a photo, and type `Use $cz-oilpaint`. If the skill doesn't appear, check the path below for an extra folder level and restart Codex.

| System | Path after installation |
| --- | --- |
| macOS or Linux | `~/.agents/skills/cz-oilpaint/SKILL.md` |
| Windows | `%USERPROFILE%\.agents\skills\cz-oilpaint\SKILL.md` |

[Codex skill documentation](https://developers.openai.com/codex/skills/)

### WorkBuddy Desktop

1. Keep the ZIP intact. Open **Skills**, then choose **Add Skill** and **Upload Skill**.
2. Select the ZIP and check that `cz-oilpaint` appears in your installed skills.
3. Start a task, select **CZ-oilpaint**, and attach a photo.

[WorkBuddy skill documentation](https://www.workbuddy.ai/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills)

## Using your photos

- **Portraits and pets** — Mention any detail you want to keep, such as a tilted head or a patch of dark fur around one eye.
- **Still life** — Point out a reflection, label, or edge that should stay in the frame.
- **Photo sets** — Upload several photos for separate paintings with consistent brushwork. The default format is a full-bleed square. You can request another aspect ratio.

Your app needs an image editor that accepts uploaded photos. If the editor is unavailable, the skill gives you editing instructions to use with your original photo. Results vary by model.

Use photos you have permission to edit. The package contains instructions, display settings, and two reference images. It includes no scripts, credentials, or model weights. Your app's image processing and usage policies apply.
