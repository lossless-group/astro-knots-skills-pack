# Sample Themes (from Rex)

Twenty-seven dark palettes to start a site's theme from, each written as a
`theme.css`-style file in this skill's two-tier format. Open
[`preview.html`](preview.html) in a browser to see them all as cards.

## Source and credit

The palettes were sampled from the built-in themes of the terminal app
**Rex**, from screenshots of its theme picker taken on 2026-11-21. The theme
names are Rex's, kept so each file can be traced back to the theme it came
from. The screenshots are not in this repo.

Values were read from the pixels with Pillow, not picked by eye: each value is
the average of a small patch at the center of the element (card background,
"Aa" glyph, prompt chip, chip text, cursor block, the underscore on the
cursor, and each of the eight swatches). Glyph colors are the average of the
pixels furthest from their background, which skips anti-aliased edges.

Rex's picker draws each theme as a card:

- the **card background**, which becomes the page background;
- the **foreground** ("Aa"), which becomes body text;
- a **prompt chip** ("~/") with its own background and text, which becomes a badge;
- a **cursor block** ("_"), which becomes the accent, with the underscore as the
  text color on top of it;
- **eight swatches**, the ANSI palette in order: black, red, green, yellow,
  blue, magenta, cyan, white.

***

## How each file is laid out

Each `<theme>.css` follows `../two-tier-tokens.md` and `../file-organization.md`.

**Tier 1** (named, private) sits on `:root`, prefixed with the theme's slug so
several samples can be loaded side by side:

```css
--color__abyssal-trench-base        /* card background */
--color__abyssal-trench-ink         /* foreground */
--color__abyssal-trench-chip        /* prompt chip background */
--color__abyssal-trench-chip-ink    /* prompt chip text */
--color__abyssal-trench-cursor      /* cursor block */
--color__abyssal-trench-cursor-ink  /* underscore on the cursor */
--color__abyssal-trench-ansi-black ... -ansi-white
```

**Tier 2** (semantic, public) sits on `.theme-<slug>` and
`.theme-<slug>[data-mode="dark"]`:

| Semantic token | Maps to | Sampled or derived |
|---|---|---|
| `--color-background` | base | sampled |
| `--color-text` | ink | sampled |
| `--color-accent`, `--color-primary` | cursor | sampled |
| `--color-accent-contrast` | cursor-ink | sampled |
| `--color-badge`, `--color-badge-text` | chip, chip-ink | sampled |
| `--color-selection`, `--color-selection-text` | accent, accent-contrast | sampled |
| `--color-danger` / `success` / `warning` / `info` | ansi red / green / yellow / blue | sampled |
| `--color-surface` | ink 6% into base | derived (`color-mix`) |
| `--color-text-muted` | ink 62% into base | derived (`color-mix`) |
| `--color-border` | ink 16% into base | derived (`color-mix`) |

The selection follows Rex: a solid accent bar with the accent-contrast text
on it. Rex's own dialogs also show muted text as a dimmed foreground and rules
as a faint line a little lighter than the background, which is what the
three derived tokens produce. The ANSI magenta, cyan, black and white stay in
tier 1 for code blocks, charts and gradients.

***

## Using one

1. Copy the theme's file into the site's `src/styles/` and import it from
   `theme.css`, or paste its two blocks into `theme.css`.
2. Put the class on the root element next to the mode:
   `<html class="theme-abyssal-trench" data-mode="dark">`.
3. Rename the tier 1 tokens to the site's own names once the palette settles
   (`--color__abyssal-trench-cursor` might become `--color__teal-trench`), and
   re-point tier 2. Components never change.
4. Add the light and vibrant modes the three-mode contract requires (below).

Treat a sample as a starting palette, not a finished theme. Check contrast
for the site's real type sizes before shipping.

***

## Light and vibrant modes

Rex ships every one of these as a dark theme, so each file defines only dark
mode. The three-mode contract still applies to any site built from one.

**Vibrant** is dark-based, so it comes almost for free: keep the background
(or push it darker), make surfaces glassy with `color-mix(... transparent)`,
make the border the accent, raise the glow tokens, and build the four-stop
headline gradient from the ANSI green, cyan, blue and magenta.
[`abyssal-trench.css`](abyssal-trench.css) carries this as the one worked
example; it is the only derived mode in the set.

**Light** means inverting roles, not colors. Use the ANSI white or the chip
text as a starting background, the base as text, and darken the accent and
the four status colors (for example `color-mix(in oklab, <color> 70%, black)`)
until each clears 4.5:1 on the light background. No light mode is written
here: deriving 27 of them would be inventing palettes Rex never made.

***

## The themes

`*` marks a theme with an estimated value. Contrast is WCAG 2 contrast:
text on background, and accent-contrast on accent.

| Theme | File | Background | Text | Accent | Text contrast | Accent contrast |
|---|---|---|---|---|---|---|
| Merino Dark (default) | [`merino-dark.css`](merino-dark.css) | `#0e1117` | `#e6ebf1` | `#417ef7` | 15.8:1 | 3.5:1 |
| Abyssal Trench | [`abyssal-trench.css`](abyssal-trench.css) | `#07101b` | `#bacbd7` | `#57e7c1` | 11.5:1 | 12.4:1 |
| Basalt Shore | [`basalt-shore.css`](basalt-shore.css) | `#15181a` | `#c9d2d2` | `#87d9c5` | 11.6:1 | 10.8:1 |
| Cathode Amber | [`cathode-amber.css`](cathode-amber.css) | `#141009` | `#edc786` | `#ffb427` | 11.8:1 | 10.7:1 |
| Charcoal Atelier | [`charcoal-atelier.css`](charcoal-atelier.css) | `#161616` | `#d4d1cc` | `#d65f3b` | 11.9:1 | 4.8:1 |
| Cinder Peak | [`cinder-peak.css`](cinder-peak.css) | `#151111` | `#dacbc5` | `#ff6038` | 11.9:1 | 6.3:1 |
| Cobalt Foundry | [`cobalt-foundry.css`](cobalt-foundry.css) | `#11151c` | `#c3ccd9` | `#60a5ff` | 11.3:1 | 7.3:1 |
| Ember Hollow | [`ember-hollow.css`](ember-hollow.css) | `#161210` | `#ddcfc3` | `#ed9353` | 12.2:1 | 7.9:1 |
| Heliotrope Haze | [`heliotrope-haze.css`](heliotrope-haze.css) | `#14111f` | `#d9d1ec` | `#ff6fe1` | 12.6:1 | 7.7:1 |
| Ink Meridian | [`ink-meridian.css`](ink-meridian.css) | `#111622` | `#cdd5e8` | `#88a7f1` | 12.3:1 | 7.6:1 |
| Juniper Smoke * | [`juniper-smoke.css`](juniper-smoke.css) | `#191c19` | `#cdd4cd` | `#adc7ad` | 11.4:1 | 9.6:1 |
| Midnight Tundra | [`midnight-tundra.css`](midnight-tundra.css) | `#0f141b` | `#cad3dc` | `#96b7d7` | 12.2:1 | 8.8:1 |
| Misty Forest | [`misty-forest.css`](misty-forest.css) | `#141a16` | `#c6d1c5` | `#a2c2a0` | 11.2:1 | 9.0:1 |
| Moss Cathedral | [`moss-cathedral.css`](moss-cathedral.css) | `#101710` | `#c8d4c2` | `#99d58f` | 11.9:1 | 10.6:1 |
| Neon Arcade | [`neon-arcade.css`](neon-arcade.css) | `#0d0d15` | `#d8dbee` | `#ff27e1` | 14.1:1 | 6.1:1 |
| Nocturne Rose | [`nocturne-rose.css`](nocturne-rose.css) | `#181216` | `#deccd5` | `#ee79a3` | 12.1:1 | 6.9:1 |
| Oxblood Library | [`oxblood-library.css`](oxblood-library.css) | `#181012` | `#dccbc1` | `#d26457` | 11.9:1 | 5.1:1 |
| Petrol Lagoon | [`petrol-lagoon.css`](petrol-lagoon.css) | `#0e1719` | `#c4d7d7` | `#3bd3c3` | 12.2:1 | 9.9:1 |
| Phosphor Archive | [`phosphor-archive.css`](phosphor-archive.css) | `#0b120c` | `#b2e3aa` | `#73f255` | 13.1:1 | 13.2:1 |
| Polar Aurora | [`polar-aurora.css`](polar-aurora.css) | `#0c1016` | `#d0d8e0` | `#7ef4b6` | 13.2:1 | 14.1:1 |
| Roasted Umber | [`roasted-umber.css`](roasted-umber.css) | `#15110e` | `#d6c8b8` | `#c38b4d` | 11.5:1 | 6.4:1 |
| Saffron Nightfall | [`saffron-nightfall.css`](saffron-nightfall.css) | `#13131f` | `#d7d3c8` | `#ffc130` | 12.3:1 | 11.3:1 |
| Silver Point Dark | [`silver-point-dark.css`](silver-point-dark.css) | `#131313` | `#b3b3b3` | `#f4f4f4` | 8.9:1 | 15.8:1 |
| Sonoran Dusk | [`sonoran-dusk.css`](sonoran-dusk.css) | `#161412` | `#dbd0bf` | `#e2a962` | 12.1:1 | 8.8:1 |
| Static Noir | [`static-noir.css`](static-noir.css) | `#0b0b0a` | `#ebebeb` | `#ff1913` | 16.5:1 | 5.1:1 |
| Velvet Dusk | [`velvet-dusk.css`](velvet-dusk.css) | `#161121` | `#d3cae4` | `#c4a1ef` | 11.7:1 | 8.5:1 |
| Whitby Bay | [`whitby-bay.css`](whitby-bay.css) | `#282a37` | `#f6f6ee` | `#f7f7ef` | 13.1:1 | 13.2:1 |

***

## Themes that don't fit the model cleanly

- **Silver Point Dark** is monochrome. Its swatches alternate two greys, so
  its four status colors can't be told apart; take real status colors from
  another sample.
- **Phosphor Archive**'s "red" swatch is a tan (`#ca9b62`), so its danger
  color reads as a warning.
- **Cathode Amber** and **Saffron Nightfall** use the same color for the
  cursor and the yellow swatch, so warning equals accent.
- **Merino Dark** (Rex's default) has a light prompt chip, so its badge is
  light on a dark page.
- **Juniper Smoke** is cut off at the edge of the screenshot. Its white
  swatch was sampled from the sliver still visible and is marked estimated in
  its file. Every other value in every theme was sampled in full.
