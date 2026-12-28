---
title: 'The class gbcVariational'
sidebar: function_reference_sidebar
permalink: gbcVariational_index_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: gbcVariational_index.html
status: Reference
---
{% raw %}
the grains as the minimiser of boundary length against orientation jumps; MATLAB's gbcVariational

## Syntax

<div class="mx-form" markdown="1">

```python
grains = calcGrains(ebsd, variational=1.5*degree)
grains = calcGrains(ebsd, variational=1.5*degree, minPixel=10)
grains = calcGrains(ebsd, criterion=gbcVariational(1.5*degree, share=0.8))
grains = calcGrains(smooth(ebsd, l1TVFilter()), variational=2*degree)
```

</div>

## Description

The grains minimise


<div class="mx-form" markdown="1">

```python
E = length of the boundaries + sum over the uncut pairs of min((s/delta)^2, 1/share)
```

</div>

where s is the jump of the orientation between two neighbouring pixels, less the slope the
parallel pairs on the adjacent grid lines predict, and after an edge preserving smoothing. A
boundary is drawn where the jump across it exceeds delta, and it continues through weaker
stretches as long as share of the closed boundary jumps by delta. A boundary smeared over
several pixels counts once: consecutive jumps along a grid line that turn the same way are
summed up and placed on the pair in their middle. A pair on a ridge, where the orientation
difference across three pairs of its grid line exceeds that across the three pairs on either
side, counts with twice the excess added. A strong boundary that ends within a grain is
continued along the ridge of the local misorientation to the next boundary where this lowers
E, its length discounted by how far the ridge stands above the gradient on either side.

Like gbcFMC this criterion labels the whole map at once, phase by phase, and answers for every
pair whether both pixels got the same label. It works on square and hexagonal grids.

When to use it: boundaries smeared over one to three pixels, where a threshold finds two
boundaries or none; a threshold close to the orientation noise, since delta may go down to
three noise levels; grains bent by an orientation gradient, which a threshold cuts into
terraces. A measured map with orientation noise is best denoised first, by
smooth(ebsd, l1TVFilter()); the smoothing in here only measures the jumps.

## Input

| `delta` | jump at which a boundary pays for its length, an angle (1.5 degree) |

## Keywords

| keyword | default | description |
|---|---|---|
| `share` |  | least share of a closed boundary that jumps by delta, within (0.5, 1] (0.6) |
| `minPixel` |  | a smaller region joins the neighbour it differs least from (1) |

## Output

| `crit` | gbcVariational, a grainBoundaryCriterion |

## See also

[calcGrains](EBSD.calcGrains_py.html), [gbcAngle](gbcAngle_index_py.html), [gbcFMC](gbcFMC_index_py.html), [l1TVFilter](l1TVFilter_index_py.html)

## Members

| [evaluate](gbcVariational.evaluate_py.html) | 1 for every pair of pixels i, j the minimiser puts into one grain, 0 otherwise, each indexed phase on its own |
| [setMinPixel](gbcVariational.setMinPixel_py.html) | the same criterion with another smallest region left standing |

MATLAB's [gbcVariational_index](gbcVariational_index.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/criteria/gbcvariational.py#L27">source</a></font>
{% endraw %}
