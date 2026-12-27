---
title: 'grainBoundary.simplify'
sidebar: function_reference_sidebar
permalink: grainBoundary.simplify_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: grainBoundary.simplify.html
status: Reference
---
{% raw %}
A method of [grainBoundary](grainBoundary_index_py.html).

the boundary with the vertices dropped that carry no shape, Douglas-Peucker chain by chain;
MATLAB's grainBoundary.simplify

## Syntax

<div class="mx-form" markdown="1">

```python
gB = gB.simplify()
```

The pixel staircase straightened.

</div>

<div class="mx-form" markdown="1">

```python
gB = gB.simplify(0.5)
```

A tolerance of 0.5 map units.

</div>

<div class="mx-form" markdown="1">

```python
gB = gB.simplify(protect=vertexIds)
```

These vertices kept as well.

</div>

<div class="mx-form" markdown="1">

```python
gB = gB.simplify(keepGrains=grains.id)
```

No grain of the list collapsed.

</div>

<div class="mx-form" markdown="1">

```python
gB = gB.simplify(0.1, margin=0.05)
```

No pixel centre put on the other side.

</div>

## Description

A vertex is dropped when leaving it out moves the boundary by less than epsilon, so many
vertices go along a straight run and none at a corner; on a pixel grid this turns a
staircase into the straight line it approximates. The junctions, the ends of the chains,
always stay, so which grains touch, and where, is unchanged. The dropped vertices' segments
are merged as by reduce.

Of several vertices at the largest distance the one nearest the middle of the piece by arc
length is kept, then the one smallest in x, then in y; a distance within 1e-9 epsilon of
another counts as equal. A closed chain through no junction is anchored at its smallest
vertex and cut first at the vertex farthest from it, and keeps at least three. So the result
depends neither on the direction a chain is walked nor on the numbering of the grains.

With a margin a chord is also refused when it would put the centre of one of the pixels next
to a pixel edge of the chain, see gB.pixelDist, on its other side or closer to it than the
margin (de Berg, van Kreveld, Schirra 1998).

The default tolerance is the median segment length over sqrt(2): a staircase of spacing d
never strays further than d / sqrt(2) from the line it approximates, the worst case being a
boundary at 45 degree, so it removes the grid and nothing else.

## Input

| `gB` | grainBoundary |

## Keywords

| keyword | default | description |
|---|---|---|
| `epsilon` | `None` | the tolerance in the units of the map, how far the boundary may move; 0 leaves the boundary as it is, by default the median segment length over sqrt(2) |
| `protect` | `None` | the ids of the vertices that must stay, on top of the junctions |
| `keepGrains` | `None` | the ids of the grains that must keep a polygon: a grain smaller than epsilon would lose all its vertices and is not coarsened at all; MATLAB does this for every grain, grain2d.simplifyBoundary passes all of them |
| `margin` | `0.0` | how far the pixel centres of the pixel edges stay from the boundary, on their side; 0, the default, checks nothing |
| `measuredV` | `None` | the vertices (n, 2) the pixel edges were measured at, by default gB.V |

## Output

| `gB` | grainBoundary, the simplified boundary |

## See also

[grainBoundary.reduce](grainBoundary.reduce_py.html), [grainBoundary.refine](grainBoundary.refine_py.html), [grain2d.simplifyBoundary](grain2d.simplifyBoundary_py.html), [smoothBoundary](smoothBoundary_py.html)

MATLAB's [grainBoundary.simplify](grainBoundary.simplify.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/boundaryresampling.py#L188">source</a></font>
{% endraw %}
