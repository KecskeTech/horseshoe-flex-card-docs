# Flex Horseshoe Card + Home Assistant Sections: Height & Background Findings

Notes on sizing `custom:flex-horseshoe-card` inside a Home Assistant **sections** view, especially when the bottom of the card background extends into the next card.

Tested with:

- Home Assistant `2026.12.3`
- Sections view (`type: grid` section)
- `custom:flex-horseshoe-card`
- `card_mod` installed

## Summary

`flex-horseshoe-card` renders a square SVG by default. The visible horseshoe content ends around **82% of the card width**, so the natural square card has empty space below the content.

In a sections view, a card with `grid_options.rows: N` gets a fixed height of:

```text
N * row_height + (N - 1) * row_gap
```

With the default grid values (`row_height: 56px`, `row_gap: 8px`):

| `rows` | Height |
|---|---|
| `6` | `376px` |
| `7` | `440px` |
| `auto` | natural card height (roughly the card width for the square SVG) |

For a ~500px wide card:

- `rows: 6` is too short and clips the bottom of the horseshoe content.
- `rows: 7` is tall enough for the content, but the SVG / card background can still overflow the grid cell and paint into the card below.
- `rows: auto` keeps the full square card, leaving ~90px of empty background below the content.

## Problem 1: Shrinking the card with `rows` clips the content

Setting `grid_options.rows: 6` clips the horseshoe card content, for example the bottom `LOAD` label.

## Problem 2: `rows: 7` lets the background overflow into the next card

The card is height-constrained by the sections grid (`440px`), but the flex-horseshoe SVG still has its square natural size. The overflow can paint over the card below.

Adding only this is **not** enough:

```yaml
card_mod:
  style: |
    ha-card {
      overflow: hidden;
    }
```

If `ha-card` still has its natural content height instead of the grid cell height, the clip boundary is still below the cell.

## Problem 3: Setting `height: 100%` alone shrinks the whole graphic

The flex-horseshoe card DOM is roughly:

```html
<ha-card>
  <div class="container">
    <svg viewBox="...">...</svg>
  </div>
</ha-card>
```

The card's `.container` uses `height: 100%`. If you set the `ha-card` height to the grid cell height, the container height becomes that constrained height, and the SVG is scaled down to fit it. The card then looks smaller and still has blank space below the horseshoe.

Trying `ha-card { aspect-ratio: 1 / 0.825; height: auto; }` has the same problem: it just shrinks the entire SVG uniformly; it does not crop only the empty background.

## Working fix

Keep `rows: 7` on the sections grid, constrain `ha-card` to the grid cell, reset `.container` to auto height, and force the SVG to keep its width-driven natural aspect ratio:

```yaml
type: custom:flex-horseshoe-card
# ... other flex-horseshoe-card config ...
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

Why this works:

- `ha-card { height: 100%; overflow: hidden; }` makes the card background fill the `rows: 7` grid cell and clips anything below that boundary.
- `.container { height: auto; }` stops the container from constraining the SVG to the shorter grid cell height.
- `svg { width: 100%; height: auto; display: block; }` preserves the full-size graphic and its natural aspect ratio.
- The bottom of the square SVG is clipped at the grid cell boundary, which removes only the empty bottom area while preventing overlap with the next card.

With the checked configuration, the card width was about `500px`; the visible content ended around `407px`, so clipping at the `rows: 7` height (`440px`) kept the content intact.

## Related frontend details

The sections grid uses these CSS variables (from the Home Assistant frontend):

```css
--ha-section-grid-row-height: 56px;
--ha-section-grid-row-gap: 8px;
```

A card's `grid_options.rows` is applied through a fixed height calculation and `fit-rows` class. `rows: auto` skips the fixed fit and lets the card determine its own height.

## Files

- [`docs/home-assistant-sections-sizing.md`](docs/home-assistant-sections-sizing.md) — detailed notes and reproduction context.
