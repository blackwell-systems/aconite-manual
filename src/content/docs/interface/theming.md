---
title: Theming
description: "Aconite's runtime theme system: the token model, the theme editor and browser, saving themes, and how the active theme is kept separate from your presets."
---

Aconite is fully themeable at runtime: one shared palette drives every color on
the face, so recoloring live-recolors the whole instrument. A theme is a small set
of tokens: neutral **chrome**, a **per-module accent**, and a **master tint**,
plus the color rules that drive the frequency and lane visualizations. You can
**build your own theme from scratch (or edit any of the bundled ones) live in the
theme editor**, step through around 40 curated themes in the browser, save and load
your themes as `.alkaloidtheme` files to share or collect. The active theme is your own
setting on this computer: it stays put when you load a preset or reopen a project. The default look is **"Ultraviolet"**, Aconite's
signature deep-violet theme.

## How colors are organized

Rather than a flat list of color picker for every pixel, Aconite organizes its
color system into three layers. Change one layer and everything it governs updates
at once:

**Chrome** is the shared furniture: the neutral palette that applies to card
backgrounds and borders, section labels, value readouts, dividers, knob tracks,
waveform displays, grids, the on-screen keyboard keys, and scrollbars. Chrome
colors define the overall "temperature" of the interface: whether it reads warm,
cool, dark, or light.

**Per-module accents** give each section of the instrument a distinct signature
color. The oscillators, the filters, the envelopes, the effects: each has its
own accent, so at a glance you always know which module you are working in. Knobs
with multiple rings color those rings as stepped brightness variations of their
module's accent. You can adjust each module's accent individually in the theme
editor.

**Master tint** is one set of Hue, Saturation, and Brightness sliders that shift
all the module accents together at once, while keeping them distinct from one
another. Dragging the Hue slider re-skins every module in one move, giving you a
completely different mood without losing the per-module contrast.

## Frequency and lane colors

Two kinds of visualization use color to carry meaning, and each theme controls both.

**Frequency displays** (the filter response graph and the noise spectrum) encode
pitch as *brightness*. Each theme takes a single hue (drawn from the filter accent)
and ramps it from deep and saturated at the bass end to bright and pale at the
treble. Read left to right, lows sit dark and highs glow, so you can see where a
filter is working at a glance. It is deliberately a single-hue lightness ramp rather
than a rainbow, so pitch reads as one continuous scale instead of a scatter of
unrelated colors.

**Lane colors** (the mixer channels and the step sequencer) instead use a palette
of *distinct* colors, one per lane, so each source keeps its own identifiable color
no matter where it sits. Here you can choose between the theme's own set of colors
and a fixed visible-spectrum set, or turn the lane coloring off for a single neutral
tone.

Both follow the active theme, so the whole face stays visually coherent as you
recolor.

## The glass FX screen

The effects display screen can be rendered as a lit **glass** panel rather than a
flat fill, so the readout looks like a small pane of illuminated glass set into the
face. This is **on by default**, so out of the box the screen already reads as lit
glass: a soft gradient, a gentle darkening toward the edges, a faint sheen across
the top, and a thin beveled rim.

The theme editor gives you a few controls to shape it:

- **FX Glass** (On / Off): turn the glass material on, or switch it off to go back
  to a plain flat screen. Leave it on for the lit-glass look; turn it off if you
  prefer a flatter, more utilitarian panel.
- **Depth** (0 to 1): how pronounced the glass looks. This drives the strength of
  the gradient, the edge shading, the surface sheen, and the beveled rim together.
  Low values keep it subtle; high values make the pane read as deep, glossy glass.
- **Grain** (0 to 1): a subtle texture across the surface. A little grain keeps the
  glass from looking perfectly clean and adds a tactile, physical feel; zero leaves
  the surface smooth.
- **FX Ink** (Inherit / Custom): the color of the text and readouts on the screen.
  Leave it on **Inherit** to reuse the theme's normal value-text color, or switch to
  **Custom** and pick a color from the swatch beside it when you want the screen's
  text to stand apart from the rest of the readouts.

All four settings are part of the theme, so they save and load with it and travel
inside a shared or exported theme the same way the colors do. A theme you hand to
someone else arrives with your glass look intact.

## Browsing and switching themes

The **theme cluster** in the header shows the current theme name with `<` and `>`
steppers. Clicking either arrow walks through the saved themes one at a time, and
the whole instrument recolors the instant you step; there is no separate load
click. Around 40 curated themes ship with Aconite, spanning dark industrial looks,
inverted light panels, and everything between.

The same `<` / `>` browser is also available **inside the theme editor overlay**,
so you can step through themes and fine-tune them in the same session: browse
until you find something close, then nudge the colors without closing the editor.

:::tip
Step through themes while a patch is playing. Color can change how you hear a sound:
a dark cold theme and a bright warm theme can make the same patch feel like two
different instruments.
:::

## The theme editor

For deeper customization, open the **theme editor** from the `<` / `>` cluster or
from the Options menu. It opens as a floating overlay on top of the instrument and
lets you:

- Pick any color token from a swatch grid and edit it in a full color picker.
- Drag the master **Hue / Saturation / Brightness** sliders to shift all module
  accents at once.
- Switch the lane colors between the theme's own palette and a fixed
  visible-spectrum set, and enable or disable the lane coloring entirely.
- Preview your changes live: the whole synth recolors as you work, not just a
  small preview card.

When you are happy with a theme, you can save it to a `.alkaloidtheme` file for sharing
or archiving. You can maintain a personal theme library of `.alkaloidtheme` files
and switch to whichever one suits the session. To give someone your look, share the
`.alkaloidtheme` file itself: presets do not carry a theme.

## Themes and presets are separate

The active theme is an app setting on your computer, not part of a patch. Aconite
remembers it for you (it is saved automatically whenever you change it, in the
`Aconite/` folder described in [Where your files live](/getting-started/install/#where-your-files-live))
and opens in it every time. Presets and projects do not touch it:

- **Saving a preset** stores the sound only, never the theme.
- **Loading a preset** (factory or user) changes the sound and leaves your current
  theme exactly as it is. A preset saved by an older version that still contains a
  theme is loaded the same way: its theme is ignored.
- **A/B compare** flips the sound only; the theme stays put.
- **Your DAW project** saves Aconite's sound, not its look. Reopening a project
  opens in your current theme, not whatever theme was active when it was saved.

To change the look, step through themes or open the theme editor as described
above. Until you pick a theme, Aconite uses the default **"Ultraviolet"**.
