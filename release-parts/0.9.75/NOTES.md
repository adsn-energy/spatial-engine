ADSN Spatial Engine 0.9.75 for IntegraTwin.

- **Gaussian splats: sharp near the camera.** Training now adds splats where the picture is still wrong (gsplat's standard growth) in place of the fixed-budget method used up to 0.9.74, which left surfaces within about 2 m of the camera blurred. The sky and open space stay as clean as before.
- The optional fast rasteriser of 0.9.73 is not used with this growth; training runs at gsplat's speed.
- Checked on one site so far (a block of a 360 walk whose starting points came mostly from a laser scan). A whole multi-block training with this growth has not been run through to the end yet.

Engines from 0.9.54 update themselves at their next start. Otherwise: download `ADSN_Spatial_Engine_Setup_0.9.75.exe` and run it (per-user, no admin rights). Windows SmartScreen may ask once: More info › Run anyway.
SHA-256: f386efa41c22b3c0bb28c24ab8367aadb9e651b04eef10468e6dbb687d2f7385
