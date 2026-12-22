# Probing degradation at Li₆PS₅Cl/LiCoO₂ battery interfaces

All-solid-state batteries replace the liquid electrolyte with a solid one. Their performance depends strongly on what happens where the solid electrolyte touches the cathode, because reactions at that contact can change its structure and slow down lithium transport.

This project studies the interface between the solid electrolyte Li₆PS₅Cl and the cathode LiCoO₂ at the atomic scale. It combines first-principles calculations with a machine learning interatomic potential, so that the interface can be simulated in larger systems than direct first-principles molecular dynamics allows.

> **Status: ongoing (2026 to present).** The interatomic potential is trained and validated, and the interface simulations are running. Simulation results, input files and data will be added later.

## Why a machine learning potential

Density functional theory (DFT) and ab initio molecular dynamics (AIMD) can describe bonds breaking and forming, but they are too costly for large, reactive interfaces. A neural network trained on DFT energies and forces can stand in for DFT at a much lower cost, which makes large-scale molecular dynamics (MD) practical.

## Workflow

```mermaid
flowchart LR
    A[DFT and AIMD<br/>reference data] --> B[Neural network potential<br/>n2p2]
    B --> C[Large-scale MD<br/>LAMMPS]
    C --> D[DFT NEB<br/>migration barriers]
```

| Stage | Purpose | Status |
|---|---|---|
| DFT and AIMD | Generate reference energies and forces for training | Training set complete |
| Neural network potential (n2p2) | Learn the DFT energies and forces | Trained and validated |
| Large-scale MD (LAMMPS) | Simulate the Li₆PS₅Cl/LiCoO₂ interface | Running |
| Nudged elastic band (NEB) with DFT | Calculate energy barriers for atomic migration | Final stage of the workflow |

## Training data and accuracy

The training set contains 25,000 AIMD configurations covering bulk, defective, interfacial, reactive and amorphous environments.

| Error against DFT reference data | RMSE |
|---|---|
| Energy | 7 meV/atom |
| Forces | 0.13–0.15 eV/Å |

## Interface simulations

- **LiCoO₂ orientations:** (003) and (104), with further facets in progress
- **Temperatures:** 700–1000 K

The simulations are designed to investigate:

- cobalt interdiffusion across the interface
- rearrangement of P–S bonds in the electrolyte
- interfacial mixing and decomposition
- lithium-ion transport

## Methods and tools

DFT · AIMD · n2p2 · LAMMPS · NEB

## Credits

**Junaid Habib**, computational researcher at [DREAM](https://materialsdream.org): AIMD/DFT data generation, training and validation of the potential, and design and execution of the MD simulations.

[GitHub profile](https://github.com/JunaidHabibKhan)
