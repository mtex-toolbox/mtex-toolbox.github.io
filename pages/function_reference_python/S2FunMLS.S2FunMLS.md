---
title: 'S2FunMLS.S2FunMLS'
sidebar: function_reference_sidebar
permalink: S2FunMLS.S2FunMLS_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: S2FunMLS.S2FunMLS.html
status: Reference
---
{% raw %}
a function on the sphere given by values at scattered directions, evaluated by moving least squares

## Syntax

<div class="mx-form" markdown="1">

```python
sF = S2FunMLS(v, values)
```

Through values at the directions v.

</div>

<div class="mx-form" markdown="1">

```python
sF = S2FunMLS(v, values, degree=3, oF=5)
```

Cubic polynomials, five nodes per unknown.

</div>

<div class="mx-form" markdown="1">

```python
sF = S2FunMLS(v, values, delta=10*degree)
```

All nodes within ten degrees.

</div>

<div class="mx-form" markdown="1">

```python
sF = S2FunMLS(fun, resolution=5*degree)
```

Another function sampled on a grid.

</div>

<div class="mx-form" markdown="1">

```python
sF = S2FunMLS(fun, v)
```

Or at the directions v.

</div>

<div class="mx-form" markdown="1">

```python
values, fits = sF.eval(v, withInfo=True)
```

And how good the local fits are.

</div>

## Description

At every direction a polynomial is fitted to the values at the nodes near it, by least squares
with weights that decrease with the distance, and its value there is the value of the
function. It follows scattered and noisy values without solving a global system, and adapts to the
density of the nodes. Where the nodes surround a direction badly, at a gap or at the edge of the
data, the fit would amplify the noise in the values, and the higher degrees are damped by as much as
keeps the amplification bounded. With regularise=False the function reproduces every homogeneous
polynomial of the degree. Nodes and values that are NaN are left out.

Numbers, and functions on the same nodes, act on the values at the nodes, so f * g is the
fit of the products rather than the product of the fits. Crystal directions are taken as they
are; the function does not use the symmetry of their frame. MATLAB's S2FunMLS has the options
monomials and centered besides, which choose another basis of the same polynomials and so leave the
function as it is.

## Input

| `nodes` | vector3d, axes if antipodal, or a function of directions |
| `values` | one value per node, or one row for several functions; the nodes when a function is given |

## Keywords

| keyword | default | description |
|---|---|---|
| `degree` | `4` | the degree of the local polynomials |
| `oF` | `4` | the oversampling factor, the nodes of a fit per unknown |
| `delta` | `0.0` | the radius of the supports in radians; 0 for one that follows the density of the nodes |
| `weight` | `'wendland'` | the weight function of the distance over the radius, a callable on [0, 1] or 'wendland', 'wendlandC6', their squares 'wendlandSquared' and 'wendlandC6Squared', 'hat', 'squared hat', 'cos', 'c1hat', 'plateau', 'const' or 'auto', which localises with the degree |
| `regularise` | `None` | bound the amplification of noise, MATLAB's regularize |
| `minCond` | `None` | the amplification, relative to a mean, from which a fit is regularised, 10 times that of evenly spread nodes by default, MATLAB's mincond |
| `maxCond` | `None` | the amplification at which the regularisation is complete, 1000 times that of evenly spread nodes by default, MATLAB's maxcond |
| `targetCond` | `None` | the amplification reached then, minCond by default, MATLAB's targetcond |
| `tangent` | `False` | polynomials in the coordinates of the tangent plane only, always so when regularised |
| `useSmoothDelta` | `True` | let the radius vary smoothly, False for exactly the nearest nodes |
| `candidateFactor` | `2` | how many times the nodes asked for a support may hold |
| `useVoronoiWeights` | `True` | weigh the nodes by the area each stands for, MATLAB's use_vor_weights |
| `detectOutliers` | `False` | lower the weight of values far from the median around them |
| `outlierDetectionRange` | `None` | the number of nodes that median is taken over |
| `subsample` | `False` | fit through as few nodes as possible, chosen for the smallest Lebesgue constant; slow |
| `resolution` | `5*degree` | of the grid a function is sampled on |

## Output

| `sF` | S2FunMLS |

## Properties

| `nodes` | the directions, coinciding ones merged |
| `values` | the values, one row per node |
| `dim, nn` | the unknowns of a local fit and the nodes it is made for |
| `fillDistance, separationDistance` | the largest gap between the nodes and the smallest distance of two |

## References

- H. Wendland, Scattered Data Approximation, Cambridge University Press, 2005, chapters 3 and 4

## See also

[SO3FunMLS](SO3FunMLS_index_py.html), [S2FunHarmonic.interpolate](S2FunHarmonic.interpolate_py.html), [S2FunTri](S2FunTri_index_py.html), [vector3d.interp](vector3d.interp_py.html)

MATLAB's [S2FunMLS.S2FunMLS](S2FunMLS.S2FunMLS.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/functions/mls.py#L452">source</a></font>
{% endraw %}
