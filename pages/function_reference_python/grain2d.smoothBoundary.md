---
title: 'grain2d.smoothBoundary'
sidebar: function_reference_sidebar
permalink: grain2d.smoothBoundary_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: grain2d.smoothBoundary.html
status: Reference
---
{% raw %}
A method of [grain2d](grain2d_index_py.html).

the grains with the pixel staircase of their boundaries turned into smooth curves; MATLAB's
grain2d.smoothBoundary

## Syntax

<div class="mx-form" markdown="1">

```python
grains = smoothBoundary(grains)
```

20 Taubin pairs, then simplified.

</div>

<div class="mx-form" markdown="1">

```python
grains = smoothBoundary(grains, 40)
```

40 pairs.

</div>

<div class="mx-form" markdown="1">

```python
grains = smoothBoundary(grains, simplify=False)
```

Every segment kept.

</div>

<div class="mx-form" markdown="1">

```python
grains = smoothBoundary(grains, simplify=0.2)
```

Own tolerance of the simplification.

</div>

<div class="mx-form" markdown="1">

```python
grains = smoothBoundary(grains, laplaceFilter(5))
```

Another smoothing.

</div>

<div class="mx-form" markdown="1">

```python
grains = smoothBoundary(grains, curvatureFilter(smoothingLength=3))
```

A smoothing length.

</div>

## Description

calcGrains gives a boundary as a staircase of pixel edges, every segment along a grid axis.
The smoothing repairs it in three steps:

- the vertices are smoothed, by default by iter pairs of taubinFilter steps. After every
step each vertex of a pixel edge is moved back into its cell, the square of the four pixel
centres around it, the triangle of three on a hexagonal grid, shrunk by d/20, d being the
pixel spacing. So the boundary passes every pixel it was measured next to on the side it
was measured on, and a triple point stays within half a step of where it was. A loose end
stays put.
- every grain is given its measured area back: its vertices move along the gradient of the
area by what the linearised area asks for, five times at most a quarter pixel, each time held
in the cells again. A grain of a few pixels, which the filter shrinks to a fraction, ends
with the area it was measured with.
- simplifyBoundary drops every vertex whose removal moves the boundary by less than a
tolerance, d/10 by default, unless that would bring one of those pixel centres closer than
d/20 to the boundary or put it on the other side; a grain of fewer than 14 boundary vertices
keeps every one of them.

The pixel edges are those with a nonzero gB.pixelDist, which calcGrains records. Grains built
otherwise have none; then only the junctions are held within half a step. The outer boundary
is smoothed as well, its junctions and the vertices on the convex hull of the map, on a
hexagonal grid its corners, staying fixed unless moveOuterBoundary=True, so that the map
keeps its extent.

The simplification changes the number of boundary segments, and a merged segment no longer
lies between one pair of pixels: where gB.ebsdId is read per segment, as calcGBND does,
switch it off with simplify=False. MATLAB's second output, the filter used, is the one passed
or taubinFilter(iter).

## Input

| `grains` | grain2d |
| `iter` | the number of Taubin pairs of the default taubinFilter, or the boundaryFilter to smooth with: taubinFilter, laplaceFilter, curvatureFilter or huberFilter |

## Keywords

| keyword | default | description |
|---|---|---|
| `simplify` | `None` | the tolerance of the simplification in the units of the map, by default d/10 for the pixel spacing d; False leaves it out, MATLAB's 'noSimplify' |
| `moveOuterBoundary` | `False` | let the junctions of the outer boundary and the vertices on the convex hull of the map, on a hexagonal grid its corners, move as well |

## Output

| `grains` | grain2d with the smoothed boundary and inner boundary |

## Example

Compare reconstructed and smoothed boundaries on the small Forsterite sample.
The sample file is downloaded and cached on first use.


```python
import matplotlib.pyplot as plt
from mtex import mtexdata, calcGrains, smoothBoundary, degree, plot, hold

ebsd = mtexdata('small', verbose=False)['Forsterite']
grains = calcGrains(ebsd, angle=10*degree, minPixel=5)
smoothed = smoothBoundary(grains)
plot(grains.boundary, lineColor='black', lineWidth=2, displayName='Reconstructed')
hold(True)
plot(smoothed.boundary, lineColor='red', lineWidth=1, displayName='Smoothed')
hold(False)
print('Grains before and after:', grains.size, smoothed.size)
plt.show()
```

Black shows the pixel-derived outlines and red the smoothed geometry. Smoothing changes
the curves, while the pixel grain ids and the grain membership remain those of the reconstruction.

```text
Grains before and after: 15 15
```

![Example output for grain2d.smoothBoundary](figures/python_reference/grain2d.smoothBoundary-01.png)


## See also

[grain2d.simplifyBoundary](grain2d.simplifyBoundary_py.html), [grain2d.refineBoundary](grain2d.refineBoundary_py.html), [grain2d.reduceBoundary](grain2d.reduceBoundary_py.html), [boundaryFilter](boundaryFilter_index_py.html), [laplaceFilter](laplaceFilter_index_py.html), [taubinFilter](taubinFilter_index_py.html), [curvatureFilter](curvatureFilter_index_py.html), [huberFilter](huberFilter_index_py.html), [pixelCells](pixelCells_index_py.html), [GrainSmoothing](GrainSmoothing_py.html)

MATLAB's [grain2d.smoothBoundary](grain2d.smoothBoundary.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/smoothing/__init__.py#L429">source</a></font>
{% endraw %}
