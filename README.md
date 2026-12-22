# Power Electronics Control Lab 3D

Build a switching circuit, edit its C controller and inspect the closed-loop response in your browser. To try controller hardware-in-the-loop (CHIL) on a bench, run the controller on one TI F28379D and the plant model on a second board.

**[Launch Virtual Lab](https://leo-xuli.github.io/Power-Electronics-Control-Lab-3D/)** · **[Download for Windows](https://github.com/Leo-xuli/Power-Electronics-Control-Lab-3D/raw/refs/heads/main/PECLab3D-v22.1-Windows.zip)**

[Watch the lab demo](https://leo-xuli.github.io/Power-Electronics-Control-Lab-3D/Demo.mp4) · [Watch the Matrix DAB demo](https://leo-xuli.github.io/Power-Electronics-Control-Lab-3D/Matrix_DAB_Demo.mp4)· [Watch the VCHIL_CHIL_Demo](https://leo-xuli.github.io/Power-Electronics-Control-Lab-3D/VCHIL_CHIL_Demo.mp4)

## Dual-DSP CHIL

Run the controller and plant on two TI F28379D boards and compare captured waveforms with Virtual CHIL. Try the PWM Buck, motor drive, GFM and dual-inverter examples. The [step-by-step guide](#dual-dsp-setup) covers downloads, installation, USB connection order, wiring and your first run.

[Browser lab](#browser-quick-start) · [Install](#dual-dsp-setup) · [Connect the boards](#connect-the-boards) · [Run the Buck](#first-run) · [Use your own model](#other-experiments) · [Troubleshoot](#troubleshooting) · [Earlier updates](#earlier-updates)

| Goal | What to open | Where the code runs |
|---|---|---|
| Virtual CHIL | GitHub Pages or the local `index.html` | Browser with WebAssembly |
| Physical PWM Buck | Windows package and [local lab](http://127.0.0.1:8765/) | A generates PWM. B captures its edges, solves the Buck circuit and returns feedback |
| Digital synchronized CHIL | Same Windows package and local lab | A sends compare values. B reconstructs switching and returns model outputs. Execution can be slower than real time |

## Browser quick start

1. Launch the [online lab](https://leo-xuli.github.io/Power-Electronics-Control-Lab-3D/) in Chrome or Edge. For offline use, choose **Code → Download ZIP** on the repository page, extract it and open `index.html`. Enable WebAssembly. No hardware installation is required.
2. Save any work in progress. Under **HIL Simulator → General Circuit → Experiment**, load **5 V Buck · matched PWM**. This preset aligns initial states, PWM timing and sample points with the dual-board Buck. Press **Esc** to cancel a pending wire or **Undo** to remove a completed edit.
3. Inspect `control_step()` under **C code**. Choose **Auto wire → Compile C → Deploy → Run CHIL**. Open **Oscilloscope** and use **Fit** if the step at 50 ms falls outside the current window. This Deploy button targets the virtual controller only.

## Dual DSP setup

> [!WARNING]
> Use two bare, low-voltage boards on the same bench. Disconnect power stages, gate drivers, motors, external sources and other peripherals. Direct GPIO connections share a ground and provide no galvanic isolation. Disconnect all power and USB cables before changing wiring or switches. Closing a browser tab cannot stop a physical controller in an emergency.

### 1. Download and extract

1. Download [PECLab3D-v22.1-Windows.zip](https://github.com/Leo-xuli/Power-Electronics-Control-Lab-3D/raw/refs/heads/main/PECLab3D-v22.1-Windows.zip) directly from this repository. The package includes the local service, generators, scripts, tests and examples.
2. On 64-bit Windows choose **Extract All** into a writable folder such as `D:\PECLab`. You can also use C: or E:. Confirm that `index.html`, `Setup_DSP.bat`, `Restart_DSP_Lab.bat`, `C2000_Deployment` and `Examples` are together. Use the top-level setup script.
3. Keep both boards disconnected during installation. Reuse working tool installations. Skip the Arduino tools. This workflow uses independent TI tools without the CCS IDE.

### 2. Install prerequisites once

| Official download | What to install and verify |
|---|---|
| [Python for Windows](https://www.python.org/downloads/windows/) | Pick a standard Python 3 release offering **Windows installer (64-bit)**, for example 3.13.x. Keep Tcl/Tk and Python Launcher, select **Add python.exe to PATH** if offered, then **Install Now**. An existing manager installation is fine if both checks below work |
| [TI C2000 CGT](https://www.ti.com/tool/download/C2000-CGT) | Run the Windows x64 C2000 compiler installer. Keep headers and libraries. Locate `bin\cl2000.exe` |
| [TI C2000Ware](https://www.ti.com/tool/download/C2000WARE) | Install the complete Windows SDK with F2837xD support and driverlib. Sign in to TI if prompted. Check the `device_support\f2837xd` and `driverlib\f2837xd` folders and an EABI driverlib |
| [TI UniFlash](https://www.ti.com/tool/download/UNIFLASH) | Choose the offline Windows installer with C2000 and XDS support. Accept the TI probe drivers when offered. Locate `dss.bat` inside the installation |
| [64-bit Java](https://adoptium.net/temurin/releases/) | Check your [UniFlash DSS requirements](https://software-dl.ti.com/ccs/esd/uniflash/docs/latest_qsguide.html). Choose a compatible Windows x64 runtime, for example Temurin JDK 8 if supported by that DSS release. Run the MSI or extract the ZIP, then locate `bin\java.exe` |

Open PowerShell. Run each line separately, close the Tk test window and replace the Java example path. Expect a Python 3 version, a Tk window and the 64-bit Java version.

```powershell
py -3 --version
py -3 -m tkinter
& 'D:\Tools\Java\bin\java.exe' -version
```

### 3. Create or reuse one base target

1. Reuse a working **TMS320F28379D / XDS100v2** target if available. Otherwise create a configuration in desktop UniFlash. Choose **TMS320F28379D**, **Texas Instruments XDS100v2 USB Debug Probe** and CPU1 if prompted.
2. Save the target as a `.ccxml` if the option is available. If your version saves only sessions, open **Standalone Command Line**, select Windows, generate a package, extract it into a permanent directory and search for `*.ccxml`, often under `user_files\configs`. Keep related files together. A session file has a different format.
3. If the generator requests an image, save the tool paths in step 4 with the target temporarily blank. Start the local lab and use the Buck example's **Compile both** command to build RAM images offline. Supply `C2000_Deployment\builds\Dual_…\controller\main.out` as package input only. **Do not erase, program, load an image in UniFlash or execute an exported programming script.**
4. Check for both `F28379D` and `XDS100v2` in the target file. Close UniFlash and other debuggers.

### 4. Configure the lab

Open the root **`Setup_DSP.bat`** and click **Auto-detect / check**. Look at the paths and the bottom status. Use **Browse** for missing tools, particularly on a custom installation drive.

| Field | Select |
|---|---|
| C2000-CGT (cl2000.exe) | The file `D:\ti\ti-cgt-c2000_VERSION\bin\cl2000.exe` |
| UniFlash folder | The installation folder containing `deskdb` or `ccs_base` |
| C2000Ware folder | The SDK root containing `device_support` and `driverlib` |
| Compatible Java folder | The directory immediately above `bin\java.exe` |
| F28379D / XDS100v2 target | The base `.ccxml` from step 3 |
| Optional A and Optional B | Leave both empty for automatic discovery. See [troubleshooting](#troubleshooting) for manual binding |

1. Check again. **All tool files found. Board connection not yet tested.** confirms file checks only. Click **Save setup**. Keep `C2000_Deployment\agent_config.json` private. The setup window writes the paths for you. Expand the example below to check the saved entries.
2. Double-click **`Restart_DSP_Lab.bat`**. Open [http://127.0.0.1:8765/](http://127.0.0.1:8765/), press **Ctrl+F5** and open **C code → Dual DSP** or **HIL Simulator → Dual DSP**. Hardware operations require this local service. Keep the service on loopback.
3. No probes are expected yet. Optionally check compilation without hardware by loading **5 V Buck · PWM** and choosing **Compile both**. Save existing projects first.

<details>
<summary>Example local configuration for tools installed on drive D</summary>

Replace VERSION and the sample directories with the actual paths. Retain any other settings already in your configuration. The two optional serial-bound files are empty for automatic probe discovery.

```json
{
  "ti_root": "D:/ti",
  "cl2000": "D:/ti/ti-cgt-c2000_VERSION/bin/cl2000.exe",
  "uniflash_root": "D:/ti/uniflash_VERSION",
  "c2000ware": "D:/ti/C2000Ware_VERSION",
  "java_home": "D:/Tools/Java",
  "ccxml": "D:/TI_Targets/F28379D/user_files/configs/F28379D_XDS100v2.ccxml",
  "dual_controller": "",
  "dual_model": ""
}
```

</details>

## Connect the boards

Use two **TMDSCNCD28379D controlCARDs** with onboard **XDS100v2** probes and compatible **TMDSHSECDOCK HSEC180** bases. Verify the [kit](https://www.ti.com/tool/TMDSDOCK28379D), [controlCARD guide](https://www.ti.com/lit/ug/sprui76b/sprui76b.pdf) and [R1.3 HSEC pinout](https://e2e.ti.com/cfs-file/__key/communityserver-discussions-components-files/171/TMDSCNCD28379D_5F00_180cCARD_5F00_pinout_5F00_R1_5F00_3.pdf). Stop if the revision, ground reference or labels differ. LaunchPads have a different layout.

### 5. Identify ports and probe IDs

- Label the assemblies **A / Controller** and **B / Model**. With everything disconnected, check card seating and switch labels. For the matching onboard debug configuration set **A:SW1 position 1 ON** on both cards. Set the separate boot switch **SW1 position 1 OFF, position 2 ON** for Wait Boot. Confirm old Flash code cannot drive the intended inputs.
- The **A:J1** Mini-USB on each vertical card connects its debugger to the PC. The printed A denotes the onboard emulation section on **both** cards. Use two USB data cables. J8 serves a different purpose.
- For USB-powered docks with **J17** and **S1**, supply each dock independently through J17 with S1 at **USB-ON**. Leave DC inputs unused. This setup uses four USB cables in total, two for power and two for debug. Ensure adequate supply capacity.

**First connection, with no jumpers**

1. Keep B disconnected. Power A's dock first, then connect A's debug cable to the PC. Wait for Windows device setup. Click **Detect probes**. Expect **1 XDS100v2 detected**. Write the probe serial on A's label. A COM port number cannot identify the probe.
2. With no active session, unplug A's debugger and remove A's dock power. Power B's dock and connect only B's debugger to the PC. Detect again. Mark B with the second ID even if the only probe temporarily appears in the left box.
3. Unplug B's debugger and power. Require two distinct IDs. If either is missing or the IDs match, resolve this first. After labeling, skip individual identification on future runs.

### 6. Wire with both assemblies completely unpowered

Use short 3.3 V logic jumpers. Read **HSEC** numbers on the digital headers. The Buck test uses all four rows. Digital mode uses the first three.

| A controller | Direction | B model | Purpose |
|---|:---:|---|---|
| Labeled GND header | ↔ | Labeled GND header | Common signal reference |
| **62** · GPIO14 / SCI-B TX | → | **64** · GPIO15 / SCI-B RX | Handshake and digital commands |
| **64** · GPIO15 / SCI-B RX | ← | **62** · GPIO14 / SCI-B TX | Feedback and status |
| **49** · GPIO0 / ePWM1A | → | **75** · GPIO24 / eCAP1 input | Buck physical PWM only |

HSEC 65 is ground. On docks where numbering skips from 63 to 67, use a verified **GND** header. Avoid the adjacent 3V3 header. Leave ADC pins 9 and 11 disconnected. **Never link power rails or apply 5 V to an I/O.** The 5 V source belongs to the simulated circuit.

1. Trace ground, both crossed TX/RX lines and the optional PWM wire. Keep both cards in Wait Boot. Power both docks together if possible, otherwise B then A. Do not drive either card while its peer is unpowered.
2. Connect A's debugger to the PC, leave it attached, then connect B's debugger to the same PC. Click **Detect probes**. Expect **2 XDS100v2 detected**.
3. Select A's recorded ID on the left and B's on the right regardless of USB list order. Keep both connected. Avoid single-board download controls. Detection alone cannot verify jumper wiring.

## First run

1. Save the current project. Choose **Dual DSP → Load example → 5 V Buck · PWM**. Confirm replacement. Check **Buck · physical PWM**, **2 kHz**, **400 cycles** and the two IDs. The model uses 5 V, 5 mH, 470 µF and 10 Ω.
2. Click **Check & preview main.c**. Inspect A's editor-supplied `control_step()` and B's plant code. Select **1 Compile both**. **A + B · RAM images ready** means two files were built on the PC.
3. Check labels, jumpers, power and the two bare boards again. Tick the verification box only after those checks. Select **2 Download & run** once. Leave cables in place. The lab loads both CPU1 RAM images and starts B before A. Flash contents are preserved.
4. The dialog closes after loading. **Oscilloscope** may show **A + B loaded into RAM · awaiting capture**. Wait for **Run complete · both CPUs stopped**. Short runs may go straight to completion. The scope reads records back after the run. Avoid launching a separate virtual run during acquisition.
5. Expect **400 cycles over 200 ms**. The voltage reference steps from **1.5 to 2.5 V at 50 ms**, with steady duty near **30% then 50%**. Check the measured PWM period near **500 µs**, update margin and any deadline warnings.
6. Solid traces show B's records. Captured duty is measured from A's physical PWM. V0 and I0 are computed output voltage and inductor current. At 2.5 V the 10 Ω load averages 0.25 A, while end-of-cycle inductor current can be near 0.19 A. Dashed traces show the independent Virtual CHIL result. Compare each cycle end with every 40th virtual substep. Export **CSV** for times in seconds and signed differences.
7. Confirm both CPUs and PWM have stopped. Save results. To repeat, compile again and recheck the bench. To disconnect, unplug both debug cables, remove both supplies, then remove signal wires and finally ground. If stop cannot be confirmed, isolate all power before investigating. A power cycle clears RAM.

## Other experiments

After a confirmed stop, power down both assemblies and remove the PWM jumper for **Digital · synchronized steps**. Retain GND and the two crossed SCI-B links. Reconnect as in step 6. Choose **Load example**, review the two programs, use **Record signals**, and repeat the two-button workflow. Start with 4–32 cycles for a link check, then restore the specified length to see the event.

| Example | Sampling and length | Event to inspect |
|---|---|---|
| Motor · 2-level DPCC | 20 kHz, 400 cycles | At 10 ms the speed reference rises from 3000 to 3100 rpm. Inspect currents and mechanical speed |
| GFM · inertia droop | 50 kHz, 400 cycles | A +15° grid phase jump at 4 ms. Inspect phase voltages and currents |
| Two grid inverters · 3φ | 10 kHz, 320 cycles | At 10 ms inverter 2's peak current command rises from 1 to 2 A. Compare I0–2, I3–5 and `m_a2` |

**Bring your own circuit**

1. Open a saved project or edit **HIL Simulator → General Circuit**. Check grounds, device polarity, initial conditions, probe ranges, time step and delays. Run **Check** and inspect **I/O map**. The dual-inverter project in `Examples\Two_Grid_Inverters` is a current-control starting point.
2. Edit `void control_step(void)` under **C code**. Map V0–V7, I0–I7 and the compare registers to the correct branches and gates. In the two-inverter example the first bridge uses `m_a, m_b, m_c` and the second uses `m_a2, m_b2, m_c2`. Check the virtual response first.
3. Open **Dual DSP** directly with the current project. Skip **Load example** to retain edits. Select Digital mode and inspect the generated A and B sources. A wraps the editor function with I/O, timing and communications. B implements the exported netlist. Choose up to 11 measurements and one command. Compile and download as above.
4. The digital run length is 1–4096 cycles. At 20 kHz a step at 0.15 s needs at least 3001 cycles. Physical PWM is limited to the supported synchronous Buck at 2, 2.5, 4 or 5 kHz for up to 2 s. The digital mode recreates gates in the model and does not guarantee wall-clock deadlines.
5. Export depends on supported devices, valid I/O, solvable networks, CPU1 RAM and timing. The Windows archive includes `DUAL_DSP.md` and `C2000_Deployment\native` for trusted custom C modules with defined interfaces. Native code runs with CPU privileges. Review it first. Arbitrary CCS projects and browser features such as Digital Twin diagnostics and VPP are outside this export.

## Updates and daily use

- When upgrading from V22.0, finish the run, verify safe outputs, close old tabs and back up projects, targets, native modules, results and `agent_config.json`. Extract the new Windows ZIP into the same project directory, keeping locally modified files safe. The archive omits personal setup. Run **`Restart_DSP_Lab.bat`** and refresh with **Ctrl+F5**. Stop an old instance before changing installation directories.
- For everyday use, bookmark [the local lab](http://127.0.0.1:8765/) or use `Open DSP Lab.url` while the agent is running. Optional `Install_Desktop_Agent.bat` registers startup at Windows sign-in. `Remove_Desktop_Agent.bat` removes that registration. Avoid launching a second copy.

## Troubleshooting

| Symptom | Check |
|---|---|
| Setup closes or appears inactive | Open Command Prompt in the extracted folder. Run `py -3 --version`, `py -3 -m tkinter` and `Setup_DSP.bat`. If only `python` works, try `python C2000_Deployment\setup_dsp.py` and repair the launcher |
| Missing library or compilation failure | Verify `driverlib\f2837xd\driverlib\adc.h`, a compatible EABI `ccs\Release\driverlib.lib` or `driverlib_eabi.lib` and `device_support\f2837xd\common\source\device.c`. Open the latest `C2000_Deployment\builds\Dual_…\controller\tool.log` or `model\tool.log` |
| Wrong version or unreachable local page | Recheck the loopback address and port 8765. After a safe stop, restart from the correct extracted directory. Check for a busy older session |
| Zero or one probe | Test each card separately with no jumpers. Check dock power, A:J1 data cables, onboard emulation and Windows drivers. Close other debuggers. See [TI JTAG troubleshooting](https://software-dl.ti.com/ccs/esd/documents/ccs_debugging_jtag_connectivity_issues.html) |
| IDs visible but target configuration blocked | Check UniFlash DSS, the base target and targetdb. Windows USB enumeration can replace a missing `xds100serial` utility. If automatic binding still fails, use two separate TI target files with **Select by serial number**, each bound to its verified ID. Select both optional fields, save and restart. Manual mode lists configured IDs. USB access is verified during download |
| Download unavailable | Confirm the local service, two distinct assigned probes, a fresh successful build and the wiring confirmation. Check Java compatibility and close competing JTAG sessions |
| SCI timeout, handshake or CRC error | After shutdown check common ground, crossed 62/64, role assignment, program pairing and clock settings. Retry a short run |
| PWM capture or deadline failure | Verify A49 → B75 with power off. Retry the 2 kHz preset. Check actual timing with suitable instrumentation |
| Singular matrix or workspace error | Look for floating nodes, ideal source conflicts and incorrect diode orientation. Simplify the model and check the link map |

## Deployment and scope

GitHub Pages serves the static `index.html`. Publish the README file alongside it and keep existing media. Select the appropriate publishing branch and folder under **Settings → Pages**. Keep the Windows ZIP in the repository root and update both download links if its filename changes. Keep credentials, target files, device IDs, local settings, logs and private projects out of public uploads.

The public simulator and its template-based offline assistant run locally in the browser. The static page blocks network connections and authorizes its inline script by hash. If you edit that script, update the CSP hash. The Windows lab enables local hardware operations through its separate loopback service. Treat any public browser code and release source as visible to readers.

This is a research and teaching platform for controlled bench experiments. Desktop tests exercise selected models and workflow logic. Verify TI compilation, the actual JTAG setup, signal integrity and deadlines on your hardware before relying on a result.

## References

- <https://ieeexplore.ieee.org/document/11597100>
- <https://ieeexplore.ieee.org/document/11517106>
- <https://ieeexplore.ieee.org/document/11535610>
- <https://ieeexplore.ieee.org/document/10981694>
- <https://ieeexplore.ieee.org/document/11260080>

## Earlier updates

**12/11/2026 — Major Update**

- Unified switching-level solver with fully editable demo circuits and hierarchical subsystems.
- Expanded component library with electrical devices, logic blocks, and measurement probes.
- Online controller and plant parameter tuning through a CCS-style Watch Window and configurable component parameters.
- Added a three-phase single-stage Matrix DAB experiment with closed-loop control and online disturbance testing.

**12/14/2026 — Major Update**

- **Digital Twin** — Current-prediction-based fault diagnosis for 2L/3L/5L inverters, with automatic fault synchronization and state correction.
- **SST** — Simplified circuit configuration, global and individual cell references, independent HVDC/LVDC/load steps, and additional HVDC waveforms.
- **C Code** — Explicit control references, gains, and constants with bidirectional parameter synchronization.
- **UI & Guide** — Streamlined settings, improved project compatibility, and updated documentation.

**12/22/2026 — Major Update**

- **Dual-DSP CHIL** — Run the controller and plant model independently on two TI F28379D boards.
- **DSP Deployment** — Compile and download C code directly from the browser without CCS IDE.
- **Physical Oscilloscope** — Capture hardware feedback and compare waveforms with Virtual CHIL.
- **Online Tuning** — Adjust PWM frequency and duty cycle during single-DSP experiments.
- **New Experiments** — Added dual-DSP examples for Buck converters, motor drives, GFM inverters, and parallel grid-connected inverters.
- **Documentation** — Added a detailed [setup guide](#dual-dsp-setup) covering software installation, hardware wiring, configuration, and step-by-step CHIL experiments.
