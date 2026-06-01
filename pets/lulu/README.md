# Lulu Codex Pet

This folder stores the reusable Codex pet package for **噜噜** (`lulu`).

## Install

From this repository root on Windows:

```powershell
powershell -ExecutionPolicy Bypass -File .\pets\lulu\install-lulu.ps1
```

Then restart Codex Desktop and select `lulu` / `噜噜` in the pet picker.

Manual install is also simple:

```text
%USERPROFILE%\.codex\pets\lulu\
  pet.json
  spritesheet.webp
```

Copy the two files from `pets/lulu/package/` into that folder.

## Files

| Path | Purpose |
| --- | --- |
| `package/pet.json` | Codex custom pet manifest |
| `package/spritesheet.webp` | Final 8x9 animated pet atlas |
| `qa/contact-sheet.png` | Visual QA contact sheet for all states |
| `qa/previews/*.gif` | Per-state animation previews |
| `qa/review.json` | Frame extraction QA output |
| `qa/validation.json` | Atlas validation output |
| `source-references/lulu-1.jpg` | Original standing reference |
| `source-references/lulu-2.jpg` | Original excited/jumping reference |
| `source-references/canonical-base.png` | Canonical generated base image |

## Pet Contract

- Atlas size: `1536x1872`
- Grid: `8` columns x `9` rows
- Cell size: `192x208`
- Format: `WebP`
- Mode: `RGBA`
- Background: transparent
- Unused cells: fully transparent

Rows:

| Row | State | Frames | Purpose |
| --- | --- | ---: | --- |
| 0 | `idle` | 6 | Calm breathing and blink |
| 1 | `running-right` | 8 | Rightward drag movement |
| 2 | `running-left` | 8 | Leftward drag movement, mirrored from right |
| 3 | `waving` | 4 | Greeting gesture |
| 4 | `jumping` | 5 | Playful jump |
| 5 | `failed` | 8 | Sad/error reaction |
| 6 | `waiting` | 6 | Waiting for input |
| 7 | `running` | 6 | Active task processing |
| 8 | `review` | 6 | Review/completion state |

## Making Notes

噜噜 was created from two user-provided reference images:

- Standing identity reference: pale-yellow rounded toy body, orange muzzle, glossy blue-white eyes, orange shorts, small orange fruit cap with green stem.
- Excited pose reference: raised arms, joyful open mouth, playful jump energy.

Generation style:

- `3d-toy`
- Soft rounded mascot
- Clean simple shapes
- Readable inside a `192x208` sprite cell
- Flat cyan chroma-key generation background before deterministic transparency extraction

The hatch-pet pipeline used:

1. Prepared a run with both reference images.
2. Generated a canonical base image.
3. Generated each animation row with `$imagegen`.
4. Derived `running-left` by framewise mirroring `running-right`.
5. Extracted frames into `192x208` cells.
6. Composed the final atlas.
7. Validated transparency, dimensions, used cells, and unused transparent cells.
8. Produced a contact sheet and GIF previews.
9. Installed `pet.json` and `spritesheet.webp` under `%USERPROFILE%\.codex\pets\lulu`.

Validation summary:

- `errors: []`
- `warnings: []`
- Transparent RGB residue pixels: `0`
- Final atlas: `1536x1872`, `RGBA`, `WEBP`
