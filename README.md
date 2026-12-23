# Transient 3D CFD Validation of a Three-Bladed Darrieus VAWT (Howell et al., 2010)

Unsteady Reynolds-averaged Navier–Stokes (URANS) sliding-mesh simulation of a three-bladed, straight-bladed Darrieus H-type vertical-axis wind turbine (VAWT) in ANSYS Fluent, benchmarked against the wind-tunnel and CFD study of [Howell et al. (2010)](https://doi.org/10.1016/j.renene.2009.07.025) at a tip-speed ratio of $\text{TSR} = 2.5$.

---

## Technical Abstract

Vertical-axis wind turbines operate in inherently unsteady aerodynamic regimes characterised by cyclic variation in blade angle of attack, dynamic stall, blade–wake interaction, and three-dimensional tip-vortex shedding. This repository documents a three-dimensional half-span symmetry ANSYS Fluent transient sliding-mesh (Mesh Motion) simulation reproducing the small-scale NACA 0022 three-bladed Darrieus VAWT of Howell et al. (2010) at $U_\infty = 5.07\text{ m}\,\text{s}^{-1}$, $\omega = 42.25\text{ rad}\,\text{s}^{-1}$, and $\text{TSR} = 2.5$ using the RNG $k$–$\varepsilon$ turbulence model on a 1,650,940-cell structured hexahedral mesh. Archived results cover mean blade-moment comparison, cyclic per-blade loading history, blade surface pressure, spanwise wake topology, and over-tip vortex roll-up, alongside a transparent record of mesh geometry, boundary differences, and unrecorded solver parameters.

---

## Benchmark Reference

> **Howell, R., Qin, N., Edwards, J., & Durrani, N. (2010).**  
> *Wind tunnel and numerical study of a small vertical axis wind turbine.*  
> *Renewable Energy*, 35, 412–422.  
> DOI: [10.1016/j.renene.2009.07.025](https://doi.org/10.1016/j.renene.2009.07.025)

---

## Geometry, Mesh & Numerical Setup

Domain dimensions, cell counts, element topology, and boundary zone definitions below were cross-checked directly against the archived ANSYS Fluent mesh (`VAWT Mesh 0022.msh`, excluded from this mirror due to file size).

| Parameter | Specification | Verification Source |
| --- | --- | --- |
| **Turbine Configuration** | 3-bladed straight Darrieus H-VAWT (half-span symmetry model) | Archived 3D mesh & Howell et al. (2010) |
| **Airfoil & Blade Geometry** | NACA 0022; chord $c = 0.10\text{ m}$, thickness $22\text{ mm}$, half-span $0.20\text{ m}$ (full span $H = 0.40\text{ m}$, aspect ratio $4$, solidity $1.0$) | Archived 3D mesh & Howell et al. (2010) |
| **Rotor Radius**, $R$ | $0.30\text{ m}$ ($300\text{ mm}$) | Archived 3D mesh & project notes |
| **Free-Stream Velocity**, $U_\infty$ | $5.07\text{ m}\,\text{s}^{-1}$ | Project notes & Howell et al. (2010) |
| **Rotational Speed**, $\omega$ | $42.25\text{ rad}\,\text{s}^{-1}$ ($\approx 403.5\text{ rpm}$, period $T_{\text{rev}} = 0.1487\text{ s}$) | Project notes |
| **Tip-Speed Ratio**, $\text{TSR}$ | $2.50$ ($\text{TSR} = \omega R / U_\infty$) | Project notes & archived summary |
| **Computational Domain** | $x \in [-4.0, 12.0]\text{ m}$ ($16.0\text{ m}$ length), $y \in [0.0, 1.0]\text{ m}$ (half-span height), $z \in [-1.2, 1.2]\text{ m}$ ($2.4\text{ m}$ width); annular rotating zone $r \in [0.225, 0.375]\text{ m}$, $y \in [0.0, 0.20]\text{ m}$ | Archived 3D mesh |
| **Mesh** | 1,650,940 structured hexahedral cells (634,000 stator-duct, 571,500 rotating rotor zone, 445,440 outer duct); 1,763,742 nodes; 5,064,192 faces (ANSYS Meshing) | Archived 3D mesh |
| **Boundary Zones** | `velocity-inlet`, `pressure-outlet`, mid-span ($y = 0$) and outer `symmetry` planes, rotor–stator sliding-mesh `interface` pairs, no-slip blade `wall` zones (`blade_1`–`blade_3`) | Archived 3D mesh |
| **Solver & Turbulence Model** | ANSYS Fluent, unsteady RANS (URANS), Mesh Motion, RNG $k$–$\varepsilon$ | Project notes & Howell et al. (2010) |

---

## Validation Highlights & Flow-Field Diagnostics

### 1. Operating Point, Mean Moment Comparison & Per-Blade Torque History

The simulated operating point satisfies:

$$
\text{TSR} = \lambda = \frac{\omega R}{U_\infty} = \frac{42.25 \times 0.30}{5.07} = 2.50
$$

| Quantity | Present 3D CFD | Reference (Howell et al., 2010, Fig. 3) | Relative Difference |
| --- | ---: | ---: | ---: |
| **Operating Condition** | 3 blades, $U_\infty = 5.07\text{ m}\,\text{s}^{-1}$, $\text{TSR} = 2.50$ | 3 blades, $U_\infty = 5.07\text{ m}\,\text{s}^{-1}$, $\text{TSR} = 2.50$ | — |
| **Mean Blade Moment** | $0.031462\text{ N}\cdot\text{m}$ | $0.026426\text{ N}\cdot\text{m}$ᵃ | $+19.1\%$ᵇ |

ᵃ Digitised from Fig. 3 of Howell et al. (2010, p. 415), experimental torque generated per blade at $U_\infty = 5.07\text{ m}\,\text{s}^{-1}$ and $\text{TSR} = 2.5$ for the three-bladed rotor.  
ᵇ Falls within the $\pm 20\%$ overall experimental uncertainty reported by Howell et al. (2010, Section 3, p. 416) due to bearing-friction and windage spin-down corrections; see *Scope & Archival Notes* below regarding span-scaling and domain blockage differences.

Over the archived window $t \approx 0.085$–$0.207\text{ s}$ ($\approx 0.122\text{ s} \approx 0.82\,T_{\text{rev}}$), the per-blade loading shows $120^\circ$-phase-shifted upwind power-stroke peaks spaced by $\approx 0.050\text{ s}$ (matching $T_{\text{rev}}/3 = 0.0496\text{ s}$), with slight peak decay across successive blades ($\approx 0.0324 \to 0.0303 \to 0.0290$), negative troughs near $\approx -0.0105$ across stall and drag-dominated azimuths, and blade-to-blade variation in the secondary downwind lobes ($\approx 0.006$–$0.016$) typical of an early-cycle transient window.

![Transient per-blade torque history](figures/torque-coefficient-history.png)

### 2. Blade Surface Pressure & Spanwise Annular Flow Topology

Static pressure on the three NACA 0022 blade surfaces spans $-222\text{ Pa}$ to $+187\text{ Pa}$, capturing intense leading-edge stagnation and suction-side pressure gradients on the upwind blade relative to blades traversing the wake and downwind recovery arcs. On an interior spanwise annular plane through the rotating zone, static pressure ranges from $-136\text{ Pa}$ to $+170\text{ Pa}$, velocity peaks at $21.5\text{ m}\,\text{s}^{-1}$ over the advancing suction surface, and streamlines resolve trailing-edge wake separation and intra-rotor flow deflection.

| Blade Surface Static Pressure ($-222$ to $+187\text{ Pa}$) | Spanwise Annular Plane Static Pressure ($-136$ to $+170\text{ Pa}$) |
| :---: | :---: |
| ![Blade surface static pressure](figures/blade-static-pressure.png) | ![Spanwise annular plane pressure contour](figures/annular-plane-pressure-contour.png) |

| Spanwise Annular Plane Velocity ($0$ to $21.5\text{ m}\,\text{s}^{-1}$) | Spanwise Annular Plane Streamlines |
| :---: | :---: |
| ![Spanwise annular plane velocity contour](figures/annular-plane-velocity-contour.png) | ![Spanwise annular plane streamlines](figures/annular-plane-streamlines.png) |

### 3. Three-Dimensional Wake & Blade-Tip Vortex Evolution

Three-dimensional volume rendering of turbulent eddy viscosity ($1.247 \times 10^{-5}$ to $6.426 \times 10^{-3}\text{ Pa}\cdot\text{s}$) highlights elevated turbulence production within the swept rotor core and asymmetric downstream wake advection. Pathlines seeded around a single blade tip (`Particle ID` $0$ to $2.10 \times 10^3$) resolve the finite-span over-tip vortex roll-up that drives the 3D tip-loss reduction relative to 2D predictions reported by Howell et al. (2010).

| 3D Eddy Viscosity Volume Rendering ($1.247\times 10^{-5}$ to $6.426\times 10^{-3}\text{ Pa}\cdot\text{s}$) | Single-Blade Tip-Vortex Pathlines |
| :---: | :---: |
| ![3D eddy viscosity volume rendering](figures/eddy-viscosity-volume.png) | ![Blade tip vortex pathlines](figures/blade-tip-vortex-pathlines.png) |

---

## Scope & Archival Notes

To maintain strict transparency where original solver case files are not archived, the following technical differences and unrecorded parameters are documented explicitly:

1. **Boundary & Blockage Differences vs. Howell et al. (2010):** Howell et al. modelled the actual $1.2\text{ m} \times 1.2\text{ m}$ Sheffield wind-tunnel walls as no-slip walls ($16.7\%$ swept-area blockage ratio) with an `Outflow` boundary on $\approx 1.3\times 10^6$ cells. Inspection of the archived 3D mesh confirms a wider $2.4\text{ m} \times 2.0\text{ m}$ (full-height equivalent) domain ($5.0\%$ swept-area blockage ratio) with outer `symmetry` planes, a `pressure-outlet`, and 1,650,940 structured hexahedral cells; radial support arms and central drive shaft are omitted.
2. **Vertical-Axis Scale of `figures/torque-coefficient-history.png`:** The plotted quantity is labelled $C_T$ with peaks of $\approx 0.029$–$0.0325$ and troughs near $\approx -0.0105$, whereas Fig. 14 of Howell et al. (2010) shows non-dimensional 3D per-blade torque coefficients peaking near $0.37$ and dipping near $-0.11$. The plotted order of magnitude reflects either an unrecorded Fluent reference-value normalisation or dimensional blade moment ($\text{N}\cdot\text{m}$); exact export reference values are not archived.
3. **Mean Moment Provenance & Span Scaling:** The reference value $0.026426\text{ N}\cdot\text{m}$ corresponds to a digitised reading of Fig. 3 in Howell et al. (2010) (full-blade experimental torque per blade at $\text{TSR} = 2.5$). Because no Fluent `.cas`/`.dat` or report-definition log is archived, whether the reported $0.031462\text{ N}\cdot\text{m}$ was already doubled from the half-span symmetry model cannot be re-verified programmatically.
4. **Unrecorded Solver Controls:** Time-step size $\Delta t$, total simulated rotor revolutions, pressure–velocity coupling scheme, spatial discretisation order, near-wall $y^+$ / wall-function settings, and inlet turbulence intensity and length scale are not recorded in the archived notes.
5. **Post-Processing Sessions:** Archived flow-field plots carry both `ANSYS 2019 R1` and `ANSYS 2020 R2` watermarks from separate post-processing exports.
6. **Excluded Heavy & Third-Party Files:** The 164 MB Fluent mesh (`.msh`), IGES CAD geometry, third-party benchmark PDF, raw `.docx` notes, and redundant screenshots are omitted to keep this repository lightweight.

---

## Repository Structure

```text
cfd-validation-vawt-howell-2010/
├── figures/
│   ├── annular-plane-pressure-contour.png  # Spanwise annular plane static pressure contour
│   ├── annular-plane-streamlines.png       # Spanwise annular plane streamlines
│   ├── annular-plane-velocity-contour.png  # Spanwise annular plane velocity contour
│   ├── blade-static-pressure.png           # 3D static pressure contour on the three blades
│   ├── blade-tip-vortex-pathlines.png      # Single-blade 3D over-tip vortex pathlines
│   ├── eddy-viscosity-volume.png           # 3D turbulent eddy viscosity volume rendering
│   └── torque-coefficient-history.png      # Transient three-blade cyclic loading history
├── .gitignore                              # Excludes Fluent dumps, meshes, CAD, and temp files
├── LICENSE                                 # MIT License
└── README.md                               # Validation overview, figures, and archival notes
```

---

## License

Released under the [MIT License](LICENSE).
