# App Cover Templates

Two SVG templates are included:

- `app-cover-dark.svg`
- `app-cover-light.svg`

## Customize

- Edit the title and tagline inside the `<text>` elements.
- Keep important content within the dashed safe area.
- Dimensions: 2400×1350 (16:9). Change `width`, `height`, and `viewBox` together if needed.

## Export to PNG

Using Inkscape (recommended):

```bash
inkscape /workspace/assets/covers/app-cover-dark.svg \
  --export-type=png \
  --export-filename=/workspace/assets/covers/app-cover-dark.png \
  -w 2400 -h 1350
```

Using rsvg-convert:

```bash
rsvg-convert -w 2400 -h 1350 \
  /workspace/assets/covers/app-cover-light.svg \
  -o /workspace/assets/covers/app-cover-light.png
```

## Tips

- Try different accent colors by changing the `radialGradient` stop colors.
- Adjust blur strength via `stdDeviation` in the `softBlur` filter.
- Reduce or increase the film grain by tweaking the `feComponentTransfer` table values in the `noise` filter.