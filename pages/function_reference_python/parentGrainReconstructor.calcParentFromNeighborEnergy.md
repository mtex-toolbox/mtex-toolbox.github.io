---
title: 'parentGrainReconstructor.calcParentFromNeighborEnergy'
sidebar: function_reference_sidebar
permalink: parentGrainReconstructor.calcParentFromNeighborEnergy_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
A method of [parentGrainReconstructor](parentGrainReconstructor_index_py.html).

parent orientations by the agreement of neighbouring child grains; MATLAB's
calcParentFromNeighborEnergy

## Syntax

<div class="mx-form" markdown="1">

```python
job.calcParentFromNeighborEnergy()
```

The parent field.

</div>

<div class="mx-form" markdown="1">

```python
job.calcParentFromNeighborEnergy(twin=CSL(3, job.csParent))
```

Annealing twins of austenite.

</div>

<div class="mx-form" markdown="1">

```python
job.calcParentFromNeighborEnergy(twin=CSL(3, job.csParent)); job.calcTwinPixels()
```

Host or twin per pixel.

</div>

<div class="mx-form" markdown="1">

```python
job.calcParentFromNeighborEnergy(variant=True)
```

Every child grain to one of its own variants.

</div>

## Description

Every child grain takes one of its variants of the relationship as parent orientation P_i,
such that the neighbour energy E = sum_ij l_ij (1 - exp(-w(P_i, P_j)^2 / sigma^2)) is small,
the sum over the neighbouring grains i, j, l_ij the length of their common boundary and w the
misorientation angle of their parent orientations. Below sigma a boundary costs by the square
of the angle, far above it by its length: the parent orientation may turn slowly within a
parent grain and jump at a parent grain boundary.

A measured parent grain without a neighbouring parent grain that no neighbouring child grain
fits within 5 degree under the relationship, directly or as a twin, is taken as misindexed: it
becomes notIndexed in job.grains and in the parent map. The other parent grains of the map take
part with their own orientation as the only candidate.

E is minimised by mean field annealing over the candidates: the weight q_i(u) of candidate u
of grain i becomes proportional to exp(beta s_i(u)), beta rising from 1/2 to 64, with the
support s = A (q + c A (q + ...)) along chains of agreeing candidates over depth further
grains, A q the share of the boundary of a grain that agrees with a candidate. With a twin, a
boundary between a parent orientation and its twin agrees by twinWeight where it runs along
the trace of the twin plane inclined by 25 degree or more to the section.

Every child grain is transformed to the parent field at its place, the mean of the parent
orientations around it along the agreeing boundaries, u_i the normalised sum of
ownWeight L_i P_i and l_ij exp(-w(P_i, P_j)^2 / sigma^2) u_j over its neighbours, iterated
fieldRounds times; with variant=True to P_i itself, as by calcParentFromVote. A child grain
whose boundary agrees with no neighbour stays a child grain. job.grains.prop['agreement']
holds the share of the boundary of every grain that agrees with its parent orientation, NaN
for the others.

With a twin the grains whose parent orientations agree or are twins of one host form a region:
from its largest grain outwards every grain takes its member, the host or one of its twins,
and its own host, its parent orientation turned back from its member. calcTwinPixels then
chooses between host and twin pixel by pixel.

## Input

| `job` | parentGrainReconstructor |

## Keywords

| keyword | default | description |
|---|---|---|
| `twin` | `None` | the twin as a misorientation of the parent (default none) |
| `tol` | `5*degree` | sigma, MATLAB's tolerance (default 5 degree) |
| `chain` | `1` | the weight of the chains of support (default 1) |
| `depth` | `0` | their length (default 0, the neighbours alone) |
| `twinWeight` | `0.25` | (default 1/4) |
| `traceTolerance` | `20*degree` | the largest angle between a boundary and the trace of the twin plane (default 20 degree) |
| `ownWeight` | `0.1` | the weight of the grain's own parent orientation in the field (default 1/10) |
| `fieldRounds` | `10` | (default 10) |
| `retained` | `True` | whether the parent grains of the map take part (default True) |
| `variant` | `False` | the child grains take their variant P_i in place of the parent field |

## Output

| `job.grains` | the child grains transformed to parent grains |
| `job.grains.prop['agreement']` | the share of the boundary of a grain that agrees with its parent orientation, NaN for the other grains |
| `job.familyTwin` | the twin |
| `job.familyHost, job.familyModel` | with a twin, the regions and members calcTwinPixels starts from |

## References

- R. Hielscher, Parent grain reconstruction by energy minimisation, arXiv:2612.43864 (2026)

## See also

[parentGrainReconstructor.calcParentFromRegionEnergy](parentGrainReconstructor.calcParentFromRegionEnergy_py.html), [parentGrainReconstructor.calcTwinPixels](parentGrainReconstructor.calcTwinPixels_py.html), [parentGrainReconstructor.calcParentFromVote](parentGrainReconstructor.calcParentFromVote_py.html)

## Used on

[MaParentGrainReconstruction](MaParentGrainReconstruction_py.html), [MaParentGrainReconstructionAdvanced](MaParentGrainReconstructionAdvanced_py.html), [MaParentGrainVariant](MaParentGrainVariant_py.html), [OrientationRelationshipFit](OrientationRelationshipFit_py.html), [TiBetaReconstruction](TiBetaReconstruction_py.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/reconstruction.py#L1140">source</a></font>
{% endraw %}
