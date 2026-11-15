Files the ADSN Spatial Engine installs for MapAnything station poses, copied once from their published sources so
that installation does not depend on the upstream project.

- MapAnything checkpoint `facebook/map-anything-apache`, revision 4cf3561 — Apache License 2.0 (Meta Platforms).
  Split into parts under 2 GB; the engine joins them and checks the SHA-256 of every part and of the whole file.
- MapAnything code 1.1.4 (facebookresearch/map-anything @ 3d10cf7) — Apache License 2.0, as a wheel.
- UniCeption 0.1.7 — BSD 3-Clause; the other Python packages carry their own licences inside their wheels.
- `manifest.json` lists every file with its size and SHA-256.

Not for separate use. The engine downloads these when you choose Install MapAnything.
