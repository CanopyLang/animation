# Changelog

## 1.1.0

### Changed

- canopy/animation now depends on `canopy/color` (`1.0.0 <= v < 2.0.0`).
  `Animation.Property.hex` delegates to `Color.fromHex`; the private
  `parseHex6`, `parseHex3`, `hexPairToInt` and `hexCharToInt` duplicates are
  removed.
- `Animation.Property.hex` now also accepts the 4-digit `#RGBA` and 8-digit
  `#RRGGBBAA` forms (alpha is carried into the colour). `hex "abcd"` used to
  return `Nothing`; it is now `#aabbccdd`.

### Added

- `Animation.Property.fromColor : Color.Color -> Animation.Property.Color`,
  for animating any canopy/color value (including parsed CSS strings via
  `Color.fromCssString` / `Color.Names.fromCssString`).

### Migration

Applications pinning `"canopy/animation": "1.0.0"` must move to `"1.1.0"` and
add `"canopy/color": "1.1.0"` to their indirect dependencies.

## 1.0.0

- Initial release.
