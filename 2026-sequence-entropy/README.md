# Scattering-sequence entropy data (2026)

Thermal conductivity and mode-conditioned scattering-sequence entropy for Si,
3C-SiC, graphene and BAs, with the corresponding force constants and structures.

## Directory structure

```text
2026-sequence-entropy/
├── ThermalConductivity/
│   ├── Si/
│   ├── SiC/
│   ├── Graphene/
│   └── BAs/
├── Entropy/
│   └── entropy_L1000.csv
├── ForceConstants/
│   ├── Si/
│   ├── SiC/
│   ├── Graphene/
│   └── BAs/
├── Structures/
│   ├── Si/
│   ├── SiC/
│   ├── Graphene/
│   └── BAs/
└── README.md
```

`T0100K` denotes 100 K. Native files retain their original names and contents.

## Force constants and structures

`ForceConstants/Si`, `SiC` and `Graphene` contain `fc2.hdf5` and `fc3.hdf5`,
the second- and third-order force constants matching the transport input records.
`Structures/` contains each material's `POSCAR` and `phono3py.yaml`. The YAML
files record the unit, primitive and supercell definitions; their stored mesh
and temperature settings come from the input preparation stage.

`ForceConstants/BAs` contains the native `FORCE_CONSTANTS_2ND`,
`FORCE_CONSTANTS_3RD` and `FORCE_CONSTANTS_4TH`. The 3ph and 3ph+4ph calculations
share this force-constant set. `Structures/BAs` contains `POSCAR` and the actual
100 K inputs `CONTROL_3ph_m17_T0100K` and `CONTROL_3ph4ph_m15_T0100K`, including
the lattice, atomic positions, dielectric tensor and Born effective charges.
The BAs force constants originate from the
[FourPhonon BAs example](https://github.com/FourPhonon/FourPhonon/tree/45f2ef75854a963efd481e71e4505483e05c687d/Example-BAs/input).

## Thermal conductivity

| Material | Scattering | Mesh | Boundary | Isotopes |
| --- | --- | --- | --- | --- |
| Si | 3ph | 33×33×33 | 1 mm | Off |
| 3C-SiC | 3ph | 33×33×33 | 1 mm | Off |
| Graphene | 3ph | 66×66×1 | 1 mm | Off |
| BAs | 3ph | 17×17×17 | Bulk | Off |
| BAs | 3ph+4ph | 15×15×15 | Bulk | Off |

3ph denotes three-phonon scattering; 3ph+4ph includes both three- and four-phonon scattering.

Si, SiC and graphene use native phono3py HDF5 files covering 26 temperatures
from 10 to 500 K. The `kappa` dataset is RTA in the `cache/` files and LBTE in
the `batches/` files. LBTE files also contain `kappa_RTA`, the internal RTA result.
Tensor order is xx, yy, zz, yz, xz, xy. Conductivity is in W/(m K).

Si and SiC scalar conductivities are the mean of xx, yy and zz. Graphene
HDF5 tensors use the original 10 Å cell thickness. The paper uses an effective
thickness of 3.35 Å: multiply mean(xx, yy) by 10/3.35.

BAs uses native FourPhonon output at 100–500 K in 50 K steps. Each temperature
directory contains `BTE.KappaTensorVsT_RTA` and `BTE.KappaTensorVsT_CONV`
(iterative LBTE). Column 1 is temperature in K; columns 2–10 are the conductivity
tensor in W/(m K). The scalar value is the mean of columns 2, 6 and 10.
Both models use NAC and scalebroad=0.1.

## Entropy

`Entropy/entropy_L1000.csv` contains 47 conditions: Si 9, SiC 10, graphene 10,
BAs 3ph 9 and BAs 3ph+4ph 9.

`H_mode_bits` is the mean accumulated local binary N/U entropy over L=1000
events. `h_estimate_bits_per_event` is H_mode/L; `one_minus_H_over_L` is 1−h.
Columns containing `SE` give one Monte Carlo standard error.
`eta` is 1−κ_RTA/κ_LBTE. Entropy and transport grids are recorded separately.

Burn-in is zero. Each condition uses 3000 completed trajectories; graphene
at 120 and 140 K uses 9000. For BAs 3ph, `completion_conditioned=True` denotes
paths that reach 1000 events, with original local N/U probabilities retained.
`exact_survival_to_1000` is the completion probability;
`terminated_trajectories` counts naturally terminated attempts. Exact conditioned
and stopped-path averages differ by less than 3.7×10⁻⁶ bits/event.
Empty fields indicate values not supplied for that condition.
