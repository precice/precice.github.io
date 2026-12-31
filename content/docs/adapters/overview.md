---
title: Overview of adapters
permalink: adapters-overview.html
aliases:
  - /adapters-overview.html
  - /codes/
keywords: adapter, adapters, adapter overview, adapter introduction
redirect_from: /codes/
---

There are various codes - free and proprietary ones - currently coupled with preCICE. If you want to add your code here, please let us know.

## Official adapters

We host adapters for the following codes in the [preCICE GitHub organization](https://github.com/precice/) and we maintain them to work with the latest release of preCICE (unless stated otherwise).

| Adapter for | Contact | Resources | Typical applications | Comments |
| --- | --- | --- | --- | --- |
| [CalculiX](https://www.calculix.de/) | preCICE Developers | [code](https://github.com/precice/calculix-adapter), [docs](adapter-calculix-overview.html) | Structure part in CHT, FSI | |
| [code_aster](https://code-aster.org/) | preCICE Developers | [code](https://github.com/precice/code_aster-adapter), [docs](adapter-code_aster.html) | Structure part in CHT | |
| [deal.II](https://www.dealii.org/) | preCICE Developers | [code](https://github.com/precice/dealii-adapter), [docs](adapter-dealii-overview.html) | Structure part in FSI, any FEM | |
| [DuMuX](https://dumux.org/) | preCICE Developers | [code](https://github.com/precice/dumux-adapter), [docs](adapter-dumux.html) | Darcy-scale in multiscale, porous media | |
| [DUNE](https://www.dune-project.org/) | preCICE Developers | [code](https://github.com/precice/dune-adapter), [docs](adapter-dune.html) | Structure part in FSI | |
| [FEniCS (legacy)](https://fenicsproject.org/) | preCICE Developers | [code](https://github.com/precice/fenics-adapter), [docs](adapter-fenics.html) | Structure part in CHT, FSI, any FEM | |
| [FEniCSx](https://fenicsproject.org/) | preCICE Developers | [code](https://github.com/precice/fenicsx-adapter), [docs](adapter-fenicsx.html) | Structure part in CHT, any FEM | |
| [Nutils](https://www.nutils.org/) | preCICE Developers | [docs](adapter-nutils.html) | Structure part in CHT, any FEM | |
| [OpenFOAM](https://www.openfoam.com/) | preCICE Developers | [code](https://github.com/precice/openfoam-adapter), [docs](adapter-openfoam-overview.html) | Fluid part in CHT, FSI, FF | |
| [SU2](https://su2code.github.io/) | preCICE Developers | [code](https://github.com/precice/su2-adapter), [docs](adapter-su2-overview.html) | Fluid part in FSI | [Maintainer needed](https://github.com/precice/su2-adapter/issues/16) |

## Third-party adapters

The preCICE community has successfully coupled the following codes with preCICE for [community projects](community-projects.html).
Wherever meaningful (license, maturity of the project, no other home), we host the code repository.

| Adapter for   | Contact | Resources | Typical applications | Comments |
| --- | --- | --- | --- | --- |
| [Alya](https://www.bsc.es/research-development/research-areas/engineering-simulations/alya-high-performance-computational) | [Benjamin Uekermann](https://github.com/uekerman) | | Fluid and structure part in FSI | Not actively maintained (but not abandoned) |
| [Ansys Fluent](https://www.ansys.com/products/fluids/ansys-fluent) | preCICE Developers | [code](https://github.com/precice/fluent-adapter), [docs](https://github.com/precice/fluent-adapter/wiki) | Fluid part in FSI | Experimental |
| [Ateles (APES)](https://apes-suite.org/ateles/) | [APES team](https://apes-suite.org/pages/impressum) | [code](https://github.com/apes-suite/ateles) | Fluid-Acousting, Fluid-Fluid coupling | |
| [COMSOL Multiphysics](https://www.comsol.com/comsol-multiphysics) | preCICE Developers | [code](https://github.com/precice/comsol-adapter) | Structure part in FSI | Currently not maintained |
| [CUAS-MPI](https://doi.org/10.5194/gmd-16-5305-2023) | [Thomas Kleiner, AWI](https://profiles.awi.de/313-thomas-kleiner) | [code](https://doi.org/10.5281/zenodo.15782320), [related publication](https://doi.org/10.5194/gmd-19-5019-2026) | Subglacial hydrology | |
| [DUNE](https://dune-project.org/) | [Max Firmbach, UniBW M](https://www.unibw.de/imcs/team/firmbach) | [Thesis](https://mediatum.ub.tum.de/node?id=1609293), [code](https://github.com/precice/dune-adapter) | Structure part in FSI | |
| [DUNE-Fem](https://www.dune-project.org/sphinx/content/sphinx/dune-fem/) | [Niklas Kotarsky, Lund University](https://www.lunduniversity.lu.se/lucat/user/9a5a021777b3e7cb0b8aea7ee9094808) | [coupled example code](https://github.com/precice/tutorials/tree/develop/flow-over-heated-plate/solid-dunefem) | Structure part in CHT, any FEM | |
| [Elmer FEM](https://www.elmerfem.org/) | [Benjamin Rodenberg, TUM](https://www.cs.cit.tum.de/sccs/personen/benjamin-rodenberg/) | [Thesis](https://mediatum.ub.tum.de/node?id=1636717), [code](https://github.com/precice/elmer-adapter) | Structure part in CHT, FSI, any FEM | looking for maintainers! |
| [ExaDG](https://github.com/exadg/exadg) | [David Schneider, US](https://www.ipvs.uni-stuttgart.de/institute/team/Schneider-00056/) | [code](https://github.com/exadg/exadg/tree/master/applications/fluid_structure_interaction/perpendicular_flap) | Fluid or Structure part in FSI | |
| [FASTEST](https://www.maschinenbau.tu-darmstadt.de/fnb/fnb_research/fnb_fastest/index.en.jsp) | [TU Darmstadt FNB](https://www.fnb.tu-darmstadt.de/) | None | Fluid-Structure-Acoustics interaction | |
| [FEAP](http://projects.ce.berkeley.edu/feap/) | [TU Darmstadt FNB](https://www.fnb.tu-darmstadt.de/) | None | Structure part in FSI | |
| [FEBio](https://febio.org/) | [Carme Homs-Pons, US](https://www.ipvs.uni-stuttgart.de/institute/team/Homs-Pons/) | [code](https://github.com/carme-hp/FEBio-adapter)  | Structure part in electromechanics | |
| [G+Smo](https://gismo.github.io/) | [TU Delft Numerical Analysis](https://www.tudelft.nl/en/eemcs/the-faculty/departments/applied-mathematics/numerical-analysis/) |[code](https://github.com/gismo/gsPreCICE) | Structure part in FSI ||
| [ISSM](https://github.com/ISSMteam/ISSM) | [Daniel Abele](https://github.com/dabele), [DLR Software Technology](https://www.dlr.de/sc/) | [code](https://codebase.helmholtz.cloud/issm-precice/issm-precice) | Ice sheet model | |
| [LIGGGHTS](https://www.cfdem.com/media/DEM/docu/Manual.html) | [via Discourse](https://precice.discourse.group/t/flexible-mesh-particle-coupling-with-precice/2616) | [code](https://github.com/r-walloner/LIGGGHTS-PUBLIC) | DEM part in CFD-DEM | see also: [validated case](https://doi.org/10.18419/DARUS-5494) |
| [LS-DYNA](http://www.lstc.com/products/ls-dyna) | [LKR](https://www.ait.ac.at/lkr) | [code example](https://github.com/precice/lsdyna-adapter) | Continuous metal casting process ||
| [MBDyn](https://www.mbdyn.org/) | [TU Delft Wind Energy](https://www.tudelft.nl/en/ae/organisation/departments/flow-physics-and-technology/wind-energy) | [code](https://github.com/precice/mbdyn-adapter) | Structure part in FSI ||
| [MBDyn](https://www.mbdyn.org/) | [Politecnico di Milano DAER](https://www.aero.polimi.it/) | [documentation](https://public.gitlab.polimi.it/DAER/mbdyn/-/wikis/preCICE-MBDyn-adapter), [code](https://gitlab.com/stilita/mbdyn-esm-adapter/) | Structure part in FSI ||
| [MercuryDPM](https://www.mercurydpm.org/) | [via MercuryDPM](mailto:precice@mercurydpm.org) | [code example](https://bitbucket.org/mercurydpm/mercurydpm/src/master/Drivers/PreCICE/), [tutorial](tutorials-channel-transport-particles.html) | CFD-DEM simulations ||
| [OpenFAST](https://openfast.readthedocs.io/en/main/) | [Leonard Willeke](https://github.com/LeonardWilleke), [TU Delft Wind Energy](https://www.tudelft.nl/en/ae/organisation/departments/flow-physics-and-technology/wind-energy) | [code](https://github.com/precice/openfast-adapter), [report](https://doi.org/10.5281/zenodo.14809779) | Structure part in FSI | Experimental |
| [OpenRadioss](https://openradioss.org/) | [UniBw Munich](https://www.unibw.de/mechanik-und-statik-en/baustatik/engineering-informatics-laboratory-1/dr-ing-georgios-michaloudis) | [code](https://github.com/OpenRadioss/OpenRadioss/tree/main/engine/source/coupling), [examples](https://github.com/elisa-santoro/openradioss-cases), [thesis](https://webthesis.biblio.polito.it/40822/) | Structure part in FSI | |
| [Palabos](https://palabos.unige.ch/) | [University of Stuttgart](https://www.ipvs.uni-stuttgart.de/institute/team/Davis/) | [code](https://github.com/KyleDavisSA/palabos) | Fluid-Structure interaction (Experimental) | |
| [SPARTA](https://sparta.github.io/) | [Cao Ziqu](https://www.researchgate.net/profile/Ziqu-Cao-2?ev=hdr_xprf) | [code](https://gitcode.com/Z_Cao/sparta-precice-adapter) | DSMC part in DSMC-FEM |  |

## Legacy adapters

These adapters and/or the respective solvers are not maintained and might not work anymore, but are listed here as an example of which other projects have used preCICE in the past.

| Adapter for   | Contact | Resources | Typical applications | Comments |
| --- | --- | --- | --- | --- |
| [Carat++](https://www.cee.ed.tum.de/en/st/software/research/carat/) | [TUM Statik](https://www.cee.ed.tum.de/en/st/home/) | None | Structure part of FSI | |
| [EFD](https://github.com/precice/efd) | [TUM SCCS](https://www.cs.cit.tum.de/en/sccs/home/) | [code](https://github.com/precice/efd) | Fluid part of FSI | |
| [foam-extend](https://sourceforge.net/projects/foam-extend/) | [TU Delft Aerodynamics](https://www.tudelft.nl/index.php?id=4542&L=1) | [code](https://github.com/davidsblom/FOAM-FSI) | Fluid and structure part of FSI, Fluid-Fluid coupling | |
| [Peano](http://www.peano-framework.org/) | [Durham University](https://tobiasweinzierl.webspace.durham.ac.uk/) | None | Fluid part of FSI | |
