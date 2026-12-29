---
title: 'parentGrainReconstructor.calcParentFromRegionEnergy'
sidebar: function_reference_sidebar
permalink: parentGrainReconstructor.calcParentFromRegionEnergy_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
A method of [parentGrainReconstructor](parentGrainReconstructor_index_py.html).

parent orientations by regions of child grains with one host each; MATLAB's
calcParentFromRegionEnergy

## Syntax

<div class="mx-form" markdown="1">

```python
job.calcParentFromRegionEnergy()
```

Regions with one host.

</div>

<div class="mx-form" markdown="1">

```python
job.calcParentFromRegionEnergy(twin=CSL(3, job.csParent))
```

Annealing twins of austenite.

</div>

<div class="mx-form" markdown="1">

```python
job.calcParentFromRegionEnergy(twin=CSL(3, job.csParent)); job.calcTwinPixels()
```

Host or twin per pixel.

</div>

<div class="mx-form" markdown="1">

```python
job.calcParentFromRegionEnergy(boundaryCost=3)
```

Parent grains small in steps of the map.

</div>

<div class="mx-form" markdown="1">

```python
job.calcParentFromRegionEnergy(localHost=True)
```

Parent orientations varying in a family.

</div>

## Description

Partitions the child grains into families, connected regions with one host orientation each, by
minimising the region energy E1 = sum_i a_i f_k(d_i) + lambda L: a_i the area of child grain i in
pixels, d_i its misfit to the nearest of the host of its family and the twins of the host, L the
length of the boundary between families in units of the step, measured on job.grains as given, so
smooth the grains first, and f_k(d) = min((max(d - freeZone k, 0) / (2 degree k))^2, cap).

A measured parent grain without a neighbouring parent grain that no neighbouring child grain fits
within 5 degree under the relationship, directly or as a twin, is taken as misindexed: it becomes
notIndexed in job.grains and in the parent map. The other parent grains of the map take part as
grains whose only candidate parent orientation is their own: their misfit is the angle to the
nearest member of the host, priced by f_k without its free zone and its cap. They keep their
orientation and only take a family and a member.

The boundary cost lambda is set by hand; the default 8 is too high only where the parent grains are
small in steps of the map, a hint is 8 D / 140, D the area weighted mean equivalent circle diameter
of the parent grains including their twins, in steps, from a first reconstruction. The scale k is
the area weighted median misfit, over 1.6 degree, of the child grains of the parents holding three
packets or more, none where that median lies beyond the cap or over fewer than five parents.
Starting at k = 1 it is measured at the minimum and the energy minimised again, from the hosts of
the first pass, until it moves by less than 0.03, at most four times, within the bounds the passes
set; k does not fall below 1, and a measured k further on in the direction of the last move, by
more than that move and more than 0.02, ends the loop.

With a twin, every child grain then takes a member of its family, the host or a twin, by
minimising E2 = sum_i a_i f_k(d_i) + sum_ij l_ij lambda_ij, d_i the misfit to the member,
lambda_ij traceWeight lambda for a host-twin boundary within traceTolerance of the trace of a
plane inclined by 25 degree or more to the section, lambda otherwise. The host of a family
becomes its member of most area. calcTwinPixels then chooses between host and twin pixel by
pixel.

Every child grain is transformed to its member of the host of its family. With localHost it is
the host as the grains of the family around it see it, for parent grains whose orientation varies
by more than a few degree: a mean over the family around the child grain. Every grain of the
family enters with the one of its candidate parents within 7.5 k degree of its member at which
the candidates of the other grains of the family around it lie densest, turned back to the host;
a grain within 3 s, s = 4 sqrt(median child area), counts by its area times a Gaussian of width s
of its distance, in the density each of its candidates also by a Gaussian of 4 degree of its
angle. mergeSimilar merges them into domains.

## Input

| `job` | parentGrainReconstructor |

## Keywords

| keyword | default | description |
|---|---|---|
| `twin` | `None` | orientation, the twin as a misorientation of the parent, none by default |
| `boundaryCost` | `8` | lambda (8) |
| `freeZone` | `2*degree` | the misfit that costs nothing at k = 1 (2 degree) |
| `cap` | `6.25` | the largest cost of a misfit, reached at freeZone + 2 degree sqrt(cap) for k = 1 (6.25) |
| `scale` | `None` | fix the scale k instead of measuring it |
| `traceWeight` | `0.03125` | the cost of a host-twin boundary along the trace, relative to lambda (1/32) |
| `traceTolerance` | `20*degree` | the largest angle between a boundary and the trace of the twin plane (20 degree) |
| `retained` | `True` | whether the parent grains of the map take part (True) |
| `localHost` | `False` | the parent orientation varies within a family, see above |
| `verbose` | `True` | report the scale of every pass |

## Output

| `job.grains` | the child grains transformed to parent grains, with twinId: 0 the host, 1 to t the twin on that plane, above t a twin of a twin, NaN outside the families |
| `job.familyId` | the family of every grain of job.grains, from 1, 0 for none |
| `job.familyHost` | orientation, the host of every family |
| `job.familyScale` | the scale k |
| `job.familyTwin` | the twin |
| `job.familyModel` | the families and members calcTwinPixels and calcEnergyReliability start from |

## References

- R. Hielscher, Parent grain reconstruction by energy minimisation, arXiv:2612.43864 (2026)
- H. Isack, Y. Boykov, Energy-based geometric multi-model fitting, International Journal of Computer Vision 97 (2012) 123-147
- Y. Boykov, O. Veksler, R. Zabih, Fast approximate energy minimization via graph cuts, IEEE Transactions on Pattern Analysis and Machine Intelligence 23 (2001) 1222-1239

## See also

[parentGrainReconstructor.calcParentFromNeighborEnergy](parentGrainReconstructor.calcParentFromNeighborEnergy_py.html), [parentGrainReconstructor.calcTwinPixels](parentGrainReconstructor.calcTwinPixels_py.html), [parentGrainReconstructor.mergeSimilar](parentGrainReconstructor.mergeSimilar_py.html), [parentGrainReconstructor.calcEnergyReliability](parentGrainReconstructor.calcEnergyReliability_py.html)

## Used on

[MaParentGrainRegion](MaParentGrainRegion_py.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/energyreconstruction.py#L41">source</a></font>
{% endraw %}
