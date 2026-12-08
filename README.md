# Computational Electrocatalysis Tutorials

These 17 Jupyter notebooks teach computational electrocatalysis through worked examples. They cover atomistic model construction, scientific visualization, adsorption thermochemistry, the computational hydrogen electrode (CHE), scaling relations, activity volcanoes, machine-learning potentials, interfacial molecular dynamics, solvated-jellium DFT, and microkinetics.

The main example is the oxygen reduction reaction (ORR). The catalyst models include Pt surfaces, Pt–Ni alloys, metal–nitrogen–carbon sites, and iron phthalocyanine (FePc). Each notebook includes background, executable cells, a summary, and references.

## Tutorials

Follow the numbered sequence for the full course. To use one notebook on its own, check its prerequisites in the table below.

### 1. Scientific-computing foundations

- **1.1** [Start with Colab, Python, and ASE](1.1_Introduction_Colab_Python_ASE.ipynb) — Colab and Python fundamentals, molecular structures, geometry optimization, potential-energy scans, and vibrations.
- **1.2** [Build Periodic Atomistic Models](1.2_Creating_Models.ipynb) — Bulk crystals, surfaces, alloys, two-dimensional materials, nanotubes, and nanoribbons.
- **1.3** [Render Electrocatalyst Models](1.3_Rendering_Models.ipynb) — Interactive and publication-quality rendering of catalyst structures and ORR pathways.
- **1.4** [Choose Colors for Scientific Figures](1.4_Plotting_Figures.ipynb) — Perceptual colormaps, colorblind-safe palettes, accessibility simulations, and grayscale checks.

### 2. Adsorption thermodynamics and activity

- **2.1** [Calculate Adsorption Energies](2.1_Adsorption_energy.ipynb) — Molecular references, surface adsorption, vibrational corrections, and adsorption free energies.
- **2.2** [Build ORR Free Energy Diagrams](2.2_Free_energy_diagram.ipynb) — CHE free-energy diagrams, limiting potentials, overpotentials, and comparison with literature DFT data.
- **2.3** [Free Energy Diagrams: Ideal Models and Literature Catalysts](2.3_Free_energy_diagram_literature.ipynb) — Ideal, scaling-constrained, Pt(111), FePc, and CoPc ORR landscapes.
- **2.4** [Explore Scaling Relations in Oxygen Electrocatalysis](2.4_Scaling_relations.ipynb) — Compare O, OH, and OOH adsorption energies on metal surfaces and fit the scaling relations.
- **2.5** [Build an ORR Activity Volcano](2.5_Activity_volcano.ipynb) — Theoretical volcano construction, literature-data corrections, and ensemble uncertainty.
- **2.6** [Map OH Binding Energies on Pt–Ni Alloys](2.6_Pt_skin_on_alloy.ipynb) — UMA calculations of pure-surface references and alloy binding-energy distributions.
- **2.7** [Predominance Diagrams and Electrochemical Surface Coverage](2.7_Predominance_diagram_and_coverage.ipynb) — Construct predominance diagrams and examine electrochemical surface coverage.

### 3. Machine-learning molecular dynamics

- **3.1** [Strain at a Pt–OH–H₂O Interface](3.1_Pt-2D_spookynet.ipynb) — Constrained NVT dynamics and structural, chemical, and thermal trajectory checks.
- **3.2** [Visualizing Pt–Water Molecular Dynamics with MACE](3.2_Pt-water_MACE_MD.ipynb) — MACE-based Pt–water dynamics and animated trajectory rendering.

### 4. Catalyst effects, reaction barriers, and kinetics

- **4.1** [Structure and Electronic Effects in Oxygen Electrocatalysis](4.1_Effects_in_electrocatalysis.ipynb) — Electronic, facet, strain, curvature, ligand, and coordination effects on OH binding.
- **4.2** [Constant Potential Method using Solvated Jellium](4.2_Constant_potential_simulation.ipynb) — Use solvated jellium to estimate the electrode potential of a Pt(111) interface at fixed charge.
- **4.3** [Estimate a Proton Transfer Barrier with SJM–NEB](4.3_Nudged_elastic_band_simulation.ipynb) — Use four images from an optimized NEB path to estimate the proton-transfer barrier at constant potential.
- **4.4** [Microkinetic Modeling of ORR on FePc](4.4_Microkinetic_modeling.ipynb) — Steady-state coverages, kinetic current, RDE transport, and interactive sensitivity analysis.

## Setup

### Local Linux or WSL

Run these commands from the repository directory.

```bash
conda env create -f environment.yml
conda activate electrocatalysis-notebooks
jupyter lab
```

If you already have an environment with that name, update it with `conda env update -n electrocatalysis-notebooks -f environment.yml`. Open a notebook and run its cells from top to bottom. The installation cell automatically skips package installation locally. Notebooks that use files keep downloads in `input/` and generated files in `output/`, relative to the notebook's working directory.

The local environment includes CPU PyTorch, SpookyNet, MACE, TBLite, POV-Ray, and GPAW with the SJM extension and PAW datasets. Use Colab for the UMA notebooks (2.2, 2.4, and 2.6). MACE requires `e3nn=0.4.4`, while FAIR-Chem requires `e3nn>=0.5`. [MACE package](https://anaconda.org/conda-forge/pymace) · [FAIR-Chem package](https://anaconda.org/conda-forge/fairchem-core)

### Google Colab

Open [Google Colab](https://colab.research.google.com/), choose **File → Open notebook**, and use the **GitHub** tab to select a notebook from `doublelayer/ElectrocatalysisNotebooks`. You can also upload a local `.ipynb` file. Select a CPU runtime and run the notebook from the top. The installation cell detects Colab and installs the packages for that notebook. Start a fresh runtime when switching between UMA and MACE so each notebook can install its own dependencies.

Downloaded files and generated results live in the Colab runtime. Download any results you want to keep before the session ends. [Colab FAQ](https://research.google.com/colaboratory/faq.html)

## Prerequisites and runtimes

Wall-clock times are in HH:MM:SS. They include kernel startup and execution on one numerical thread with previously downloaded inputs available. In Colab, package installation adds to the startup time.

| Notebook | Prerequisites | Full-run time | Data and principal output |
| --- | --- | --- | --- |
| 1.1 | No quantum chemistry required; basic Python is helpful but not assumed. | 00:00:19 | Downloads periodic-table data and may query public molecular databases; produces optimized molecules, energy profiles, a fitted vibration, and structure/data files. |
| 1.2 | Notebook 1.1 or familiarity with Python and ASE `Atoms`. | 00:00:05 | Downloads selected CIF files; produces periodic models and a lattice-parameter comparison. |
| 1.3 | ASE model construction and optimization from 1.1–1.2. | 00:01:47 | Downloads CIF/XYZ structures and writes rendering files; produces interactive structures, static images, an APNG, and an ORR mechanism render. |
| 1.4 | Basic NumPy and Matplotlib; Notebook 1.1 is sufficient. | 00:00:03 | No scientific dataset required; produces palette comparisons, color wheels, accessibility simulations, and grayscale checks. |
| 2.1 | ASE structures, calculators, constraints, and optimization. | 00:02:07 | Writes vibration trajectories and GIFs; produces reference energies, vibrational modes, thermochemical terms, and an adsorption free energy. |
| 2.2 | Notebook 2.1 or familiarity with adsorption energies and ORR intermediates. | 00:04:56 | Requires a large UMA checkpoint and BEEF-vdW ASE databases; produces ORR free-energy diagrams from two data sources. |
| 2.3 | CHE concepts from Notebook 2.2. | 00:00:05 | Uses values transcribed from cited literature; produces comparable idealized and literature free-energy diagrams. |
| 2.4 | Notebooks 2.1–2.3 or equivalent adsorption-free-energy knowledge. | 00:17:21 | Requires the UMA checkpoint and produces adsorption energies and scaling-relation fits. |
| 2.5 | Scaling relations, limiting potentials, and adsorption-energy corrections. | 00:00:03 | Downloads BEEF-vdW databases; produces a theoretical volcano, a corrected catalyst dataset, and uncertainty-aware points. |
| 2.6 | Adsorption energies, scaling relations, and activity descriptors. | 00:17:50 | Requires UMA and writes one trajectory per alloy configuration; produces OH binding-energy distributions for three subsurface Pt–Ni compositions. |
| 2.7 | CHE and adsorption free energies. | 00:00:07 | Produces predominance and coverage diagrams. |
| 3.1 | ASE structures and constraints, MD ensembles, and NumPy. | 00:07:53 | Requires a pretrained SpookyNet model and Pt–OH–H₂O input; produces an NVT trajectory and structural/species diagnostics. |
| 3.2 | Notebook 3.1 or familiarity with ASE MD and trajectories. | 00:03:12 | Requires a Pt–water structure and MACE model; writes a trajectory, image frames, and an animated GIF. |
| 4.1 | Adsorption energies, activity descriptors, and regression concepts. | 00:04:29 | Uses TBLite and the shared GFN1 parameter file; produces six structure–property plots for OH adsorption. |
| 4.2 | ASE slab construction; basic DFT and implicit solvation concepts; GPAW, libxc, and GPAW datasets. | − | Uses a Pt(111)–OH–H₂O interface at fixed charge. Reports the potential versus SHE and RHE and visualizes the solvent cavity and jellium. |
| 4.3 | ASE optimization and NEB concepts; GPAW, libxc, and GPAW datasets. | − | Uses a saved NEB trajectory. Shows four rendered images, reports the surface charge and potential for each, and plots the grand-potential barrier. |
| 4.4 | ORR free-energy diagrams, elementary rate laws, linear algebra, and electrochemical current conventions. | 00:00:03 | No external data; produces interactive free-energy, coverage, kinetic-current, and RDE-current dashboards. |

## Repository contents

- The numbered `.ipynb` files contain the tutorials.
- [`environment.yml`](environment.yml) defines the local Conda environment.
- Notebooks that use files store downloads in `input/` and generated results in `output/`.

## License

The repository is released under the [CC0 1.0 Universal](LICENSE) public-domain dedication. External datasets, pretrained models, and software retain their own licenses and terms of use.

## Feedback and contributions

Use the [GitHub issue tracker](https://github.com/doublelayer/ElectrocatalysisNotebooks/issues) to report a problem. Include the notebook number, cell, runtime environment, and error message. Contributions are welcome through pull requests.
