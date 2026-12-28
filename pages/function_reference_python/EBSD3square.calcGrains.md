---
title: 'EBSD3square.calcGrains'
sidebar: function_reference_sidebar
permalink: EBSD3square.calcGrains_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: EBSD3square.calcGrains.html
status: Reference
---
{% raw %}
the grains of a map, the pixels joined across every boundary the criterion keeps; MATLAB's
grain reconstruction from 2d and 3d EBSD data

## Syntax

<div class="mx-form" markdown="1">

```python
grains = calcGrains(ebsd)
```

Grain boundaries above 15 degree.

</div>

<div class="mx-form" markdown="1">

```python
grains = calcGrains(ebsd, angle=10*degree, minPixel=5, alpha=3.7)
```

Another angle, no grains below 5 pixels.

</div>

<div class="mx-form" markdown="1">

```python
grains = calcGrains(ebsd, angle=[10*degree, 2*degree])
```

High and low angle boundaries.

</div>

<div class="mx-form" markdown="1">

```python
grains = calcGrains(ebsd, angle=[[10*degree], [5*degree]])
```

A threshold per indexed phase.

</div>

<div class="mx-form" markdown="1">

```python
grains = calcGrains(ebsd, criterion=gbcAngle(10*degree, byPhase={'Enstatite': 5*degree}))
```

A threshold per phase.

</div>

<div class="mx-form" markdown="1">

```python
grains = calcGrains(ebsd, criterion=gbcSoft(10*degree, 2*degree), mcl=(1.4, 4))
```

A soft threshold and Markov clustering.

</div>

<div class="mx-form" markdown="1">

```python
grains = calcGrains(ebsd, fmc=1.5, minPixel=10)
```

Fast multiscale clustering.

</div>

<div class="mx-form" markdown="1">

```python
grains = calcGrains(ebsd, variational=1.5*degree, minPixel=10)
```

Boundary length against orientation jumps.

</div>

<div class="mx-form" markdown="1">

```python
grains = calcGrains(ebsd, grainId=True)
```

The grains stored with the map.

</div>

<div class="mx-form" markdown="1">

```python
grains = calcGrains(ebsd, angle=1.5*degree, closeInnerBoundary=True)
```

Subgrains split along open inner boundaries.

</div>

## Description

Two neighbouring pixels belong to one grain when the misorientation between them stays
below the threshold angle, and a grain is a connected set of such pixels. The angle takes
these forms:

- one angle: the threshold of every phase.
- a pair [high, low]: the boundaries above high separate the grains, those between low and
high stay inside them as low angle boundaries, grains.innerBoundary.
- a list of other than two entries, or of lists: an angle or a pair per indexed phase or
per entry of ebsd.CSList, as MATLAB's cell {a1, a2, a3}; two phases take [[a1], [a2]].

Any other rule, a soft threshold included, is a grainBoundaryCriterion.

A map of the plane is divided into cells around its pixels, a Voronoi decomposition bounded
by alpha. A not indexed region narrower than 2 alpha pixel spacings is filled by the grains
around it, a wider one becomes a notIndexed grain. The boundaries through the filled cells
are drawn straight between the measured pixels around them, without crossing one.

The map is changed: it keeps the grain ids, the pixels the minPixel cull drops and the
notIndexed pixels the grains absorb, so MATLAB's second output is the map passed. Run on
ebsd.copy() to keep the map as it was.

## Input

| `ebsd` | EBSD, a map of the plane, or EBSD3, a map of volumes |

## Keywords

| keyword | default | description |
|---|---|---|
| `angle` | `15*degree` | the misorientation angle above which neighbouring pixels belong to different grains; a pair [high, low] also keeps the low angle boundaries between low and high as grains.innerBoundary; a list of an angle or a pair per phase gives every phase its own |
| `threshold` | `None` | the same as angle, which it replaces when given |
| `criterion` | `None` | a grainBoundaryCriterion instead of the angle: gbcAngle with thresholds per phase, gbcSoft for a soft threshold, gbcEqual for a property that must agree, gbcCustom for a rule of your own, gbcFMC with every parameter of fast multiscale clustering |
| `minPixel` | `1` | the smallest number of pixels of a grain; the pixels of an indexed grain that would be smaller are marked notIndexed and the grains reconstructed again |
| `alpha` | `None` | the bound of the decomposition in pixel spacings, 3.1 by default: a not indexed region narrower than 2 alpha is filled; with delaunay the circumradius bound of the alpha complex, 2.2 by default (map of the plane) |
| `delaunay` | `False` | fill the gaps by the alpha complex of the indexed pixels, the Delaunay triangles of circumradius at most alpha, instead of the closing with a disk: exact where the closing is a raster approximation, and the choice for a large alpha (map of the plane) |
| `alphaPore` | `inf` | the closing radius of the pores in place of alpha, see classifyNotIndexed; inf by default, so a pore is part of its grain |
| `alphaPocket` | `None` | the closing radius of the pockets, alpha by default |
| `alphaCrack` | `0` | the closing radius of the cracks, 0 by default, so a crack stays open where alpha would close it |
| `kinds` | `None` | the kind of every pixel, from classifyNotIndexed, edited or not |
| `straighten` | `True` | draw the boundaries through the filled cells as straight lines (True), or along the bisectors between the measured pixels around them (map of the plane) |
| `removeQuadruplePoints` | `True` | split every point where four pixels of a square grid meet into two triple points a quarter pixel apart, joining the diagonal pair that merges two grains, else the pair the criterion connects more; a point where neither diagonal passes the criterion stays; False keeps them all (map of the plane) |
| `mcl` | `None` | (p, maxIter), Markov clustering of the links between the pixels before the grains are formed, the inflation power p (1.4 in MATLAB) and the number of iterations (4); with a soft criterion it merges grains a hard threshold would split (map of the plane) |
| `fmc` | `None` | fast multiscale clustering with the sharpness cmaha, larger giving more grains; gbcFMC as the criterion takes its other parameters (map of the plane) |
| `variational` | `None` | the grains as the minimiser of boundary length against the orientation jumps of the uncut pairs, the jump delta at which a boundary pays for its length, see gbcVariational (map of the plane) |
| `share` | `None` | the least share of a closed boundary that jumps by the variational delta, within (0.5, 1], 0.6 by default (map of the plane) |
| `verbose` | `False` | report the cluster hierarchy of fast multiscale clustering |
| `backend` | `None` | 'numba' or 'numpy', the loops of the decomposition and the segmentation; by default the preference 'kernels' (map of the plane) |
| `grainId` | `False` | join the pixels of one grain id stored with the map, ebsd.prop['grainId'] or the voxels' ebsd.grainId, instead of a criterion on the orientations |
| `closeInnerBoundary` | `False` | continue every inner boundary that stops inside a grain along the cell faces to the next boundary, by the path that is short, runs along faces of larger misorientation than the faces next to them and keeps the direction of the boundary. The value is the least share of the boundary between the two grains this separates (True: 0.4), where an inner boundary counts in full and a closing face by its excess misorientation relative to the threshold; below it, or where a part has fewer than minPixel pixels, they stay one grain (map of the plane) |

## Output

| `grains` | grain2d, or grain3d for a map of volumes; ebsd.grainId numbers the grain of every pixel |

## Example

Reconstruct grains in the small Forsterite sample and overlay their boundaries on an
orientation map. The first call downloads and caches the sample file; later calls reuse it.


```python
import numpy as np
import matplotlib.pyplot as plt
from mtex import mtexdata, calcGrains, degree, plot, hold, zvector

ebsd = mtexdata('small', verbose=False)['Forsterite']
grains = calcGrains(ebsd, angle=10*degree, minPixel=5)
print('Grains:', grains.size)
print('Grain ids assigned to pixels:', np.unique(ebsd.grainId)[:8])
plot(ebsd, ipfDirection=zvector)
hold(True)
plot(grains.boundary, lineColor='black', lineWidth=1.5)
hold(False)
plt.show()
```

The threshold is illustrative. calcGrains writes grain ids into ebsd and may change pixels
when minPixel removes small grains; call it on ebsd.copy() when the original map is needed.

```text
Grains: 15
Grain ids assigned to pixels: [0 1 2 3 4 5 6 7]
```

![Example output for EBSD.calcGrains](figures/python_reference/EBSD.calcGrains-01.png)


## References

- F. Bachmann, R. Hielscher, H. Schaeben, Grain detection from 2d and 3d EBSD data - Specification of the MTEX algorithm, Ultramicroscopy 111 (2011) 1720-1733
- C. McMahon, B. Soe, A. Loeb, A. Vemulkar, M. Ferry, L. Bassman, Boundary identification in EBSD data with a generalization of fast multiscale clustering, Ultramicroscopy 133 (2013) 16-25

## See also

[GrainReconstruction](GrainReconstruction_py.html), [GrainReconstructionAdvanced](GrainReconstructionAdvanced_py.html), [GrainReconstructionMCL](GrainReconstructionMCL_py.html), [gbcAngle](gbcAngle_index_py.html), [grain2d.merge](grain2d.merge_py.html), [smoothBoundary](smoothBoundary_py.html)

## Used on

[CrystalShapes](CrystalShapes_py.html), [OrientationFundamentalRegion](OrientationFundamentalRegion_py.html), [EBSD3Analysis](EBSD3Analysis_py.html), [EBSD3Plotting](EBSD3Plotting_py.html), [Grains3DBoundaries](Grains3DBoundaries_py.html), [Grains3DReconstruction](Grains3DReconstruction_py.html), [Grains3DSmoothing](Grains3DSmoothing_py.html), [EBSD2ODF](EBSD2ODF_py.html), [EBSDDenoising](EBSDDenoising_py.html), [EBSDFilling](EBSDFilling_py.html), [EBSDGROD](EBSDGROD_py.html), [EBSDGrid](EBSDGrid_py.html)

MATLAB's [EBSD3square.calcGrains](EBSD3square.calcGrains.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps3d/calcgrains3d.py#L29">source</a></font>
{% endraw %}
