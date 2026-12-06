# Project Context

## Goal
Restore the legacy parametric planetary gear bearing generator; later expand into a general-purpose planetary gear generator for 3D printing.

## Architecture and state
Self-contained OpenSCAD source `bearing.scad` with Customizer preset `bearing.json`. No external SCAD includes. Ring, sun and planets use involute tooth profiles and herringbone extrusion. Existing defaults and gear mathematics retained.

## Recent changes
Original snapshot 9da85c8, monogram removal 7386094, compatibility repair 6e5886a. Remote README history merged in aca045f. AI_CONTEXT initialized from upstream 3d80f397 with Codex and Work adapters.

## Decisions
Preserve original source, attribution and CC BY-SA license; separate MIT scaffold license. Maintainer confirmed upstream Thingiverse displays CC BY-SA 4.0 International; earlier provisional 3.0 identification corrected. Avoid changing gear equations or defaults during restoration. Keep changes incremental; never force-push. The 608 remix is an example, not a required design envelope.

## Verification
OpenSCAD 2026.11-RC1 default and saved preset each exported 18,598 facets; 22 x 7 mm, w=8, three-planet test exported 14,620 facets. All reported manifold and NoError. Baseline broken cylinder had 396 facets. Preview CSG normalization succeeded but framebuffer prevented PNG capture. No physical print testing or independent mesh separation/dimensional checks yet.

## Next steps
Verify interactive preview, mesh components, dimensions and clearances; establish repeatable regression tests before extending geometry. Future features include pulley groove, component exports, carrier and configurable tooth profiles. Do not assume all parameter combinations are valid.
