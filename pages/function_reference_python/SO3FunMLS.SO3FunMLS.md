---
title: 'SO3FunMLS.SO3FunMLS'
sidebar: function_reference_sidebar
permalink: SO3FunMLS.SO3FunMLS_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: SO3FunMLS.SO3FunMLS.html
status: Reference
---
{% raw %}
a function on SO(3) given by values at scattered orientations, evaluated by moving least squares

## Syntax

<div class="mx-form" markdown="1">

```python
SO3F = SO3FunMLS(ori, values)
```

Through values at the orientations ori.

</div>

<div class="mx-form" markdown="1">

```python
SO3F = SO3FunMLS(ori, values, degree=3, oF=5)
```

Cubic polynomials, five nodes per unknown.

</div>

<div class="mx-form" markdown="1">

```python
SO3F = SO3FunMLS(ori, values, delta=10*degree)
```

All nodes within ten degrees.

</div>

<div class="mx-form" markdown="1">

```python
SO3F = SO3FunMLS(odf, resolution=5*degree)
```

Another function sampled on a grid.

</div>

<div class="mx-form" markdown="1">

```python
SO3F = SO3FunMLS(odf, ori)
```

Or at the orientations ori.

</div>

<div class="mx-form" markdown="1">

```python
values, fits = SO3F.eval(ori, withInfo=True)
```

And how good the local fits are.

</div>

## Description

At every orientation a polynomial is fitted to the values at the nodes near it, by least squares
with weights that decrease with the distance, and its value there is the value of the
function. Every node is taken with all its symmetrically equivalent orientations, so the function
has the symmetries of the frames of its nodes, and exchange symmetry if they are antipodal. Where the
nodes surround an orientation badly the higher degrees are damped by as much as keeps the
amplification of the noise in the values bounded. Nodes and values that are NaN are left out.

Numbers, and functions on the same nodes, act on the values at the nodes, so f * g is the
fit of the products rather than the product of the fits. MATLAB's SO3FunMLS has the options monomials
and centered besides, which choose another basis of the same polynomials and so leave the
function as it is.

## Input

| `nodes` | orientation, or a function on SO(3) |
| `values` | one value per node, or one row for several functions; the nodes when a function is given |
| `frames` | the crystal and the specimen frame, for nodes that are rotations |

## Keywords

| keyword | default | description |
|---|---|---|
| `degree` | `4` | the degree of the local polynomials |
| `oF` | `4` | the oversampling factor, the nodes of a fit per unknown |
| `delta` | `0.0` | the radius of the supports in radians; 0 for one that follows the density of the nodes |
| `weight` | `'wendland'` | the weight function of the distance over the radius, a name or a callable on [0, 1], see S2FunMLS |
| `regularise` | `None` | bound the amplification of noise, MATLAB's regularize |
| `minCond` | `None` | the amplification from which a fit is regularised, see S2FunMLS |
| `maxCond` | `None` | the amplification at which the regularisation is complete |
| `targetCond` | `None` | the amplification reached then, minCond by default |
| `tangent` | `False` | polynomials in the coordinates of the tangent space only, always so when regularised |
| `useSmoothDelta` | `True` | let the radius vary smoothly, False for exactly the nearest nodes |
| `candidateFactor` | `2` | how many times the nodes asked for a support may hold |
| `useVoronoiWeights` | `True` | weigh the nodes by the volume each stands for, MATLAB's use_vor_weights |
| `detectOutliers` | `False` | lower the weight of values far from the median around them |
| `outlierDetectionRange` | `None` | the number of nodes that median is taken over |
| `subsample` | `False` | fit through as few nodes as possible, chosen for the smallest Lebesgue constant; slow |
| `resolution` | `5*degree` | of the grid a function is sampled on |

## Output

| `SO3F` | SO3FunMLS |

## Properties

| `nodes` | the orientations, coinciding ones merged |
| `values` | the values, one row per node |
| `dim, nn` | the unknowns of a local fit and the nodes it is made for |
| `fillDistance, separationDistance` | the largest gap between the nodes and the smallest distance of two |

## References

- H. Wendland, Scattered Data Approximation, Cambridge University Press, 2005, chapters 3 and 4

## See also

[S2FunMLS](S2FunMLS_index_py.html), [SO3FunHarmonic](SO3FunHarmonic_index_py.html), [SO3FunRBF.interpolate](SO3FunRBF.interpolate_py.html)

MATLAB's [SO3FunMLS.SO3FunMLS](SO3FunMLS.SO3FunMLS.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/functions/mls.py#L622">source</a></font>
{% endraw %}
