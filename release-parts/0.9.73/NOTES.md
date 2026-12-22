ADSN Spatial Engine 0.9.73 for IntegraTwin.

- **Gaussian splats: more splats per block.** On an 8 GB graphics card a block now carries about 2.6 million splats (was about 1.3 million), which gives visibly sharper results. Training a block takes longer accordingly.
- **New detail level "maximum"** (about 150,000 splats per station) in the engine; IntegraTwin does not offer it in its list yet.
- **Optional faster rasteriser** (Faster-GS backend, Apache-2.0, with an ADSN transmittance output). It is built on the PC by the Gaussian tools installer and used only when present; otherwise training runs as before. Measured about 1.3x faster per training step, and it needs more graphics memory at high splat counts.
- Includes all engine work since 0.9.54 (alignment, live training view, dollhouse, outside jobs in Build progress).

Engines from 0.9.54 update themselves at their next start. Otherwise: download `ADSN_Spatial_Engine_Setup_0.9.73.exe` and run it (per-user, no admin rights). Windows SmartScreen may ask once: More info › Run anyway.
SHA-256: c7cd8b18e59fa52c883497d7ac31c5b207d101fa0d7a4ed7ffdfb94a1a1b8587
