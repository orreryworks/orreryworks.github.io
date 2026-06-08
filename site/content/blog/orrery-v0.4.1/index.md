+++
title = "Orrery v0.4.1"
date = 2026-06-08
description = "Rendering bug fixes, arrow routing refactor, and API simplifications."

[taxonomies]
tags = ["release"]

[extra]
show_reading_time = true
+++

Orrery `v0.4.1` moves arrow routing into layout engines, fixes several rendering bugs, and simplifies internal APIs.

<!-- more -->

## What changed

### Changed

- **Arrow routing moved from SVG export into layout engines** — Engines now compute path geometry and produce control points; the core draw layer only renders them. A new `SmartArrowPlacer` routes each relation by its `style`. ([#137](https://github.com/orreryworks/orrery/pull/137))
- **Simplified qualified import paths across workspace** — Replaced verbose `module::Type` qualified paths with direct imports, reordered module declarations before use statements per style conventions. ([#129](https://github.com/orreryworks/orrery/pull/129))
- **Simplified `calculate_message_endpoint_x` signature** — Removed the redundant `participant_id` parameter; the function now derives it internally from the participant component. ([#130](https://github.com/orreryworks/orrery/pull/130))
- **Sequence message endpoints use activation snapshots** — Messages capture each side's active `ActivationTiming` at event time and compute endpoint X from the snapshot, replacing the Y-range scan over activation boxes. ([#132](https://github.com/orreryworks/orrery/pull/132))

### Fixed

- **Text label background no longer double-padded** — The configured padding was applied twice, leaving the background visibly larger than the text it wraps. ([#133](https://github.com/orreryworks/orrery/pull/133))
- **Narrow shape labels now correctly identified as having no inner content** — Previously they were treated as embedded content, pushing the text to the top of the shape instead of its center. ([#134](https://github.com/orreryworks/orrery/pull/134))
- **Font sizes now rendered in points** — Glyphs were drawn about 25% smaller than the configured size, leaving label backgrounds visibly larger than the rendered text. Default sizes were lowered to preserve the previous visual sizing. ([#135](https://github.com/orreryworks/orrery/pull/135))

## Update

```bash
cargo install orrery-cli
```

## Links

- [Full changelog](https://github.com/orreryworks/orrery/releases/tag/v0.4.1)
- [Documentation](/docs/)
- [GitHub](https://github.com/orreryworks/orrery)
