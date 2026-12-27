---
title: 'EBSD.fill'
sidebar: function_reference_sidebar
permalink: EBSD.fill_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: EBSD.fill.html
status: Reference
---
{% raw %}
A method of [EBSD](EBSD_index_py.html).

the map with every pixel without an orientation given the one of the nearest measured
pixel of its own grain; MATLAB's fill

## Syntax

<div class="mx-form" markdown="1">

```python
ebsd_f = fill(ebsd)
```

Every pixel without an orientation in the scan.

</div>

<div class="mx-form" markdown="1">

```python
ebsd_f = fill(ebsd, grains)
```

Their grains from the outlines.

</div>

<div class="mx-form" markdown="1">

```python
ebsd_f = fill(ebsd, mask)
```

Restricted to the pixels of the mask.

</div>

<div class="mx-form" markdown="1">

```python
ebsd_f = fill(ebsd, grains, mask)
```

</div>

## Description

A pixel that was not measured and a notIndexed pixel are the same to fill: every pixel
without an orientation inside the convex hull of the indexed measurements is filled, an
empty site of the lattice as well. A mask restricts this to its pixels; it names only
pixels of the map, so the empty sites of a list need gridify first.

A filled pixel takes the orientation and the phase of the nearest measured pixel of its
grain. With grain ids every pixel to fill needs a grain: an empty site takes the grain
whose outline holds its whole cell if grains are given, else the grain id of the nearest
pixel. A pixel on a grain boundary, grain id 0, stays or becomes notIndexed, and so do the
pixels of notIndexed grains. Without grain ids the nearest measured pixel decides. The other
properties keep what the pixel had. The map passed is not changed.

## Input

| `ebsd` | EBSD, the map |
| `grains` | grain2d of the map, the outlines that decide the grain of an empty site; a mask in its place is taken as the mask |
| `mask` | boolean mask of the pixels of the map filling is restricted to |

## Output

| `ebsd_f` | EBSD, the filled map |

## Example

Fill a three-by-three hole in a synthetic orientation gradient. The missing cells
exist on the grid and have phase zero and NaN rotations; no data file is needed.


```python
import numpy as np
from mtex import EBSD, crystalFrame, phaseList, rotation, vector3d, degree, gridify, fill

x, y = np.meshgrid(np.arange(11), np.arange(11))
rot = rotation.byAxisAngle(vector3d.Z, (0.3*x + 0.2*y).ravel()*degree)
hole = ((x >= 4) & (x <= 6) & (y >= 4) & (y <= 6)).ravel()
rot.data[hole] = np.nan
phase = np.where(hole, 0, 1)
ebsd = gridify(EBSD(np.c_[x.ravel(), y.ravel()], rot, phase, phaseList(crystalFrame('m-3m'))))
filled = fill(ebsd)
print('Indexed cells before and after:', np.count_nonzero(ebsd.isIndexed), np.count_nonzero(filled.isIndexed))
```

Every hole cell repeats a measured orientation of its neighbourhood; smooth(ebsd, F)
turns such a fill into a continuous field.

```text
Indexed cells before and after: 112 121
```


## See also

[smooth](smooth_py.html), [interp](interp_py.html), [gridify](gridify_py.html), [calcGrains](EBSD.calcGrains_py.html), [EBSDFilling](EBSDFilling_py.html)

## Signature

<div class="mx-form" markdown="1">

```python
EBSD.fill(ebsd, grains=None, mask=None)
```

</div>

MATLAB's [EBSD.fill](EBSD.fill.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/analysis/denoising.py#L318">source</a></font>
{% endraw %}
