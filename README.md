# canopy/animation

Declarative animation system for Canopy with stateless CSS animations, stateful timeline-based animations, spring physics, enter/exit transitions, and scroll-linked animation types.

## Install

```
canopy install canopy/animation
```

## Overview

This package provides two complementary animation layers:

1. **Stateless layer** (`Animation`): Pure CSS keyframe animations applied without model integration. Handles the common case: fades, slides, pulses, spins.

2. **Stateful layer** (`Animation.Timeline`, `Animation.Spring`): Model-integrated animations for cases where animation state must influence the application (interruptions, physics, gesture-driven).

Both layers share the same property types (`Animation.Property`) so knowledge transfers between them.

## Modules

| Module | Purpose |
|--------|---------|
| `Animation` | Stateless CSS keyframe animations and named presets |
| `Animation.Property` | Type-safe animatable CSS properties and interpolation |
| `Animation.Easing` | Easing functions: linear, ease, cubic-bezier, steps |
| `Animation.Timeline` | Stateful timeline transitions integrated with TEA |
| `Animation.Spring` | Spring physics with configurable stiffness/damping |
| `Animation.Transition` | Enter/exit presence tracking for animated elements |
| `Animation.Scroll` | Scroll progress types for scroll-linked animations |

## Quick Start

### Stateless: Fade in a modal

```canopy
import Animation
import Animation.Property exposing (opacity, translateY)

view model =
    if model.showModal then
        div
            [ Animation.toAttribute
                (Animation.fromTo
                    [ opacity 0, translateY 20 ]
                    [ opacity 1, translateY 0 ]
                    |> Animation.duration 300
                    |> Animation.withEasing Animation.Easing.easeOut
                    |> Animation.fillMode Animation.Forwards
                )
            ]
            [ text "Modal content" ]
    else
        text ""
```

### Stateless: Named animations

```canopy
import Animation

-- Built-in animations
Animation.fadeIn
Animation.fadeOut
Animation.slideInLeft 100
Animation.slideInBottom 50
Animation.zoomIn
Animation.bounce
Animation.pulse
Animation.spin
Animation.shake
```

### Stateful: Spring physics

```canopy
import Animation.Spring as Spring

type alias Model =
    { spring : Spring.Spring }

init =
    { spring = Spring.create Spring.wobbly 0 }

update msg model =
    case msg of
        SetTarget value ->
            { model | spring = Spring.setTarget value model.spring }

        Tick delta ->
            { model | spring = Spring.step delta model.spring }
```

### Configuration

```canopy
Animation.fadeIn
    |> Animation.duration 500
    |> Animation.delay 100
    |> Animation.withEasing Easing.easeOut
    |> Animation.iterations Infinite
    |> Animation.direction Alternate
    |> Animation.fillMode Forwards
    |> Animation.reducedMotion ReduceToInstant
```

### CSS Output

```canopy
let css = Animation.toCss Animation.fadeIn
-- css.animationCss  = "canopy-anim-abc123 300ms ease 0ms 1 normal forwards"
-- css.keyframesCss  = "@keyframes canopy-anim-abc123 { 0% { opacity: 0; } 100% { opacity: 1; } }"
```

## Accessibility

Every animation automatically includes `@media (prefers-reduced-motion: reduce)` support. The default strategy (`ReduceToFade`) replaces all motion with a simple opacity fade. Other strategies:

- `ReduceToFade` - Replace with opacity fade (default)
- `ReduceToCrossfade` - Replace with crossfade
- `ReduceToInstant` - Skip animation entirely
- `NoReduction` - Keep original (use sparingly)

## Spring Presets

| Preset | Stiffness | Damping | Character |
|--------|-----------|---------|-----------|
| `gentle` | 120 | 14 | Subtle, slow |
| `wobbly` | 180 | 12 | Bouncy, playful |
| `stiff` | 210 | 20 | Snappy, responsive |
| `slow` | 120 | 26 | Heavy, deliberate |
| `molasses` | 60 | 35 | Very slow, viscous |

## Colours

Colour properties (`backgroundColor`, `borderColor`, `color`) take an
`Animation.Property.Color` (RGB 0–255, alpha 0–1) so they can be interpolated
component-wise. Build one with `rgb` / `rgba`, from a hex string with `hex`, or
from any canopy/color value with `fromColor`. All parsing is canopy/color's:

```canopy
import Animation.Property as Property
import Color.Names

Property.hex "#ff8800"                                   -- Just (Rgba 255 136 0 1)
Property.hex "#ff880080"                                 -- #RGBA / #RRGGBBAA work too
Color.Names.fromCssString "hsl(30deg 100% 50% / 0.5)"
    |> Maybe.map Property.fromColor                      -- any CSS colour
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
