---
title: 'The class cellComplex'
sidebar: function_reference_sidebar
permalink: cellComplex_index_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
the spatial decomposition of a map, one cell per site: the vertices V, the vertex pair F and
the site pair of every face, the sites and the lattice

## Input

| `V` | planar vertex coordinates |
| `F` | pairs of vertex indices describing faces between cells |
| `cells` | pairs of adjacent site indices for every face |
| `sites` | measurement sites represented by the cells |
| `A` | lattice basis |
| `plane` | mapPlane of the geometry |
| `shape` | cell or map shape metadata |
| `V0` | the vertices before the boundaries were straightened, where every face is the bisector of its two sites; V by default |

## Members

| [dxy](cellComplex.dxy_py.html) | the representative spacing of the lattice |
| [inFill](cellComplex.inFill_py.html) | where a point lies to the filled cells, positive inside them |
| [nSites](cellComplex.nSites_py.html) | the number of sites, the measurements, the holes and the outer rings |
| [site2pixel](cellComplex.site2pixel_py.html) | the measurement of every site, NO_PIXEL where it has none, and the index of every site |
| [siteAt](cellComplex.siteAt_py.html) | the site whose cell covers a point: its nearest site, since a cell is the set of points nearer to its site than to any other, searched over the lattice cells around the point |
| [siteIJ](cellComplex.siteIJ_py.html) | the lattice indices of the sites |
| [unitCell2d](cellComplex.unitCell2d_py.html) | the corners of one lattice cell in the plane's coordinates |

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/decomposition.py#L51">source</a></font>
{% endraw %}
