---
name: usability-review
description: Audit an interface or flow for usability. Use when the user asks for a UX review, says something is confusing, or asks about navigation, affordances, feedback, or platform conventions. Based on Don't Make Me Think, The Design of Everyday Things, and Apple's HIG.
---
# Usability Review

## Checks
1. Five-second test: can a new user tell what this page is for and what to do next?
2. Reduce thinking. Labels are obvious, choices are few, and clickable things look clickable.
3. Navigation: back always works, home is one click away, and the user knows where they are.
4. Norman's principles: affordances, signifiers, mapping, feedback, constraints, and a clear conceptual model.
5. Error handling: prevent errors first. Where they happen, make them easy to recover from.
6. Platform fit: follow Apple HIG conventions (clarity, deference, depth, standard controls, accessibility sizes) on Apple platforms.
7. Accessibility: contrast, tap target size, keyboard and screen-reader paths.

## Output
A table with columns: Issue | Principle violated | Severity (H/M/L) | Fix.

## Full design pass
Run `ux-prioritization` first to choose the target. Then run `usability-review`, then `visual-design`, then `polish-microinteractions`.
