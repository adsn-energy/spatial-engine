ADSN Spatial Engine 0.9.77 for IntegraTwin.

- **Engine log file.** Everything the engine window shows is also written to `engine.log` in the engine's folder (`%LOCALAPPDATA%\ADSN\SpatialEngine`), with the time on each line; the run before is kept as `engine.previous.log`. A stopped engine can now be explained after the window is gone.
- **Splat files say which way is up and their approximate scale.** `splat.ply` carries two header lines that IntegraTwin reads, so a result opened later as a plain file stands upright and is scaled.
- **Scan-based floater removal (first version).** When a Gaussian job is given a prepared laser-scan folder with station range images, the splats the scanner saw through are removed after training; the file as trained is kept beside the result. There is no button to prepare such a folder yet.
- Not checked yet: the scan cleaning inside a real engine job (the same code was run on a finished 3.0 M splat file: 57,130 removed).

Engines from 0.9.54 update themselves at their next start. Otherwise: download `ADSN_Spatial_Engine_Setup_0.9.77.exe` and run it (per-user, no admin rights). Windows SmartScreen may ask once: More info › Run anyway.
SHA-256: 22125eaea41767dc64278c364d95e587875903144db2ef31a4d7de6ee73fd447
