---
title: 'grainBoundary.selectByGrainId'
sidebar: function_reference_sidebar
permalink: grainBoundary.selectByGrainId_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: grainBoundary.selectByGrainId.html
status: Reference
---
{% raw %}
A method of [grainBoundary](grainBoundary_index_py.html).

the segments with a grain of the list on either side, walked again: a junction of the
whole boundary may have lost its third segment, so the chains of the subset are longer;
for pairs of ids the segments between the two of a pair, their sides in the order of the
pair, with the row of its pair and the segment of gB each is

## Syntax

<div class="mx-form" markdown="1">

```python
gBSub = gB.selectByGrainId([1, 2, 3])
```

The boundaries of these grains.

</div>

<div class="mx-form" markdown="1">

```python
gBSub, pairId, ind = gB.selectByGrainId(pairs)
```

Pairs (n, 2): gBSub.grainId is pairs[pairId].

</div>

## Description

The grain of the first side lies to the left of a segment, so where a chain of the subset
passes from one pair to another through a junction that lost its third segment and the
pairs put its sides the other way round, the chain is cut there. A pair listed twice is the
first of its rows.

## Input

| `gB` | grainBoundary |
| `ids` | grain ids, or pairs of them as the rows of an (n, 2) array |

## Output

| `gBSub` | grainBoundary, walked again |
| `pairId` | the row of ids of every segment of gBSub |
| `ind` | the segments of gB in gBSub, gBSub = gB[ind] up to the sides |

## See also

[grain2d.selectByGrainId](grain2d.selectByGrainId_py.html), [grainBoundary.flip](grainBoundary.flip_py.html)

## Signature

<div class="mx-form" markdown="1">

```python
grainBoundary.selectByGrainId(self, ids)
```

</div>

MATLAB's [grainBoundary.selectByGrainId](grainBoundary.selectByGrainId.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/boundary.py#L424">source</a></font>
{% endraw %}
