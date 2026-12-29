---
title: 'Parent Grain Reconstruction by the Variant Graph'
sidebar: documentation_sidebar
permalink: MaParentGrainVariant_py.html
folder: documentation
toc: false
search: exclude
lang: python
counterpart: MaParentGrainVariant.html
status: Checked
---
{% raw %}
<font size="2"><a href="python_scripts/MaParentGrainVariant.py" download>download as script</a> · <a href="https://github.com/mtex-toolbox/pymtex/blob/main/docs/pages/PhaseTransitions/MaParentGrainVariant.py">edit page</a></font>

<!--introduction-->

[Martensite Parent Grain Reconstruction](MaParentGrainReconstruction_py.html) chooses the parent
orientations of all child grains in one call. The *variant graph* makes the same choice in
separate steps, by votes. Every child grain first gets a list of possible parent orientations
with probabilities, and becomes a parent grain only where the list is clear.

The reconstruction has four steps:

1. score the possible parent orientations of every child grain,
2. transform the child grains with a clear result,
3. let the parent grains found so far vote on all grains,
4. merge the grains that share a parent orientation and remove the noise.

```python
import numpy as np

from mtex import *

plottingConvention.default('y↑→x')
ebsd = mtexdata('martensite', verbose=False)
```

## Set up the job and fit the OR

The child grains and the fitted orientation relationship (OR) are those of
[Martensite Parent Grain Reconstruction](MaParentGrainReconstruction_py.html).

```python
grains = calcGrains(ebsd, angle=3 * degree, minPixel=2, alpha=12, closeInnerBoundary=True)
grains = smoothBoundary(grains)

job = parentGrainReconstructor(ebsd, grains)
job.p2c = orientation.KurdjumovSachs(job.csParent, job.csChild)
job.calcParent2Child()
job
```

```text
 optimizing parent to child orientation relationship
  scanning 397 orientations
  (100.05°,  8.97°,215.64°)  1.306
parentGrainReconstructor

  phase   mineral         symmetry  grains  area  reconstructed
  parent  Iron fcc        432       0       0%    0%           
  child   Iron bcc (old)  432       15873   100%               

 OR: (100°,8.97°,216°)
   c2c fit         : 1.1°, 1.4°, 1.8°, 2.9° (quintiles)
   closest ideal OR: (1̅1̅1) || (1̅01)   [1̅10] || [010] fit: 1.9°
```

## Build the variant graph

A child orientation may stem from 24 parent orientations through the OR, its *candidates*. The
variant graph has one node for every candidate of every child grain. An edge connects two
candidates of neighbouring grains that are close to each other, so that both grains may come
from the same parent grain.

[`calcVariantGraph`](parentGrainReconstructor.calcVariantGraph.html) computes the weight of an
edge from the angle between the two candidates. At the `threshold` the weight is one half. The
`tol` is the width of the transition from one to zero.

```python
job.calcVariantGraph(threshold=3.5 * degree, tol=3.5 * degree)
job
```

```text
parentGrainReconstructor

  phase   mineral         symmetry  grains  area  reconstructed
  parent  Iron fcc        432       0       0%    0%           
  child   Iron bcc (old)  432       15873   100%               

 OR: (100°,8.97°,216°)
   c2c fit         : 1.1°, 1.4°, 1.8°, 2.9° (quintiles)
   closest ideal OR: (1̅1̅1) || (1̅01)   [1̅10] || [010] fit: 1.9°

 variant graph: 1469500 entries
```

The graph of a large map can be computed in two passes. The first pass, with the option
`mergeSimilar`, treats similar candidates as one, and the second separates them:

```python
job.calcVariantGraph(threshold=2.5 * degree, tol=2.5 * degree, mergeSimilar=True)
job.clusterVariantGraph()
job.calcVariantGraph(threshold=2.5 * degree, tol=2.5 * degree)
```

## Score the candidates

[`clusterVariantGraph`](parentGrainReconstructor.clusterVariantGraph.html) passes the support
of a candidate on along the edges. Candidates that agree with many grains around them gain
probability, the others lose it. With the option `includeSimilar` candidates within 5 degrees
of each other share their support.

```python
job.clusterVariantGraph(includeSimilar=True)
job
```

```text
parentGrainReconstructor

  phase   mineral         symmetry  grains  area  reconstructed
  parent  Iron fcc        432       0       0%    0%           
  child   Iron bcc (old)  432       15873   100%               

 OR: (100°,8.97°,216°)
   c2c fit         : 1.1°, 1.4°, 1.8°, 2.9° (quintiles)
   closest ideal OR: (1̅1̅1) || (1̅01)   [1̅10] || [010] fit: 1.9°

 votes: 15873 × 1
   probabilities: 100%, 99%, 98%, 96% (quintiles)
```

The result is the table `job.votes` with one row for every child grain. `job.votes.prob` lists
the probabilities of the candidates, the largest first, and `job.votes.parentId` tells which
candidates they belong to. The map shows the probability of the best candidate.

```python
plot(job.grains, job.votes.prob[:, 0], boundary=False, figSize='large')
mtexColorbar(title='probability of the best candidate')
```

<center class="mtex-figure"><img class="inline" src="figures/python/MaParentGrainVariant-5.png"></center>

For most child grains a single candidate holds almost all of the probability. A value near 0.5
marks a child grain with two equally good candidates. Often these are a parent grain and its
annealing twin, which share the martensite that formed on the twin plane.

## Transform the clear child grains

[`calcParentFromVote`](parentGrainReconstructor.calcParentFromVote.html) gives a child grain
the parent orientation of its best candidate and changes its phase to austenite. With the
option `minProb` it does so only for probabilities above 0.5.

```python
job.calcParentFromVote(minProb=0.5)
print(job)

plot(job.parentGrains, ipfDirection=zvector, figSize='large')
```

```text
parentGrainReconstructor

  phase   mineral         symmetry  grains  area   reconstructed
  parent  Iron fcc        432       15792   99%    99%          
  child   Iron bcc (old)  432       81      0.57%               

 OR: (100°,8.97°,216°)
   p2c fit         : 1.6°, 2.6°, 6.3°, 19° (quintiles)
   c2c fit         : 1.4°, 1.6°, 2.9°, 3.6° (quintiles)
   closest ideal OR: (1̅1̅1) || (1̅01)   [1̅10] || [010] fit: 1.9°

 votes: 81 × 1
   probabilities: 1.5%, 0%, 0%, 0% (quintiles)
```

<center class="mtex-figure"><img class="inline" src="figures/python/MaParentGrainVariant-6.png"></center>

Neighbours from one parent grain have almost the same colour, but they are still separate
grains. The white gaps are the child grains without a clear result.

[`selectInteractive`](parentGrainReconstructor.selectInteractive.html) decides such grains by
hand: a click on a grain lists its candidates.

## Let the parent grains vote

Now most child grains have neighbours with a parent orientation.
[`calcGBVotes`](parentGrainReconstructor.calcGBVotes.html) with the option `p2c` lets these
neighbours vote. With `reconsiderAll` the grains that already have a parent orientation are
voted on as well. A grain changes its parent orientation if this shortens the boundary to
neighbours that disagree.

```python
job.calcGBVotes(p2c=True, reconsiderAll=True, threshold=4 * degree, tol=1.5 * degree)
print(job)

job.calcParentFromVote()
print(job)

plot(job.parentGrains, ipfDirection=zvector, figSize='large')
```

```text
parentGrainReconstructor

  phase   mineral         symmetry  grains  area   reconstructed
  parent  Iron fcc        432       15792   99%    99%          
  child   Iron bcc (old)  432       81      0.57%               

 OR: (100°,8.97°,216°)
   p2c fit         : 1.6°, 2.6°, 6.3°, 19° (quintiles)
   c2c fit         : 1.4°, 1.6°, 2.9°, 3.6° (quintiles)
   closest ideal OR: (1̅1̅1) || (1̅01)   [1̅10] || [010] fit: 1.9°

 votes: 15873 × 1
   probabilities: 100%, 98%, 87%, 64% (quintiles)
parentGrainReconstructor

  phase   mineral         symmetry  grains  area    reconstructed
  parent  Iron fcc        432       15829   100%    100%         
  child   Iron bcc (old)  432       44      0.056%               

 OR: (100°,8.97°,216°)
   p2c fit         : 7°, 11°, 19°, 23° (quintiles)
   c2c fit         : 1.6°, 2.7°, 3.6°, 3.9° (quintiles)
   closest ideal OR: (1̅1̅1) || (1̅01)   [1̅10] || [010] fit: 1.9°

 votes: 108 × 1
   probabilities: 0%, 0%, 0%, 0% (quintiles)
```

<center class="mtex-figure"><img class="inline" src="figures/python/MaParentGrainVariant-7.png"></center>

The gaps are filled, and single grains of a different colour inside a parent grain have taken
the colour of their neighbours.

## Merge the parent grains

[`mergeSimilar`](parentGrainReconstructor.mergeSimilar.html) merges neighbouring grains whose
parent orientations differ by less than the `threshold`. Every parent orientation comes from a
single child grain here, so the parent orientations within one parent grain scatter by a few
degrees. A threshold below this scatter leaves parent grains in pieces. With a large threshold
small grains link different parent grains.

Badly measured child grains end up as tiny parent grains or stay child grains. Many of them
line up along a scratch in the lower left corner. The option `minPixel` removes grains of
fewer than 25 pixels. The parent grains around them grow over their pixels, by at most `alpha`
pixels from each side.

```python
job.mergeSimilar(threshold=4 * degree, minPixel=25, alpha=12)
```

[`reduceBoundary`](grain2d.reduceBoundary.html) and
[`smoothBoundary`](grain2d.smoothBoundary.html) smooth the outlines, which still follow the
single pixels.

```python
parentGrains = smoothBoundary(reduceBoundary(job.parentGrains, 3))

plot(parentGrains, ipfDirection=zvector, figSize='large', micronbar=False)
hold(True)
plot(parentGrains.boundary, lineWidth=3)
hold(False)
```

<center class="mtex-figure"><img class="inline" src="figures/python/MaParentGrainVariant-9.png"></center>

Every austenite grain is one grain now, also across the scratch. The boundaries of the twin
lamellae remain uneven, since they follow the outlines of the child grains.

## Trace a parent back to its children

`job.grainsPrior` holds the child grains, and `job.mergeId` the id of the parent grain of each
of them. Together they give all child grains of one parent grain, here of the one at the
position (100,80).

```python
grainSelected = parentGrains[parentGrains.findByLocation([100, 80])]
childGrains = job.grainsPrior[job.mergeId == grainSelected.id]

plot(smoothBoundary(childGrains), ipfDirection=zvector, figSize='large')
hold(True)
plot(grainSelected.boundary, lineWidth=3)
hold(False)
```

<center class="mtex-figure"><img class="inline" src="figures/python/MaParentGrainVariant-10.png"></center>

The child grains form blocks of parallel laths, and only a few colours repeat within the
grain. Each colour belongs to one or a few of the 24 variants that a single parent orientation
can produce.

## Comparison with the neighbour energy

[`calcParentFromNeighborEnergy`](parentGrainReconstructor.calcParentFromNeighborEnergy.html)
reconstructs the same child grains with the same OR in one call. Its parent orientations
scatter less, so a smaller merge threshold suffices.

```python
jobN = parentGrainReconstructor(ebsd, grains, job.p2c)
jobN.calcParentFromNeighborEnergy()
jobN.mergeSimilar(threshold=2.5 * degree, minPixel=25, alpha=12)
```

The quality of both results is measured by the fit of the pixels, the angle between a measured
orientation and the nearest variant of its parent orientation. The first number of each pair
belongs to the variant graph.

```python
numParentGrains = [len(job.parentGrains), len(jobN.parentGrains)]
print(numParentGrains)

parentEBSD = job.calcParentEBSD()
neighborEBSD = jobN.calcParentEBSD()
medianFit = np.array([np.nanmedian(parentEBSD.fit), np.nanmedian(neighborEBSD.fit)]) / degree
print(medianFit)
```

```text
[208, 211]
[1.6883 1.6899]
```

```python
neighborGrains = smoothBoundary(reduceBoundary(jobN.parentGrains, 3))

newMtexFigure(layout=(1, 2), figSize='huge')
plot(parentGrains, ipfDirection=zvector, micronbar=False)
mtexTitle('variant graph')

nextAxis()
plot(neighborGrains, ipfDirection=zvector, micronbar=False)
mtexTitle('neighbour energy')
```

<center class="mtex-figure"><img class="inline" src="figures/python/MaParentGrainVariant-13.png"></center>

Both methods find the same large parent grains and fit the pixels equally well. They differ in
thin twin lamellae and in small grains between the large ones. The neighbour energy needs no
thresholds on votes.
[Martensite Parent Grain Reconstruction](MaParentGrainReconstruction_py.html) also shows how it
separates the twin lamellae pixel by pixel.

## References

* R. Hielscher,
  [Parent grain reconstruction by energy minimisation](https://arxiv.org/abs/2612.43864),
  *arXiv* (2026), introduces the neighbour energy and compares it with the variant graph on
  249 maps with a known reference.
* F. Niessen, T. Nyyssönen, A. A. Gazder, and R. Hielscher,
  [Parent grain reconstruction from partially or fully transformed microstructures in MTEX](https://doi.org/10.1107/S1600576721011560),
  *Journal of Applied Crystallography* 55 (2022), 180-194, defines the generic MTEX
  reconstruction framework, the `parentGrainReconstructor` class and the transform and merge
  steps.
* R. Hielscher, T. Nyyssönen, F. Niessen, and A. A. Gazder,
  [The variant graph approach to improved parent grain reconstruction](https://doi.org/10.1016/j.mtla.2022.101399),
  *Materialia* 22 (2022), 101399, gives the graph construction and clustering algorithm used
  here.

## Next

[Transformation Texture](TransformationTexture_py.html) uses a parent-to-child OR to predict how
a parent texture transforms into the child variants.
{% endraw %}
