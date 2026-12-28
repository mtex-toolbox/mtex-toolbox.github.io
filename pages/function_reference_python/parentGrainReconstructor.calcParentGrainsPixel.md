---
title: 'parentGrainReconstructor.calcParentGrainsPixel'
sidebar: function_reference_sidebar
permalink: parentGrainReconstructor.calcParentGrainsPixel_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
A method of [parentGrainReconstructor](parentGrainReconstructor_index_py.html).

parent grains from the host and twin domains of the families; MATLAB's calcParentGrainsPixel

## Syntax

<div class="mx-form" markdown="1">

```python
grains, ebsd = job.calcParentGrainsPixel()
grains, ebsd = job.calcParentGrainsPixel(maxFit=3.5*degree, alpha=12)
```

</div>

## Description

After calcTwinPixels every grain of a family is on its host or on one of its twins. Every pixel
takes the orientation of that member, and connected pixels within the angle form a parent grain.
Pixels whose child orientation fits the relationship worse than maxFit (the fit of
calcParentEBSD), and parent pixels without orientation, are notIndexed; the closing of calcGrains
fills them, and straighten draws the boundaries straight through them. Every other keyword goes
to calcGrains, such as alphaCrack or straighten.

## Input

| `job` | parentGrainReconstructor with families, after calcTwinPixels or calcParentFromRegionEnergy |

## Keywords

| keyword | default | description |
|---|---|---|
| `maxFit` | `3.5*degree` | the fit to the relationship above which a pixel is notIndexed (3.5 degree) |
| `angle` | `1*degree` | the threshold angle of calcGrains (1 degree) |
| `minPixel` | `10` | the smallest grain of calcGrains (10) |
| `alpha` | `12` | the closing of calcGrains (12) |

## Output

| `grains` | grain2d, the parent grains, with familyId and twinId (0 the host, 1-4 its twins), the orientation of every grain that of its member |
| `ebsd` | EBSD, the parent map of calcParentEBSD, with grainId pointing to these grains, 0 where unassigned |

## See also

[parentGrainReconstructor.calcTwinPixels](parentGrainReconstructor.calcTwinPixels_py.html), [parentGrainReconstructor.calcParentEBSD](parentGrainReconstructor.calcParentEBSD_py.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/energyreconstruction.py#L399">source</a></font>
{% endraw %}
