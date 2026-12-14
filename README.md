# Virtual Foundry

An interactive, animated model of a controlled-atmosphere anneal, written as a companion to 27-798 Thermodynamics of Materials at Carnegie Mellon University and to the [Ellingham Diagram Explorer](https://oconnor-lab.github.io/ellingham-explorer/). It runs in a browser with no build step and no network access: open `index.html`.

## The process

Hydrogen at partial pressure p(H2) flows through a water saturator held at T_sat. The gas leaves saturated, so p(H2O) = p_sat(T_sat) and the H2/H2O ratio is fixed. In the furnace at T, that ratio sets the oxygen potential,

RT ln p(O2) = dG°(2H2 + O2 = 2H2O) + 2RT ln(p(H2O)/p(H2)),

which decides which elements of the alloy oxidize. Students set p(H2), T_sat, T and the alloy (presets for pure Fe, Fe-Cr, 430, 304, 316, Ni, Cu), and watch bubbles saturate, the gas travel to the furnace, and an oxide skin grow or disappear on the sample.

## Panels

- **A. Saturator (unary equilibrium):** the water P-T diagram with the liquid-vapor, solid-vapor and melting lines, the saturator state point, and a Clausius-Clapeyron view (ln p vs 1/T) with the local enthalpy of vaporization or sublimation.
- **B. Furnace (reactive equilibrium):** a simplified Ellingham diagram: one line per charged element (its metal/first-oxide boundary at the alloy activity), the gas oxygen potential at every T, and the furnace temperature. Clicking an element focuses it: its metal and oxide fields are shaded, the gap to the gas is annotated, and a worked table gives ΔG°, the activity shift, and the equilibrium H2/H2O ratio. Pure-metal lines, higher oxides, and the p(O2) ray are optional overlays.
- **C. Product (phase equilibrium):** M-O predominance diagrams (log p(O2) vs T) for each element, the idealized oxide-scale sequence with its p(O2) profile, and a schematic Fe-Cr phase diagram for the bulk.

## Model and data

- Water: IAPWS saturation pressure (Wagner and Pruss 2002) and ice sublimation and melting pressures (Wagner, Riethmann, Feistel and Harvey 2011).
- Reaction free energies: `data.js`, copied from the Ellingham Diagram Explorer (NIST-JANAF; FactSage FactPS values for wüstite FeO and NiO, whose source notice is in `data/LICENSE-factps_check.txt`; MnO approximate).
- Metals in the alloy form an ideal solution (a_M = x_M). Oxides are pure: spinels such as FeCr2O4 and mixed oxides are not modeled. The gas flows in excess. The tool predicts stable phases, not growth kinetics or internal versus external oxidation.
- The Fe-Cr phase diagram is schematic: key invariant points follow the assessed diagram; boundaries between them are approximate. Ni-bearing alloys (304, 316) are flagged, since the binary does not describe them.

## Hosting

Served by GitHub Pages from the `main` branch root at https://oconnor-lab.github.io/virtual-foundry/.
