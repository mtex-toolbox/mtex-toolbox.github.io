---
title: 'The class pixelCells'
sidebar: function_reference_sidebar
permalink: pixelCells_index_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
where the vertices of a boundary may go while it is smoothed: every vertex of a pixel edge
stays in its cell, the polygon of the pixel centres around it, a square or on a hexagonal grid
a triangle, shrunk by margin. Its faces lie at half the edge length, one facing along the
edge, so the boundary passes every pixel it was measured next to on the side it was
measured on. A junction without a cell gets one of inradius d/2 - margin, so it stays within
half a step

## Syntax

<div class="mx-form" markdown="1">

```python
cells = pixelCells(V, E, pixelDist, junctions, d, margin)
V = cells.project(V)
```

</div>

## Input

| `V` | the vertices (n, 2) where the cells are centred |
| `E` | the pixel edges (m, 2), indices into V |
| `pixelDist` | the distance of the two pixel centres of every pixel edge |
| `junctions` | the indices of the vertices that get a cell of their own unless they are on a pixel edge |
| `d` | the pixel spacing |
| `margin` | how far the cells are shrunk |

## Members

| [arrays](pixelCells.arrays_py.html) | the cells as the compiled smoothing reads them: the vertices, the centres, the face directions, their distances and how far along a face a vertex may go |
| [project](pixelCells.project_py.html) | the vertices with those outside their cell moved onto its nearest face, as far along it as its corners allow |

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/smoothing/__init__.py#L333">source</a></font>
{% endraw %}
