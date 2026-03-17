# canopy/animation — TODO

## Status: Mostly Complete (v1.0.0)

CSS keyframe animations, easing functions, spring physics, timeline animations, scroll-linked animations, transitions.

---

## Critical: Bugs to Fix

- [ ] **BUG**: `Animation.Property.scaleAxis` ignores `sx` parameter, only applies `ScaleY sy` (Property.can line 113). The `sx` value is silently discarded. Fix to properly handle both axes.

---

## Features to Add

- [ ] Scroll-linked animation implementation — `Animation.Scroll` currently only has types, no actual scroll-driven animation execution
- [ ] `Animation.Gesture` — Touch/pointer gesture-driven animations
- [ ] Path animation — animate along SVG path
- [ ] Stagger animations — apply delay offset across a list of elements
- [ ] Animation groups — start/stop multiple animations together
- [ ] `Animation.FLIP` — First-Last-Invert-Play layout animation technique
- [ ] Keyframe percentage support (e.g., animate at 25%, 50%, 75%)

---

## Test Improvements

- [ ] Good coverage (7 test files) — add regression test for scaleAxis bug
- [ ] Add tests for spring physics convergence behavior
- [ ] Add visual regression tests for animations
