# Component states: colors come as a set

For any part that has kinds or states: tabs, toggles, timeline blocks, chips, menu items.

## The bug this prevents

A timeline had a "flex" block with a see-through background, and a "current" state with a dark background and white
text. Each rule was fine. On a block that was both, the flex background won and the current text color won, so the
name was white on a pale page and vanished. It broke only for that pair, and nobody saw it until a user did.

It happens whenever one rule sets `background` and another sets `color`. The number of pairs grows with every kind
and state you add, and three modes triple it.

## The rule

1. **A kind or state sets every color the part has,** as private properties. Each points at a semantic token.
2. **One rule paints.** It's the only place `background`, `color` and `border` appear.
3. **The chosen state (current, selected, pressed) comes last,** so it wins over every kind.
4. **Hang states on the attribute that means them:** `aria-current`, `aria-selected`, `aria-pressed`, `data-kind`.

```css
/* What each looks like. Later wins. */
.seg                      { --seg-bg: var(--color-surface-alt); --seg-fg: var(--color-text); --seg-edge: transparent; }
.seg[data-kind='key']     { --seg-bg: var(--color-signal-soft); --seg-fg: var(--color-text); --seg-edge: var(--color-signal); }
.seg[data-flex]           { --seg-bg: transparent; --seg-fg: var(--color-text); --seg-edge: var(--color-border-strong); }
.seg[aria-current]        { --seg-bg: var(--color-heading); --seg-fg: var(--color-surface); --seg-edge: var(--color-heading); }

/* The one rule that paints. */
.list .seg { background: var(--seg-bg); color: var(--seg-fg); border: 1.5px solid var(--seg-edge); }
```

A state that sets half its colors is a bug even when it looks right today.

`:not([aria-current])` on the losing rule is a patch. It fixes one pair and leaves the rest.

## Test it without a browser

The CSS is regular enough to check in a unit test, so the site's build can stop on it:

- Every rule that sets one of the private properties sets all of them.
- `background` and `color` appear only in the painting rules.
- The chosen state is the last of the look rules.
- For each mode, resolve the tokens and check that each state's text has a contrast of at least 4.5 on its background.
  Blend see-through backgrounds over what's behind them first.

Then break it on purpose once, to see the test fail.

## Surfaces that stay light

Some things are pictures of paper: a whiteboard, sticky notes, an index card. Give them named tokens (`--color-board`,
`--color-sticky-*`), and put `data-mode="light"` on the element itself. Without it, a link inside a yellow card in dark
mode takes dark mode's bright green and can't be read.

## Setting a mode on part of a page

`data-mode` on any element works, and it's how a design-system page shows three modes side by side. One catch: dark and
vibrant usually list only the tokens that differ from light, so a dark box on a vibrant page picks up vibrant's leftovers.
Start the full token list with `:root, [data-mode]` rather than `:root, [data-mode="light"]`, and every mode starts whole.
