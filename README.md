# Showit Pattern Lab

A generative brand tool for building intersecting patterns and animations from the Showit logo — inspired by Koto's Stack Overflow custom studio tool.

**Live:** deployed on Vercel (project `showit-brand`)

## Features
- Logo decomposed into primitives: full mark, blade, circle, semicircle
- Drag to compose, scroll to resize, double-click to recolor
- 5 layout presets: Cluster, Grid, Orbit, Bloom, Scatter
- 4 editable palettes (click a swatch to change its color) + blend modes (difference, multiply, screen, exclusion, overlay)
- Animation: Spin, Orbit, Pulse, Drift — combinable, with speed control
- Export: PNG (2x), SVG (vector, with blend modes), WebM video recording
- The logo mark is always locked to correct brand orientation

## Run
It's a single self-contained file — open `index.html` in a browser, or serve statically. No build step, no dependencies.
