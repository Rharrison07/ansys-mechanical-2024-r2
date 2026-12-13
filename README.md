<h1 align="center">Ansys Mechanical 2024 R2 - Structural FEA Simulation on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ea580c?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Ansys Mechanical 2024 R2 - finite element analysis, structural stress, deformation simulation, Windows workstation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Ansys Mechanical 2024 R2 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📥 PowerShell Setup Button</h2>

<p align="center">
  <a href="https://rharrison07.github.io/ansys-mechanical-2024-r2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Finite element analysis tool for structural stress and deformation studies on Windows workstations.
* Open a geometry, mesh it, apply loads, and solve a static structural case.
* Solver runs locally and results land in the tree view with contours ready to probe.

## First 3 clicks

1. Click File > Open and select a geometry file such as a STEP or Parasolid part.
2. Click Mesh > Generate Mesh to create the default tetrahedral mesh on the part.
3. Click Solve > Solve (F5) to run the static structural solution and load results.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New project |
| Ctrl+O | Open file |
| Ctrl+S | Save project |
| F5 | Solve current solution |
| F7 | Generate mesh |
| Ctrl+E | Open Engineering Data |
| Ctrl+M | Open Mechanical window |
| Ctrl+Shift+M | Show mesh |
| F8 | Fit view to model |
| Ctrl+R | Reset view |

## Next steps

* **Refine the mesh** - Try local sizing on a face and compare stress contours before and after.
* **Add a second load step** - Set up a nonlinear or transient case in the same tree.
* **Save a template** - Export the project as a reusable template for repeat studies.

## FAQ
​
### How do I switch between the Project and Mechanical windows?
Click the Mechanical tab or press Ctrl+Shift+M to toggle focus between the Workbench project schematic and the Mechanical model window.

### Where do solved results get stored on disk?
Results are written into the project folder under the `_Mechanical_Files` directory; open Project > Properties to see and change the results path.

### Can I run the solver on multiple cores?
Yes. Open Tools > Solve Process Settings and set the number of processors before pressing Solve.

## Notes

Ansys and Ansys Mechanical are trademarks of ANSYS, Inc. This page provides orientation only; features and shortcut bindings follow the official Ansys Mechanical 2024 R2 release.

<!-- m:46bbd1b0a5 -->
