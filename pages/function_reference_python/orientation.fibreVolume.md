---
title: 'orientation.fibreVolume'
sidebar: function_reference_sidebar
permalink: orientation.fibreVolume_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: orientation.fibreVolume.html
status: Reference
---
{% raw %}
the volume of a fibre: the share of an orientation density within a radius of the fibre
of the orientations that map the crystal direction h onto the specimen direction r

## Syntax

<div class="mx-form" markdown="1">

```python
v = fibreVolume(odf, h, r, radius)
```

The volume within radius of the fibre h || r.

</div>

<div class="mx-form" markdown="1">

```python
v = fibreVolume(odf, fibre(h, r), radius)
```

The fibre given as a fibre.

</div>

<div class="mx-form" markdown="1">

```python
v = fibreVolume(odf, h, r, radius, resolution=2*degree)
```

A coarser quadrature.

</div>

## Description

The function is averaged over the tube about the fibre, the orientations g with g h within
the radius of r: the directions u on the cap of the radius about r, and for each the turns
about u a degree apart, or the resolution where it is coarser. The region is the union of the
tubes of the pairs of the images of h under the crystal point group and of r under the
specimen point group, the improper elements included (-h in a centrosymmetric crystal), the
orientations whose angle to the fibre (fibre.angle) is below the radius; the tubes overlap where the equivalents of h or of r lie within twice the radius, so
every point of the tube is divided among the tubes that hold it. The mean of these shares
times the measure of all tubes is the volume; for the uniform density without overlap it is
(1 - cos radius) / 2 times the number of the pairs.

## Input

| `f` | SO3Fun, an orientation density |
| `h` | Miller, the crystal direction, or a fibre, whose h and r are taken |
| `r` | vector3d, the specimen direction; with a fibre the radius |
| `radius` | the angle of the tube about the fibre in radians |

## Keywords

| keyword | default | description |
|---|---|---|
| `resolution` | `None` | the spacing of the quadrature of the tube; by default the smaller of one degree and a thirtieth of the radius |

## Output

| `v` | float, the volume, between 0 and 1 for a density |

## See also

[SO3Fun.volume](SO3Fun.volume_py.html), [SO3Fun.entropy](SO3Fun.entropy_py.html), [fibre](fibre_index_py.html), [ODFCharacteristics](ODFCharacteristics_py.html)

MATLAB's [orientation.fibreVolume](orientation.fibreVolume.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/functions/characteristics.py#L230">source</a></font>
{% endraw %}
