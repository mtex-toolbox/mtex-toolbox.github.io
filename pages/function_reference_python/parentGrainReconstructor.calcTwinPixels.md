---
title: 'parentGrainReconstructor.calcTwinPixels'
sidebar: function_reference_sidebar
permalink: parentGrainReconstructor.calcTwinPixels_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
A method of [parentGrainReconstructor](parentGrainReconstructor_index_py.html).

host or twin pixel by pixel, after an energy reconstruction with a twin; MATLAB's
calcTwinPixels

## Syntax

<div class="mx-form" markdown="1">

```python
job.calcParentFromRegionEnergy(twin=CSL(3, job.csParent)); job.calcTwinPixels()
```

</div>

<div class="mx-form" markdown="1">

```python
job.calcTwinPixels(alpha=12)
```

The alpha of calcGrains.

</div>

<div class="mx-form" markdown="1">

```python
parentEBSD = job.calcParentEBSD()
grains, parentEBSD = job.calcParentGrainsPixel()
```

</div>

## Description

calcParentFromNeighborEnergy and calcParentFromRegionEnergy with a twin give every child grain a
member of its family, the host or one of its twins. A host and its twin share the variants on
their common plane up to twice the angle between that plane and its counterpart in the child, and
the misfit of a child grain does not tell the two apart where it holds laths of both. Every pixel
of the child grains of a family then takes a member by minimising E_px = sum_p u_p(x_p) + sum_pq
w_pq V(x_p, x_q): u_p the cost of its child grain on the member per pixel, corrected by the misfit
of the pixel itself (averaged over its child grain within radius), plus penalty where neither its
child grain nor a neighbouring child grain of the family carries that member. The boundary
between host and twin m costs lambda sqrt(e^2 cos^2 phi + sin^2 phi) per unit length, phi its
angle to the trace of plane m, e = traceWeight, through the cut metric of a stencil of 3 steps, 4
on a hexagonal grid, inside a child grain and between two child grains alike, so that a boundary
can run straight along the trace through child grains that hold laths of both host and twin.
After the neighbour energy, two grains of a region whose hosts differ by more than its tolerance
are of two parents, and the boundary between them costs nothing. The pixels of the retained
parent grains take part at the cost of their grain, which keeps them on its member. Minimised by
expansion moves, one minimal cut over all families per member.

A child grain whose pixels take different members is cut along them, and every piece takes the
host of the grain turned to its member as parent orientation. The pieces are the child grains of
the job from then on, with new ids, in job.grains, job.grainsPrior and job.ebsdPrior, and
job.revert does not join them. Run it before the grains are merged. The outlines of all grains are
drawn anew, so it takes the keywords of the calcGrains the grains are from, alpha above all.

## Input

| `job` | parentGrainReconstructor after an energy reconstruction with a twin, on a map on a square or hexagonal grid |

## Keywords

| keyword | default | description |
|---|---|---|
| `radius` | `2` | the pixels over which the misfit of a pixel is averaged (2) |
| `penalty` | `0.5` | the cost per pixel of a member that no near child grain carries (0.5) |
| `traceWeight` | `0.125` | the cost of a host-twin boundary along the trace, relative to lambda (1/8) |
| `scale` | `1` | the scale k of the misfit after the neighbour energy (1); after the region energy the scale it measured |

## Output

| `job.grains` | the parent grains, a cut child grain in pieces, with twinId: 0 the host, 1-4 its twins |
| `job.familyId` | the family of every grain of job.grains, from 1, 0 for none |
| `job.familyHost` | orientation, the host of every family |

## References

- R. Hielscher, Parent grain reconstruction by energy minimisation, arXiv:2612.43864 (2026)
- Y. Boykov, O. Veksler, R. Zabih, Fast approximate energy minimization via graph cuts, IEEE Transactions on Pattern Analysis and Machine Intelligence 23 (2001) 1222-1239
- Y. Boykov, V. Kolmogorov, Computing geodesics and minimal surfaces via graph cuts, ICCV 2003

## See also

[parentGrainReconstructor.calcParentFromRegionEnergy](parentGrainReconstructor.calcParentFromRegionEnergy_py.html), [parentGrainReconstructor.calcParentFromNeighborEnergy](parentGrainReconstructor.calcParentFromNeighborEnergy_py.html), [parentGrainReconstructor.calcParentEBSD](parentGrainReconstructor.calcParentEBSD_py.html), [parentGrainReconstructor.calcParentGrainsPixel](parentGrainReconstructor.calcParentGrainsPixel_py.html)

## Used on

[MaParentGrainReconstruction](MaParentGrainReconstruction_py.html), [MaParentGrainReconstructionAdvanced](MaParentGrainReconstructionAdvanced_py.html), [MaParentGrainRegion](MaParentGrainRegion_py.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/energyreconstruction.py#L204">source</a></font>
{% endraw %}
