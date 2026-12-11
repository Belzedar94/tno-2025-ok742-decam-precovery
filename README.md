# 2025 OK742: 4-Opposition, 8.29-Year Archival DECam Precovery Locking a Detached `q = 51.48 AU` Trans-Neptunian Orbit

**Author:** David Jiménez Alba (`@noemascope`, GitHub: `Belzedar94`)  
**Date:** 2026-12-11  
**Classification:** Short-arc orbital upgrade of 1-opposition Rubin `X05` TNO `2025 OK742` into a 4-opposition detached TNO (`q = 51.477 ± 0.002 AU > 50 AU`).

## Summary
- **Prior MPC state:** 1-opposition, 113-day 2025 arc (`10` Rubin `X05` observations), flagged by MPC as `"TNO : Very desirable"` with unconstrained perihelion and semi-major axis.
- **Archival recovery:** We recovered `2025 OK742` across **17 single-CCD archival NOIRLab DECam (`W84`) exposures** spanning 3 earlier oppositions (`2017-07-25 g` [1 obs, `SNR=5.6`], `2021-09-06 VR` [8 obs, `SNR=5.5–8.6`], and `2022-08-22..24 VR` [8 obs across 3 nights, `SNR=5.7–9.0`]), all measured at exact exposure midpoints (`MJD-OBS + EXPTIME/2`) and confirmed absent in Legacy DR10 (`g,r`) and Pan-STARRS1 off-epoch stacks (`7/7` verified moving point sources).
- **Locked 5-body N-body barycentric orbit (27 obs, 4 oppositions, 8.29 yr, 1,000-clone Monte Carlo):**
  - **`a = 72.499 [72.489, 72.508] AU`** (`3σ [72.471, 72.528]`)
  - **`q = 51.477 [51.475, 51.479] AU`** (`3σ [51.471, 51.484]`, **`P(q > 50 AU) = 1.0000`**!)
  - `e = 0.28996`, `i = 9.843°`, `Ω = 169.580°`, `ω = 218.959°`, **`RMS = 0.143"`** (max `0.326"`, `χ²/dof = 0.51`).
  - Dropping the 2017 opposition entirely still yields `a = 72.495 AU, q = 51.480 AU, RMS = 0.145"`.
- **4-Fold Leave-One-Opposition-Out (LOOO) blind prediction:** Drop 2017 -> `0.30"`; drop 2021 -> `0.10"`; drop 2022 -> `0.11"`; drop 2025 (`X05`) -> `0.36"` (all 4 pass blindly!).

## Offline Reproduction
```bash
python3 scripts/reproduce_all_numbers.py
```

Includes MPC-ready ADES PSV file (`data/2025_OK742_W84_ades.psv`), all 17 DECam + 10 Rubin observations (`data/2025_OK742_astrometry.csv`), ON/OFF FITS cutouts, and verification montages.
