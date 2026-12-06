# PlanetaryGearGenerator

Restored parametric OpenSCAD planetary gear bearing generator, derived from [Emmett Lalish's Gear Bearing](https://www.thingiverse.com/thing:53451). Maintained by [yubastard](https://github.com/yubastard), whose [608 bearing remix](https://www.thingiverse.com/thing:913675) is an example of prior use.

## Usage
Open `bearing.scad` in OpenSCAD, adjust the parameters, preview (F5), render (F6), then export STL. `bearing.json` preserves the original Customizer preset `New set 1`.

| Parameter | Default | Meaning |
|---|---:|---|
| D | 51.7 | Outer diameter (mm) |
| T | 15 | Thickness (mm) |
| tol | 0.15 | Clearance parameter (mm) |
| number_of_planets | 5 | Planet count |
| number_of_teeth_on_planets | 7 | Planet teeth |
| approximate_number_of_teeth_on_sun | 9 | Target sun tooth count; actual count calculated |
| P | 45 | Pressure angle (degrees) |
| nTwist | 1 | Teeth twisted across thickness |
| w | 6.7 | Hexagonal hole width (mm, across flats) |

The original gear equations and defaults are unchanged. Not every parameter combination is necessarily valid. A 608-sized envelope is not necessarily a standard circular-bore bearing.

## Validation
OpenSCAD 2026.11-RC1 successfully rendered and exported manifold STL geometry for the original default, saved preset and an additional 22 x 7 mm configuration with three planets. Interactive preview, component separation, exact dimensions and physical printing remain to be validated. Remote preview image generation failed due to unavailable framebuffer support.

## License
Gear design and derivative source: CC BY-SA 3.0 Unported (see LICENSE and ATTRIBUTION.md for provenance and verification limitations). AI_CONTEXT scaffolding retains its separate MIT license in LICENSE-AI_CONTEXT.
