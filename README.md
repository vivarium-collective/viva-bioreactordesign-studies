# viva-bioreactordesign-studies

> **[Open the read-only workbench](https://vivaworkbench.org/app/?data=https%3A%2F%2Fvivarium-collective.github.io%2Fviva-bioreactordesign-studies%2Fworkbench)** to browse this workspace's composites, studies, and results in your browser — or run it locally with `vivarium-workbench serve --workspace .`.

Studies and investigations built on [viva-bioreactordesign](https://github.com/vivarium-collective/viva-bioreactordesign)
(the [BioReactorDesign](https://github.com/jacksonwalker/BioReactorDesign) / BiRD
bioreactor engine). The simulator is the standalone **engine-provider** package
`viva_bioreactordesign` (imported elsewhere as `pbg_bioreactordesign` via the
back-compat shim), which lives in the viva-bioreactordesign repo; this workspace
holds only the **investigation content** and pins the simulator per study for
reproducibility.

This is the studies half of the viva-bioreactordesign sim/studies split (the same
inversion as `viva-munk` / `viva-munk-studies` and `viva-cpm` / `viva-cpm-studies`).
The simulator package stays in viva-bioreactordesign so its downstream consumers
(v2ecoli, sms-ecoli, v2e-invest) keep importing it unchanged.

## Investigation

### `bird-transport`

The biomass-as-input transport refactor for cell–engine coupling (the reactor side
of the cell/reactor substitutability contract that feeds the v2ecoli
multiscale-bioprocess mbp-03 coupling study). Four studies:

| Study | What it shows |
|---|---|
| `bird-01-transport-process` | The `BiRDTransportProcess` split: shared gas–liquid transport physics as a reusable process taking biomass as input |
| `bird-02-closed-loop-liveness` | Closed-loop liveness of the coupled reactor+cell composite at impactful biomass density |
| `bird-03-coupling-interval` | Tunability of the reactor↔cell coupling interval |
| `bird-04-reactor-geometry` | Reactor geometry sensitivity |

Each `study.yaml` pins the simulator under `simulator: {package: viva-bioreactordesign, ref: "0.1.0", registry: git}`
and cites a composite shipped by the pinned `viva_bioreactordesign`
(`viva_bioreactordesign.composites.reactor`, `…coupled_reactor_cell`).

## Run / browse

```bash
uv sync                                   # installs the pinned viva-bioreactordesign + workbench + discovery-engine
vivarium-workbench serve --workspace .    # browse the investigation, studies, and results
```

The composite specs resolve and build from the pinned install; running the full
CFD reactor additionally invokes the OpenFOAM/BiRD solver (see the viva-bioreactordesign
repo). A read-only dashboard + investigation reports are published to GitHub Pages
by `.github/workflows/publish-dashboard.yml` / `publish-reports.yml`.

## Relationship to the simulator

`viva_bioreactordesign` (and its `pbg_bioreactordesign` shim) is kept 100% intact in
[viva-bioreactordesign](https://github.com/vivarium-collective/viva-bioreactordesign);
only this investigation moved here. viva-bioreactordesign stays the engine-provider;
this workspace *uses* it, pinned per study.
