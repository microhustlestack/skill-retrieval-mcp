---
name: visual-design
description: Improve the visual design of a UI. Use when the user asks to polish, restyle, critique, or "make it look better", or mentions hierarchy, spacing, color, fonts, or typography. Based on Refactoring UI and On Web Typography.
---
# Visual Design

## Process
1. Start from the feature and its primary action, not the layout.
2. Work in grayscale first. Fix hierarchy before adding color.
3. Build hierarchy with size, weight, and color contrast. Avoid making everything bold.
4. Use a fixed spacing scale (4/8px multiples). Start with too much whitespace, then tighten.
5. Define a type scale with 5-7 sizes. Keep line length around 45-75 characters.
6. Palette: one neutral family, one accent, plus semantic colors, each with several shades.
7. Replace borders with spacing, background shifts, or soft shadows.
8. Limit fonts to one or two. Pair by contrast and match the product's personality.

## Output
A prioritized list of fixes. Each one gives the element, the problem, and the exact new value (px, hex, weight).

## Avoid
- Gray text on colored backgrounds.
- Arbitrary pixel values.
- Decoration that doesn't help hierarchy.

## Full design pass
Run `ux-prioritization` first to choose the target. Then run `usability-review`, then `visual-design`, then `polish-microinteractions`.
