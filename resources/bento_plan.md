# Bento Grid Section — Implementation Plan

## Goal
Add a bento grid to the portfolio project that matches the reference screenshot exactly in **box count (7) and arrangement**. This pass uses **black borders only** — no background fills, no colors, no shadows. Those can be layered in later once the structure is confirmed.

Assumption: this will live as its own new section (`#bento-section`), inserted between the Portfolio section and the About Me section in `index.html`, so it can be built/tested independently before deciding where it's actually used. Let me know if you want it placed somewhere else instead.

## Grid Anatomy (from the reference image)

The reference is a **4-column × 3-row** grid, 16px gaps, 24px outer radius. Mapping each box to its grid position:

| # | Label (reference) | Grid columns | Grid rows | Notes |
|---|---|---|---|---|
| 1 | Design Tokens | 1 – 2 | 1 – 2 | Large box, 2 cols wide × 2 rows tall |
| 2 | Themes | 3 | 1 | Small box |
| 3 | Responsive | 4 | 1 | Small box |
| 4 | Lightning Fast | 3 – 4 | 2 | Wide box, 2 cols × 1 row |
| 5 | 50+ Components | 1 | 3 | Small box |
| 6 | Full Docs | 2 | 3 | Small box |
| 7 | Ready to Start | 3 – 4 | 3 | Wide box, 2 cols × 1 row |

7 boxes total, matching the image.

## HTML Structure

```html
<section id="bento-section" class="content-section">
  <h2 class="section-heading">Bento Grid</h2>

  <div class="bento-grid">
    <div class="bento-box bento-box--large">Box 1</div>
    <div class="bento-box">Box 2</div>
    <div class="bento-box">Box 3</div>
    <div class="bento-box bento-box--wide">Box 4</div>
    <div class="bento-box">Box 5</div>
    <div class="bento-box">Box 6</div>
    <div class="bento-box bento-box--wide">Box 7</div>
  </div>
</section>
```

Using explicit modifier classes (`--large`, `--wide`) instead of `nth-child` spans keeps the markup order flexible if content gets reordered later, and makes each box's intent readable at a glance.

## CSS Plan (borders only, no fill)

```css
.bento-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: minmax(140px, auto);
  gap: 16px;
  border-radius: 24px;
}

.bento-box {
  grid-column: span 1;
  grid-row: span 1;
  border: 2px solid #000;
  border-radius: 16px; /* rounded-xl */
  padding: 24px;
  box-sizing: border-box;
  background: none;
  transition: transform 0.2s ease;
}

.bento-box:hover {
  transform: scale(1.02);
}

.bento-box--large {
  grid-column: span 2;
  grid-row: span 2;
}

.bento-box--wide {
  grid-column: span 2;
  grid-row: span 1;
}
```

- No `background`, no `box-shadow` for this pass — border + radius + hover scale only, per your instruction.
- `box-sizing: border-box` keeps the 2px border from throwing off the grid track sizing.
- Hover scale kept subtle (1.02) as specified; no shadow added on hover either, to stay consistent with "no styling beyond borders" for now.

## Responsive Behavior

At narrow widths the 4-column grid gets cramped fast (the large box alone needs 2 columns). Plan:

```css
@media (max-width: 760px) {
  .bento-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .bento-box--large,
  .bento-box--wide {
    grid-column: span 2;
  }

  .bento-box--large {
    grid-row: span 1; /* don't force extra height on mobile */
  }
}
```

This collapses to 2 columns, with the large/wide boxes going full-width and stacking naturally. Matches the responsive pattern already used elsewhere in `style2.css` (`@media (max-width: 760px)`).

## Implementation Steps

1. Add `#bento-section` markup to `index.html` (7 `.bento-box` divs as above).
2. Add `.bento-grid`, `.bento-box`, `.bento-box--large`, `.bento-box--wide` rules to `style2.css`, placed near the other section-specific styles (after `.portfolio-grid` block).
3. Add the mobile breakpoint rule inside the existing `@media (max-width: 760px)` block.
4. Fill placeholder box content with headings/text matching the reference labels (or your own copy).
5. Visually check the 2×2 large box and 2×1 wide boxes line up correctly against the 4-column track before moving on to any color/background pass.

## Not in scope for this pass
- Background colors / fills
- Box shadows
- Icons or illustration content inside boxes
- Dark box variant (the black "Lightning Fast" card in the reference)

Once you're happy with the border-only structure, we can layer color/backgrounds/icons back in.