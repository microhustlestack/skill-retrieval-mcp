---
name: polish-microinteractions
description: Add delight and polish to an interface. Use when the user wants it to feel premium, "stand out", or asks about animations, transitions, hover or loading states, or feedback details. Based on Microinteractions and top agency design techniques.
---
# Polish and Microinteractions

## Framework (trigger, rules, feedback, loops)
1. Find moments that need one: toggles, form submits, loading, empty states, success, errors.
2. For each, define the trigger, what happens, and the feedback.
3. Keep motion fast (about 150-300ms) and purposeful, with natural easing.
4. Add hover, focus, active, disabled, and loading states to every interactive element.
5. Use motion to explain change (where something came from or went), not to decorate.
6. Respect `prefers-reduced-motion`.
7. Choose one signature moment instead of animating everything.

## Output
A list of 5-10 specific interactions with CSS or code snippets, ordered by impact against effort.

## Full design pass
Run `ux-prioritization` first to choose the target. Then run `usability-review`, then `visual-design`, then `polish-microinteractions`.
