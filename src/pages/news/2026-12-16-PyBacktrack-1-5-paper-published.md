---
templateKey: 'news'
title: 'PyBacktrack 1.5 paper published'
date: 2026-12-16T00:00:00.000Z
featuredpost: false
featuredimage: img/PyBacktrack-1-5-paper.png
description: >-
  Global, time-dependent paleobathymetry grids from drill sites to ocean basins.
tags:
  - pyBacktrack
  - paleobathymetry
  - publication
---
[![PyBacktrack 1.5 paleobathymetry at 120, 80, 40 and 20 Ma](img/PyBacktrack-1-5-paper.png)](https://gmd.copernicus.org/articles/19/11843/2026/)

The pyBacktrack 1.5 paper is now out in *Geoscientific Model Development*. PyBacktrack is an open-source Python package that reconstructs the past water depth (paleobathymetry) of ocean drill sites, industry wells and submerged crust in general, by combining a model of tectonic subsidence with sediment decompaction, isostatic correction, sea-level change and mantle-driven dynamic topography.

What pyBacktrack 1.5 adds:

- A paleobathymetry gridding module that backtracks all present-day submerged crust through geological time to produce global, time-dependent paleobathymetry grids, optionally merged with externally produced paleobathymetry on synthetic, subducted crust.
- Grids can be reconstructed with any user-supplied plate model and reference frame; the default deforming plate model ships in both its mantle and paleomagnetic reference frames.
- Updated defaults, including a newer oceanic age-to-depth relationship, rift start/end age grids derived from a deforming plate model, and newer present-day sediment thickness and oceanic age grids.
- Expanded sea-level model and dynamic topography model libraries.
- Python 3 throughout, distributed via PyPI, conda-forge and Docker.

The paper demonstrates these with three applications: paleobathymetry of the Atlantic–Tethys–Arctic realm since the Early Cretaceous, the evolution of the Southern Ocean gateways since the late Eocene, and a margin-scale subsidence analysis of 109 industry wells on Australia's North West Shelf.

The open-access paper is available at [gmd.copernicus.org](https://gmd.copernicus.org/articles/19/11843/2026/). The source code is on [GitHub](https://github.com/EarthByte/pyBacktrack), and the documentation and tutorials are at [pybacktrack.readthedocs.io](https://pybacktrack.readthedocs.io).

Müller, R. D., Cannon, J., Williams, S., Dutkiewicz, A., and Wright, N. M.: PyBacktrack 1.5: a community tool for reconstructing paleobathymetry of drill sites, geohistory and global paleobathymetry, *Geosci. Model Dev.*, 19, 11843–11863, [https://doi.org/10.5194/gmd-19-11843-2026](https://doi.org/10.5194/gmd-19-11843-2026), 2026.

<div style="text-align:center"><iframe src="https://www.youtube.com/embed/IjBypPp37DE" title="PyBacktrack 1.5" width="360" height="640" style="max-width:100%;border:0" allowfullscreen></iframe></div>

*Figure: paleobathymetry from pyBacktrack 1.5 at (a) 120 Ma, (b) 80 Ma, (c) 40 Ma and (d) 20 Ma. From Müller et al. (2026), reproduced under CC BY 4.0.*
