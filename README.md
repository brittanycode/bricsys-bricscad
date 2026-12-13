<h1 align="center">Bricsys Bricscad - DWG CAD Editing and 3D Modeling for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat" alt="Version 2026"></p>

<p align="center"><i>Bricsys Bricscad - DWG editing, 3D modeling, CAD platform, parametric design</i></p>

<p align="center"><img src="./assets/cover.png" alt="Bricsys Bricscad on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Click to Install</h2>

<p align="center">
  <a href="https://brittanycode.github.io/bricsys-bricscad/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Bricsys Bricscad

Bricsys Bricscad is a DWG-based CAD platform from Bricsys for engineers and architects. It opens and edits native DWG files, offers 3D direct modeling, and runs on Windows as a direct alternative to AutoCAD with familiar command-line workflows and a perpetual license option.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 2.5 GHz dual-core | 3.5 GHz quad-core or better |
| RAM | 8 GB | 16 GB or more |
| GPU | 1 GB VRAM, OpenGL 3.3 | 4 GB VRAM, DirectX 11 |
| Storage | 4 GB free disk space | SSD with 10 GB free |
| Display | 1920x1080 | 2560x1440 or dual monitors |

## Recipes

### Recipe 1: Open and clean an imported DWG drawing

Start with a client DWG and strip clutter before you work.

1. Type `OPEN` and select the DWG file to load it.
2. Run `AUDIT` and answer Yes to fix any structural errors found.
3. Type `PURGE` and remove unused layers, blocks, and linetypes.
4. Use `OVERKILL` to delete duplicate overlapping lines and arcs.

**Gotcha:** Purge refuses to remove blocks still referenced by nested xrefs, so detach unused xrefs first.

### Recipe 2: Build a 3D solid from a closed polyline

Extrude a 2D profile into a parametric solid.

1. Draw a closed profile with `PLINE` or `RECTANG`.
2. Switch to a 3D viewport using `VPOINT` or the View Cube.
3. Run `EXTRUDE`, pick the profile, and enter a height value.
4. Apply `FILLETEDGE` to soften the top edges.

**Gotcha:** An open or self-intersecting polyline will not extrude into a solid, check with `LIST` before running `EXTRUDE`.

### Recipe 3: Create and apply a custom dimension style

Standardize dimensions across a drawing set.

1. Type `DIMSTYLE` and click New to clone an existing style.
2. Set arrow size, text height, and precision on the Fit and Primary Units tabs.
3. Save the style with a descriptive name and click Set Current.
4. Run `DIMLINEAR` to test the style on a live dimension.

**Gotcha:** Dimension variables saved in model space do not carry into a layout viewport unless the style is current before annotating.
​
### Recipe 4: Attach an xref and clip its boundary

Reference a site plan without overloading your drawing.

1. Type `XATTACH` and browse to the DWG you want to reference.
2. Insert it at 0,0 with a scale of 1 and confirm the path type.
3. Run `XCLIP`, select the xref, and draw a boundary polygon.
4. Toggle clipping on and off with `XCLIPFRAME` visibility and the Clip options.

**Gotcha:** Changing the source DWG filename or folder breaks the reference path, so keep xrefs in a stable project folder.

### Recipe 5: Set up a paper space layout with a title block

Prepare a drawing sheet for plotting.

1. Right-click the Layout tab and choose New Layout.
2. Insert your title block with `INSERT` at the sheet origin.
3. Run `MVIEW` to create a viewport and set the zoom scale, for example 1:50.
4. Lock the viewport by toggling the padlock icon in the status bar.

**Gotcha:** An unlocked viewport changes scale whenever you zoom in model space inside it, so lock every viewport before plotting.

### Recipe 6: Export a drawing to PDF for review

Produce a plot-ready PDF from a layout.

1. Type `PLOT` and choose the layout or Window selection.
2. Pick the DWG To PDF plotter from the printer list.
3. Set paper size, plot style table, and plot scale to fit.
4. Enable Plot to file, name the PDF, and click OK.

**Gotcha:** If lineweights look too heavy, check that the plot style table (CTB or STB) matches the one the drawing was authored with.
​
## FAQ

### How do I migrate settings from AutoCAD into Bricscad?

Use the Settings dialog under Tools to import a profile, or copy your PGP alias file into the support path. Command aliases and most Sysvars map predictably, but verify custom menus after importing.

### Can Bricscad open drawings saved by newer AutoCAD versions?

Bricscad reads and writes DWG in several format versions, selectable on Save As. Open the File Compatibility settings to control the default save version and avoid downgrading files you send to newer releases.

### Does Bricscad support LISP and VBA automation?

It supports LISP, VBA, .NET, and BRX (its C++ API). Load LISP routines with the APPLOAD command, and check the Automation section of the Tools menu to confirm VBA modules installed correctly.
​
### How do I switch between the ribbon and the classic menu bar?

Type `RIBBONCLOSE` or `RIBBON` to toggle the ribbon, and set `MENUBAR` to 1 to show the classic pull-down menus. The workspace can be saved per profile so both layouts stay available.
​
## Notes

Bricsys Bricscad is a registered trademark of Bricsys NV. Windows is a trademark of Microsoft Corporation. All product names and logos referenced belong to their respective owners. This page provides setup guidance and recipe examples only.

<!-- m:df6bb241f6 -->
