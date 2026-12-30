# Awesome Open-Source Solvers

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

Curated open-source **solvers** and scientific-computing stacks — FEM, BEM, CFD, multibody/dynamics, particle methods, acoustics, electronic circuits/EM, combustion, weather/climate, quantum — plus linear algebra and mesh adjuncts. Prefer well-known, durable projects with official docs or GitHub homes. Overlap with CAD/CAE lists is fine; this list focuses on **solvers**, not CAD apps. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [Finite Element (FEM)](#finite-element-fem)
- [Boundary Element (BEM)](#boundary-element-bem)
- [CFD](#cfd)
- [Multibody / structural dynamics](#multibody--structural-dynamics)
- [Particle methods (MD / DEM / SPH / PIC)](#particle-methods-md--dem--sph--pic)
- [Acoustics / vibroacoustics](#acoustics--vibroacoustics)
- [Electronic circuits / electromagnetics](#electronic-circuits--electromagnetics)
- [Combustion / reacting flows](#combustion--reacting-flows)
- [Weather / climate](#weather--climate)
- [Quantum / electronic structure / quantum dynamics](#quantum--electronic-structure--quantum-dynamics)
- [Linear algebra & parallel solvers](#linear-algebra--parallel-solvers)
- [Mesh / pre-post (brief)](#mesh--pre-post-brief)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## Finite Element (FEM)

Libraries and industrial/research FEM codes for structural, thermal, and multiphysics PDEs.

### deal.II
C++ FEM library for adaptive, parallel, and matrix-free discretizations — from laptops to HPC. Strong tutorials and community.

- https://dealii.org/
- https://github.com/dealii/dealii ![](https://shvyac.github.io/b/dealii/dealii.svg)

### FEniCS / DOLFINx
Python-first FEM platform for rapid variational formulations and coupled PDEs (FEniCSx / DOLFINx).

- https://fenicsproject.org/
- https://github.com/FEniCS

### AgentFEM
Python finite-element workflows for structural mechanics and heat transfer, built on FEniCSx/DOLFINx and PETSc. Shared modeling and result interfaces for researchers, scripts, and AI agents; includes reproducible examples and parameter campaigns.

- https://haoming-luo.github.io/agentfem/
- https://github.com/haoming-luo/agentfem ![](https://shvyac.github.io/b/haoming-luo/agentfem.svg)

### QF Solver
Open-source Python FEM solver for structural mechanics, featuring static and dynamic analysis, modal methods, and selected nonlinear formulations. Includes numerical verification resources and scientific documentation.

- https://qfsolver.org/
- https://github.com/emptiesvoid-cloud/QF_solver ![](https://shvyac.github.io/b/emptiesvoid-cloud/QF_solver.svg)

### MFEM
Lightweight, scalable C++ FEM toolbox for high-order methods, GPU/HPC, and research discretizations (Galerkin, DG, mixed, DPG).

- https://mfem.org/
- https://github.com/mfem/mfem ![](https://shvyac.github.io/b/mfem/mfem.svg)

### CalculiX
Abaqus-like open-source 3D structural FEM (ccx solver + cgx). Widely used with FreeCAD FEM and PrePoMax GUIs.

- https://www.dhondt.de/
- https://github.com/Dhondtguido/CalculiX ![](https://shvyac.github.io/b/Dhondtguido/CalculiX.svg)
- https://github.com/calculix

### Code_Aster
EDF’s industrial structural mechanics / multiphysics FEM suite; often paired with SALOME-Meca for pre/post.

- https://code-aster.org/
- https://gitlab.com/codeaster

### Elmer
Open multiphysics FEM (fluid, solid, EM, heat, and coupled problems) with GUI and parallel solvers.

- https://www.elmerfem.org/
- https://github.com/ElmerCSC/elmerfem ![](https://shvyac.github.io/b/ElmerCSC/elmerfem.svg)

### FreeFEM / SfePy / Firedrake / scikit-fem
PDE/FEM platforms with DSL or Python interfaces for custom physics and research.

- https://freefem.org/ — https://github.com/FreeFem/FreeFem-sources ![](https://shvyac.github.io/b/FreeFem/FreeFem-sources.svg)
- https://sfepy.org/ — https://github.com/sfepy/sfepy ![](https://shvyac.github.io/b/sfepy/sfepy.svg)
- https://www.firedrakeproject.org/ — https://github.com/firedrakeproject/firedrake ![](https://shvyac.github.io/b/firedrakeproject/firedrake.svg)
- https://scikit-fem.readthedocs.io/ — https://github.com/kinnala/scikit-fem ![](https://shvyac.github.io/b/kinnala/scikit-fem.svg)

### MOOSE / libMesh / GetDP
Multiphysics Object-Oriented Simulation Environment (built on libMesh); GetDP for coupled FEM (often with Gmsh/ONELAB).

- https://mooseframework.inl.gov/ — https://github.com/idaholab/moose ![](https://shvyac.github.io/b/idaholab/moose.svg)
- https://libmesh.github.io/ — https://github.com/libMesh/libmesh ![](https://shvyac.github.io/b/libMesh/libmesh.svg)
- https://getdp.info/ — https://gitlab.onelab.info/getdp/getdp

### FrontISTR / MYSTRAN / FEBio / NGSolve
Large-scale nonlinear structures (FrontISTR); Nastran-like analysis (MYSTRAN); biomechanics nonlinear FEM (FEBio); Netgen + NGSolve FEM platform.

- https://www.frontistr.com/ — https://gitlab.com/FrontISTR-Commons/FrontISTR (main development; GitHub is a mirror)
- https://mystran.com/ — https://github.com/MystranSolver/MYSTRANSolver ![](https://shvyac.github.io/b/MystranSolver/MYSTRANSolver.svg)
- https://febio.org/ — https://github.com/febiosoftware/FEBio ![](https://shvyac.github.io/b/febiosoftware/FEBio.svg)
- https://ngsolve.org/ — https://github.com/NGSolve/ngsolve ![](https://shvyac.github.io/b/NGSolve/ngsolve.svg)

### Gridap.jl / JAX-FEM
Julia FEM toolbox with a high-level, math-like API for linear/nonlinear and multiphysics PDEs (Gridap.jl); GPU-accelerated differentiable FEM on JAX for inverse design and topology optimization (JAX-FEM).

- https://gridap.github.io/Gridap.jl/stable/ — https://github.com/gridap/Gridap.jl ![](https://shvyac.github.io/b/gridap/Gridap.jl.svg)
- https://deepmodeling.github.io/jax-fem/ — https://github.com/deepmodeling/jax-fem ![](https://shvyac.github.io/b/deepmodeling/jax-fem.svg)

### SolveTide
Solve heat and elasticity problems on a CPU and inspect gradients (learned reuse policy disabled).

- https://github.com/nazeeh111/SolveTide ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/nazeeh111/SolveTide.svg)

### Kratos Multiphysics
BSD-licensed C++/Python framework for parallel multi-disciplinary simulation — structures, fluids, DEM, FSI, and optimization applications.

- https://kratosmultiphysics.github.io/Kratos/
- https://github.com/KratosMultiphysics/Kratos ![](https://shvyac.github.io/b/KratosMultiphysics/Kratos.svg)

### OpenCourant (formerly OpenRadioss)
Explicit dynamics FEM solver for crash, impact, drop and blast simulation (AGPL-3.0). Siemens retired OpenRadioss and deleted its GitHub repository in Oct 2026 (now Simcenter Radioss / Radioss R&D program); OpenCourant is the community fork with full commit history, hosted under the Rocky Enterprise Software Foundation (RESF).

- https://opencourant.org/
- https://github.com/OpenCourant/OpenCourant ![](https://shvyac.github.io/b/OpenCourant/OpenCourant.svg)

---

## Boundary Element (BEM)

Surface-integral solvers for acoustics, electromagnetics, and exterior problems.

### Bempp
Python BEM platform for electrostatics, acoustics, and electromagnetics; Gmsh/VTK I/O and optional FEniCS FEM–BEM coupling.

- https://bempp.com/
- https://github.com/bempp

### scuff-em
BEM suite for electromagnetic scattering, Casimir/radiative heat transfer, and nanophotonics (EFIE / PMCHWT, RWG bases).

- https://github.com/HomerReid/scuff-em ![](https://shvyac.github.io/b/HomerReid/scuff-em.svg)
- http://homerreid.github.io/scuff-em-documentation/

### OpenBEM
MATLAB Helmholtz / acoustic BEM codes for 2D and 3D geometries.

- https://openbem.dk/

### Wavebody
MIT-licensed Rust library and CLI for first-order radiation and wave excitation of a single rigid body in deep water, with WAMIT GDF input and Option 1 export.

- https://github.com/cmccomb/wavebody

---

## CFD

Finite-volume, finite-element, and lattice-Boltzmann fluid solvers.

### OpenFOAM
Most widely used open-source CFD toolbox — incompressible/compressible flow, heat transfer, multiphase, reactions; large ecosystem. Latest OpenCFD release is v2606 (June 2026); its repositories moved to gitlab.com/openfoam in Nov 2025. The OpenFOAM Foundation's latest release is OpenFOAM 14 (July 2026).

- https://www.openfoam.com/ — https://gitlab.com/openfoam
- https://openfoam.org/
- https://github.com/OpenFOAM/OpenFOAM-dev ![](https://shvyac.github.io/b/OpenFOAM/OpenFOAM-dev.svg)

### SU2
Multiphysics PDE solver with gradient-based aerodynamic shape optimization and adjoint capabilities.

- https://su2code.github.io/
- https://github.com/su2code/SU2 ![](https://shvyac.github.io/b/su2code/SU2.svg)

### Nektar++ / Lethe
Spectral/hp element CFD (Nektar++); high-order CG CFD–DEM (Lethe).

- https://www.nektar.info/ — https://gitlab.nektar.info/nektar/nektar
- https://chaos-polymtl.github.io/lethe/ — https://github.com/chaos-polymtl/lethe ![](https://shvyac.github.io/b/chaos-polymtl/lethe.svg)

### PyFR
Python framework for high-order flux reconstruction CFD on unstructured grids — compressible / incompressible Navier–Stokes with GPU backends (CUDA, HIP, OpenCL, Metal) and OpenMP; latest v3.x.

- https://www.pyfr.org/
- https://github.com/PyFR/PyFR ![](https://shvyac.github.io/b/PyFR/PyFR.svg)

### Palabos / waLBerla / OpenLB
Lattice Boltzmann Method (LBM) CFD frameworks for complex flows and HPC.

- https://palabos.unige.ch/ — https://gitlab.com/unigespc/palabos
- https://www.walberla.net/ — https://github.com/lssfau/walberla ![](https://shvyac.github.io/b/lssfau/walberla.svg) (mirror of the official FAU GitLab)
- https://www.openlb.net/ — https://gitlab.com/openlb/release

### Fire Dynamics Simulator (FDS)
NIST fire-driven flow CFD with Smokeview visualization.

- https://pages.nist.gov/fds-smv/
- https://github.com/firemodels/fds ![](https://shvyac.github.io/b/firemodels/fds.svg)

### Code_Saturne / Nek5000 / nekRS
EDF industrial CFD (Code_Saturne); spectral-element CFD (Nek5000 / nekRS).

- https://www.code-saturne.org/
- https://nek5000.mcs.anl.gov/ — https://github.com/Nek5000/Nek5000 ![](https://shvyac.github.io/b/Nek5000/Nek5000.svg)
- https://github.com/Nek5000/nekRS ![](https://shvyac.github.io/b/Nek5000/nekRS.svg)

### JAX-Fluids / XLB
GPU-accelerated, differentiable CFD in Python for physics-based ML — compressible/multiphase finite-volume (JAX-Fluids) and lattice Boltzmann on JAX / NVIDIA Warp (XLB).

- https://github.com/tumaer/JAXFLUIDS ![](https://shvyac.github.io/b/tumaer/JAXFLUIDS.svg)
- https://github.com/Autodesk/XLB ![](https://shvyac.github.io/b/Autodesk/XLB.svg)

### MFC / Trixi.jl
Exascale-capable GPU solver for compressible multiphase flows (Fortran, MIT; MFC); adaptive high-order discontinuous Galerkin framework for hyperbolic conservation laws in Julia (MIT; Trixi.jl).

- https://mflowcode.github.io/ — https://github.com/MFlowCode/MFC ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/MFlowCode/MFC.svg)
- https://trixi-framework.github.io/ — https://github.com/trixi-framework/Trixi.jl ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/trixi-framework/Trixi.jl.svg)

---

## Multibody / structural dynamics

Rigid and flexible multibody dynamics, mechanisms, and vehicle/robot simulation.

### Project Chrono
Multiphysics multibody platform — vehicles, robots, granular/DEM contact, FEA co-simulation.

- https://projectchrono.org/
- https://github.com/projectchrono/chrono ![](https://shvyac.github.io/b/projectchrono/chrono.svg)

### MBDyn / Simbody / EXUDYN
General-purpose MBD (MBDyn); articulated biomechanics/robotics (Simbody); Python/C++ flexible multibody (EXUDYN).

- https://www.mbdyn.org/ — https://public.gitlab.polimi.it/DAER/mbdyn
- https://github.com/simbody/simbody ![](https://shvyac.github.io/b/simbody/simbody.svg)
- https://github.com/jgerstmayr/EXUDYN ![](https://shvyac.github.io/b/jgerstmayr/EXUDYN.svg)

### OpenSim / Pinocchio / Drake
Musculoskeletal dynamics (OpenSim); fast rigid-body dynamics for robotics (Pinocchio); robotics & control toolbox with dynamics (Drake).

- https://opensim.stanford.edu/ — https://github.com/opensim-org
- https://github.com/stack-of-tasks/pinocchio ![](https://shvyac.github.io/b/stack-of-tasks/pinocchio.svg)
- https://drake.mit.edu/ — https://github.com/RobotLocomotion/drake ![](https://shvyac.github.io/b/RobotLocomotion/drake.svg)

### MuJoCo
Google DeepMind's Multi-Joint dynamics with Contact — fast, accurate rigid-body / contact physics engine for robotics, biomechanics, and RL (Apache-2.0; GPU/JAX via MJX and MuJoCo Warp).

- https://mujoco.org/
- https://github.com/google-deepmind/mujoco ![](https://shvyac.github.io/b/google-deepmind/mujoco.svg)

### Newton
GPU-accelerated, differentiable physics engine built on NVIDIA Warp for robotics and simulation research (Apache-2.0); contributed by Disney Research, Google DeepMind and NVIDIA to the Linux Foundation, with MuJoCo Warp as one of its solvers (1.0 in Mar 2026).

- https://newton-physics.github.io/newton/stable/
- https://github.com/newton-physics/newton ![](https://shvyac.github.io/b/newton-physics/newton.svg)

### Siconos
Non-smooth dynamical systems — unilateral contact, impacts and Coulomb friction for rigid multibody systems (C++ / Python); includes a slider-crank with clearance tutorial, useful for piston-slap / joint-clearance studies.

- https://nonsmooth.gricad-pages.univ-grenoble-alpes.fr/siconos/
- https://github.com/siconos/siconos ![](https://shvyac.github.io/b/siconos/siconos.svg)

### Open Dynamics Engine (ODE)
Long-standing rigid-body dynamics library (C/C++, LGPL-2.1+ or BSD) with hinge/slider/ball joints, collision detection and friction.

- https://www.ode.org/ — https://bitbucket.org/odedevs/ode/

### OpenMBD
Python multibody dynamics simulator for biomechanics research and education — rigid bodies, joints, penalty-based contact, 3D viewer (GPL-3.0).

- https://gtbiomech.github.io/OpenMBD/
- https://github.com/gtbiomech/OpenMBD ![](https://shvyac.github.io/b/gtbiomech/OpenMBD.svg)

### OpenFAST
NLR (formerly NREL) aero-servo-elastic wind turbine dynamics (coupled CFD/structural loads workflows).

- https://openfast.readthedocs.io/
- https://github.com/OpenFAST/openfast ![](https://shvyac.github.io/b/OpenFAST/openfast.svg)

---

## Particle methods (MD / DEM / SPH / PIC)

Molecular dynamics, discrete element, smoothed particle hydrodynamics, and particle-in-cell codes.

### LAMMPS
Large-scale Atomic/Molecular Massively Parallel Simulator — materials MD, coarse-grained and mesoscale particle models.

- https://www.lammps.org/
- https://github.com/lammps/lammps ![](https://shvyac.github.io/b/lammps/lammps.svg)

### GROMACS
High-performance molecular dynamics for biomolecules and soft matter; strong GPU support.

- https://www.gromacs.org/
- https://github.com/gromacs/gromacs ![](https://shvyac.github.io/b/gromacs/gromacs.svg)

### DualSPHysics / SPHERA / PySPH
SPH free-surface / coastal / industrial flows (DualSPHysics); engineering SPH (SPHERA); Python SPH framework (PySPH).

- https://dual.sphysics.org/ — https://github.com/DualSPHysics/DualSPHysics ![](https://shvyac.github.io/b/DualSPHysics/DualSPHysics.svg)
- https://github.com/GiordanoAgateRSE/SPHERA ![](https://shvyac.github.io/b/GiordanoAgateRSE/SPHERA.svg)
- https://pysph.readthedocs.io/ — https://github.com/pypr/pysph ![](https://shvyac.github.io/b/pypr/pysph.svg)

### LIGGGHTS / Yade / MercuryDPM
DEM for granular materials and industrial particle processes.

- https://www.cfdem.com/liggghtsr-open-source-discrete-element-method-particle-simulation-code — https://github.com/CFDEMproject/LIGGGHTS-PUBLIC ![](https://shvyac.github.io/b/CFDEMproject/LIGGGHTS-PUBLIC.svg) (commercial successor: Aspherix)
- https://yade-dem.org/ — https://gitlab.com/yade-dev/trunk
- https://www.mercurydpm.org/ — https://bitbucket.org/mercurydpm/mercurydpm

### WarpX / PIConGPU / Smilei
Exascale electromagnetic PIC (WarpX); GPU PIC (PIConGPU); plasma PIC (Smilei).

- https://warpx.readthedocs.io/ — https://github.com/BLAST-WarpX/warpx ![](https://shvyac.github.io/b/BLAST-WarpX/warpx.svg)
- https://picongpu.readthedocs.io/ — https://github.com/ComputationalRadiationPhysics/picongpu ![](https://shvyac.github.io/b/ComputationalRadiationPhysics/picongpu.svg)
- https://smileipic.github.io/Smilei/ — https://github.com/SmileiPIC/Smilei ![](https://shvyac.github.io/b/SmileiPIC/Smilei.svg)

### HOOMD-blue / OpenMM
GPU-accelerated MD for soft matter (HOOMD-blue); high-performance biomolecular MD toolkit (OpenMM).

- https://glotzerlab.engin.umich.edu/hoomd-blue/ — https://github.com/glotzerlab/hoomd-blue ![](https://shvyac.github.io/b/glotzerlab/hoomd-blue.svg)
- https://openmm.org/ — https://github.com/openmm/openmm ![](https://shvyac.github.io/b/openmm/openmm.svg)

---

## Acoustics / vibroacoustics

Wave propagation, room/outdoor acoustics, and coupled vibroacoustic solvers.

### FEM vibroacoustics (Code_Aster / Elmer / CalculiX)
Structural–acoustic coupling via industrial FEM suites (see FEM section).

- https://code-aster.org/
- https://www.elmerfem.org/
- https://www.dhondt.de/

### Acoustic BEM (Bempp / OpenBEM / scuff-em)
Exterior and interior Helmholtz / EM–acoustic boundary-element solvers (see BEM section).

- https://bempp.com/
- https://openbem.dk/
- http://homerreid.github.io/scuff-em-documentation/

### k-Wave
MATLAB/C++ toolbox for time-domain acoustic and ultrasound wavefields. v1.4.x is the last full k-Wave-I release; its successor k-Wave-II is developed in a separate repository. Python interface via k-wave-python.

- http://www.k-wave.org/
- https://github.com/ucl-bug/k-wave ![](https://shvyac.github.io/b/ucl-bug/k-wave.svg)
- https://github.com/ucl-bug/k-wave-ii ![](https://shvyac.github.io/b/ucl-bug/k-wave-ii.svg)
- https://github.com/waltsims/k-wave-python ![](https://shvyac.github.io/b/waltsims/k-wave-python.svg)

### GetDP / ONELAB acoustics
Coupled FEM acoustics and multiphysics via GetDP + Gmsh/ONELAB workflows.

- https://getdp.info/
- https://onelab.info/

### pyroomacoustics
Python package for room acoustics simulation (image source model and ray tracing) and array signal processing (MIT).

- https://pyroomacoustics.readthedocs.io/
- https://github.com/LCAV/pyroomacoustics ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/LCAV/pyroomacoustics.svg)

---

## Electronic circuits / electromagnetics

Circuit (SPICE) simulators and electromagnetic field solvers. See also Elmer / GetDP (FEM electromagnetics) and scuff-em (BEM). Freeware but closed-source tools such as LTspice and QSPICE are out of scope.

### ngspice
Open-source mixed-signal SPICE simulator (successor of Berkeley SPICE3f5); built into KiCad and used as a backend by Qucs-S and PySpice.

- https://ngspice.sourceforge.io/ — https://sourceforge.net/p/ngspice/ngspice/

### Xyce
Sandia's massively parallel, SPICE-compatible circuit simulator for large analog circuits (GPL v3).

- https://xyce.sandia.gov/ — https://github.com/Xyce/Xyce ![](https://shvyac.github.io/b/Xyce/Xyce.svg)

### Qucs-S / PySpice
GUI schematic capture and simulation front end driving ngspice, Xyce, or QucsatorRF (Qucs-S); Python interface to ngspice / Xyce for scripted circuit analysis (PySpice; docs site not updated since 2021).

- https://ra3xdh.github.io/ — https://github.com/ra3xdh/qucs_s ![](https://shvyac.github.io/b/ra3xdh/qucs_s.svg)
- https://pyspice.fabrice-salvaire.fr/ — https://github.com/PySpice-org/PySpice ![](https://shvyac.github.io/b/PySpice-org/PySpice.svg)

### openEMS / Meep
FDTD electromagnetic field solvers — antennas and PCB/RF structures with MATLAB/Octave/Python interfaces (openEMS); nanophotonics and general EM with Python scripting (Meep, MIT).

- https://www.openems.de/ — https://github.com/thliebig/openEMS-Project ![](https://shvyac.github.io/b/thliebig/openEMS-Project.svg)
- https://meep.readthedocs.io/ — https://github.com/NanoComp/meep ![](https://shvyac.github.io/b/NanoComp/meep.svg)

### Palace
AWS 3D finite-element solver for computational electromagnetics (eigenmodes, frequency/time domain, electrostatics, magnetostatics), used e.g. for superconducting quantum circuits; built on MFEM.

- https://awslabs.github.io/palace/stable/ — https://github.com/awslabs/palace ![](https://shvyac.github.io/b/awslabs/palace.svg)

### gprMax
FDTD electromagnetic wave simulator for ground-penetrating radar, antennas and bioelectromagnetics (Python with GPU support, GPL-3.0).

- https://www.gprmax.org/
- https://github.com/gprMax/gprMax ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/gprMax/gprMax.svg)

---

## Combustion / reacting flows

Chemical kinetics, reacting CFD, and fire/combustion packages.

### Cantera
Chemical kinetics, thermodynamics, and transport library — mechanisms, 0D/1D reactors, and CFD coupling.

- https://cantera.org/
- https://github.com/Cantera/cantera ![](https://shvyac.github.io/b/Cantera/cantera.svg)

### OpenFOAM reacting / combustion solvers
Built-in reacting / chemistry / combustion packages on the OpenFOAM toolboxes.

- https://www.openfoam.com/documentation/overview
- https://openfoam.org/

### Fire Dynamics Simulator (FDS)
Fire-driven reacting buoyancy flows (see also CFD).

- https://pages.nist.gov/fds-smv/
- https://github.com/firemodels/fds ![](https://shvyac.github.io/b/firemodels/fds.svg)

### PeleC / PeleLMeX / PelePhysics
AMReX-based compressible and low-Mach reacting flow solvers (DOE Exascale combustion stack, now published as the Pele Suite).

- https://pele-suite.github.io/
- https://github.com/Pele-Suite

### CoolProp
Open-source thermodynamic and transport properties (useful adjunct for reacting-flow workflows).

- https://coolprop.org/
- https://github.com/CoolProp/CoolProp ![](https://shvyac.github.io/b/CoolProp/CoolProp.svg)

---

## Weather / climate

Numerical weather prediction (NWP), Earth-system / climate models, and machine-learning weather forecasting. Check each model's license for trained weights before use.

### WRF / MPAS
Weather Research and Forecasting model — the most widely used open limited-area NWP model (NCAR); MPAS-Atmosphere, unstructured Voronoi-mesh global-to-regional model (NCAR / LANL).

- https://www.mmm.ucar.edu/models/wrf — https://github.com/wrf-model/WRF ![](https://shvyac.github.io/b/wrf-model/WRF.svg)
- https://mpas-dev.github.io/ — https://github.com/MPAS-Dev/MPAS-Model ![](https://shvyac.github.io/b/MPAS-Dev/MPAS-Model.svg)

### UFS Weather Model
NOAA Unified Forecast System built on the FV3 dynamical core — the community model behind the operational GFS.

- https://ufs.epic.noaa.gov/
- https://github.com/ufs-community/ufs-weather-model ![](https://shvyac.github.io/b/ufs-community/ufs-weather-model.svg)

### ICON
Icosahedral nonhydrostatic weather and climate model of DWD / MPI-M; open source under BSD-3-Clause since 2024.

- https://www.icon-model.org/
- https://gitlab.dkrz.de/icon/icon-model

### CESM / E3SM
Coupled Earth-system models for climate simulation — atmosphere, ocean, land, sea ice (CESM by NCAR; E3SM by US DOE).

- https://www.cesm.ucar.edu/ — https://github.com/ESCOMP/CESM ![](https://shvyac.github.io/b/ESCOMP/CESM.svg)
- https://e3sm.org/ — https://github.com/E3SM-Project/E3SM ![](https://shvyac.github.io/b/E3SM-Project/E3SM.svg)

### Oceananigans.jl
CliMA's Julia library for fast, flexible ocean-flavored fluid dynamics (nonhydrostatic and hydrostatic) on CPUs and GPUs — LES, process studies and the ocean component of the CliMA Earth-system model (MIT).

- https://clima.github.io/OceananigansDocumentation/stable/
- https://github.com/CliMA/Oceananigans.jl ![](https://shvyac.github.io/b/CliMA/Oceananigans.jl.svg)

### Anemoi / AIFS
ECMWF framework for training and running ML weather models (datasets, graphs, models, training, inference); ECMWF's operational AI forecast AIFS is built on it (weights CC BY 4.0).

- https://anemoi.readthedocs.io/ — https://github.com/ecmwf/anemoi-core ![](https://shvyac.github.io/b/ecmwf/anemoi-core.svg)
- https://huggingface.co/ecmwf/aifs-single-1.1

### GraphCast / GenCast / NeuralGCM
Google DeepMind ML medium-range forecasting — deterministic GraphCast and ensemble GenCast (repo renamed from graphcast to weathernext); NeuralGCM, a hybrid differentiable dynamical core + ML atmosphere model.

- https://github.com/google-deepmind/weathernext ![](https://shvyac.github.io/b/google-deepmind/weathernext.svg)
- https://neuralgcm.readthedocs.io/ — https://github.com/neuralgcm/neuralgcm ![](https://shvyac.github.io/b/neuralgcm/neuralgcm.svg)

### Earth2Studio / Aurora / Pangu-Weather
NVIDIA framework for running AI weather/climate models (FourCastNet and others); Microsoft Aurora Earth-system foundation model; Huawei Pangu-Weather 3D transformer forecaster.

- https://nvidia.github.io/earth2studio/ — https://github.com/NVIDIA/earth2studio ![](https://shvyac.github.io/b/NVIDIA/earth2studio.svg)
- https://microsoft.github.io/aurora/ — https://github.com/microsoft/aurora ![](https://shvyac.github.io/b/microsoft/aurora.svg)
- https://github.com/198808xc/Pangu-Weather ![](https://shvyac.github.io/b/198808xc/Pangu-Weather.svg)

---

## Quantum / electronic structure / quantum dynamics

DFT, many-body electronic structure, and open quantum systems.

### Quantum ESPRESSO
Plane-wave DFT / electronic-structure suite for materials and molecules; large user community.

- https://www.quantum-espresso.org/
- https://gitlab.com/QEF/q-e

### ABINIT / CP2K / SIESTA / GPAW
Plane-wave and localized-orbital DFT codes for solids, chemistry, and nanosystems.

- https://www.abinit.org/ — https://github.com/abinit/abinit ![](https://shvyac.github.io/b/abinit/abinit.svg)
- https://www.cp2k.org/ — https://github.com/cp2k/cp2k ![](https://shvyac.github.io/b/cp2k/cp2k.svg)
- https://gitlab.com/siesta-project/siesta
- https://gpaw.readthedocs.io/ — https://gitlab.com/gpaw/gpaw

### QuTiP
Quantum Toolbox in Python — open quantum systems, master equations, and quantum optics dynamics.

- https://qutip.org/
- https://github.com/qutip/qutip ![](https://shvyac.github.io/b/qutip/qutip.svg)

### NWChem / Psi4 / PySCF
Computational chemistry suites (NWChem); quantum chemistry (Psi4); Python quantum chemistry (PySCF).

- https://nwchemgit.github.io/ — https://github.com/nwchemgit/nwchem ![](https://shvyac.github.io/b/nwchemgit/nwchem.svg)
- https://psicode.org/ — https://github.com/psi4/psi4 ![](https://shvyac.github.io/b/psi4/psi4.svg)
- https://pyscf.org/ — https://github.com/pyscf/pyscf ![](https://shvyac.github.io/b/pyscf/pyscf.svg)

### Yambo / BerkeleyGW / Octopus
Many-body perturbation theory / GW-BSE (Yambo, BerkeleyGW); real-space TDDFT (Octopus).

- https://www.yambo-code.eu/ — https://github.com/yambo-code/yambo ![](https://shvyac.github.io/b/yambo-code/yambo.svg)
- https://berkeleygw.org/ — https://berkeleygw.org/download/ (source tarballs; the former BGW-public GitHub repo is gone)
- https://octopus-code.org/ — https://gitlab.com/octopus-code/octopus

---

## Linear algebra & parallel solvers

Sparse iterative/direct solvers and HPC numerical libraries that underpin many of the codes above.

### PETSc (+ TAO)
Portable Extensible Toolkit for Scientific Computation — Krylov solvers, preconditioners, nonlinear/time steppers, and TAO optimization; C/Fortran/Python (petsc4py).

- https://petsc.org/
- https://gitlab.com/petsc/petsc
- https://github.com/petsc/petsc ![](https://shvyac.github.io/b/petsc/petsc.svg)

### Trilinos
Package ecosystem for HPC linear algebra, solvers, discretizations, and multiphysics (Belos, Ifpack2, MueLu, Tpetra, …).

- https://trilinos.github.io/
- https://github.com/trilinos/Trilinos ![](https://shvyac.github.io/b/trilinos/Trilinos.svg)

### hypre
High-performance parallel multigrid preconditioners and solvers for large sparse systems (BoomerAMG, etc.).

- https://computing.llnl.gov/projects/hypre-scalable-linear-solvers-multigrid-methods
- https://github.com/hypre-space/hypre ![](https://shvyac.github.io/b/hypre-space/hypre.svg)

### AMGX / Ginkgo
GPU-accelerated sparse iterative solvers — NVIDIA's distributed algebraic multigrid and Krylov library (AMGX); portable C++ sparse linear algebra with CUDA / HIP / SYCL / OpenMP backends (Ginkgo).

- https://github.com/NVIDIA/AMGX ![](https://shvyac.github.io/b/NVIDIA/AMGX.svg)
- https://gko-project.org/ — https://github.com/ginkgo-project/ginkgo ![](https://shvyac.github.io/b/ginkgo-project/ginkgo.svg)

### AMGCL
Header-only C++ library for solving large sparse linear systems with algebraic multigrid; OpenMP, OpenCL, CUDA and MPI support (MIT).

- https://amgcl.readthedocs.io/
- https://github.com/ddemidov/amgcl ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/ddemidov/amgcl.svg)

### SuperLU / MUMPS / SuiteSparse
Sparse direct solvers — SuperLU / SuperLU_DIST; MUMPS multifrontal; SuiteSparse (UMFPACK, CHOLMOD, SPQR, …).

- https://portal.nersc.gov/project/sparse/superlu/ — https://github.com/xiaoyeli/superlu ![](https://shvyac.github.io/b/xiaoyeli/superlu.svg)
- https://mumps-solver.org/
- https://people.engr.tamu.edu/davis/suitesparse.html — https://github.com/DrTimothyAldenDavis/SuiteSparse ![](https://shvyac.github.io/b/DrTimothyAldenDavis/SuiteSparse.svg)

### Eigen / OpenBLAS
Dense linear algebra building blocks used inside many solvers.

- https://libeigen.gitlab.io/ — https://gitlab.com/libeigen/eigen
- https://openmathlib.org/OpenBLAS/ — https://github.com/OpenMathLib/OpenBLAS ![](https://shvyac.github.io/b/OpenMathLib/OpenBLAS.svg)

### Dakota
Sandia toolkit for optimization, UQ, and model calibration wrapped around simulation codes.

- https://dakota.sandia.gov/
- https://github.com/snl-dakota/dakota ![](https://shvyac.github.io/b/snl-dakota/dakota.svg)

### preCICE
Coupling library for partitioned multiphysics (FSI, conjugate heat transfer) with ready adapters for OpenFOAM, CalculiX, Code_Aster, deal.II, FEniCS, SU2, and more.

- https://precice.org/
- https://github.com/precice/precice ![](https://shvyac.github.io/b/precice/precice.svg)

---

## Mesh / pre-post (brief)

Geometry meshing and visualization typically paired with the solvers above (not a full CAD list).

### Gmsh
Open-source 3D FE mesh generator with CAD kernel options, `.geo` scripting, and post-processing.

- https://gmsh.info/
- https://gitlab.onelab.info/gmsh/gmsh

### Netgen / SALOME / meshio
Tetrahedral meshing (Netgen); CAD/mesh pre-post platform (SALOME); mesh format I/O in Python (meshio).

- https://ngsolve.org/ — https://github.com/NGSolve/netgen ![](https://shvyac.github.io/b/NGSolve/netgen.svg)
- https://www.salome-platform.org/
- https://github.com/nschloe/meshio ![](https://shvyac.github.io/b/nschloe/meshio.svg)

### ParaView / VTK / VisIt
Scientific visualization for CFD/FEM results (ParaView, VTK); VisIt for large parallel datasets.

- https://www.paraview.org/ — https://github.com/Kitware/ParaView ![](https://shvyac.github.io/b/Kitware/ParaView.svg)
- https://vtk.org/ — https://github.com/Kitware/VTK ![](https://shvyac.github.io/b/Kitware/VTK.svg)
- https://visit-dav.github.io/visit-website/ — https://github.com/visit-dav/visit ![](https://shvyac.github.io/b/visit-dav/visit.svg)

---

## Related lists

- https://github.com/shvyac/awesome-cad-cam-cae ![](https://shvyac.github.io/b/shvyac/awesome-cad-cam-cae.svg) — CAD / CAE / EDA / formats (broader toolchain)
- https://github.com/mlightcad/awesome-cad ![](https://shvyac.github.io/b/mlightcad/awesome-cad.svg) — open-source CAD software & libraries
- https://github.com/kimimgo/awesome-ai-cae ![](https://shvyac.github.io/b/kimimgo/awesome-ai-cae.svg) — AI-callable CAE/CAD tooling
- https://awesome.re/ — Awesome manifesto

---

## Contributing

PRs and issues welcome. Prefer **open-source solvers** with durable official or GitHub URLs, a short blurb, and clear category fit. Avoid CAD-only apps (point those to [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae)). Keep EN and JA READMEs in sync.

License for this list: content is dedicated to the public domain where possible; individual linked projects retain their own licenses (GPL, LGPL, BSD, Apache-2.0, etc).

---

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
