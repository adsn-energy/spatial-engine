ADSN Spatial Engine 0.9.76 for IntegraTwin.

- **Gaussian training saves the block every 10 minutes** (and every 5,000 steps as before), so a power cut, a crash or a PC that goes to sleep loses minutes, not the block.
- **Stop and save for Gaussian runs started outside the engine** (test and bench runs shown in Build progress): the card has a Stop and save button; the run finishes its step, saves and ends.
- **View size 1920 px by default** for Gaussian training, the size the sharp results were trained at.
- Not checked yet with a real training on a graphics card: the 10-minute save and Stop and save passed the automated tests only.

Engines from 0.9.54 update themselves at their next start. Otherwise: download `ADSN_Spatial_Engine_Setup_0.9.76.exe` and run it (per-user, no admin rights). Windows SmartScreen may ask once: More info › Run anyway.
SHA-256: 841dbae316e1f8335421ec556a4e3d168d5461900f813d363ebd0307dd26f0e1
