# SiFloStudio

![SiFloStudio dashboard](docs/dashboard.jpg)

A browser-based research workbench for VLSI physical design: synthesis, static timing, simulation, floorplanning, placement, global routing and quality-of-results, with figures, experiments and reports you can export. It runs fully in your browser. Nothing is uploaded.

**Live app: [fahim6285.github.io/siflostudio](https://fahim6285.github.io/siflostudio/)** (Chrome, Edge, Firefox or Safari; nothing to install)

Free and open source (MIT). Made by [Fahimuddin Shaik](https://github.com/fahim6285) for PhD scholars, faculty and students who want to try ideas quickly and see how every number is worked out.

## What you can do

- **Dashboard:** pick a design, a cell library, a placement and a clock, press Run, and read area, wirelength, critical path, slack, power, congestion and rule checks.
- **Synthesis, Timing, Simulation:** map a netlist to a cell library, time it across corners, and run logic simulation.
- **Floorplan:** simulated annealing and other methods on MCNC and GSRC benchmarks, with dead space, wirelength and a move-choice view for RL-guided methods.
- **Placement and Routing:** electrostatic placement, global routing, congestion maps.
- **Figures, Workbench, Experiments, Compare runs, Reports:** repeat over seeds, compare runs, write your own method in the Workbench, and export figures, tables and reports.
- **Bring your own:** load your own placed design (gate-level netlist and DEF) or floorplan files (`.blocks`, `.nets`, `.pl`).

![Floorplanning](docs/floorplan.jpg)

![Static timing](docs/timing.jpg)

## Run it on your computer

1. Download this repository (Code, then Download ZIP) and unzip it.
2. In that folder run `python3 -m http.server 8000`, then open `http://localhost:8000` in Chrome, Edge or Firefox.

## What is inside

```
index.html            the app (page, tools and methods)
libs1-3.js            cell libraries, stored compressed in three parts
designs1-3.js         benchmark designs, stored compressed in three parts
DATA-LICENSES.md      third-party libraries and benchmarks, with their licences
```

## Important

These are **research estimates, not tape-out sign-off**. Timing, power and routing are simplified models. Checks against other tools are described inside the app (Reports).

## Suggestions welcome

Ideas, bug reports and requests are welcome. Please open a [Discussion](https://github.com/fahim6285/siflostudio/discussions) or an issue.

## Licence

[LICENSE](LICENSE) (MIT) covers the code. Cell libraries and benchmarks keep their own licences: see [DATA-LICENSES.md](DATA-LICENSES.md) and [DISCLAIMER.md](DISCLAIMER.md).
