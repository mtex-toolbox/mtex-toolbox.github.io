---
title: 'classifyNotIndexed'
sidebar: function_reference_sidebar
permalink: classifyNotIndexed_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
the kinds of the notIndexed regions of a map, as calcGrains sees them; MATLAB's classifyNotIndexed

## Syntax

<div class="mx-form" markdown="1">

```python
kinds, parts = classifyNotIndexed(ebsd, alpha=3.1)
# plot the cracks and reconstruct with a kind corrected by hand
plot(ebsd[kinds == 'crack'])
kinds[(kinds == 'crack') & (ebsd.x < 1000)] = 'pocket'
grains = calcGrains(ebsd, alphaCrack=15, kinds=kinds)
```

</div>

## Description

The closing with alpha fills every notIndexed region narrower than about 2 alpha pixels. What
it leaves open are the thick parts, and each of them is a pore, a pocket, a crack or a void.
calcGrains closes a part with the radius of its kind, alphaPore, alphaPocket or alphaCrack. By
default it fills the pores whole and leaves the cracks entirely open. A closing that cuts a part
apart leaves pieces of another kind, so the parts left open are classified again until nothing
changes; a pixel has the kind of the last part it was open in.

The kinds are decided in this order: a part with Feret^2 / area >= 5 whose boundary runs along
grains for at least half of its length is a crack; one touching the edge of the scan is a void;
one whose rim is held to 85 percent by pixels the criterion connects is a pore; the rest are
pockets. What lies between two parts of a crack, joined to both by notIndexed pixels, is part
of the crack.

## Input

| `ebsd` | EBSD on a lattice |

## Keywords

| keyword | default | description |
|---|---|---|
| `alpha` | `None` | the closing radius in pixels, 3.1 by default, or 2.2 with delaunay |
| `alphaPore` | `inf` | the closing radius of the pores, inf by default, as calcGrains |
| `alphaPocket` | `None` | the closing radius of the pockets, alpha by default |
| `alphaCrack` | `0` | the closing radius of the cracks, 0 by default |
| `delaunay` | `False` | the gaps filled by the alpha complex instead of the closing, as calcGrains |
| `angle` | `15*degree` | the misorientation angle of calcGrains, since the rim test uses its criterion |
| `threshold` | `None` | the same as angle, which it replaces when given |
| `criterion` | `None` | a grainBoundaryCriterion instead of the angle |
| `kinds` | `None` | a kind per pixel replacing the computed kind of every part it covers |
| `minPixel` | `1` | the grains below it are culled first, as calcGrains culls them, which takes a reconstruction; the other keywords of calcGrains go to it |

## Output

| `kinds` | the kind of every pixel, an array of the map's shape: 'pore', 'pocket', 'crack', 'void', 'speck' (a thin region, filled by alpha) or 'indexed' |
| `parts` | the thick parts of every round whose kind is new, as a dict of columns: id, kind, area in pixels, feret, the Feret diameter, elong, Feret^2 / area, border, gap, the boundary cells against notIndexed cells, rim, those against grains, and share, the rim share of the largest orientation |

## See also

[calcGrains](EBSD.calcGrains_py.html), [GrainReconstructionCracks](GrainReconstructionCracks_py.html)

## Used on

[GrainReconstructionCracks](GrainReconstructionCracks_py.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/calcgrains.py#L112">source</a></font>
{% endraw %}
