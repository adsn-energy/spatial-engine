# ADSN Spatial Engine 0.9.15

Compiled Windows engine for IntegraTwin. Includes the 0.9.14 changes.

## MapAnything station poses (new, optional)
MapAnything is Meta's model; only its Apache-2.0 checkpoint is used, pinned to revision `4cf3561`.
- **What it does:** estimates every station's position in metres, in overlapping chunks of 10 stations along the walk.
- **Install:** separately, once (about 5 GB). Use **MapAnything…** under Engine in Dollhouse or Gaussian Splatting, or the engine job `install_mapanything`. It reuses the Gaussian Splatting runtime's PyTorch and leaves that runtime unchanged.
- **Downloaded only from ADSN's own release** (`mapanything-4cf3561` in this repository): the checkpoint in three parts, and the MapAnything code with its packages as Windows wheels, installed offline. Every file is checked against SHA-256 values built into the engine. The upstream project, Hugging Face and PyPI are not contacted.
- **What the poses are used for:**
  - **Guided matching.** Stations the poses put side by side but photo matching left in different groups are matched again. COLMAP still verifies every link. A new model must agree with the photo-matching solve (rotation within 5°, positions within 5 %).
  - **Joined groups.** Separate camera groups that agree with MapAnything are placed in the main group's frame, and 360 Tour imports them that way.
  - **Estimated stations.** Stations still unplaced get MapAnything's position, marked as estimated and not verified.
  - **Metric scale.** Use **Use estimated scale** in Dollhouse or Gaussian Splatting.
  - **Splat starting points.** Its dense points are added to the starting points for splats.
- **Offline:** it runs on this PC with no network access.

## 0.9.14 (long walks, splat quality)
- **Partial builds kept.** A partly aligned build makes the dollhouse from its largest group instead of stopping. The other groups stay usable.
- **Stopped builds continue.** A stopped or failed build continues in its own folder.
- **Camera solve:** only the 3 largest groups are grown. Recovery is narrower on long walks.
- **Smaller camera ZIP:** it keeps the camera poses only. A 569-panorama walk went over the 128 MB limit before.
- **Splats:** the training schedule is scaled to the chosen length, and training views are up to 2048 px. New controls: splat detail, colour detail, maximum splat count, scale regularisation, anti-aliasing, pose refinement and exposure correction.

## Verified on the owner's PC (RTX 5060 Laptop, 8 GB)
- **Install:** MapAnything installed with the engine's own install code; PyTorch 2.7.1+cu128 was kept.
- **Speed:** 43 s per 10 stations. The heavy parts run in bf16, and their poses are within 1–2 cm of float32.
- **33-station walk:** all 33 stations placed. Against COLMAP: 0.37 m median and 0.77 m max on a 17.8 m walk; 0.41° median rotation error.
- **25-station garden:** the second COLMAP group was placed in the main frame (5.5 % fit residual). Median error 0.30 m after one outlier station was set aside.
- **Install from ADSN's release:** a clean install into a separate folder from this release passed: wheels installed offline, checkpoint verified, MapAnything loaded on the GPU (CUDA).

Scale is an estimate (about 2 % on these walks). Not a survey.

Installer: 201,774,087 bytes. SHA256: 7a38d7b6e27a2d67c4d854698c6172e2a3b1d8592206caac88e60dfa816751b3.
