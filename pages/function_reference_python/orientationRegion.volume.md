---
title: 'orientationRegion.volume'
sidebar: function_reference_sidebar
permalink: orientationRegion.volume_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: orientationRegion.volume.html
status: Reference
---
{% raw %}
the share of orientations within a radius of a centre: the integral of f over the ball,
int_{angle(g, c) < r} f(g) dg, relative to the integral over all orientations; MATLAB's volume

## Syntax

<div class="mx-form" markdown="1">

```python
v = volume(odf, ori, 20*degree)
```

Around an orientation.

</div>

<div class="mx-form" markdown="1">

```python
v = volume(odf, ori, 20*degree, resolution=1*degree)
```

A finer local grid.

</div>

<div class="mx-form" markdown="1">

```python
v = volume(odf, f, 10*degree)
```

Around a fibre.

</div>

<div class="mx-form" markdown="1">

```python
v = volume(sF, xvector, 20*degree)
```

A spherical function around a direction.

</div>

<div class="mx-form" markdown="1">

```python
v = volume(ori, center, 10*degree)
```

The share of a list of orientations.

</div>

## Description

The region is the union of the symmetric copies of the ball, which coincide where a symmetry
fixes the centre and overlap for a large radius. The ball is integrated in shells about the
centre, their axes a Fibonacci lattice, and every point is divided among the copies that
hold it, so the union counts once: the volume is the mean of f over these shares times the
measure of all copies. A uniform density gives the share of the
region itself, so a value above it marks a preferred orientation.

On the sphere the ball is a spherical cap; an antipodal function over a cap of 90 degree
gives its mean value.

The centre may also be:

- a fibre: the volume of the tube about it, as fibreVolume.
- a list of centres: one value each, an empty array for none.

Given a list of orientations instead of a function, the result is the share of them
within the radius.

## Input

| `f` | SO3Fun, S2Fun or orientation |
| `center` | orientation, fibre, or vector3d on the sphere |
| `radius` | the radius of the ball, an angle |

## Keywords

| keyword | default | description |
|---|---|---|
| `resolution` | `None` | the spacing of the local grid, by default the smaller of 1.25 degree and a thirtieth of the radius (on the sphere 0.1 degree and a two hundredth) |

## Output

| `v` | the share of the volume, a number, or an array of one per centre |

## See also

[fibreVolume](SO3Fun.fibreVolume_py.html), [entropy](SO3Fun.entropy_py.html), [SO3FunHarmonic.mean](SO3FunHarmonic.mean_py.html)

## Used on

[OrientationFibre](OrientationFibre_py.html), [EBSDAdvancedMaps](EBSDAdvancedMaps_py.html), [EBSDOrientationAnalysis](EBSDOrientationAnalysis_py.html), [CSLBoundaries](CSLBoundaries_py.html), [ODFCharacteristics](ODFCharacteristics_py.html), [ODFComponents](ODFComponents_py.html), [ODFTheory](ODFTheory_py.html), [VectorsDensityEstimation](VectorsDensityEstimation_py.html)

MATLAB's [orientationRegion.volume](orientationRegion.volume.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/functions/characteristics.py#L103">source</a></font>
{% endraw %}
