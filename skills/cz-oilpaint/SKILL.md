---
name: cz-oilpaint
description: "Turn everyday photos into expressive oil paintings with luminous colors, soft light, and rich brushwork. Use when the user names CZ-oilpaint, asks to repaint a photo in this style, or sends more photos after choosing this style. Default to one square (1:1) painting per photo."
---

# CZ-oilpaint

Use the user's photo for the scene, lighting, and palette. Use the style reference to guide brushwork and the grouping of light and dark shapes. Paint each photo separately and keep the brushwork consistent across a set. Follow the user's instructions about what to preserve, what to change, and which aspect ratio to use.

## Inspect and frame the photo

If no source photo is available, ask the user to upload one. Inspect the photo and describe its most recognizable features in the editing instructions. Preserve the viewpoint, light direction, and the number, orientation, placement, and overlap of the subjects.

- **People** — Keep facial features, skin tones, poses, and expressions.
- **Pets** — Preserve ear shape, gaze, coat markings, tails, and differences in size and build.
- **Still life** — Keep shapes, materials, markings, and the order of objects from front to back. Copy legible text exactly. Never invent labels.
- **Framing** — Fill a square canvas by default. Crop empty space first. If a crop would cut into an important shape, extend the background in perspective on both sides of a portrait photo or above and below a landscape photo. Keep off-center compositions. Avoid stretching, white borders, and blurred padding.

## Choose a style reference

Inspect one image from `references/` and use it throughout the set. Choose it for the technique, even if the subject differs.

| Reference | What to study |
| --- | --- |
| [Sleeping Cat](references/sleeping-cat.jpg) | For pets, portraits, foliage, and soft fabrics, study how cream highlights fade into lavender gray, short strokes turn around forms, and patches of sunlight cluster. |
| [Iced Tea and Cherries](references/iced-tea.jpg) | For still life, food, architecture, and landscapes, study how light passes through the drink into the shadow, how highlights break along glass, and how broad planes of color balance small strokes. |

## Paint the scene

1. **Block in the light.** Group lit surfaces, shaded surfaces, and cast shadows into large shapes. Preserve the photo's time of day, light direction, and local colors. Compare the same surface in light and shade. Let ambient light and reflections from nearby objects guide the hue of each shadow. Open sky can lend a cool blue to a shadow, while light reflected from wood can warm it. Keep neutral shadows neutral when the photo calls for it. Use subtle shifts in color within the darks and reserve the deepest values for small areas of contact.
2. **Follow the forms.** Use opaque, matte oil paint with a little body. Sweep broad strokes across large planes. Where a surface turns, overlap short strokes of closely related warm and cool colors. Curve strokes with tufts of fur, follow fabric folds, break cup rims into short arcs, build ice from translucent facets, and sweep horizontally across water. Let adjoining colors form slightly ragged edges. Leave some broad areas quiet.
3. **Place the highlights.** Concentrate a few bright white strokes where light actually catches an eye, a glass rim, or the water. Merge distant shapes and soften their contrast. Avoid uniform brush textures, plastic sheen, black outlines, and heavy swirls of paint. Never import objects from the reference or add titles, signatures, watermarks, or frames.

## Edit the original

Use an image editor that accepts the source photo. In Codex, use the built-in image editor if available. In WorkBuddy, choose an image tool that accepts uploaded photos, such as ImageGen.

- **Multiple inputs** — Identify the user's photo as the only image to edit and the reference as a guide to technique. Put the photo first when possible. If the tool selects recent attachments, verify that the selection still includes the original after viewing the reference.
- **Single input or unavailable reference** — Supply the user's photo and describe the technique above in words.
- **No editor that accepts photos** — Explain the limitation and provide copyable editing instructions tailored to the photo. Tell the user to submit them with the original. Never present a text-only generation as an edit. Do not switch to a paid external service or upload the photo elsewhere on your own.

## Check and deliver

Compare the painting with the original. Check the subjects, their count and expressions, markings, and framing. Verify that shadow colors fit the light and surroundings in this photo. Look for any objects or color casts copied from the reference. Read the output's pixel dimensions to verify the requested aspect ratio. By default, width and height must match. If anything is off, retry once from the original with a targeted correction, recheck, and disclose any remaining differences. Save the painting separately, leave the original intact, and show or link the finished image.
