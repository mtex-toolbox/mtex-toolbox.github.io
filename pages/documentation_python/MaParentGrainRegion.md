---
title: 'Parent Grain Reconstruction by Regions'
sidebar: documentation_sidebar
permalink: MaParentGrainRegion_py.html
folder: documentation
toc: false
search: exclude
lang: python
counterpart: MaParentGrainRegion.html
status: Checked
---
{% raw %}
<font size="2"><a href="python_scripts/MaParentGrainRegion.py" download>download as script</a> · <a href="https://github.com/mtex-toolbox/pymtex/blob/main/docs/pages/PhaseTransitions/MaParentGrainRegion.py">edit page</a></font>

<!--introduction-->

The *region energy* reconstructs the austenite grains of a martensite EBSD map together with
their annealing twins.
[Martensite Parent Grain Reconstruction](MaParentGrainReconstruction_py.html) chooses a parent
orientation for every child grain from the agreement with its neighbours. The region energy
instead looks for whole parent grains, and fits one orientation to each of them.

An *annealing twin* of austenite is misoriented from its host by 60 degrees about the normal
of a {111} plane, the twin plane. A host has four such twins, one for every {111} plane. A
host together with its twins is a *family*. The reconstruction has three steps:

1. divide the child grains into families,
2. decide for every pixel whether it belongs to the host or to a twin,
3. merge the grains on the same host or twin.

The first two steps minimise an energy, so they need no thresholds on votes or probabilities.
They take much longer than the neighbour energy, and this page uses a section of the map.

```python
import numpy as np

from mtex import *

plottingConvention.default('y↑→x')
ebsd = mtexdata('martensite', verbose=False)

ebsd = ebsd[(ebsd.pos.x > 190) & (ebsd.pos.x < 300) & (ebsd.pos.y > 130)]
```

## Set up the job and fit the OR

The child grains are segmented and the orientation relationship (OR) is fitted as in
[Martensite Parent Grain Reconstruction](MaParentGrainReconstruction_py.html).

```python
grains = calcGrains(ebsd, angle=3 * degree, minPixel=2, alpha=12, closeInnerBoundary=True)
grains = smoothBoundary(grains)

job = parentGrainReconstructor(ebsd, grains)
job.p2c = orientation.KurdjumovSachs(job.csParent, job.csChild)
job.calcParent2Child()
print(job)

plot(ebsd['Iron bcc'], ipfDirection=zvector, figSize='large')
hold(True)
plot(grains.boundary)
hold(False)
```

```text
 optimizing parent to child orientation relationship
  scanning 397 orientations
  ( 99.52°,  8.94°,216.13°)  1.317
parentGrainReconstructor

  phase   mineral         symmetry  grains  area  reconstructed
  parent  Iron fcc        432       0       0%    0%           
  child   Iron bcc (old)  432       2128    100%               

 OR: (99.5°,8.94°,216°)
   c2c fit         : 1°, 1.4°, 1.9°, 3° (quintiles)
   closest ideal OR: (1̅1̅1) || (1̅01)   [1̅10] || [010] fit: 1.8°
```

<center class="mtex-figure"><img class="inline" src="figures/python/MaParentGrainRegion-2.png"></center>

## Divide the child grains into families

A child orientation may stem from 24 parent orientations through the OR. The *misfit* of a
child grain to a family is the angle between the host or one of its twins and the nearest of
these 24 orientations.

[`calcParentFromRegionEnergy`](parentGrainReconstructor.calcParentFromRegionEnergy.html)
divides the child grains into connected families and gives each family a host orientation. It
balances two costs. A child grain pays for its misfit, and a family for the length of its
boundary. A small misfit costs nothing, and above a cap the cost stays constant, so a badly
fitting grain cannot dominate the result. The option `twin` names the misorientation of the
twin, here `CSL(3,job.csParent)`.

```python
job.calcParentFromRegionEnergy(twin=CSL(3, job.csParent))
job
```

```text
 families at the scale 1: 21
 families after the rich list: 21
parentGrainReconstructor

  phase   mineral         symmetry  grains  area  reconstructed
  parent  Iron fcc        432       2128    100%  100%         
  child   Iron bcc (old)  432       0       0%                 

 OR: (99.5°,8.94°,216°)
   closest ideal OR: (1̅1̅1) || (1̅01)   [1̅10] || [010] fit: 1.8°
```

`job.familyId` holds the family of every grain, and `job.familyHost` the host orientation of
every family. The map shows every child grain in the colour of its host.

```python
isT = job.isTransformed
plot(job.grains[isT], job.familyHost[job.familyId[isT] - 1], figSize='large', micronbar=False)
```

<center class="mtex-figure"><img class="inline" src="figures/python/MaParentGrainRegion-4.png"></center>

Each area of one colour is a family. Twins do not show, since they belong to the family of
their host.

## Adjusting the energy to the map

How closely child grains fit their parent differs from map to map. It depends on the
deformation, on the indexing and on how well a single OR describes the map. The free misfit of
2 degrees and the cap of 7 degrees are therefore multiplied by a scale, which
`calcParentFromRegionEnergy` measures on the map.

```python
scale = job.familyScale
scale
```

```text
1
```

A value of 1 means that the child grains fit their parents as closely as expected. The scale
grows for a map with a larger scatter and never falls below 1. The option `scale` sets it by
hand.

The option `boundaryCost` is the price of the boundary between two families, 8 by default.
Parent grains that are only a few pixels wide need a smaller value, otherwise they are
absorbed by their neighbours.

## How certain the families are

[`calcEnergyReliability`](parentGrainReconstructor.calcEnergyReliability.html) estimates for
every child grain the probability that it is in the right family. The estimate rests on how
much the energy would rise if the child grain changed to another family, or if two
neighbouring families were joined.

```python
job.calcEnergyReliability()

childGrains = job.grainsPrior[isT]
plot(childGrains, childGrains.familyProbability, boundary=False, figSize='large')
mtexColorbar(title='probability of the family')
```

<center class="mtex-figure"><img class="inline" src="figures/python/MaParentGrainRegion-6.png"></center>

The probability is close to 1 inside the families. It drops along some of their boundaries and
in the small families at the edge of the map, which only a few child grains support. It does
not tell whether a child grain belongs to the host or to a twin.

```python
uncertainArea = childGrains[childGrains.familyProbability < 0.9].area.sum() / childGrains.area.sum()
uncertainArea
```

```text
0.0504
```

Child grains with a probability below 0.9 cover a few percent of the map.

## Separate host and twins pixel by pixel

A host and its twin share the twin plane, and the martensite that formed on this plane has
almost the same orientation in both. The segmentation can therefore join martensite on both
sides of a twin boundary into one child grain.
[`calcTwinPixels`](parentGrainReconstructor.calcTwinPixels.html) lets every pixel choose
between the host and the twins of its family, and cuts the child grains whose pixels choose
differently. A boundary between host and twin is cheap along the trace of the twin plane, the
line in which this plane cuts the map.

[Options of the Neighbour Energy](MaParentGrainReconstructionAdvanced_py.html) shows the effect
of this step and its options.

```python
job.calcTwinPixels(alpha=12)
```

## Merge the parent grains

After the region energy [`mergeSimilar`](parentGrainReconstructor.mergeSimilar.html) needs no
threshold. It merges neighbouring grains of one family that are on the same host or on the
same twin. The option `minPixel` removes parent grains of fewer than 25 pixels as noise, and
the grains around them grow over their pixels.

[`reduceBoundary`](grain2d.reduceBoundary.html) and
[`smoothBoundary`](grain2d.smoothBoundary.html) smooth the outlines, which follow the single
pixels.

```python
job.mergeSimilar(minPixel=25, alpha=12)
parentGrains = smoothBoundary(reduceBoundary(job.parentGrains, 3))
```

[`calcParentGrainsPixel`](parentGrainReconstructor.calcParentGrainsPixel.html) is another way
from the pixels to the parent grains. It segments the parent orientations of the pixels with
[`calcGrains`](EBSD.calcGrains.html) and leaves out every pixel that misses the OR by more
than `maxFit`. It is called instead of `mergeSimilar`:

```python
parentGrains, parentEBSD = job.calcParentGrainsPixel(maxFit=3.5 * degree)
```

A boundary between two parent grains of one family is a twin boundary. It is drawn in white.

```python
familyId = job.familyId[job.isParent]
gB = parentGrains.boundary['Iron fcc', 'Iron fcc']
gBFamily = familyId[parentGrains.id2ind(gB.grainId)]
isTwinBoundary = gBFamily[:, 0] == gBFamily[:, 1]

plot(parentGrains, ipfDirection=zvector, figSize='large', micronbar=False)
hold(True)
plot(parentGrains.boundary, lineWidth=3)
plot(gB[isTwinBoundary], lineWidth=2, lineColor='w')
hold(False)
```

<center class="mtex-figure"><img class="inline" src="figures/python/MaParentGrainRegion-10.png"></center>

The twin boundaries are nearly straight, and the opposite sides of a lamella run parallel. The
short lamella inside the dark blue grain ends too early. The pixels above its tip fit the twin
slightly better than the host, but the gain is smaller than the price of two long boundaries.
[Martensite Parent Grain Reconstruction](MaParentGrainReconstruction_py.html) finds this lamella
in its full length.

## Phases without twins

Without the option `twin` a family holds no twins, so every family is one parent grain. The
parent grains then follow from two calls:

```python
job.calcParentFromRegionEnergy()
job.mergeSimilar()
```

This suits phases like the beta titanium of
[Parent Beta Reconstruction](TiBetaReconstruction_py.html).

## Twins and hosts

`parentGrains.twinId` is 0 for a host and 1 to 4 for its twins. Larger values belong to twins
of a twin. The map shows the hosts in grey.

```python
isTwin = parentGrains.twinId > 0

plot(parentGrains[~isTwin], faceColor=[0.85, 0.85, 0.85], figSize='large', micronbar=False)
hold(True)
plot(parentGrains[isTwin], ipfDirection=zvector)
plot(parentGrains.boundary, lineWidth=3)
hold(False)
```

<center class="mtex-figure"><img class="inline" src="figures/python/MaParentGrainRegion-11.png"></center>

The host is the part of a family with the largest area. Where the edge of the map cuts a
family, host and twin may therefore be swapped.

The labels give the usual twin statistics directly: the share of the area that belongs to
twins, and the share of the boundary length that belongs to twin boundaries.

```python
twinFraction = parentGrains[isTwin].area.sum() / parentGrains.area.sum()
print(f"{twinFraction:.4f}")

twinBoundaryFraction = gB[isTwinBoundary].segLength.sum() / gB.segLength.sum()
print(f"{twinBoundaryFraction:.4f}")
```

```text
0.2050
0.3383
```

The misorientations between the parent grains confirm the labels. Here every twin boundary
lies within 2 degrees of `CSL(3)`, and no boundary between two families does.

```python
ori = parentGrains.selectByGrainId(gB.grainId).meanOrientation.reshape(-1, 2)
isSigma3 = angle(inv(ori[:, 0]) * ori[:, 1], CSL(3, job.csParent)) < 2 * degree

length = gB.segLength
sigma3InsideFamilies = length[isSigma3 & isTwinBoundary].sum() / length[isTwinBoundary].sum()
print(f"{sigma3InsideFamilies:.4f}")
sigma3BetweenFamilies = length[isSigma3 & ~isTwinBoundary].sum() / length[~isTwinBoundary].sum()
print(f"{sigma3BetweenFamilies:.4f}")
```

```text
1.0000
0.0000
```

## The scatter within the parent grains

[`calcParentEBSD`](parentGrainReconstructor.calcParentEBSD.html) gives every pixel the mean
orientation of its parent grain. With `exactOR=True` it takes the parent orientation that
the child orientation of the pixel predicts through the OR. Of the 24 possible ones this is
the one nearest to its parent grain. The map shows how far it lies from the mean orientation.

```python
parentEBSD = job.calcParentEBSD(exactOR=True)
parentEBSD = parentEBSD['Iron fcc']

inGrain = parentEBSD.grainId > 0
omega = np.full(parentEBSD.shape, np.nan)
omega[inGrain] = angle(parentEBSD[inGrain].orientations,
                       job.parentGrains.selectByGrainId(parentEBSD[inGrain].grainId).meanOrientation)

plot(parentEBSD, omega / degree, figSize='large')
setColorRange([0, 5])
mtexColorMap('LaboTeX')
mtexColorbar(title='misorientation to the parent grain (degrees)')
hold(True)
plot(parentGrains.boundary, lineWidth=2)
hold(False)
```

<center class="mtex-figure"><img class="inline" src="figures/python/MaParentGrainRegion-14.png"></center>

Most pixels lie one or two degrees from their parent grain. The larger deviations form streaks
along the laths, so they belong to the single child grains. The straight white line in the
lower half is most likely a scratch, whose pixels have no orientation.

## References

* R. Hielscher,
  [Parent grain reconstruction by energy minimisation](https://arxiv.org/abs/2612.43864),
  *arXiv* (2026), introduces the region energy and the pixel step used here and compares
  them with the neighbour energy and the variant graph on 249 maps with a known reference.
* F. Niessen, T. Nyyssönen, A. A. Gazder, and R. Hielscher,
  [Parent grain reconstruction from partially or fully transformed microstructures in MTEX](https://doi.org/10.1107/S1600576721011560),
  *Journal of Applied Crystallography* 55 (2022), 180-194, defines the generic MTEX
  reconstruction framework and the `parentGrainReconstructor` class.
* T. Nyyssönen, M. Isakov, P. Peura, and V.-T. Kuokkala,
  [Iterative determination of the orientation relationship between austenite and martensite from a large amount of grain pair misorientations](https://doi.org/10.1007/s11661-016-3462-2),
  *Metallurgical and Materials Transactions A* 47 (2016), 2587-2590, gives the OR-fitting
  method.
* H. Isack and Y. Boykov,
  [Energy-based geometric multi-model fitting](https://doi.org/10.1007/s11263-011-0474-7),
  *International Journal of Computer Vision* 97 (2012), 123-147, gives the PEARL scheme by
  which `calcParentFromRegionEnergy` minimises the energy of step 1.
* Y. Boykov, O. Veksler, and R. Zabih,
  [Fast approximate energy minimization via graph cuts](https://doi.org/10.1109/34.969114),
  *IEEE Transactions on Pattern Analysis and Machine Intelligence* 23 (2001), 1222-1239, gives
  the expansion moves that minimise the energies of step 2.

## Next

[Parent Grain Reconstruction by the Variant Graph](MaParentGrainVariant_py.html) reconstructs the
same map by clustering the candidates of the child grains.
{% endraw %}
