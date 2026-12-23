ADSN Spatial Engine 0.9.78 for IntegraTwin.

- **Prepare laser scan.** Choose the E57 and the folder with the scanner's panoramas: the engine finds where the scan lies on the 360 cameras and gets it ready for training (exact starting points, real scale, floaters the scanner saw through are removed).
- **Whole plant in passes.** A new training method for large sites: one model of the whole site, trained part by part in several passes. After the first pass the whole plant can be opened; every further pass makes it sharper. Its live 3D view is always on in Build progress.
- **Make plant folder** turns a finished block training into a folder that opens smoothly in IntegraTwin's whole-plant viewer, also on a phone.
- Not checked yet: a whole large site trained from start to end with the new method. It was checked on a few neighbouring parts of a real site.

Engines from 0.9.54 update themselves at their next start. Otherwise: download `ADSN_Spatial_Engine_Setup_0.9.78.exe` and run it (per-user, no admin rights). Windows SmartScreen may ask once: More info › Run anyway.
SHA-256: ddaced3b1abdc9664dd87962cda6560cbbac0b981b1863798bd033b9165c85e9
