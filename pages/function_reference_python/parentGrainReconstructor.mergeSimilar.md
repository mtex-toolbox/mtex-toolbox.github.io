---
title: 'parentGrainReconstructor.mergeSimilar'
sidebar: function_reference_sidebar
permalink: parentGrainReconstructor.mergeSimilar_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: parentGrainReconstructor.mergeSimilar.html
status: Reference
---
{% raw %}
A method of [parentGrainReconstructor](parentGrainReconstructor_index_py.html).

neighbouring grains of similar orientation merged; MATLAB's
parentGrainReconstructor.mergeSimilar

## Syntax

<div class="mx-form" markdown="1">

```python
job.mergeSimilar()
```

Within 5 degree, or the domains of the families.

</div>

<div class="mx-form" markdown="1">

```python
job.mergeSimilar(threshold=7.5*degree)
```

Within 7.5 degree.

</div>

<div class="mx-form" markdown="1">

```python
job.mergeSimilar(threshold=5*degree, minPixel=25, alpha=12)
```

Without parent grains below 25 pixels.

</div>

## Description

After calcParentFromRegionEnergy neighbouring grains are similar when they belong to one family
and to one member of its host, job.familyId and job.grains.twinId, and they merge into the host
and twin domains, each the pixel weighted mean of its grains. Otherwise, or with a threshold, they
are similar when their misorientation is below the threshold, 5 degree by default. job.grains
and job.mergeId follow the merge, job.grains.clusterSize counts the prior grains in each, and a
merged grain takes familyId and twinId from its constituent of most pixels.

With minPixel a merged grain of fewer pixels is noise, as in calcGrains: its child grains are
removed from the job, their pixels become notIndexed, and the neighbouring grains grow over them
before they are merged. A parent grain cut in two by a scratch so becomes one again. This draws
the outlines of all grains anew and has to be the first merge. It takes the keywords of the
calcGrains the grains are from, alpha above all, half the width of the noise they grow over.

## Input

| `job` | parentGrainReconstructor |

## Keywords

| keyword | default | description |
|---|---|---|
| `threshold` | `None` | the misorientation angle up to which grains are merged |
| `minPixel` | `0` | the minimum number of pixels of a merged grain (0) |

## See also

[parentGrainReconstructor.mergeInclusions](parentGrainReconstructor.mergeInclusions_py.html), [parentGrainReconstructor.calcParentFromRegionEnergy](parentGrainReconstructor.calcParentFromRegionEnergy_py.html), [grain2d.merge](grain2d.merge_py.html)

## Used on

[MaParentGrainReconstruction](MaParentGrainReconstruction_py.html), [MaParentGrainReconstructionAdvanced](MaParentGrainReconstructionAdvanced_py.html), [MaParentGrainRegion](MaParentGrainRegion_py.html), [MaParentGrainVariant](MaParentGrainVariant_py.html), [TiBetaReconstruction](TiBetaReconstruction_py.html)

MATLAB's [parentGrainReconstructor.mergeSimilar](parentGrainReconstructor.mergeSimilar.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/reconstruction.py#L1275">source</a></font>
{% endraw %}
