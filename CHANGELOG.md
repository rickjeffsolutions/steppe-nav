# CHANGELOG

All notable changes to NomadTrace Pro will be documented here.

---

## [2.4.1] - 2026-04-22

- Fixed a regression where the satellite NDVI ingestion pipeline would silently drop index values below 0.15, which meant severely degraded pasture zones were just... not showing up. Bad one. (#441)
- Tweaked the route card PDF renderer to stop cutting off Kazakh and Amharic glyphs on the right margin — turns out the font metrics were wrong for the whole time we supported those locales
- Performance improvements

---

## [2.4.0] - 2026-03-03

- Added "arrival window" estimates to migration corridor outputs, factoring in herd size and average daily distance — the old flat-rate estimates were basically useless for mixed camel/cattle herds (#892)
- Overhauled the degraded grazing zone alert thresholds; users can now configure sensitivity per region instead of relying on the global default (which was tuned for Mongolian steppe and made no sense in the Rift Valley)
- Reworked how the app caches historical water source reliability scores locally so offline mode actually has useful fallback data instead of last-known coordinates with no context
- Minor fixes

---

## [2.3.2] - 2025-12-11

- Emergency patch for the weather feed integration — the ECMWF endpoint changed their response schema and the parser was crashing on any forecast request made after December 8th. Sorry about that one (#1337)
- Improved memory handling during route recalculation on low-end Android devices; some users on older tablets were getting killed mid-computation when herds exceeded ~800 head

---

## [2.3.0] - 2025-09-18

- Launched printable route card overhaul: cards now include elevation change summaries, estimated forage density per waypoint, and a simplified water gap warning that doesn't require reading the full corridor analysis to understand
- Integrated a basic seasonal corridor comparison view so you can pull up last year's successful route against the current recommendation — been meaning to do this since basically v1.0 and finally got around to it (#892 adjacent, different problem)
- Fixed edge case where herd position tracking would snap to the wrong corridor segment when two routes ran within ~4km of each other in mountainous terrain
- Performance improvements