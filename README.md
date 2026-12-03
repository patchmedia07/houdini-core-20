<h1 align="center">Houdini Core 20 - Procedural 3D Animation and VFX Software for Windows 10/11</h1>

<p align="center"><i>Houdini Core 20 is a node-based toolkit for building 3D models, simulations, and effects procedurally. It is made by SideFX and is used mostly by visual effects artists, technical directors, and game studios who need scenes that can be rebuilt and adjusted rather than sculpted by hand.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-1f6feb?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Houdini Core 20 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://patchmedia07.github.io/houdini-core-20/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Houdini Core 20

Houdini Core 20 is a procedural 3D animation and visual effects application from SideFX. Unlike modeling tools where every shape is pushed and pulled directly, Houdini describes geometry as a network of nodes, so a model is a recipe that can be re-cooked at any resolution or with any parameter changed. It also includes Pyro FX for smoke and fire, the Karma renderer, and VEX, a small scripting language for writing custom operators.

The program was built for film and game production pipelines, where shots are revised constantly and assets must survive many rounds of notes. On Windows it works with common interchange formats such as Alembic, FBX, USD, and OpenEXR, and it usually sits alongside a compositor, a game engine, or a separate render farm rather than replacing them. Scenes are saved as .hip files, and the bundled tools handle everything from modeling to final frames.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 21H2 or later) | Windows 11 64-bit |
| CPU | Quad-core Intel or AMD, SSE4.2 capable | 8-core or higher Intel Xeon or AMD Ryzen |
| RAM | 16 GB | 32 GB or more |
| GPU | 4 GB VRAM, OpenGL 4.0 support | 8 GB VRAM or more, recent NVIDIA or AMD driver |
| Storage | 20 GB free for installation | SSD with 100 GB or more for caches and caches |
| Simulation | Single machine, no license server required for local use | Dedicated cache drive and a separate render node |

## What It Does

* Builds models by connecting nodes into a network that can be re-evaluated with new parameters at any time.
* Simulates smoke, fire, and explosions through the Pyro FX toolset inside the SOP and DOP contexts.
* Renders final frames with Karma, a renderer built around the USD scene description format.
* Runs VEX scripts to create custom geometry operators, shaders, and simulation behaviors.
* Imports and exports Alembic, FBX, USD, and OBJ files to move assets between Houdini and other applications.
* Stores caches on disk so a heavy simulation can be replayed without recomputing it.
* Exposes parameters on a node network through digital assets, giving artists a simplified control panel.

## Why It's Useful

If you have ever modeled a detailed city block and then been asked to make every building one floor taller, you know the pain of manual editing. In Houdini the buildings are a rule, and raising the floor count is a single number. This is the main reason studios reach for it on shots that go through many revisions, because the scene can be regenerated instead of rebuilt.

Simulation work is where it saves the most time in practice. A Pyro FX setup that produces one convincing explosion can be re-cooked with different wind, fuel, or scale values without starting over. Caches let you scrub through a finished smoke plume in real time, which turns a review session from a waiting game into an actual conversation about the shot.

It is also a useful second tool on a Windows machine that already has a modeler and a compositor. Assets can be passed to Houdini for effects work, simulated, exported as USD or Alembic, and handed back, so you do not have to move your whole pipeline to get one piece of the job done.

## Getting Started

1. Download the Houdini Core 20 installer from the SideFX website and run it, accepting the default install location so the bundled tools are found later.
2. Launch Houdini Core 20 from the Start menu, then open the File > New menu and choose a scene template such as Empty or Geometry.
3. In the network editor at the bottom, press Tab and add a Box node, then a Transform node, and connect them to see how nodes pass geometry.
4. Open Edit > Preferences > Rendering and point the cache directory to a fast drive with plenty of free space.
5. Switch to the Render menu and choose Karma to render a single test frame of your box, then look at the render view to confirm the pipeline works.
6. Save the scene with File > Save As and name it with a .hip extension for your first procedural test file.

## Common Tasks

**Make a simple procedural model.** Add a Box node in the geometry network, follow it with a Copy and Transform node, and vary the count parameter to duplicate the shape in a grid. Changing the box size updates every copy at once.

**Simulate a smoke plume.** Switch to the DOP context, drop a Pyro Solver, and connect a volume source shaped with a Sphere node. Press Play on the timeline and watch the smoke evolve; write the result to disk with a File cache node when it looks right.

**Render a beauty frame in Karma.** Open the Display options for your geometry, choose Karma as the renderer, and add a Camera and a Light. Click the Render button in the render view to see the frame and adjust exposure before committing to a sequence.

**Export an asset for another program.** Select the final node in your chain and add a File Cache node, then set its output path and format to Alembic. Click Save to Disk and load that file in your compositor or engine.

## FAQ

### What is the difference between Houdini Core and Houdini FX?

Houdini Core includes most modeling, animation, and rendering tools but omits the full effects and simulation toolset that Houdini FX provides. Core is aimed at artists who mostly model, animate, or light, while FX adds the full Pyro and fluid simulation environments.

### Does Houdini Core 20 require a license server on Windows?

A local install can run with a standalone license that does not need a server on your machine. Studios that share licenses across workstations typically run the SideFX License Server on a separate host and point each install at it.

### Can Houdini Core 20 open files from other 3D programs?

Yes, it imports and exports common interchange formats including Alembic, FBX, USD, and OBJ. The USD and Alembic paths are the most reliable for moving full scenes and simulated geometry between applications.

### How much disk space does a typical simulation cache need?

It depends entirely on the resolution and length of the sim, and a heavy Pyro sequence can easily reach hundreds of gigabytes. Point the cache directory at a dedicated drive and use the cache manager to purge older sims when space runs low.

## Notes

Houdini, Pyro FX, Karma, and VEX are trademarks or registered trademarks of SideFX Software Inc. This page describes Houdini Core 20 for Windows 10/11 and is not affiliated with SideFX. Feature sets and system requirements are subject to change with new releases.