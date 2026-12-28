---
title: 'parentGrainReconstructor.calcEnergyReliability'
sidebar: function_reference_sidebar
permalink: parentGrainReconstructor.calcEnergyReliability_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
A method of [parentGrainReconstructor](parentGrainReconstructor_index_py.html).

the reliability of the parent grains of calcParentFromRegionEnergy; MATLAB's
calcEnergyReliability

## Syntax

<div class="mx-form" markdown="1">

```python
job.calcParentFromRegionEnergy(twin=CSL(3, job.csParent)); job.calcEnergyReliability()
childGrains = job.grainsPrior[~np.isnan(job.grainsPrior.familyProbability)]
```

</div>

## Description

For every child grain the probability that its parent orientation is right up to a twin of its
family, from a logistic model of three margins of the energies, fitted on simulated maps:
moveMargin, the rise of E1 when the child grain alone moves to its best neighbouring family, at
most lambda times its boundary inside its family less its fidelity; boundaryMargin, the lowest
rise of E1 per boundary length when two neighbouring families the child grain borders join under
the better host, refitted, Inf off the family boundaries; domainMargin, the rise of E2 when its
domain, the connected child grains of its family on its member, takes its best other member. Both
E1 margins use the cap of E2, which the model is calibrated with.

A possible twin lies on the host, in a connected set of child grains that prefers a twin and whose
gain is 0.4 to 1 of the price of turning it to that twin; such grains are often twins put on the
host. Whether a child grain is on the right member has no calibrated probability.

## Input

| `job` | parentGrainReconstructor after calcParentFromRegionEnergy |

## Output

| `job.grainsPrior.familyProbability` | of every child grain, NaN for the other grains |
| `job.grainsPrior.possibleTwin` | 1 for a possible twin, 0 otherwise, NaN for the other grains |
| `job.grainsPrior.moveMargin, boundaryMargin, domainMargin` | the margins |

## See also

[parentGrainReconstructor.calcParentFromRegionEnergy](parentGrainReconstructor.calcParentFromRegionEnergy_py.html)

## Signature

<div class="mx-form" markdown="1">

```python
parentGrainReconstructor.calcEnergyReliability(job)
```

</div>

## Used on

[MaParentGrainRegion](MaParentGrainRegion_py.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/energyreconstruction.py#L353">source</a></font>
{% endraw %}
