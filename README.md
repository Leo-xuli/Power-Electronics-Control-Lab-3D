# Power Electronics Control Lab 3D


A self-contained browser-based virtual power electronics control and CHIL laboratory. This public edition runs the simulations and deterministic offline experiment assistant locally in the browser. It does not contain a cloud AI API, local LLM connector, backend server, or API-key configuration.

[![Launch Virtual Lab](https://img.shields.io/badge/Launch-Virtual%20Lab-00897B?style=for-the-badge)](https://leo-xuli.github.io/Power-Electronics-Control-Lab-3D/)

[![Watch Demo](https://img.shields.io/badge/Watch-Demo%20Video-red?style=for-the-badge)](https://leo-xuli.github.io/Power-Electronics-Control-Lab-3D/Demo.mp4)

[![Matrix DAB Demo](https://img.shields.io/badge/WATCH-MATRIX_DAB_DEMO-red?style=for-the-badge)](https://leo-xuli.github.io/Power-Electronics-Control-Lab-3D/Matrix_DAB_Demo.mp4)

## Run locally

Open `index.html` in a current Chromium-based browser (Chrome or Edge recommended). No server or package installation is required. WebAssembly must be enabled.

## Deploy using GitHub Pages

1. Extract this archive and copy `index.html` and `.nojekyll` to the publishing directory of your repository. If this is an existing deployment, back up the old page first.
2. Commit the files. Under **Settings → Pages**, select the publishing branch and folder (usually `main` and `/ (root)`).
3. Open the published Pages URL after deployment. Do not upload the private edition, backend, credentials, or configuration files.

## Security and limitations

- No external script or service dependency is included. The page's Content Security Policy (CSP) prohibits network connections, unapproved scripts, and JavaScript string evaluation, while allowing WebAssembly compilation and inline styling required by the simulator.
- The offline assistant uses built-in templates, not an LLM. Requests to modify experiments require user authorization. Local data exports are initiated by the user.
- The inline script is authorized by its SHA-256 hash. If you edit that script, update the CSP hash; otherwise the browser should refuse to execute it. Do not remove or weaken the policy just to make modified code run.
- Static website hosting still receives ordinary page-access requests. Browser-side JavaScript and models are visible to anyone who can access the page. Do not publish confidential code or unpublished research parameters without review.
- This is a simulation and educational research tool, not a certified physical hardware controller. No security guarantee or comprehensive independent security audit is claimed.

## References
https://ieeexplore.ieee.org/document/11597100

https://ieeexplore.ieee.org/document/11517106

https://ieeexplore.ieee.org/document/11535610

https://ieeexplore.ieee.org/document/10981694

https://ieeexplore.ieee.org/document/11260080


## Updates

This virtual control lab will be continuously updated.

**12/11/2026 — Major Update**

- Unified switching-level solver with fully editable demo circuits and hierarchical subsystems.
- Expanded component library with electrical devices, logic blocks, and measurement probes.
- Online controller and plant parameter tuning through a CCS-style Watch Window and configurable component parameters.
- Added a three-phase single-stage Matrix DAB experiment with closed-loop control and online disturbance testing.

**12/14/2026 — Major Update**

- **Digital Twin:** Current-prediction-based fault diagnosis for 2L/3L/5L inverters, with automatic fault synchronization and state correction.
- **SST:** Simplified circuit configuration, global and individual cell references, independent HVDC/LVDC/load steps, and additional HVDC waveforms.
- **C Code:** Explicit control references, gains, and constants with bidirectional parameter synchronization.
- **UI & Guide:** Streamlined settings, improved project compatibility, and updated documentation.

**12/22/2026 — Major Update**

- Dual-DSP CHIL — Run the controller and plant model independently on two TI F28379D boards.
- DSP Deployment — Compile and download C code directly from the browser without CCS IDE.
- Physical Oscilloscope — Capture hardware feedback and compare waveforms with Virtual CHIL.
- Online Tuning — Adjust PWM frequency and duty cycle during single-DSP experiments.
- New Experiments — Added dual-DSP examples for Buck converters, motor drives, GFM inverters, and parallel grid-connected inverters.
- Documentation — Added a detailed setup guide covering software installation, hardware wiring, configuration, and step-by-step CHIL experiments.

