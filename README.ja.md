# Awesome Open-Source Solvers（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English README](README.md)

オープンソースの**ソルバ**と科学計算スタックのキュレーション — FEM、BEM、CFD、マルチボディ／ダイナミクス、粒子法、音響、電子回路／電磁界、燃焼、気象／気候、量子、および線形代数・メッシュ補助。公式ドキュメントや GitHub のある耐久性の高いプロジェクトを優先。CAD/CAE リストとの重複は可。本リストは CAD アプリではなく**ソルバ**に焦点を当てる。バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [有限要素法（FEM）](#有限要素法fem)
- [境界要素法（BEM）](#境界要素法bem)
- [CFD](#cfd)
- [マルチボディ／構造ダイナミクス](#マルチボディ構造ダイナミクス)
- [粒子法（MD / DEM / SPH / PIC）](#粒子法md--dem--sph--pic)
- [音響／構造音響](#音響構造音響)
- [電子回路／電磁界](#電子回路電磁界)
- [燃焼／反応流れ](#燃焼反応流れ)
- [気象／気候](#気象気候)
- [量子／電子構造／量子ダイナミクス](#量子電子構造量子ダイナミクス)
- [線形代数と並列ソルバ](#線形代数と並列ソルバ)
- [メッシュ／プリポスト（簡潔）](#メッシュプリポスト簡潔)
- [関連リスト](#関連リスト)
- [コントリビューション](#コントリビューション)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## 有限要素法（FEM）

構造・熱・マルチフィジックス PDE 向けのライブラリおよび産業／研究用 FEM コード。

### deal.II
適応・並列・行列フリー離散化向けの C++ FEM ライブラリ。ノート PC から HPC まで。チュートリアルとコミュニティが充実。

- https://dealii.org/
- https://github.com/dealii/dealii ![](https://shvyac.github.io/b/dealii/dealii.svg)

### FEniCS / DOLFINx
変分定式化と連成 PDE を迅速に書ける Python ファーストの FEM プラットフォーム（FEniCSx / DOLFINx）。

- https://fenicsproject.org/
- https://github.com/FEniCS

### AgentFEM
FEniCSx/DOLFINx と PETSc を基盤とする、構造力学・熱伝導解析向けの Python 有限要素ワークフロー。研究者、スクリプト、AI エージェントが共通のモデル・結果インタフェースを利用でき、再現可能な例題とパラメータ解析を備える。

- https://haoming-luo.github.io/agentfem/
- https://github.com/haoming-luo/agentfem ![](https://shvyac.github.io/b/haoming-luo/agentfem.svg)

### QF Solver
構造力学向けのオープンソース Python FEM ソルバ。静的・動的解析、モーダル法、一部の非線形定式化に対応し、数値検証資料と技術ドキュメントを備える（Apache-2.0、ドキュメントは主にフランス語）。

- https://qfsolver.org/
- https://github.com/emptiesvoid-cloud/QF_solver ![](https://shvyac.github.io/b/emptiesvoid-cloud/QF_solver.svg)

### MFEM
高次手法・GPU/HPC・研究向け離散化（Galerkin、DG、混合、DPG）のための軽量でスケーラブルな C++ FEM ツールボックス。

- https://mfem.org/
- https://github.com/mfem/mfem ![](https://shvyac.github.io/b/mfem/mfem.svg)

### CalculiX
Abaqus 風のオープンソース 3D 構造 FEM（ccx ソルバ + cgx）。FreeCAD FEM や PrePoMax GUI と広く併用。

- https://www.dhondt.de/
- https://github.com/Dhondtguido/CalculiX ![](https://shvyac.github.io/b/Dhondtguido/CalculiX.svg)
- https://github.com/calculix

### Code_Aster
EDF の産業向け構造力学／マルチフィジックス FEM スイート。プリ／ポストは SALOME-Meca と組み合わせることが多い。

- https://code-aster.org/
- https://gitlab.com/codeaster

### Elmer
流体・固体・電磁・熱および連成問題向けのオープンなマルチフィジックス FEM。GUI と並列ソルバあり。

- https://www.elmerfem.org/
- https://github.com/ElmerCSC/elmerfem ![](https://shvyac.github.io/b/ElmerCSC/elmerfem.svg)

### FreeFEM / SfePy / Firedrake / scikit-fem
カスタム物理や研究向けに、DSL または Python インタフェースを持つ PDE/FEM プラットフォーム。

- https://freefem.org/ — https://github.com/FreeFem/FreeFem-sources ![](https://shvyac.github.io/b/FreeFem/FreeFem-sources.svg)
- https://sfepy.org/ — https://github.com/sfepy/sfepy ![](https://shvyac.github.io/b/sfepy/sfepy.svg)
- https://www.firedrakeproject.org/ — https://github.com/firedrakeproject/firedrake ![](https://shvyac.github.io/b/firedrakeproject/firedrake.svg)
- https://scikit-fem.readthedocs.io/ — https://github.com/kinnala/scikit-fem ![](https://shvyac.github.io/b/kinnala/scikit-fem.svg)

### MOOSE / libMesh / GetDP
libMesh 上のマルチフィジックス環境（MOOSE）。GetDP は連成 FEM（しばしば Gmsh/ONELAB と併用）。

- https://mooseframework.inl.gov/ — https://github.com/idaholab/moose ![](https://shvyac.github.io/b/idaholab/moose.svg)
- https://libmesh.github.io/ — https://github.com/libMesh/libmesh ![](https://shvyac.github.io/b/libMesh/libmesh.svg)
- https://getdp.info/ — https://gitlab.onelab.info/getdp/getdp

### FrontISTR / MYSTRAN / FEBio / NGSolve
大規模非線形構造（FrontISTR）；Nastran 風解析（MYSTRAN）；生体力学の非線形 FEM（FEBio）；Netgen + NGSolve FEM プラットフォーム。

- https://www.frontistr.com/ — https://gitlab.com/FrontISTR-Commons/FrontISTR （主開発。GitHub はミラー）
- https://mystran.com/ — https://github.com/MystranSolver/MYSTRANSolver ![](https://shvyac.github.io/b/MystranSolver/MYSTRANSolver.svg)
- https://febio.org/ — https://github.com/febiosoftware/FEBio ![](https://shvyac.github.io/b/febiosoftware/FEBio.svg)
- https://ngsolve.org/ — https://github.com/NGSolve/ngsolve ![](https://shvyac.github.io/b/NGSolve/ngsolve.svg)

### Gridap.jl / JAX-FEM
数式に近い高水準 API で線形・非線形・マルチフィジックス PDE を記述できる Julia の FEM ツールボックス（Gridap.jl）、逆設計やトポロジー最適化向けに JAX 上で GPU 加速された微分可能 FEM（JAX-FEM）。

- https://gridap.github.io/Gridap.jl/stable/ — https://github.com/gridap/Gridap.jl ![](https://shvyac.github.io/b/gridap/Gridap.jl.svg)
- https://deepmodeling.github.io/jax-fem/ — https://github.com/deepmodeling/jax-fem ![](https://shvyac.github.io/b/deepmodeling/jax-fem.svg)

### SolveTide
CPU 上で熱伝導・弾性問題を解き、勾配を確認できるソルバ（学習済み再利用ポリシーは無効）。

- https://github.com/nazeeh111/SolveTide ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/nazeeh111/SolveTide.svg)

### Kratos Multiphysics
並列マルチディシプリン・シミュレーション向けの BSD ライセンス C++/Python フレームワーク — 構造・流体・DEM・FSI・最適化アプリケーション。

- https://kratosmultiphysics.github.io/Kratos/
- https://github.com/KratosMultiphysics/Kratos ![](https://shvyac.github.io/b/KratosMultiphysics/Kratos.svg)

### OpenCourant（旧 OpenRadioss）
衝突・衝撃・落下・爆発解析向けの陽解法動的 FEM ソルバ（AGPL-3.0）。Siemens は 2026年10月に OpenRadioss を終了し GitHub リポジトリを削除（現在は Simcenter Radioss / Radioss R&D プログラム）。OpenCourant は全コミット履歴を引き継いだコミュニティフォークで、Rocky Enterprise Software Foundation（RESF）傘下で運営。

- https://opencourant.org/
- https://github.com/OpenCourant/OpenCourant ![](https://shvyac.github.io/b/OpenCourant/OpenCourant.svg)

---

## 境界要素法（BEM）

音響・電磁・外部問題向けの表面積分ソルバ。

### Bempp
静電・音響・電磁向けの Python BEM プラットフォーム。Gmsh/VTK I/O、FEniCS による FEM–BEM 連成も可能。

- https://bempp.com/
- https://github.com/bempp

### scuff-em
電磁散乱、Casimir／放射熱伝達、ナノフォトニクス向け BEM スイート（EFIE / PMCHWT、RWG 基底）。

- https://github.com/HomerReid/scuff-em ![](https://shvyac.github.io/b/HomerReid/scuff-em.svg)
- http://homerreid.github.io/scuff-em-documentation/

### OpenBEM
2D／3D 幾何向けの MATLAB Helmholtz／音響 BEM コード集。

- https://openbem.dk/

### Wavebody
深水中の単一剛体について、一次の放射流体力係数と波浪強制力を計算する MIT ライセンスの Rust ライブラリと CLI。WAMIT GDF 形式の入力と Option 1 形式の出力に対応。

- https://github.com/cmccomb/wavebody

---

## CFD

有限体積・有限要素・格子ボルツマンによる流体ソルバ。

### OpenFOAM
最も広く使われるオープンソース CFD ツールボックス — 非圧縮／圧縮流れ、伝熱、多相、反応。大きな生態系。OpenCFD 版の最新は v2606（2026年6月）。同版のリポジトリは 2025年11月に gitlab.com/openfoam へ移転。OpenFOAM Foundation 版の最新は OpenFOAM 14（2026年7月）。

- https://www.openfoam.com/ — https://gitlab.com/openfoam
- https://openfoam.org/
- https://github.com/OpenFOAM/OpenFOAM-dev ![](https://shvyac.github.io/b/OpenFOAM/OpenFOAM-dev.svg)

### SU2
勾配ベースの空力形状最適化と随伴機能を備えたマルチフィジックス PDE ソルバ。

- https://su2code.github.io/
- https://github.com/su2code/SU2 ![](https://shvyac.github.io/b/su2code/SU2.svg)

### Nektar++ / Lethe
スペクトル／hp 要素 CFD（Nektar++）；高次 CG CFD–DEM（Lethe）。

- https://www.nektar.info/ — https://gitlab.nektar.info/nektar/nektar
- https://chaos-polymtl.github.io/lethe/ — https://github.com/chaos-polymtl/lethe ![](https://shvyac.github.io/b/chaos-polymtl/lethe.svg)

### PyFR
非構造格子上の高次 Flux Reconstruction 法による Python CFD フレームワーク — 圧縮性／非圧縮性 Navier–Stokes。GPU バックエンド（CUDA、HIP、OpenCL、Metal）と OpenMP に対応。最新は v3.x。

- https://www.pyfr.org/
- https://github.com/PyFR/PyFR ![](https://shvyac.github.io/b/PyFR/PyFR.svg)

### Palabos / waLBerla / OpenLB
複雑流れと HPC 向けの格子ボルツマン法（LBM）CFD フレームワーク。

- https://palabos.unige.ch/ — https://gitlab.com/unigespc/palabos
- https://www.walberla.net/ — https://github.com/lssfau/walberla ![](https://shvyac.github.io/b/lssfau/walberla.svg) （公式 FAU GitLab のミラー）
- https://www.openlb.net/ — https://gitlab.com/openlb/release

### Fire Dynamics Simulator (FDS)
NIST の火災駆動流れ CFD。Smokeview 可視化付き。

- https://pages.nist.gov/fds-smv/
- https://github.com/firemodels/fds ![](https://shvyac.github.io/b/firemodels/fds.svg)

### Code_Saturne / Nek5000 / nekRS
EDF 産業向け CFD（Code_Saturne）；スペクトル要素 CFD（Nek5000 / nekRS）。

- https://www.code-saturne.org/
- https://nek5000.mcs.anl.gov/ — https://github.com/Nek5000/Nek5000 ![](https://shvyac.github.io/b/Nek5000/Nek5000.svg)
- https://github.com/Nek5000/nekRS ![](https://shvyac.github.io/b/Nek5000/nekRS.svg)

### JAX-Fluids / XLB
物理ベース ML 向けの GPU 加速・微分可能な Python CFD — 圧縮性／多相の有限体積法（JAX-Fluids）、JAX / NVIDIA Warp 上の格子ボルツマン法（XLB）。

- https://github.com/tumaer/JAXFLUIDS ![](https://shvyac.github.io/b/tumaer/JAXFLUIDS.svg)
- https://github.com/Autodesk/XLB ![](https://shvyac.github.io/b/Autodesk/XLB.svg)

### MFC / Trixi.jl
GPU 対応のエクサスケール圧縮性混相流ソルバ（Fortran、MIT。MFC）。双曲型保存則向けの適応高次不連続ガレルキン法フレームワーク（Julia、MIT。Trixi.jl）。

- https://mflowcode.github.io/ — https://github.com/MFlowCode/MFC ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/MFlowCode/MFC.svg)
- https://trixi-framework.github.io/ — https://github.com/trixi-framework/Trixi.jl ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/trixi-framework/Trixi.jl.svg)

---

## マルチボディ／構造ダイナミクス

剛体・柔軟マルチボディ、機構、車両／ロボットシミュレーション。

### Project Chrono
車両・ロボット・粉体／DEM 接触・FEA 連成などのマルチフィジックス・マルチボディ基盤。

- https://projectchrono.org/
- https://github.com/projectchrono/chrono ![](https://shvyac.github.io/b/projectchrono/chrono.svg)

### MBDyn / Simbody / EXUDYN
汎用 MBD（MBDyn）；関節付き生体力学／ロボティクス（Simbody）；Python/C++ 柔軟マルチボディ（EXUDYN）。

- https://www.mbdyn.org/ — https://public.gitlab.polimi.it/DAER/mbdyn
- https://github.com/simbody/simbody ![](https://shvyac.github.io/b/simbody/simbody.svg)
- https://github.com/jgerstmayr/EXUDYN ![](https://shvyac.github.io/b/jgerstmayr/EXUDYN.svg)

### OpenSim / Pinocchio / Drake
筋骨格ダイナミクス（OpenSim）；ロボティクス向け高速剛体ダイナミクス（Pinocchio）；ダイナミクス付きロボティクス／制御（Drake）。

- https://opensim.stanford.edu/ — https://github.com/opensim-org
- https://github.com/stack-of-tasks/pinocchio ![](https://shvyac.github.io/b/stack-of-tasks/pinocchio.svg)
- https://drake.mit.edu/ — https://github.com/RobotLocomotion/drake ![](https://shvyac.github.io/b/RobotLocomotion/drake.svg)

### MuJoCo
Google DeepMind の Multi-Joint dynamics with Contact — ロボティクス・生体力学・強化学習向けの高速・高精度な剛体／接触物理エンジン（Apache-2.0。MJX や MuJoCo Warp で GPU/JAX 対応）。

- https://mujoco.org/
- https://github.com/google-deepmind/mujoco ![](https://shvyac.github.io/b/google-deepmind/mujoco.svg)

### Newton
NVIDIA Warp 上に構築された、ロボティクス・シミュレーション研究向けの GPU 加速・微分可能な物理エンジン（Apache-2.0）。Disney Research・Google DeepMind・NVIDIA が Linux Foundation に寄贈し、MuJoCo Warp をソルバの一つとして統合（2026年3月に 1.0）。

- https://newton-physics.github.io/newton/stable/
- https://github.com/newton-physics/newton ![](https://shvyac.github.io/b/newton-physics/newton.svg)

### Siconos
非平滑力学系 — 剛体マルチボディの片側接触・衝突・クーロン摩擦（C++ / Python）。すき間付きスライダ・クランクのチュートリアルがあり、ピストンスラップや関節すき間の検討に使える。

- https://nonsmooth.gricad-pages.univ-grenoble-alpes.fr/siconos/
- https://github.com/siconos/siconos ![](https://shvyac.github.io/b/siconos/siconos.svg)

### Open Dynamics Engine (ODE)
歴史の長い剛体ダイナミクスライブラリ（C/C++、LGPL-2.1 以降または BSD）。ヒンジ／スライダ／ボールジョイント、衝突検出、摩擦に対応。

- https://www.ode.org/ — https://bitbucket.org/odedevs/ode/

### OpenMBD
生体力学の研究・教育向け Python マルチボディダイナミクスシミュレータ — 剛体・ジョイント・ペナルティ法接触・3D ビューア（GPL-3.0）。

- https://gtbiomech.github.io/OpenMBD/
- https://github.com/gtbiomech/OpenMBD ![](https://shvyac.github.io/b/gtbiomech/OpenMBD.svg)

### OpenFAST
NLR（旧 NREL）の空力・サーボ・弾性風力タービンダイナミクス（CFD／構造荷重連成ワークフロー）。

- https://openfast.readthedocs.io/
- https://github.com/OpenFAST/openfast ![](https://shvyac.github.io/b/OpenFAST/openfast.svg)

---

## 粒子法（MD / DEM / SPH / PIC）

分子動力学、離散要素、SPH、粒子インセルのコード。

### LAMMPS
大規模原子／分子質量並列シミュレータ — 材料 MD、粗視化・メソスケール粒子モデル。

- https://www.lammps.org/
- https://github.com/lammps/lammps ![](https://shvyac.github.io/b/lammps/lammps.svg)

### GROMACS
生体分子・ソフトマター向け高性能分子動力学。GPU サポートが強い。

- https://www.gromacs.org/
- https://github.com/gromacs/gromacs ![](https://shvyac.github.io/b/gromacs/gromacs.svg)

### DualSPHysics / SPHERA / PySPH
自由表面／沿岸／産業流れの SPH（DualSPHysics）；工学 SPH（SPHERA）；Python SPH フレームワーク（PySPH）。

- https://dual.sphysics.org/ — https://github.com/DualSPHysics/DualSPHysics ![](https://shvyac.github.io/b/DualSPHysics/DualSPHysics.svg)
- https://github.com/GiordanoAgateRSE/SPHERA ![](https://shvyac.github.io/b/GiordanoAgateRSE/SPHERA.svg)
- https://pysph.readthedocs.io/ — https://github.com/pypr/pysph ![](https://shvyac.github.io/b/pypr/pysph.svg)

### LIGGGHTS / Yade / MercuryDPM
粉粒体・産業粒子プロセス向け DEM。

- https://www.cfdem.com/liggghtsr-open-source-discrete-element-method-particle-simulation-code — https://github.com/CFDEMproject/LIGGGHTS-PUBLIC ![](https://shvyac.github.io/b/CFDEMproject/LIGGGHTS-PUBLIC.svg) （商用後継は Aspherix）
- https://yade-dem.org/ — https://gitlab.com/yade-dev/trunk
- https://www.mercurydpm.org/ — https://bitbucket.org/mercurydpm/mercurydpm

### WarpX / PIConGPU / Smilei
エクサスケール電磁 PIC（WarpX）；GPU PIC（PIConGPU）；プラズマ PIC（Smilei）。

- https://warpx.readthedocs.io/ — https://github.com/BLAST-WarpX/warpx ![](https://shvyac.github.io/b/BLAST-WarpX/warpx.svg)
- https://picongpu.readthedocs.io/ — https://github.com/ComputationalRadiationPhysics/picongpu ![](https://shvyac.github.io/b/ComputationalRadiationPhysics/picongpu.svg)
- https://smileipic.github.io/Smilei/ — https://github.com/SmileiPIC/Smilei ![](https://shvyac.github.io/b/SmileiPIC/Smilei.svg)

### HOOMD-blue / OpenMM
ソフトマター向け GPU 加速 MD（HOOMD-blue）；高性能生体分子 MD ツールキット（OpenMM）。

- https://glotzerlab.engin.umich.edu/hoomd-blue/ — https://github.com/glotzerlab/hoomd-blue ![](https://shvyac.github.io/b/glotzerlab/hoomd-blue.svg)
- https://openmm.org/ — https://github.com/openmm/openmm ![](https://shvyac.github.io/b/openmm/openmm.svg)

---

## 音響／構造音響

波動伝播、室内／屋外音響、連成構造音響ソルバ。

### FEM 構造音響（Code_Aster / Elmer / CalculiX）
産業向け FEM スイートによる構造–音響連成（FEM 節を参照）。

- https://code-aster.org/
- https://www.elmerfem.org/
- https://www.dhondt.de/

### 音響 BEM（Bempp / OpenBEM / scuff-em）
境界要素による外部／内部 Helmholtz／電磁–音響ソルバ（BEM 節を参照）。

- https://bempp.com/
- https://openbem.dk/
- http://homerreid.github.io/scuff-em-documentation/

### k-Wave
時間領域の音響／超音波波動場向け MATLAB/C++ ツールボックス。v1.4.x が k-Wave-I の最終版となり、後継の k-Wave-II は別リポジトリで開発中。Python インタフェース（k-wave-python）あり。

- http://www.k-wave.org/
- https://github.com/ucl-bug/k-wave ![](https://shvyac.github.io/b/ucl-bug/k-wave.svg)
- https://github.com/ucl-bug/k-wave-ii ![](https://shvyac.github.io/b/ucl-bug/k-wave-ii.svg)
- https://github.com/waltsims/k-wave-python ![](https://shvyac.github.io/b/waltsims/k-wave-python.svg)

### GetDP / ONELAB 音響
GetDP + Gmsh/ONELAB ワークフローによる連成 FEM 音響とマルチフィジックス。

- https://getdp.info/
- https://onelab.info/

### pyroomacoustics
室内音響シミュレーション（鏡像法とレイトレーシング）とアレイ信号処理の Python パッケージ（MIT）。

- https://pyroomacoustics.readthedocs.io/
- https://github.com/LCAV/pyroomacoustics ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/LCAV/pyroomacoustics.svg)

---

## 電子回路／電磁界

回路（SPICE）シミュレータと電磁界ソルバ。Elmer / GetDP（FEM 電磁界）や scuff-em（BEM）も参照。LTspice や QSPICE のように無料でもソース非公開のツールは対象外。

### ngspice
オープンソースのミックスドシグナル SPICE シミュレータ（Berkeley SPICE3f5 の後継）。KiCad に組み込まれ、Qucs-S や PySpice のバックエンドとしても使われる。

- https://ngspice.sourceforge.io/ — https://sourceforge.net/p/ngspice/ngspice/

### Xyce
Sandia による大規模並列・SPICE 互換の回路シミュレータ。大規模アナログ回路向け（GPL v3）。

- https://xyce.sandia.gov/ — https://github.com/Xyce/Xyce ![](https://shvyac.github.io/b/Xyce/Xyce.svg)

### Qucs-S / PySpice
ngspice・Xyce・QucsatorRF を駆動する回路図入力＋シミュレーションの GUI フロントエンド（Qucs-S）；ngspice / Xyce を Python から操作してスクリプトで回路解析（PySpice。ドキュメントサイトは 2021 年以降更新なし）。

- https://ra3xdh.github.io/ — https://github.com/ra3xdh/qucs_s ![](https://shvyac.github.io/b/ra3xdh/qucs_s.svg)
- https://pyspice.fabrice-salvaire.fr/ — https://github.com/PySpice-org/PySpice ![](https://shvyac.github.io/b/PySpice-org/PySpice.svg)

### openEMS / Meep
FDTD 法による電磁界ソルバ — MATLAB/Octave/Python インタフェースでアンテナや基板・高周波構造を解析（openEMS）；Python スクリプトによるナノフォトニクス・汎用電磁界解析（Meep、MIT）。

- https://www.openems.de/ — https://github.com/thliebig/openEMS-Project ![](https://shvyac.github.io/b/thliebig/openEMS-Project.svg)
- https://meep.readthedocs.io/ — https://github.com/NanoComp/meep ![](https://shvyac.github.io/b/NanoComp/meep.svg)

### Palace
AWS による計算電磁気学向け 3D 有限要素ソルバ（固有モード、周波数／時間領域、静電界、静磁界）。超伝導量子回路などに利用。MFEM ベース。

- https://awslabs.github.io/palace/stable/ — https://github.com/awslabs/palace ![](https://shvyac.github.io/b/awslabs/palace.svg)

### gprMax
地中レーダ（GPR）、アンテナ、生体電磁気向けの FDTD 電磁波シミュレータ（Python、GPU 対応、GPL-3.0）。

- https://www.gprmax.org/
- https://github.com/gprMax/gprMax ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/gprMax/gprMax.svg)

---

## 燃焼／反応流れ

化学反応速度論、反応 CFD、火災／燃焼パッケージ。

### Cantera
化学反応速度・熱力学・輸送ライブラリ — 反応機構、0D/1D 反応器、CFD 連成。

- https://cantera.org/
- https://github.com/Cantera/cantera ![](https://shvyac.github.io/b/Cantera/cantera.svg)

### OpenFOAM 反応／燃焼ソルバ
OpenFOAM ツールボックス上の reacting／chemistry／combustion パッケージ。

- https://www.openfoam.com/documentation/overview
- https://openfoam.org/

### Fire Dynamics Simulator (FDS)
火災駆動の反応浮力流れ（CFD 節も参照）。

- https://pages.nist.gov/fds-smv/
- https://github.com/firemodels/fds ![](https://shvyac.github.io/b/firemodels/fds.svg)

### PeleC / PeleLMeX / PelePhysics
AMReX ベースの圧縮性／低マッハ反応流れソルバ（DOE エクサスケール燃焼スタック。現在は Pele Suite として公開）。

- https://pele-suite.github.io/
- https://github.com/Pele-Suite

### CoolProp
オープンソースの熱力学・輸送物性（反応流れワークフローの補助として有用）。

- https://coolprop.org/
- https://github.com/CoolProp/CoolProp ![](https://shvyac.github.io/b/CoolProp/CoolProp.svg)

---

## 気象／気候

数値天気予報（NWP）、地球システム／気候モデル、機械学習による気象予測。学習済み重みのライセンスはモデルごとに異なるため、利用前に確認すること。

### WRF / MPAS
世界で最も広く使われるオープンな領域数値予報モデル（WRF、NCAR）；非構造ボロノイメッシュによる全球〜領域モデル（MPAS-Atmosphere、NCAR / LANL）。

- https://www.mmm.ucar.edu/models/wrf — https://github.com/wrf-model/WRF ![](https://shvyac.github.io/b/wrf-model/WRF.svg)
- https://mpas-dev.github.io/ — https://github.com/MPAS-Dev/MPAS-Model ![](https://shvyac.github.io/b/MPAS-Dev/MPAS-Model.svg)

### UFS Weather Model
FV3 力学コアに基づく NOAA の統合予報システム — 現業の GFS を支えるコミュニティモデル。

- https://ufs.epic.noaa.gov/
- https://github.com/ufs-community/ufs-weather-model ![](https://shvyac.github.io/b/ufs-community/ufs-weather-model.svg)

### ICON
DWD / MPI-M の正二十面体格子・非静力学の気象・気候モデル。2024年から BSD-3-Clause でオープンソース化。

- https://www.icon-model.org/
- https://gitlab.dkrz.de/icon/icon-model

### CESM / E3SM
大気・海洋・陸面・海氷を結合した気候シミュレーション向け地球システムモデル（CESM は NCAR、E3SM は米国 DOE）。

- https://www.cesm.ucar.edu/ — https://github.com/ESCOMP/CESM ![](https://shvyac.github.io/b/ESCOMP/CESM.svg)
- https://e3sm.org/ — https://github.com/E3SM-Project/E3SM ![](https://shvyac.github.io/b/E3SM-Project/E3SM.svg)

### Oceananigans.jl
CliMA による、CPU／GPU で動作する高速・柔軟な海洋流体力学（非静力学・静力学）向け Julia ライブラリ — LES、プロセス研究、CliMA 地球システムモデルの海洋コンポーネント（MIT）。

- https://clima.github.io/OceananigansDocumentation/stable/
- https://github.com/CliMA/Oceananigans.jl ![](https://shvyac.github.io/b/CliMA/Oceananigans.jl.svg)

### Anemoi / AIFS
ML 気象モデルの学習・実行のための ECMWF のフレームワーク（データセット、グラフ、モデル、学習、推論）。ECMWF の現業 AI 予報 AIFS はこれで構築（重みは CC BY 4.0）。

- https://anemoi.readthedocs.io/ — https://github.com/ecmwf/anemoi-core ![](https://shvyac.github.io/b/ecmwf/anemoi-core.svg)
- https://huggingface.co/ecmwf/aifs-single-1.1

### GraphCast / GenCast / NeuralGCM
Google DeepMind の ML 中期予報 — 決定論的な GraphCast とアンサンブルの GenCast（リポジトリは graphcast から weathernext に改名）；微分可能な力学コアと ML を組み合わせたハイブリッド大気モデル NeuralGCM。

- https://github.com/google-deepmind/weathernext ![](https://shvyac.github.io/b/google-deepmind/weathernext.svg)
- https://neuralgcm.readthedocs.io/ — https://github.com/neuralgcm/neuralgcm ![](https://shvyac.github.io/b/neuralgcm/neuralgcm.svg)

### Earth2Studio / Aurora / Pangu-Weather
AI 気象・気候モデル（FourCastNet など）を実行する NVIDIA のフレームワーク；Microsoft の地球システム基盤モデル Aurora；Huawei の 3D Transformer 予報モデル Pangu-Weather。

- https://nvidia.github.io/earth2studio/ — https://github.com/NVIDIA/earth2studio ![](https://shvyac.github.io/b/NVIDIA/earth2studio.svg)
- https://microsoft.github.io/aurora/ — https://github.com/microsoft/aurora ![](https://shvyac.github.io/b/microsoft/aurora.svg)
- https://github.com/198808xc/Pangu-Weather ![](https://shvyac.github.io/b/198808xc/Pangu-Weather.svg)

---

## 量子／電子構造／量子ダイナミクス

DFT、多体電子構造、開放量子系。

### Quantum ESPRESSO
材料・分子向け平面波 DFT／電子構造スイート。大きなユーザコミュニティ。

- https://www.quantum-espresso.org/
- https://gitlab.com/QEF/q-e

### ABINIT / CP2K / SIESTA / GPAW
固体・化学・ナノ系向けの平面波および局在軌道 DFT コード。

- https://www.abinit.org/ — https://github.com/abinit/abinit ![](https://shvyac.github.io/b/abinit/abinit.svg)
- https://www.cp2k.org/ — https://github.com/cp2k/cp2k ![](https://shvyac.github.io/b/cp2k/cp2k.svg)
- https://gitlab.com/siesta-project/siesta
- https://gpaw.readthedocs.io/ — https://gitlab.com/gpaw/gpaw

### QuTiP
Python の量子ツールボックス — 開放量子系、マスター方程式、量子光学ダイナミクス。

- https://qutip.org/
- https://github.com/qutip/qutip ![](https://shvyac.github.io/b/qutip/qutip.svg)

### NWChem / Psi4 / PySCF
計算化学スイート（NWChem）；量子化学（Psi4）；Python 量子化学（PySCF）。

- https://nwchemgit.github.io/ — https://github.com/nwchemgit/nwchem ![](https://shvyac.github.io/b/nwchemgit/nwchem.svg)
- https://psicode.org/ — https://github.com/psi4/psi4 ![](https://shvyac.github.io/b/psi4/psi4.svg)
- https://pyscf.org/ — https://github.com/pyscf/pyscf ![](https://shvyac.github.io/b/pyscf/pyscf.svg)

### Yambo / BerkeleyGW / Octopus
多体摂動論／GW-BSE（Yambo、BerkeleyGW）；実空間 TDDFT（Octopus）。

- https://www.yambo-code.eu/ — https://github.com/yambo-code/yambo ![](https://shvyac.github.io/b/yambo-code/yambo.svg)
- https://berkeleygw.org/ — https://berkeleygw.org/download/ （ソース tarball。旧 BGW-public GitHub リポジトリは消滅）
- https://octopus-code.org/ — https://gitlab.com/octopus-code/octopus

---

## 線形代数と並列ソルバ

上記の多くのコードを支える疎行列反復／直接ソルバと HPC 数値ライブラリ。

### PETSc（+ TAO）
科学計算向けポータブル拡張ツールキット — Krylov ソルバ、前処理、非線形／時間積分、TAO 最適化。C/Fortran/Python（petsc4py）。

- https://petsc.org/
- https://gitlab.com/petsc/petsc
- https://github.com/petsc/petsc ![](https://shvyac.github.io/b/petsc/petsc.svg)

### Trilinos
HPC 線形代数・ソルバ・離散化・マルチフィジックス向けパッケージ群（Belos、Ifpack2、MueLu、Tpetra など）。

- https://trilinos.github.io/
- https://github.com/trilinos/Trilinos ![](https://shvyac.github.io/b/trilinos/Trilinos.svg)

### hypre
大規模疎行列向け高性能並列マルチグリッド前処理・ソルバ（BoomerAMG など）。

- https://computing.llnl.gov/projects/hypre-scalable-linear-solvers-multigrid-methods
- https://github.com/hypre-space/hypre ![](https://shvyac.github.io/b/hypre-space/hypre.svg)

### AMGX / Ginkgo
GPU 加速の疎行列反復ソルバ — NVIDIA の分散代数的マルチグリッド／Krylov ライブラリ（AMGX）；CUDA / HIP / SYCL / OpenMP バックエンドを持つポータブルな C++ 疎行列線形代数（Ginkgo）。

- https://github.com/NVIDIA/AMGX ![](https://shvyac.github.io/b/NVIDIA/AMGX.svg)
- https://gko-project.org/ — https://github.com/ginkgo-project/ginkgo ![](https://shvyac.github.io/b/ginkgo-project/ginkgo.svg)

### AMGCL
代数マルチグリッド法で大規模疎行列系を解くヘッダオンリー C++ ライブラリ。OpenMP / OpenCL / CUDA / MPI に対応（MIT）。

- https://amgcl.readthedocs.io/
- https://github.com/ddemidov/amgcl ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/ddemidov/amgcl.svg)

### SuperLU / MUMPS / SuiteSparse
疎行列直接ソルバ — SuperLU / SuperLU_DIST；MUMPS マルチフロンタル；SuiteSparse（UMFPACK、CHOLMOD、SPQR など）。

- https://portal.nersc.gov/project/sparse/superlu/ — https://github.com/xiaoyeli/superlu ![](https://shvyac.github.io/b/xiaoyeli/superlu.svg)
- https://mumps-solver.org/
- https://people.engr.tamu.edu/davis/suitesparse.html — https://github.com/DrTimothyAldenDavis/SuiteSparse ![](https://shvyac.github.io/b/DrTimothyAldenDavis/SuiteSparse.svg)

### Eigen / OpenBLAS
多くのソルバ内部で使われる密行列線形代数の部品。

- https://libeigen.gitlab.io/ — https://gitlab.com/libeigen/eigen
- https://openmathlib.org/OpenBLAS/ — https://github.com/OpenMathLib/OpenBLAS ![](https://shvyac.github.io/b/OpenMathLib/OpenBLAS.svg)

### Dakota
シミュレーションコードを包む Sandia の最適化・UQ・モデル校正ツールキット。

- https://dakota.sandia.gov/
- https://github.com/snl-dakota/dakota ![](https://shvyac.github.io/b/snl-dakota/dakota.svg)

### preCICE
分離型マルチフィジックス（FSI、共役熱伝達）向け連成ライブラリ。OpenFOAM、CalculiX、Code_Aster、deal.II、FEniCS、SU2 などのアダプタあり。

- https://precice.org/
- https://github.com/precice/precice ![](https://shvyac.github.io/b/precice/precice.svg)

---

## メッシュ／プリポスト（簡潔）

上記ソルバと組み合わせる幾何メッシングと可視化（フル CAD リストではない）。

### Gmsh
CAD カーネルオプション、`.geo` スクリプト、ポスト処理を備えたオープンソース 3D FE メッシュ生成器。

- https://gmsh.info/
- https://gitlab.onelab.info/gmsh/gmsh

### Netgen / SALOME / meshio
四面体メッシング（Netgen）；CAD／メッシュのプリポスト（SALOME）；Python メッシュ形式 I/O（meshio）。

- https://ngsolve.org/ — https://github.com/NGSolve/netgen ![](https://shvyac.github.io/b/NGSolve/netgen.svg)
- https://www.salome-platform.org/
- https://github.com/nschloe/meshio ![](https://shvyac.github.io/b/nschloe/meshio.svg)

### ParaView / VTK / VisIt
CFD/FEM 結果の科学可視化（ParaView、VTK）；大規模並列データ向け VisIt。

- https://www.paraview.org/ — https://github.com/Kitware/ParaView ![](https://shvyac.github.io/b/Kitware/ParaView.svg)
- https://vtk.org/ — https://github.com/Kitware/VTK ![](https://shvyac.github.io/b/Kitware/VTK.svg)
- https://visit-dav.github.io/visit-website/ — https://github.com/visit-dav/visit ![](https://shvyac.github.io/b/visit-dav/visit.svg)

---

## 関連リスト

- https://github.com/shvyac/awesome-cad-cam-cae ![](https://shvyac.github.io/b/shvyac/awesome-cad-cam-cae.svg) — CAD / CAE / EDA / フォーマット（より広いツールチェーン）
- https://github.com/mlightcad/awesome-cad ![](https://shvyac.github.io/b/mlightcad/awesome-cad.svg) — オープンソース CAD ソフトウェアとライブラリ
- https://github.com/kimimgo/awesome-ai-cae ![](https://shvyac.github.io/b/kimimgo/awesome-ai-cae.svg) — AI 呼び出し可能な CAE/CAD ツール
- https://awesome.re/ — Awesome manifesto

---

## コントリビューション

PR と issue を歓迎。耐久性のある公式または GitHub URL、短い説明、明確なカテゴリ適合を持つ**オープンソースソルバ**を優先。CAD のみのアプリは避け、[awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) へ誘導。EN と JA の README を同期すること。

本リストのライセンス：可能な範囲でパブリックドメイン相当。リンク先プロジェクトは各々のライセンス（GPL、LGPL、BSD、Apache-2.0 など）を保持。

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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
