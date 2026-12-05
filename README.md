# Ideal Gas Simulator 2026-12

An interactive single-file simulation of a gas inside a piston-driven cylinder, showing the coupled evolution of **temperature** and **pressure** simultaneously during compression, hold, and release.

## Running the Simulation

No build step or local server is required — double-click [`index.html`](index.html) to open it directly in any modern web browser.

## Features

- **Simultaneous T & P Cylinder Visualization:** Inside the cylinder, **colour** maps to temperature (blue cold → red hot) and **brightness** maps to pressure, with live numerical readouts (`T`, `P`, `V`), side legend bars, and heat-flow arrows when walls conduct.
- **Two Switchable Physics Models:**
  - **Particles:** 2-D hard-disk molecular dynamics colliding with the cylinder walls and moving piston.
  - **Continuum:** Ideal-gas thermodynamic model (`PV = NkT`) with no individual particles.
- **Insulated vs. Conducting Walls:** Switch between adiabatic (insulated) walls and conducting walls with adjustable thermal conductance (the hook for future realistic wall materials with finite conductivity and heat capacity).
- **Flexible Piston Controls:** Drag the piston directly, use the volume slider, or run preset compress → hold → release cycles with adjustable depth, hold duration, speed limit, and repeat mode.
- **Live Graphs:** `T(t)`, `P(t)`, `V(t)`, and a `P–V` diagram with reference isotherm (300 K) and adiabat (γ = 2) curves.
- **Automated Validation Tab:** Headless checks against the ideal gas law, adiabatic compression (`PV² = const`, `TV = const`), isothermal compression (`PV = const`), kinetic energy conservation, and the first law of thermodynamics (`ΔU = −∫P dA`).

## Model Notes

The simulation models a **2-D monatomic ideal gas** (two degrees of freedom, heat-capacity ratio γ = 2). Physics runs in reduced units and is scaled to familiar display units (`300 K`, `101.3 kPa`, `1.00 L`) at the initial state.

## Credits & AI Provenance

This project separates **human authorship and legal ownership** from **AI tool and model provenance**.

- **Author & Copyright Holder:** **James E. Mitchell** — *Concept, Domain Director* (project concept, thermodynamic direction, scope, review, and copyright stewardship).
- **AI Tool & Model Provenance:** **Google Antigravity** (*Claude Sonnet 5.5*) — physics engine, overall layout, page design, visualization, automated validation suite, and coding.
- **Third-Party Libraries:** None. Pure vanilla HTML, CSS, and JavaScript (HTML5 Canvas 2D API) with zero external dependencies.
- **Repository:** [https://github.com/Aengineerdu/Ideal-Gas-Simulator-2026-12](https://github.com/Aengineerdu/Ideal-Gas-Simulator-2026-12)
- **License:** [MIT License](LICENSE) — © 2026 James E. Mitchell. Only the human author appears in `LICENSE`, as AI systems are tools and cannot hold copyright or act as legal licensors.
- **Contact:** [mitcheje@drexel.edu](mailto:mitcheje@drexel.edu)
