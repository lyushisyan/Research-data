# NEP-kappa-2.0 Paper Data (2026)

Revised research data grouped by material, interatomic model and calculation.

- `potentials/`: NEP potentials (`nep.txt`) for the four materials and fine-tuned MACE models for SiC and BAs.
- `training/`: NEP training structures, inputs, loss histories and reference-prediction pairs; MACE training, validation and test sets with prediction and RMSE records.
- `results/`: Structures, Born effective charges, available force constants, phonon properties, thermal conductivity and time-dependent BTE results.

`T0300K` identifies a temperature of 300 K. `mesh11` and `m11` identify an $11^3$ q-point grid. `with_NAC` and `without_NAC` distinguish the electrostatic-correction settings. `QHA_SSCHA/` contains matched finite-temperature force constants. `mesh_convergence/` contains grid comparisons, and `excitation_range/` contains the diamond optical-excitation comparisons at fixed injected energy density.

NPZ files store named numerical arrays. HDF5 files use native phonopy/phono3py layouts. In the NEP `predictions.npz` files, the first column is the DFT reference and the second is the NEP prediction; energy and virial are in eV/atom, and force is in eV/Angstrom. NEP prediction records describe the training sets; MACE data have separate training, validation and test splits.

This revision supplements the original repository. Some original force tensors and full stochastic ensembles are not included. SSCHA force constants are auxiliary/effective quantities; strict all-mode scattering-rate convergence is incomplete for the archived SiC 200 K point and Cs2AgInCl6 results. The SiC Gaussian data contain ballistic controls but no Fourier reference.

## Complete File Structure

```text
revision_20261205/
├── potentials/
│   ├── 3C-SiC/
│   │   ├── nep.txt
│   │   └── SiC_MATPES_ft100.model
│   ├── BAs/
│   │   ├── BAs_MATPES_ft100.model
│   │   └── nep.txt
│   ├── Cs2AgInCl6/
│   │   └── nep.txt
│   └── Diamond/
│       └── nep.txt
├── results/
│   ├── BAs/
│   │   ├── DFT/
│   │   │   ├── full/
│   │   │   │   ├── T300K/
│   │   │   │   │   ├── BTE.w
│   │   │   │   │   ├── BTE.w_3ph
│   │   │   │   │   ├── BTE.w_3ph_minus
│   │   │   │   │   ├── BTE.w_3ph_plus
│   │   │   │   │   ├── BTE.w_4ph
│   │   │   │   │   ├── BTE.w_4ph_minusminus
│   │   │   │   │   ├── BTE.w_4ph_plusminus
│   │   │   │   │   ├── BTE.w_4ph_plusplus
│   │   │   │   │   └── BTE.w_final
│   │   │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │   │   ├── BTE.KappaTensorVsT_sg
│   │   │   │   ├── BTE.w_boundary
│   │   │   │   ├── BTE.w_isotopic
│   │   │   │   └── CONTROL
│   │   │   ├── nu/
│   │   │   │   ├── T300K/
│   │   │   │   │   ├── BTE.NU_export_complete
│   │   │   │   │   ├── BTE.w_3ph4ph_NU
│   │   │   │   │   ├── BTE.w_3ph_NU
│   │   │   │   │   └── BTE.w_4ph_NU
│   │   │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │   │   ├── BTE.KappaTensorVsT_sg
│   │   │   │   ├── BTE.w_boundary
│   │   │   │   ├── BTE.w_isotopic
│   │   │   │   └── CONTROL
│   │   │   ├── three/
│   │   │   │   ├── T300K/
│   │   │   │   │   ├── BTE.w
│   │   │   │   │   ├── BTE.w_3ph
│   │   │   │   │   ├── BTE.w_3ph_minus
│   │   │   │   │   ├── BTE.w_3ph_plus
│   │   │   │   │   └── BTE.w_final
│   │   │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │   │   ├── BTE.KappaTensorVsT_sg
│   │   │   │   ├── BTE.w_boundary
│   │   │   │   ├── BTE.w_isotopic
│   │   │   │   └── CONTROL
│   │   │   └── FORCE_CONSTANTS_2ND
│   │   ├── MACE_tuned/
│   │   │   ├── three/
│   │   │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │   │   └── CONTROL
│   │   │   └── transport/
│   │   │       └── m14-300K-full-LBTE/
│   │   │           ├── T300K/
│   │   │           │   ├── BTE.mode_map_NU
│   │   │           │   ├── BTE.NU_export_complete
│   │   │           │   ├── BTE.w_3ph
│   │   │           │   ├── BTE.w_3ph_NU
│   │   │           │   ├── BTE.w_4ph
│   │   │           │   └── BTE.w_4ph_NU
│   │   │           ├── BTE.KappaTensorVsT_CONV
│   │   │           ├── BTE.KappaTensorVsT_RTA
│   │   │           ├── BTE.omega
│   │   │           ├── BTE.qpoints
│   │   │           ├── BTE.v
│   │   │           └── CONTROL
│   │   ├── mesh15/
│   │   │   ├── DFT/
│   │   │   │   └── full/
│   │   │   │       ├── T300K/
│   │   │   │       │   ├── BTE.mode_map_NU
│   │   │   │       │   ├── BTE.NU_export_complete
│   │   │   │       │   ├── BTE.w_3ph
│   │   │   │       │   ├── BTE.w_3ph_NU
│   │   │   │       │   ├── BTE.w_4ph
│   │   │   │       │   └── BTE.w_4ph_NU
│   │   │   │       ├── BTE.KappaTensorVsT_CONV
│   │   │   │       ├── BTE.KappaTensorVsT_RTA
│   │   │   │       ├── BTE.omega
│   │   │   │       ├── BTE.qpoints
│   │   │   │       ├── BTE.qpoints_full
│   │   │   │       └── CONTROL
│   │   │   ├── MACE_tuned/
│   │   │   │   └── full/
│   │   │   │       ├── T300K/
│   │   │   │       │   ├── BTE.mode_map_NU
│   │   │   │       │   ├── BTE.NU_export_complete
│   │   │   │       │   ├── BTE.w_3ph
│   │   │   │       │   ├── BTE.w_3ph_NU
│   │   │   │       │   ├── BTE.w_4ph
│   │   │   │       │   └── BTE.w_4ph_NU
│   │   │   │       ├── BTE.KappaTensorVsT_CONV
│   │   │   │       ├── BTE.KappaTensorVsT_RTA
│   │   │   │       ├── BTE.omega
│   │   │   │       ├── BTE.qpoints
│   │   │   │       ├── BTE.qpoints_full
│   │   │   │       └── CONTROL
│   │   │   └── NEP/
│   │   │       └── full/
│   │   │           ├── T300K/
│   │   │           │   ├── BTE.mode_map_NU
│   │   │           │   ├── BTE.NU_export_complete
│   │   │           │   ├── BTE.w_3ph
│   │   │           │   ├── BTE.w_3ph_NU
│   │   │           │   ├── BTE.w_4ph
│   │   │           │   └── BTE.w_4ph_NU
│   │   │           ├── BTE.KappaTensorVsT_CONV
│   │   │           ├── BTE.KappaTensorVsT_RTA
│   │   │           ├── BTE.omega
│   │   │           ├── BTE.qpoints
│   │   │           ├── BTE.qpoints_full
│   │   │           └── CONTROL
│   │   ├── mesh16/
│   │   │   ├── DFT/
│   │   │   │   ├── full/
│   │   │   │   │   ├── T300K/
│   │   │   │   │   │   ├── BTE.mode_map_NU
│   │   │   │   │   │   ├── BTE.NU_export_complete
│   │   │   │   │   │   ├── BTE.w_3ph
│   │   │   │   │   │   ├── BTE.w_3ph4ph_NU
│   │   │   │   │   │   ├── BTE.w_3ph_NU
│   │   │   │   │   │   ├── BTE.w_4ph
│   │   │   │   │   │   └── BTE.w_4ph_NU
│   │   │   │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │   │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │   │   │   ├── BTE.w_boundary
│   │   │   │   │   ├── BTE.w_isotopic
│   │   │   │   │   └── CONTROL
│   │   │   │   └── three/
│   │   │   │       ├── BTE.KappaTensorVsT_CONV
│   │   │   │       ├── BTE.KappaTensorVsT_RTA
│   │   │   │       └── CONTROL
│   │   │   ├── MACE_tuned/
│   │   │   │   ├── full/
│   │   │   │   │   ├── T300K/
│   │   │   │   │   │   ├── BTE.mode_map_NU
│   │   │   │   │   │   ├── BTE.NU_export_complete
│   │   │   │   │   │   ├── BTE.w_3ph
│   │   │   │   │   │   ├── BTE.w_3ph4ph_NU
│   │   │   │   │   │   ├── BTE.w_3ph_NU
│   │   │   │   │   │   ├── BTE.w_4ph
│   │   │   │   │   │   └── BTE.w_4ph_NU
│   │   │   │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │   │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │   │   │   ├── BTE.w_boundary
│   │   │   │   │   ├── BTE.w_isotopic
│   │   │   │   │   └── CONTROL
│   │   │   │   └── three/
│   │   │   │       ├── BTE.KappaTensorVsT_CONV
│   │   │   │       ├── BTE.KappaTensorVsT_RTA
│   │   │   │       └── CONTROL
│   │   │   └── NEP/
│   │   │       ├── full/
│   │   │       │   ├── T300K/
│   │   │       │   │   ├── BTE.mode_map_NU
│   │   │       │   │   ├── BTE.NU_export_complete
│   │   │       │   │   ├── BTE.w_3ph
│   │   │       │   │   ├── BTE.w_3ph4ph_NU
│   │   │       │   │   ├── BTE.w_3ph_NU
│   │   │       │   │   ├── BTE.w_4ph
│   │   │       │   │   └── BTE.w_4ph_NU
│   │   │       │   ├── BTE.KappaTensorVsT_CONV
│   │   │       │   ├── BTE.KappaTensorVsT_RTA
│   │   │       │   ├── BTE.w_boundary
│   │   │       │   ├── BTE.w_isotopic
│   │   │       │   └── CONTROL
│   │   │       └── three/
│   │   │           ├── BTE.KappaTensorVsT_CONV
│   │   │           ├── BTE.KappaTensorVsT_RTA
│   │   │           └── CONTROL
│   │   ├── NEP/
│   │   │   ├── full/
│   │   │   │   ├── T300K/
│   │   │   │   │   ├── BTE.w
│   │   │   │   │   ├── BTE.w_3ph
│   │   │   │   │   ├── BTE.w_3ph_minus
│   │   │   │   │   ├── BTE.w_3ph_plus
│   │   │   │   │   ├── BTE.w_4ph
│   │   │   │   │   ├── BTE.w_4ph_minusminus
│   │   │   │   │   ├── BTE.w_4ph_plusminus
│   │   │   │   │   ├── BTE.w_4ph_plusplus
│   │   │   │   │   └── BTE.w_final
│   │   │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │   │   ├── BTE.KappaTensorVsT_sg
│   │   │   │   ├── BTE.w_boundary
│   │   │   │   ├── BTE.w_isotopic
│   │   │   │   └── CONTROL
│   │   │   ├── nu/
│   │   │   │   ├── T300K/
│   │   │   │   │   ├── BTE.NU_export_complete
│   │   │   │   │   ├── BTE.w_3ph4ph_NU
│   │   │   │   │   ├── BTE.w_3ph_NU
│   │   │   │   │   └── BTE.w_4ph_NU
│   │   │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │   │   ├── BTE.KappaTensorVsT_sg
│   │   │   │   ├── BTE.w_boundary
│   │   │   │   ├── BTE.w_isotopic
│   │   │   │   └── CONTROL
│   │   │   ├── three/
│   │   │   │   ├── T300K/
│   │   │   │   │   ├── BTE.w
│   │   │   │   │   ├── BTE.w_3ph
│   │   │   │   │   ├── BTE.w_3ph_minus
│   │   │   │   │   ├── BTE.w_3ph_plus
│   │   │   │   │   └── BTE.w_final
│   │   │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │   │   ├── BTE.KappaTensorVsT_sg
│   │   │   │   ├── BTE.w_boundary
│   │   │   │   ├── BTE.w_isotopic
│   │   │   │   └── CONTROL
│   │   │   └── FORCE_CONSTANTS_2ND
│   │   ├── observables/
│   │   │   └── plot-data.npz
│   │   ├── threephonon-mesh-11-15/
│   │   │   └── runs/
│   │   │       ├── DFT/
│   │   │       │   ├── m11/
│   │   │       │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │       │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │       │   │   └── CONTROL
│   │   │       │   ├── m12/
│   │   │       │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │       │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │       │   │   └── CONTROL
│   │   │       │   ├── m13/
│   │   │       │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │       │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │       │   │   └── CONTROL
│   │   │       │   ├── m14/
│   │   │       │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │       │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │       │   │   └── CONTROL
│   │   │       │   └── m15/
│   │   │       │       ├── BTE.KappaTensorVsT_CONV
│   │   │       │       ├── BTE.KappaTensorVsT_RTA
│   │   │       │       └── CONTROL
│   │   │       ├── MACE_tuned/
│   │   │       │   ├── m11/
│   │   │       │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │       │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │       │   │   └── CONTROL
│   │   │       │   ├── m12/
│   │   │       │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │       │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │       │   │   └── CONTROL
│   │   │       │   ├── m13/
│   │   │       │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │       │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │       │   │   └── CONTROL
│   │   │       │   ├── m14/
│   │   │       │   │   ├── BTE.KappaTensorVsT_CONV
│   │   │       │   │   ├── BTE.KappaTensorVsT_RTA
│   │   │       │   │   └── CONTROL
│   │   │       │   └── m15/
│   │   │       │       ├── BTE.KappaTensorVsT_CONV
│   │   │       │       ├── BTE.KappaTensorVsT_RTA
│   │   │       │       └── CONTROL
│   │   │       └── NEP/
│   │   │           ├── m11/
│   │   │           │   ├── BTE.KappaTensorVsT_CONV
│   │   │           │   ├── BTE.KappaTensorVsT_RTA
│   │   │           │   └── CONTROL
│   │   │           ├── m12/
│   │   │           │   ├── BTE.KappaTensorVsT_CONV
│   │   │           │   ├── BTE.KappaTensorVsT_RTA
│   │   │           │   └── CONTROL
│   │   │           ├── m13/
│   │   │           │   ├── BTE.KappaTensorVsT_CONV
│   │   │           │   ├── BTE.KappaTensorVsT_RTA
│   │   │           │   └── CONTROL
│   │   │           ├── m14/
│   │   │           │   ├── BTE.KappaTensorVsT_CONV
│   │   │           │   ├── BTE.KappaTensorVsT_RTA
│   │   │           │   └── CONTROL
│   │   │           └── m15/
│   │   │               ├── BTE.KappaTensorVsT_CONV
│   │   │               ├── BTE.KappaTensorVsT_RTA
│   │   │               └── CONTROL
│   │   ├── mesh-convergence.json
│   │   └── POSCAR
│   ├── Cs2AgInCl6/
│   │   ├── observables/
│   │   │   ├── with_NAC/
│   │   │   │   └── modes-300K.npz
│   │   │   ├── without_NAC/
│   │   │   │   └── modes-300K.npz
│   │   │   ├── kappa-NAC-comparison.csv
│   │   │   ├── plot-data.npz
│   │   │   ├── sscha-kappa-100-700K.csv
│   │   │   ├── sscha-modes-300K-with_NAC.npz
│   │   │   ├── sscha-modes-300K-without_NAC.npz
│   │   │   ├── sscha-modes-500K-with_NAC.npz
│   │   │   ├── sscha-modes-500K-without_NAC.npz
│   │   │   ├── sscha-plot-data.npz
│   │   │   ├── static-modes-500K-with_NAC.npz
│   │   │   └── static-modes-500K-without_NAC.npz
│   │   ├── phonons_DFT_NEP/
│   │   │   ├── DFT-bands.npz
│   │   │   └── NEP-bands.npz
│   │   ├── sscha-current-20261130/
│   │   │   ├── representative-300K/
│   │   │   │   ├── fc2.hdf5
│   │   │   │   └── phono3py_disp.yaml
│   │   │   ├── representative-500K/
│   │   │   │   ├── fc2.hdf5
│   │   │   │   └── phono3py_disp.yaml
│   │   │   └── BORN
│   │   ├── with_NAC/
│   │   │   └── kappa-m151515.hdf5
│   │   ├── without_NAC/
│   │   │   └── kappa-m151515.hdf5
│   │   ├── BORN
│   │   ├── BORN-POSCAR
│   │   ├── fc2.hdf5
│   │   ├── fc3.hdf5
│   │   ├── phono3py_disp.yaml
│   │   └── POSCAR_relaxed
│   ├── Diamond/
│   │   ├── phonons/
│   │   │   ├── NEP-sc10/
│   │   │   │   ├── bands.npz
│   │   │   │   ├── fc2.hdf5
│   │   │   │   └── phonopy.yaml
│   │   │   ├── NEP-sc4/
│   │   │   │   ├── bands.npz
│   │   │   │   ├── fc2.hdf5
│   │   │   │   └── phonopy.yaml
│   │   │   ├── NEP-sc5/
│   │   │   │   ├── bands.npz
│   │   │   │   ├── fc2.hdf5
│   │   │   │   └── phonopy.yaml
│   │   │   ├── NEP-sc8/
│   │   │   │   ├── bands.npz
│   │   │   │   ├── fc2.hdf5
│   │   │   │   └── phonopy.yaml
│   │   │   ├── DFT-bands.npz
│   │   │   └── NEP-bands.npz
│   │   ├── QHA_SSCHA/
│   │   │   └── T0300K/
│   │   │       ├── fc2.hdf5
│   │   │       ├── fc3.hdf5
│   │   │       ├── phono3py_disp.yaml
│   │   │       └── POSCAR
│   │   ├── spatial/
│   │   │   └── TTG/
│   │   │       ├── m11/
│   │   │       │   ├── TTG-L1000-EC_RTA.npz
│   │   │       │   ├── TTG-L1000-full.npz
│   │   │       │   ├── TTG-L10000-EC_RTA.npz
│   │   │       │   ├── TTG-L10000-full.npz
│   │   │       │   ├── TTG-L2000-EC_RTA.npz
│   │   │       │   ├── TTG-L2000-full.npz
│   │   │       │   ├── TTG-L500-EC_RTA.npz
│   │   │       │   ├── TTG-L500-full.npz
│   │   │       │   ├── TTG-L5000-EC_RTA.npz
│   │   │       │   └── TTG-L5000-full.npz
│   │   │       ├── m7/
│   │   │       │   ├── TTG-L1000-EC_RTA.npz
│   │   │       │   ├── TTG-L1000-full.npz
│   │   │       │   ├── TTG-L10000-EC_RTA.npz
│   │   │       │   ├── TTG-L10000-full.npz
│   │   │       │   ├── TTG-L2000-EC_RTA.npz
│   │   │       │   ├── TTG-L2000-full.npz
│   │   │       │   ├── TTG-L500-EC_RTA.npz
│   │   │       │   ├── TTG-L500-full.npz
│   │   │       │   ├── TTG-L5000-EC_RTA.npz
│   │   │       │   └── TTG-L5000-full.npz
│   │   │       ├── m9/
│   │   │       │   ├── TTG-L1000-EC_RTA.npz
│   │   │       │   ├── TTG-L1000-full.npz
│   │   │       │   ├── TTG-L10000-EC_RTA.npz
│   │   │       │   ├── TTG-L10000-full.npz
│   │   │       │   ├── TTG-L2000-EC_RTA.npz
│   │   │       │   ├── TTG-L2000-full.npz
│   │   │       │   ├── TTG-L500-EC_RTA.npz
│   │   │       │   ├── TTG-L500-full.npz
│   │   │       │   ├── TTG-L5000-EC_RTA.npz
│   │   │       │   └── TTG-L5000-full.npz
│   │   │       └── Fourier-reference.csv
│   │   └── tdbte/
│   │       ├── excitation_range/
│   │       │   ├── summary/
│   │       │   │   └── plot-data.npz
│   │       │   └── summary.json
│   │       ├── mesh11/
│   │       │   └── observables.npz
│   │       └── mesh_convergence/
│   │           ├── characteristic-times.json
│   │           └── mesh-comparison-data.npz
│   └── SiC/
│       ├── QHA_SSCHA/
│       │   └── T0300K/
│       │       ├── BORN
│       │       ├── fc2.hdf5
│       │       └── phono3py_disp.yaml
│       ├── spatial/
│       │   └── Gaussian/
│       │       └── 1K-500ps-m9/
│       │           ├── branch-temperatures.npz
│       │           ├── plot-data.npz
│       │           └── spatial-group-temperatures.npz
│       ├── static/
│       │   ├── DFT/
│       │   │   ├── fc2.hdf5
│       │   │   ├── fc3.hdf5
│       │   │   ├── phono3py_disp.yaml
│       │   │   ├── with_NAC.npz
│       │   │   └── without_NAC.npz
│       │   ├── MACE_tuned/
│       │   │   ├── fc2.hdf5
│       │   │   ├── fc3.hdf5
│       │   │   ├── phono3py_disp.yaml
│       │   │   ├── POSCAR_relaxed
│       │   │   ├── with_NAC.npz
│       │   │   └── without_NAC.npz
│       │   ├── NEP/
│       │   │   ├── fc2.hdf5
│       │   │   ├── fc3.hdf5
│       │   │   ├── phono3py_disp.yaml
│       │   │   ├── with_NAC.npz
│       │   │   └── without_NAC.npz
│       │   ├── Figure2_NAC_seven_temperatures.csv
│       │   └── kappa300_NAC_model_comparison.csv
│       ├── tdbte/
│       │   ├── mesh11/
│       │   │   └── observables.npz
│       │   └── mesh_convergence/
│       │       ├── characteristic-times.csv
│       │       ├── characteristic-times.json
│       │       ├── mesh-comparison-data.npz
│       │       └── normalized-branch-curves.csv
│       ├── temperature/
│       │   ├── 200K/
│       │   │   ├── transport-0/
│       │   │   │   └── kappa-m313131.hdf5
│       │   │   ├── transport-1/
│       │   │   │   └── kappa-m313131.hdf5
│       │   │   └── transport-2/
│       │   │       └── kappa-m313131.hdf5
│       │   ├── observables/
│       │   │   ├── helmholtz-volume.dat
│       │   │   ├── kappa-relative-three-routes.csv
│       │   │   ├── kappa-three-routes.csv
│       │   │   ├── mode-frequencies.csv
│       │   │   ├── phonons-NAC-200-800.npz
│       │   │   ├── sampling-convergence.csv
│       │   │   ├── scattering-bin-average.csv
│       │   │   ├── scattering-binned-NAC-200-800.npz
│       │   │   ├── thermal_expansion.dat
│       │   │   └── volume-temperature.dat
│       │   ├── sscha-mode-converged/
│       │   │   └── results/
│       │   │       ├── T0300/
│       │   │       │   └── FC3/
│       │   │       │       ├── streams/
│       │   │       │       │   ├── seed-161803/
│       │   │       │       │   │   └── pairs-1048576/
│       │   │       │       │   │       └── fc3.hdf5
│       │   │       │       │   ├── seed-271828/
│       │   │       │       │   │   └── pairs-1048576/
│       │   │       │       │   │       └── fc3.hdf5
│       │   │       │       │   └── seed-314159/
│       │   │       │       │       └── pairs-1048576/
│       │   │       │       │           └── fc3.hdf5
│       │   │       │       └── transport/
│       │   │       │           ├── kappa-161803-1048576/
│       │   │       │           │   └── kappa-m313131.hdf5
│       │   │       │           ├── kappa-271828-1048576/
│       │   │       │           │   └── kappa-m313131.hdf5
│       │   │       │           └── kappa-314159-1048576/
│       │   │       │               └── kappa-m313131.hdf5
│       │   │       ├── T0400/
│       │   │       │   └── FC3/
│       │   │       │       ├── streams/
│       │   │       │       │   ├── seed-161803/
│       │   │       │       │   │   └── pairs-1048576/
│       │   │       │       │   │       └── fc3.hdf5
│       │   │       │       │   ├── seed-271828/
│       │   │       │       │   │   └── pairs-1048576/
│       │   │       │       │   │       └── fc3.hdf5
│       │   │       │       │   └── seed-314159/
│       │   │       │       │       └── pairs-1048576/
│       │   │       │       │           └── fc3.hdf5
│       │   │       │       └── transport/
│       │   │       │           ├── kappa-161803-1048576/
│       │   │       │           │   └── kappa-m313131.hdf5
│       │   │       │           ├── kappa-271828-1048576/
│       │   │       │           │   └── kappa-m313131.hdf5
│       │   │       │           └── kappa-314159-1048576/
│       │   │       │               └── kappa-m313131.hdf5
│       │   │       └── T0500/
│       │   │           └── FC3/
│       │   │               ├── streams/
│       │   │               │   ├── seed-161803/
│       │   │               │   │   └── pairs-1048576/
│       │   │               │   │       └── fc3.hdf5
│       │   │               │   ├── seed-271828/
│       │   │               │   │   └── pairs-1048576/
│       │   │               │   │       └── fc3.hdf5
│       │   │               │   └── seed-314159/
│       │   │               │       └── pairs-1048576/
│       │   │               │           └── fc3.hdf5
│       │   │               └── transport/
│       │   │                   ├── kappa-161803-1048576/
│       │   │                   │   └── kappa-m313131.hdf5
│       │   │                   ├── kappa-271828-1048576/
│       │   │                   │   └── kappa-m313131.hdf5
│       │   │                   └── kappa-314159-1048576/
│       │   │                       └── kappa-m313131.hdf5
│       │   └── sscha-mode-remaining/
│       │       └── results/
│       │           ├── T0600/
│       │           │   └── FC3/
│       │           │       ├── streams/
│       │           │       │   ├── seed-161803/
│       │           │       │   │   └── pairs-4194304/
│       │           │       │   │       └── fc3.hdf5
│       │           │       │   ├── seed-271828/
│       │           │       │   │   └── pairs-4194304/
│       │           │       │   │       └── fc3.hdf5
│       │           │       │   └── seed-314159/
│       │           │       │       └── pairs-4194304/
│       │           │       │           └── fc3.hdf5
│       │           │       └── transport/
│       │           │           ├── kappa-161803-4194304/
│       │           │           │   └── kappa-m313131.hdf5
│       │           │           ├── kappa-271828-4194304/
│       │           │           │   └── kappa-m313131.hdf5
│       │           │           └── kappa-314159-4194304/
│       │           │               └── kappa-m313131.hdf5
│       │           ├── T0700/
│       │           │   └── FC3/
│       │           │       ├── streams/
│       │           │       │   ├── seed-161803/
│       │           │       │   │   └── pairs-2097152/
│       │           │       │   │       └── fc3.hdf5
│       │           │       │   ├── seed-271828/
│       │           │       │   │   └── pairs-2097152/
│       │           │       │   │       └── fc3.hdf5
│       │           │       │   └── seed-314159/
│       │           │       │       └── pairs-2097152/
│       │           │       │           └── fc3.hdf5
│       │           │       └── transport/
│       │           │           ├── kappa-161803-2097152/
│       │           │           │   └── kappa-m313131.hdf5
│       │           │           ├── kappa-271828-2097152/
│       │           │           │   └── kappa-m313131.hdf5
│       │           │           └── kappa-314159-2097152/
│       │           │               └── kappa-m313131.hdf5
│       │           └── T0800/
│       │               └── FC3/
│       │                   ├── streams/
│       │                   │   ├── seed-161803/
│       │                   │   │   └── pairs-2097152/
│       │                   │   │       └── fc3.hdf5
│       │                   │   ├── seed-271828/
│       │                   │   │   └── pairs-2097152/
│       │                   │   │       └── fc3.hdf5
│       │                   │   └── seed-314159/
│       │                   │       └── pairs-2097152/
│       │                   │           └── fc3.hdf5
│       │                   └── transport/
│       │                       ├── kappa-161803-2097152/
│       │                       │   └── kappa-m313131.hdf5
│       │                       ├── kappa-271828-2097152/
│       │                       │   └── kappa-m313131.hdf5
│       │                       └── kappa-314159-2097152/
│       │                           └── kappa-m313131.hdf5
│       └── BORN
├── training/
│   ├── MACE/
│   │   ├── BAs/
│   │   │   ├── energy_alignment.json
│   │   │   ├── finetuned-test-predictions.npz
│   │   │   ├── finetuned-train-predictions.npz
│   │   │   ├── finetuned-valid-predictions.npz
│   │   │   ├── finetuned_metrics.json
│   │   │   ├── loss-components.npz
│   │   │   ├── plot-metrics.json
│   │   │   ├── plot-test-predictions.npz
│   │   │   ├── plot-train-predictions.npz
│   │   │   ├── plot-valid-predictions.npz
│   │   │   ├── plot-validation-RMSE.json
│   │   │   ├── settings.json
│   │   │   ├── test.xyz
│   │   │   ├── train.xyz
│   │   │   └── valid.xyz
│   │   └── SiC/
│   │       ├── energy_alignment.json
│   │       ├── finetuned-test-predictions.npz
│   │       ├── finetuned-train-predictions.npz
│   │       ├── finetuned-valid-predictions.npz
│   │       ├── finetuned_metrics.json
│   │       ├── loss-components.npz
│   │       ├── loss-curves.npz
│   │       ├── settings.json
│   │       ├── test.xyz
│   │       ├── train.xyz
│   │       ├── training-metrics.jsonl
│   │       └── valid.xyz
│   └── NEP/
│       ├── 3C-SiC/
│       │   ├── loss.out
│       │   ├── metrics.json
│       │   ├── nep.in
│       │   ├── nep.txt
│       │   ├── predictions.npz
│       │   └── train.xyz
│       ├── BAs/
│       │   ├── loss.out
│       │   ├── metrics.json
│       │   ├── nep.in
│       │   ├── nep.txt
│       │   ├── predictions.npz
│       │   └── train.xyz
│       ├── Cs2AgInCl6/
│       │   ├── loss.out
│       │   ├── metrics.json
│       │   ├── nep.in
│       │   ├── nep.txt
│       │   ├── predictions.npz
│       │   └── train.xyz
│       └── Diamond/
│           ├── loss.out
│           ├── metrics.json
│           ├── nep.in
│           ├── nep.txt
│           ├── predictions.npz
│           └── train.xyz
└── README.txt
```
