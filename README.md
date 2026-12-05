# Ideal Gas Simulator 2026-12

An interactive single-file simulation of a gas inside a piston-driven cylinder, showing the coupled evolution of **temperature** and **pressure** simultaneously during compression, hold, and release.

## Running the Simulation

No build step or local server is required — double-click [`index.html`](index.html) to open it directly in any modern web browser.

## Features

- **Five Selectable Gases:** Choose between **Helium (He)**, **Argon (Ar)**, **Nitrogen (N₂)**, **Methane (CH₄)**, and **Carbon Dioxide (CO₂)**, each using its real molar mass `M` and 3-D heat-capacity ratio `γ`.
- **Adjustable Amount (`n`), Volume (`V_max`), and Temperature (`T₀`):**
  - Vary `n` from `0.001` to `10 mol` and full expanded cylinder volume `V_max` from `0.05` to `100 L` using logarithmic sliders or typed numeric inputs.
  - Displays the universal gas constant `R = 8.3145 L·kPa/(mol·K) [= J/(mol·K)]` and active gas properties (`M`, `γ`, `f`) live.
  - Changes apply immediately without resetting temperature, scaling the visual particle count (`25–350` macro-particles) and auto-ranging the pressure brightness legend and `P–V` axes.
- **Simultaneous T & P Cylinder Visualization:** Inside the cylinder, **colour** maps to temperature (blue cold → red hot) and **brightness** maps to pressure, with live numerical readouts (`T`, `P`, `V`, gas species, `n`, `γ`), side legend bars, and heat-flow arrows when walls conduct.
- **Two Switchable Physics Models:**
  - **Particles:** 2-D hard-disk molecular dynamics with molar-mass speed scaling (`v ∝ √(T/M)`) and an energy-conserving internal/out-of-plane degree-of-freedom reservoir so both models match real 3-D `γ`.
  - **Continuum:** Ideal-gas thermodynamic model (`PV = nRT`) with no individual particles.
- **Insulated vs. Conducting Walls:** Switch between adiabatic (insulated) walls and conducting walls with adjustable thermal conductance (the hook for future realistic wall materials with finite conductivity and heat capacity).
- **Flexible Piston Controls:** Drag the piston directly, use the volume slider, or run preset compress → hold → release cycles with adjustable depth, hold duration, speed limit, and repeat mode.
- **Live Graphs:** `T(t)`, `P(t)`, `V(t)`, and a `P–V` diagram with dynamic reference isotherm (`T₀`) and adiabat (`PV^γ = const`) curves.
- **Automated Validation Tab:** Headless checks against the ideal gas law (`PV = nRT` across gases, `n`, and `V_max`), adiabatic compression across monatomic (He, γ = 1.67), diatomic (N₂, γ = 1.40), and polyatomic (CO₂, γ = 1.29) gases, isothermal compression (`PV = const`), total energy conservation, and the first law of thermodynamics (`ΔU = −∫P dV`).

## Model Notes

Each gas uses its real 3-D heat-capacity ratio (`γ = 1.67` for He/Ar, `1.40` for N₂, `1.31` for CH₄, `1.29` for CO₂) and molar mass `M`. In particle mode, macro-particles move in a 2-D cross-section of the cylinder and exchange energy with an internal/out-of-plane degree-of-freedom reservoir (`f_extra = 2/(γ−1) − 2`) so adiabatic heating, heat capacity, and pressure agree quantitatively with 3-D ideal-gas theory.

## Credits & AI Provenance

This project separates **human authorship and legal ownership** from **AI tool and model provenance**.

- **Author & Copyright Holder:** **James E. Mitchell** — *Concept, Domain Director* (project concept, thermodynamic direction, scope, review, and copyright stewardship).
- **AI Tool & Model Provenance:** **Google Antigravity** (*Claude Sonnet 5.5*) — physics engine, overall layout, page design, visualization, automated validation suite, and coding.
- **Third-Party Libraries:** None. Pure vanilla HTML, CSS, and JavaScript (HTML5 Canvas 2D API) with zero external dependencies.
- **Repository:** [https://github.com/Aengineerdu/Ideal-Gas-Simulator-2026-12](https://github.com/Aengineerdu/Ideal-Gas-Simulator-2026-12)
- **License:** [MIT License](LICENSE) — © 2026 James E. Mitchell. Only the human author appears in `LICENSE`, as AI systems are tools and cannot hold copyright or act as legal licensors.
- **Contact:** [mitcheje@drexel.edu](mailto:mitcheje@drexel.edu)
