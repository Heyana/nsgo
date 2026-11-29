### Changed

- Run route, modal and style transitions on macOS and iOS at up to the screen's highest refresh rate, such as ProMotion's 120 Hz, and include the worst frame time as `max` in `nsgo test -fps` output (#2716 by @Heyana).

### Fixed

- Release a screen's header symbol buttons on iOS when the screen is deleted (#2716 by @Heyana).
