# Glassmorphism Stylesheet Plan — style2.css

Reference: Prism Finance dashboard (glassmorphism panels floating over a
purple/blue/pink gradient background).

## 1. Color System (`:root`)

Define all colors as CSS variables so every section pulls from one source.

```css
:root {
  /* glass surface */
  --glass-bg: rgba(255, 255, 255, 0.15);
  --glass-border: rgba(255, 255, 255, 0.2);

  /* brand / gradient colors, sampled from reference */
  --color-blue: #0080FF;
  --color-purple: #8B00FF;
  --color-pink: #FF1493;
  --color-teal: #20B2AA;

  /* derived */
  --bg-gradient: linear-gradient(135deg, var(--color-blue), var(--color-purple) 50%, var(--color-pink));
  --text-primary: #FFFFFF;
  --text-secondary: rgba(255, 255, 255, 0.7);
  --accent-positive: var(--color-teal); /* used like the green "+1.54%" stat, swapped for teal to stay on-palette */

  --blur-amount: 15px;
  --radius-md: 16px;
  --radius-lg: 24px;
}
```

## 2. Background

- `body` gets `background: var(--bg-gradient)`, `background-attachment: fixed`,
  full viewport height, so glass panels have something to refract.
- Add a subtle radial-gradient pink glow in one corner (bottom-right, like the
  reference) for depth — purely decorative, layered with `background-image`.

## 3. Core Glass Surface Class

A reusable `.glass-panel` utility, applied to header, hero content, portfolio
grid items, about-me content, and contact/footer content:

```css
.glass-panel {
  background: var(--glass-bg);
  backdrop-filter: blur(var(--blur-amount));
  -webkit-backdrop-filter: blur(var(--blur-amount));
  border: 1px solid var(--glass-border);
  border-radius: var(--radius-md);
}
```

## 4. Section-by-Section Mapping (to existing HTML)

| HTML element              | Treatment                                                                 |
|----------------------------|---------------------------------------------------------------------------|
| `#site-header`             | `.glass-panel`, sticky/fixed top, flex row (logo left, nav right)        |
| `.nav-link`                | White text, hover → `--color-teal` underline/glow                        |
| `.hero`                    | Two-column flex (image + content), no glass (sits on raw gradient)       |
| `.hero-cta-button`         | `.glass-panel` styling + hover lift, like "Send Money" button in ref     |
| `#portfolio-section .portfolio-grid` | CSS grid of `.glass-panel` cards (like Bitcoin/ETH/Solana rows) |
| `#aboutme-section .aboutme-content` | Single large `.glass-panel` block                                |
| `footer.site-footer`       | `.glass-panel`, full-width, contact content inside                        |
| `.section-heading`         | White, bold, with `--color-teal` accent underline                         |

## 5. Interactive States

- Buttons/cards: `transition: transform 0.2s, background 0.2s`
- Hover: `transform: translateY(-2px)`, `background: rgba(255,255,255,0.22)`
- Focus-visible: `outline: 2px solid var(--color-teal)` for accessibility

## 6. Typography

- System font stack for performance (`-apple-system, Segoe UI, Roboto, sans-serif`)
- Headings bold/white; secondary text uses `--text-secondary`
- Positive stats (if added later, e.g. percentages) use `--accent-positive`

## 7. Responsiveness

- `.portfolio-grid`: `grid-template-columns: repeat(auto-fit, minmax(260px, 1fr))`
- Header nav collapses to stacked/hamburger under 600px (out of scope for v1
  unless requested — flag as a follow-up)

## 8. Build Order

1. `:root` variables + body background
2. `.glass-panel` base utility + blur/border
3. Header + nav styling
4. Hero section layout
5. Portfolio grid cards
6. About Me block
7. Footer/contact block
8. Hover/focus states + responsive tweaks
