<h1 align="center">Hexagon Edgecam - CAM Toolpath Generation on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0891b2?style=flat" alt="Release 2026"></p>

<p align="center"><i>Hexagon Edgecam - CAM software, CNC toolpath, milling and turning, post-processor, wire EDM</i></p>

<p align="center"><img src="./assets/cover.png" alt="Hexagon Edgecam on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://arslaneugene35.github.io/hexagon-edgecam/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Hexagon Edgecam

Hexagon Edgecam is computer-aided manufacturing software from Hexagon AB for generating milling, turning, and wire EDM toolpaths, running machine simulation, and producing post-processed NC code for CNC machines on Windows desktop workstations.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core 2.5 GHz | Six-core 3.0 GHz or higher |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable, 2 GB VRAM | Discrete workstation GPU, 4 GB VRAM |
| Storage | 20 GB free on SSD | 50 GB free on NVMe SSD |
| Post-processor | Generic ISO post included | Machine-specific post from Hexagon library |

## Recipes

### Recipe N: Create a 2.5D milling cycle from a solid model

Generate roughing and finishing passes for a prismatic part.

1. Open your part with File > Open and load the Parasolid or STEP model.
2. Switch to the Milling environment and pick the stock from the Strategies tab.
3. Choose Roughing, select the feature faces, and set stepover and depth of cut.
4. Add a Finishing cycle on the same feature and confirm tool selection.

**Gotcha:** Feature recognition misses faces hidden under fillets, so check the highlighted set before accepting.

### Recipe N: Post-process a toolpath to machine-ready G-code

Convert internal toolpath data into NC code for a specific controller.

1. Select the machine in the Machine tab so the correct post is attached.
2. Open the Post Processor dialog from the Code Generator options.
3. Set output file path, units, and any coolant or tool-change flags.
4. Click Generate and inspect the resulting G-code in the viewer.

**Gotcha:** A mismatched post produces coordinates that simulate fine but fail at the controller, so verify the machine name first.

### Recipe N: Simulate a job and catch collisions before the machine runs
​
Run a full stock-removal simulation with machine kinematics.

1. Open the Simulation tab and enable Machine Simulation.
2. Load the machine model and confirm the tool assembly in the holder list.
3. Start the simulation and watch the timeline for collisions or rapid moves.
4. Review the collision report and adjust the offending operation.

**Gotcha:** Holder geometry is only as accurate as the model you imported, so an outdated holder may hide a real crash.
​
### Recipe N: Build a turning cycle with roughing and threading

Program a turned shaft including a thread pass.

1. Create a new Turning document and define the stock diameter and length.
2. Select Roughing, pick the profile, and set feed and depth per pass.
3. Add a Thread cycle, choose the thread standard, and set pitch and depth.
4. Sequence operations in the Operation Manager and regenerate.

**Gotcha:** Thread depth defaults assume a specific tool nose radius, so update it to match the insert you actually load.

### Recipe N: Generate a wire EDM contour with multiple passes

Create skim and rough cuts for a hardened die plate.

1. Switch to the Wire EDM environment and import the profile geometry.
2. Select the wire start point and define the lead-in and lead-out.
3. Set the pass schedule: rough cut plus the required number of skims.
4. Assign offsets and power settings per pass, then generate the toolpath.

**Gotcha:** Wrong offset direction on skims cuts the part undersize, so preview the offset side before posting.

### Recipe N: Save and reuse a machining sequence as a template

Apply a proven operation set to a new but similar part.
​
1. Build and verify the sequence on your reference part.
2. Select the operations in the Operation Manager and save them as a template.
3. Open the new part and import the template from the same menu.
4. Remap features and tools to the new geometry, then regenerate.

**Gotcha:** Template tool IDs do not remap automatically if the new tool library uses different numbering.

## FAQ

### How do I add a custom post-processor to Hexagon Edgecam?

Place the post file in the post-processor directory configured under Code Generator options, then restart Edgecam so the machine list refreshes and the new post appears.

### Can Hexagon Edgecam import native CAD formats like SolidWorks or NX?

Edgecam reads several native and neutral formats through its CAD import filters. Check which translators are licensed on your installation, since some formats require an add-on module.

### Why does my simulated toolpath differ from the posted G-code?

Simulation uses the internal toolpath and machine model, while the post applies controller-specific rules. Differences usually trace to arc output, feed modes, or tool-change blocks in the post.

### How do I transfer a licensed Edgecam seat to another workstation?

Deactivate the license through the licensing utility on the old machine, then activate it on the new one using the same entitlement. Contact your reseller if the seat is locked to hardware.

## Notes

Hexagon Edgecam is a trademark of Hexagon AB. Feature names, dialogs, and file formats referenced here reflect the Windows desktop product; confirm specifics against the documentation for your installed release and post-processor version.

<!-- m:3ef1c5ce97 -->

