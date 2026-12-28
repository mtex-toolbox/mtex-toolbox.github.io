---
title: 'decompose'
sidebar: function_reference_sidebar
permalink: decompose_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
the spatial decomposition of a map into one cell around every pixel, the cell complex
calcGrains builds the grains from; MATLAB's spatialDecomposition

## Syntax

<div class="mx-form" markdown="1">

```python
cells = decompose(ebsd)
```

The cells of the map.

</div>

<div class="mx-form" markdown="1">

```python
cells = decompose(ebsd, alpha=5)
```

Wider holes filled.

</div>

<div class="mx-form" markdown="1">

```python
cells = decompose(ebsd, delaunay=True)
```

The gaps filled by the alpha complex.

</div>

## Description

The cell of a pixel is its Voronoi cell among the lattice neighbours within reach, so a
cell of a square or hexagonal grid is its unit cell. The map must lie on a lattice; a map
without one is refused.

alpha decides what happens to regions of not indexed pixels. A region narrower than
2 alpha pixel spacings is filled, the cells of its indexed neighbours growing into it. A
wider one keeps its pixels as holes, which calcGrains makes a notIndexed grain, unless a filled
path of at most 2 alpha steps joins it to the outside, of which it is then a part. The wider
regions are pores, pockets, cracks or voids (classifyNotIndexed), and each kind closes with a
radius of its own in place of alpha: by default a pore is filled whole and a crack left open.

The vertices that the cells of neighbouring pixels compute each for themselves are welded
into one, and so are the two ends of a face shorter than tol, which is dropped.

## Input

| `ebsd` | EBSD on a square or hexagonal lattice |

## Keywords

| keyword | default | description |
|---|---|---|
| `alpha` | `None` | the closing radius in pixel spacings, 3.1 by default: a not indexed region narrower than 2 alpha is filled and its neighbours grow in, a wider one is kept. With delaunay the circumradius bound of the alpha complex, 2.2 by default, a different quantity |
| `delaunay` | `False` | fill the gaps by the alpha complex of the indexed pixels, the Delaunay triangles whose circumradius is at most alpha pixel spacings, instead of the closing with a disk; exact, where the closing is a raster approximation, and the choice for a large alpha |
| `alphaPore` | `inf` | the closing radius of the pores in place of alpha, inf by default, which fills them whole |
| `alphaPocket` | `None` | the closing radius of the pockets, alpha by default |
| `alphaCrack` | `0` | the closing radius of the cracks, 0 by default, which leaves them open |
| `kinds` | `None` | the kind of every pixel, from classifyNotIndexed, edited or not |
| `criterion` | `None` | the grainBoundaryCriterion the kinds are read with, by default the angle criterion with its default angle |
| `tol` | `None` | the length below which a face between two cells is dropped and its ends are one vertex, by default a hundredth of the pixel spacing |
| `backend` | `None` | 'numba' or 'numpy', the loops of the clipping and the welding; by default the preference 'kernels' |

## Output

| `cells` | cellComplex: the vertices V, the vertex pair F and the site pair of every face, the sites with the pixel each stands for (site2pixel), and the lattice |

## See also

[calcGrains](EBSD.calcGrains_py.html), [classifyNotIndexed](classifyNotIndexed_py.html), [EBSD.gridify](EBSD.gridify_py.html), [GrainReconstruction](GrainReconstruction_py.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/decomposition.py#L731">source</a></font>
{% endraw %}
