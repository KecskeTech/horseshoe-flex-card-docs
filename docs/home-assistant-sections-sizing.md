# Home Assistant Sections Sizing Notes

## Observed card behavior

The `flex-horseshoe-card` SVG uses a square viewBox unless an aspect ratio is configured. Because the SVG scales to the card width, the card's natural height is roughly equal to its width.

The horseshoe visualization itself uses only the upper part of that square. In a 500px-wide card, the visible content ends at about 407px while the natural card remains about 496px tall. This produces the "background hangs down" appearance in a dashboard.

## Sections grid geometry

Home Assistant sections place cards on a 12-column grid with:

- default row height: `56px`
- default row gap: `8px`

For a card with fixed rows:

```text
height = rows * 56 + (rows - 1) * 8
```

Examples:

- `rows: 6` → `376px`
- `rows: 7` → `440px`

The frontend marks cards with numeric `rows` using the `fit-rows` class and applies a fixed calculated height.

## Failure modes

### `rows: 6`

Too short for the horseshoe content. The bottom of the SVG is clipped, cutting off the lower label.

### `rows: 7`

The grid cell is tall enough for the content, but the SVG's natural square height can still be larger than the cell. Without clipping at the grid cell boundary, the card background/SVG can overlap the next card in the section.

### `rows: auto`

The card takes its natural square height, leaving a large empty area of card background below the horseshoe.

### `ha-card { overflow: hidden; }` only

If `ha-card` keeps its natural height, its overflow clip boundary is below the grid cell. The card still extends into the next row.

### `ha-card { height: 100%; }` only

The card's `.container` has `height: 100%`. Constraining `ha-card` therefore constrains the container too, and the SVG scales down. The whole graphic becomes smaller and the bottom blank area remains.

### `ha-card { aspect-ratio: 1 / 0.825; }`

This shrinks the entire SVG uniformly instead of cropping only the empty background. The result is a smaller visualization, not a trimmed background.

## Recommended card configuration

```yaml
type: custom:flex-horseshoe-card
grid_options:
  columns: 12
  rows: 7
card_mod:
  style: |
    ha-card {
      height: 100% !important;
      overflow: hidden !important;
    }
    ha-card .container {
      height: auto !important;
    }
    ha-card svg {
      width: 100% !important;
      height: auto !important;
      display: block !important;
    }
```

This keeps the SVG at its full width-driven size while clipping the card's background and overflow at the `rows: 7` grid cell boundary.

## Notes

- This relies on `card_mod` targeting elements inside the flex-horseshoe card's shadow DOM.
- If your theme changes the sections grid row height or gap, update the `rows` value accordingly.
- The exact visible content height depends on the card's `layout` positions and configured labels.
