# Router-Table-Fusion360
Parametric router table and bit simulation engine for Autodesk® Fusion 360™ featuring rigid-body kinematics, real-time live preview, and collision-aware profiling.
---

## Key Features

* **500+ Master Tool Library:** Instant access to comprehensive presets across Straight, Trim, Edge-Forming, Joinery, Grooving, and Architectural Molding profiles[cite: 2].
* **Rigid-Body Kinematics:** Accurately models rotational physics, tool clearances, and modular Top/Bottom guide bearings[cite: 1, 2, 3].
* **Spindle Tilt Matrix:** Supports bi-directional angular tilting ($\pm 45^\circ$) with rotational transformation mathematics[cite: 1, 2, 3].
* **Live Viewport Preview:** Native `executePreview` integration renders cuts dynamically in real time as parameters are tuned[cite: 2, 3].
* **Hardware Collision Detection:** Automated spatial checks flag impossible cuts and prevent tool/hardware interference with the workpiece[cite: 2, 3].
* **Smart Planar Referencing:** Derives virtual intersection paths from simple Table and Fence planar face selections[cite: 2, 3].

---
## Getting the Add-in
**Router Table** is available exclusively on the [Autodesk App Store](https://apps.autodesk.com).
---

## Installation

1. Download the latest release from the [Releases](../../releases) tab.
2. Open **Autodesk Fusion 360** and press `Shift + S` to open the **Scripts and Add-Ins** dialog[cite: 3].
3. Select the **Add-Ins** tab and click the **Create / Edit** folder button[cite: 3].
4. Copy the `RouterProfileSubtractor` directory into your Fusion 360 `AddIns` folder[cite: 3]:
   * **Windows:** `%appdata%\Autodesk\Autodesk Fusion 360\API\AddIns\`[cite: 3]
   * **macOS:** `~/Library/Application Support/Autodesk/Autodesk Fusion 360/API/AddIns/`
5. Highlight **Router Table**, check **Run on Startup**, and click **Run**[cite: 3].
6. The command button **Router** will appear pinned under the **Solid > Modify** toolbar ribbon[cite: 1, 2, 3].

---

## Usage

1. Click the **Router** tool in the **Solid > Modify** ribbon[cite: 2, 3].
2. Select your **Table Face** (the planar face resting flat on the table)[cite: 2, 3].
3. Select your **Fence Face** (the planar face riding against the fence)[cite: 2, 3].
4. Choose a bit category and profile from the master library, or enable **Manual Parameter Override** for custom dimensions[cite: 2].
5. Adjust height, fence depth, tilt, or cut length while viewing the live preview[cite: 2, 3].
6. Click **OK** to execute the subtractive sweep[cite: 2, 3].

---

## License & Intellectual Property

Copyright © 2026 **Adam Jacob Drabek**. All Rights Reserved[cite: 1, 2, 3].

This software is distributed under a proprietary End-User License Agreement. Reverse engineering, unauthorized redistribution, decompilation, and commercial resale are strictly prohibited[cite: 1, 2, 3].

For full terms and conditions, see the [End-User License Agreement (LICENSE.txt)](./LICENSE.txt)[cite: 1].

---

## Support & Commercial Inquiries

For licensing, commercial questions, or technical support, contact:
* **Author:** Adam Jacob Drabek[cite: 1, 2, 3]
* **Email:** [drabekaj@gmail.com](mailto:drabekaj@gmail.com)[cite: 1]
